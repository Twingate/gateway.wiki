The Gateway exposes a suite of Prometheus metrics. You can scrape these metrics with Prometheus and visualize them in Grafana to monitor the Gateway performance and usage patterns.

## Metrics Endpoint

The Gateway exposes a Prometheus-compatible `/metrics` endpoint on port 9090.

## Scraping Configuration

### Kubernetes

If you are using [Prometheus Operator](https://prometheus-operator.dev/docs/getting-started/installation/), there are two ways to enable metrics scraping. You could define either [
`PodMonitor`](https://github.com/prometheus-operator/prometheus-operator/blob/main/Documentation/api-reference/api.md#monitoring.coreos.com/v1.PodMonitor)
or [
`ServiceMonitor`](https://github.com/prometheus-operator/prometheus-operator/blob/main/Documentation/api-reference/api.md#servicemonitor)
configuration in your Gateway Helm chart `values.yaml` file:

> [!WARNING]
> Do not enable both `PodMonitor` and `ServiceMonitor` at the same time! You might get duplicated metrics.

1. **PodMonitor**

```yaml
metrics:
  podMonitor:
    enabled: true
    # optional: add Prometheus label selectors so your Prometheus instance can discover this PodMonitor
    additionalLabels:
      release: prometheus
```

2. **ServiceMonitor**

```yaml
metrics:
  serviceMonitor:
    enabled: true
    # optional: add Prometheus label selectors so your Prometheus instance can discover this ServiceMonitor
    additionalLabels:
      release: prometheus
```

You can verify the health of the Gateway scrape targets on the Prometheus status page:

![Prometheus status](https://github.com/user-attachments/assets/acf97ef7-ee4f-47e9-91d7-26b98f6969f6)

### VM

For VM deployments, configure a [static scrape target](https://prometheus.io/docs/prometheus/latest/configuration/configuration/#static_config) in your Prometheus configuration file pointing to the Gateway's metrics endpoint:

```yaml
scrape_configs:
  - job_name: twingate-gateway
    static_configs:
      - targets: ["<GATEWAY_HOST>:9090"]
```

Replace `<GATEWAY_HOST>` with the hostname or IP address of your Gateway VM.

## Alerting Rules

### Kubernetes

[`PrometheusRule`](https://github.com/prometheus-operator/prometheus-operator/blob/main/Documentation/api-reference/api.md#prometheusrule) is a Custom Resource Definition (CRD) provided by the Prometheus Operator. You should have [Prometheus Operator](https://prometheus-operator.dev/docs/getting-started/installation/) installed, to enable alerting rules.

Add the following configuration in your Gateway Helm chart `values.yaml` file:

```yaml
metrics:
  prometheusRule:
    enabled: true
    rules:
      # High error rate alerts
      - alert: TwingateGatewayHighHTTPErrorRate
        expr: |
          max_over_time(
            (sum by (code, method, type) (rate(twingate_gateway_http_requests_total{code=~"5[0-9][0-9]"}[5m])) > bool 0.8)[2m:30s]
          ) > 0
        for: 2m
        labels:
          severity: critical
        annotations:
          description: Gateway HTTP {{ $labels.code }} error rate is above 0.8 requests/sec over last 2 minutes for method={{ $labels.method }}, type={{ $labels.type }}.
```

> [!TIP]
> Example alert rules are provided as comments in the [values.yaml](https://github.com/Twingate/gateway/blob/b5b09997bf48581b72775539d7a84a3224054351/deploy/gateway/values.yaml#L172-L210). Uncomment and customize them as needed for your environment.

### VM

For VM deployments, you can define the same alerting rules directly in your [Prometheus alerting rules file](https://prometheus.io/docs/prometheus/latest/configuration/alerting_rules/):

```yaml
groups:
  - name: twingate-gateway
    rules:
      - alert: TwingateGatewayHighHTTPErrorRate
        expr: |
          max_over_time(
            (sum by (code, method, type) (rate(twingate_gateway_http_requests_total{code=~"5[0-9][0-9]"}[5m])) > bool 0.8)[2m:30s]
          ) > 0
        for: 2m
        labels:
          severity: critical
        annotations:
          description: Gateway HTTP {{ $labels.code }} error rate is above 0.8 requests/sec over last 2 minutes for method={{ $labels.method }}, type={{ $labels.type }}.
```

## Grafana Dashboard

<img alt="Grafana Dashboard" src="https://github.com/user-attachments/assets/a936e8c9-1084-4dcc-9745-fae058cfe70b" />

### Kubernetes

To enable Grafana dashboard, add the following configuration to your `values.yaml` file:

```yaml
metrics:
  grafanaDashboard:
    enabled: true
    labels:
      grafana_dashboard: "1"
```

This will create a `ConfigMap` discoverable by Grafana.

> [!TIP]
If your Grafana and Gateway are deployed in different namespaces, ensure that Grafana can search for dashboards across namespaces.
>
> For example, if you deployed Grafana using [Helm](https://github.com/grafana/helm-charts), update `sidecar.dashboards.searchNamespace` in the value file to include the namespace where the Gateway is deployed.

### VM

You can import the Grafana dashboard JSON directly from the [gateway Helm chart](https://github.com/Twingate/gateway/tree/main/deploy/gateway/dashboards). In Grafana, navigate to **Dashboards > New > Import** and upload or paste the JSON file.

## Metrics

The Gateway exposes the following metrics.

### Core Metrics

These metrics are available in all Gateway deployment modes.

#### TCP Connection

These metrics are collected when the client opens a TCP connection to the Gateway.

 | Name                                               | Type      | Description                                       |
 | -------------------------------------------------- | --------- | ------------------------------------------------- |
 | `twingate_gateway_tcp_connection_duration_seconds` | Histogram | Duration of client TCP connections in seconds     |
 | `twingate_gateway_tcp_connections_total`           | Counter   | Total number of client TCP connections processed  |
 | `twingate_gateway_active_tcp_connections`          | Gauge     | Number of currently active client TCP connections |

#### Twingate Client Authentication

Metrics captured when the client attempts to authenticate to the Gateway via HTTP CONNECT:

 | Name                                                  | Type      | Description                                                |
 | ----------------------------------------------------- | --------- | ---------------------------------------------------------- |
 | `twingate_gateway_client_authentication_total`        | Counter   | Total number of HTTP CONNECT authentication attempts       |
 | `twingate_gateway_client_connection_duration_seconds` | Histogram | Duration of HTTP CONNECT authentication attempt in seconds |

### Kubernetes Proxy Metrics

These metrics are specific to the Gateway proxying to a Kubernetes cluster.

#### HTTP Requests

These metrics are collected for every incoming HTTP request handled by the Gateway. The requests are labelled into three
types: HTTP, Websocket, and SPDY.

 | Name                                             | Type      | Description                              |
 | ------------------------------------------------ | --------- | ---------------------------------------- |
 | `twingate_gateway_http_active_requests`          | Gauge     | Number of currently active HTTP requests |
 | `twingate_gateway_http_request_duration_seconds` | Histogram | Latencies of HTTP requests in seconds    |
 | `twingate_gateway_http_request_size_bytes`       | Histogram | Size of incoming HTTP request in bytes   |
 | `twingate_gateway_http_requests_total`           | Counter   | Total number of HTTP requests processed  |
 | `twingate_gateway_http_response_size_bytes`      | Histogram | Size of outgoing HTTP response in bytes  |

#### Kubernetes API Server Requests

These metrics are collected when the Gateway send API requests to the upstream server (Kubernetes API server). The
requests are labelled into three types: HTTP, Websocket, and SPDY.

 | Name                                                   | Type      | Description                                                                                                                                                                                                                            |
 | ------------------------------------------------------ | --------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
 | `twingate_gateway_api_server_active_requests`          | Gauge     | Number of currently active requests from Gateway to API Server                                                                                                                                                                         |
 | `twingate_gateway_api_server_request_duration_seconds` | Histogram | Measures the initial HTTP request-response latency between Gateway and API Server in seconds. For HTTP streaming, WebSocket, and SPDY connections, this metric captures only the setup time and not the duration of the data transfer. |
 | `twingate_gateway_api_server_requests_total`           | Counter   | Total number of requests from Gateway to API Server processed                                                                                                                                                                          |

#### Recorded Sessions

 | Name                                                 | Type      | Description                              |
 | ---------------------------------------------------- | --------- | ---------------------------------------- |
 | `twingate_gateway_recorded_session_duration_seconds` | Histogram | Duration of WebSocket session in seconds |

### SSH Proxy Metrics

_Coming soon._

### Go Runtime & Process Metrics

The Gateway exports standard Go runtime (prefixed `go_...`) and process (prefixed `process_...`) metrics. These depend on the
platform and are not enumerated here.

### Scrape Metrics

These metrics are collected when Prometheus scrapes the Gateway's `/metrics` endpoint.

 | Name                                         | Type    | Description                                                         |
 | -------------------------------------------- | ------- | ------------------------------------------------------------------- |
 | `promhttp_metric_handler_errors_total`       | Counter | Total number of internal errors encountered by the promhttp handler |
 | `promhttp_metric_handler_requests_in_flight` | Gauge   | Current number of scrapes in progress                               |
 | `promhttp_metric_handler_requests_total`     | Counter | Total number of scrapes, partitioned by HTTP status code            |
