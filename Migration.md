This page documents breaking changes between Gateway releases and how to upgrade.


# 0.21 to 0.22

This release changes the [Gateway Helm chart](https://github.com/Twingate/gateway/pkgs/container/helmcharts%2Fgateway). The chart no longer annotates the Gateway Service to have the Twingate Operator create a resource on your behalf. Instead, the chart renders Twingate Custom Resources directly (`TwingateGateway`, `TwingateCertificateAuthority`, and an optional `TwingateResource` of type `Kubernetes` for the cluster's API server), which the operator then reconciles to the Twingate backend. The chart is now the source of truth for these objects.

The in-cluster Kubernetes resource is now decoupled from the Gateway itself. In 0.21, the in-cluster `TwingateResource` was created as a side effect of annotating the Gateway Service. In 0.22, it is an independent opt-in: leave `twingateOperator.kubernetesResource.enabled=false` to deploy the Gateway on its own (for example, to front web app resources) without exposing your Kubernetes cluster.

> [!NOTE]
> This migration applies if you install the Gateway together with the Twingate Operator and enable the in-cluster Kubernetes resource. A standalone Gateway install (without the operator) did not use `twingate.resource.*`, so no changes are needed.

> [!IMPORTANT]
> This release requires [Twingate Operator](https://github.com/Twingate/kubernetes-operator) v2, which provides the `twingate.com/v1beta` CRDs. Upgrade the operator before upgrading the Gateway. See the operator's [Migration v1 to v2](https://github.com/Twingate/kubernetes-operator/wiki/Migration-v1-to-v2) guide for the upgrade steps.

## Breaking change

In `values.yaml`, the `twingate.resource.*` values have been removed. Move your configuration to `twingateOperator.gateway.*` and `twingateOperator.kubernetesResource.*`.

| 0.21 | 0.22 |
| --- | --- |
| `twingate.resource.enabled` | `twingateOperator.gateway.enabled` plus `twingateOperator.kubernetesResource.enabled` |
| `twingate.resource.extraAnnotations."resource.twingate.com/name"` | `twingateOperator.kubernetesResource.name` |
| `twingate.resource.extraAnnotations."resource.twingate.com/alias"` | `twingateOperator.kubernetesResource.alias` |

`twingateOperator.kubernetesResource.enabled=true` requires `twingateOperator.gateway.enabled=true`.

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
