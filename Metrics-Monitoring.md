# Overview

Twingate Kubernetes Access Gateway exports a comprehensive suite of Prometheus metrics and `PrometheusRule` alerts. You
can scrape these metrics with Prometheus (via the Prometheus Operator) and visualize them in Grafana to monitor Gateway
performance, usage patterns and session recording.

## Installation

### Prerequisites

- All prerequisites listed
  in [Quick Start Guide](https://github.com/Twingate/kubernetes-access-gateway/wiki/Quick-Start-Guide#prerequisites)
- [Prometheus Operator](https://prometheus-operator.dev/docs/getting-started/installation/) installed

### Enabling Metrics Scraping

There are two ways to enable metrics scraping. You define either [
`PodMonitor`](https://github.com/prometheus-operator/prometheus-operator/blob/main/Documentation/api-reference/api.md#monitoring.coreos.com/v1.PodMonitor)
or [
`ServiceMonitor`](https://github.com/prometheus-operator/prometheus-operator/blob/main/Documentation/api-reference/api.md#servicemonitor)
configuration in your Gateway Helm chart `values.yaml`:

> [!WARNING]  
> Do not enable both `PodMonitor` and `ServiceMonitor` at the same time! You might get duplicated metrics.

1. [**PodMonitor**](https://github.com/Twingate/kubernetes-access-gateway/blob/331962b5b6f009901c0059c8933e48a2c9dec389/deploy/gateway/values.yaml#L138-L147)

```yaml
metrics:
  podMonitor:
    enabled: true
    # optional: add Prometheus label selectors so your Prometheus instance can discover this PodMonitor
    additionalLabels:
      release: prometheus
```

2. [**ServiceMonitor**](https://github.com/Twingate/kubernetes-access-gateway/blob/331962b5b6f009901c0059c8933e48a2c9dec389/deploy/gateway/values.yaml#L149-L158)

```yaml
metrics:
  serviceMonitor:
    enabled: true
    # optional: add Prometheus label selectors so your Prometheus instance can discover this ServiceMonitor
    additionalLabels:
      release: prometheus
```

> [!NOTE]  
> If you install the Gateway as a subchart (e.g. via the Twingate Operator), you may need to nest the `metrics` field
> under the subchart’s name (`kubernetes-access-gateway`).

### Enabling the Built‐in Grafana Dashboard

To enable the pre-built Grafana dashboard, add the following configuration to your `values.yaml` file:

```yaml
metrics:
  grafanaDashboard:
    enabled: true
    labels:
      grafana_dashboard: "1"
```

### Enabling PrometheusRule Alerts

To enable alerting rules, add the following configuration to your `values.yaml` file:

```yaml
metrics:
  prometheusRule:
    enabled: true
    rules:
      # High error rate alerts
      -   alert: TwingateGatewayHighHTTPErrorRate
          expr: |
              max_over_time(
                (sum by (code, method, type) (rate(twingate_gateway_http_requests_total{code=~"5[0-9][0-9]"}[5m])) > bool 0.8)[2m:30s]
              )
          for: 2m
          labels:
              severity: critical
          annotations:
              description: Twingate Gateway HTTP {{ $labels.code }} error rate is above 0.8 requests/sec over last 2 minutes for method={{ $labels.method }}, type={{ $labels.type }}.

      -   alert: TwingateGatewayHighAPIServerErrorRate
          expr: |
              max_over_time(
                (sum by (code, method, type) (rate(twingate_gateway_api_server_requests_total{code=~"5[0-9][0-9]"}[5m])) > bool 0.8)[2m:30s]
              )
          for: 2m
          labels:
              severity: critical
          annotations:
              description: Twingate Gateway API Server {{ $labels.code }} error rate is above 0.8 requests/sec over the last 2 minutes for method={{ $labels.method }}, type={{ $labels.type }}.

      # Authentication failures
      -   alert: TwingateGatewayHighAuthenticationFailures
          expr: |
              (
                sum(rate(twingate_gateway_client_authentication_total{code!="200"}[5m])) /
                sum(rate(twingate_gateway_client_authentication_total[5m]))
              ) > 0.1
          for: 2m
          labels:
              severity: warning
          annotations:
              description: Twingate Gateway authentication failure rate is {{ $value | humanizePercentage }} over the last 2 minutes.
```

## Exposed Metrics and Alerts

### Prometheus HTTP Endpoint

These metrics are collected when Prometheus scrapes the Gateway’s `/metrics` endpoint.

 Name                                       | Type    | Description                                                         
--------------------------------------------|---------|---------------------------------------------------------------------
 promhttp_metric_handler_errors_total       | Counter | Total number of internal errors encountered by the promhttp handler 
 promhttp_metric_handler_requests_in_flight | Gauge   | Current number of scrapes in progress                               
 promhttp_metric_handler_requests_total     | Counter | Total number of scrapes, partitioned by HTTP status code            


### Build Information

 Name                        | Type  | Description                                                       
-----------------------------|-------|-------------------------------------------------------------------
 twingate_gateway_build_info | Gauge | Constant value 1, labeled by version, goversion, goos, and goarch 


### Client HTTP Requests

These metrics are collected for every incoming HTTP request handled by Gateway. The requests are labelled into three
types: HTTP, Websocket, and SPDY, which are the protocols supported by the Kubernetes API server.

 Name                                           | Type      | Description                              
------------------------------------------------|-----------|------------------------------------------
 twingate_gateway_http_active_requests          | Gauge     | Number of currently active HTTP requests 
 twingate_gateway_http_request_duration_seconds | Histogram | Latencies of HTTP requests in seconds    
 twingate_gateway_http_request_size_bytes       | Histogram | Size of incoming HTTP request in bytes   
 twingate_gateway_http_requests_total           | Counter   | Total number of HTTP requests processed  
 twingate_gateway_http_response_size_bytes      | Histogram | Size of outgoing HTTP response in bytes  


### Kubernetes API Server Requests

These metrics are collected when the Gateway send API requests to the upstream server (Kubernetes API server). The
requests are labelled into three types: HTTP, Websocket, and SPDY, which are the protocols supported by the Kubernetes
API server.

 Name                                                 | Type      | Description                                                                                                                                                                                                                            
------------------------------------------------------|-----------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
 twingate_gateway_api_server_active_requests          | Gauge     | Number of currently active requests from Gateway to API Server                                                                                                                                                                         
 twingate_gateway_api_server_request_duration_seconds | Histogram | Measures the initial HTTP request-response latency between Gateway and API Server in seconds. For HTTP streaming, WebSocket, and SPDY connections, this metric captures only the setup time and not the duration of the data transfer. 
 twingate_gateway_api_server_requests_total           | Counter   | Total number of requests from Gateway to API Server processed                                                                                                                                                                          


### Recorded Sessions

 Name                                               | Type      | Description                              
----------------------------------------------------|-----------|------------------------------------------
 twingate_gateway_recorded_session_duration_seconds | Histogram | Duration of WebSocket session in seconds 


### TCP Connection Metrics

These metrics are collected when the client opens a TCP connection to the Gateway.

 Name                                             | Type      | Description                                       
--------------------------------------------------|-----------|---------------------------------------------------
 twingate_gateway_tcp_connection_duration_seconds | Histogram | Duration of client TCP connections in seconds     
 twingate_gateway_tcp_connections_total           | Counter   | Total number of client TCP connections processed  
 twingate_gateway_active_tcp_connections          | Gauge     | Number of currently active client TCP connections 


### Authentication (HTTP Connect)

Metrics captured when client attempts to authenticate to Gateway via HTTP CONNECT:

 Name                                                | Type      | Description                                                
-----------------------------------------------------|-----------|------------------------------------------------------------
 twingate_gateway_client_authentication_total        | Counter   | Total number of HTTP CONNECT authentication attempts       
 twingate_gateway_client_connection_duration_seconds | Histogram | Duration of HTTP CONNECT authentication attempt in seconds 


### Go Runtime & Process Metrics

We also expose standard Go runtime (prefixed `go_...`) and process (prefixed `process_...`) metrics. These depend on the
platform and are not enumerated here.


### PrometheusRule Alerts

| Rule                                      | Description                                                                                                                                  |
|-------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------|
| TwingateGatewayHighHTTPErrorRate          | Trigger when HTTP request to Gateway has a high 5XX status code rate above 0.8 requests per second for over 2 minutes.                       |
| TwingateGatewayHighAPIServerErrorRate     | Trigger when request from Gateway to Kubernetes API server has a high 5XX status code rate above 0.8 requests per second for over 2 minutes. |
| TwingateGatewayHighAuthenticationFailures | Trigger when the authentication failure rate (any status code other than 200) is above 10% for over 2 minutes                                |
