# Repository Custom Resource
This section contains more contextual information about the Repository Custom Resource.

## API Docs
* [Repository](https://github.com/CAAPIM/layer7-operator/blob/main/docs/repository.md)

## Index
* [Overview](#overview)
* [Basic Repository](#basic-repository)
* [Authentication](#license)
    * [HTTP Basic](#management-configuration)
    * [SSH](#bootstrap-script)
* [Encryption](#init-containers)
* [Git Repository](#gateway-bundles)
* [File](#gateway-application-ports)

## Overview
The Repository Controller reconciles external Git repositories (or bundles that can be downloaded via HTTP; e.g. like might be stored in a solution like Artifactory) with the Layer7 Operator. The Repository Controller is responsible for ensuring that the latest commit is always available to be applied to Gateways via [repository references](https://github.com/CAAPIM/layer7-operator/wiki/Gateway-Custom-Resource#repository-references). Repositories must contain valid graphman bundles in json format.

### Limitations for Static Repositories
The Repository Controller compresses downloaded repositories and stores them as Kubernetes Secrets. These secrets are then mounted to the graphman-static-init container and bootstrapped to the container gateway before it starts.
- If a compressed repository is greater than 1mb in size (compressed)
  - A Kubernetes secret will not be created
    - Credentials will be passed to the graphman-static-init container and it will attempt to clone the repository and bootstrap the contents to the container gateway before it starts
      - Every Gateway Pod will do this creating a direct dependency on the Git repo
      - The graphman-static-init container only supports http authentication and git types.
### Recommendation
- If you have large policy repositories or need to load aars/jars/additional configuration use an initContainer to bootstrap the configuration to your Gateway. This is also the recommended approach for the Gateway Helm Chart, examples can be found [here](https://github.com/Layer7-Community/Utilities/tree/main/gateway-init-container-examples)

### Alternative
- Gateway Repository References that are of type dynamic make use of an ephemeral filesystem and do not have size limitations. 

## Basic Repository
We provide 4 basic repositories [here](https://github.com/CAAPIM/layer7-operator/tree/main/example/repositories) that are used throughout our examples.

Here is a simple representation of how to configure [this](https://github.com/Gazza7205/l7GWMyFramework) Repository that is hosted on github.com

Config (branch)
```
apiVersion: security.brcmlabs.com/v1
kind: Repository
metadata:
  name: l7-gw-myapis
spec:
  type: git
  enabled: true
  endpoint: https://github.com/Gazza7205/l7GWMyAPIs
  branch: main
  auth: {}
```

### Note
This config references the main branch. This means that whenever that branch is updated the repository will be reconciled. In production environments we recommend using tags/releases which are static, this avoids unintentional updates that may have unintended consequences.

Config (tag)
```
apiVersion: security.brcmlabs.com/v1
kind: Repository
metadata:
  name: l7-gw-myapis
spec:
  type: git
  enabled: true
  endpoint: https://github.com/Gazza7205/l7GWMyAPIs
  tag: 1.0.0
  auth: {}
```

Config (file repository)
```
apiVersion: security.brcmlabs.com/v1
kind: Repository
metadata:
  name: file-repository
spec:
  type: http
  enabled: true
  endpoint: https://myfileserver/implodedbundle.tar.gz 
  auth: {}
```


[Back to Index](#index)


## Authentication
There are two authentication types available for Git repositories and one for http repositories.

Config - Read more [here](https://github.com/CAAPIM/layer7-operator/blob/feature_updates/docs/repository.md#repositoryspecauth)

### Git Repositories
* Basic
    * Credentials can be provided directly in the repository custom resource, we recommend you use an existing Kubernetes Secret. It will need to contain the following keys. An example can be found [here](https://github.com/CAAPIM/layer7-operator/blob/feature_updates/example/base/resources/secrets/repository/graphman-repository-secret.env)

```
USERNAME
TOKEN
```
A more detailed example can be found [here](https://github.com/CAAPIM/layer7-operator/tree/main/example/repositories/auth/basic)

Repository definition
```
apiVersion: security.brcmlabs.com/v1
kind: Repository
metadata:
  name: l7-gw-myapis
spec:
  type: git
  enabled: true
  endpoint: https://github.com/Gazza7205/l7GWMyAPIs
  branch: main
  auth:
    username: pat
    token: pat_token
    existingSecretName: repo-secret
```
* SSH
    * SSH Authentication requires more configuration that Basic. This [example](https://github.com/CAAPIM/layer7-operator/tree/main/example/repositories/auth/ssh) provides more context on what to configure and how.

Here is a plaintext example where the key and key pass are in plaintext. We recommend using an Kubernetes Secret.
```
apiVersion: security.brcmlabs.com/v1
kind: Repository
metadata:
  name: l7-gw-myapis
spec:
  type: git
  enabled: true
  endpoint: ssh://git@[yourgitserver.com]/[username]/[reponame]
  branch: main
  auth:
    type: ssh
    sshKey: |+
      -----BEGIN OPENSSH PRIVATE KEY-----
      encrypted key value
      -----END OPENSSH PRIVATE KEY-----
    sshKeyPass: 7layer
    knownHosts: |+
      github.com ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIOMqqnkVzrm0SdG6UOoqKLsabgH5C9okWi0dh2l9GKJl
      gitlab.com ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIAfuCHKVTjquxvt6CM6tdG4SLp1Btn/nOeHHE5UOzRdf
      bitbucket.com ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIIazEu89wgQZ4bqs3d63QSMzYVa0MuJ2e2gKTKqu+UUO
```



### HTTP Repositories
* Basic
    * Credentials can be provided directly in the repository custom resource, we recommend you use an existing Kubernetes Secret. It will need to contain the following keys. An example can be found [here](https://github.com/CAAPIM/layer7-operator/blob/feature_updates/example/base/resources/secrets/repository/graphman-repository-secret.env)
```
USERNAME
TOKEN
```
Config
```
apiVersion: security.brcmlabs.com/v1
kind: Repository
metadata:
  name: file-repository
spec:
  type: http
  enabled: true
  endpoint: https://myfileserver/implodedbundle.tar.gz 
  auth:
    username: username
    token: token
    existingSecretName: repo-secret
``` 

[Back to Index](#index)

## Decryption
Repositories may contain encrypted values such as this [Gateway Secret](https://github.com/Gazza7205/l7GWMyFramework/blob/main/secrets/mydb.json) in the sample framework repository. The Repository Custom Resource does not need to contain the decryption passphrase, it is set in the Gateway. See Repository References [here](https://github.com/CAAPIM/layer7-operator/wiki/Gateway-Custom-Resource#repository-references) for more details.

[Back to Index](#index)
