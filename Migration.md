This page documents breaking changes between Gateway releases and how to upgrade.


# 0.21 to 0.22

This release replaces the annotation-based install with Twingate Custom Resources. In 0.21, the [Gateway Helm chart](https://github.com/Twingate/gateway/pkgs/container/helmcharts%2Fgateway) annotated the Gateway Service and the Twingate Operator created resources from those annotations. In 0.22, the chart renders the Custom Resources directly (`TwingateGateway`, `TwingateCertificateAuthority`, and an optional `TwingateResource` of type `Kubernetes` for the cluster's API server) and the operator reconciles them. The chart is now the source of truth, so your `values.yaml` changes accordingly.

> [!IMPORTANT]
> This migration applies only if you install the Gateway together with the Twingate Operator and enable the in-cluster Kubernetes resource. A standalone Gateway install (without the operator) did not involve adding `twingate.resource.*` annotations, so no changes are needed. This release requires [Twingate Operator](https://github.com/Twingate/kubernetes-operator) v2; upgrade the operator before the Gateway, following the operator's [Migration v1 to v2](https://github.com/Twingate/kubernetes-operator/wiki/Migration-v1-to-v2) guide.

## Breaking change

In `values.yaml`, the `twingate.resource.*` values have been removed. Move your configuration to `twingateOperator.gateway.*` and `twingateOperator.kubernetesResource.*`:

- `twingate.resource.enabled` splits into two toggles: `twingateOperator.gateway.enabled` renders the Gateway, and `twingateOperator.kubernetesResource.enabled` renders the in-cluster Kubernetes resource. Enabling the Kubernetes resource requires `twingateOperator.gateway.enabled=true`.
- The `resource.twingate.com/*` annotations under `twingate.resource.extraAnnotations` are replaced by fields under `twingateOperator.kubernetesResource`. Any `TwingateResource` spec field passes through directly, including `name` (formerly the `resource.twingate.com/name` annotation), `alias` (formerly `resource.twingate.com/alias`), and others such as `securityPolicyId`.

## Update your values

The examples below use the Gateway chart's own `values.yaml`. If you install the Gateway as a subchart of the Twingate Operator, these values are nested under the `gateway:` key; see the operator's [Migration v1 to v2](https://github.com/Twingate/kubernetes-operator/wiki/Migration-v1-to-v2) guide.

Before (0.21):

```yaml
twingate:
  network: "<network-name>"
  resource:
    enabled: true
    extraAnnotations:
      resource.twingate.com/name: "My Kubernetes Cluster"
      resource.twingate.com/alias: "my-k8s-cluster.int"
```

After (0.22):

```yaml
twingate:
  network: "<network-name>"

twingateOperator:
  gateway:
    enabled: true
  kubernetesResource:
    enabled: true
    name: "My Kubernetes Cluster"
    alias: "my-k8s-cluster.int"
```

The in-cluster `TwingateResource` keeps the name `<release>-gateway-resource`, so existing `TwingateResourceAccess` references continue to resolve after the upgrade.
