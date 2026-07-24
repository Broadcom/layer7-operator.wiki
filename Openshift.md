# Layer7 Operator on OpenShift
The Layer7 Operator is available on [OperatorHub](https://operatorhub.io/operator/layer7-operator) and can be installed on OpenShift using the [Operator Lifecycle Manager (OLM)](https://olm.operatorframework.io/), which is built into OpenShift. This is the recommended way to run the Operator on OpenShift because OLM handles installation, upgrades and dependency management for you.

You can also install the Operator on OpenShift with [Helm](./Deploy-with-Helm) or with the `kubectl`/`oc` bundle manifests described in [Deploy the Layer7 Operator](./Deploy-the-Layer7-Operator).

## Index
* [Prerequisites](#prerequisites)
* [Install from the OpenShift web console](#install-from-the-openshift-web-console)
* [Install with OLM on upstream Kubernetes](#install-with-olm-on-upstream-kubernetes)
* [Security Context Constraints](#security-context-constraints)
* [Next steps](#next-steps)

## Prerequisites
- An OpenShift cluster and an account with permission to install Operators (typically `cluster-admin`).
- OLM is included with OpenShift. For upstream Kubernetes clusters you must [install OLM](https://olm.operatorframework.io/docs/getting-started/) first.

## Install from the OpenShift web console
1. Log in to the OpenShift web console as a user with the `cluster-admin` role.
2. Navigate to **Operators → OperatorHub**.
3. Search for **Layer7 Operator**.
4. Select it and click **Install**.
5. On the **Install Operator** page choose an installation mode and namespace:
    * **All namespaces on the cluster (default)** — the Operator watches every namespace for Layer7 custom resources. This is the equivalent of the cluster-wide (`cw-bundle`) deployment and is recommended in most cases.
    * **A specific namespace on the cluster** — the Operator only watches the namespace it is installed into.
6. Click **Install** and wait for the Operator to report **Succeeded** under **Operators → Installed Operators**.

Once installed, you can create `Gateway`, `Repository` and `L7StateStore` custom resources from **Installed Operators → Layer7 Operator**, or with `oc apply`. Continue with the [Getting Started](./Getting-Started#create-a-repository) guide from the *Create a Repository* step.

## Install with OLM on upstream Kubernetes
On a non-OpenShift cluster that has OLM installed, you can install directly from OperatorHub.io:
```
kubectl create -f https://operatorhub.io/install/layer7-operator.yaml
```
This creates a `Subscription` in the `operators` namespace. Watch for the Operator to become ready:
```
kubectl get csv -n operators
```

## Security Context Constraints
The Container Gateway and the Operator run as a non-root user. The default `restricted` Security Context Constraint (SCC) is sufficient for the Operator and for Gateways deployed by it. If you customize the Gateway `podSecurityContext`/`containerSecurityContext` (see the [Gateway Custom Resource](./Gateway-Custom-Resource)), make sure the values you set are permitted by the SCC assigned to the Gateway's service account.

## Next steps
* [Getting Started](./Getting-Started) — deploy your first Gateway
* [Gateway Custom Resource](./Gateway-Custom-Resource)
* [Repository Custom Resource](./Repository-Custom-Resource)

[Back to Home](./Home.md)
