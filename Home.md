# Overview
The Layer7 Gateway Operator, built using the [Operator SDK](https://github.com/operator-framework/operator-sdk) covers all aspects of deploying, maintaining and upgrading Layer7 API Gateways in Kubernetes. The Layer7 Operator is exclusive to Kubernetes and utilizes the Container Gateway with specific emphasis on running in Ephemeral mode (without an external MySQL policy database).

The Layer7 Operator manages the following Custom Resources
* Gateway
  * Represents the Layer7 API Gateway
* Repository
  * Represents a Git or File repository
