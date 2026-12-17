The Gateway writes an audit event for every connection, request, and session it proxies. Each event is one JSON line, attributed to the Twingate User, Device, and Resource. Audit logs stay in your environment and are never uploaded to Twingate.

> [!IMPORTANT]
> The schema on this page applies to Gateway 3.0.0 or later. See [Before Gateway 3.0.0](#before-gateway-300) for the older format.

## Audit Log Schema

Every audit event has the fields below.

```json
{
  "ts": "2026-11-25T08:30:00.123Z",
  "category": "audit",
  "event": "pg.connect",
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
    "type": "POSTGRESQL",
    "address": "orders-db.acme.int"
  },
  // For Kubernetes and Web Apps
  "http": { ... },
  // For PostgreSQL
  "postgresql": { ... },
  // For SSH
  "ssh": { ... }
}
```

| Field              | Type             | Description                                                                                                                         |
| :----------------- | :--------------- | :---------------------------------------------------------------------------------------------------------------------------------- |
| `ts`               | string           | When the event happened, in UTC, as an ISO 8601 timestamp with milliseconds.                                                        |
| `category`         | string           | `audit`, or `session_recording` for [session recordings](#session-recording-schema).                                                |
| `event`            | string           | The event type, prefixed with its protocol, such as `http.request`, `pg.connect`, or `ssh.connect`.                                 |
| `version`          | string           | The schema version of the event.                                                                                                    |
| `conn_id`          | string           | The ID of the Twingate connection that carried the event. One connection can carry many events, such as several `kubectl` requests. |
| `user.id`          | string           | The Twingate ID of the user.                                                                                                        |
| `user.username`    | string           | The user's Twingate username.                                                                                                       |
| `user.groups`      | array of strings | The names of the user's Twingate Groups.                                                                                            |
| `device.id`        | string           | The Twingate ID of the device the user connected from.                                                                              |
| `resource.id`      | string           | The Twingate ID of the Resource.                                                                                                    |
| `resource.type`    | string           | The resource type: `KUBERNETES`, `WEB_APP`, `POSTGRESQL`, or `SSH`.                                                                 |
| `resource.address` | string           | The Resource's address in Twingate.                                                                                                 |
| `error`            | string           | Present only when the action failed. A label for the reason.                                                                        |

A failed event adds the `error` field and keeps its event name. For example, when the database rejects the sign-in, the event is still `pg.connect`, with `"error": "login_rejected"`. Search for failures by the presence of the `error` field.

In addition to this schema, each event adds protocol-specific fields in an object named after its protocol: `http` for Kubernetes and Web App Resources, `postgresql` for PostgreSQL, and `ssh` for SSH.

## Session Recording Schema

The Gateway writes [[Session Recordings]] as structured JSON log lines with `category` set to `session_recording`. A recording is split into segments, and each segment is one log line. For example, the first segment of a `kubectl exec` session:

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
  "asciicast_final": false,
  // For Kubernetes
  "http": { ... },
  // For SSH
  "ssh": { ... }
}
```

Besides the common fields in the [audit log schema](#audit-log-schema), each segment has these fields:

| Field                    | Description                                                                             |
| :----------------------- | :-------------------------------------------------------------------------------------- |
| `asciicast`              | The segment content: the asciicast header line, followed by the events in this segment. |
| `asciicast_sequence_num` | The segment number, starting at `1` for each recording.                                 |
| `asciicast_final`        | `true` for the last segment of the recording, `false` otherwise.                        |

### Identify a recording

One Twingate connection can carry several recordings.

- **Kubernetes:** a recording is identified by `http.id`. Use it to correlate the recording with the audit events of the same request, which have the same `http.id`.
- **SSH:** a recording is identified by `conn_id` and `ssh.channel.id` together. Use them to correlate the recording with the audit events of the same channel, which have the same `conn_id` and `ssh.channel.id`.

## Before Gateway 3.0.0

> [!WARNING]
> Update any log filter or shipper configuration that matches on the fields below when you upgrade to Gateway 3.0.0.

- **Audit logs:** Gateways before 3.0.0 write audit lines in a non-standard format: `version` holds the Gateway release, such as `2.1.0`, not a schema version.
- **Session recordings:**
  - The logger name was in `logger` instead of `category`.
  - The last segment had `message` set to `session finished` instead of `asciicast_final` set to `true`.
  - Kubernetes recordings had `request_id` instead of `http.id`.
