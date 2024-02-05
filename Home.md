# Layer7 Operator
The Layer7 Operator, built using the [Operator SDK](https://github.com/operator-framework/operator-sdk) covers all aspects of deploying, maintaining and upgrading Layer7 API Gateways in Kubernetes. The Layer7 Operator is exclusive to Kubernetes and utilizes the Container Gateway with specific emphasis on running in Ephemeral mode (without an external MySQL policy database).

The Layer7 Operator manages the following Custom Resources
* [Gateway](./Gateway-Custom-Resource)
  * Represents the Layer7 API Gateway
* [Repository](./Repository-Custom-Resource)
  * Represents a Git or File repository
* [L7Portal (alpha)](./Portal-Custom-Resource)
  * Integrate a Layer7 Developer Portal
* [L7Api (alpha)](./API-Custom-Resource)
  * Represents a Layer7 API

## Prerequisites
- [Kubernetes](https://techdocs.broadcom.com/us/en/ca-enterprise-software/layer7-api-management/api-gateway/congw-11-0/release-notes_cgw/requirements-and-compatibility.html#concept.dita_req_comp_refresh_gw10cr2_platforms)
- Gateway v10/11.x License (can be requested via [support](https://support.broadcom.com))
- [cert-manager](https://cert-manager.io/) if using cluster install

## Index
* [Getting Started](./Getting-Started)
* [Gateway](./Gateway-Custom-Resource)
* [Repository](./Repository-Custom-Resource)
* [L7Portal](./Portal-Custom-Resource)
* [L7Api](./API-Custom-Resource)
* [Additional Examples](https://github.com/CAAPIM/layer7-operator/tree/main/example)

## Compatibility Matrix
The Layer7 Operator graphman client is strongly typed, meaning changes to the Graphman Schema can cause breaking changes between versions of the Operator/Gateways.

| Operator Version    | Gateway Versions
| ------------------- | ---------------------------------------------
| `v1.0.5`            | `10.1.00_CR4, 11.0.00_CR2`
| `v1.0.4`            | `10.1.00_CR3, 11.0.00_CR1`

The guides in this documentation assume that you have access to a Kubernetes Cluster. These [examples](https://github.com/CAAPIM/layer7-operator/tree/main/example) have a [Kind (Kubernetes in Docker)](https://kind.sigs.k8s.io/) option if you have access to a Docker Engine.

### Deployment Types

#### Application Level
- Database Backed Gateway Clusters
- Embedded Derby Database (Ephemeral) Gateways

#### Custom Resources
- Gateway
- Repository
- L7Api
- L7Portal


#### Features
- Gateway Helm Chart feature parity (no sample mysql/hazelcast/influxdb/grafana deployments)
- Graphman Integration
- Git Integration for Graphman Repositories
  - Dynamic updates
  - Static (bootstrap) updates
- Dynamic Volumes for existing Kubernetes Configmaps/Secrets.
- Dynamic Volumes for CSI Secret Volumes.
- Application level port configuration
- Dedicated Service for access to Policy Manager/Gateway management services (when an external MySQL database is present).
- External Secrets
- OpenTelemetry Integration [(see examples)](https://github.com/CAAPIM/layer7-operator/tree/main/example)


#### Portal Integration (alpha)
The L7Portal controller is responsible for synchronizing Portal Managed APIs, the API Controller is responsible for applying those to target Gateway Deployments.

This integration handles CRUD on an individual API basis, the relationship between APIs and Gateways is deploymentTag.

There is a pre-configured example with an existing Portal Tenant containing 3 Portal APIs. To create your own update the [l7Portal CR]((./config/samples/security_v1alpha1_l7portal.yaml))
1. Create the Portal Enrolment bundle
  - kubectl create secret generic graphman-portal-bootstrap-bundle --from-file=./example/base/resources/secrets/bundles/portal-integration.json 
2. Apply the portal gateway [here](./example/gateway/portal-gateway.yaml)
  - kubectl apply -f ./example/gateway/portal-gateway.yaml
3. Apply the l7portal CR [here](./config/samples/security_v1alpha1_l7portal.yaml)
  - kubectl apply -f ./config/samples/security_v1alpha1_l7portal.yaml