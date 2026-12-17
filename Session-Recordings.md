The Gateway records interactive sessions (e.g., `kubectl exec`, SSH shell) in [Asciicast v2 format](https://docs.asciinema.org/manual/asciicast/v2/), playable with the [Twingate session player](https://www.twingate.com/sessionplayer) or `asciinema play`.

## Session Recording Schema

The Gateway writes recordings as structured JSON log lines with `category` set to `session_recording`. A recording is split into segments, and each segment is one log line. For example, the first segment of a `kubectl exec` session:

```json
{
  "ts": "2026-11-25T08:30:00.123Z",
  "category": "session_recording",
  "version": "1",
  "conn_id": "6dd246be-cfe5-4af0-8f9c-ed9ef85155bc",
  "user": {
    "id": "VXNlcjoxCg==",
    "username": "alex@acme.int",
    "groups": ["OnCall", "Engineering"]
  },
  "device": {
    "id": "RGV2aWNlOjEK"
  },
  "resource": {
    "id": "UmVzb3VyY2U6MQo=",
    "type": "KUBERNETES",
    "address": "k8s.acme.int"
  },
  "asciicast": "{\"version\":2,\"width\":80,\"height\":24,\"timestamp\":1795595340,\"command\":\"sh\",\"user\":\"alex@acme.int\"}\n[0.512,\"o\",\"/ # \"]",
  "asciicast_sequence_num": 1,
  "asciicast_final": false
}
```

Besides the common fields in the [audit log schema](Audit-Logs#audit-log-schema), each segment has these fields:

| Field                    | Description                                                                             |
| :----------------------- | :-------------------------------------------------------------------------------------- |
| `asciicast`              | The segment content: the asciicast header line, followed by the events in this segment. |
| `asciicast_sequence_num` | The segment number, starting at `1` for each recording.                                 |
| `asciicast_final`        | `true` for the last segment of the recording, `false` otherwise.                        |

Each segment also has the protocol-specific object for its resource type: `http` for Kubernetes Resources and `ssh` for SSH Resources.

### Identify a recording

One Twingate connection can carry several recordings.

- **Kubernetes:** a recording is identified by `http.id`. Use it to correlate the recording with the audit events of the same request, which have the same `http.id`.
- **SSH:** a recording is identified by `conn_id` and `ssh.channel.id` together. Use them to correlate the recording with the audit events of the same channel, which have the same `conn_id` and `ssh.channel.id`.

### Before Gateway 3.0.0

> [!WARNING]
> Update any log filter or shipper configuration that matches on the fields below when you upgrade to Gateway 3.0.0.

- The logger name was in `logger` instead of `category`.
- The last segment had `message` set to `session finished` instead of `asciicast_final` set to `true`.
- Kubernetes recordings had `request_id` instead of `http.id`.

## Setup

The Gateway emits recordings as structured JSON logs to stderr. Since recordings are just structured logs on stderr, they can be routed to any storage backend using standard log pipelines (Vector, Fluentd, Fluent Bit, etc.).

### Example: Use Vector to Sync Recordings to GCS

[Vector](https://vector.dev/) is an open-source observability pipeline that can collect, transform, and route logs. This example uses the [Vector Helm chart](https://vector.dev/docs/setup/installation/package-managers/helm/) to filter session recordings from Gateway pods and export them as `.cast` files to Google Cloud Storage.

#### Prerequisites

Prior to configuring Vector, ensure the following prerequisites are met:

1. Create a Google Cloud Storage bucket for log storage.
2. Establish a Service Account in Google Cloud Platform with appropriate bucket write permissions. We'll be using this user with Workload Identity to authenticate the Vector pods.
3. Apply the `vector.dev/twingate-gateway=true` label to the target Gateway pods by applying the Gateway's `podLabels` setting in its `values.yaml`.

#### Vector Installation and Configuration

Create a configuration file named `values.yaml` that defines the Vector logs processing pipeline. This configuration implements the following workflow:

- Collects structured JSON logs from Kubernetes pods labeled with `vector.dev/twingate-gateway=true`
- Processes and filters logs containing session recordings (identified by the `asciicast` field)
- Exports the filtered recordings as `.cast` files to the designated Google Cloud Storage bucket

```yaml
role: Agent
logLevel: "info"
env:
  - name: VECTOR_SELF_NODE_NAME
    valueFrom:
      fieldRef:
        fieldPath: spec.nodeName

rbac:
  create: true

serviceAccount:
  create: true
  annotations:
    iam.gke.io/gcp-service-account: <SERVICE_ACCOUNT_EMAIL>  # TODO: replace this
  name: vector

customConfig:
  data_dir: /vector-data-dir
  api:
    enabled: true
    address: 0.0.0.0:8686
    playground: false
  sources:
    gateway_logs:
      type: kubernetes_logs
      extra_label_selector: vector.dev/twingate-gateway=true
    internal_metrics:
      type: internal_metrics
  transforms:
    gateway_json_logs:
      type: remap
      inputs:
        - gateway_logs
      drop_on_abort: true
      metric_tag_values: single
      source: |-
        parsed_json = parse_json!(.message)
        if parsed_json == null {
          abort
        }
        if parsed_json.logger != "session_recording" {
          abort
        }
        . = parsed_json
      timezone: local
    session_logging:
      type: remap
      inputs:
        - gateway_json_logs
      drop_on_abort: true
      metric_tag_values: single
      source: |-
        if .asciicast == null {
          abort
        }
        parsed_ts = parse_timestamp!(.ts, "%Y-%m-%dT%H:%M:%S%.3fZ")
        . = {
          "filename_ts_part": format_timestamp!(parsed_ts, "%Y%m%d%H%M%S"),
          "user_id": replace!(.user.username, r'@|\.', "_"),
          "conn_id": .conn_id,
          "message": .asciicast,
          "asciicast_sequence_num": .asciicast_sequence_num
        }
      timezone: local
  sinks:
    gcs:
      type: gcp_cloud_storage
      inputs:
        - session_logging
      bucket: <YOUR_GCS_BUCKET_NAME>  # TODO: replace this
      key_prefix: sessionrecordings/{{"{{"}} .user_id {{"}}"}}_{{"{{"}} .filename_ts_part {{"}}"}}_{{"{{"}} .asciicast_sequence_num {{"}}"}}
      filename_extension: cast
      filename_append_uuid: false
      compression: none
      encoding:
        codec: text
      batch:
        max_events: 1
        timeout_secs: 1
```

Add the vector helm repository:

```bash
helm repo add vector https://helm.vector.dev
helm repo update
```

Then install Vector in a dedicated namespace:

```bash
helm install vector vector/vector -n vector --create-namespace -f values.yaml
```