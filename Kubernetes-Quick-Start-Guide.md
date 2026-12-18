## Prerequisites

Before you begin, make sure you have:

- A Kubernetes cluster (v1.31+)
- A [Twingate](https://auth.twingate.com/signup) account with administrator privileges
- [Helm](https://helm.sh/docs/intro/install/) installed
- [`kubectl`](https://kubernetes.io/docs/tasks/tools/#kubectl) installed

We also recommend viewing a [demo overview](https://youtu.be/kLE9txLo8Kg?si=iUrjzFuILMwnWCVI&t=1038) of the user experience and setup process.

## Installation

The easiest way to install the Gateway for Kubernetes is using the [Twingate Kubernetes Operator](https://github.com/Twingate/kubernetes-operator).

### Step 1: Prepare your Twingate network

- Log in to your Twingate Admin console at `https://<network-name>.twingate.com`
- Choose the Remote Network for your Kubernetes cluster. The operator creates the Connector and the cluster's Resource in it. You can use an existing Remote Network, such as the one for the cluster's VPC, or create a new one:
  + To create one, navigate to Network tab > Remote Networks and click the "+ Remote Network" button.
  + Take note of the Remote Network ID from the URL: `https://<network-name>.twingate.com/networks/<remote-network-id>`.
- Create an API key:
  + Go to Settings > API (or navigate to `https://<network-name>.twingate.com/settings/api`)
  + Create a new API key with "Read, Write, & Provision" permissions
  + Save the API key securely - you won't be able to see it again

### Step 2: Install the Twingate Kubernetes Operator and the Gateway using Helm

- Create `values.yaml` with the following content:

```yaml
twingateOperator:
  apiKey: "<the API key from step 1>"
  network: "<network-name>"
  remoteNetworkId: "<the ID of the Remote Network from step 1>"

gateway:
  enabled: true  # Enable Gateway subchart
  twingate:
    network: <network-name>
  twingateOperator:
    # The Twingate Resource for the cluster's Kubernetes API server
    kubernetesResource:
      name: "My Kubernetes Cluster"
      alias: "my-k8s-cluster.int"
```

- Install the Twingate Kubernetes Operator:

```bash
helm upgrade twop oci://ghcr.io/twingate/helmcharts/twingate-operator --install --wait -f ./values.yaml
```

- Upon successful installation, you should see 2 pods created: one for the operator and one for the gateway.

```bash
$ kubectl get pods
NAME                                       READY   STATUS    RESTARTS   AGE
twop-gateway-857d66957f-8hbzx              1/1     Running   0          55s
twop-twingate-operator-6f5798f47c-kxnck    1/1     Running   0          55s
```

- There should be a `TwingateResource` created by the operator. This resource represents the Kubernetes API Server of the cluster.

```bash
$ kubectl get twingateresources
NAME                    ID                         DISPLAY NAME            ADDRESS                                ALIAS                AGE
twop-gateway-resource   UmVzb3VyY2U6Mjk2OTI1Mw==   My Kubernetes Cluster   kubernetes.default.svc.cluster.local   my-k8s-cluster.int   67s
```

- After a few moments, a Resource should be created and visible in Twingate Admin Console. Assign your user or group to the Resource.

- When a user connects to the Resource, Twingate forwards their authenticated identity to the Kubernetes cluster. As a result, you will need to configure Kubernetes RBAC using [`ClusterRoleBindings` or `RoleBindings`](https://kubernetes.io/docs/reference/access-authn-authz/rbac/) to authorize user actions based on this identity.

### Step 3: Install a connector

The Gateway is now installed but in order for Twingate Client to reach the Gateway, we need to install a Connector.

- Create `connector.yaml` with the following content:

```yaml
apiVersion: twingate.com/v1beta
kind: TwingateConnector
metadata:
  name: my-connector
spec:
  # Auto update the connector image every day
  imagePolicy:
    schedule: "0 0 * * *"
```

- Install the connector:

```bash
kubectl apply -f connector.yaml
```

- There should be a `TwingateConnector` created by the operator.

```bash
$ kubectl get twingateconnectors
NAME           ID                         DISPLAY NAME       AGE
my-connector   Q29ubmVjdG9yOjU0NzQ0MQ==   indigo-spoonbill   10s
```

- After a few moments, a connector should be created and visible in Twingate Admin Console.

### Step 4: Connect to the Kubernetes cluster via the Gateway

- Install the latest Twingate Client from the [Twingate website](https://twingate.com/download/).
  + Minimum Client version is 2025.175. Privileged Access is only available on macOS, Windows, and Linux platforms.

- In your client, you should see the "My Kubernetes Cluster" resource. Hovering the resource should show the "Sync Kubernetes Configuration" button.

<img width="531" alt="Screenshot 2025-06-26 at 3 34 48 PM" src="https://github.com/user-attachments/assets/8aa3e90a-8f5a-4524-8e4e-23a99c190c7b" />


- Click the button. A new `twingate-my-kubernetes-cluster` context will be added to your `~/.kube/config` file.

- Now you can connect to the cluster using the new context. You should see your Twingate username and the groups that allow you to access to the "My Kubernetes Cluster" resource.

```bash
$ kubectl --context twingate-my-kubernetes-cluster auth whoami
ATTRIBUTE   VALUE
Username    minhtu@twingate.com
Groups      [Everyone twingate:authenticated system:authenticated]
```

Congratulations! You have successfully set up Kubernetes access via the Gateway.
