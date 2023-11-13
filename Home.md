# Overview
The Layer7 Gateway Operator, built using the [Operator SDK](https://github.com/operator-framework/operator-sdk) covers all aspects of deploying, maintaining and upgrading Layer7 API Gateways in Kubernetes. The Layer7 Operator is exclusive to Kubernetes and utilizes the Container Gateway with specific emphasis on running in Ephemeral mode (without an external MySQL policy database).

The Layer7 Operator manages the following Custom Resources
* [Gateway](./Gateway-Custom-Resource)
  * Represents the Layer7 API Gateway
* [Repository](./Repository-Custom-Resource)
  * Represents a Git or File repository
* [L7Portal (alpha)](https://github.com/CAAPIM/layer7-operator/blob/main/docs/l7portals.md)
  * Integrate a Layer7 Developer Portal
* [L7Api (alpha)](https://github.com/CAAPIM/layer7-operator/blob/main/docs/l7apis.md)
  * Represents a Layer7 API

# Pre-requisites
To get started with the Layer7 API Gateway and Repositories you will need a Gateway License that corresponds to the major version of the Gateway that you are using.
* These examples use Gateway v11.x which requires a Gateway v11.x License.
  * Licenses can be requested via [support](https://support.broadcom.com).

The guides in this documentation assume that you have access to a Kubernetes Cluster. These [examples](https://github.com/CAAPIM/layer7-operator/tree/main/example) have a [Kind (Kubernetes in Docker)](https://kind.sigs.k8s.io/) option if you have access to a Docker Engine.
* [Supported Kubernetes Versions](https://techdocs.broadcom.com/us/en/ca-enterprise-software/layer7-api-management/api-gateway/congw-11-0/release-notes_cgw/requirements-and-compatibility.html#concept.dita_req_comp_refresh_gw10cr2_platforms)

## Index
* [Quickstart](./Quickstart)
  * Deploy the Layer7 Operator
    * View the Layer7 Operator logs
  * Create a Repository
    * Defining a Repository
  * Deploy a Layer7 API Gateway
    * Inspect Gateways
    * Connect to your Gateway
  * Uninstall

* Operator Configuration
  * Deployment modes
  * Openshift
* [Orchestrating Layer7]
  * [Gateway](./Gateway-Custom-Resource)
  * [Repository](./Repository-Custom-Resource)
  * [L7Portal]
  * [L7Api]
* Advanced Topics
