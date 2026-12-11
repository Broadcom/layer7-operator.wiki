# Deploy the Layer7 Operator with Helm
The Layer7 Operator can be installed with [Helm](https://helm.sh/). This is the recommended option if you already manage your cluster workloads with Helm. The chart source lives in the [Operator repository](https://github.com/CAAPIM/layer7-operator/tree/main/charts/layer7-operator) and is published as an OCI artifact to the Broadcom Artifactory Helm registry (`oci://layer7.packages.broadcom.com/charts/layer7-operator`). The previous `https://caapim.github.io/layer7-operator/` Helm repository is no longer used for new releases, so `helm repo add` is not required.

## Index
* [Requirements](#requirements)
* [Install cert-manager](#install-cert-manager)
* [Login to the Broadcom Artifactory registry](#login-to-the-broadcom-artifactory-registry)
* [Install the Layer7 Operator](#install-the-layer7-operator)
* [Watch specific namespaces](#watch-specific-namespaces)
* [Configuration](#configuration)
    * [Common values](#common-values)
    * [Using an existing webhook certificate](#using-an-existing-webhook-certificate)
    * [Private registries](#private-registries)
    * [Operator OpenTelemetry metrics](#operator-opentelemetry-metrics)
    * [Behind a proxy](#behind-a-proxy)
* [Upgrade](#upgrade)
* [Uninstall](#uninstall)

## Requirements
- A Kubernetes cluster and cluster privileges to install (the chart creates cluster-scoped RBAC and webhook configurations).
- [Helm](https://helm.sh/docs/intro/install/) >= 3.8 (OCI registry support)
- Access to the Broadcom Artifactory Helm registry, see [Login to the Broadcom Artifactory registry](#login-to-the-broadcom-artifactory-registry).
- [cert-manager](https://cert-manager.io/) — required for the Operator's Validating and Mutating Webhooks (unless you supply your own TLS secret, see [Using an existing webhook certificate](#using-an-existing-webhook-certificate)).

## Install cert-manager
If you don't already have cert-manager in the cluster, install it. There are additional options [here](https://cert-manager.io/docs/installation/).
```
kubectl apply -f https://github.com/cert-manager/cert-manager/releases/download/v1.20.0/cert-manager.yaml
```

_**Note: Wait until all cert-manager resources are ready before continuing.**_
```
kubectl get all -n cert-manager
```

## Login to the Broadcom Artifactory registry
The chart is hosted in the Broadcom Artifactory Helm registry and requires authentication. See [Downloading APIM Artifacts from Broadcom Artifactory](https://techdocs.broadcom.com/us/en/ca-enterprise-software/layer7-api-management/overview/apim/downloading-apim-artifacts-from-broadcom-artifactory.html) for how to obtain a registry token (or an API key for CI/CD use).
```
helm registry login layer7.packages.broadcom.com -u <email> -p <registry-token>
```

## Install the Layer7 Operator
Install the Operator directly from the OCI registry, there is no `helm repo add`/`helm repo update` step:
```
helm upgrade -i layer7-operator oci://layer7.packages.broadcom.com/charts/layer7-operator -n layer7-operator-system --create-namespace
```
To pin a chart version (chart `0.3.0` installs Operator `v1.3.1`):
```
helm upgrade -i layer7-operator oci://layer7.packages.broadcom.com/charts/layer7-operator --version 0.3.0 -n layer7-operator-system --create-namespace
```

Watch for the Layer7 Operator pod to be ready:
```
kubectl get all -n layer7-operator-system
```

By default the Operator watches **all** namespaces for Layer7 custom resources (`gateway`, `repository`, `l7statestore`, etc.).

## Watch specific namespaces
To restrict the Operator to specific namespaces, set `managedNamespaces`:
```
helm upgrade -i layer7-operator oci://layer7.packages.broadcom.com/charts/layer7-operator \
  -n layer7-operator-system --create-namespace \
  --set 'managedNamespaces={ns1,ns2,ns3}'
```
Or with a values file:
```
managedNamespaces:
- ns1
- ns2
- ns3
```
```
helm upgrade -i layer7-operator oci://layer7.packages.broadcom.com/charts/layer7-operator \
  -n layer7-operator-system --create-namespace -f values.yaml
```

## Configuration
Values can be supplied with `--set` or a values file (`-f values.yaml`). The full list of parameters is documented in the [chart README](https://github.com/CAAPIM/layer7-operator/blob/main/charts/layer7-operator/README.md). The most commonly used values are below.

### Common values
| Value | Description | Default |
| ----- | ----------- | ------- |
| `managedNamespaces` | Namespaces the Operator manages. Empty = all namespaces. | `[""]` |
| `replicas` | Number of Operator replicas (leader election). | `1` |
| `image.registry` | Operator image registry. | `docker.io` |
| `image.repository` | Operator image repository. | `caapim/layer7-operator` |
| `image.tag` | Operator image tag. | `v1.3.1` |
| `image.pullPolicy` | Image pull policy. | `IfNotPresent` |
| `image.pullSecrets` | Image pull secrets for private registries. | `[]` |
| `webhook.enabled` | Create Validating and Mutating webhook configurations. | `true` |
| `webhook.tls.certmanager.enabled` | Use cert-manager to issue the webhook certificate. | `true` |
| `webhook.tls.existingTlsSecret` | Use an existing `kubernetes.io/tls` secret instead of cert-manager. | `webhook-cert-secret` |
| `resources` | Operator container resource requests/limits. | `100m`/`64Mi` … `500m`/`512Mi` |
| `args` | Operator container arguments (`--zap-log-level=10` increases verbosity). | see chart |
| `otel.enabled` | Enable OpenTelemetry metrics for the Operator. | `false` |
| `proxy.httpProxy` / `httpsProxy` / `noProxy` | Proxy configuration. | `nil` |

### Using an existing webhook certificate
If you don't use cert-manager, disable it and provide your own `kubernetes.io/tls` secret for the webhooks:
```
webhook:
  enabled: true
  tls:
    certmanager:
      enabled: false
    existingTlsSecret: my-webhook-tls-secret
```

### Private registries
To pull the Operator image from a private registry, create an image pull secret in the Operator namespace and reference it:
```
image:
  registry: my-registry.example.com
  repository: caapim/layer7-operator
  tag: v1.3.1
  pullSecrets:
    - my-registry-credentials
```

### Operator OpenTelemetry metrics
The Operator can emit its own metrics to an OpenTelemetry collector:
```
otel:
  enabled: true
  otlpEndpoint: otel-collector.observability:4317
  metricPrefix: layer7_
```

### Behind a proxy
```
proxy:
  httpProxy: http://proxy.example.com:3128
  httpsProxy: http://proxy.example.com:3128
  noProxy: .svc,.cluster.local,10.0.0.0/8
  caBundle:
    enabled: true
    create: true
    pem: |+
      -----BEGIN CERTIFICATE-----
      ...
      -----END CERTIFICATE-----
```

## Upgrade
Helm installs the CRDs in the chart's `crds/` directory on first install only. `helm upgrade` does **not** update them, so new or changed fields in a newer chart (for example `spec.app.gemfire` and `spec.app.kubernetesGateway` in Operator v1.3.1) are not available until you apply the CRDs yourself.

1. Make sure you are logged in to the registry, see [Login to the Broadcom Artifactory registry](#login-to-the-broadcom-artifactory-registry).
2. Pull the chart version you are upgrading to and apply its CRDs:
```
helm pull oci://layer7.packages.broadcom.com/charts/layer7-operator --version <chart-version> --untar --untardir /tmp/layer7-operator-chart
kubectl apply --server-side --force-conflicts -f /tmp/layer7-operator-chart/layer7-operator/crds/
```
3. Upgrade the release:
```
helm upgrade layer7-operator oci://layer7.packages.broadcom.com/charts/layer7-operator --version <chart-version> -n layer7-operator-system
```

Chart `0.3.0` (Operator `v1.3.1`) also adds RBAC for `gateway.networking.k8s.io` resources (`gateways`, `httproutes`, `tlsroutes`, `backendtlspolicies`) and read access to `replicasets`. These are applied by `helm upgrade`, no manual step is needed.

### Migrating from the gh-pages Helm repository
If you previously installed with `helm repo add layer7-operator https://caapim.github.io/layer7-operator/`, remove it and upgrade from the OCI registry. Your existing release is reused:
```
helm repo remove layer7-operator
```
Then follow the steps above.

## Uninstall
```
helm uninstall layer7-operator -n layer7-operator-system
```
If you installed cert-manager for the Operator and no longer need it:
```
kubectl delete -f https://github.com/cert-manager/cert-manager/releases/download/v1.20.0/cert-manager.yaml
```

[Back to Home](./Home.md)
