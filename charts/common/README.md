# common

![Version: 12.12.2](https://img.shields.io/badge/Version-12.12.2-informational?style=flat-square) ![Type: application](https://img.shields.io/badge/Type-application-informational?style=flat-square)

Bedag's common Helm chart to use for creating other Helm charts

## Maintainers

| Name | Email | Url |
| ---- | ------ | --- |
| SRE | <sre@bedag.ch> |  |

## Source Code

* <https://github.com/bedag/helm-charts/tree/master/charts/common>

# Major Changes

Major Changes to functions are documented with the version affected. **Before upgrading the dependency version, check this section out!**

| **Change** | **Chart Version** | **Description** | **Commits/PRs** |
| :----------- | :---------------- | :--------------------- | :-------------- |
|logPersistence removed|8.0.0|Removes logPersistence functionality as it can be achieved with volumeMounts & extraVolumeClaimTemplates and is buggy anyway.|https://github.com/bedag/helm-charts/pull/68|
|networkpolicy template changes|9.0.0|add possibility to define more than one Port in networkpolicy|https://github.com/bedag/helm-charts/pull/70|
|networkpolicy template changes|10.0.0|add possibility to create multiple networkpolicies|https://github.com/bedag/helm-charts/pull/77|
|ingress template changes|11.0.0|add possibility to create multiple ingress objects|https://github.com/bedag/helm-charts/pull/134
|ingress template changes|12.0.0|support defining multiple hosts and secrets for one ingress|https://github.com/bedag/helm-charts/pull/138

# Values by Component

## Ingress

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| ingresses.ingress-1.annotations | object | `{"nginx.ingress.kubernetes.io/ssl-redirect":"true"}` | annotations is a dictionary of Ingress-controller-specific annotations. |
| ingresses.ingress-1.annotations."nginx.ingress.kubernetes.io/ssl-redirect" | string | `"true"` | nginx.ingress.kubernetes.io/ssl-redirect must be set to 'true' when using SSL/TLS offloading with a load balancer outside of Kubernetes. |
| ingresses.ingress-1.deploy | bool | `false` | deploy must be set to true for rendering to be applied. |
| ingresses.ingress-1.ingressClassName | string | `""` | ingressClassName defines the class of the Ingress controller. |
| ingresses.ingress-1.rules | list | `[{"host":"myapp.cluster.local","http":{"paths":[{"backend":{"serviceNameSuffix":"component-1","servicePort":"http"},"path":"/","pathType":"ImplementationSpecific"}]},"secretName":""}]` | rules is a list of host rules used to configure the Ingress. |
| ingresses.ingress-1.rules[0] | object | `{"host":"myapp.cluster.local","http":{"paths":[{"backend":{"serviceNameSuffix":"component-1","servicePort":"http"},"path":"/","pathType":"ImplementationSpecific"}]},"secretName":""}` | host is the URL/domain on which the Ingress listens. |
| ingresses.ingress-1.rules[0].http | object | `{"paths":[{"backend":{"serviceNameSuffix":"component-1","servicePort":"http"},"path":"/","pathType":"ImplementationSpecific"}]}` | http is a list of HTTP selectors pointing to backend services. |
| ingresses.ingress-1.rules[0].http.paths | list | `[{"backend":{"serviceNameSuffix":"component-1","servicePort":"http"},"path":"/","pathType":"ImplementationSpecific"}]` | paths is a list of URL paths mapped to backend services. |
| ingresses.ingress-1.rules[0].http.paths[0] | object | `{"backend":{"serviceNameSuffix":"component-1","servicePort":"http"},"path":"/","pathType":"ImplementationSpecific"}` | backend defines the target service endpoint to which traffic will be forwarded. |
| ingresses.ingress-1.rules[0].http.paths[0].backend.serviceNameSuffix | string | `"component-1"` | serviceNameSuffix defines the suffix for the serviceName. |
| ingresses.ingress-1.rules[0].http.paths[0].backend.servicePort | string | `"http"` | servicePort defines the port where the service is listening (can be a string or a number). |
| ingresses.ingress-1.rules[0].http.paths[0].path | string | `"/"` | path on which the Ingress listens. |
| ingresses.ingress-1.rules[0].http.paths[0].pathType | string | `"ImplementationSpecific"` | pathType defines the path matching rule. Each Ingress path requires a path type. Comment out to use the default ("ImplementationSpecific"). |
| ingresses.ingress-1.rules[0].secretName | string | `""` | secretName is the name of an existing secret containing tls.crt and tls.key data. |
| ingresses.ingress-1.tls.provided.cert | string | `""` | If SSL is terminated at the Ingress using a custom certificate and key (preferably CERT-001): # Must be base64-encoded and should be encrypted in the ejson vault. # Add the variable "SKIP_DECRYPT" with an empty value ("") to your CI/CD settings to prevent decryption failures. |
| ingresses.ingress-1.tls.provided.key | string | `""` | The private key must not have a passphrase. |
| ingresses.ingress-1.tls.self | object | `{"alternativeDnsNames":[],"commonName":"*.cluster.local","ipAddresses":[],"validityDuration":365}` | Additional configuration options depending on the chosen TLS type: |
| ingresses.ingress-1.tls.self.alternativeDnsNames | list | `[]` | alternativeDnsNames is an optional list of DNS names to add to the Subject Alternative Names (SAN) section. |
| ingresses.ingress-1.tls.self.commonName | string | `"*.cluster.local"` | commonName of the certificate (required). |
| ingresses.ingress-1.tls.self.ipAddresses | list | `[]` | ipAddresses is an optional list of IP addresses to add to the Subject Alternative Names (SAN) section. |
| ingresses.ingress-1.tls.self.validityDuration | int | `365` | validityDuration defines how long the certificate remains valid (in days). |
| ingresses.ingress-1.tls.type | string | `"none"` | Define the TLS certificate type. Supported options: # none: TLS is disabled. # existing: Use an existing secret in the namespace. Requires 'secretName' to be specified. # provided: Use a custom, pre-generated certificate and key. # k8s: Use the default cluster Ingress TLS. No further configuration is needed. # self: Generate a self-signed certificate, stored as a secret. Requires at least 'commonName' and 'validityDuration'. |

## ServiceMonitor

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| servicemonitor.basicAuth | object | `{"enabled":false,"existingSecret":"","newSecret":{},"passwordKey":"password","userKey":"username"}` | basicAuth defines credentials for Basic Authentication. |
| servicemonitor.basicAuth.enabled | bool | `false` | enabled activates basic authentication on all endpoints when set to 'true'. |
| servicemonitor.basicAuth.existingSecret | string | `""` | existingSecret points to an existing secret (leave empty "" if unused). |
| servicemonitor.basicAuth.newSecret | object | `{}` | newSecret defines key-value pairs to be stored in a newly created secret. |
| servicemonitor.basicAuth.passwordKey | string | `"password"` | passwordKey is the default key used to retrieve the password from the secret. |
| servicemonitor.basicAuth.userKey | string | `"username"` | userKey is the default key used to retrieve the username from the secret. |
| servicemonitor.deploy | bool | `false` | deploy must be set to true for rendering to be applied. |
| servicemonitor.endpoints | object | `{}` |  |
