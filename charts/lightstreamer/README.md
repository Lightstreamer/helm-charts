# Lightstreamer Helm Chart Specification

![Version: 2.0.0](https://img.shields.io/badge/Version-2.0.0-informational?style=flat-square) ![Type: application](https://img.shields.io/badge/Type-application-informational?style=flat-square) ![AppVersion: 8.0.0](https://img.shields.io/badge/AppVersion-8.0.0-informational?style=flat-square)

This Helm chart provides a structured and efficient way to deploy and manage Lightstreamer Broker on Kubernetes.

By leveraging Helm's templating capabilities, this chart simplifies the configuration and deployment process,
ensuring that Lightstreamer Broker can be easily integrated into your Kubernetes environment.

This page documents the configuration settings and default values for the chart.

For installation instructions, custom configuration, and deployment guidance, see the [deployment documentation](DEPLOYMENT.md).

**Homepage:** <https://github.com/Lightstreamer/helm-charts>

## Source code
* <https://github.com/Lightstreamer/helm-charts/tree/main/charts/lightstreamer>

## Settings

This chart offers extensive configuration options organized into logical sections for easy reference and management.
Each setting is documented with its description, default value, and configuration examples where applicable.

To improve readability and navigation, the configuration documentation has been divided into the following sections,
each focusing on a specific aspect of the Lightstreamer deployment:

- [Common](#common-settings)
- [License](#license-settings)
- [Servers](#servers-settings)
- [Keystores](#keystores-settings)
- [Global socket](#global-socket-settings)
- [Security](#security-settings)
- [Logging](#logging-settings)
- [Management](#management-settings)
- [Push session](#push-session-settings)
- [Mpn](#mpn-settings)
- [Web server](#web-server-settings)
- [Cluster](#cluster-settings)
- [Load](#load-settings)
- [Shared dir](#shared-dir-settings)
- [Adapters](#adapters-settings)
- [Connectors](#connectors-settings)

## Common settings
 
### [nameOverride](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L23)
     
Override the default name of the chart

**Type:** string

**Default:** `""`
 
### [fullnameOverride](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L26)
     
Replace the chart's default resource naming convention

**Type:** string

**Default:** `""`
 
### [commonLabels](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L29)
     
Common labels to apply to all resources

**Type:** object

**Default:** `{}`
 
### [image](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L32)
     
Lightstreamer Docker Image settings

**Type:** object

**Default:**

```
{"pullPolicy":"IfNotPresent","repository":"lightstreamer","tag":"latest"}
```
### [image.pullPolicy](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L38)
     
The pull policy for the images

**Type:** string

**Default:** `"IfNotPresent"`
### [image.repository](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L35)
     
Remote registry from which to pull the Lightstreamer Docker image

**Type:** string

**Default:** `"lightstreamer"`
### [image.tag](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L42)
     
The tag of the image to pull

**Type:** string

**Default:** `.Chart.appVersion`
### [imagePullSecrets](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L46)
     

**Type:** list

**Default:** `[]`
 
### [serviceAccount](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L50)
     
Service Account settings. See https://kubernetes.io/docs/concepts/security/service-accounts/.

**Type:** object

**Default:**

```
{"annotations":{},"automount":true,"create":true,"name":""}
```
### [serviceAccount.annotations](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L60)
     
Annotations to add to the Service Account.

**Type:** object

**Default:** `{}`
### [serviceAccount.automount](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L57)
     
Specifies whether a Service Account should automatically mount a ServiceAccount's API credentials.

**Type:** bool

**Default:** `true`
### [serviceAccount.create](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L53)
     
Specifies whether a Service Account should be created.

**Type:** bool

**Default:** `true`
### [serviceAccount.name](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L65)
     
The name of the Service Account to use. If not set and `create` is `true`, a name is generated using the fullname template.

**Type:** string

**Default:** `""`
 
### [deployment](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L68)
     
Mandatory. Lightstreamer Deployment configuration.

**Type:** object

**Default:**

```
{"additionalSelectors":{},"affinity":{},"annotations":[],"dnsPolicy":null,"extraContainers":[],"extraEnv":[],"extraInitContainers":[],"extraVolumeMounts":[],"extraVolumes":[],"hostNetwork":null,"hostname":null,"labels":{},"nodeSelector":{},"podAnnotations":{},"podLabels":{},"podSecurityContext":{},"preCommands":[],"priorityClassName":null,"probes":{"liveness":{"default":null,"enabled":false,"failureThreshold":null,"initialDelaySeconds":null,"periodSeconds":null,"serverRef":null,"terminationGracePeriodSeconds":null,"timeoutSeconds":null},"readiness":{"checkScriptRef":null,"default":null,"enabled":false,"failureThreshold":null,"initialDelaySeconds":null,"periodSeconds":null,"serverRef":null,"successThreshold":null,"timeoutSeconds":null},"startup":{"default":null,"enabled":false,"failureThreshold":null,"initialDelaySeconds":null,"periodSeconds":null,"serverRef":null,"terminationGracePeriodSeconds":null,"timeoutSeconds":null}},"replicas":1,"resources":{},"securityContext":{},"strategy":{"rollingUpdate":{"maxSurge":1,"maxUnavailable":1},"type":"RollingUpdate"},"terminationGracePeriodSeconds":null,"tolerations":[],"topologySpreadConstraints":{}}
```
### [deployment.additionalSelectors](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L269)
     
Additional selectors.

**Type:** object

**Default:** `{}`
### [deployment.affinity](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L296)
     
Affinity settings for the Pod. See https://kubernetes.io/docs/concepts/scheduling-eviction/assign-pod-node/#node-affinity.

**Type:** object

**Default:** `{}`
### [deployment.annotations](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L76)
     
Additional Deployment annotations

**Type:** list

**Default:** `[]`
### [deployment.dnsPolicy](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L121)
     
The DNS policy for the Pods. See https://kubernetes.io/docs/concepts/services-networking/dns-pod-service/#pod-s-dns-policy.

**Type:** string

**Default:** `nil`
### [deployment.extraContainers](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L284)
     
Extra containers configuration. See https://kubernetes.io/docs/concepts/workloads/pods/init-containers/.

**Type:** list

**Default:** `[]`
### [deployment.extraEnv](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L278)
     
Additional environment variables.

**Type:** list

**Default:** `[]`
### [deployment.extraInitContainers](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L288)
     
Extra init containers configuration. See https://kubernetes.io/docs/concepts/workloads/pods/init-containers/.

**Type:** list

**Default:** `[]`
### [deployment.extraVolumeMounts](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L275)
     
Additional volume mounts.

**Type:** list

**Default:** `[]`
### [deployment.extraVolumes](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L272)
     
Additional volumes.

**Type:** list

**Default:** `[]`
### [deployment.hostNetwork](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L117)
     
Host networking setting for the Pods

**Type:** string

**Default:** `nil`
### [deployment.hostname](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L114)
     
The hostname for the Pods. See https://kubernetes.io/docs/concepts/services-networking/dns-pod-service/#pod-s-hostname-and-subdomain-fields.

**Type:** string

**Default:** `nil`
### [deployment.labels](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L79)
     
Additional Deployment labels

**Type:** object

**Default:** `{}`
### [deployment.nodeSelector](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L292)
     
Node selector setting for the Pod. See https://kubernetes.io/docs/concepts/scheduling-eviction/assign-pod-node/#nodeselector.

**Type:** object

**Default:** `{}`
### [deployment.podAnnotations](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L91)
     
The Pod annotations. See https://kubernetes.io/docs/concepts/overview/working-with-objects/annotations/.

**Type:** object

**Default:** `{}`
### [deployment.podLabels](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L95)
     
Additional Pod labels. See https://kubernetes.io/docs/concepts/overview/working-with-objects/labels/.

**Type:** object

**Default:** `{}`
### [deployment.podSecurityContext](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L99)
     
The security context for the Pods. See https://kubernetes.io/docs/tasks/configure-pod-container/security-context/#set-the-security-context-for-a-pod.

**Type:** object

**Default:** `{}`
### [deployment.preCommands](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L265)
     
List of commands to run before the Lightstreamer Broker starts. You can use it to perform any custom initialization. For example, you can use it to copy configuration files or to source environment variables from external files.

**Type:** list

**Default:** `[]`
### [deployment.priorityClassName](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L124)
     
The name of the PriorityClass for the Pods

**Type:** string

**Default:** `nil`
### [deployment.probes](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L127)
     
Optional. Probes configuration.

**Type:** object

**Default:**

```
{"liveness":{"default":null,"enabled":false,"failureThreshold":null,"initialDelaySeconds":null,"periodSeconds":null,"serverRef":null,"terminationGracePeriodSeconds":null,"timeoutSeconds":null},"readiness":{"checkScriptRef":null,"default":null,"enabled":false,"failureThreshold":null,"initialDelaySeconds":null,"periodSeconds":null,"serverRef":null,"successThreshold":null,"timeoutSeconds":null},"startup":{"default":null,"enabled":false,"failureThreshold":null,"initialDelaySeconds":null,"periodSeconds":null,"serverRef":null,"terminationGracePeriodSeconds":null,"timeoutSeconds":null}}
```
### [deployment.probes.liveness](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L130)
     
Optional. Liveness probe configuration.

**Type:** object

**Default:**

```
{"default":null,"enabled":false,"failureThreshold":null,"initialDelaySeconds":null,"periodSeconds":null,"serverRef":null,"terminationGracePeriodSeconds":null,"timeoutSeconds":null}
```
### [deployment.probes.liveness.default](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L147)
     
Mandatory if `enabled` is set to `true` and `serverRef` is not specified. Default liveness probe configuration to be used if no `serverRef` is specified. See https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/.

**Type:** string

**Default:** `nil`
### [deployment.probes.liveness.enabled](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L133)
     
Optional. Enables the liveness probe.

**Type:** bool

**Default:** `false`
### [deployment.probes.liveness.serverRef](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L141)
     
Mandatory if `enabled` is set to `true` and `default` is not specified. The reference to a server socket configuration (defined in `servers`). If set, the liveness probe uses the built-in Lightstreamer health check endpoint on that server. See `management.healthCheck` for more details. If left empty, use `default` to specify a raw Kubernetes probe instead.

**Type:** string

**Default:** `nil`
### [deployment.probes.readiness](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L161)
     
Optional. Readiness probe configuration.

**Type:** object

**Default:**

```
{"checkScriptRef":null,"default":null,"enabled":false,"failureThreshold":null,"initialDelaySeconds":null,"periodSeconds":null,"serverRef":null,"successThreshold":null,"timeoutSeconds":null}
```
### [deployment.probes.readiness.checkScriptRef](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L205)
     
Optional but only effective if `serverRef` is specified. The ConfigMap name and key providing a custom script to interpret the response of the Lightstreamer readiness check endpoint. If set, the readiness probe is rendered as an `exec` probe that runs, inside the container:      curl -fsS[k] <scheme>://localhost:<port>/lightstreamer/readiness_check \         | /lightstreamer/bin/readiness-check-script/<key>  (`-k` is added only when the target server uses HTTPS, since the call is against `localhost` and hostname/CA validation adds no value.)  Contract for the script: - Receives the raw JSON body returned by the readiness check endpoint   on standard input. The document shape is described under   `management.readinessCheck`; note that it may legitimately be the   empty object `{}` when no adapter sets have been loaded yet. - Must exit `0` when the pod is to be considered ready and non-zero   otherwise. Diagnostic output should go to stderr; stdout is not   inspected by the kubelet. - Is not invoked with any arguments and should not rely on the working   directory or on writable filesystem paths. - Is expected to also handle the pipeline-failure case (unreachable   endpoint, non-2xx response) where `curl` exits non-zero and the   script receives no input: in `sh` the pipeline's exit status is the   script's own, so failing on empty input (for example via `jq -e`) is   what surfaces the underlying HTTP failure to the kubelet.  If this field is left unset, the probe falls back to a plain `httpGet` against the same endpoint and readiness is determined by HTTP status alone.

**Type:** string

**Default:** `nil`
### [deployment.probes.readiness.default](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L221)
     
Mandatory if `enabled` is set to `true` and `serverRef` is not specified. Default readiness probe configuration to be used if no `serverRef` is specified. See https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/.

**Type:** string

**Default:** `nil`
### [deployment.probes.readiness.enabled](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L164)
     
Optional. Enables the readiness probe.

**Type:** bool

**Default:** `false`
### [deployment.probes.readiness.serverRef](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L172)
     
Mandatory if `enabled` is set to `true` and `default` is not specified. The reference to a server socket configuration (defined in `servers`). If set, the readiness probe uses the built-in Lightstreamer readiness check endpoint on that server. See `management.readinessCheck` for more details. If left empty, use `default` to specify a raw Kubernetes probe instead.

**Type:** string

**Default:** `nil`
### [deployment.probes.startup](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L227)
     
Optional. Startup probe configuration.

**Type:** object

**Default:**

```
{"default":null,"enabled":false,"failureThreshold":null,"initialDelaySeconds":null,"periodSeconds":null,"serverRef":null,"terminationGracePeriodSeconds":null,"timeoutSeconds":null}
```
### [deployment.probes.startup.default](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L244)
     
Mandatory if `enabled` is set to `true` and `serverRef` is not specified. Default startup probe configuration to be used if no `serverRef` is specified. See https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/.

**Type:** string

**Default:** `nil`
### [deployment.probes.startup.enabled](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L230)
     
Optional. Enables the startup probe.

**Type:** bool

**Default:** `false`
### [deployment.probes.startup.serverRef](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L238)
     
Mandatory if `enabled` is set to `true` and `default` is not specified. The reference to a server socket configuration (defined in `servers`). If set, the startup probe uses the built-in Lightstreamer health check endpoint on that server, configured through `management.healthCheck`. See `management.healthCheck` for more details. If left empty, use `default` to specify a raw Kubernetes probe instead.

**Type:** string

**Default:** `nil`
### [deployment.replicas](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L73)
     
Number of replicas. See https://kubernetes.io/docs/concepts/workloads/controllers/replicaset/. Used only if `autoscaling.enabled` is set to `false`.

**Type:** int

**Default:** `1`
### [deployment.resources](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L259)
     
Resource management for Pod and the container. See https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/.

**Type:** object

**Default:** `{}`
### [deployment.securityContext](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L104)
     
The security context for the container. See https://kubernetes.io/docs/tasks/configure-pod-container/security-context/#set-the-security-context-for-a-container.

**Type:** object

**Default:** `{}`
### [deployment.strategy](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L83)
     
The strategy used to replace old Pods by new ones. See https://kubernetes.io/docs/concepts/workloads/controllers/deployment/#strategy.

**Type:** object

**Default:**

```
{"rollingUpdate":{"maxSurge":1,"maxUnavailable":1},"type":"RollingUpdate"}
```
### [deployment.terminationGracePeriodSeconds](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L304)
     
Termination grace period configuration for Pod. See https://kubernetes.io/docs/concepts/containers/container-lifecycle-hooks/#hook-handler-execution.

**Type:** string

**Default:** `nil`
### [deployment.tolerations](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L300)
     
Tolerations settings for the Pod. See https://kubernetes.io/docs/concepts/scheduling-eviction/taint-and-toleration/.

**Type:** list

**Default:** `[]`
### [deployment.topologySpreadConstraints](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L308)
     
Topology spread constraints configuration for the Pod. See https://kubernetes.io/docs/concepts/scheduling-eviction/topology-spread-constraints/.

**Type:** object

**Default:** `{}`
 
### [service](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L312)
     
Mandatory. Lightstreamer Service configuration. See https://kubernetes.io/docs/concepts/services-networking/service/.

**Type:** object

**Default:**

```
{"additionalSelectors":{},"annotations":{},"clusterIP":null,"externalTrafficPolicy":null,"labels":{},"loadBalancerClass":null,"name":null,"ports":[{"name":"default-service","nodePort":null,"port":8080,"targetPort":"defaultServer"}],"type":"ClusterIP"}
```
### [service.additionalSelectors](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L325)
     
Optional. Additional selectors.

**Type:** object

**Default:** `{}`
### [service.annotations](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L319)
     
Optional. Additional Service annotations.

**Type:** object

**Default:** `{}`
### [service.clusterIP](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L333)
     
Optional. The IP address of the Service.
Optional. The IP address of the Service.

**Type:** string

**Default:** `Allocated by the Kubernetes control plane`
### [service.externalTrafficPolicy](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L359)
     
Optional. The external traffic policy for the Service. Applies when `type` is `NodePort` or `LoadBalancer`. Set to `Local` to preserve the client source IP and keep traffic on the receiving node; set to `Cluster` (default) to allow kube-proxy to forward traffic to any pod in the cluster. See https://kubernetes.io/docs/concepts/services-networking/service/#traffic-policies.

**Type:** string

**Default:** `nil`
### [service.labels](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L322)
     
Optional. Additional Service labels.

**Type:** object

**Default:** `{}`
### [service.loadBalancerClass](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L364)
     
The load balancer implementation when the `type` is set to `LoadBalancer`. See https://kubernetes.io/docs/concepts/services-networking/service/#load-balancer-class.

**Type:** string

**Default:** `nil`
### [service.name](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L316)
     
Optional. The name of the Service.
Optional. The name of the Service.

**Type:** string

**Default:** `generated using the fullname template`
### [service.ports](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L336)
     
At least one must be provided. List of ports exposed by the Service.
At least one must be provided. List of ports exposed by the Service.

**Type:** list

**Default:**

```
[{"name":"default-service","nodePort":null,"port":8080,"targetPort":"defaultServer"}]
```
### [service.ports[0].name](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L352)
     
Optional but mandatory if more than one port is defined. The name of the Service port.
Optional but mandatory if more than one port is defined. The name of the Service port.

**Type:** string

**Default:** `"default-service"`
### [service.ports[0].nodePort](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L344)
     
The node port when the `type` is set to `NodePort` or 'LoadBalancer'. See https://kubernetes.io/docs/concepts/services-networking/service/#type-nodeport.

**Type:** string

**Default:** `nil`
### [service.ports[0].port](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L340)
     
Mandatory. The port exposed by the Service. See https://kubernetes.io/docs/concepts/services-networking/service/#field-spec-ports.

**Type:** int

**Default:** `8080`
### [service.ports[0].targetPort](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L348)
     
Mandatory. The reference to a server socket configuration (defined in `servers.{}`).

**Type:** string

**Default:** `"defaultServer"`
### [service.type](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L329)
     
Optional. The Service type. See https://kubernetes.io/docs/concepts/services-networking/service/#publishing-services-service-types.
Optional. The Service type. See https://kubernetes.io/docs/concepts/services-networking/service/#publishing-services-service-types.

**Type:** string

**Default:** `"ClusterIP"`
### [serviceAccount](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L50)
     
Service Account settings. See https://kubernetes.io/docs/concepts/security/service-accounts/.

**Type:** object

**Default:**

```
{"annotations":{},"automount":true,"create":true,"name":""}
```
### [serviceAccount.annotations](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L60)
     
Annotations to add to the Service Account.

**Type:** object

**Default:** `{}`
### [serviceAccount.automount](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L57)
     
Specifies whether a Service Account should automatically mount a ServiceAccount's API credentials.

**Type:** bool

**Default:** `true`
### [serviceAccount.create](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L53)
     
Specifies whether a Service Account should be created.

**Type:** bool

**Default:** `true`
### [serviceAccount.name](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L65)
     
The name of the Service Account to use. If not set and `create` is `true`, a name is generated using the fullname template.

**Type:** string

**Default:** `""`
 
### [ingress](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L368)
     
Optional. Lightstreamer Ingress configuration. See https://kubernetes.io/docs/concepts/services-networking/ingress/.

**Type:** object

**Default:**

```
{"annotations":{},"className":null,"defaultBackend":null,"enabled":false,"labels":{},"rules":[],"tls":[]}
```
### [ingress.annotations](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L374)
     
Additional Ingress annotations.

**Type:** object

**Default:** `{}`
### [ingress.className](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L380)
     
Optional. The name of the Ingress class.

**Type:** string

**Default:** `nil`
### [ingress.defaultBackend](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L408)
     
Optional. Name of the Service port to use as the default backend, for requests that do not match any rule. Must match one of the names defined in `service.ports`. Can coexist with `rules`. Required when `rules` is not set and multiple Service ports are defined. Must not be set when the single Service port has no name (auto-defaulted in that case). See https://kubernetes.io/docs/concepts/services-networking/ingress/#default-backend.
Optional. Name of the Service port to use as the default backend, for requests that do not match any rule. Must match one of the names defined in `service.ports`. Can coexist with `rules`. Required when `rules` is not set and multiple Service ports are defined. Must not be set when the single Service port has no name (auto-defaulted in that case). See https://kubernetes.io/docs/concepts/services-networking/ingress/#default-backend.

**Type:** string

**Default:** `nil`
### [ingress.enabled](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L371)
     
Enables the Ingress.

**Type:** bool

**Default:** `false`
### [ingress.labels](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L377)
     
Additional Ingress labels.

**Type:** object

**Default:** `{}`
### [ingress.rules](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L389)
     
Optional. List of Ingress rules. If not set and a single Service port is defined, a default backend is automatically configured to route all traffic to that port, unless `defaultBackend` is explicitly specified, in which case that value is used. If not set and multiple Service ports are defined, `defaultBackend` must be explicitly specified. See https://kubernetes.io/docs/concepts/services-networking/ingress/#ingress-rules.
Optional. List of Ingress rules. If not set and a single Service port is defined, a default backend is automatically configured to route all traffic to that port, unless `defaultBackend` is explicitly specified, in which case that value is used. If not set and multiple Service ports are defined, `defaultBackend` must be explicitly specified. See https://kubernetes.io/docs/concepts/services-networking/ingress/#ingress-rules.

**Type:** list

**Default:** `[]`
### [ingress.tls](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L412)
     
TLS configuration for the Ingress. See https://kubernetes.io/docs/concepts/services-networking/ingress/#tls.

**Type:** list

**Default:** `[]`
 
### [autoscaling](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L416)
     
Optional. Lightstreamer Autoscaling configuration. See https://kubernetes.io/docs/concepts/workloads/autoscaling/#scaling-workloads-horizontally-based.

**Type:** object

**Default:**

```
{"annotations":{},"enabled":false,"labels":{},"maxReplicas":null,"minReplicas":1,"targetCPUUtilizationPercentage":null,"targetMemoryUtilizationPercentage":null}
```
### [autoscaling.annotations](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L422)
     
Additional HPA annotations.

**Type:** object

**Default:** `{}`
### [autoscaling.enabled](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L419)
     
Enables the Horizontal Pod Autoscaler.

**Type:** bool

**Default:** `false`
### [autoscaling.labels](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L425)
     
Additional HPA labels.

**Type:** object

**Default:** `{}`
### [autoscaling.maxReplicas](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L431)
     
Mandatory. The maximum number of replicas.

**Type:** int

**Default:** `nil`
### [autoscaling.minReplicas](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L428)
     
Optional. The minimum number of replicas.

**Type:** int

**Default:** `1`
### [autoscaling.targetCPUUtilizationPercentage](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L434)
     
Optional. The target CPU utilization percentage.

**Type:** int

**Default:** `nil`
### [autoscaling.targetMemoryUtilizationPercentage](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L437)
     
Optional. The target memory utilization percentage.

**Type:** int

**Default:** `nil`

## License settings
 
### [license](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L441)
     
Mandatory. Configure the edition, the optional features, and the type of license that should be used to run the Lightstreamer Broker.

**Type:** object

**Default:**

```
{"edition":"ENTERPRISE","enableAutomaticUpdateCheck":true,"enabledCommunityEditionClientApi":"javascript_client","enterprise":{"contractId":"DEMO","enableAutomaticAuditLogUpload":true,"filePathSecretRef":{"key":null,"name":null},"licenseType":"DEMO","licenseValidation":"ONLINE","onlinePasswordSecretRef":{"key":null,"name":null},"optionalFeatures":{"enableRestrictedFeaturesSet":false,"features":{"enableAndroidClient":false,"enableBandwidthControl":false,"enableBlackBerryClient":false,"enableCPPClient":false,"enableDotNETStandardClient":false,"enableFlashClient":false,"enableFlexClient":false,"enableGenericClient":false,"enableIOSClient":false,"enableJavaMEClient":false,"enableJavaSEClient":false,"enableJavascriptClient":false,"enableJmx":false,"enableMacOSClient":false,"enableMpn":false,"enableNodeJsClient":false,"enablePythonClient":false,"enableSilverlightClient":false,"enableTlsSsl":false,"enableTvOSClient":false,"enableVisionOSClient":false,"enableWatchOSClient":false,"maxDownstreamRate":"1"}}},"proxy":{"enableProxyAutodiscovery":false,"httpProxies":[{"credentialsSecretRef":null,"host":null,"port":null,"scheme":null}],"networkInterface":null,"pacFiles":{"filePaths":[],"fileUrls":[]},"socksProxies":[{"credentialsSecretRef":null,"host":null,"port":null,"version":null}]}}
```
### [license.edition](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L449)
     
Mandatory. Lightstreamer edition to use. To know full details, open the Welcome Page or the Monitoring Dashboard (Edition tab) of your running the Lightstreamer Broker. Possible values: - `COMMUNITY` - `ENTERPRISE`

**Type:** string

**Default:** `"ENTERPRISE"`
### [license.enableAutomaticUpdateCheck](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L645)
     
Optional. Periodically check whether any Lightstreamer Broker update is available. In such case, a notification is written to the log file. If set to `true`, performs automatic update check. The following host name must be reachable on port 443: https://service.lightstreamer.com/. If set to `false`, does not perform an automatic update check.

**Type:** bool

**Default:** `true`
### [license.enabledCommunityEditionClientApi](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L472)
     
Optional but only effective if edition is set to `COMMUNITY`. The Client API to use with your Lightstreamer free license. Possible values: - `javascript_client` (for web browser clients) - `nodejs_client` (for Node.js clients) - `android_client` (for Android clients) - `ios_client` (for iOS clients) - `flex_client` (for Flex and AIR clients) - `silverlight_client` (for Silverlight clients) - `javase_client` (for Java SE clients) - `python_client` (for Python clients) - `dotnet_standard_client` (for .NET Standard clients) - `cpp_client` (for C++ clients) - `macos_client` (for macOS clients) - `tvos_client` (for tvOS clients) - `watchos_client` (for watchOS clients) - `visionos_client` (for visionOS clients) - `blackberry_client` (for BlackBerry clients) - `javame_client` (for Java ME clients) - `flash_client` (for Flash clients) - `generic_client` (for custom clients based on the Lightstreamer protocol)

**Type:** string

**Default:** `"javascript_client"`
### [license.enterprise](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L476)
     
Mandatory if `edition` is set to `ENTERPRISE`. Configure the `ENTERPRISE` edition.

**Type:** object

**Default:**

```
{"contractId":"DEMO","enableAutomaticAuditLogUpload":true,"filePathSecretRef":{"key":null,"name":null},"licenseType":"DEMO","licenseValidation":"ONLINE","onlinePasswordSecretRef":{"key":null,"name":null},"optionalFeatures":{"enableRestrictedFeaturesSet":false,"features":{"enableAndroidClient":false,"enableBandwidthControl":false,"enableBlackBerryClient":false,"enableCPPClient":false,"enableDotNETStandardClient":false,"enableFlashClient":false,"enableFlexClient":false,"enableGenericClient":false,"enableIOSClient":false,"enableJavaMEClient":false,"enableJavaSEClient":false,"enableJavascriptClient":false,"enableJmx":false,"enableMacOSClient":false,"enableMpn":false,"enableNodeJsClient":false,"enablePythonClient":false,"enableSilverlightClient":false,"enableTlsSsl":false,"enableTvOSClient":false,"enableVisionOSClient":false,"enableWatchOSClient":false,"maxDownstreamRate":"1"}}}
```
### [license.enterprise.contractId](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L491)
     
Mandatory. Identifier of the contract in place. Use `DEMO` to run with the embedded Demo license.

**Type:** string

**Default:** `"DEMO"`
### [license.enterprise.enableAutomaticAuditLogUpload](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L536)
     
Optional but only effective if `licenseValidation` is set to `FILE`. Allows to activate periodic automatic upload. This makes it much easier for the system administrators to deliver the logs, as contractually agreed. In case of online license validation, the audit logs are always automatically uploaded to the Online License Manager, irrespective of this setting. If enabled, the host `https://service.lightstreamer.com` must be reachable on port 443. If not enabled, audit logs must be delivered manually if required by license terms.

**Type:** bool

**Default:** `true`
### [license.enterprise.filePathSecretRef](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L521)
     
Mandatory if `licenseValidation` is set to `FILE`. The Secret name and key where the license file is stored.
Mandatory if `licenseValidation` is set to `FILE`. The Secret name and key where the license file is stored.

**Type:** object

**Default:** `{}`
### [license.enterprise.licenseType](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L487)
     
Mandatory. The type of the `ENTERPRISE` edition. Possible values: - `DEMO` - `EVALUATION` - `STARTUP` - `NON-PRODUCTION-LIMITED` - `NON-PRODUCTION-FULL` - `PRODUCTION` - `HOT-STANDBY`

**Type:** string

**Default:** `"DEMO"`
### [license.enterprise.licenseValidation](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L506)
     
Mandatory if `licenseType` is set to any value other than `DEMO`. Choose between online (cloud-based) and file-based license validation. If set to `ONLINE`, the hostnames below must be reachable on port 443: - `https://clm1.lightstreamer.com/` - `https://clm2.lightstreamer.com/` If set to `FILE`, based on `licenseType`, one or both the values are possible. For `EVALUATION` and `STARTUP`: `ONLINE` is mandatory. For `PRODUCTION`, `HOT-STANDBY`, `NON-PRODUCTION-FULL`, and `NON-PRODUCTION-LIMITED`: you can choose between `ONLINE` and `FILE`. Note that, apart from the `DEMO` license type, the license is revalidated at regular intervals. In case of `FILE` validation, this allows for hot replacement of license files (by keeping the file names).

**Type:** string

**Default:** `"ONLINE"`
### [license.enterprise.onlinePasswordSecretRef](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L514)
     
Mandatory if `licenseValidation` is set to `ONLINE`. The Secret name and key where the password used for validation of online licenses is  stored. Leave blank if `licenseType` is set to `DEMO` or `licenseValidation` set to `FILE`.

**Type:** object

**Default:** `{}`
### [license.enterprise.optionalFeatures](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L539)
     
Optional. Configure the optional features.

**Type:** object

**Default:**

```
{"enableRestrictedFeaturesSet":false,"features":{"enableAndroidClient":false,"enableBandwidthControl":false,"enableBlackBerryClient":false,"enableCPPClient":false,"enableDotNETStandardClient":false,"enableFlashClient":false,"enableFlexClient":false,"enableGenericClient":false,"enableIOSClient":false,"enableJavaMEClient":false,"enableJavaSEClient":false,"enableJavascriptClient":false,"enableJmx":false,"enableMacOSClient":false,"enableMpn":false,"enableNodeJsClient":false,"enablePythonClient":false,"enableSilverlightClient":false,"enableTlsSsl":false,"enableTvOSClient":false,"enableVisionOSClient":false,"enableWatchOSClient":false,"maxDownstreamRate":"1"}}
```
### [license.enterprise.optionalFeatures.enableRestrictedFeaturesSet](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L547)
     
Optional. Restrict the feature set with respect to the license in use. If set to `true`, use the feature set detailed in `features`. If a required feature is not allowed by the license in use, the server will not start. If set to `false`, use the feature set specified by the license in use.

**Type:** bool

**Default:** `false`
### [license.enterprise.optionalFeatures.features](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L562)
     
Mandatory if `enableRestrictedFeaturesSet` is set to `true`. Set of features to enable for the ENTERPRISE edition. The `DEMO`, `EVALUATION`, and `STARTUP` license types by default allow all the optional features. For the other license types, the allowed optional features are determined by the specific license in use. You cannot turn on features that are not allowed by the license in use (the server would not start in such case). But you can turn off any feature that is allowed by the license in use. To know more, open the Welcome Page or the Monitoring Dashboard (Edition tab) of the running Lightstreamer Server. Note that, apart from the DEMO license type, the license is revalidated at regular intervals and this may cause the licensed feature set to change.

**Type:** object

**Default:**

```
{"enableAndroidClient":false,"enableBandwidthControl":false,"enableBlackBerryClient":false,"enableCPPClient":false,"enableDotNETStandardClient":false,"enableFlashClient":false,"enableFlexClient":false,"enableGenericClient":false,"enableIOSClient":false,"enableJavaMEClient":false,"enableJavaSEClient":false,"enableJavascriptClient":false,"enableJmx":false,"enableMacOSClient":false,"enableMpn":false,"enableNodeJsClient":false,"enablePythonClient":false,"enableSilverlightClient":false,"enableTlsSsl":false,"enableTvOSClient":false,"enableVisionOSClient":false,"enableWatchOSClient":false,"maxDownstreamRate":"1"}
```
### [license.enterprise.optionalFeatures.features.enableAndroidClient](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L590)
     
Mandatory. Android Client API.

**Type:** bool

**Default:** `false`
### [license.enterprise.optionalFeatures.features.enableBandwidthControl](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L575)
     
Mandatory. Bandwidth control.

**Type:** bool

**Default:** `false`
### [license.enterprise.optionalFeatures.features.enableBlackBerryClient](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L629)
     
Mandatory. BlackBerry Client API.

**Type:** bool

**Default:** `false`
### [license.enterprise.optionalFeatures.features.enableCPPClient](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L614)
     
Mandatory. C++ Client API.

**Type:** bool

**Default:** `false`
### [license.enterprise.optionalFeatures.features.enableDotNETStandardClient](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L611)
     
Mandatory. .NET Standard Client API. Includes also the old Windows .NET libraries: .NET PCL Client API, Unity Client API, .NET Client API, WinRT Client API, and Windows Phone Client API.

**Type:** bool

**Default:** `false`
### [license.enterprise.optionalFeatures.features.enableFlashClient](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L635)
     
Mandatory. Flash Client API.

**Type:** bool

**Default:** `false`
### [license.enterprise.optionalFeatures.features.enableFlexClient](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L596)
     
Mandatory. Flex and AIR Client API.

**Type:** bool

**Default:** `false`
### [license.enterprise.optionalFeatures.features.enableGenericClient](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L638)
     
Mandatory. Generic Client API.

**Type:** bool

**Default:** `false`
### [license.enterprise.optionalFeatures.features.enableIOSClient](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L593)
     
Mandatory. iOS Client API.

**Type:** bool

**Default:** `false`
### [license.enterprise.optionalFeatures.features.enableJavaMEClient](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L632)
     
Mandatory. Java ME Client API.

**Type:** bool

**Default:** `false`
### [license.enterprise.optionalFeatures.features.enableJavaSEClient](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L602)
     
Mandatory. Java SE Client API.

**Type:** bool

**Default:** `false`
### [license.enterprise.optionalFeatures.features.enableJavascriptClient](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L584)
     
Mandatory. JavaScript Client API.

**Type:** bool

**Default:** `false`
### [license.enterprise.optionalFeatures.features.enableJmx](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L581)
     
Mandatory. JMX Management API.

**Type:** bool

**Default:** `false`
### [license.enterprise.optionalFeatures.features.enableMacOSClient](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L617)
     
Mandatory. macOS Client API.

**Type:** bool

**Default:** `false`
### [license.enterprise.optionalFeatures.features.enableMpn](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L565)
     
Mandatory. Mobile Push Notifications.

**Type:** bool

**Default:** `false`
### [license.enterprise.optionalFeatures.features.enableNodeJsClient](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L587)
     
Mandatory. Node.js Client API.

**Type:** bool

**Default:** `false`
### [license.enterprise.optionalFeatures.features.enablePythonClient](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L605)
     
Mandatory. Python Client API.

**Type:** bool

**Default:** `false`
### [license.enterprise.optionalFeatures.features.enableSilverlightClient](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L599)
     
Mandatory. Silverlight Client API.

**Type:** bool

**Default:** `false`
### [license.enterprise.optionalFeatures.features.enableTlsSsl](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L578)
     
Mandatory. TLS/SSL Support.

**Type:** bool

**Default:** `false`
### [license.enterprise.optionalFeatures.features.enableTvOSClient](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L620)
     
Mandatory. tvOS Client API.

**Type:** bool

**Default:** `false`
### [license.enterprise.optionalFeatures.features.enableVisionOSClient](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L626)
     
Mandatory. visionOS Client API.

**Type:** bool

**Default:** `false`
### [license.enterprise.optionalFeatures.features.enableWatchOSClient](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L623)
     
Mandatory. watchOS Client API.

**Type:** bool

**Default:** `false`
### [license.enterprise.optionalFeatures.features.maxDownstreamRate](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L572)
     
Mandatory. Max message rate (downstream). Possible values: - `1` - `3` - `unlimited`

**Type:** string

**Default:** `"1"`
### [license.proxy](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L658)
     
Optional. Configure a proxy server for outbound Internet access, if necessary. Internet access is needed, depending on the above configuration, to reach the Online License Manager, to upload audit logs, and to check for software updates. The hostnames below must be reachable from the proxy on port 443: - https://clm1.lightstreamer.com/ (depending on the configuration) - https://clm2.lightstreamer.com/ (depending on the configuration) - https://service.lightstreamer.com/ (regardless of the configuration) Several methods are available for the proxy configuration, including PAC files, autodiscovery, and direct HTTP and SOCKS setup.

**Type:** object

**Default:**

```
{"enableProxyAutodiscovery":false,"httpProxies":[{"credentialsSecretRef":null,"host":null,"port":null,"scheme":null}],"networkInterface":null,"pacFiles":{"filePaths":[],"fileUrls":[]},"socksProxies":[{"credentialsSecretRef":null,"host":null,"port":null,"version":null}]}
```
### [license.proxy.enableProxyAutodiscovery](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L735)
     
Optional. If no proxy configuration is provided or the configured proxies are unreachable, an automatic proxy discovery attempt is made (via system environment check and WPAD).

**Type:** bool

**Default:** `false`
### [license.proxy.httpProxies](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L665)
     
Optional. List of HTTP Proxy Server configurations. The proxies are all checked and the first acceptable one is used. If any SOCKS proxy in `socksProxies` is configured too, it is checked in parallel with the defined HTTP proxies.

**Type:** list

**Default:** `[]`
### [license.proxy.httpProxies[0].credentialsSecretRef](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L684)
     
Mandatory if proxy authentication is required. The name of the Secret containing the credentials. The Secret must contain the keys `user` and `password`.
Mandatory if proxy authentication is required. The name of the Secret containing the credentials. The Secret must contain the keys `user` and `password`.

**Type:** string

**Default:** `nil`
### [license.proxy.httpProxies[0].host](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L670)
     
Optional but empty values are skipped. Host name or IP address of the proxy server. Examples: `proxy.mycompany.com`, `192.168.0.5`.

**Type:** string

**Default:** `nil`
### [license.proxy.httpProxies[0].port](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L673)
     
Optional. Port number of the proxy server.

**Type:** int

**Default:** `nil`
### [license.proxy.httpProxies[0].scheme](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L679)
     
Optional. Scheme of the proxy server. Possible values: - `http` - `https`

**Type:** string

**Default:** `nil`
### [license.proxy.networkInterface](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L739)
     
Optional. Specifies a NIC to use to access the external services, with or without a proxy.

**Type:** string

**Default:** `nil`
### [license.proxy.pacFiles](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L715)
     
Optional. Configure one or multiple proxy auto-configuration (PAC), files for simpler proxy configuration.

**Type:** object

**Default:** `{"filePaths":[],"fileUrls":[]}`
### [license.proxy.pacFiles.filePaths](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L724)
     
Optional. List of ConfigMap names and keys where the PAC files are stored.
Optional. List of ConfigMap names and keys where the PAC files are stored.

**Type:** list

**Default:** `[]`
### [license.proxy.pacFiles.fileUrls](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L718)
     
Optional. List of PAC file URLs to be used for proxy configuration.

**Type:** list

**Default:** `[]`
### [license.proxy.socksProxies](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L691)
     
Optional. List of SOCKS Proxy Server configurations. The proxies are all checked and the first acceptable one is used. If any HTTP proxy is configured in `httpProxies` too, it is checked in parallel with the defined SOCKS proxies.

**Type:** list

**Default:** `[]`
### [license.proxy.socksProxies[0].credentialsSecretRef](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L711)
     
Mandatory if proxy authentication is required. The name of the Secret containing the credentials. The Secret must contain the keys `user` and `password`.
Mandatory if proxy authentication is required. The name of the Secret containing the credentials. The Secret must contain the keys `user` and `password`.

**Type:** string

**Default:** `nil`
### [license.proxy.socksProxies[0].host](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L696)
     
Optional but empty values are skipped. Host name or IP address of the proxy server. Examples: `socks.mycompany.com`, `192.168.0.9`.

**Type:** string

**Default:** `nil`
### [license.proxy.socksProxies[0].port](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L699)
     
Optional. Port number of the SOCKS server.

**Type:** int

**Default:** `nil`
### [license.proxy.socksProxies[0].version](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L706)
     
Optional. Protocol version to use. Possible values: - `SOCKS4` - `SOCKS4a` - `SOCKS5`

**Type:** string

**Default:** `nil`

## Servers settings
 
### [servers](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L751)
     
Mandatory. Map of HTTP/S server socket configurations. Every entry in the map defines a specific listening socket configuration, which can then be referenced through the whole configuration. Defining multiple listening socket allows the coexistence of private and public ports. This allows the use of multiple address for accessing the Server via TLS/SSL, because different HTTPS sockets can use different keystores. In particular this is the case when the Server is behind load balancer and the `cluster.controlLinkAddress` setting is leveraged to ensure that all requests issued by the same client are dispatched to the same Server instance. At least one enabled server socket configuration must be provided.

**Type:** object

**Default:**

```
{"defaultServer":{"backlog":null,"clientIdentification":{"enableForwardsLogging":false,"enablePrivate":true,"enableProxyProtocol":false,"proxyProtocolTimeoutMillis":5000,"skipLocalForwards":0},"enableHttps":false,"enableWsfOnlyPolicy":false,"enabled":true,"listeningInterface":null,"name":"Lightstreamer HTTP Server","port":8080,"portType":"GENERAL_PURPOSE","responseHttpHeaders":{"add":[{"name":"X-Accel-Buffering","value":"no"}],"echo":[]},"sslConfig":{"allowCipherSuites":[],"allowProtocols":[],"enableClientAuth":false,"enableClientHintsForTlsSessionResumption":false,"enableMandatoryClientAuth":false,"enableStatelessTlsSessionResumption":null,"enableTlsRenegotiation":true,"enforceServerCipherSuitePreference":{"enabled":true,"order":"JVM"},"keystoreRef":null,"removeCipherSuites":[],"removeProtocols":["SSL","TLSv1$","TLSv1.1"],"tlsProvider":null,"tlsSessionCacheSize":null,"tlsSessionTimeoutSeconds":null,"truststoreRef":null}}}
```
### [servers.defaultServer](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L756)
     
The default HTTP server socket configuration. Its default values also apply to any other server socket defined in  `servers` for the settings it doesn't specify, except for `name` and `port`.
The default HTTP server socket configuration. Its default values also apply to any other server socket defined in  `servers` for the settings it doesn't specify, except for `name` and `port`.

**Type:** object

**Default:**

```
{"backlog":null,"clientIdentification":{"enableForwardsLogging":false,"enablePrivate":true,"enableProxyProtocol":false,"proxyProtocolTimeoutMillis":5000,"skipLocalForwards":0},"enableHttps":false,"enableWsfOnlyPolicy":false,"enabled":true,"listeningInterface":null,"name":"Lightstreamer HTTP Server","port":8080,"portType":"GENERAL_PURPOSE","responseHttpHeaders":{"add":[{"name":"X-Accel-Buffering","value":"no"}],"echo":[]},"sslConfig":{"allowCipherSuites":[],"allowProtocols":[],"enableClientAuth":false,"enableClientHintsForTlsSessionResumption":false,"enableMandatoryClientAuth":false,"enableStatelessTlsSessionResumption":null,"enableTlsRenegotiation":true,"enforceServerCipherSuitePreference":{"enabled":true,"order":"JVM"},"keystoreRef":null,"removeCipherSuites":[],"removeProtocols":["SSL","TLSv1$","TLSv1.1"],"tlsProvider":null,"tlsSessionCacheSize":null,"tlsSessionTimeoutSeconds":null,"truststoreRef":null}}
```
### [servers.defaultServer.backlog](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L782)
     
Optional. Size of the system buffer for incoming TCP connections Overrides the default system setting.

**Type:** int

**Default:** `the system setting`
### [servers.defaultServer.clientIdentification](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L890)
     
Optional. Settings that allow for better recognition of the remote address of the connected clients. This can be done in two ways:  - By taking advantage of the `X-Forwarded-For` HTTP header, that   intermediate HTTP proxies and level-7 Load Balancers usually set to   supply connection routing information in an incremental way (this is   done through the `skipLocalForwards` setting).  - By receiving the routed address directly from a TCP reverse proxy or   level-4 Load Balancer through the Proxy Protocol, when the proxy is   configured to do so (this is done through the `enableProxyProtocol`   setting).  The two techniques can also coexist, but, in that case, the address through the proxy protocol would always be considered as the real client address and all addresses in the chain specified in `X-Forwarded-For` would be considered as written by client-side proxies. The address determined in this way will be used in all cases in which the client address is reported or checked. For logging purposes, the connection endpoint will still be written, but the real remote address, if available and different, will be added. The detected address may also be sent to the clients, depending on the Client SDK in use.

**Type:** object

**Default:**

```
{"enableForwardsLogging":false,"enablePrivate":true,"enableProxyProtocol":false,"proxyProtocolTimeoutMillis":5000,"skipLocalForwards":0}
```
### [servers.defaultServer.clientIdentification.enableForwardsLogging](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L957)
     
Optional. If set to `true`, causes the list of entries of the `X-Forwarded-For` header, when available, to be added to log lines related to the involved HTTP request or Websocket. If `skipLocalForwards` is nonzero, only the entries farther than the determined "real" remote address are included. These entries are expected to be written by client-side proxies.

**Type:** bool

**Default:** `false`
### [servers.defaultServer.clientIdentification.enablePrivate](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L900)
     
Optional. If set to `true`, prevents the determined address from being sent to the clients. In fact, the address is notified to the client upon connection and it is made available to application code by the most recent Unified Client SDKs through the `clientIp` property in the `ConnectionDetails` class. For instance, the flag can and should be set to `true` in case the identification of the remote address is not properly tuned and the determined address may be a local one.

**Type:** bool

**Default:** `true`
### [servers.defaultServer.clientIdentification.enableProxyProtocol](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L918)
     
Optional. If set to `true`, instructs the Server that the connection endpoint is a reverse proxy or load balancer that sends client address information through the Proxy Protocol. The received address and port will be used as the real client address and port. In particular, they will appear in all log lines for this client (but for the `logging.loggers.lightstreamerLogger.subLoggers.connections` logger). On the other hand, the reported protocol will always refer to the actual connection. There is no dynamic detection of the proxy protocol; hence, if enabled, all connections to this port must use it (for instance, any health check requests should be configured properly on the proxy) and, if not, no connection can speak the proxy protocol, otherwise the outcome would be unspecified. On the other hand, if enabled, both proxy protocol version 1 and 2 are handled; only information for normal TCP connections is considered.

**Type:** bool

**Default:** `false`
### [servers.defaultServer.clientIdentification.proxyProtocolTimeoutMillis](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L929)
     
Optional. Timeout applied while reading for information through the proxy protocol, when enabled. Note that a reverse proxy or load balancer speaking the proxy protocol is bound to send information immediately after connection start; so the timeout is expected to only apply to cases of wrong configuration, local network issues or illegal access to this port. The time actually considered may be approximated and may be a few seconds higher, for internal performance reasons. A `0` value suppresses the check.

**Type:** int

**Default:** `5000`
### [servers.defaultServer.clientIdentification.skipLocalForwards](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L949)
     
Optional but nonzero values forbidden if `enableProxyProtocol` is set to `true`. Number of entries in the `X-Forwarded-For` header that are expected to be supplied on each HTTP request (including Websocket handshake) by the intermediate nodes (e.g. reverse proxies, load balancers) that stand in the local environment. If N entries are expected from local nodes, this means that the Nth-nearest entry corresponds to the node connected to the farthest local intermediate node, hence to the client. So, that entry will be used as the real client address. In particular, it will appear in all log lines that refer to the involved HTTP request or Websocket. If set to `0` or left at the default, all entries in `X-Forwarded-For` will be considered as written by client-side proxies, hence the connection endpoint address will be used (unless, of course, `enableProxyProtocol` is set to `true`, which overrides the behavior). Note that a similar correction for port and protocol is not applied; hence, when an address corrected through a nonzero setting is reported, any port and protocol associated will still refer to the actual connection.

**Type:** int

**Default:** `0`
### [servers.defaultServer.enableHttps](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L777)
     
Optional. Enables the HTTPS protocol. HTTPS service is an optional feature, available depending on Edition and License Type. To know what features are enabled by your license, please see the License `tab` of the Monitoring Dashboard (by default, available at `/dashboard`). See `sslConfig` for general details on TLS/SSL configuration.

**Type:** bool

**Default:** `false`
### [servers.defaultServer.enableWsfOnlyPolicy](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L831)
     
Optional. If set to `true`, declares that the port is only devoted to receive requests from clients based on the UCM (Unified Client Model) family of Client SDKs (available since 2023). These clients create the sessions with a "websocket-first" policy, which doesn't involve control connections but for rare cases. For this reason, if `portType` is set to `CREATE_ONLY`, the policy prevents some restrictive actions that are not useful in this case. On the other hand, if `portType` is set to `GENERAL_PURPOSE`, the policy enables some restrictive actions that are not undertaken by default, since they may affect control connections for sessions already established. The Server will not enforce the restriction for clients that don't follow the websocket-first policy, but it will log a warning.

**Type:** bool

**Default:** `false`
### [servers.defaultServer.enabled](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L759)
     
Optional. Enables this socket configuration.

**Type:** bool

**Default:** `true`
### [servers.defaultServer.listeningInterface](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L865)
     
Optional. Can be used on a multihomed host to specify the IP address to bind the server socket to.

**Type:** string

**Default:** `accept connections on any/all local addresses`
### [servers.defaultServer.name](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L766)
     
Mandatory. The name of the HTTP/S server. Note that it is notified to the client upon connection and it is made available to application code by the Unified Client SDKs through the `serverSocketName` property in the `ConnectionDetails` class. It must be an ASCII string with no control characters and it must be unique among all server configurations.
Mandatory. The name of the HTTP/S server. Note that it is notified to the client upon connection and it is made available to application code by the Unified Client SDKs through the `serverSocketName` property in the `ConnectionDetails` class. It must be an ASCII string with no control characters and it must be unique among all server configurations.

**Type:** string

**Default:** `"Lightstreamer HTTP Server"`
### [servers.defaultServer.port](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L769)
     
Mandatory. Listening TCP port.

**Type:** int

**Default:** `8080`
### [servers.defaultServer.portType](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L817)
     
Optional. Provides meta-information on how this listening socket will be used, according with the deployment configuration. This can inform the Server of a restricted set of requests expected on the port, which may improve the internal backpressure mechanisms.  If set to `CREATE_ONLY`, declares that the port is only devoted to `S` connections, according with the provided Clustering.pdf document.  If set to `CONTROL_ONLY`, declares that the port is only devoted to `CR` connections, according with the provided Clustering.pdf document. The Server will enforce the restriction.  If set to `PRIORITY`, requests issued to this port will follow a fast track. In particular, they will be never enqueued to the SERVER thread pool, but only the `ACCEPT` pool; and they will not be subject to any backpressure-related limitation (like `load.acceptPoolMaxQueue`). This should ensure that the requests will be fulfilled as soon as possible, even when the Server is overloaded. Such priority port is, therefore, ideal for opening the Monitoring Dashboard to inspect overload issues in place. It can also be used to open sessions on a custom Adapter Set, but, in that case, any thread pool specifically defined for the Adapters will be entered, with possible enqueueing. Anyway, such port is only meant for internal use and it is recommended not to leave it publicly accessible. Furthermore, in case of HTTPS server socket (`enableHttps` set to `true`) TLS-handshake-related tasks will not be enqueued to the `TLS-SSL HANDSHAKE` or `TLS-SSL AUTHENTICATION` thread pool, but only to a dedicated pool. If set to `GENERAL_PURPOSE`, the port can be used for any kind of request. It can always be set in case of doubts. Note that ports can be `CREATE_ONLY` or `CONTROL_ONLY` only depending on client behavior. For clients based on LS SDK libraries, this is related to the use of the `cluster.controlLinkAddress` setting. Usage examples are provided in the Clustering.pdf document.

**Type:** string

**Default:** `"GENERAL_PURPOSE"`
### [servers.defaultServer.responseHttpHeaders](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L843)
     
Optional. Settings that allow some control over the HTTP headers of the provided responses. Header lines can only be added to those used by the Server, either by specifying their value or by copying them from the request. Multiple rules can be defined; their order is ignored. In any case of replicated header fields, multiple lines will be inserted; it is assumed that multiple occurrences are allowed for those fields. No syntax and consistency checks are performed on the resulting HTTP headers; only custom or non-critical fields should be used. The header names involved are always converted to lower case.

**Type:** object

**Default:**

```
{"add":[{"name":"X-Accel-Buffering","value":"no"}],"echo":[]}
```
### [servers.defaultServer.responseHttpHeaders.add](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L856)
     
Optional. Requests to add to the HTTP response header a line with the specified `name` (mandatory) and `value` (optional). The suggested setting for _X-Accel-Buffering_ may help to enable streaming support when proxies of several types are involved. Set to `[]` to add no headers.

**Type:** list

**Default:** `[{"name":"X-Accel-Buffering","value":"no"}]`
### [servers.defaultServer.responseHttpHeaders.echo](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L848)
     
Optional. Requests to look for any header lines for the specified field name on the HTTP request header and to copy them to the HTTP response header.

**Type:** list

**Default:** `[]`
### [servers.defaultServer.sslConfig](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L961)
     
Mandatory if `enableHttps` is `true`. TLS/SSL settings for this socket configuration.

**Type:** object

**Default:**

```
{"allowCipherSuites":[],"allowProtocols":[],"enableClientAuth":false,"enableClientHintsForTlsSessionResumption":false,"enableMandatoryClientAuth":false,"enableStatelessTlsSessionResumption":null,"enableTlsRenegotiation":true,"enforceServerCipherSuitePreference":{"enabled":true,"order":"JVM"},"keystoreRef":null,"removeCipherSuites":[],"removeProtocols":["SSL","TLSv1$","TLSv1.1"],"tlsProvider":null,"tlsSessionCacheSize":null,"tlsSessionTimeoutSeconds":null,"truststoreRef":null}
{"allowCipherSuites":[],"allowProtocols":[],"enableClientAuth":false,"enableClientHintsForTlsSessionResumption":false,"enableMandatoryClientAuth":false,"enableStatelessTlsSessionResumption":null,"enableTlsRenegotiation":true,"enforceServerCipherSuitePreference":{"enabled":true,"order":"JVM"},"keystoreRef":null,"removeCipherSuites":[],"removeProtocols":["SSL","TLSv1$","TLSv1.1"],"tlsProvider":null,"tlsSessionCacheSize":null,"tlsSessionTimeoutSeconds":null,"truststoreRef":null}
```
### [servers.defaultServer.sslConfig.allowCipherSuites](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L1001)
     
Optional but forbidden if `removeCipherSuites` is used. Specifies all the cipher suites allowed for the TLS/SSL interaction, provided that they are included, with the specified name, in the set of "supported" cipher suites of the underlying Security Provider. The default set of the "supported" cipher suites is logged at startup by the `logging.loggers.lightstreamerLogger.subLoggers.io.ssl` logger at `DEBUG` level. If not used, the `removeCipherSuites` setting is considered; hence, if `removeCipherSuites` is also not used, all cipher suites enabled by the Security Provider will be available. The order in which the cipher suites are specified can be enforced as the server-side preference order (see `enforceServerCipherSuitePreference`).

**Type:** list

**Default:** `[]`
### [servers.defaultServer.sslConfig.allowProtocols](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L1061)
     
Optional but forbidden if `removeProtocols` is used. Specifies one or more protocols allowed for the TLS/SSL interaction, among the ones supported by the underlying Security Provider. For Oracle JVMs, the available names are the "SSLContext Algorithms" listed here: https://docs.oracle.com/en/java/javase/17/docs/specs/security/standard-names.html#sslcontext-algorithms If not specified, the `removeProtocols` setting is considered; hence, if `removeProtocols` is also not used, all protocols enabled by the Security Provider will be available.

**Type:** list

**Default:** `[]`
### [servers.defaultServer.sslConfig.enableClientAuth](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L1144)
     
Optional. If enabled, the client must provide the Metadata Adapter with the "principal" included in the client TLS/SSL certificate, when available. If set to `true`, upon each client connection, the availability of a client TLS/SSL certificate is checked. If available, the included identification data will be supplied to the Metadata Adapter upon calls to the authentication method. If set to `false`, no certificate information is supplied to the Metadata Adapter upon calls to the authentication method and no check is done on the client certificate. Note that a check on the client certificate can also be requested through `enableMandatoryClientAuth`.

**Type:** bool

**Default:** `false`
### [servers.defaultServer.sslConfig.enableClientHintsForTlsSessionResumption](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L1130)
     
Optional. If set to `true`, tries to improve the TLS session resumption feature by providing the underlying Security Provider with information on the client IPs and ports. This makes sense only if client IPs can be determined (see `servers.{}.clientIdentification`).

**Type:** bool

**Default:** `false`
### [servers.defaultServer.sslConfig.enableMandatoryClientAuth](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L1154)
     
Optional. Request to only allow clients provided with a valid TLS/SSL certificate. If set to `true`, upon each client connection, a valid TLS/SSL certificate is requested to the client in order to accept the connection. If set to `false`, no check is done on the client certificate. Note that a certificate can also be requested to the client as a consequence of `enableClientAuth`.

**Type:** bool

**Default:** `false`
### [servers.defaultServer.sslConfig.enableStatelessTlsSessionResumption](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L1098)
     
Optional. Instructs the underlying Security Provider on whether to use stateless (when `true`) or stateful (when `false`) session resumption on this port, if supported (possibly depending on the protocol version in use). Note that stateful resumption implies the management of a TLS session cache, whereas stateless resumption is slightly more demanding in terms of CPU and bandwidth. Note, however, that this setting is currently supported only if the Conscrypt Security Provider is used. For instance, with the default SunJSSE Security Provider, the use of stateful or stateless resumption can only be configured at global JVM level, through the `jdk.tls.server.enableSessionTicketExtension` JVM property. If not specified, the type of resumption will be decided by the underlying Security Provider, based on its own configuration.

**Type:** bool

**Default:** `nil`
### [servers.defaultServer.sslConfig.enableTlsRenegotiation](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L1050)
     
Optional. If set to `false`, causes any client-initiated TLS renegotiation request to be refused by closing the connection. This policy may be evaluated in a trade-off between encryption strength and performance risks. Note that, with the default SunJSSE Security Provider, a better way to achieve the same at a global JVM level is by setting the dedicated `jdk.tls.rejectClientInitiatedRenegotiation` JVM property to `true`.

**Type:** bool

**Default:** `true`
### [servers.defaultServer.sslConfig.enforceServerCipherSuitePreference](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L1026)
     
Optional. Determines which side should express the preference when multiple cipher suites are in common between server and client. Note, however, that the underlying Security Provider may ignore this setting. This is the case, for instance, of the Conscrypt provider.

**Type:** object

**Default:** `{"enabled":true,"order":"JVM"}`
### [servers.defaultServer.sslConfig.enforceServerCipherSuitePreference.enabled](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L1033)
     
Optional. If set to `true`, the Server will choose the cipher suite based on its preference order, specified through `order`. If set to `false`, the Server will get a cipher suite based on the preference order specified by the client. For instance, the client might privilege faster, but weaker, suites.

**Type:** bool

**Default:** `true`
### [servers.defaultServer.sslConfig.enforceServerCipherSuitePreference.order](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L1041)
     
Optional. Preference order for choosing the cipher suite. If set to `JVM`, ordering is delegated to the underlying Security Provider, which, usually, prioritizes the strongest suites. If set to `config` (which is allowed only if `allowCipherSuites` is used), the order in which the `allowCipherSuites` elements are specified determines the preference order.

**Type:** string

**Default:** `"JVM"`
### [servers.defaultServer.sslConfig.keystoreRef](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L987)
     
Mandatory. The reference to a keystore configuration (defined in `keystores`). The access to the included certificates is subject to the following constraints: - Only the first certificated found in the keystore ca be sent to the   client. - The password for the keystore and the password of the included   certificate should be the same. - The support of keystore contents may depend on the Security Provider   in use; for instance, keystores with dual RSA/ECC certificates are not   fully supported by the Conscrypt provider. See the `keystores.myServerKeystore` settings for general details on keystore configuration.

**Type:** string

**Default:** `nil`
### [servers.defaultServer.sslConfig.removeCipherSuites](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L1019)
     
Optional but forbidden if `allowCipherSuites` is used. Pattern to be matched against the names of the enabled cipher suites in order to remove the matching ones from the enabled cipher suites set. Any pattern in java.util.regex.Pattern format can be specified. This allows for customization of the choice of the cipher suites to be used for incoming https connections (note that restricting the set of available cipher suites may cause some client requests to be rejected). When this setting is used, the server-side preference order of the cipher suites is determined by the underlying Security Provider. Note that the selection is operated on the default set of the cipher suites "enabled" by the Security Provider, not on the wider set of the "supported" cipher suites. The default set of the "enabled" cipher suites is logged at startup by the `logging.loggers.lightstreamerLogger.subLoggers.io.ssl` logger at `DEBUG` level.

**Type:** list

**Default:** `[]`
### [servers.defaultServer.sslConfig.removeProtocols](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L1079)
     
Optional but forbidden if `allowProtocols` is used. Pattern to be matched against the names of the enabled TLS/SSL protocols in order to remove the matching ones from the enabled protocols set. Any pattern in java.util.regex.Pattern format can be specified. This allows for customization of the choice of the TLS/SSL protocols to be used for an incoming https connection (note that reducing the set of available protocols may cause some client requests to be refused). Note that the selection is operated on the default set of the protocols "enabled" by the Security Provider, not on the wider set of the "supported" protocols. The default set of the "enabled" protocols is logged at startup by the `logging.loggers.lightstreamerLogger.subLoggers.io.ssl` logger at `DEBUG` level. Set to `[]` to remove no protocols.
Optional but forbidden if `allowProtocols` is used. Pattern to be matched against the names of the enabled TLS/SSL protocols in order to remove the matching ones from the enabled protocols set. Any pattern in java.util.regex.Pattern format can be specified. This allows for customization of the choice of the TLS/SSL protocols to be used for an incoming https connection (note that reducing the set of available protocols may cause some client requests to be refused). Note that the selection is operated on the default set of the protocols "enabled" by the Security Provider, not on the wider set of the "supported" protocols. The default set of the "enabled" protocols is logged at startup by the `logging.loggers.lightstreamerLogger.subLoggers.io.ssl` logger at `DEBUG` level. Set to `[]` to remove no protocols.

**Type:** list

**Default:** `["SSL","TLSv1$","TLSv1.1"]`
### [servers.defaultServer.sslConfig.tlsProvider](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L973)
     
Optional. If defined, overrides the default JVM's Security Provider configured in the java.security file of the JDK installation. This allows the use of different Security Providers dedicated to single listening ports. When configuring a Security Provider, the related libraries should be added to the Server classpath. This is not needed for the Conscrypt provider, which is already available in the Server distribution (but note that the library includes native code that only targets the main platforms).

**Type:** string

**Default:** `the default JVM's Security Provider`
### [servers.defaultServer.sslConfig.tlsSessionCacheSize](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L1111)
     
Optional. Size of the cache used by the TLS implementation to handle TLS session resumptions when stateful resumption is configured (see `enableStatelessTlsSessionResumption`). A value of `0` means no size limit. Note, however, that the underlying Security Provider may ignore this setting (possibly depending on the protocol version in use). If not specified, the cache size is decided by the underlying Security Provider. For the default SunJSSE, it is `20480` TLS sessions, unless configured through the `javax.net.ssl.sessionCacheSize` JVM property. If not specified, decided by the underlying Security Provider's configuration.

**Type:** int

**Default:** `nil`
### [servers.defaultServer.sslConfig.tlsSessionTimeoutSeconds](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L1124)
     
Optional. Maximum time in which a TLS session is kept available to the client for resumption. This holds for both stateless and stateful TLS resumption (see `enableStatelessTlsSessionResumption`). In the latter case, the session also has to be kept in a cache. A value of `0` means no time limit. Note, however, that the underlying Security Provider may ignore this setting (possibly depending on the protocol version in use). If not specified, the maximum time is decided by the underlying Security Provider. For the default SunJSSE, it is `86400` seconds, unless configured through the `jdk.tls.server.sessionTicketTimeout` JVM property.

**Type:** int

**Default:** `nil`
### [servers.defaultServer.sslConfig.truststoreRef](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L1168)
     
Mandatory if at least one of `enableClientAuth` and `enableMandatoryClientAuth` is set to `true`. The reference to a keystore to be used by the HTTPS service to accept client certificates. It can be used to supply client certificates that should be accepted, in addition to those with a valid certificate chain, for instance while testing with self-signed certificates. See `keystoreRef` and `keystores.myServerKeystore` for further details about keystore configuration. Note that the further constraints reported there with regard to accessing the certificates in a JKS keystore don't hold in this case, where the latter is used as a truststore. Moreover, the handling of keystore replacement doesn't apply here.

**Type:** string

**Default:** `nil`

## Keystores settings
 
### [keystores](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L1173)
     
Map of Keystores definition. Every entry in the map defines a specific keystore configuration, which can then be referenced through the whole configuration.

**Type:** object

**Default:**

```
{"myServerKeystore":{"keyPasswordSecretRef":null,"keystoreFileSecretRef":{"key":"myserver.keystore","name":"myserver-keystore-secret"},"keystorePasswordSecretRef":{"key":"myserver-keystore.keypass","name":"myserver-keystore-keypass-secret"},"type":"JKS"}}
```
### [keystores.myServerKeystore](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L1185)
     
Example of Keystore definition used by HTTPS server socket configurations and other settings that require a keystore. The default values used here reference the JKS keystore file `myserver.keystore`, which is provided out of the box (and stored in the `myserver-keystore-secret` Secret, along with the password stored in the `myserver-keystore-keypass-secret` Secret), and obviously contains an invalid certificate. In order to use it for your experiments, remember to add a security exception to your browser. This example can be used as a template to define your own keystore configurations.
Example of Keystore definition used by HTTPS server socket configurations and other settings that require a keystore. The default values used here reference the JKS keystore file `myserver.keystore`, which is provided out of the box (and stored in the `myserver-keystore-secret` Secret, along with the password stored in the `myserver-keystore-keypass-secret` Secret), and obviously contains an invalid certificate. In order to use it for your experiments, remember to add a security exception to your browser. This example can be used as a template to define your own keystore configurations.

**Type:** object

**Default:**

```
{"keyPasswordSecretRef":null,"keystoreFileSecretRef":{"key":"myserver.keystore","name":"myserver-keystore-secret"},"keystorePasswordSecretRef":{"key":"myserver-keystore.keypass","name":"myserver-keystore-keypass-secret"},"type":"JKS"}
```
### [keystores.myServerKeystore.keyPasswordSecretRef](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L1212)
     
Optional but only effective if this keystore is referenced by  the Kafka Connector configuration. The Secret name and key where the password of the private key in the keystore is stored.
Optional but only effective if this keystore is referenced by  the Kafka Connector configuration. The Secret name and key where the password of the private key in the keystore is stored.

**Type:** object

**Default:** `nil`
### [keystores.myServerKeystore.keystoreFileSecretRef](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L1199)
     
Mandatory if type is set to `JKS` or `PKCS12`. The Secret name and key where the keystore file is stored.
Mandatory if type is set to `JKS` or `PKCS12`. The Secret name and key where the keystore file is stored.

**Type:** object

**Default:**

```
{"key":"myserver.keystore","name":"myserver-keystore-secret"}
```
### [keystores.myServerKeystore.keystorePasswordSecretRef](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L1205)
     
Mandatory if type is set to `JKS` or `PKCS12`. The Secret name and key where the keystore password is stored.
Mandatory if type is set to `JKS` or `PKCS12`. The Secret name and key where the keystore password is stored.

**Type:** object

**Default:**

```
{"key":"myserver-keystore.keypass","name":"myserver-keystore-keypass-secret"}
```
### [keystores.myServerKeystore.type](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L1195)
     
Optional. The keystore type. The currently supported types are: - `JKS`, which is the Sun/Oracle's custom keystore type, whose support is    made available by every Java installation. - `PKCS12`, which is supported by all recent Java installations. - `PKCS11`, which as a bridge to an external PKCS11 implementation;   this is an experimental extension; contact Lightstreamer Support for   details.

**Type:** string

**Default:** `"JKS"`

## Global socket settings
 
### [globalSocket](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L1217)
     
Mandatory. Global socket configuration.

**Type:** object

**Default:**

```
{"handshakeTimeoutMillis":4000,"readTimeoutMillis":20000,"requestLimit":50000,"webSocket":{"maxClosingWaitMillis":null,"maxOutboundFrameSize":16384,"maxPongDelayMillis":0},"writeTimeoutMillis":120000}
```
### [globalSocket.handshakeTimeoutMillis](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L1236)
     
Optional. Longest inactivity time accepted while waiting for a slow operation during a TLS/SSL handshake. This involves both reads, writes, and encryption tasks managed by the `TLS-SSL HANDSHAKE` or `TLS-SSL AUTHENTICATION` internal pools. If this value is exceeded, the socket is closed. The time actually considered may be approximated and may be a few seconds higher, for internal performance reasons. A `0` value suppresses the check.

**Type:** int

**Default:** `4000`
### [globalSocket.readTimeoutMillis](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L1226)
     
Mandatory. Longest inactivity time accepted while waiting for a slow request to be received. If this value is exceeded, the socket is closed. Reusable HTTP connections are also closed if they are not reused for longer than this time. The time actually considered may be approximated and may be a few seconds higher, for internal performance reasons. A `0` value suppresses the check.

**Type:** int

**Default:** `20000`
### [globalSocket.requestLimit](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L1246)
     
Optional. Maximum length in bytes accepted for a request. For an HTTP GET request, the limit applies to the whole request, including the headers. For an HTTP POST request, the limit applies to the header part and the body part separately. For a request over a WebSocket, the limit applies to the request message payload. If set to an empty, `null`, or `0` value, no limit is posed.

**Type:** int

**Default:** `50000`
### [globalSocket.webSocket](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L1257)
     
Mandatory. WebSocket support configuration.

**Type:** object

**Default:**

```
{"maxClosingWaitMillis":null,"maxOutboundFrameSize":16384,"maxPongDelayMillis":0}
```
### [globalSocket.webSocket.maxClosingWaitMillis](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L1271)
     
Optional. Maximum time the Server is allowed to wait for the client "close" frame, in case the Server is sending its own close" frame first, in order to try to close the connection in a clean way. If not specified, no timeout is set and the global `globalSocket.readTimeoutMillis` value applies.

**Type:** int

**Default:** `nil`
### [globalSocket.webSocket.maxOutboundFrameSize](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L1277)
     
Optional. Maximum payload size allowed for an outbound frame. When larger updates have to be sent, the related WebSocket messages will be split into multiple frames. The Server may enforce a lower limit for this setting.

**Type:** int

**Default:** `16384`
### [globalSocket.webSocket.maxPongDelayMillis](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L1264)
     
Optional. Maximum time the Server is allowed to wait before answering to a client "ping" request. In case a client sends very frequent "ping" requests, only the "pong" associated with the most recent request received is sent, while the previous requests will be ignored. Note that the above is possible also when `0` is specified.

**Type:** int

**Default:** `0`
### [globalSocket.writeTimeoutMillis](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L1254)
     
Optional. Longest operation time accepted while writing data on a socket. If this value is exceeded, the socket is closed. Note that this may also affect very slow clients. The time actually considered may be approximated and may be a few seconds higher, for internal performance reasons. If set to an empty, `null`, or `0` value, the check is suppressed.

**Type:** int

**Default:** `120000`

## Security settings
 
### [security](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L1280)
     
Mandatory. Security configuration.

**Type:** object

**Default:**

```
{"allowedDomains":[],"crossDomainPolicy":{"acceptCredentials":true,"acceptExtraHeaders":"","allowAccessFrom":{"fromEveryWhere":{"enabled":false,"host":"*","port":"*","scheme":"*"}},"enabled":true,"optionsMaxAgeSeconds":3600},"enableCookiesForwarding":false,"enableProtectedJs":true,"serverIdentificationPolicy":"MINIMAL"}
{"allowedDomains":[],"crossDomainPolicy":{"acceptCredentials":true,"acceptExtraHeaders":"","allowAccessFrom":{"fromEveryWhere":{"enabled":false,"host":"*","port":"*","scheme":"*"}},"enabled":true,"optionsMaxAgeSeconds":3600},"enableCookiesForwarding":false,"enableProtectedJs":true,"serverIdentificationPolicy":"MINIMAL"}
```
### [security.allowedDomains](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L1441)
     
Optional. List of Origin domains or subdomains to be allowed by the browsers to access data on HTML pages supplied by this Server. This was one of the ways used by the Web (Unified API) Client SDK earlier than 8.0.0 to request streaming data; see the Client Guide for these Web (Unified API) Client SDK versions for details on which use cases involve accessing data through HTML pages. In this kind of requests, the requesting page should be allowed by the browser to access data contained in the Server-originated page only if both pages declare a common subdomain. So, the page should declare a subdomain as its `document.domain` property and will ask the Server to declare the same subdomain on the response page. In that case, the Server will be allowed to set the requested subdomain as the `document.domain` property of the data page only if configured here, otherwise the whole request will be refused. On the other hand, if no setting is provided, then this check is disabled. Note that, in any case, the consistency of the declared subdomain with the url used to request the data page must be ensured by the browser. If the requesting page doesn't specify any subdomain for the response, the request will always be allowed; in this case, a same-domain access to the Server data page will be performed by the browser.

**Type:** list

**Default:** `[]`
### [security.crossDomainPolicy](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L1338)
     
Mandatory. Configuration of the origins to be allowed by the browsers to consume responses to requests sent to this Server through cross-origin XHR or through WebSockets; in fact, when a requesting page asks for streaming data in this way, the browser should specify the page origin through the `Origin` HTTP header, to give the Server a chance to accept or refuse the request. This is the most common way streaming data is requested by the Web (Unified API) Client Library. You can see the Client Guide for the Web (Unified API) Client SDK earlier than 8.0.0 for details on all the possible use cases. If a request origin is not matched against any of the configured rules, a Websocket initiation request will be refused, whereas a HTTP request will not be denied (i.e.: a 200 OK will be returned) but the response body will be left empty, in accordance with the CORS specifications. If no origin is specified by the user-agent, the request will always be accepted. Note that sending the Origin header is a client-side duty. In fact, most modern browsers, upon a request for a cross-origin XHR or WebSocket by a page, will send the Origin header, while older browsers will directly fail to send the request. Non-browser clients usually don't have to perform origin checks; so they don't send the Origin header and thus their requests are always authorized.

**Type:** object

**Default:**

```
{"acceptCredentials":true,"acceptExtraHeaders":"","allowAccessFrom":{"fromEveryWhere":{"enabled":false,"host":"*","port":"*","scheme":"*"}},"enabled":true,"optionsMaxAgeSeconds":3600}
{"acceptCredentials":true,"acceptExtraHeaders":"","allowAccessFrom":{"fromEveryWhere":{"enabled":false,"host":"*","port":"*","scheme":"*"}},"enabled":true,"optionsMaxAgeSeconds":3600}
```
### [security.crossDomainPolicy.acceptCredentials](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L1364)
     
Optional. Specify if the server should authorize the client to send its credentials on a CORS request. This setting does not impact the user/password sent over the Lightstreamer protocol, but, if set to `false`, might prevent, or force a fallback connection, on clients sending CORS requests carrying cookies, http-basic-authentication or client-side certificates.

**Type:** bool

**Default:** `true`
### [security.crossDomainPolicy.acceptExtraHeaders](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L1356)
     
Optional. In case the client wishes to send custom headers to the server, it requires approval from the server itself. This setting permits to specify a comma separated list of extra headers to be allowed in the client requests. Note that a space is expected after each comma (e.g.: `acceptExtraHeaders: "custom-header1, custom-header2"`).

**Type:** string

**Default:** `""`
### [security.crossDomainPolicy.allowAccessFrom](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L1369)
     
Optional. Map of Origins allowed to consume responses to cross-origin requests. Every entry in the map is a rule against which the Origin header will be checked.

**Type:** object

**Default:**

```
{"fromEveryWhere":{"enabled":false,"host":"*","port":"*","scheme":"*"}}
{"fromEveryWhere":{"enabled":false,"host":"*","port":"*","scheme":"*"}}
```
### [security.crossDomainPolicy.allowAccessFrom.fromEveryWhere](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L1373)
     
Optional. Defines a rule against which Origin headers will be checked.

**Type:** object

**Default:**

```
{"enabled":false,"host":"*","port":"*","scheme":"*"}
```
### [security.crossDomainPolicy.allowAccessFrom.fromEveryWhere.enabled](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L1376)
     
Optional. Enables this specific cross-origin rule.

**Type:** bool

**Default:** `false`
### [security.crossDomainPolicy.allowAccessFrom.fromEveryWhere.host](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L1390)
     
Mandatory. A valid host name, IPv4 or IPv6 representing, an authorized Origin. Also a `*` is accepted with the meaning of "any host or IP". If a host name is specified it can be prefixed with a wildcard as long as at least the second level domain is explicitly specified (i.e.: `*.my-domain.com` and `*.sites.my-domain.com` are valid entries while `*.com` is not).

**Type:** string

**Default:** `"*"`
### [security.crossDomainPolicy.allowAccessFrom.fromEveryWhere.port](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L1393)
     
Mandatory. A a valid port or `*` to specify any port.

**Type:** string

**Default:** `"*"`
### [security.crossDomainPolicy.allowAccessFrom.fromEveryWhere.scheme](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L1381)
     
Mandatory. A valid scheme name (usually http or https) or `*`; the latter matches both http and https scheme, but it doesn't match other schemes.

**Type:** string

**Default:** `"*"`
### [security.crossDomainPolicy.enabled](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L1341)
     
Optional. Enables this cross-domain policy configuration.

**Type:** bool

**Default:** `true`
### [security.crossDomainPolicy.optionsMaxAgeSeconds](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L1349)
     
Optional. In case an HTTP OPTIONS request is sent to authorize future requests, the server allows the client to store the result of such OPTIONS for the specified number of seconds. Thus a previously authorized client may not give up its authorization, even if the related origin is removed from the list and the server is restarted, until its authorization expires.

**Type:** int

**Default:** `3600`
### [security.enableCookiesForwarding](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L1315)
     
Optional. Use this setting to enable the forwarding of the cookies to the Metadata Adapter upon calls to the authentication method. Please note that in any case cookies should not be used to authenticate users, otherwise, having `enableProtectedJs` set to `false` and/or a too permissive policy in the `crossDomainPolicy` will expose the server to CSRF attacks. If set to `true`, cookies are forwarded to the Metadata Adapter. If set to `false`, cookies are hidden from the Metadata Adapter.

**Type:** bool

**Default:** `false`
### [security.enableProtectedJs](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L1305)
     
Optional. Disabling of the protection for JavaScript pages, supplied by the Server, that carry user data. JavaScript pages can be supplied upon requests by old versions of the Web and Node.js (Unified API) Client Libraries, whereas recent versions no longer make use of this kind of pages. The protection prevents such pages from being imported in a <script> block and, as a consequence, from being directly executed within a hosting page regardless of its origin. This protection allows the Server to fully comply with the prescriptions to prevent the so-called "JavaScript Hijacking". If set to `true`, the protection is enabled. If set to `false`, the protection is disabled. It can be set in order to support communication between the application front-end pages and the Lightstreamer Broker in specific use cases; see the Client Guide for the Web (Unified API) Client SDK earlier than 8.0.0 for details. It can also be set in order to ensure compatibility with even older Web Client Libraries (version 4.1 build 1308 or previous). Note, however, that basic protection against JavaScript Hijacking can still be granted, simply by ensuring that request authorization is never based on information got from the request cookies. This already holds for any session-related request other than session-creation ones, for which the request URL is always checked against the Server-generated session ID. For session-creation requests, this depends on the Metadata Adapter implementation, but can be enforced by setting `enableForwardCookies` to `false`.

**Type:** bool

**Default:** `true`
### [security.serverIdentificationPolicy](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L1456)
     
Optional. Server identification policy to be used for all server responses. Upon any HTTP request, the Server identifies itself through the `Server` HTTP response header. However, omitting version information may make external attacks more difficult. If set to `FULL`, the Server identifies itself as: `Lightstreamer Server/X.Y.Z build BBBB (Lightstreamer Push Server - www.lightstreamer.com) EEEEEE edition`. If set to `MINIMAL`, the Server identifies itself, depending on the Edition: - for Enterprise edition, as `Lightstreamer Server`; - for Community edition, as `Lightstreamer Server (Lightstreamer Push Server - www.lightstreamer.com) COMMUNITY edition`.

**Type:** string

**Default:** `"MINIMAL"`
**Default:** `"MINIMAL"`

## Logging settings
 
### [logging](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L1459)
     
Mandatory. Logging configuration for the Lightstreamer Broker.

**Type:** object

**Default:**

```
{"appenders":{"console":{"pattern":"%d{\"yyyy-MM-dd HH:mm:ss,SSS\"}|%-5.5(%p%marker)|%m%n","type":"Console"},"dailyRolling":{"fileName":"lightstreamer.log","fileNamePattern":"lightstreamer-%d{yyyy-MM-dd}.log","pattern":"%d{\"dd-MMM-yy HH:mm:ss,SSS\"}|%-5.5(%p%marker)|%-19.19c{19}|%-27.27t|%m%n","type":"DailyRollingFile","volumeRef":null}},"extraLoggers":null,"loggers":{"com.github.markusbernhardt.proxy":{"appenders":["console"],"level":"WARN"},"com.google":{"appenders":["console"],"level":"ERROR"},"com.sun.jmx.remote":{"appenders":["console"],"level":"ERROR"},"com.turo":{"appenders":["console"],"level":"ERROR"},"com.zaxxer.hikari":{"appenders":["console"],"level":"INFO"},"io.grpc":{"appenders":["console"],"level":"WARN"},"io.hawt":{"appenders":["console"],"level":"WARN"},"io.netty":{"appenders":["console"],"level":"ERROR"},"io.opencensus":{"appenders":["console"],"level":"WARN"},"java.sql":{"appenders":["console"],"level":"WARN"},"javax.management.mbeanserver":{"appenders":["console"],"level":"ERROR"},"javax.management.remote":{"appenders":["console"],"level":"ERROR"},"javax.net.ssl":{"appenders":["console"],"level":"OFF"},"lightstreamerHealthCheck":{"appenders":["console"],"level":"INFO"},"lightstreamerLogger":{"appenders":["console"],"level":"INFO","subLoggers":{"adapters":"WARN","connections":"WARN","connections.WS":"WARN","connections.http":"ERROR","connections.proxy":"INFO","connections.ssl":"WARN","external":"INFO","init":"INFO","init.adapters":"INFO","io":"WARN","io.ssl":"WARN","kernel":"INFO","license":"INFO","monitoring":"INFO","mpn":"INFO","mpn.apple":"WARN","mpn.database":"WARN","mpn.database.transactions":"WARN","mpn.google":"WARN","mpn.lifecycle":"INFO","mpn.operations":"INFO","mpn.pump":"WARN","mpn.requests":"WARN","mpn.requests.client":"WARN","mpn.status_adapters":"WARN","preprocessor":"INFO","preprocessor.checks":"WARN","pump":"INFO","pump.messages":"INFO","pump.upd":"INFO","push":"INFO","requests":"INFO","requests.messages":"INFO","requests.polling":"WARN","scheduler":"INFO","subscriptions":"INFO","subscriptions.upd":"INFO","webServer":"WARN","webServer.appleWebService":"WARN","webServer.jmxTree":"WARN","webclient":"DEBUG"}},"lightstreamerMonitorTAB":{"appenders":["console"],"level":"ERROR"},"lightstreamerMonitorText":{"appenders":["console"],"level":"INFO"},"lightstreamerProxyAdapters":{"appenders":["console"],"level":"INFO"},"org.apache.http":{"appenders":["console"],"level":"ERROR"},"org.codehaus.janino":{"appenders":["console"],"level":"WARN"},"org.conscrypt":{"appenders":["console"],"level":"ERROR"},"org.eclipse.jetty":{"appenders":["console"],"level":"WARN"},"org.hibernate":{"appenders":["console"],"level":"WARN"},"org.jboss.logging":{"appenders":["console"],"level":"WARN"},"org.jolokia":{"appenders":["console"],"level":"WARN"}}}
```
### [logging.appenders](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L1464)
     
Optional. Map of appender configurations. Every entry in the map defines a specific appender configuration. Every logger must refer to one or more appenders defined here.

**Type:** object

**Default:**

```
{"console":{"pattern":"%d{\"yyyy-MM-dd HH:mm:ss,SSS\"}|%-5.5(%p%marker)|%m%n","type":"Console"},"dailyRolling":{"fileName":"lightstreamer.log","fileNamePattern":"lightstreamer-%d{yyyy-MM-dd}.log","pattern":"%d{\"dd-MMM-yy HH:mm:ss,SSS\"}|%-5.5(%p%marker)|%-19.19c{19}|%-27.27t|%m%n","type":"DailyRollingFile","volumeRef":null}}
```
### [logging.appenders.console](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L1495)
     
The console appender configuration.

**Type:** object

**Default:**

```
{"pattern":"%d{\"yyyy-MM-dd HH:mm:ss,SSS\"}|%-5.5(%p%marker)|%m%n","type":"Console"}
```
### [logging.appenders.dailyRolling](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L1469)
     
An appender configuration. You can use this configuration as a template to define your own appender configurations. In particular, `dailyRolling` defines a daily rolling file appender.

**Type:** object

**Default:**

```
{"fileName":"lightstreamer.log","fileNamePattern":"lightstreamer-%d{yyyy-MM-dd}.log","pattern":"%d{\"dd-MMM-yy HH:mm:ss,SSS\"}|%-5.5(%p%marker)|%-19.19c{19}|%-27.27t|%m%n","type":"DailyRollingFile","volumeRef":null}
```
### [logging.appenders.dailyRolling.fileName](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L1483)
     
Mandatory if `type` is set to `DailyRollingFile`. The name of the log file.

**Type:** string

**Default:** `"lightstreamer.log"`
### [logging.appenders.dailyRolling.fileNamePattern](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L1487)
     
Mandatory if `type` is set to `DailyRollingFile`. The pattern to use for the log file.

**Type:** string

**Default:** `"lightstreamer-%d{yyyy-MM-dd}.log"`
### [logging.appenders.dailyRolling.pattern](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L1479)
     
Mandatory. The conversion pattern. See https://logback.qos.ch/index.html for details.

**Type:** string

**Default:** `"%d{\"dd-MMM-yy HH:mm:ss,SSS\"}|%-5.5(%p%marker)|%-19.19c{19}|%-27.27t|%m%n"`
### [logging.appenders.dailyRolling.type](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L1475)
     
Mandatory. The type of appender. Possible values: - `DailyRollingFile` - `Console`

**Type:** string

**Default:** `"DailyRollingFile"`
### [logging.appenders.dailyRolling.volumeRef](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L1492)
     
Optional but only effective if `type` is set to `DailyRollingFile`. The reference to a volume to use for the log file. The volume must be defined in `deployment.extraVolumes`.

**Type:** string

**Default:** `nil`
### [logging.extraLoggers](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L1975)
     
Optional. Additional loggers. Put here any additional loggers you want to configure.

**Type:** object

**Default:** `nil`
### [logging.loggers](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L1500)
     
Mandatory. Loggers configuration.

**Type:** object

**Default:**

```
{"com.github.markusbernhardt.proxy":{"appenders":["console"],"level":"WARN"},"com.google":{"appenders":["console"],"level":"ERROR"},"com.sun.jmx.remote":{"appenders":["console"],"level":"ERROR"},"com.turo":{"appenders":["console"],"level":"ERROR"},"com.zaxxer.hikari":{"appenders":["console"],"level":"INFO"},"io.grpc":{"appenders":["console"],"level":"WARN"},"io.hawt":{"appenders":["console"],"level":"WARN"},"io.netty":{"appenders":["console"],"level":"ERROR"},"io.opencensus":{"appenders":["console"],"level":"WARN"},"java.sql":{"appenders":["console"],"level":"WARN"},"javax.management.mbeanserver":{"appenders":["console"],"level":"ERROR"},"javax.management.remote":{"appenders":["console"],"level":"ERROR"},"javax.net.ssl":{"appenders":["console"],"level":"OFF"},"lightstreamerHealthCheck":{"appenders":["console"],"level":"INFO"},"lightstreamerLogger":{"appenders":["console"],"level":"INFO","subLoggers":{"adapters":"WARN","connections":"WARN","connections.WS":"WARN","connections.http":"ERROR","connections.proxy":"INFO","connections.ssl":"WARN","external":"INFO","init":"INFO","init.adapters":"INFO","io":"WARN","io.ssl":"WARN","kernel":"INFO","license":"INFO","monitoring":"INFO","mpn":"INFO","mpn.apple":"WARN","mpn.database":"WARN","mpn.database.transactions":"WARN","mpn.google":"WARN","mpn.lifecycle":"INFO","mpn.operations":"INFO","mpn.pump":"WARN","mpn.requests":"WARN","mpn.requests.client":"WARN","mpn.status_adapters":"WARN","preprocessor":"INFO","preprocessor.checks":"WARN","pump":"INFO","pump.messages":"INFO","pump.upd":"INFO","push":"INFO","requests":"INFO","requests.messages":"INFO","requests.polling":"WARN","scheduler":"INFO","subscriptions":"INFO","subscriptions.upd":"INFO","webServer":"WARN","webServer.appleWebService":"WARN","webServer.jmxTree":"WARN","webclient":"DEBUG"}},"lightstreamerMonitorTAB":{"appenders":["console"],"level":"ERROR"},"lightstreamerMonitorText":{"appenders":["console"],"level":"INFO"},"lightstreamerProxyAdapters":{"appenders":["console"],"level":"INFO"},"org.apache.http":{"appenders":["console"],"level":"ERROR"},"org.codehaus.janino":{"appenders":["console"],"level":"WARN"},"org.conscrypt":{"appenders":["console"],"level":"ERROR"},"org.eclipse.jetty":{"appenders":["console"],"level":"WARN"},"org.hibernate":{"appenders":["console"],"level":"WARN"},"org.jboss.logging":{"appenders":["console"],"level":"WARN"},"org.jolokia":{"appenders":["console"],"level":"WARN"}}
```
### [logging.loggers.lightstreamerHealthCheck](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L1818)
     
Optional. Logging health check and readiness check request processing at `INFO` level. At `DEBUG` level, readiness check responses are logged. The logger does not inherit from `lightstreamerLogger` in order to simplify sending the log to a dedicated appender. All logs from this logger report the IP and port of the involved connection.

**Type:** object

**Default:** `{"appenders":["console"],"level":"INFO"}`
### [logging.loggers.lightstreamerHealthCheck.appenders](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L1822)
     
Optional. List of references to the appenders defined in `logging.appenders`.

**Type:** list

**Default:** `["console"]`
### [logging.loggers.lightstreamerHealthCheck.level](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L1826)
     
Optional. The level of the logger.

**Type:** string

**Default:** `"INFO"`
### [logging.loggers.lightstreamerLogger](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L1571)
     
Optional. The following is the base logger of all logging messages printed by Lightstreamer Kernel (with a few exceptions). Messages logged at `INFO` level notify major server activities, like session starting and ending. If these messages are enabled, they are also supplied to the internal `MONITOR` data adapter, together with `WARN` and `ERROR` messages. Messages logged at `DEBUG` level notify minor operations and all data flow inside the Server. They should not be enabled with production load levels. No useful messages are logged at `TRACE` level. The level is reserved for `DEBUG` versions of the Server. Severe `ERROR` messages are logged with a `FATAL` marker; in fact, a `FATAL` level is not natively supported by logback. Thanks to the marker, these messages can be filtered through logback's MarkerFilter. By the factory pattern configuration, `FATAL` is logged instead of `ERROR` for these messages (note the tricky `%-5.5(%p%marker)` pattern).

**Type:** object

**Default:**

```
{"appenders":["console"],"level":"INFO","subLoggers":{"adapters":"WARN","connections":"WARN","connections.WS":"WARN","connections.http":"ERROR","connections.proxy":"INFO","connections.ssl":"WARN","external":"INFO","init":"INFO","init.adapters":"INFO","io":"WARN","io.ssl":"WARN","kernel":"INFO","license":"INFO","monitoring":"INFO","mpn":"INFO","mpn.apple":"WARN","mpn.database":"WARN","mpn.database.transactions":"WARN","mpn.google":"WARN","mpn.lifecycle":"INFO","mpn.operations":"INFO","mpn.pump":"WARN","mpn.requests":"WARN","mpn.requests.client":"WARN","mpn.status_adapters":"WARN","preprocessor":"INFO","preprocessor.checks":"WARN","pump":"INFO","pump.messages":"INFO","pump.upd":"INFO","push":"INFO","requests":"INFO","requests.messages":"INFO","requests.polling":"WARN","scheduler":"INFO","subscriptions":"INFO","subscriptions.upd":"INFO","webServer":"WARN","webServer.appleWebService":"WARN","webServer.jmxTree":"WARN","webclient":"DEBUG"}}
```
### [logging.loggers.lightstreamerLogger.appenders](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L1575)
     
Optional. List of references to the appenders defined in `logging.appenders`.

**Type:** list

**Default:** `["console"]`
### [logging.loggers.lightstreamerLogger.level](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L1579)
     
Optional. The level of the logger.

**Type:** string

**Default:** `"INFO"`
### [logging.loggers.lightstreamerLogger.subLoggers](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L1585)
     
Optional. The levels of subloggers used to separate logging messages in families. The appenders are inherited from `lightstreamerLogger`. If not specified, the subloggers inherit the level from their parent logger.

**Type:** object

**Default:**

```
{"adapters":"WARN","connections":"WARN","connections.WS":"WARN","connections.http":"ERROR","connections.proxy":"INFO","connections.ssl":"WARN","external":"INFO","init":"INFO","init.adapters":"INFO","io":"WARN","io.ssl":"WARN","kernel":"INFO","license":"INFO","monitoring":"INFO","mpn":"INFO","mpn.apple":"WARN","mpn.database":"WARN","mpn.database.transactions":"WARN","mpn.google":"WARN","mpn.lifecycle":"INFO","mpn.operations":"INFO","mpn.pump":"WARN","mpn.requests":"WARN","mpn.requests.client":"WARN","mpn.status_adapters":"WARN","preprocessor":"INFO","preprocessor.checks":"WARN","pump":"INFO","pump.messages":"INFO","pump.upd":"INFO","push":"INFO","requests":"INFO","requests.messages":"INFO","requests.polling":"WARN","scheduler":"INFO","subscriptions":"INFO","subscriptions.upd":"INFO","webServer":"WARN","webServer.appleWebService":"WARN","webServer.jmxTree":"WARN","webclient":"DEBUG"}
```
### [logging.loggers.lightstreamerLogger.subLoggers."connections.WS"](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L1644)
     
Optional. Logging of details for issues related to requests over WebSockets. At `DEBUG` level, details for all requests and responses are reported.

**Type:** string

**Default:** `"WARN"`
### [logging.loggers.lightstreamerLogger.subLoggers."connections.http"](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L1639)
     
Optional. Logging of client request interpretation issues. At `WARN` level, each time a request contains an unexpected HTTP header, which the Server refuses or ignores, a notification is reported that an interpretation error is possible. At `INFO` level, details upon request refusals are reported. At `DEBUG` level, details for all requests and responses are reported.

**Type:** string

**Default:** `"ERROR"`
### [logging.loggers.lightstreamerLogger.subLoggers."connections.proxy"](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L1649)
     
Optional. Logging of issues related to information received via the proxy protocol, when enabled. At `DEBUG` level, details of all information received are reported.

**Type:** string

**Default:** `"INFO"`
### [logging.loggers.lightstreamerLogger.subLoggers."connections.ssl"](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L1631)
     
Optional. Logging of issues related to TLS/SSL configuration and handshake management. At `DEBUG` level, details on the selected cipher suites are also reported.

**Type:** string

**Default:** `"WARN"`
### [logging.loggers.lightstreamerLogger.subLoggers."init.adapters"](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L1596)
     
Optional. Logging of adapter initialization and plug/terminate operations. At `DEBUG` level, initialization details and error details are reported.

**Type:** string

**Default:** `"INFO"`
### [logging.loggers.lightstreamerLogger.subLoggers."io.ssl"](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L1619)
     
Optional. Logging of activity and issues in TLS configuration. At `DEBUG` level, details on the protocol and cipher suite configuration are reported.

**Type:** string

**Default:** `"WARN"`
### [logging.loggers.lightstreamerLogger.subLoggers."mpn.apple"](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L1781)
     
Optional. Logging of mobile push notifications activity related to Apple platforms; for activity related to notification submission, specific subloggers are present for each application, e.g.: `mpn.apple.com.mydomain.myapp`. At `INFO` level, all push notification payloads are dumped.

**Type:** string

**Default:** `"WARN"`
### [logging.loggers.lightstreamerLogger.subLoggers."mpn.database"](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L1767)
     
Optional. Logging of mobile push notifications activity related to database. At `DEBUG` level, all database operation entry and exit points are logged.

**Type:** string

**Default:** `"WARN"`
### [logging.loggers.lightstreamerLogger.subLoggers."mpn.database.transactions"](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L1774)
     
Optional. Logging of mobile push notifications activity related to database transactions. At `INFO` level, statistics on database transactions are logged. At `DEBUG` level, all database transaction entry and exit points are logged.

**Type:** string

**Default:** `"WARN"`
### [logging.loggers.lightstreamerLogger.subLoggers."mpn.google"](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L1788)
     
Optional. Logging of mobile push notifications activity related to Google platforms; for activity related to notification submission, specific subloggers are present for each application, e.g.: `mpn.google.com.mydomain.myapp`. At `INFO` level, all push notification payloads are dumped.

**Type:** string

**Default:** `"WARN"`
### [logging.loggers.lightstreamerLogger.subLoggers."mpn.lifecycle"](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L1731)
     
Optional. Logging of MPN Module recurrent activity. At `INFO` level, main operation exit points and outcomes are dumped. At `DEBUG` level, the various operation entry and exit points are logged.

**Type:** string

**Default:** `"INFO"`
### [logging.loggers.lightstreamerLogger.subLoggers."mpn.operations"](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L1737)
     
Optional. Logging of mobile push notifications activity. At `INFO` level, main operation exit points and outcomes are dumped. At `DEBUG` level, the various operation entry and exit points are logged.

**Type:** string

**Default:** `"INFO"`
### [logging.loggers.lightstreamerLogger.subLoggers."mpn.pump"](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L1761)
     
Optional. Logging of mobile push notifications activity related to notification gathering. At `INFO` level, all push notifications ready to be sent are dumped.

**Type:** string

**Default:** `"WARN"`
### [logging.loggers.lightstreamerLogger.subLoggers."mpn.requests"](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L1747)
     
Optional. Logging of mobile push notifications request processing; requests include those from clients and those related to internal operations. At `INFO` level, all request processing exit points and outcomes are dumped. At `DEBUG` level, all request processing entry points are logged. All logs related to client requests report the IP and port of the involved connection.

**Type:** string

**Default:** `"WARN"`
### [logging.loggers.lightstreamerLogger.subLoggers."mpn.requests.client"](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L1756)
     
Optional. Logging of processing of mobile push notifications request received from the clients. At `INFO` level, all request processing exit points and outcomes are dumped. At `DEBUG` level, all request processing entry points are logged. All logs from this logger report the IP and port of the involved connection.

**Type:** string

**Default:** `"WARN"`
### [logging.loggers.lightstreamerLogger.subLoggers."mpn.status_adapters"](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L1792)
     
Optional. Logging of issues related to the special adapters handled by the MPN Module.

**Type:** string

**Default:** `"WARN"`
### [logging.loggers.lightstreamerLogger.subLoggers."preprocessor.checks"](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L1695)
     
Optional. Logging of warnings of harmless inconsistencies in received events.

**Type:** string

**Default:** `"WARN"`
### [logging.loggers.lightstreamerLogger.subLoggers."pump.messages"](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L1715)
     
Optional. Logging of management of messages received from the clients. At `DEBUG` level, details of message processing are logged. All logs from this logger report the IP and port of the involved connection.

**Type:** string

**Default:** `"INFO"`
### [logging.loggers.lightstreamerLogger.subLoggers."pump.upd"](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L1708)
     
Optional. Logging of updates to be sent to the clients. At `DEBUG` level, all updates to be sent are dumped.

**Type:** string

**Default:** `"INFO"`
### [logging.loggers.lightstreamerLogger.subLoggers."requests.messages"](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L1679)
     
Optional. Logging of elaboration of client message requests. At `DEBUG` level, details on the message forwarding are reported.

**Type:** string

**Default:** `"INFO"`
### [logging.loggers.lightstreamerLogger.subLoggers."requests.polling"](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L1675)
     
Optional. Logging of elaboration of client polling requests.

**Type:** string

**Default:** `"WARN"`
### [logging.loggers.lightstreamerLogger.subLoggers."subscriptions.upd"](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L1687)
     
Optional. Logging of events coming from the Data Adapters. At `DEBUG` level, all update events are dumped.

**Type:** string

**Default:** `"INFO"`
### [logging.loggers.lightstreamerLogger.subLoggers."webServer.appleWebService"](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L1666)
     
Optional. Logging of the handling of special requests from Apple clients related to MPN. At `DEBUG` level, error details are reported.

**Type:** string

**Default:** `"WARN"`
### [logging.loggers.lightstreamerLogger.subLoggers."webServer.jmxTree"](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L1661)
     
Optional. Logging of request management related to the JMX Tree feature. At `DEBUG` level, error details are reported.

**Type:** string

**Default:** `"WARN"`
### [logging.loggers.lightstreamerLogger.subLoggers.adapters](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L1796)
     
Optional. Logging of Adapter state and issues with Adapter invocations.

**Type:** string

**Default:** `"WARN"`
### [logging.loggers.lightstreamerLogger.subLoggers.connections](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L1625)
     
Optional. Logging of client request dispatching. At `DEBUG` level, request processing details are reported. All logs from this logger and its subloggers report the IP and port of the involved connection.

**Type:** string

**Default:** `"WARN"`
### [logging.loggers.lightstreamerLogger.subLoggers.external](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L1611)
     
Optional. Logging of external services activity. At `DEBUG` level, details on external services activities and configuration, as well as details on connectivity issues, are reported.

**Type:** string

**Default:** `"INFO"`
### [logging.loggers.lightstreamerLogger.subLoggers.init](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L1590)
     
Optional. Logging of system components initialization. At `DEBUG` level, initialization details, error details and all configuration settings are reported.

**Type:** string

**Default:** `"INFO"`
### [logging.loggers.lightstreamerLogger.subLoggers.io](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L1614)
     
Optional. Logging of activity and issues in connection management.

**Type:** string

**Default:** `"WARN"`
### [logging.loggers.lightstreamerLogger.subLoggers.kernel](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L1605)
     
Optional. Logging of background activities and related configuration and issues.

**Type:** string

**Default:** `"INFO"`
### [logging.loggers.lightstreamerLogger.subLoggers.license](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L1601)
     
Optional. Logging of license check phase. At `DEBUG` level, check details and error details can be found in case of license check failure.

**Type:** string

**Default:** `"INFO"`
### [logging.loggers.lightstreamerLogger.subLoggers.monitoring](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L1809)
     
Optional. Logging of JMX setup issues; note that full JMX features could be restricted depending on Edition and License Type. At `DEBUG` level, JMX connectors initialization details are logged.

**Type:** string

**Default:** `"INFO"`
### [logging.loggers.lightstreamerLogger.subLoggers.mpn](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L1725)
     
Optional. Logging of mobile push notifications activity, done through the various subloggers.

**Type:** string

**Default:** `"INFO"`
### [logging.loggers.lightstreamerLogger.subLoggers.preprocessor](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L1691)
     
Optional. Logging of events preprocessing stage. At `DEBUG` level, events dispatched to `ItemEventBuffers` are dumped.

**Type:** string

**Default:** `"INFO"`
### [logging.loggers.lightstreamerLogger.subLoggers.pump](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L1704)
     
Optional. Logging of `InfoPump` and `ItemEventBuffers` internal activity. At `DEBUG` level, updates to be sent to the clients are notified.

**Type:** string

**Default:** `"INFO"`
### [logging.loggers.lightstreamerLogger.subLoggers.push](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L1721)
     
Optional. Logging of socket write activity. At `DEBUG` level, all socket writes are dumped. All logs from this logger report the IP and port of the involved connection.

**Type:** string

**Default:** `"INFO"`
### [logging.loggers.lightstreamerLogger.subLoggers.requests](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L1672)
     
Optional. Logging of parsing and elaboration of client requests. At `DEBUG` level, client request details are reported. All logs from this logger and its subloggers report the IP and port of the involved connection.

**Type:** string

**Default:** `"INFO"`
### [logging.loggers.lightstreamerLogger.subLoggers.scheduler](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L1699)
     
Optional. Logging of internal thread management and events dispatching.

**Type:** string

**Default:** `"INFO"`
### [logging.loggers.lightstreamerLogger.subLoggers.subscriptions](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L1683)
     
Optional. Logging of Data Adapter interactions. At `DEBUG` level, details on subscription operations are reported.

**Type:** string

**Default:** `"INFO"`
### [logging.loggers.lightstreamerLogger.subLoggers.webServer](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L1656)
     
Optional. Logging of Internal Web Server activity; it also logs requests for static resources related to push requests. At `DEBUG` level, error details are reported. All logs from this logger and its subloggers report the IP and port of the involved connection.

**Type:** string

**Default:** `"WARN"`
### [logging.loggers.lightstreamerLogger.subLoggers.webclient](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L1804)
     
Optional. Logging of JavaScript client messages. At `DEBUG` level, log messages sent by the Web and Node.js (Unified API) Client Libraries are logged. Remote logging must be enabled on the client side. All logs from this logger report the IP and port of the involved connection.

**Type:** string

**Default:** `"DEBUG"`
### [logging.loggers.lightstreamerMonitorTAB](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L1544)
     
Optional. Logger used by the internal monitoring system to log load statistics at `INFO` level with a CSV syntax. See `lightstreamerMonitorText` for details.

**Type:** object

**Default:** `{"appenders":["console"],"level":"ERROR"}`
### [logging.loggers.lightstreamerMonitorTAB.appenders](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L1548)
     
Optional. List of references to the appenders defined in `logging.appenders`.

**Type:** list

**Default:** `["console"]`
### [logging.loggers.lightstreamerMonitorTAB.level](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L1552)
     
Optional. The level of the logger.

**Type:** string

**Default:** `"ERROR"`
### [logging.loggers.lightstreamerMonitorText](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L1531)
     
Optional. Logger used by the internal monitoring system to log load statistics at `INFO` level with a human-readable syntax.  The frequency of the samples produced by the internal monitoring system is governed by the `management.collectorMillis` setting. However, a resampling to lower frequencies can be performed, based on the level specified for each logger; in particular: - At `TRACE` level, all samples are logged. - At `DEBUG` level, one sample out of 10 is logged. - At `INFO` level, one sample out of 60 is logged. - At a higher level, no log is produced. The resampling behavior can be changed at runtime, by changing the level; however, if the level is set to `ERROR` on startup, the logger will be disabled throughout the life of the Server, regardless of further changes.  In other words, for these logger, the Server uses the level setting as a trick to configure the frequency of monitoring statistics logs, but the log lines are always issued at `INFO` level. As a consequence, also DEBUG and TRACE settings should be considered as production-compliant settings, as they only affect INFO log frequency, but with a predefined, limited frequency.  When resampling is in place, note that, for each displayed sample, values that are supposed to be averaged over a timeframe still refer to the current sample's timeframe (based on `management.collectorMillis`); however, values that are supposed to be the maximum over all timeframes refer also to the samples that were not displayed. On the other hand, delta statistics, like "new connections", are always collected starting from the previous logged sample.

**Type:** object

**Default:** `{"appenders":["console"],"level":"INFO"}`
### [logging.loggers.lightstreamerMonitorText.appenders](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L1535)
     
Optional. List of references to the appenders defined in `logging.appenders`.

**Type:** list

**Default:** `["console"]`
### [logging.loggers.lightstreamerMonitorText.level](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L1539)
     
Optional. The level of the logger.

**Type:** string

**Default:** `"INFO"`
### [logging.loggers.lightstreamerProxyAdapters](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L1835)
     
Optional. Logger only used by the provided Proxy Data and Metadata Adapters, when used. It logs Adapter activity at the `INFO`, `WARN`, `ERROR`, and `FATAL` levels (the latter through the `FATAL` marker). At `DEBUG` level, outgoing requests and incoming response messages are also dumped. At `TRACE` level, incoming real-time update messages are also dumped.

**Type:** object

**Default:** `{"appenders":["console"],"level":"INFO"}`
### [logging.loggers.lightstreamerProxyAdapters.appenders](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L1839)
     
Optional. List of references to the appenders defined in `logging.appenders`.

**Type:** list

**Default:** `["console"]`
### [logging.loggers.lightstreamerProxyAdapters.level](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L1843)
     
Optional. The level of the logger.

**Type:** string

**Default:** `"INFO"`

## Management settings
 
### [management](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L1984)
     
Mandatory. Logging and management configuration.

**Type:** object

**Default:**

```
{"asyncProcessingThresholdMillis":60000,"collectorMillis":2000,"dashboard":{"availableOnServers":[{"enableJmxTreeVisibility":true,"serverRef":null}],"credentials":[{"enableJmxTreeVisibility":true,"secretRef":null}],"enableAvailabilityOnAllServers":false,"enableHostnameLookup":false,"enablePublicAccess":false,"enabled":true,"jmxTree":{"additionalDomains":[],"enabled":false,"enforceReferrer":{"enableTlsTermination":false,"enabled":true},"hawtio":{"internalPort":9999,"mBeanRefreshMillis":{"initial":5000,"min":5000}},"sessionMbeans":{"initial":100,"max":100}},"urlPath":"/dashboard"},"enablePasswordVisibilityOnRequestLog":false,"enableStoppingServiceCheck":false,"healthCheck":{"availableOnServers":[],"enableAvailabilityOnAllServers":false},"jmx":{"enableLongListProperties":false,"jmxmpConnector":{"enabled":false,"port":null},"rmiConnector":{"credentialSecrets":[],"dataPort":{"enableSsl":null,"value":null},"enablePortTest":true,"enablePublicAccess":false,"enabled":true,"hostname":null,"listeningInterface":null,"port":{"enableSsl":false,"value":8888},"sslConfig":{"allowCipherSuites":[],"allowProtocols":[],"enforceServerCipherSuitePreference":null,"keystoreRef":null,"removeCipherSuites":[],"removeProtocols":["SSL","TLSv1$","TLSv1.1"]},"testTimeoutMillis":5000},"sessionMbeanAvailability":"Y"},"maxTaskWaitMillis":10000,"noLoggingIpAddresses":[],"readinessCheck":{"availableOnServers":[],"enableAvailabilityOnAllServers":false},"unexpectedWaitThresholdMillis":0}
```
### [management.asyncProcessingThresholdMillis](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L2022)
     
Optional. Threshold time for long asynchronous processing alerts. Data and Metadata Adapter calls, even when performed through asynchronous invocations (where available), should still take a reasonable time to complete. This is especially important if limits to the number of concurrent tasks are set; moreover, tasks forgotten for any reason and never  completed may cause a memory leak. Hence, the longest current execution time is periodically sampled by the Server Monitor on each pool and, whenever it exceeds this threshold on a pool, a warning is logged. Note that warning messages can be issued repeatedly. A `0` value disables the check.

**Type:** int

**Default:** `60000`
### [management.collectorMillis](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L2038)
     
Mandatory. Sampling time for internal load statistics (Server Monitor). These statistics are available through the JMX interface; some of these statistics are logged by the Internal Monitor log or can be subscribed to through the internal Monitoring Adapter Set. Full JMX features is an optional feature, available depending on Edition and License Type.

**Type:** int

**Default:** `2000`
### [management.dashboard](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L2299)
     
Mandatory. Configuration of the Monitoring Dashboard. The Dashboard is a webapp whose pages are embedded in the Lightstreamer Broker and supplied by the Internal Web Server. The main page has several tabs, which provide basic monitoring statistics in graphical form; the last one shows the newly introduced JMX Tree, which enables JMX data viewing and management from the browser. The Dashboard leans on an internal Adapter Set, named "MONITOR". The following settings configure access restrictions to Monitoring Dashboard pages. ***IMPORTANT***. The Monitoring Dashboard enables data viewing and management, including shutting down the Server from a remote browser. We recommend configuring the credentials and restricting the Monitoring Monitoring Dashboard access to HTTPS server sockets through the settings below. Further restrictions can be applied to the JMX Tree only. See DEPLOYMENT.md for production hardening guidance. Note that basic monitoring statistics are also available to any Lightstreamer application; in fact, an instance of a special internal monitoring Data Adapter can be embedded in any custom Adapter Set, by specifying "MONITOR" in place of the Data Adapter class name. For a listing of the supplied items, see the General Concepts document. The `dashboard.enableHostnameLookup` setting below also affects the monitoring Data Adapter. On the other hand, access restrictions to a monitoring Data Adapter instance embedded in a custom Adapter Set is only managed by the custom Metadata Adapter included.

**Type:** object

**Default:**

```
{"availableOnServers":[{"enableJmxTreeVisibility":true,"serverRef":null}],"credentials":[{"enableJmxTreeVisibility":true,"secretRef":null}],"enableAvailabilityOnAllServers":false,"enableHostnameLookup":false,"enablePublicAccess":false,"enabled":true,"jmxTree":{"additionalDomains":[],"enabled":false,"enforceReferrer":{"enableTlsTermination":false,"enabled":true},"hawtio":{"internalPort":9999,"mBeanRefreshMillis":{"initial":5000,"min":5000}},"sessionMbeans":{"initial":100,"max":100}},"urlPath":"/dashboard"}
```
### [management.dashboard.availableOnServers](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L2460)
     
Optional but ineffective if `enableAvailabilityOnAllServers` is set to `true`. List of server socket configurations (defined in `servers.{}`) for which requests to the Monitoring Dashboard will be allowed.

**Type:** list

**Default:**

```
[{"enableJmxTreeVisibility":true,"serverRef":null}]
[{"enableJmxTreeVisibility":true,"serverRef":null}]
```
### [management.dashboard.availableOnServers[0].enableJmxTreeVisibility](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L2469)
     
Optional but only effective if `dashboard.jmxTree.enabled` is set to `true`. Allows for restriction of the access to the JMX Tree on a TCP port basis.

**Type:** bool

**Default:** `true`
### [management.dashboard.availableOnServers[0].serverRef](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L2464)
     
Optional. The reference to the allowed server socket configuration.
Optional. The reference to the allowed server socket configuration.

**Type:** string

**Default:** `nil`
### [management.dashboard.credentials](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L2431)
     
Optional but ineffective if `enablePublicAccess` is set to `true`. Credentials of users authorized to access the Monitoring Dashboard. If `enablePublicAccess` is set to `false`, at least one set of credentials should be supplied in order to allow access through the connector.

**Type:** list

**Default:**

```
[{"enableJmxTreeVisibility":true,"secretRef":null}]
```
### [management.dashboard.credentials[0].enableJmxTreeVisibility](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L2441)
     
Optional but only effective if `secretRef` is specified and `dashboard.jmxTree.enabled` is set to `true`. Allows for restriction  of the access to the JMX Tree on a user basis.

**Type:** bool

**Default:** `true`
### [management.dashboard.credentials[0].secretRef](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L2436)
     
Optional. The reference to the Secret containing the credentials of the user enabled to access the Monitoring Dashboard. The Secret must contain the keys `user` and `password`.
Optional. The reference to the Secret containing the credentials of the user enabled to access the Monitoring Dashboard. The Secret must contain the keys `user` and `password`.

**Type:** string

**Default:** `nil`
### [management.dashboard.enableAvailabilityOnAllServers](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L2455)
     
Optional. Enables the access to the Monitoring Dashboard pages through all server sockets. If set to `true`, requests to the Monitoring Dashboard can be issued through all the defined server sockets. If set to `false`, requests to the Monitoring Dashboard can be issued only through the server sockets specified in the `availableOnServers` setting, if any; otherwise, requests to the dashboard url will get a "page not found" error. If no `availableOnServers` setting is defined, requests to the Monitoring Dashboard will not be possible in any way. Disabling the Dashboard on a server socket causes the internal "MONITOR" Adapter Set to also become unavailable from that socket. This does not affect in any way the special "MONITOR" Data Adapter.

**Type:** bool

**Default:** `false`
### [management.dashboard.enableHostnameLookup](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L2484)
     
Optional. Enables the reverse lookup on Client IPs and inclusion of the Client hostnames while monitoring client activity. This setting affects the Monitor Console page and also affects any instance of the monitoring Data Adapter embedded in a custom Adapter Set. If set to `true`, the Client hostname is determined on Client activity monitoring; note that the determination of the client hostname may be heavy for some systems. If set to `false`, no reverse lookup is performed and the Client hostname is not included on Client activity monitoring.

**Type:** bool

**Default:** `false`
### [management.dashboard.enablePublicAccess](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L2425)
     
Optional. Enables the access to the Monitoring Dashboard pages without credentials. If set to `true`, requests for the Monitoring Dashboard are always accepted. If set to `false`, requests for the Monitoring Dashboard require credentials to be specified through the `credentials` settings; therefore, the browser may prompt the user to enter credentials. If no `credentials` settings are defined, the Monitoring Dashboard will not be accessible in any way.

**Type:** bool

**Default:** `false`
### [management.dashboard.enabled](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L2302)
     
Optional. Enables the Monitoring Dashboard.

**Type:** bool

**Default:** `true`
### [management.dashboard.jmxTree](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L2309)
     
Mandatory. Configuration of the JMX Tree page, which is part of the Monitoring Dashboard. This page, whose implementation is based on the "hawtio" library, enables JMX data view and management, including the Server shutdown operation, from the browser.

**Type:** object

**Default:**

```
{"additionalDomains":[],"enabled":false,"enforceReferrer":{"enableTlsTermination":false,"enabled":true},"hawtio":{"internalPort":9999,"mBeanRefreshMillis":{"initial":5000,"min":5000}},"sessionMbeans":{"initial":100,"max":100}}
```
### [management.dashboard.jmxTree.additionalDomains](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L2382)
     
Optional. Requests specific domains of JMX MBeans to be added to the JMX Tree. This allows MBeans available in the JVM (provided by either in-process Adapters, or third-party libraries, or the JVM itself) to be displayed in the JMX Tree. In fact, by default, only the MBeans provided by LS Server and the ones that belong to the JVM's "JMImplementation" domain are displayed.

**Type:** list

**Default:** `[]`
### [management.dashboard.jmxTree.enabled](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L2317)
     
Optional. Enables the JMX Tree page. If set to `true`, the Server supports requests for JMX Tree pages, though further fine-grained restrictions may also apply. If set to `false`, the Server ignores requests for JMX Tree pages, regardless of the credentials supplied and the server socket in use; the Dashboard tab will just show a "disabled page" notification.

**Type:** bool

**Default:** `false`
### [management.dashboard.jmxTree.enforceReferrer](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L2388)
     
Optional. Configures the enforcement of the referrer header in requests to the JMX Tree page.

**Type:** object

**Default:** `{"enableTlsTermination":false,"enabled":true}`
### [management.dashboard.jmxTree.enforceReferrer.enableTlsTermination](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L2414)
     
Optional. Addresses the specific case requests passing through a proxy performing TLS termination. Such requests would come as HTTP requests with a HTTPS Referrer, hence, if `enabled` is set to `true`, they would be refused. However, if this parameter is also set to `true`, then they will be accepted, provided that the X-Forwarded-Proto header indicates https. It should only be enabled if a proxy operating TLS termination is present and it is correctly configured.

**Type:** bool

**Default:** `false`
### [management.dashboard.jmxTree.enforceReferrer.enabled](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L2404)
     
Optional. If set to `true`, requests to the JMX Tree are accepted only if they specify a Referrer (i.e. a "referer" http header) that indicates that the request originates from actions performed within the JMX Tree pages or, more generally, the Monitoring Dashboard. This mechanism helps mitigate XSS attacks triggered by external links. However, enabling this check may block legitimate requests, including: - Requests issued by non-browser tools that do not set the Referrer   (although this is not the expected use of the JMX Tree); - Requests from clients with privacy or security settings that hide   the Referrer; - Requests passing through load balancers or proxies that modify the   request url; - Requests to specific pages of the JMX Tree issued manually, instead   of through the Monitoring Dashboard or JMX Tree page.

**Type:** bool

**Default:** `true`
### [management.dashboard.jmxTree.hawtio](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L2348)
     
Mandatory. Configuration of the implementation of the JMX Tree, which is based on an embedded "hawtio" service.

**Type:** object

**Default:**

```
{"internalPort":9999,"mBeanRefreshMillis":{"initial":5000,"min":5000}}
```
### [management.dashboard.jmxTree.hawtio.internalPort](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L2354)
     
Mandatory. Listening port to be opened by the hawtio service. This port is only used internally to communicate with the hawtio service. It only accepts requests from the local host, but it should not be made accessible from outside the host anyway. -->

**Type:** int

**Default:** `9999`
### [management.dashboard.jmxTree.hawtio.mBeanRefreshMillis](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L2358)
     
Optional. Configuration of the refresh time applied by the hawtio front-end to update the properties of the MBean currently displayed.

**Type:** object

**Default:** `{"initial":5000,"min":5000}`
### [management.dashboard.jmxTree.hawtio.mBeanRefreshMillis.initial](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L2374)
     
Optional. The limit to the refresh time that is initially specified in the JMX Tree page. After loading, it will be possible to change the limit by interacting with the page. Anyway, the applied limit is bound by the server-side lower limit (see `min`).

**Type:** int

**Default:** `5000`
### [management.dashboard.jmxTree.hawtio.mBeanRefreshMillis.min](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L2366)
     
Optional. Puts a lower limit to the refresh time. Only positive numbers are allowed. Disabling the refresh is not supported. This is the server-side limit. However, the JMX Tree page requests its limit, possibly longer, that can be set by interacting with the page, by anyway will be bound by this the server-side lower limit.

**Type:** int

**Default:** `5000`
### [management.dashboard.jmxTree.sessionMbeans](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L2325)
     
Optional. Configuration of the support in the JMX Tree page of session-related mbeans, the ones identified by type="Session", which are one per Session. Note that, by default, the creation of session-related mbeans is also disabled in the first place. See `management.jmx.sessionMbeanAvailability`

**Type:** object

**Default:** `{"initial":100,"max":100}`
### [management.dashboard.jmxTree.sessionMbeans.initial](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L2344)
     
Optional. The limit on session-related mbeans that is initially specified in the JMX Tree page. After loading, it will be possible to change the limit by interacting with the page. Anyway, the applied limit is bound by the server-side upper limit (see `max`).

**Type:** int

**Default:** `100`
### [management.dashboard.jmxTree.sessionMbeans.max](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L2336)
     
Optional. Puts a limit on session-related mbeans. The support for session-related mbeans in the JMX Tree page can pose a significant overload, especially on the browser and the network, when many sessions are active. For this reason, the default value is low. Only non-negative numbers are allowed. Configuring unlimited support is not allowed. This is the server-side limit. However, the JMX Tree page requests its own limit, possibly lower, that can be set by interacting with the page, but anyway will be bound by this server-side upper limit.

**Type:** int

**Default:** `100`
### [management.dashboard.urlPath](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L2473)
     
Optional. URL path to map the Monitoring Dashboard pages to. An absolute path must be specified.

**Type:** string

**Default:** `"/dashboard"`
### [management.enablePasswordVisibilityOnRequestLog](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L2000)
     
Optional. Enables the inclusion of the user password in the log of the client requests for new sessions, performed by the `logging.loggers.lightstreamerLogger.subLoggers.requests` logger at `INFO` level. If set to `true`, the whole request is logged. If set to `false`, the request is logged, but for the value of the `LS_password` request parameter. Note that the whole request may still be logged by some loggers, but only at `DEBUG` level, which is never enabled in the default configuration.

**Type:** bool

**Default:** `false`
### [management.enableStoppingServiceCheck](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L2273)
     
Optional. Startup check that the conditions for the correct working of the provided "stop" script are met (see `jmx`). If set to `true`, the startup will wait if the JMX RMI Connector is not configured or the `ServerMBean` cannot be started. This also enforces the check of the JMX port reachability (see `rmiConnector.enablePortTest` and the remarks on the test effectiveness); if the test fails, the startup will also fail. If set to `false`, no check is made that the "stop" script should work. This may not be a problem, because the Server can be stopped in other ways. The provided installation scripts also close the Server without resorting to the "stop" script.

**Type:** bool

**Default:** `false`
### [management.healthCheck](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L2493)
     
Optional. Configuration of the `/lightstreamer/healthcheck` request url, which allows a load balancer to test for Server responsiveness to external requests. The Server should always respond to the request with the `OK\r\n` content string (unless overridden through e JMX interface). The Server may log further information to the dedicated `lightstreamerHealthCheck` logger. Support for clustering is an optional feature, available depending on Edition and License Type.

**Type:** object

**Default:**

```
{"availableOnServers":[],"enableAvailabilityOnAllServers":false}
```
### [management.healthCheck.availableOnServers](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L2505)
     
Optional but ineffective if `enableAvailabilityOnAllServers` is set to `true`. List of server socket references (defined in `servers.{}`) for which health check requests can be issued.

**Type:** list

**Default:** `[]`
### [management.healthCheck.enableAvailabilityOnAllServers](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L2500)
     
Optional. Enables the health check url on all server sockets. If set to `true`, the health check request can be issued through all the defined server sockets. If set to `false`, the health check request can be issued only through the server sockets specified in the `availableOnServers` setting, if any.

**Type:** bool

**Default:** `false`
### [management.jmx](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L2046)
     
Mandatory. JMX preferences and external access configuration. Full JMX features is an optional feature, available depending on Edition and License Type; if not available, only the Server shutdown operation via JMX is allowed. To know what features are enabled by your license, please see the `License` tab of the Monitoring Dashboard (by default, available at `/dashboard`).

**Type:** object

**Default:**

```
{"enableLongListProperties":false,"jmxmpConnector":{"enabled":false,"port":null},"rmiConnector":{"credentialSecrets":[],"dataPort":{"enableSsl":null,"value":null},"enablePortTest":true,"enablePublicAccess":false,"enabled":true,"hostname":null,"listeningInterface":null,"port":{"enableSsl":false,"value":8888},"sslConfig":{"allowCipherSuites":[],"allowProtocols":[],"enforceServerCipherSuitePreference":null,"keystoreRef":null,"removeCipherSuites":[],"removeProtocols":["SSL","TLSv1$","TLSv1.1"]},"testTimeoutMillis":5000},"sessionMbeanAvailability":"Y"}
```
### [management.jmx.enableLongListProperties](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L2260)
     
Optional. Enables all properties provided by the various MBeans. This flag could potentially cause MBeans to return extremely long lists. In fact, various JMX agents extract the property values from the MBeans altogether; but extremely long values may clutter the agent and prevent also the acquisition of other properties. This issue may also affect the JMX Tree. For all these properties, corresponding operations are also provided. If set to `true`, all list properties are enabled; in some cases, their value may be an extremely long list; consider, for instance, `CurrentSessionList` in the `ResourceMBean`. If set to `false`, properties that can, potentially, return extremely long lists won't yield the correct value, but just a reminder text; for instance, this applies to `CurrentSessionList` in the `ResourceMBean`.

**Type:** bool

**Default:** `false`
### [management.jmx.jmxmpConnector](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L2221)
     
Optional. JMXMP Connector configuration. The connector is supported by the Server only if Sun/Oracle's JMXMP implementation library is added to the Server classpath; see `README.TXT` in the JMX SDK for details. The remote server will be accessible through the url: `service:jmx:jmxmp://<host>:<jmxmpConnector.port>`.

**Type:** object

**Default:** `{"enabled":false,"port":null}`
### [management.jmx.jmxmpConnector.enabled](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L2224)
     
Optional. Enables Sun/Oracle's JMXMP Connector.

**Type:** bool

**Default:** `false`
### [management.jmx.jmxmpConnector.port](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L2229)
     
Mandatory if enabled is set to `true`. TCP port on which Sun/Oracle's JMXMP Connector will be listening. This is the port that has to be specified in the client access url.

**Type:** int

**Default:** `nil`
### [management.jmx.rmiConnector](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L2063)
     
Mandatory. Enables the standard RMI Connector, which is used by the provided "stop" script to stop the Server. The remote MBean server will be accessible through this url: `service:jmx:rmi:///jndi/rmi://<host>:<port>/lsjmx`. If full JMX features is not available, only the `Server` MBean is supplied and only the Server shutdown operation is available. The JVM platform MBean server is also exposed and it is accessible through the url: `service:jmx:rmi:///jndi/rmi://<host>:<port>/jmxrmi`. Note that the configuration of the Connector applies to both cases; hence, access to the JVM platform MBean server from this Connector is not configured through the `com.sun.management.jmxremote` JVM properties. Also note that TLS/SSL is an optional feature, available depending on Edition and License Type. To know what features are enabled by your license, please see the `License` tab of the Monitoring Dashboard (by default, available at `/dashboard`).

**Type:** object

**Default:**

```
{"credentialSecrets":[],"dataPort":{"enableSsl":null,"value":null},"enablePortTest":true,"enablePublicAccess":false,"enabled":true,"hostname":null,"listeningInterface":null,"port":{"enableSsl":false,"value":8888},"sslConfig":{"allowCipherSuites":[],"allowProtocols":[],"enforceServerCipherSuitePreference":null,"keystoreRef":null,"removeCipherSuites":[],"removeProtocols":["SSL","TLSv1$","TLSv1.1"]},"testTimeoutMillis":5000}
```
### [management.jmx.rmiConnector.credentialSecrets](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L2083)
     
Optional but ineffective if `enablePublicAccess` is set to `true`. The reference to the secrets containing the credentials of the users enabled to access the RMI Connector. Every Secret must contain the keys `user` and `password`. If `enablePublicAccess` is set to `false`, at least one set of credentials should be supplied in order to allow access through the connector. This is also needed if you wish to use the provided "stop" script; the script will always use the first user supplied.

**Type:** list

**Default:** `[]`
### [management.jmx.rmiConnector.dataPort](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L2097)
     
Optional. TCP data port configuration.

**Type:** object

**Default:** `{"enableSsl":null,"value":null}`
### [management.jmx.rmiConnector.dataPort.enableSsl](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L2110)
     
Optional. If set to `true`, enables TLS/SSL communication by the connector; TLS/SSL at this level is supported by some JMX clients, like jconsole, that don't support TLS/SSL on the main  port.

**Type:** bool

**Default:** `the same as configured in rmiConnector.port.enableSsl`
### [management.jmx.rmiConnector.dataPort.value](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L2104)
     
Optional. TCP port that will be used by the RMI Connector for its own communication stuff. The port has not to be specified in the client access url, but it may have to be considered for firewall settings.lightstreamer_conf-8.0.0-b1-5107

**Type:** int

**Default:** `the same as configured in rmiConnector.port.value`
### [management.jmx.rmiConnector.enablePortTest](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L2132)
     
Optional. Enables a preliminary test on the reachability of the RMI Server through the configured hostname. Note that the reachability is not needed for the Server itself, so the test is only for the benefit of other clients, including the "stop" script; but, since other clients may be run in different environments, the outcome of this test may not be significant. If set to `true`, enables the test; if the test fails, the whole Server startup will fail. If successful and the "stop" script is launched in the same environment of the Server, the script should work. If set to `false`, disables the test, but this setting can be overridden by setting `jmx.enableStoppingServiceCheck` to `true`.

**Type:** bool

**Default:** `true`
### [management.jmx.rmiConnector.enablePublicAccess](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L2072)
     
Optional. Enables the RMI Connector access without credentials. If set to `true`, requests to the RMI Connector are always allowed. If set to `false`, requests to the RMI Connector are subject to user authentication; the allowed users are set in the "user" elements.

**Type:** bool

**Default:** `false`
### [management.jmx.rmiConnector.enabled](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L2066)
     
Optional. Enables the RMI Connector.

**Type:** bool

**Default:** `true`
### [management.jmx.rmiConnector.hostname](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L2119)
     
Optional. A hostname by which the RMI Server can be reached from all the clients. In fact, the RMI Connector, for its own communication stuff, does not use the hostname specified in the client access url, but needs an explicit server-side configuration. Note that, if you wish to use the provided "stop" script, the specified hostname has to be visible also from local clients.

**Type:** string

**Default:** `the value of the java.rmi.server.hostname JVM property`
### [management.jmx.rmiConnector.listeningInterface](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L2156)
     
Optional. Can be used on a multihomed host to specify the IP address to bind the HTTP/HTTPS server sockets to, for all the communication. Note that, when a listening interface is configured and depending on the local network configuration, specifying a suitable `rmiConnector.hostname` setting may be needed to make the connector accessible, even from local clients.

**Type:** string

**Default:** `accept connections on any/all local addresses`
### [management.jmx.rmiConnector.port](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L2086)
     
Mandatory if `enabled` is set to `true`. TCP port configuration.

**Type:** object

**Default:** `{"enableSsl":false,"value":8888}`
### [management.jmx.rmiConnector.port.enableSsl](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L2094)
     
Optional. If set to `true`, enables TLS/SSL communication. Note that this case is not managed by some JMX clients, like jconsole.

**Type:** bool

**Default:** `false`
### [management.jmx.rmiConnector.port.value](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L2090)
     
Mandatory. TCP port on which the RMI Connector will be available. This is the port that has to be specified in the client access url.

**Type:** int

**Default:** `8888`
### [management.jmx.rmiConnector.sslConfig](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L2161)
     
Mandatory if `rmiConnector.enableSsl` or `rmiConnector.dataPort.enableSsl` is set to `true`. TLS/SSL settings for the RMI Connector.

**Type:** object

**Default:**

```
{"allowCipherSuites":[],"allowProtocols":[],"enforceServerCipherSuitePreference":null,"keystoreRef":null,"removeCipherSuites":[],"removeProtocols":["SSL","TLSv1$","TLSv1.1"]}
```
### [management.jmx.rmiConnector.sslConfig.allowCipherSuites](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L2176)
     
Optional but forbidden if `removeCipherSuites` is used. Specifies all the cipher suites allowed for the interaction, in case TLS/SSL is enabled for part or all the communication. See notes for `servers.{}.sslConfig.allowCipherSuites`.

**Type:** list

**Default:** `[]`
### [management.jmx.rmiConnector.sslConfig.allowProtocols](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L2201)
     
Optional but forbidden if `removeProtocols` is used. Specifies one or more protocols allowed for the TLS/SSL interaction, in case TLS/SSL is enabled for part or all the communication. See notes for `servers.{}.sslConfig.allowProtocols`.

**Type:** list

**Default:** `[]`
### [management.jmx.rmiConnector.sslConfig.enforceServerCipherSuitePreference](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L2193)
     
Optional. Determines which side should express the preference when multiple cipher suites are in common between server and client (in case TLS/SSL is enabled for part or all the communication). See notes for `servers.{}.sslConfig.enforceServerCipherSuitePreference`.

**Type:** string

**Default:** `nil`
### [management.jmx.rmiConnector.sslConfig.keystoreRef](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L2170)
     
Mandatory, The reference to a keystore configuration (defined in `keystores`) to be used in case TLS/SSL is enabled for part or all of the communication. See the `keystores.myServerKeystore` for general details on keystore configuration. These include the runtime replacement of the keystore, with one difference: if the load of the new keystore fails, the RMI Connector may be left unreachable.

**Type:** string

**Default:** `nil`
### [management.jmx.rmiConnector.sslConfig.removeCipherSuites](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L2185)
     
Optional but forbidden if `allowCipherSuites` is used. Pattern to be matched against the names of the enabled cipher suites in order to remove the matching ones from the enabled cipher suites set to be used in case TLS/SSL is enabled for part or all the communication. See notes for `servers.{}.sslConfig.removeCipherSuites`.

**Type:** list

**Default:** `[]`
### [management.jmx.rmiConnector.sslConfig.removeProtocols](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L2210)
     
Optional but forbidden if `allowProtocols` is used. Pattern to be matched against the names of the enabled TLS/SSL protocols in order to remove the matching ones from the enabled protocols set to be used in case TLS/SSL is enabled for part or all the communication. See notes for `servers.{}.sslConfig.removeProtocols`.

**Type:** list

**Default:** `["SSL","TLSv1$","TLSv1.1"]`
### [management.jmx.rmiConnector.testTimeoutMillis](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L2147)
     
Optional. Timeout to be posed on the connection attempts through the RMI Connector. If `0`, no timeout will be posed. The setting affects: - The reachability test (if enabled through `enablePortTest`). - The connector setup operation; in fact this operation may involve a   connection attempt, whose failure, however, would not prevent the   setup from being successful. If the configured hostname were not   visible locally, the setup might take long time; by setting a timeout   the operation would not block the whole Server startup.   However, the RMI Connector (and the "stop" script) might not be   available immediately after the startup, and any late failure   preventing the connector setup would be ignored. On the other hand, the setting is ignored by the "stop" script.

**Type:** int

**Default:** `5000`
### [management.jmx.sessionMbeanAvailability](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L2245)
     
Optional. Enables the availability of session-related mbeans, the ones identified by `type="Session"`. If set to `Y` (quoted Y — unquoted `Y` would be parsed as a YAML boolean), no mbeans of type `Session` are generated, but for a fake mbean which acts as a reminder that the option can be enabled. If set to `sampled_statistics_only`, for each active session, a corresponding mbean of type `Session` is available, but all the statistics based on periodic sampling are disabled. If set to `N` (quoted N — unquoted `N` would be parsed as a YAML boolean), for each active session, a corresponding mbean of type `Session` is available with full functionality. The support for session-related mbeans can pose a significant overload on the Server when many sessions are active and many of them are continuously created and closed. For this reason, the support is disabled by default.

**Type:** string

**Default:** `"Y"`
### [management.maxTaskWaitMillis](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L2030)
     
Optional. Threshold wait time for a task enqueued for running on any of the internal thread pools. The current wait time is periodically sampled by the Server Monitor on each pool and, whenever it exceeds this threshold on a pool, a warning is logged. Note that warning messages can be issued repeatedly. A `0` value disables the check.

**Type:** int

**Default:** `10000`
### [management.noLoggingIpAddresses](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L1988)
     
Optional. List of IP addresses of Clients whose activity is not to be logged.

**Type:** list

**Default:** `[]`
### [management.readinessCheck](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L2539)
     
Optional. Configuration of the "/lightstreamer/readiness_check" request url, which allows cluster manager to get a report of the availability of the Adapters currently loaded. The Server should always answer to the request with a json string of the following form:    {     "SET1" : {       "metadataAdapter" : "enabled",       "dataAdapters" : {         "DATA1" : "enabled",         "DATA2" : "enabled",         "DATA3" : "disabled"       }     },     "SET2" : {       "metadataAdapter" : "enabled",       "dataAdapters" : {         "DATA1" : "enabled",         "DATA2" : "disabled"       }     }   }  Note that the "disabled" flag is available only for Adapters based on the SDK for Java In-process Adapters version 9.0.0 and above (a.k.a. v9+). All the other Adapters are always reported as "enabled". The latter includes all  Remote Adapters, also when handled by a Robust Proxy Adapter. Hence, a  Robust Proxy Adapter currently disconnected from the Remote counterpart will  still be reported as "enabled". Support for clustering is an optional feature, available depending on Edition and License Type.

**Type:** object

**Default:**

```
{"availableOnServers":[],"enableAvailabilityOnAllServers":false}
```
### [management.readinessCheck.availableOnServers](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L2551)
     
Optional but ineffective if `enableAvailabilityOnAllServers` is set to `true`. List of server socket references (defined in `servers.{}`) for which readiness check requests can be issued.

**Type:** list

**Default:** `[]`
### [management.readinessCheck.enableAvailabilityOnAllServers](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L2546)
     
Optional. Enables the readiness check url on all server sockets. If set to `true`, the readiness check request can be issued through all the defined server sockets. If set to `false`, the readiness check request can be issued only through the server sockets specified in the `availableOnServers` setting, if any.

**Type:** bool

**Default:** `false`
### [management.unexpectedWaitThresholdMillis](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L2010)
     
Optional. Threshold time for long Adapter call alerts. All Data and Metadata Adapter calls should perform as fast as possible, to ensure that client requests are accomplished quickly. Slow methods may also require that proper thread pools are configured. Hence, all invocations to the Adapters (but for the initialization phase) are monitored and a warning is logged whenever their execution takes more than this time. A `0` value disables the check.

**Type:** int

**Default:** `0`

## Push session settings
 
### [pushSession](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L2555)
     
Mandatory. Push session configuration.

**Type:** object

**Default:**

```
{"compressionThreshold":1024,"contentLength":{"default":4000000,"specialCases":[]},"defaultDiffOrders":[],"defaultKeepaliveMillis":{"randomize":false,"value":5000},"enableDeltaDelivery":true,"enableEnrichedContentType":true,"jsonPatchMinLength":50,"maxBufferSize":1000,"maxDelayMillis":30,"maxIdleMillis":{"randomize":false,"value":30000},"maxKeepaliveMillis":30000,"maxPollingMillis":15000,"maxRecoveryLength":null,"maxRecoveryPollLength":-1,"maxStreamingMillis":null,"minInterPollMillis":0,"minKeepaliveMillis":1000,"missingMessageTimeoutMillis":30000,"preserveUnfilteredCommandOrdering":false,"reusePumpBuffers":"AUTO","sendbuf":1600,"serviceUrlPrefixes":[],"sessionRecoveryMillis":13000,"sessionTimeoutMillis":10000,"subscriptionTimeoutConfig":{"scope":"INTERRUPTION","timeoutMillis":5000},"useCompression":"AUTO"}
```
### [pushSession.compressionThreshold](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L2645)
     
Optional. Minimum response body size (in bytes) required for compression to be applied, regardless of the `useCompression` setting, as we guess that no benefit would come. It is not applied to streaming responses, which are compressed incrementally.

**Type:** int

**Default:** `1024`
### [pushSession.contentLength](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L2591)
     
Mandatory. Maximum size of HTTP streaming responses; when the maximum size is reached, the connection is closed but the session remains active and the Client can continue listening to the item update events by binding the session to another connection. This setting is also used as the maximum length allowed for poll responses; if more data were available, they would be kept for the next poll request. The Setting is not used for streaming responses over WebSockets. The optimal content-length for web clients (i.e., browser user agents) should not be too high, in order to reduce the maximum allocated memory on the client side. Also note that some browsers, in case of a very high content-length, may reduce streaming capabilities (noticed with IE8 and 4GB). This setting can be overridden by the Clients (some LS client libraries actually set their own default). The lowest possible value for the content-length is decided by the Server, so as to allow the connection to send a minimal amount of data.

**Type:** object

**Default:** `{"default":4000000,"specialCases":[]}`
### [pushSession.contentLength.default](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L2595)
     
Mandatory. Defines the maximum size of HTTP streaming responses (and the upper limit for polling responses).

**Type:** int

**Default:** `4000000`
### [pushSession.contentLength.specialCases](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L2602)
     
Optional. List of special cases for defining the HTTP content-length to be used for stream/poll response (through `specialCases[].value`) when the user-agent supplied with the request contains all the specified string (through `specialCases[].userAgentContains`). Special cases are evaluated in sequence, until one is enabled.

**Type:** list

**Default:** `[]`
### [pushSession.defaultDiffOrders](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L2827)
     
Optional. List of algorithms to be tried by default to perform the "delta delivery" of changed fields in terms of difference between previous and new value. This list is applied only on fields of items for which no specific information is provided by the Data Adapter. For each value to be sent to some client, the algorithms are tried in the order specified by this list, until one is found which is compatible with both client capabilities and the involved values. Available names are: - `jsonpatch`: computes the difference in JSON Patch format, provided that    the values are valid JSON representations; - `diff_match_patch`: computes the difference with Google's   "diff-match-patch" algorithm (the result is then serialized to the custom   "TLCP-diff" format). - `prefix_suffix_diff`: computes the difference by just taking into   consideration any common prefix and/or suffix of the values and expresses   the result in the custom "TLCP-diff" format. Note that trying "diff" algorithms on unsuitable data may waste resources. For this reason, the default algorithm list is empty,which means that no algorithm is ever tried by default. The best way to enforce algorithms is to do that on a field-by-field basis through the Data Adapter interface.

**Type:** list

**Default:** `[]`
### [pushSession.defaultKeepaliveMillis](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L2908)
     
Mandatory. Default keep-alive configuration.

**Type:** object

**Default:** `{"randomize":false,"value":5000}`
### [pushSession.defaultKeepaliveMillis.randomize](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L2924)
     
Optional. If set to `true`, causes keepalives to be sent at a random, shorter interval immediately following a data event (possibly even shorter than the `minKeepaliveMillis` setting). This can be useful if many sessions subscribe to the same items and updates for these items are rare, to avoid that also the keepalives for these sessions occur at the same times.

**Type:** bool

**Default:** `false`
### [pushSession.defaultKeepaliveMillis.value](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L2916)
     
Mandatory. Longest write inactivity time allowed on the socket. If no updates have been sent after this time, then a small keep-alive message is sent. Note that the Server also tries other types of checks of the availability of current sockets, which don't involve writing data to the sockets. This setting can be overridden by the Client.

**Type:** int

**Default:** `5000`
### [pushSession.enableDeltaDelivery](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L2805)
     
Optional. Configuration of the policy adopted for the delivery of updates to the clients. If set to `true`, the Server is allowed to perform "delta delivery"; it will send special notifications to notify the clients of values that are unchanged with respect to the previous update for the same item; moreover, if supported by the client SDK, it may send the difference between previous and new value for updates which involve a small change. If set to `false`, the Server always sends to the clients the actual values in the updates; note that any missing field in an update from the Data Adapter for an item in `MERGE` mode is just a shortcut for an unchanged value, hence the old value will be resent anyway. Adopting the "delta delivery" is in general more efficient than always sending the values. On the other hand, checking for unchanged values and/or evaluating the difference between values puts heavier memory and processing requirements on the Server. In case "delta delivery" is adopted, the burden of recalling the previous values is left to the clients. This holds for clients based on the "SDK for Generic Client Development". This also holds for clients based on some old versions of the provided SDK libraries, which just forward the special unchanged notifications through the API interface. Old versions of the .NET, Java SE (but for the ls_proxy interface layer), Native Flex and Java ME libraries share this behavior. Forcing a redundant delivery would simplify the client code in all the above cases.

**Type:** bool

**Default:** `true`
### [pushSession.enableEnrichedContentType](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L2654)
     
Optional. Configuration of the content-type to be specified in the response headers when answering to session requests issued by native client libraries and custom clients. If set to `true`, the server will specify the `text/enriched` content-type. This setting might be preferable when communicating over certain service providers that may otherwise buffer streaming connections. if set to `false`, the server will specify the `text/plain` content-type.

**Type:** bool

**Default:** `true`
### [pushSession.jsonPatchMinLength](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L2844)
     
Optional. Minimum length among two update values (old and new) which enables the use of the JSON Patch format to express the new value as the difference with respect to the old one, when this is possible. If any value is shorter, it will be assumed that the computation of the difference in this way will yield no benefit. The special value `none` is also available. In this case, when the computation of the difference in JSON Patch format is possible, it will always be used, regardless of efficiency reasons. This can be leveraged in special application scenarios, when the clients require to directly retrieve the updates in the form of JSON Patch differences. Note, however, that whenever some data is not compliant with JSON Patch, the full value will still be sent.

**Type:** any

**Default:** `50`
### [pushSession.maxBufferSize](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L2677)
     
Optional. Maximum size for any `ItemEventBuffer`. It applies to `RAW` and `COMMAND` mode and to any other case of unfiltered subscription. For filtered subscriptions, it poses an upper limit on the maximum buffer size that can be granted by the Metadata Adapter or requested through the subscription parameters. Similarly, it poses an upper limit to the length of the snapshot that can be sent in `DISTINCT` mode, regardless of the value returned by `getDistinctSnapshotLength`. See the General Concepts document for details on when these buffers are used. An excessive use of these buffers may give rise to a significant memory footprint; to prevent this, a lower size limit can be set. Note that the buffer size setting refers to the number of update events that can be kept in the buffer, hence the consequent memory usage also depends on the size of the values carried by the enqueued updates. As lost updates for unfiltered subscriptions are logged on the `logging.loggers.lightstreamerLogger.subLoggers.pump` logger at `INFO` level, if a low buffer size limit is set, it is advisable also setting this logger at `WARN` level. Aggregate statistics on lost updates are also provided by the JMX interface (if available) and by the Internal Monitor. A zero (or negative) value poses no limits (i.e. unlimited buffer).

**Type:** int

**Default:** `1000`
### [pushSession.maxDelayMillis](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L2905)
     
Optional. Longest delay that the Server is allowed to apply to outgoing updates to collect more updates in the same packet. This value sets a trade-off between Server scalability and maximum data latency. It also sets an upper bound to the maximum update frequency for items not subscribed with unlimited or unfiltered frequency.

**Type:** int

**Default:** `30`
### [pushSession.maxIdleMillis](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L2946)
     
Mandatory. Maximum idle time configuration.

**Type:** object

**Default:** `{"randomize":false,"value":30000}`
### [pushSession.maxIdleMillis.randomize](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L2961)
     
Optional. If set to `true`, causes polls immediately following a data event to wait for a random, shorter inactivity time. This can be useful if many sessions subscribe to the same items and updates for these items are rare, to avoid that also the following polls for these sessions occur at the same times.

**Type:** bool

**Default:** `false`
### [pushSession.maxIdleMillis.value](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L2954)
     
Mandatory. Longest inactivity time allowed on the socket while waiting for updates to be sent to the client through the response to asynchronous poll request. If this time elapses, the request is answered with no data, but the client can still rebind to the session with a new poll request. A shorter inactivity time limit can be requested by the client.

**Type:** int

**Default:** `30000`
### [pushSession.maxKeepaliveMillis](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L2932)
     
Mandatory. Upper bound to the keep-alive time requested by a Client. Must be greater than the `pushSession.defaultKeepaliveMillis` setting.

**Type:** int

**Default:** `30000`
### [pushSession.maxPollingMillis](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L2943)
     
Mandatory. Longest time a client is allowed to wait, after receiving a poll answer, before issuing the next poll request. Note that, upon completion of a poll request, a session must be kept active, while waiting for the next poll request. The session keeping time must to be requested by the Client within a poll request, but the Server, within the response, can notify a shorter time, if limited by this setting. The session keeping time for polling may cumulate with the keeping time upon disconnection, as set by `pushSession.sessionTimeoutMillis`

**Type:** int

**Default:** `15000`
### [pushSession.maxRecoveryLength](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L2718)
     
Optional. Maximum number of bytes of streaming data, already sent or being sent to the Client, that should be kept, in order to allow the Client to recover the session, in case a network issue should interrupt the streaming connection and prevent the client from receiving the latest packets. Note that recovery is available only for some client versions; if any other version were involved, no data would be kept. A `0` value also prevents any accumulation of memory.

**Type:** int

**Default:** `the value configured for pushSession.sendbuf`
### [pushSession.maxRecoveryPollLength](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L2728)
     
Optional. Maximum size supported for keeping a polling response, already sent or being sent to the Client, in order to allow the Client to recover the session, in case a network issue should interrupt the polling connection and prevent the client from receiving the latest response. Note that recovery is available only for some client versions; if any other version were involved, no data would be kept. A `0` value also prevents any accumulation of memory. On the other hand, a value of `-1` relieves any limit.

**Type:** int

**Default:** `-1`
### [pushSession.maxStreamingMillis](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L2619)
     
Optional. Maximum lifetime allowed for single HTTP streaming responses; when this timeout expires, the connection is closed, though the session remains active and the Client can continue listening to the `UpdateEvents` by binding the session to another connection. Setting this timeout is not needed in normal cases; it is provided just in case any user agent or intermediary node turned out to be causing issues on very long-lasting HTTP responses. The setting does not apply to polling responses or to streaming responses over WebSockets. If not specified, no limit is set; the streaming session duration will be limited only by the `pushSession.contentLength` setting and, at least, by the keep-alive message activity.

**Type:** int

**Default:** `see description`
### [pushSession.minInterPollMillis](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L2974)
     
Optional. Shortest time allowed between consecutive polls on a session. If the client issues a new polling request and less than this time has elapsed since the STARTING of the previous polling request, the polling connection is kept waiting until this time has elapsed. In fact, neither a `pushSession.minPollingMillis` nor a `pushSession.maxPollingMillis` setting are provided, hence a client is allowed to request `0` for both, so that the real polling frequency will only be determined by roundtrip times. However, in order to avoid that a similar case causes too much load on the Server, this setting can be used as a protection, to limit the polling frequency.

**Type:** int

**Default:** `0`
### [pushSession.minKeepaliveMillis](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L2928)
     
Mandatory. Lower bound to the keep-alive time requested by a Client. Must be lower than the `pushSession.defaultKeepaliveMillis` setting.

**Type:** int

**Default:** `1000`
### [pushSession.missingMessageTimeoutMillis](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L2779)
     
Optional. Timeout used to ensure the proper ordering of client-sent messages, within the specified message sequence, before sending them to the Metadata Adapter's message-processing method. In case a client request is late or does not reach the Server, the next request may be delayed until this timeout expires, while waiting for the late request to be received; then, the next request is forwarded and the missing one is discarded with no further recovery and the client application is notified. Note that missing or delayed messages can only occur if the client, for any reason, cannot use websockets and resorts to HTTP. Message ordering does not concern the old synchronous interfaces for client message submission. Ordering and delaying also does not apply to the special "UNORDERED_MESSAGES" sequence, although, in this case, discarding of late messages is still possible, in order to ensure that the client eventually gets a notification. A high timeout (as the default one) reduces the discarded messages, by allowing the client library to reissue requests that have got lost. A low timeout reduces the delays of subsequent messages in case a request has got lost and can be used if message dropping is acceptable.

**Type:** int

**Default:** `30000`
### [pushSession.preserveUnfilteredCommandOrdering](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L2859)
     
Optional. Configuration of the update management for items subscribed to in `COMMAND` mode with unfiltered dispatching. If set to `true`, the order in which updates are received from the Data Adapter is preserved when sending updates to the clients; in this case, any frequency limits imposed by license limitations are applied to the whole item and may result in a very slow update flow. If set to `false`, provided that no updates are lost, the Server can send enqueued updates in whichever order; it must only ensure that, for updates pertaining to the same key, the order in which updates are received from the Data Adapter is preserved; in this case, any frequency limits imposed by license limitations are applied for each key independently. No item-level choice is possible. However, setting this flag as `true` allows for backward compatibility to versions before 4.0, if needed.

**Type:** bool

**Default:** `false`
### [pushSession.reusePumpBuffers](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L2876)
     
Optional. Policy to be adopted for the handling of session-related data when a session is closed. If set to `Y` (quoted Y — unquoted `Y` would be parsed as a YAML boolean), internal buffers used for composing and sending updates are kept among session-related data throughout the life of each session; this speeds up update management. If set to `N` (quoted N — unquoted `N` would be parsed as a YAML boolean), internal buffers used for composing and sending updates are allocated and deallocated on demand; this minimizes the requirements in terms of permanent per-session memory and may be needed in order to handle a very high number of concurrent sessions, provided that the per-session update activity is low from memory when the session is closed. If set to `AUTO`, the current setting of `pushSession.enableDeltaDelivery` is used; in fact, setting `pushSession.enableDeltaDelivery` as `false` may denote the need for reducing permanent per-session memory.

**Type:** string

**Default:** `"AUTO"`
### [pushSession.sendbuf](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L2898)
     
Optional. Size to be set for the socket TCP send buffer in case of streaming connections. The ideal setting should be a compromise between throughput, data aging, and memory usage. A large value may increase throughput, particularly in sessions with a high update activity and a high roundtrip time; however, in case of sudden network congestion, the queue of outbound updates would need longer to be cleared and these updates would reach the client with significant delays. On the other hand, with a small buffer, in case of sudden network congestion, most of the ready updates would not be enqueued in the TCP send buffer, but inside the Server, where there would be an opportunity to conflate them with newer updates. The main problem with a small buffer is when a single update is very big, or a big snapshot has to be sent, and the roundtrip time is high; in this case, the delivery could be slow. However, the Server tries to detect these cases and temporarily enlarge the buffer. Hence, the default setting is very small and it is comparable with a typical packet size. There shouldn't be any need for an even smaller value; also note that the system may force a minimum size. Higher values should make sense only if the expected throughput is high and responsive updates are desired.

**Type:** int

**Default:** `1600`
### [pushSession.serviceUrlPrefixes](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L2571)
     
Optional. If used, defines one or multiple alternative url paths for all requests related to the streaming services, which will be composed by the specified prefix followed by `/lightstreamer`. Then it will be possible to instruct the Unified Client SDKs to use an alternative path by adding its prefix to the supplied Server address. The specified path prefixes must be absolute. Note that, regardless of this setting, the standard path, which is `/lightstreamer`, is always active. By supporting dedicated paths, it becomes possible to address different Server installations with the same hostname, by instructing an intermediate proxy to forward each client request to the proper place based on the prefix, even if the prefix is not stripped off by the proxy. However, this support does not apply to the Internal Web Server and to the Monitoring Dashboard.

**Type:** list

**Default:** `[]`
### [pushSession.sessionRecoveryMillis](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L2707)
     
Optional. Longest time a session can be kept alive, after the interruption of a connection at network level, waiting for the Client to attempt a recovery. Since a disconnection may affect the Client without affecting the Server, this also instructs the Server to keep track of the events already sent for this time duration, to support unexpected recovery requests. The client should attempt a recovery request immediately after detecting the interruption; however, the request may be delayed in cases such as: - there is a network outage of a few seconds and the client must retry, - the client detects the interruption because of the stalled timeout. Hence, the optimal value should be tuned according with client-side timeouts to ensure the better coverage of cases. Note that recovery is available only for some client versions; if any other version were involved, the session would be closed immediately. A `0` value also prevents any accumulation of memory.

**Type:** int

**Default:** `13000`
### [pushSession.sessionTimeoutMillis](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L2690)
     
Mandatory. Longest time a disconnected session can be kept alive while waiting for the Client to rebind such session to another connection, in order to make up for client or network latencies. Note that the wait is not performed when the session is being closed because of an explicit disconnection by the client. If the client has requested an inactivity check on a streaming connection, the same timeout is also started when no control request (or reverse heartbeat) has been received for the agreed time (again, in order to make up for client or network latencies). If it expires, the current streaming connection will be ended and the client will be requested to rebind to the session (which triggers the previous case).

**Type:** int

**Default:** `10000`
### [pushSession.subscriptionTimeoutConfig](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L2736)
     
Optional. Configuration of the delay to be applied to unsubscriptions issued by the clients to prevent immediate unsubscription from the Data Adapter (in case an unsubscription is the last one), to allow further subscriptions occurred within short time to resume the item. As a consequence of this wait, some items might temporarily appear as being subscribed to, even if no session were using them.

**Type:** object

**Default:** `{"scope":"INTERRUPTION","timeoutMillis":5000}`
### [pushSession.subscriptionTimeoutConfig.scope](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L2750)
     
Optional. Determines how the timeout is applied to unsubscriptions issued by the clients: - If `ALL`, the delay is applied to all unsubscriptions. - If `INTERRUPTION` (the default) the delay is applied only to implicit   unsubscriptions caused by the termination of a session according with   the assumption that the client could be just refreshing the page and new   subscriptions will follow shortly).   If a session is closed after being kept active because of the   `pushSession.sessionTimeoutMillis` or   `pushSession.sessionRecoveryMillis` setting, the accomplished wait is   considered as valid also for this subscription wait purpose. If set to an empty value or null, the default value will be used.

**Type:** string

**Default:** `"INTERRUPTION"`
### [pushSession.subscriptionTimeoutConfig.timeoutMillis](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L2758)
     
Optional. The timeout to be applied. If set to an empty value or null, the default depends on the `scope` setting: - if `ALL`, it is `0`; - if `INTERRUPTION` or missing, it is the time configured for   `pushSession.sessionTimeoutMillis`.

**Type:** int

**Default:** `5000`
### [pushSession.useCompression](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L2639)
     
Optional. Enables the use of the "gzip" content encoding, as defined by the HTTP 1.1 specifications, for compressing the resource content on HTTP responses; compression is currently not supported for responses over WebSockets. If set to `"Y"` (quoted Y — unquoted `Y` would be parsed as a YAML boolean), Gzip compression will be used whenever an HTTP 1.1 response is permitted (for streaming responses, the "chunked" transfer encoding should also be allowed), provided that the client has declared to accept it through the proper http request headers. If set to `"N"` (quoted N — unquoted `N` would be parsed as a YAML boolean), causes no specific content encoding to be applied for all kinds of contents. If set to `AUTO`, Gzip compression will not be used, unless using it is recommended in order to handle special cases (and provided that all the conditions for compression are met; see case `"Y"` above). Compression for streaming responses is applied incrementally. The use of compression may relieve the network level at the expense of the Server performance. Note that bandwidth control and output statistics remain based on the uncompressed content.

**Type:** string

**Default:** `"AUTO"`

## Mpn settings
 
### [mpn](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L2986)
     
Mandatory. Mobile Push Notification (MPN) module configuration. This module is able to receive updates from an item subscription on behalf of a user, and forward them to a mobile push notification service, such as Apple's APNs or Google's FCM. If not defined, the MPN module will not start in any case, and all requests related to mobile push notifications will be rejected. Mobile Push Notification support is an optional feature, available depending on Edition and License Type. To know what features are enabled by your license, please see the `License` tab of the Monitoring Dashboard (by default, available at `/dashboard`).

**Type:** object

**Default:**

```
{"activationOnStartUp":{"enabled":true,"maxDelayMillis":-1},"appleNotifierConfig":{"apps":{"myApp":{"enabled":false,"id":null,"keystoreRef":null,"pushPackageFileRef":null,"serviceLevel":"test","triggerExpressions":[]}},"connectionTimeoutMillis":30000,"keystores":{"myAppKeystore":{"keystoreFileSecretRef":null,"keystorePasswordSecretRef":null}},"maxConcurrentConnections":1,"minSendDelayMillis":1000},"appleWebServicePath":"/apple_web_service","collectorPeriodMinutes":60,"deviceHandlerPool":{"maxFree":null,"maxSize":null},"deviceInactivityTimeoutMinutes":10080,"enableModuleRecovery":true,"enabled":false,"executorPool":{"maxFree":0,"maxSize":10},"googleNotifierConfig":{"apps":{"myApp":{"enabled":false,"packageName":null,"serviceJsonFileRef":null,"serviceLevel":"test","triggerExpressions":[]}},"messagingPoolSize":null,"minSendDelayMillis":1000},"hibernateConfig":{"connection":{"credentialsSecretRef":"hsql-factory-secret","dialect":"org.hibernate.dialect.HSQLDialect","jdbcDriverClass":"org.hsqldb.jdbcDriver","jdbcUrl":"jdbc:hsqldb:hsql://localhost:9001"},"optionalConfiguration":{"cache.provider_class":"org.hibernate.cache.internal.NoCacheProvider","current_session_context_class":"thread","hbm2ddl.auto":"update","hikari.connectionTimeout":"5000","show_sql":"false"}},"internalDataAdapter":"MPN_INTERNAL_DATA_ADAPTER","moduleCheckPeriodMillis":5000,"moduleTimeoutMillis":30000,"mpnPumpPoolSize":null,"mpnTimerPoolSize":1,"notifierPoolSize":null,"reactionOnDatabaseFailure":"continue_operation","requestTimeoutMillis":15000}
```
### [mpn.activationOnStartUp](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L3095)
     
Optional. Enables the startup of the module upon Server startup. If module startup is prevented, or not yet completed, or completed unsuccessfully, the module is inactive. This means that no subscription processing is performed and any client MPN requests are refused.

**Type:** object

**Default:** `{"enabled":true,"maxDelayMillis":-1}`
### [mpn.activationOnStartUp.enabled](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L3105)
     
Optional. If set to `true`, a module startup will be initiated immediately at Server startup through the mechanism set by `maxDelayMillis`. If set to `false`, the Server will start with an inactive module. Note: the initialization of a new module (as well as the deactivation of the current module), can be requested at any time through the JMX interface (full JMX features is an optional feature, available depending on Edition and License Type).

**Type:** bool

**Default:** `true`
### [mpn.activationOnStartUp.maxDelayMillis](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L3114)
     
Optional. If not specified, or set to `-1`, the Server startup will be blocked until module startup completion; if the module startup fails, the Server startup will fail in turn. Otherwise, the Server startup will be blocked only up to the specified delay. If the delay expires, the Server may start with the module temporarily inactive; moreover, if the module startup eventually fails, the Server will keep running with an inactive  module.

**Type:** int

**Default:** `-1`
### [mpn.appleNotifierConfig](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L3222)
     
Optional. Apple platforms notifier configuration.

**Type:** object

**Default:**

```
{"apps":{"myApp":{"enabled":false,"id":null,"keystoreRef":null,"pushPackageFileRef":null,"serviceLevel":"test","triggerExpressions":[]}},"connectionTimeoutMillis":30000,"keystores":{"myAppKeystore":{"keystoreFileSecretRef":null,"keystorePasswordSecretRef":null}},"maxConcurrentConnections":1,"minSendDelayMillis":1000}
```
### [mpn.appleNotifierConfig.apps](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L3250)
     
Optional. Map of apps that should receive mobile push notifications. Each entry in the map is an application configuration.

**Type:** object

**Default:**

```
{"myApp":{"enabled":false,"id":null,"keystoreRef":null,"pushPackageFileRef":null,"serviceLevel":"test","triggerExpressions":[]}}
```
### [mpn.appleNotifierConfig.apps.myApp](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L3253)
     
An application configuration.

**Type:** object

**Default:**

```
{"enabled":false,"id":null,"keystoreRef":null,"pushPackageFileRef":null,"serviceLevel":"test","triggerExpressions":[]}
```
### [mpn.appleNotifierConfig.apps.myApp.enabled](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L3256)
     
Optional. Enables this application configuration.

**Type:** bool

**Default:** `false`
### [mpn.appleNotifierConfig.apps.myApp.id](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L3262)
     
Mandatory if `enabled` is set to `true`. The app ID, which corresponds to the bundle ID of the app's binary. Note that for web apps (i.e. targeting Safari push notification) the ID must begin with `web`, e.g.: `web.com.mydomain.myapp`.

**Type:** string

**Default:** `nil`
### [mpn.appleNotifierConfig.apps.myApp.keystoreRef](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L3285)
     
Mandatory if `serviceLevel` is set to `development` or `production`. The reference to the keystore (defined in `mpn.appleNotifierConfig.keystores`) where Apple's certificate for the app ID is stored.

**Type:** string

**Default:** `nil`
### [mpn.appleNotifierConfig.apps.myApp.pushPackageFileRef](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L3293)
     
Optional. The ConfigMap name and key where the push package zip file is stored. This file contains a descriptor of the web app (i.e. targeting Safari push notification), and is mandatory only for web apps (ignore in other cases). See the General Concepts document for more information on how to produce this file.
Optional. The ConfigMap name and key where the push package zip file is stored. This file contains a descriptor of the web app (i.e. targeting Safari push notification), and is mandatory only for web apps (ignore in other cases). See the General Concepts document for more information on how to produce this file.

**Type:** object

**Default:** `nil`
### [mpn.appleNotifierConfig.apps.myApp.serviceLevel](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L3278)
     
Mandatory if `enabled` is set to `true`. Specifies the intended service level for the current app ID, must be one of: `test`, `development`, `production`. If set to `test`, notification will be logged only and no connection will be established with Apple's servers. The corresponding logger is `logging.loggers.lightstreamerLogger.subLoggers.mpn.apple`, notifications are logged at `INFO` level (see `logging.loggers.lightstreamerLogger.subLoggers.mpn.apple`). If set to `development` or `production`, notifications will be sent to, respectively, Apple's development or production servers. Note that for web apps (i.e. targeting Safari push notification) the `development` service level should not be used, as there is no corresponding `development` client environment that can receive notifications. Use either `production` or `test`.

**Type:** string

**Default:** `"test"`
### [mpn.appleNotifierConfig.apps.myApp.triggerExpressions](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L3320)
     
Optional. List of trigger expressions that will be accepted. Each item is a Java-compatible regular expression (see java.util.regex.Pattern): triggers requested via client APIs will be compared with each regular expression, and accepted only if there is at least one match. Remember that the MPN Module supports, as trigger, any Java boolean expression, including use of JDK classes and methods, with the addition of field references syntax (Client API in use for more information). Hence, this check is a safety measure required to avoid that clients can request triggers potentially dangerous for the Server, as each trigger may contain arbitrary Java code. If left empty or commented out, no triggers will be accepted. Please note that using an "accept all" regular expression like `.*` is possible, but still leaves the Server exposed to the danger of maliciously crafted triggers. Anyway, the Metadata Adapter has a second chance to check for trigger allowance. The example shown below is for a typical notification on threshold, where a field is compared against a numeric constant. Note: submitted trigger expressions are compared with this list of regular expressions after their named-arguments have been converted to indexed-arguments. Always specify fields with the `$[digits]` format, not the `${name}` format.

**Type:** list

**Default:** `[]`
### [mpn.appleNotifierConfig.connectionTimeoutMillis](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L3246)
     
Optional. Timeout for connecting to APNS services. In case of slow outgoing connectivity, increasing the timeout may be beneficial.

**Type:** int

**Default:** `30000`
### [mpn.appleNotifierConfig.keystores](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L3324)
     
Optional. Keystores definition.

**Type:** object

**Default:**

```
{"myAppKeystore":{"keystoreFileSecretRef":null,"keystorePasswordSecretRef":null}}
```
### [mpn.appleNotifierConfig.keystores.myAppKeystore](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L3327)
     
Keystore configuration for the app.

**Type:** object

**Default:**

```
{"keystoreFileSecretRef":null,"keystorePasswordSecretRef":null}
```
### [mpn.appleNotifierConfig.keystores.myAppKeystore.keystoreFileSecretRef](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L3331)
     
Mandatory. The Secret name and key where the keystore file is stored.
Mandatory. The Secret name and key where the keystore file is stored.

**Type:** object

**Default:** `nil`
### [mpn.appleNotifierConfig.keystores.myAppKeystore.keystorePasswordSecretRef](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L3337)
     
Mandatory. The Secret name and key where the keystore password is stored.
Mandatory. The Secret name and key where the keystore password is stored.

**Type:** object

**Default:** `nil`
### [mpn.appleNotifierConfig.maxConcurrentConnections](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L3242)
     
Optional. Maximum number of concurrent connections to APNS services. The connection pool starts with 1 connection and grows automatically as the load increases. If the expected load is very high, increasing the pool's maximum size may be beneficial. For apps with development service level, this parameter is ignored.

**Type:** int

**Default:** `1`
### [mpn.appleNotifierConfig.minSendDelayMillis](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L3235)
     
Optional. Minimum delay between successive mobile push notifications for the same app/device pair. Each app/device pair is subject to constraints on the pace mobile push notifications may be sent to it. For this reason, a minimum delay is set and may be altered with this parameter. Lowering it too much, and subsequently sending notifications with a high frequency, may cause Apple's Push Notification Service ("APNs") to close the connection and ban (temporarily or permanently) any successive notification. Mobile push notifications fired by a trigger are not subject to this limit and may be sent at higher pace.

**Type:** int

**Default:** `1000`
### [mpn.appleWebServicePath](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L3004)
     
Optional. Specifies the root path of the web service URL to be invoked by the client application on a Safari browser to enable Web Push Notifications. Currently, this is achieved by invoking the `window.safari.pushNotification.requestPermission` method. Only when the MPN module is enabled, the specified path is reserved and the Server identifies these special requests and processes them as required. Enabling the Internal Web Server (`webServer.enabled` set to `true`) is not needed for this; note that if the Internal Web Server is enabled, the processing of this path is different from the processing of the other URLs.

**Type:** string

**Default:** `"/apple_web_service"`
### [mpn.collectorPeriodMinutes](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L3138)
     
Optional. Periodicity of the device garbage collector. Once every this number of minutes, devices that have been inactive for more than `deviceInactivityTimeoutMinutes` are permanently deleted.

**Type:** int

**Default:** `60`
### [mpn.deviceHandlerPool](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L3166)
     
Optional. Requests the creation of a specific thread pool, `MPN DEVICE HANDLER`, specifically dedicated to the handling of the internal sessions that are used to receive subscription updates to be sent to the devices. In particular, during the startup phase, all the subscriptions needed to handle all the active push notifications are performed in a burst. If defined, the pool should be sized wide enough to support this burst of activity. If the pool is not defined, each "subscribe" call will be managed by the thread pool associated with the involved Data Adapter, similarly to ordinary sessions.

**Type:** object

**Default:** `{}`
### [mpn.deviceHandlerPool.maxFree](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L3177)
     
Optional. Specifies the maximum number of idle threads the pool may have. A `0` value means that the pool will not consume resources when idle.

**Type:** int

**Default:** `0`
### [mpn.deviceHandlerPool.maxSize](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L3171)
     
Optional. Specifies the maximum number of threads the pool may use.

**Type:** int

**Default:** `100`
### [mpn.deviceInactivityTimeoutMinutes](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L3133)
     
Optional. Timeout after which an inactive device is considered abandoned and is permanently deleted. A device is considered inactive if it is suspended (i.e., its device token has been rejected by the MPN service) or if it has no active subscriptions. A suspended device may be resumed with a token change (typically, client libraries handle this situation automatically).

**Type:** int

**Default:** `10080`
### [mpn.enableModuleRecovery](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L3125)
     
Optional. Enables the automatic initialization of a new module upon a health check failure. If set to `true`, upon a health check failure, the failed module will become inactive and the initialization of a new module will be started; if unsuccessful, the Server will continue running with an inactive module. If set to `false`, upon a health check failure, the failed module will become inactive and the Server will continue running with an inactive module. See `mpn.activationOnStartUp` for notes on inactive modules.

**Type:** bool

**Default:** `true`
### [mpn.enabled](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L2993)
     
Optional. MPN module master switch. If set to `false`, the MPN module will not start in any case, and all requests related to mobile push notifications will be rejected. Note that, by enabling the module, the handling of the special URL configured by `appleWebServicePath` is also enabled.

**Type:** bool

**Default:** `false`
### [mpn.executorPool](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L3145)
     
Optional. Sizes of request processor's (`MPN EXECUTOR`) thread pool. The request processor is devoted to process incoming MPN requests, such as subscription activations and deactivations. These requests interact with the database and may blocked in case of database disconnection. If not specified, all settings at their defaults will be used.

**Type:** object

**Default:** `{"maxFree":0,"maxSize":10}`
### [mpn.executorPool.maxFree](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L3154)
     
Optional. Specifies the maximum number of idle threads the pool may have. A `0` value means that the pool will not consume resources when idle.

**Type:** int

**Default:** `0`
### [mpn.executorPool.maxSize](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L3149)
     
Optional. Specifies the maximum number of threads the pool may use.

**Type:** int

**Default:** `10`
### [mpn.googleNotifierConfig](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L3342)
     
Optional. Google platforms notifier configuration.

**Type:** object

**Default:**

```
{"apps":{"myApp":{"enabled":false,"packageName":null,"serviceJsonFileRef":null,"serviceLevel":"test","triggerExpressions":[]}},"messagingPoolSize":null,"minSendDelayMillis":1000}
```
### [mpn.googleNotifierConfig.apps](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L3365)
     
Optional. Map of apps that should receive mobile push notifications. Each entry in the map is an application configuration.

**Type:** object

**Default:**

```
{"myApp":{"enabled":false,"packageName":null,"serviceJsonFileRef":null,"serviceLevel":"test","triggerExpressions":[]}}
```
### [mpn.googleNotifierConfig.apps.myApp](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L3368)
     
An application configuration.

**Type:** object

**Default:**

```
{"enabled":false,"packageName":null,"serviceJsonFileRef":null,"serviceLevel":"test","triggerExpressions":[]}
```
### [mpn.googleNotifierConfig.apps.myApp.enabled](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L3371)
     
Optional. Enables this application configuration.

**Type:** bool

**Default:** `false`
### [mpn.googleNotifierConfig.apps.myApp.packageName](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L3375)
     
Mandatory if `enabled` is set to `true`. The package name of the app.

**Type:** string

**Default:** `nil`
### [mpn.googleNotifierConfig.apps.myApp.serviceJsonFileRef](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L3397)
     
Mandatory if `serviceLevel` is set to `dry_run` or `production`. The ConfigMap name and key where the JSON descriptor for the Service Account credentials of this project on Firebase console is stored. See the General Concepts document for more information on how to obtain this file.

**Type:** object

**Default:** `nil`
### [mpn.googleNotifierConfig.apps.myApp.serviceLevel](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L3389)
     
Mandatory if `enabled` is set to `true`. Specifies the intended service level for the current app, must be one of: `test`, `dry_run`, `production`. If set to `test`, notification will be logged only and no connection will be established with Google's servers. The corresponding logger is `logging.loggers.lightstreamerLogger.subLoggers.mpn.google`, notifications are logged at `INFO` level (see `logging.loggers.lightstreamerLogger.subLoggers.mpn.google`). If set to `dry_run` or `production`, notifications will be sent to Google's servers. If set to `dry_run`, notifications will be accepted by Google's servers but not delivered to the user's device.

**Type:** string

**Default:** `"test"`
### [mpn.googleNotifierConfig.apps.myApp.triggerExpressions](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L3424)
     
Optional. List of trigger expressions that will be accepted. Each each item is a Java-compatible regular expression (see java.util.regex.Pattern): triggers requested via client APIs will be compared with each regular expression, and accepted only if there is at least one match. Remember that the MPN Module supports, as trigger, any Java boolean expression, including use of JDK classes and methods, with the addition of field references syntax (see the Client API in use for more information). Hence, this check is a safety measure required to avoid that clients can request triggers potentially dangerous for the Server, as each trigger may contain arbitrary Java code. If left empty or commented, no triggers will be accepted. Please note that using an "accept all" regular expression like `.*` is possible, but still leaves the Server exposed to the danger of maliciously crafted triggers. Anyway, the Metadata Adapter has a second chance to check for trigger allowance. The example shown below is for a typical notification on threshold, where a field is compared against a numeric constant. Note: submitted trigger expressions are compared with this list of regular expressions after their named-arguments have been converted to indexed-arguments. Always specify fields with the `$[digits]` format, not the `${name}` format.

**Type:** list

**Default:** `[]`
### [mpn.googleNotifierConfig.messagingPoolSize](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L3361)
     
Optional. Size of the notifier's `MPN XXX MESSAGING` internal thread pool, which is devoted to sending the notifications payload. Each app has a separate thread pool. On multiprocessor machines, allocating multiple threads for this task may be beneficial.

**Type:** int

**Default:** `the number of available total cores, as detected by the JVM`
### [mpn.googleNotifierConfig.minSendDelayMillis](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L3354)
     
Optional. Minimum delay between successive mobile push notifications for the same app/device pair. Each app/device pair is subject to constraints on the pace mobile push notifications may be sent to it. For this reason, a minimum delay is set and may be altered with this parameter. Lowering it too much, and subsequently sending notifications with a high frequency, may cause Google's Firebase Cloud Messaging service ("FCM") to close the connection and ban (temporarily or permanently) any successive notification. Mobile push notifications fired by a trigger are not subject to this limit and may be sent at higher pace.

**Type:** int

**Default:** `1000`
### [mpn.hibernateConfig](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L3015)
     
Mandatory. Hibernate configuration. The MPN module uses an Hibernate-mapped database to make the list of devices and subscriptions persistent and let different module instances communicate.

**Type:** object

**Default:**

```
{"connection":{"credentialsSecretRef":"hsql-factory-secret","dialect":"org.hibernate.dialect.HSQLDialect","jdbcDriverClass":"org.hsqldb.jdbcDriver","jdbcUrl":"jdbc:hsqldb:hsql://localhost:9001"},"optionalConfiguration":{"cache.provider_class":"org.hibernate.cache.internal.NoCacheProvider","current_session_context_class":"thread","hbm2ddl.auto":"update","hikari.connectionTimeout":"5000","show_sql":"false"}}
```
### [mpn.hibernateConfig.connection](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L3022)
     
Mandatory. The Hibernate JDBC properties. The provided values are used to show an example of connections settings for HSQL (suitable for testing). The HSQL jar must be included in the `lib/mp/hibernate` folder of the Docker image.

**Type:** object

**Default:**

```
{"credentialsSecretRef":"hsql-factory-secret","dialect":"org.hibernate.dialect.HSQLDialect","jdbcDriverClass":"org.hsqldb.jdbcDriver","jdbcUrl":"jdbc:hsqldb:hsql://localhost:9001"}
```
### [mpn.hibernateConfig.connection.credentialsSecretRef](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L3034)
     
Mandatory. The name of the Secret containing the credentials. The Secret must contain the keys `user` and `password`. The `hsql-factory-secret` Secret is provided out of the box and contains the default `SA` user with empty password.
Mandatory. The name of the Secret containing the credentials. The Secret must contain the keys `user` and `password`. The `hsql-factory-secret` Secret is provided out of the box and contains the default `SA` user with empty password.

**Type:** string

**Default:** `"hsql-factory-secret"`
### [mpn.hibernateConfig.connection.dialect](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L3037)
     
Optional. Full class name of the dialect to use.

**Type:** string

**Default:** `"org.hibernate.dialect.HSQLDialect"`
### [mpn.hibernateConfig.connection.jdbcDriverClass](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L3025)
     
Mandatory. JDBC driver class.

**Type:** string

**Default:** `"org.hsqldb.jdbcDriver"`
### [mpn.hibernateConfig.connection.jdbcUrl](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L3028)
     
Mandatory. JDBC URL.

**Type:** string

**Default:** `"jdbc:hsqldb:hsql://localhost:9001"`
### [mpn.hibernateConfig.optionalConfiguration](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L3052)
     
Optional. The Hibernate optional configuration properties. See https://docs.jboss.org/hibernate/orm/3.3/reference/en/html/session-configuration.html#configuration-optional.

**Type:** object

**Default:**

```
{"cache.provider_class":"org.hibernate.cache.internal.NoCacheProvider","current_session_context_class":"thread","hbm2ddl.auto":"update","hikari.connectionTimeout":"5000","show_sql":"false"}
```
### [mpn.hibernateConfig.optionalConfiguration."cache.provider_class"](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L3061)
     
Disable the second-level cache.

**Type:** string

**Default:** `"org.hibernate.cache.internal.NoCacheProvider"`
### [mpn.hibernateConfig.optionalConfiguration."hbm2ddl.auto"](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L3064)
     
Automatically create/update the database schema on startup.

**Type:** string

**Default:** `"update"`
### [mpn.hibernateConfig.optionalConfiguration."hikari.connectionTimeout"](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L3055)
     
HikariCP database connection pool configuration.

**Type:** string

**Default:** `"5000"`
### [mpn.hibernateConfig.optionalConfiguration.current_session_context_class](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L3058)
     
Enables Hibernate's automatic session context management.

**Type:** string

**Default:** `"thread"`
### [mpn.hibernateConfig.optionalConfiguration.show_sql](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L3067)
     
Debugging: echo all executed SQL to console.

**Type:** string

**Default:** `"false"`
### [mpn.internalDataAdapter](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L3010)
     
Optional. Specifies the name of the built-in data adapter that client SDKs may subscribe to in order to obtain the current status of MPN devices and subscriptions. This data adapter is automatically added to all configured Adapter Sets in an MPN-enabled Server.

**Type:** string

**Default:** `"MPN_INTERNAL_DATA_ADAPTER"`
### [mpn.moduleCheckPeriodMillis](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L3079)
     
Optional. Interval between health checks on the database. During this health check, a number of tasks are carried out: takeover of dead module instances, stop and restart of subscriptions updated by other module instances, and deletion of abandoned subscriptions.

**Type:** int

**Default:** `5000`
### [mpn.moduleTimeoutMillis](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L3089)
     
Optional. Timeout for a health check of other modules. If a module fails to do its health check for this period of time, other module instances may consider it dead and takeover its devices and subscriptions. Hence, it must be longer than `moduleCheckPeriodMillis` and it should be long enough to avoid false positives. In case a cluster is in place, the timeout should be longer than all values of `moduleCheckPeriodMillis` configured for the various instances in the cluster.

**Type:** int

**Default:** `30000`
### [mpn.mpnPumpPoolSize](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L3193)
     
Optional. Size of the `MPN PUMP` internal thread pool, which is devoted to integrating the update events pertaining to each MPN device and to creating the update commands that become push notifications, whenever needed. This task does not involve blocking operations; however, on multiprocessor machines, allocating multiple threads may be beneficial.

**Type:** int

**Default:** `the number of available total cores, as detected by the JVM`
### [mpn.mpnTimerPoolSize](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L3200)
     
Optional. Number of threads used to parallelize the implementation of the internal MPN timers. This task does not involve blocking operations, but its computation may be heavy under high update activity; hence, on multiprocessor machines, allocating multiple threads may be beneficial.

**Type:** int

**Default:** `1`
### [mpn.notifierPoolSize](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L3185)
     
Optional. Size of the notifiers' `MPN XXX NOTIFIER` internal thread pool, which is devoted to composing the notifications payload, sending them to the notification service and processing the response. This task does not involve blocking operations; however, on multiprocessor machines, allocating multiple threads task may be beneficial.

**Type:** int

**Default:** `the number of available total cores, as detected by the JVM`
### [mpn.reactionOnDatabaseFailure](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L3219)
     
Mandatory. Specifies what to do in case of database failure. A number of internal operations are bound to the success of a database update. In the (hopefully) rare event that the database becomes unavailable, the MPN module must know what to do: if it is better to abort the operation entirely (thus risking to lose the event) or better to continue anyway (thus risking to duplicate the event). A typical situation is the triggering of a subscription, e.g.: when the price of a stock raises above a threshold, the MPN module must both send the mobile push notification and mark the subscription as triggered on the database. If the database is not available, the MPN module may react by aborting the operation, i.e. no mobile push notification is sent, another one will only be sent if the price drops and then rises above the threshold again. Alternatively, it may react by continuing with the operation, i.e. the mobile push notification is sent anyway, but (since the database has not been updated) if the price drops and then rises again, it may be sent twice. Set to `abort_operation` to abort the ongoing operation. Set to `continue_operation` to continue the ongoing operation.

**Type:** string

**Default:** `"continue_operation"`
### [mpn.requestTimeoutMillis](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L3073)
     
Optional. Timeout for MPN request processing. As each MPN request interacts with the database, a timeout is applied so that a disconnected database will not result in a hang client. If a timeout occurs during a request processing, the client receives a specific error.

**Type:** int

**Default:** `15000`

## Web server settings
 
### [webServer](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L3434)
     
Mandatory. Internal Web Server configuration. Note that some of the included settings may also apply to the Monitoring Dashboard pages, which are supplied through the Internal Web Server. In particular, this holds for the `webServer.compressionThreshold` settings. Anyway, this does not hold for the `webServer.enabled` setting, as the Monitoring Dashboard accessibility is only configured through `management.dashboard`.

**Type:** object

**Default:**

```
{"compressionThreshold":8192,"enableSilverlightAccessPolicy":false,"enabled":false,"errorPageRef":null,"mimeTypesConfig":"./mime_types.properties","notFoundPage":null,"pagesVolume":{"name":null,"path":null},"persistencyMinutes":0,"silverlightAccessPolicyPath":null}
{"compressionThreshold":8192,"enableSilverlightAccessPolicy":false,"enabled":false,"errorPageRef":null,"mimeTypesConfig":"./mime_types.properties","notFoundPage":null,"pagesVolume":{"name":null,"path":null},"persistencyMinutes":0,"silverlightAccessPolicyPath":null}
```
### [webServer.compressionThreshold](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L3492)
     
Optional. Size of the resource contents below which compression is not applied, regardless of the `webServer.compression.default` setting, as we guess that no overall benefit would be reached.

**Type:** int

**Default:** `8192`
### [webServer.enableSilverlightAccessPolicy](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L3518)
     
Optional. Enables the processing of the `/clientaccesspolicy.xml` URL, required by the Silverlight runtime in order to allow pages from a different host to request data to Lightstreamer Broker host. This is left for legacy clients, as support for the Silverlight runtime was dismissed by all browsers several years ago. See http://msdn.microsoft.com/en-us/library/cc838250(VS.95).aspx#crossdomain_communication for details on the contents of the document to be returned. If set to `true`, the Server accepts requests for `/clientaccesspolicy.xml`; the file configured through the `webServer.silverlightAccessPolicyPath` setting is returned. Enabling Internal Web Server (through `webServer.enabled`) is not needed; note that if the Internal Web Server is enabled, the processing of the `/clientaccesspolicy.xml` URLis different than the processing of the other URLs. If set to `false`, no special processing for the `/clientaccesspolicy.xml` requests is performed. Note that if the Internal Web Server is enabled, then the processing of the `/clientaccesspolicy.xml` URL is performed as for any other URL (i.e. a file named `clientaccesspolicy.xml` is looked for in the directory configured as the root for URL path mapping). Note that `/crossdomain.xml` is also used by the Silverlight runtime when `/clientaccesspolicy.xml` is not provided. Note that when "/clientaccesspolicy.xml" is not provided, the Silverlight runtime also tries "/crossdomain.xml".

**Type:** bool

**Default:** `false`
### [webServer.enabled](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L3439)
     
Optional. Enables the Internal Web Server. If set to `true`, the Server accepts requests for file resources. If set to `false`, the Server ignores requests for file resources.

**Type:** bool

**Default:** `false`
### [webServer.errorPageRef](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L3449)
     
Optional. The ConfigMap name and key where an HTML page to be returned upon unexpected request URLs is stored. This applies to URLs in reserved ranges that have no meaning. If the Internal Web Server is not enabled (`webServer.enabled` set to `false`), this also applies to all non-reserved URLs; otherwise, nonexisting non-reserved URLs will get the HTTP 404 error as usual. The file content should be encoded with the iso-8859-1 charset. If not specified, the proper page is provided by the Server.

**Type:** object

**Default:** `nil`
### [webServer.mimeTypesConfig](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L3480)
     
Optional. Path of the MIME types configuration property file. The file path is relative to the conf directory.

**Type:** string

**Default:** `"./mime_types.properties"`
### [webServer.notFoundPage](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L3487)
     
Optional. Path of an HTML page to be returned as the body upon a "404 Not Found" answer caused by the request of a nonexistent URL. The file content should be encoded with the iso-8859-1 charset. The file path is relative to the conf directory.

**Type:** string

**Default:** `the proper page is provided by the Server`
### [webServer.pagesVolume](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L3462)
     
Optional. The reference to a volume where the static page files are stored. If set, the volume is mounted into the container and used as the root directory for URL path mapping by the internal web server. Note that the `/lightstreamer` URL path (as any alternative paths defined through `pushSession.serviceUrlPrefix`) is reserved, as well as the base URL path of the Monitoring Dashboard (see `management.dashboard.urlPath`); hence, subdirectories of the pages directory with conflicting names would be ignored. The volume must be defined in `deployment.extraVolumes`.

**Type:** object

**Default:** `{"name":null,"path":null}`
### [webServer.pagesVolume.name](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L3466)
     
Mandatory. The name of the volume, as defined in `deployment.extraVolumes`.

**Type:** string

**Default:** `nil`
### [webServer.pagesVolume.path](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L3470)
     
Optional. The path within the volume to the directory containing the page files.

**Type:** string

**Default:** `nil`
### [webServer.persistencyMinutes](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L3476)
     
Optional. Caching time, in minutes, to be allowed to the browser (through the `expires` HTTP header) for all the resources supplied by the Internal Web Server. A zero value disables caching by the browser.

**Type:** int

**Default:** `0`
### [webServer.silverlightAccessPolicyPath](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L3526)
     
Mandatory if `webServer.enableSilverlightAccessPolicy` is set to `true`. Path of the file to be returned upon requests for the `/clientaccesspolicy.xml` URL. It is ignored when `web.enableSilverlightAccessPolicy` is false. The file content should be encoded with the iso-8859-1 charset. The file path is relative to the conf directory.

**Type:** string

**Default:** `nil`

## Cluster settings
 
### [cluster](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L3529)
     
Optional. Clustering configuration.

**Type:** object

**Default:**

```
{"controlLinkAddress":null,"controlLinkMachineName":null,"maxSessionDurationMinutes":null}
```
### [cluster.controlLinkAddress](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L3550)
     
Optional. Host address to be used for control/poll/rebind connections. A numeric IP address can be specified as well. The use of non standard, unicode names may not be supported yet by some Client SDKs. This setting can be used in case a cluster of Server instances is in place, to ensure that all client requests pertaining to the same session are issued against the same Server instance. If the Load Balancer can ensure that all requests coming from the same client are always routed to the same Server instance, then this setting is not needed. See the Clustering.pdf document for more details. Note: When this setting is used, clients based on any Unified Client SDK that supports the optional `setEarlyWSOpenEnabled` method in the `ConnectionOptions` class should invoke this method with false, to improve startup performances. In case a request comes from a web client and `cluster.controlLinkMachineName` is also specified, the latter setting may be applied instead; see the comment for `cluster.controlLinkMachineName` for details. Support for clustering is an optional feature, available depending on Edition and License Type. When not available, this setting is ignored.

**Type:** string

**Default:** `nil`
### [cluster.controlLinkMachineName](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L3579)
     
Optional. Host name to be used, in addition to the domain name specified on the front-end pages, for control/poll/rebind connections coming from web clients. This only regards clients based on old versions of the Web (Unified API) Client SDK (earlier than 8.0.0). The use of non standard, unicode names may not be supported by old versions of the Web Client SDK. This setting will override the `cluster.controlLinkAddress` setting when the request comes from such Web Client SDKs and the access to Server data pages requires that the latter share a common subdomain with application pages. This was one of the ways used by these SDKs to request streaming data; see the Client Guide in the Web (Unified API) Client SDK for these versions for details on the cases in which this setting will be preferred; note that, in this regard, the behavior will be slightly different when the older HTML Client Library is in use, so as to ensure backward compatibility. This option is useful if the subdomain-name part of the hostname is subject to changes or if the same machine needs to be addressed through multiple subdomain names (e.g. for multihosting purpose). The configured name should contain all the portions of the address except for the subdomain name. For example, assuming the `mycompany.com` subdomain is declared in the front-end pages: - If the full address is `push1.mycompany.com`, the name should be   `push`. - If the full address is `push.int2.cnt3.mycompany.com`, the name   should be `push.int2.cnt3`. Refer to `cluster.controlLinkAddress` for other remarks. Support for clustering is an optional feature, available depending on Edition and License Type. When not available, this setting is ignored.

**Type:** string

**Default:** `nil`
### [cluster.maxSessionDurationMinutes](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L3589)
     
Optional. If set and positive, defines a maximum duration to be enforced on each session. If the limit expires, the session is closed and the client can only establish a new session. This is useful when a cluster of Server instances is in place, as it leaves the Load Balancer the opportunity to migrate the new session to a different instance. See the Clustering document for details on this mechanism and on how rebalancing can be pursued.

**Type:** int

**Default:** `unlimited maximum session duration`

## Load settings
 
### [load](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L3592)
     
Mandatory. Load configuration.
Mandatory. Load configuration.

**Type:** object

**Default:**

```
{"acceptPoolMaxQueue":-1,"acceptPoolMaxSize":null,"eventsPoolSize":null,"forceEarlyConversions":true,"handshakePoolMaxQueue":100,"handshakePoolSize":null,"httpsAuthPoolMaxFree":null,"httpsAuthPoolMaxQueue":100,"httpsAuthPoolMaxSize":null,"maxCommonNioBufferAllocation":200000000,"maxCommonPumpBufferAllocation":200000000,"maxMpnDevices":null,"maxSessions":null,"prestartedMaxQueue":-1,"pumpPoolMaxQueue":-1,"pumpPoolSize":null,"selectorMaxLoad":0,"selectorPoolSize":null,"serverPoolMaxFree":10,"serverPoolMaxQueue":100,"serverPoolMaxSize":1000,"snapshotPoolSize":null,"timerPoolSize":1}
{"acceptPoolMaxQueue":-1,"acceptPoolMaxSize":null,"eventsPoolSize":null,"forceEarlyConversions":true,"handshakePoolMaxQueue":100,"handshakePoolSize":null,"httpsAuthPoolMaxFree":null,"httpsAuthPoolMaxQueue":100,"httpsAuthPoolMaxSize":null,"maxCommonNioBufferAllocation":200000000,"maxCommonPumpBufferAllocation":200000000,"maxMpnDevices":null,"maxSessions":null,"prestartedMaxQueue":-1,"pumpPoolMaxQueue":-1,"pumpPoolSize":null,"selectorMaxLoad":0,"selectorPoolSize":null,"serverPoolMaxFree":10,"serverPoolMaxQueue":100,"serverPoolMaxSize":1000,"snapshotPoolSize":null,"timerPoolSize":1}
```
### [load.acceptPoolMaxQueue](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L3769)
     
Optional. Maximum number of tasks allowed to be queued to enter the `ACCEPT` thread pool before undertaking backpressure actions. The setting only affects the listening sockets with `servers.{}.portType` configured as `CREATE_ONLY`, or as `GENERAL_PURPOSE` but with `servers.{}.enableWsfOnlyPolicy` set to `true`. As long as the number is exceeded, the accept loops of these sockets will be kept waiting. By suspending the accept loop, some SYN packets from the clients may be discarded; the effect may vary depending on the backlog settings. Note that, in the absence of sockets configured as specified above, no backpressure action will take place. A long queue on the `ACCEPT` pool may be the consequence of a CPU shortage during (or caused by) a high client connection activity. A negative value disables the check.

**Type:** int

**Default:** `-1`
### [load.acceptPoolMaxSize](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L3754)
     
Optional. Maximum number of threads allowed for the `ACCEPT` internal pool, which is devoted to the parsing of the client requests. This task does not involve blocking operations; however, on multiprocessor machines, allocating multiple threads may be beneficial. Only in corner cases, it is possible that some operations turn out to be blocking; in particular: - `getHostName`, only if banned hostnames are configured. - Socket close, only if banned hostnames are configured. - Service of requests on a "priority port", only available for internal use. Settings to `0` allows a potentially unlimited number of threads.

**Type:** int

**Default:** `the number of available total cores, as detected by the JVM`
### [load.eventsPoolSize](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L3663)
     
Optional. Size of the `EVENTS` internal thread pool, which is devoted to dispatching the update events received from a Data Adapter to the proper client sessions, according with each session subscriptions. This task does not involve blocking operations; however, on multiprocessor machines, allocating multiple threads may be beneficial.

**Type:** int

**Default:** `the number of available total cores, as detected by the JVM`
### [load.forceEarlyConversions](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L3882)
     
Optional. Policy to be adopted in order to manage the extraction of the field values from the item events and their conversion to If set to `true`, causes field conversion to be performed before the events are dispatched to the various sessions; this may lead to some wasted conversions, in case an event is filtered out later by all interested clients or in case a field is not subscribed to by any client. Note that events which don't provide an iterator (see the Data Adapter interface documentation) cannot be managed in this way. If set to `false`, causes field conversion to be performed only as soon as it is needed; in this case, as the same event object may be shared by many sessions, some synchronization logic is needed and this may lead to poor scaling in case many clients subscribe to the same item.

**Type:** bool

**Default:** `true`
### [load.handshakePoolMaxQueue](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L3812)
     
Optional. Maximum number of tasks allowed to be queued to enter the `TLS-SSL HANDSHAKE` thread pool before undertaking backpressure actions. The setting only regards the listening sockets specified through the `servers.{}` configuration (with `enableHttps` set to `true`) that are not configured to request the client certificate. More precisely: - If there are https sockets with `servers.{}.portType` configured as   `CREATE_ONLY`, or as `GENERAL_PURPOSE` but with   `servers.{}.enableWsfOnlyPolicy` set to `true`", then, as long as the   number is exceeded, the accept loops of these sockets will be kept   waiting.   By suspending the accept loop, some SYN packets from the clients may be   discarded; the effect may vary depending on the backlog settings. - Otherwise, if there are only https sockets configured as CONTROL_ONLY,   then, as long as the number is exceeded, the accept loops of these sockets   will be kept waiting instead.    Additionally, the same restrictive actions associated to the   `load.prestartedMaxQueue` check will be performed (regardless that   `load.prestartedMaxQueue` itself is set). Note that the latter action may    affect both http and https sockets. - Otherwise, if there are https sockets configured as the default   `GENERAL_PURPOSE` and possibly others configured as `CONTROL_ONLY`,   then only the same restrictive actions associated to the   `load.prestartedMaxQueue` check (as explained above) will be performed. Note that, in the absence of sockets configured as specified above, no backpressure action will take place. A negative value disables the check.

**Type:** int

**Default:** `100`
### [load.handshakePoolSize](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L3782)
     
Optional. Size of the `TLS-SSL HANDSHAKE` internal pool, which is devoted to the management of operations needed to accomplish TLS/SSL handshakes on the listening sockets specified through the `servers.{}` configuration with `enableHttps` set to `true`. In particular, this pool is only used when the socket is not configured to request the client certificate (see `servers.{}.sslConfig.enableClientAuth` and `servers.{}.security.enableMandatoryClientAuth`); in this case, the tasks are not expected to be blocking. Note that the operation may be CPU-intensive; hence, it is advisable to set a value smaller than the number of available cores.

**Type:** int

**Default:** `half the number of total cores, as detected by the JVM`
### [load.httpsAuthPoolMaxFree](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L3825)
     
Optional. Maximum number of idle threads allowed for the `TLS-SSL AUTHENTICATION` internal pool. It behaves in the same way as the `load.serverPoolMaxFree` setting.

**Type:** int

**Default:** `the same as configured for the SERVER thread pool`
### [load.httpsAuthPoolMaxQueue](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L3836)
     
Optional. Maximum number of tasks allowed to be queued to enter the `TLS-SSL AUTHENTICATION` thread pool before undertaking backpressure actions. The effect is similar to the more common `load.handShakePoolMaxQueue`, with the difference that it regards listening sockets specified through `server.httpsServer` that are configured to request the client certificate (see `servers.{}.sslConfig.enableClientAuth` and `servers.{}.sslConfig.enableMandatoryClientAuth`). A negative value disables the check.

**Type:** int

**Default:** `100`
### [load.httpsAuthPoolMaxSize](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L3819)
     
Optional. Size of the `TLS-SSL AUTHENTICATION` internal pool, which is used instead of the `TLS-SSL HANDSHAKE` pool for listening sockets that are configured to request the client certificate. This kind of task may exhibit a blocking behavior in some cases.

**Type:** int

**Default:** `the same as configured for the SERVER thread pool`
### [load.maxCommonNioBufferAllocation](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L3623)
     
Optional. Limit to the overall size, in bytes, of the buffers devoted to I/O operations that can be kept allocated for reuse. If `0`, removes any limit to the allocation (which should remain limited, based on the maximum concurrent buffer needs). If `-1`, disables buffer reuse at all and causes all allocated buffers to be released immediately.

**Type:** int

**Default:** `200000000`
### [load.maxCommonPumpBufferAllocation](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L3631)
     
Optional. Number of distinct NIO selectors (each one with its own thread) that will share the same operation. Different pools will be prepared for different I/O operations and server sockets, which may give rise to a significant overall number of selectors. Further selectors may be created because of the `load.selectorMaxLoad` setting.

**Type:** int

**Default:** `200000000`
### [load.maxMpnDevices](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L3615)
     
Optional. Maximum number of concurrent MPN devices sessions allowed. Only used if the MPN Module is enabled through `mpn.enabled`. Once this limit is reached, requests to active mobile push notifications will be denied. The limit can be set as a simple, heuristic protection from Server overload from MPN subscriptions. If set to an empty, `null`, `0`, or negative value, it means unlimited.

**Type:** int

**Default:** `unlimited number of concurrent MPN devices sessions`
### [load.maxSessions](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L3604)
     
Optional. Maximum number of concurrent client sessions allowed. New session requests will be refused if this limit is currently exceeded will be refused; on the other hand, operation on sessions already established is not limited in any way. Note that closing and reopening a session on a client when this limit is currently met may cause the new session request to be refused. The limit can be set as a simple, heuristic protection from Server overload. If set to an empty, `null`, `0`, or negative value, it means unlimited.

**Type:** int

**Default:** `unlimited number of concurrent client sessions`
### [load.prestartedMaxQueue](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L3868)
     
Optional. Maximum number of sessions that can be left in "prestarted" state, that is, waiting for the first bind or control operation, before undertaking backpressure actions. In particular, as long as the number is exceeded, the creation of new sessions will be refused and made to fail, but for creations of the "websocket-first" type (the ones performed by Client SDKs of the UCM family, available since 2023), for which the completion of prestarted sessions is very light. Additionally, the same restrictive action on the accept loops associated to the `load.acceptPoolMaxQueue` check will be performed (regardless that `load.acceptPoolMaxQueue` itself is set), but excluding ports with `servers.{}.enableWsfOnlyPolicy` set to `true`. The setting is meant to be used in configurations which define a `CREATE_ONLY` port in http and a `CONTROL_ONLY` port in https, to serve clients that don't perform websocket-first creations. In particular, the same restrictive actions associated with the `load.serverPoolMaxQueue` check will be performed (regardless that `load.serverPoolMaxQueue` itself is set). The setting is meant to be used in configurations which define a `CREATE_ONLY` port in http and a `CONTROL_ONLY` port in https. In these cases, and when a massive client reconnection is occurring, the number of pending bind operations can grow so much that the needed TLS handshakes can take arbitrarily long and cause the clients to time-out and restart session establishment from scratch. However, consider that the presence of many clients that don't perform their bind in due time could keep other clients blocked. Note that, if defined, the setting will also inhibit `load.handshakePoolMaxQueue` and `load.httpsAuthPoolMaxQueue` from affecting the accept loop of `CONTROL_ONLY` ports in https. A negative value disables the check.

**Type:** int

**Default:** `-1`
### [load.pumpPoolMaxQueue](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L3689)
     
Optional. Maximum number of tasks allowed to be queued to enter the `PUMP` thread pool before undertaking backpressure actions. In particular, the same restrictive actions associated with the `load.serverPoolMaxQueue` check will be performed (regardless that `load.serverPoolMaxQueue` itself is set). A steadily long queue on the `PUMP` pool may indicate CPU shortage due to a huge streaming activity. A negative value disables the check.

**Type:** int

**Default:** `-1`
### [load.pumpPoolSize](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L3679)
     
Optional. Size of the `PUMP` internal thread pool, which is devoted to integrating the update events pertaining to each session and to creating the update commands for the client, whenever needed. This task does not involve blocking operations; however, on multiprocessor machines, allocating multiple threads may be beneficial.

**Type:** int

**Default:** `the number of available total cores, as detected by the JVM`
### [load.selectorMaxLoad](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L3648)
     
Optional. Maximum number of keys allowed for a single NIO selector. If more keys have to be processed, new temporary selectors will be created. If the value is `0`, then no limitations are applied and extra selectors will never be created. The base number of selectors is determined by the `load.selectorPoolSize` setting.

**Type:** int

**Default:** `0`
### [load.selectorPoolSize](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L3640)
     
Optional. Number of distinct NIO selectors (each one with its own thread) that will share the same operation. Different pools will be prepared for different I/O operations and server sockets, which may give rise to a significant overall number of selectors. Further selectors may be created because of the `load.selectorMaxLoad` setting.

**Type:** int

**Default:** `the number of available total cores, as detected by the JVM`
### [load.serverPoolMaxFree](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L3724)
     
Optional but mandatory if `load.serverPoolMaxSize` is set to `0`. Maximum number of idle threads allowed for the `SERVER` internal pool, which is devoted to the management of the client requests. Put in a different way, it is the minimum number of threads that can be present in the pool. To accomplish this setting, at pool initialization, suitable idle threads are created; then, each time a thread becomes idle, it is discarded only if enough threads are already in the pool. It must not be greater than `load.serverPoolMaxSize` (unless the latter is set to `0`, i.e. `unlimited`); however, it may be lower, in case `load.serverPoolMaxSize` is kept high in order to face request bursts; a zero value means no idle threads allowed in the pool, though this is not recommended for performance reasons.
Optional but mandatory if `load.serverPoolMaxSize` is set to `0`. Maximum number of idle threads allowed for the `SERVER` internal pool, which is devoted to the management of the client requests. Put in a different way, it is the minimum number of threads that can be present in the pool. To accomplish this setting, at pool initialization, suitable idle threads are created; then, each time a thread becomes idle, it is discarded only if enough threads are already in the pool. It must not be greater than `load.serverPoolMaxSize` (unless the latter is set to `0`, i.e. `unlimited`); however, it may be lower, in case `load.serverPoolMaxSize` is kept high in order to face request bursts; a zero value means no idle threads allowed in the pool, though this is not recommended for performance reasons.

**Type:** int

**Default:** `10`
### [load.serverPoolMaxQueue](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L3741)
     
Optional. Maximum number of tasks allowed to be queued to enter the `SERVER` thread pool before undertaking backpressure actions. In particular, as long as the number is exceeded, the creation of new sessions will be refused and made to fail; additionally, the same restrictive action on the accept loops associated with the `load.acceptPoolMaxQueue` check will be performed (regardless that `load.acceptPoolMaxQueue` itself is set). In case some dedicated pool is defined in `adapters` to override the SERVER pool for specific tasks, its queue is still considered and it is added to the SERVER pool queue length for the sake of this check, unless a `maxQueue` check has been defined for that pool as well. On the other hand, if the `MPN DEVICE HANDLER` pool is defined in `mpn` it also overrides the `SERVER` or dedicated pools, but its queue is not included in the check. Setting this to a negative value disables the check.

**Type:** int

**Default:** `100`
### [load.serverPoolMaxSize](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L3710)
     
Optional. Maximum number of threads allowed for the `SERVER` internal pool, which is devoted to the management of the client requests. This kind of tasks may involve blocking operations: - `getHostName`. - Socket close. - Calls to a Metadata Adapter that may need to access to some external   resource (for instance, methods devoted to user request authorization,   whereas authentication and message-processing methods already feature an   asynchronous interface). - Calls to a Data Adapter that may need to access to some external resource   (i.e. subscribe and unsubscribe, though it should always be possible to   implement such calls asynchronously). - File access by the Internal Web Server, though it should be used only in   demo and test scenarios. Note that specific thread pools can optionally be defined in order to handle some of the tasks that, by default, are handled by the `SERVER` thread pool. They are defined in `adapters.xml`; see the templates provided in the distribution package for details. A zero value means a potentially unlimited number of threads.

**Type:** int

**Default:** `1000`
### [load.snapshotPoolSize](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L3671)
     
Optional. Size of the `SNAPSHOT` internal thread pool, which is devoted to dispatching the snapshot events upon new subscriptions from client sessions. This task does not involve blocking operations; however, on multiprocessor machines, allocating multiple threads may be beneficial.

**Type:** int

**Default:** `min(10, the number of total cores as detected by the JVM)`
### [load.timerPoolSize](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L3655)
     
Optional. Number of threads used to parallelize the implementation of the internal timers. This task does not involve blocking operations, but its computation may be heavy under high update activity; hence, on multiprocessor machines, allocating multiple threads may be beneficial.

**Type:** int

**Default:** `1`

## Shared dir settings
 
### [sharedDir](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L3889)
     
Optional. Provisioning of the shared directory, which contains Java classes and JAR files shared by all Adapter Sets through the Global ClassLoader. Classes and JAR files must be placed under the `classes` and `lib` subdirectories, respectively. Either specify one of `fromPathInImage` or `fromVolume`.

**Type:** object

**Default:**

```
{"fromPathInImage":null,"fromVolume":{"name":null,"path":null}}
```
### [sharedDir.fromPathInImage](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L3893)
     
Optional. The path to the shared directory already present in the container image, e.g.: `/lightstreamer/shared`.

**Type:** string

**Default:** `nil`
### [sharedDir.fromVolume](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L3897)
     
Optional. The reference to a volume where the shared resources are stored. The volume must be defined in `deployment.extraVolumes`.

**Type:** object

**Default:** `{"name":null,"path":null}`
### [sharedDir.fromVolume.name](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L3901)
     
Mandatory. The name of the volume, as defined in `deployment.extraVolumes`.

**Type:** string

**Default:** `nil`
### [sharedDir.fromVolume.path](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L3905)
     
Optional. The path within the volume to the directory containing the `lib` and `classes` subdirectories.

**Type:** string

**Default:** `nil`

## Adapters settings
 
### [adapters](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L3910)
     
Optional. Map of Adapter Set configurations. Every entry in the map defines a specific configuration of an Adapter Set pluggable into the Lightstreamer Broker.

**Type:** object

**Default:**

```
{"myAdapterSet":{"adapterSetPool":{"maxFree":null,"maxSize":null},"dataProviders":{"myDataProvider":{"enabled":false,"inProcessDataAdapter":{"adapterClass":null,"classLoader":"common","configMapRef":null,"dataAdapterPool":{"maxFree":null,"maxSize":null},"exitOnFailure":null,"initParams":null,"installDir":null},"name":"DEFAULT","proxyDataAdapter":{"authentication":{"credentialSecrets":[],"enabled":false},"connectionRecoveryTimeoutMillis":-1,"connectionRetryMillis":10000,"dataAdapterPool":{"maxFree":null,"maxSize":null},"enableRobustAdapter":false,"eventsRecovery":"use_snapshot","firstConnectionTimeoutMillis":0,"interface":null,"keepaliveHintMillis":null,"keepaliveTimeoutMillis":-1,"remoteAddressWhitelist":"","remoteHost":null,"remoteParamsConfig":{"initParams":null,"prefix":null},"requestReplyPort":6661,"sslConfig":{"allowCipherSuites":[],"allowProtocols":[],"enableHostnameVerification":true,"enableMandatoryClientAuth":null,"enabled":false,"enforceServerCipherSuitePreference":null,"keystoreRef":null,"removeCipherSuites":[],"removeProtocols":[],"truststoreRef":null},"statusItem":null,"timeoutMillis":10000}}},"enableMetadataInitializedFirst":true,"enabled":false,"id":null,"metadataProvider":{"inProcessMetadataAdapter":{"adapterClass":null,"authenticationPool":{"maxFree":1,"maxPendingRequests":0,"maxQueue":null,"maxSize":1,"taskTimeoutMillis":0},"classLoader":"common","configMapRef":null,"enableSupportForLiteralBasedSubscriptions":true,"enableSupportForTLCP26Subscription":true,"enableTableNotificationsSequentialization":false,"exitOnFailure":null,"initParams":null,"installDir":null,"messagesPool":{"maxFree":1,"maxPendingRequests":0,"maxQueue":null,"maxSize":1,"taskTimeoutMillis":0},"mpnPool":{"maxFree":null,"maxSize":null}},"proxyMetadataAdapter":{"authentication":{"credentialSecrets":[],"enabled":false},"authenticationPool":{"maxFree":1,"maxPendingRemoteRequests":0,"maxQueue":null,"maxSize":1},"closeNotificationsRecovery":"pessimistic","connectionRecoveryTimeoutMillis":-1,"connectionRetryMillis":10000,"enableClearingOnNewRemote":false,"enableClearingOnSessionClose":true,"enableRobustAdapter":false,"enableSupportForTLCP26Subscription":true,"enableTableNotificationsSequentialization":false,"firstConnectionTimeoutMillis":-1,"interface":null,"keepaliveHintMillis":null,"keepaliveTimeoutMillis":-1,"messagesPool":{"maxFree":1,"maxPendingRemoteRequests":0,"maxQueue":null,"maxSize":1},"mpnPool":{"maxFree":null,"maxSize":null},"notifyUserDisconnectionCode":null,"notifyUserDisconnectionMsg":null,"notifyUserOnDisconnection":null,"remoteAddressWhitelist":"","remoteHost":null,"remoteParamsConfig":{"initParams":null,"prefix":null},"requestReplyPort":6663,"sslConfig":{"allowCipherSuites":[],"allowProtocols":[],"enableHostnameVerification":true,"enableMandatoryClientAuth":false,"enabled":false,"enforceServerCipherSuitePreference":null,"keystoreRef":null,"removeCipherSuites":[],"removeProtocols":[],"truststoreRef":null},"timeoutMillis":10000,"userDataTimeoutMillis":10000}},"provisioning":{"fromPathInImage":null,"fromVolume":{"name":null,"path":null}}},"welcomeAdapterSet":{"dataProviders":{"chat":{"enabled":true,"inProcessDataAdapter":{"adapterClass":"com.lightstreamer.examples.chat_demo.adapters.ChatDataAdapter","installDir":"chat"},"name":"CHAT"},"roomBall":{"enabled":true,"inProcessDataAdapter":{"adapterClass":"com.lightstreamer.examples.roomball_demo.adapters.RoomBallAdapter","initParams":{"frameRate":10,"stepsPerFrame":4},"installDir":"roomball"},"name":"ROOMBALL"},"stocks":{"enabled":true,"inProcessDataAdapter":{"adapterClass":"com.lightstreamer.examples.stocklist_demo.adapters.StockQuotesDataAdapter","installDir":"stocklist"},"name":"STOCKS"},"telemetry":{"enabled":true,"inProcessDataAdapter":{"adapterClass":"com.lightstreamer.examples.race_telemetry_demo.adapters.DataProviderImpl","installDir":"telemetry"},"name":"TELEMETRY"}},"enabled":false,"id":"WELCOME","metadataProvider":{"inProcessMetadataAdapter":{"adapterClass":"com.lightstreamer.welcome.adapters.metadata.MixedMetadataAdapter","initParams":{"distinct_snapshot_length":30,"item_family_3":"chat_room","item_family_4":"item.*","item_family_5":"L_driver_1","item_family_6":"P_driver_1","item_family_7":"Players_list*","max_players":100,"modes_for_item_family_3":"DISTINCT","modes_for_item_family_4":"MERGE","modes_for_item_family_5":"DISTINCT","modes_for_item_family_6":"MERGE","modes_for_item_family_7":"COMMAND","word_size_x":478,"word_size_y":200},"installDir":"metadata"}},"provisioning":{"fromPathInImage":"/lightstreamer/adapters/welcome_res"}}}
```
### [adapters.myAdapterSet](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L3913)
     
Optional. An Adapter Set configuration.

**Type:** object

**Default:**

```
{"adapterSetPool":{"maxFree":null,"maxSize":null},"dataProviders":{"myDataProvider":{"enabled":false,"inProcessDataAdapter":{"adapterClass":null,"classLoader":"common","configMapRef":null,"dataAdapterPool":{"maxFree":null,"maxSize":null},"exitOnFailure":null,"initParams":null,"installDir":null},"name":"DEFAULT","proxyDataAdapter":{"authentication":{"credentialSecrets":[],"enabled":false},"connectionRecoveryTimeoutMillis":-1,"connectionRetryMillis":10000,"dataAdapterPool":{"maxFree":null,"maxSize":null},"enableRobustAdapter":false,"eventsRecovery":"use_snapshot","firstConnectionTimeoutMillis":0,"interface":null,"keepaliveHintMillis":null,"keepaliveTimeoutMillis":-1,"remoteAddressWhitelist":"","remoteHost":null,"remoteParamsConfig":{"initParams":null,"prefix":null},"requestReplyPort":6661,"sslConfig":{"allowCipherSuites":[],"allowProtocols":[],"enableHostnameVerification":true,"enableMandatoryClientAuth":null,"enabled":false,"enforceServerCipherSuitePreference":null,"keystoreRef":null,"removeCipherSuites":[],"removeProtocols":[],"truststoreRef":null},"statusItem":null,"timeoutMillis":10000}}},"enableMetadataInitializedFirst":true,"enabled":false,"id":null,"metadataProvider":{"inProcessMetadataAdapter":{"adapterClass":null,"authenticationPool":{"maxFree":1,"maxPendingRequests":0,"maxQueue":null,"maxSize":1,"taskTimeoutMillis":0},"classLoader":"common","configMapRef":null,"enableSupportForLiteralBasedSubscriptions":true,"enableSupportForTLCP26Subscription":true,"enableTableNotificationsSequentialization":false,"exitOnFailure":null,"initParams":null,"installDir":null,"messagesPool":{"maxFree":1,"maxPendingRequests":0,"maxQueue":null,"maxSize":1,"taskTimeoutMillis":0},"mpnPool":{"maxFree":null,"maxSize":null}},"proxyMetadataAdapter":{"authentication":{"credentialSecrets":[],"enabled":false},"authenticationPool":{"maxFree":1,"maxPendingRemoteRequests":0,"maxQueue":null,"maxSize":1},"closeNotificationsRecovery":"pessimistic","connectionRecoveryTimeoutMillis":-1,"connectionRetryMillis":10000,"enableClearingOnNewRemote":false,"enableClearingOnSessionClose":true,"enableRobustAdapter":false,"enableSupportForTLCP26Subscription":true,"enableTableNotificationsSequentialization":false,"firstConnectionTimeoutMillis":-1,"interface":null,"keepaliveHintMillis":null,"keepaliveTimeoutMillis":-1,"messagesPool":{"maxFree":1,"maxPendingRemoteRequests":0,"maxQueue":null,"maxSize":1},"mpnPool":{"maxFree":null,"maxSize":null},"notifyUserDisconnectionCode":null,"notifyUserDisconnectionMsg":null,"notifyUserOnDisconnection":null,"remoteAddressWhitelist":"","remoteHost":null,"remoteParamsConfig":{"initParams":null,"prefix":null},"requestReplyPort":6663,"sslConfig":{"allowCipherSuites":[],"allowProtocols":[],"enableHostnameVerification":true,"enableMandatoryClientAuth":false,"enabled":false,"enforceServerCipherSuitePreference":null,"keystoreRef":null,"removeCipherSuites":[],"removeProtocols":[],"truststoreRef":null},"timeoutMillis":10000,"userDataTimeoutMillis":10000}},"provisioning":{"fromPathInImage":null,"fromVolume":{"name":null,"path":null}}}
```
### [adapters.myAdapterSet.adapterSetPool](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L3969)
     
Optional. Requests the creation of a specific `SET` thread pool, devoted to the management of all the client requests pertaining to sessions based on this Adapter Set. Only requests related to the special Data Adapter used to supply the state of the MPN Module (if enabled) are not included and fall into the global `SERVER` pool. However, for some invocations, an optional, more specific, subpool, as shown below, can be defined to handle them. In particular, the AUTHENTICATION and MSG pools are always created, even if not defined, hence they don't contribute to this pool.  If undefined, these requests are managed by the global `SERVER` thread pool. If defined, the `maxSize` and `maxFree` settings are mandatory, with meaning similar to that of the global `load.serverPoolMaxSize` and `load.serverPoolMaxFree` settings. Note that `maxSize` also indicates the maximum number of pending requests to the Remote Adapters in case Proxy Adapters are defined. Using a specific thread pool is advisable if the implementation of any of the Adapter methods introduces delays and more specific thread pools are not being used.

**Type:** object

**Default:** `{}`
### [adapters.myAdapterSet.adapterSetPool.maxFree](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L3977)
     
Mandatory. Maximum number of idle threads allowed for the `SET` thread pool.

**Type:** int

**Default:** `nil`
### [adapters.myAdapterSet.adapterSetPool.maxSize](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L3973)
     
Mandatory. Maximum number of threads allowed for the `SET` thread pool.

**Type:** int

**Default:** `nil`
### [adapters.myAdapterSet.dataProviders](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L4784)
     
Mandatory. List of data provider configurations.

**Type:** object

**Default:**

```
{"myDataProvider":{"enabled":false,"inProcessDataAdapter":{"adapterClass":null,"classLoader":"common","configMapRef":null,"dataAdapterPool":{"maxFree":null,"maxSize":null},"exitOnFailure":null,"initParams":null,"installDir":null},"name":"DEFAULT","proxyDataAdapter":{"authentication":{"credentialSecrets":[],"enabled":false},"connectionRecoveryTimeoutMillis":-1,"connectionRetryMillis":10000,"dataAdapterPool":{"maxFree":null,"maxSize":null},"enableRobustAdapter":false,"eventsRecovery":"use_snapshot","firstConnectionTimeoutMillis":0,"interface":null,"keepaliveHintMillis":null,"keepaliveTimeoutMillis":-1,"remoteAddressWhitelist":"","remoteHost":null,"remoteParamsConfig":{"initParams":null,"prefix":null},"requestReplyPort":6661,"sslConfig":{"allowCipherSuites":[],"allowProtocols":[],"enableHostnameVerification":true,"enableMandatoryClientAuth":null,"enabled":false,"enforceServerCipherSuitePreference":null,"keystoreRef":null,"removeCipherSuites":[],"removeProtocols":[],"truststoreRef":null},"statusItem":null,"timeoutMillis":10000}}}
```
### [adapters.myAdapterSet.dataProviders.myDataProvider](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L4787)
     
At least one must be provided. Data Adapter configuration.

**Type:** object

**Default:**

```
{"enabled":false,"inProcessDataAdapter":{"adapterClass":null,"classLoader":"common","configMapRef":null,"dataAdapterPool":{"maxFree":null,"maxSize":null},"exitOnFailure":null,"initParams":null,"installDir":null},"name":"DEFAULT","proxyDataAdapter":{"authentication":{"credentialSecrets":[],"enabled":false},"connectionRecoveryTimeoutMillis":-1,"connectionRetryMillis":10000,"dataAdapterPool":{"maxFree":null,"maxSize":null},"enableRobustAdapter":false,"eventsRecovery":"use_snapshot","firstConnectionTimeoutMillis":0,"interface":null,"keepaliveHintMillis":null,"keepaliveTimeoutMillis":-1,"remoteAddressWhitelist":"","remoteHost":null,"remoteParamsConfig":{"initParams":null,"prefix":null},"requestReplyPort":6661,"sslConfig":{"allowCipherSuites":[],"allowProtocols":[],"enableHostnameVerification":true,"enableMandatoryClientAuth":null,"enabled":false,"enforceServerCipherSuitePreference":null,"keystoreRef":null,"removeCipherSuites":[],"removeProtocols":[],"truststoreRef":null},"statusItem":null,"timeoutMillis":10000}}
```
### [adapters.myAdapterSet.dataProviders.myDataProvider.enabled](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L4790)
     
Optional. Enables this Data Provider configuration.

**Type:** bool

**Default:** `false`
### [adapters.myAdapterSet.dataProviders.myDataProvider.inProcessDataAdapter](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L4803)
     
One of this or `proxyDataAdapter` must be provided. Configuration of an in-process Data Adapter. If both `inProcessDataAdapter` and `proxyDataAdapter` are provided, this setting takes precedence.

**Type:** object

**Default:**

```
{"adapterClass":null,"classLoader":"common","configMapRef":null,"dataAdapterPool":{"maxFree":null,"maxSize":null},"exitOnFailure":null,"initParams":null,"installDir":null}
```
### [adapters.myAdapterSet.dataProviders.myDataProvider.inProcessDataAdapter.adapterClass](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L4806)
     
Mandatory. Java class name of the Data Adapter.

**Type:** string

**Default:** `nil`
### [adapters.myAdapterSet.dataProviders.myDataProvider.inProcessDataAdapter.classLoader](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L4826)
     
Optional. See `adapters.{}.metadataProvider.inProcessMetadataAdapter.classLoader`.

**Type:** string

**Default:** `"common"`
### [adapters.myAdapterSet.dataProviders.myDataProvider.inProcessDataAdapter.configMapRef](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L4822)
     
Optional. The reference to a ConfigMap containing extra configuration files of the in-process Data Adapter. At startup, the files will be copied to the `/deployed_adapters/<adapter-set-folder>/<installDir>` directory in the directory in the container.
Optional. The reference to a ConfigMap containing extra configuration files of the in-process Data Adapter. At startup, the files will be copied to the `/deployed_adapters/<adapter-set-folder>/<installDir>` directory in the directory in the container.

**Type:** string

**Default:** `nil`
### [adapters.myAdapterSet.dataProviders.myDataProvider.inProcessDataAdapter.dataAdapterPool](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L4848)
     
Optional. Requests the creation of a specific `DATA` thread pool, expressly devoted to the management of table subscription and unsubscription requests for all the tables based on this Data Adapter. This involves the various calls to the Data Adapter and some calls to the Metadata Adapter. Among the latter, the most critical are `getItems`, `getSchema`, and `notifyNewTables` for Adapters leveraging the old callback-based Java In-Process Adapter SDK and `SessionAdapter::newSubscription` for Adapters leveraging the new object-based Java In-Process Adapter SDK v9+. The pool associated to each Metadata Adapter call can be found in the related API documentation.  If not specified, these requests are managed by the thread pool related to the Adapter Set, if, in turn, defined. If defined, the `maxSize` and `maxFree` settings are mandatory, with meaning similar to that of the global `load.serverPoolMaxSize` and `load`.serverPoolMaxFree settings. Using a specific thread pool is advisable if the implementation of any of the involved Adapter methods introduces delays.

**Type:** object

**Default:** `{}`
### [adapters.myAdapterSet.dataProviders.myDataProvider.inProcessDataAdapter.dataAdapterPool.maxFree](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L4856)
     
Mandatory. Maximum number of idle threads allowed for the `DATA` thread pool.

**Type:** int

**Default:** `nil`
### [adapters.myAdapterSet.dataProviders.myDataProvider.inProcessDataAdapter.dataAdapterPool.maxSize](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L4852)
     
Mandatory. Maximum number of threads allowed for the `DATA` thread pool.

**Type:** int

**Default:** `nil`
### [adapters.myAdapterSet.dataProviders.myDataProvider.inProcessDataAdapter.exitOnFailure](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L4878)
     
Optional. Determines the effect of a `failure` invocation or `FailureException` throw issued by the Adapter (according to the interface in use). - If set to `true`, it triggers the termination of the process,   to prevent the Server from sending wrong data, because of Adapter   malfunctioning, without notice to the Clients. - Otherwise, the Adapter is shut down and made invisible from the   clients. In this case, currently established Subscriptions are not   closed, but they will receive no more data and further   subscription requests will be refused.   For Adapters leveraging the old callback-based   Java In-Process Adapter SDK, which doesn't provide a "shutdown"   callback, the Adapter, after notifying the failure, is responsible   for any needed cleanup.  If not specified, the default value depends on the interface in use: it is `true` for Adapters leveraging the old callback-based Java In-Process Adapter SDK and "N" for Adapters leveraging the new object-based Java In-Process Adapter SDK v9+.

**Type:** bool

**Default:** `see description`
### [adapters.myAdapterSet.dataProviders.myDataProvider.inProcessDataAdapter.initParams](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L4891)
     
Optional. Map of initialization parameters specific to the adapter. The various parameters are not interpreted by Lightstreamer, but they are forwarded to the `init` method of the adapter.  In addition, the following parameters, with obvious meaning, are always provided by the Server: - `adapters_conf.id` - `data_provider.name` Note that these parameters are reserved and cannot be overridden by configuration.

**Type:** object

**Default:** `nil`
### [adapters.myAdapterSet.dataProviders.myDataProvider.inProcessDataAdapter.installDir](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L4815)
     
Optional but mandatory if `classLoader` is set to `dedicated`. Specifies the directory where the Data Adapter's own `lib` and `classes` folders are located in the provisioning source. The full path will be then available at `/deployed_adapters/<adapter-set-folder>/<installDir>` in the container. See `classLoader` for more details.

**Type:** string

**Default:** `nil`
### [adapters.myAdapterSet.dataProviders.myDataProvider.name](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L4797)
     
Mandatory if multiple Data Adapters (either proxy or in-process) are defined in the same Adapter Set. The name of the Data Adapter. The name must be unique across all Data Adapters defined in the same Adapter Set. Example: `MY_REMOTE`

**Type:** string

**Default:** `"DEFAULT"`
### [adapters.myAdapterSet.dataProviders.myDataProvider.proxyDataAdapter](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L4902)
     
One of this or `inProcessDataAdapter` must be provided. Configuration of the Proxy Data Adapter, which is embedded in the Lightstreamer Broker and available out of the box. The Proxy Data Adapter communicates with its remote counterpart through standard TCP sockets. It listens on a configurable port (see `requestReplyPort` setting) and waits for its counterpart to connect. `inProcessDataAdapter` takes precedence over this setting if both are provided.

**Type:** object

**Default:**

```
{"authentication":{"credentialSecrets":[],"enabled":false},"connectionRecoveryTimeoutMillis":-1,"connectionRetryMillis":10000,"dataAdapterPool":{"maxFree":null,"maxSize":null},"enableRobustAdapter":false,"eventsRecovery":"use_snapshot","firstConnectionTimeoutMillis":0,"interface":null,"keepaliveHintMillis":null,"keepaliveTimeoutMillis":-1,"remoteAddressWhitelist":"","remoteHost":null,"remoteParamsConfig":{"initParams":null,"prefix":null},"requestReplyPort":6661,"sslConfig":{"allowCipherSuites":[],"allowProtocols":[],"enableHostnameVerification":true,"enableMandatoryClientAuth":null,"enabled":false,"enforceServerCipherSuitePreference":null,"keystoreRef":null,"removeCipherSuites":[],"removeProtocols":[],"truststoreRef":null},"statusItem":null,"timeoutMillis":10000}
```
### [adapters.myAdapterSet.dataProviders.myDataProvider.proxyDataAdapter.authentication](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L5015)
     
Optional. Authentication settings for the connection.

**Type:** object

**Default:** `{"credentialSecrets":[],"enabled":false}`
### [adapters.myAdapterSet.dataProviders.myDataProvider.proxyDataAdapter.authentication.credentialSecrets](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L5028)
     
Mandatory if `enabled` is set to `true`. The reference to the secrets containing the credentials of the users allowed to connect. Every Secret must contain the keys `user` and `password`.

**Type:** list

**Default:** `[]`
### [adapters.myAdapterSet.dataProviders.myDataProvider.proxyDataAdapter.authentication.enabled](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L5022)
     
Optional. If set to `true`, enforces Remote Adapter authentication on the connection based on a user/password credential check. Note that the user names will be used in log messages at `INFO` level or above, whereas the passwords won't.

**Type:** bool

**Default:** `false`
### [adapters.myAdapterSet.dataProviders.myDataProvider.proxyDataAdapter.connectionRecoveryTimeoutMillis](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L5044)
     
Optional but only effective if `enableRobustAdapter` is set to `true`. The timeout for initialization errors. After an unsuccessful attempt to achieve a connection from a remote server due to an error in configuration, network access or initialization, the Proxy Adapter will be allowed to retry listening for connections only after ensuring that at least this time has elapsed since the previous attempt. A negative value prevents further attempts, so that no remote server will be available.

**Type:** int

**Default:** `-1`
### [adapters.myAdapterSet.dataProviders.myDataProvider.proxyDataAdapter.connectionRetryMillis](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L5033)
     
Optional but only effective if `remoteHost` is set. Delay to be enforced before retrying a connection attempt to the Remote Server, to prevent a possible strict loop of unsuccessful attempts.

**Type:** int

**Default:** `10000`
### [adapters.myAdapterSet.dataProviders.myDataProvider.proxyDataAdapter.dataAdapterPool](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L4937)
     
Optional. Requests the creation of a specific `DATA` thread pool, expressly devoted to the submission to the Remote Data Adapter of table subscription and unsubscription requests for all the tables based on this Data Adapter. This involves the calls of Subscribe and Unsubscribe to the Remote Data Adapter and the calls of Get Items, Get Schema, Get Item Data, Get User Item Data, Notify New Tables, and the MPN-related methods to the Remote Metadata Adapter.  If not defined, these requests are managed by the thread pool related to the Adapter Set, if, in turn, defined. If defined, the `maxSize` and `maxFree` settings are mandatory, with meaning similar to that of the global `load.serverPoolMaxSize` and and `load.serverPoolMaxFree` settings. Note that `maxSize` also indicates the maximum number of pending requests to the Remote Adapters. Using a specific thread pool is advisable if the implementation of any of the involved Adapter methods introduces delays.

**Type:** object

**Default:** `{}`
### [adapters.myAdapterSet.dataProviders.myDataProvider.proxyDataAdapter.dataAdapterPool.maxFree](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L4945)
     
Mandatory. Maximum number of idle threads allowed for the `DATA` thread pool.

**Type:** int

**Default:** `nil`
### [adapters.myAdapterSet.dataProviders.myDataProvider.proxyDataAdapter.dataAdapterPool.maxSize](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L4941)
     
Mandatory. Maximum number of threads allowed for the `DATA` thread pool.

**Type:** int

**Default:** `nil`
### [adapters.myAdapterSet.dataProviders.myDataProvider.proxyDataAdapter.enableRobustAdapter](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L4916)
     
Optional. Enables the Robust Proxy Data Adapter to manage the case in which the remote counterpart is missing by accepting subscriptions and sending empty snapshots to the clients, when requested (note that the clients should be able to manage null field values for items subscribed to in `MERGE` mode). This Data Adapter also manages failures of the remote counterpart, by waiting for connection from a new Remote Server, then trying to to recover the data flow by resubmitting all the pending subscription requests. However, if the remote counterpart needs to retrieve and restore the state of the previously connected instance, this will be its own burden; for how to identify the involved Server instance, see `remoteParams.prefix`.

**Type:** bool

**Default:** `false`
### [adapters.myAdapterSet.dataProviders.myDataProvider.proxyDataAdapter.eventsRecovery](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L5112)
     
Optional but only effective if `enableRobustAdapter` is set to `true`. The strategy to be adopted whenever a new remote server is available in order to restore the data flow for items that were subscribed to while no remote server was available. No sophisticated recovery algorithms are available, as they could only depend on the specific item meanings. Currently, the only available options are:  - `leave_hole`   The real time update flow is just restarted; this may give rise   to an inconsistent overall flow:   for `RAW` and `DISTINCT` subscriptions, there will be a hole in   the event sequence;   for `MERGE` and `COMMAND` subscriptions, out of date field values   might be mixed with up to date field values on the same item or   key;   for `COMMAND` subscriptions, some keys might be missing for some   time and others might remain garbage for long time; some harmless   warning messages might also be issued by the Server.  - `use_snapshot`   The snapshot of the item is requested to the remote server and it   is sent in the update flow "as is"; this strategy is suitable for   `MERGE` subscriptions, while in other cases it may give rise to an   inconsistent overall flow:   for `RAW` subscriptions, there will be a hole in the event   sequence and possible spurious entries;   for `DISTINCT` subscriptions, there might be either a hole or some   duplicates in the event sequence;   for `COMMAND` subscriptions, some keys might just remain garbage   for long time; some harmless warning messages might also be   issued by the Server.  - `enforce_snapshot`   Upon interruption, a ClearSnapshot event is sent. Then, upon   reconnection, the snapshot of the item is requested to the remote   server and it is sent in the update flow as though it was a   sequence of real-time updates; this strategy successfully restores   the correct state for `MERGE` and `COMMAND` subscriptions, but it   must be considered that:   for `MERGE` subscriptions, the clients will see null values during   the interruption;   for `RAW` subscriptions, there will be a hole in the event   sequence and possible spurious entries;   for `DISTINCT` subscriptions, there might be either a hole or some   duplicates in the event sequence, but the ClearSnapshot signal may   act as a warning of the issue;   for `COMMAND` subscriptions, the clients will see an empty list   during the interruption, then the fictitious `ADD`s to restore the   list, but the ClearSnapshot signal may act as a warning of the   issue.  The configured strategy will be applied with all items.

**Type:** string

**Default:** `"use_snapshot"`
### [adapters.myAdapterSet.dataProviders.myDataProvider.proxyDataAdapter.firstConnectionTimeoutMillis](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L5057)
     
Optional but only effective if `enableRobustAdapter` is set to `true`. The timeout for the first connection attempt. Upon the Proxy Adapter initialization at the Lightstreamer Broker startup, if remote server connection is not available, the Lightstreamer Broker startup can be delayed until this timeout expires. A negative value stands for an unlimited timeout. Note that, when the Lightstreamer Broker startup completes, as long as a connection to a remote server is still missing, all subscription requests will get an empty snapshot; then, when the connection is established, the data flow will be restored according to the `eventsRecovery` setting.

**Type:** int

**Default:** `0`
### [adapters.myAdapterSet.dataProviders.myDataProvider.proxyDataAdapter.interface](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L4976)
     
Optional. The local network interface to bind to. Example: `192.168.1.1`

**Type:** string

**Default:** `will bind to any available interface`
### [adapters.myAdapterSet.dataProviders.myDataProvider.proxyDataAdapter.keepaliveHintMillis](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L5217)
     
Optional. Keepalive interval to be requested to the Remote Data Adapter. The value should be low enough to ensure that, if obeyed, the connection will pass the timeout checks (see `keepaliveTimeoutMillis`). A zero or negative value stands for no keepalive request, which still allows the Remote Data Adapter to send keepalives for its own purpose. The default depends on the setting of `keepaliveTimeoutMillis`: - if not configured: `-1` - if less than `4` seconds: half the `keepaliveTimeoutMillis` - otherwise: `2` seconds less than the `keepaliveTimeoutMillis`

**Type:** int

**Default:** `see description`
### [adapters.myAdapterSet.dataProviders.myDataProvider.proxyDataAdapter.keepaliveTimeoutMillis](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L5202)
     
Optional. Timeout for inactivity on the connection with respect to messages coming from the Remote Data Adapter. If neither replies nor keepalives are received within the specified timeout, the TCP connection will be considered broken and will be closed; as a consequence, a connection with a new Remote Data Adapter will be attempted. Setting a timeout is only meaningful if the Remote Metadata Adapter is configured to either send keepalive messages at a shorter interval, or obey the keepalive interval requested by this Proxy (see `keepaliveHintMillis`). A zero or negative value stands for an unlimited timeout.

**Type:** int

**Default:** `-1`
### [adapters.myAdapterSet.dataProviders.myDataProvider.proxyDataAdapter.remoteAddressWhitelist](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L5189)
     
Optional. Specifies a comma-separated list of hosts allowed to connect to this proxy adapter in order to act as remote adapters. If a list is specified, connections received from addresses not in the list will be turned down, otherwise any connection will be accepted. The addresses can be in any form accepted by the Java `InetAddress.getByName` method. Example: `localhost,192.168.0.190`

**Type:** string

**Default:** `""`
### [adapters.myAdapterSet.dataProviders.myDataProvider.proxyDataAdapter.remoteHost](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L4971)
     
Optional. If set, inverts the normal connection establishment behavior, by having the Proxy Adapter open a client socket on the configured request/reply port towards the Remote Adapter, using the host address specified here. This is not the preferred setting but it can be useful in some scenarios. See a discussion in the Adapter Remoting Infrastructure architecture document. Obviously, the setting requires a corresponding behavior by the Remote Server. When this setting is leveraged, most of the other elements and parameters are still valid (in particular, `sslConfig`), although some of their descriptions refer to the listening port case and should be reinterpreted; only the following ones are ignored: - `interface` - sslConfig.enforceServerCipherSuitePreference - sslConfig.enableClientAuth - remoteAddressWhitelist Note, in particular, that the keystore parameters are available, though optional. This allows for authentication of the Proxy Adapter by the Remote Server by requesting the Proxy Adapter's TLS client certificate.

**Type:** string

**Default:** `nil`
### [adapters.myAdapterSet.dataProviders.myDataProvider.proxyDataAdapter.remoteParamsConfig](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L5141)
     
Optional. Configuration of the custom initialization parameters to be sent to the remote.

**Type:** object

**Default:** `{"initParams":null,"prefix":null}`
### [adapters.myAdapterSet.dataProviders.myDataProvider.proxyDataAdapter.remoteParamsConfig.initParams](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L5172)
     
Optional but only effective if `prefix` is set. Map of custom initialization parameters to be sent to the remote  counterpart. Every key is the name of the parameter and must start with the value specified in the `prefix` setting.

**Type:** object

**Default:** `nil`
### [adapters.myAdapterSet.dataProviders.myDataProvider.proxyDataAdapter.remoteParamsConfig.prefix](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L5165)
     
Optional. Determines the custom initialization parameters to be sent to the remote counterpart. The supplied value is meant as a prefix, such that all parameters supplied to this Proxy Adapter and whose names start with this prefix will be sent. The value must contain a ':' character, as all parameter names that don't contain a ':' character are reserved. Hence, the normal configuration parameters will not be sent to the remote counterpart, unless explicitly duplicated with a prefixed name. Anyway, the following parameters, with obvious meaning, will be provided by the Proxy Adapter and will also be sent: - `ARI.version` - `keepalive_hint.millis` (optional) - `adapters_conf.id` - `data_provider.name` - `server.instance_id` - `proxy.instance_id` where the latter is added by the Robust Proxy Data Adapter and allows a Remote Data Adapter to detect if it is in replacement of a previous instance for the same Proxy Adapter instance. Example: `remote:`

**Type:** string

**Default:** `"" (no custom initialization parameters will be sent)`
### [adapters.myAdapterSet.dataProviders.myDataProvider.proxyDataAdapter.requestReplyPort](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L4949)
     
Mandatory. The request/reply port to listen on. The connection on this port will carry the requests/replies channels.

**Type:** int

**Default:** `6661`
### [adapters.myAdapterSet.dataProviders.myDataProvider.proxyDataAdapter.sslConfig](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L4979)
     
Optional. TLS/SSL settings for the connection.

**Type:** object

**Default:**

```
{"allowCipherSuites":[],"allowProtocols":[],"enableHostnameVerification":true,"enableMandatoryClientAuth":null,"enabled":false,"enforceServerCipherSuitePreference":null,"keystoreRef":null,"removeCipherSuites":[],"removeProtocols":[],"truststoreRef":null}
```
### [adapters.myAdapterSet.dataProviders.myDataProvider.proxyDataAdapter.sslConfig.allowCipherSuites](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L4991)
     
See `servers.{}.sslConfig.allowCipherSuites`.

**Type:** list

**Default:** `[]`
### [adapters.myAdapterSet.dataProviders.myDataProvider.proxyDataAdapter.sslConfig.allowProtocols](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L5000)
     
See `servers.{}.sslConfig.allowProtocols`.

**Type:** list

**Default:** `[]`
### [adapters.myAdapterSet.dataProviders.myDataProvider.proxyDataAdapter.sslConfig.enableHostnameVerification](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L5012)
     
See `adapters.{}.metadataProvider.proxyMetadataAdapter.sslConfig.enableHostnameVerification`.

**Type:** bool

**Default:** `true`
### [adapters.myAdapterSet.dataProviders.myDataProvider.proxyDataAdapter.sslConfig.enableMandatoryClientAuth](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L5006)
     
. See `servers.{}.sslConfig.enableMandatoryClientAuth`.

**Type:** bool

**Default:** `nil`
### [adapters.myAdapterSet.dataProviders.myDataProvider.proxyDataAdapter.sslConfig.enabled](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L4982)
     
Optional. Enables the encryption.

**Type:** bool

**Default:** `false`
### [adapters.myAdapterSet.dataProviders.myDataProvider.proxyDataAdapter.sslConfig.enforceServerCipherSuitePreference](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L4997)
     
. See `servers.{}.sslConfig.enforceServerCipherSuitePreference`.

**Type:** object

**Default:** `nil`
### [adapters.myAdapterSet.dataProviders.myDataProvider.proxyDataAdapter.sslConfig.keystoreRef](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L4988)
     
Mandatory. The reference to a keystore configuration (defined in `keystores`). See the `keystores.myServerKeystore` settings for general details on keystore configuration.

**Type:** string

**Default:** `nil`
### [adapters.myAdapterSet.dataProviders.myDataProvider.proxyDataAdapter.sslConfig.removeCipherSuites](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L4994)
     
See `servers.{}.sslConfig.removeCipherSuites`.

**Type:** list

**Default:** `[]`
### [adapters.myAdapterSet.dataProviders.myDataProvider.proxyDataAdapter.sslConfig.removeProtocols](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L5003)
     
See `servers.{}.sslConfig.removeProtocols`.

**Type:** list

**Default:** `[]`
### [adapters.myAdapterSet.dataProviders.myDataProvider.proxyDataAdapter.sslConfig.truststoreRef](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L5009)
     
See `adapters.{}.metadataProvider.proxyMetadataAdapter.sslConfig.truststoreRef`.

**Type:** string

**Default:** `nil`
### [adapters.myAdapterSet.dataProviders.myDataProvider.proxyDataAdapter.statusItem](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L5137)
     
Optional but only effective if `enableRobustAdapter` is set to `true`. Specifies an item name to be managed by the Proxy Adapter for carrying information about the availability of the Remote Data Adapter. This item will only supply one field, named `status`, whose value may only be one of the following:  - `connecting` if no connection with a remote server has taken place    yet;  - `connected` if a connection with a remote server is currently in   place;  - `reconnecting` if a connection with a remote server has been lost.  The item will support subscriptions in `MERGE` or `RAW` mode and requests for the snapshot will also be supported.  Note that the chosen name should be such that no conflicts with the item names supplied by the Remote Data Adapter can be possible. Also note that the Metadata Adapter must be aware of this item when performing permission checks.

**Type:** string

**Default:** `no item is added for carrying status information`
### [adapters.myAdapterSet.dataProviders.myDataProvider.proxyDataAdapter.timeoutMillis](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L5179)
     
Optional. Timeout for sent requests. A negative value stands for an unlimited timeout. Timed out requests are considered as failed and later answers are ignored.

**Type:** int

**Default:** `10000`
### [adapters.myAdapterSet.enableMetadataInitializedFirst](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L3990)
     
Optional. If set to `true`, ensures that the initialization of the Metadata Adapter ends before any initialization of the Data Adapters is performed. Otherwise the Metadata Adapter is initialized in parallel with all the other Data Adapters. In case of a Remote Adapter, the initialization consists of an invocation of the Metadata Init or Data Init method. Note that, if this flag is set to `true` and there is any Remote Data Adapter in the Adapter Set, then, until the Metadata Adapter initialization is complete, the listening ports for these Remote Data Adapters will not be open and any connection attempt by the Remote Data Adapters will fail.

**Type:** bool

**Default:** `true`
### [adapters.myAdapterSet.enabled](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L3916)
     
Optional. Enables this Adapter Set.

**Type:** bool

**Default:** `false`
### [adapters.myAdapterSet.id](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L3921)
     
Mandatory and unique across all adapter sets. Defines the Adapter Set ID. Example: `MY_ADAPTER_SET`.

**Type:** string

**Default:** `nil`
### [adapters.myAdapterSet.metadataProvider](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L3993)
     
Mandatory. Metadata Adapter Configuration.

**Type:** object

**Default:**

```
{"inProcessMetadataAdapter":{"adapterClass":null,"authenticationPool":{"maxFree":1,"maxPendingRequests":0,"maxQueue":null,"maxSize":1,"taskTimeoutMillis":0},"classLoader":"common","configMapRef":null,"enableSupportForLiteralBasedSubscriptions":true,"enableSupportForTLCP26Subscription":true,"enableTableNotificationsSequentialization":false,"exitOnFailure":null,"initParams":null,"installDir":null,"messagesPool":{"maxFree":1,"maxPendingRequests":0,"maxQueue":null,"maxSize":1,"taskTimeoutMillis":0},"mpnPool":{"maxFree":null,"maxSize":null}},"proxyMetadataAdapter":{"authentication":{"credentialSecrets":[],"enabled":false},"authenticationPool":{"maxFree":1,"maxPendingRemoteRequests":0,"maxQueue":null,"maxSize":1},"closeNotificationsRecovery":"pessimistic","connectionRecoveryTimeoutMillis":-1,"connectionRetryMillis":10000,"enableClearingOnNewRemote":false,"enableClearingOnSessionClose":true,"enableRobustAdapter":false,"enableSupportForTLCP26Subscription":true,"enableTableNotificationsSequentialization":false,"firstConnectionTimeoutMillis":-1,"interface":null,"keepaliveHintMillis":null,"keepaliveTimeoutMillis":-1,"messagesPool":{"maxFree":1,"maxPendingRemoteRequests":0,"maxQueue":null,"maxSize":1},"mpnPool":{"maxFree":null,"maxSize":null},"notifyUserDisconnectionCode":null,"notifyUserDisconnectionMsg":null,"notifyUserOnDisconnection":null,"remoteAddressWhitelist":"","remoteHost":null,"remoteParamsConfig":{"initParams":null,"prefix":null},"requestReplyPort":6663,"sslConfig":{"allowCipherSuites":[],"allowProtocols":[],"enableHostnameVerification":true,"enableMandatoryClientAuth":false,"enabled":false,"enforceServerCipherSuitePreference":null,"keystoreRef":null,"removeCipherSuites":[],"removeProtocols":[],"truststoreRef":null},"timeoutMillis":10000,"userDataTimeoutMillis":10000}}
```
### [adapters.myAdapterSet.metadataProvider.inProcessMetadataAdapter](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L3999)
     
One of this or `proxyMetadataAdapter` must be provided. Configuration of an in-process Metadata Adapter. If both `inProcessMetadataAdapter` and `proxyMetadataAdapter` are provided, this setting takes precedence.

**Type:** object

**Default:**

```
{"adapterClass":null,"authenticationPool":{"maxFree":1,"maxPendingRequests":0,"maxQueue":null,"maxSize":1,"taskTimeoutMillis":0},"classLoader":"common","configMapRef":null,"enableSupportForLiteralBasedSubscriptions":true,"enableSupportForTLCP26Subscription":true,"enableTableNotificationsSequentialization":false,"exitOnFailure":null,"initParams":null,"installDir":null,"messagesPool":{"maxFree":1,"maxPendingRequests":0,"maxQueue":null,"maxSize":1,"taskTimeoutMillis":0},"mpnPool":{"maxFree":null,"maxSize":null}}
```
### [adapters.myAdapterSet.metadataProvider.inProcessMetadataAdapter.adapterClass](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L4008)
     
Mandatory. Java class name of the Metadata Adapter. The Metadata Adapter class should implement either the com.lightstreamer.interfaces.metadata.MetadataProvider interface (for Adapters leveraging the old callback-based Java In-Process Adapter SDK) or the com.lightstreamer.adapter.metadata.MetadataAdapter interface (for Adapters leveraging the new object-based Java In-Process Adapter SDK v9+).

**Type:** string

**Default:** `nil`
### [adapters.myAdapterSet.metadataProvider.inProcessMetadataAdapter.authenticationPool](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L4141)
     
Optional. Configures the specific `AUTHENTICATION` thread pool, expressly expressly devoted to the calls to the authentication method against this Metadata Adapter. Note that the authentication method is `notifyUser` for Adapters leveraging the old callback-based Java In-Process Adapter SDK and "loginAsync" for Adapters leveraging the new object-based Java In-Process Adapter SDK v9+. This pool is always created, however the authentication method is required to be implemented asynchronously, hence the calls are not supposed to keep threads engaged. In order to keep track of the pending asynchronous requests, they are counted in the global statistics as part of the pool task queue (but not as contributing to the pool queue wait).  By default, the pool has one fixed thread. If this setting is defined, its `maxSize` and `maxFree` values, with meaning similar to that of the global `load.serverPoolMaxSize` and `load.serverPoolMaxFree`, are optional, both with default `1`. In fact, it is not expected that more than one thread will ever be needed, since the implementations of the authentication method are required to be fast and non-blocking and to perform any slow processing asynchronously.  On the other hand, configuring the pool is recommended, to constrain the maximum number of pending requests to the Metadata Adapter through the optional `maxPendingRequests` setting (if set <= `0`, it poses no limitation; this is also the default). It is also possible to enforce a timeout check on the asynchronous requests, to prevent a buggy Adapter that never yields response to some requests from causing a memory leak. The checks are done lazily (if set <= `0`, no check will be done; this is also the default). The optional `maxQueue` setting is also available, with meaning similar to the global `load.serverPoolMaxQueue`. If defined, the length of the queue of this pool, instead of being added to the length checked by `load.serverPoolMaxQueue`, will be checked against this limit, but with the same consequent backpressure actions.

**Type:** object

**Default:**

```
{"maxFree":1,"maxPendingRequests":0,"maxQueue":null,"maxSize":1,"taskTimeoutMillis":0}
```
### [adapters.myAdapterSet.metadataProvider.inProcessMetadataAdapter.authenticationPool.maxFree](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L4149)
     
Optional. Maximum number of idle threads allowed for the `AUTHENTICATION` thread pool.

**Type:** int

**Default:** `1`
### [adapters.myAdapterSet.metadataProvider.inProcessMetadataAdapter.authenticationPool.maxPendingRequests](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L4153)
     
Optional. Maximum number pending requests to the Metadata Adapter.

**Type:** int

**Default:** `0`
### [adapters.myAdapterSet.metadataProvider.inProcessMetadataAdapter.authenticationPool.maxQueue](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L4162)
     
Optional. Maximum number of tasks allowed to be queued to enter the `AUTHENTICATION` thread pool before undertaking backpressure actions.

**Type:** int

**Default:** `nil`
### [adapters.myAdapterSet.metadataProvider.inProcessMetadataAdapter.authenticationPool.maxSize](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L4145)
     
Optional. Maximum number of threads allowed for the `AUTHENTICATION` thread pool.

**Type:** int

**Default:** `1`
### [adapters.myAdapterSet.metadataProvider.inProcessMetadataAdapter.authenticationPool.taskTimeoutMillis](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L4157)
     
Optional. Timeout check in milliseconds on the asynchronous requests. If set <= `0`, no check will be done.

**Type:** int

**Default:** `0`
### [adapters.myAdapterSet.metadataProvider.inProcessMetadataAdapter.classLoader](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L4054)
     
Optional. Determines the ClassLoader to be used to load the Adapter related classes. Possible values are:  - `common`: The common ClassLoader assigned to the whole Adapter Set   is used; this ClassLoader already includes all the classes found in   the common `lib` and `classes` folders; it also inherits from a   global ClassLoader that includes all the classes found under the   `shared/lib` and `shared/classes` folders. If a specific   `installDir` is assigned to the Adapter, classes found in its `lib`   and `classes` subfolders are added to the Adapter Set ClassLoader.  - `dedicated`: A dedicated ClassLoader, which still inherits from the   Adapter Set ClassLoader, is used. In this case, it is mandatory that   a specific `installDir` is assigned to the Adapter; hence, classes   found in its `lib` and `classes` subfolders are added to the   dedicated ClassLoader.  - `log-enabled`: A dedicated ClassLoader which also includes the   `slf4j` library used by the Server is used; hence the Adapter shares   the log configuration with the Server. However, in this case, the   Adapter ClassLoader does not inherit from the Adapter Set   ClassLoader, hence no sharing of classes with other Adapters is   possible. If no specific `installDir` is assigned to the Adapter,   then the dedicated ClassLoader will be added all classes found in   the common `lib` and `classes` folders.  The determined ClassLoader is also set as the "context ClassLoader" in all Adapter method invocations.

**Type:** string

**Default:** `"common"`
### [adapters.myAdapterSet.metadataProvider.inProcessMetadataAdapter.configMapRef](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L4024)
     
Optional. The reference to a ConfigMap containing extra configuration files of the in-process Metadata Adapter. At startup, the files will be copied to the `/deployed_adapters/<adapter-set-folder>/<installDir>` directory in the container.
Optional. The reference to a ConfigMap containing extra configuration files of the in-process Metadata Adapter. At startup, the files will be copied to the `/deployed_adapters/<adapter-set-folder>/<installDir>` directory in the container.

**Type:** string

**Default:** `nil`
### [adapters.myAdapterSet.metadataProvider.inProcessMetadataAdapter.enableSupportForLiteralBasedSubscriptions](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L4079)
     
Optional. Enables backward compatibility of a new Adapter with old Clients. Only used if the Metadata Adapter leverages the new object-based Java In-Process Adapter SDK v9+. If set to `true`, causes the Server to accept session creation requests expressed in TLCP 2.5.x or an earlier protocol and targeted to this Metadata Adapter. In fact, such requests are otherwise refused, because of the incompatibility between subscription specifications, which are based on "group ids" and "schema names" on the client side and on item and field lists on the Metadata Adapter side. With this flag set at `true`, upon a subscription request, the received "group id" and "schema name" will be considered as space-separated lists of the actual item and field names (but for empty names, which will be refused). This assumption may or may not be correct. In case the requests of the old Client used to be handled by a LiteralBasedProvider or equivalent, this assumption is correct and the backward compatibility is ensured. Otherwise, it is up to the integrator to ensure that the subscriptions will be handled correctly. Note that the same restrictions hold, in general, for subscription requests expressed in TLCP 2.5.x or an earlier protocol and targeted to an existing session that refers to this old Metadata Adapter.

**Type:** bool

**Default:** `true`
### [adapters.myAdapterSet.metadataProvider.inProcessMetadataAdapter.enableSupportForTLCP26Subscription](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L4105)
     
Optional. Enables backward compatibility of new Clients with an old Adapter. Only used if the Metadata Adapter leverages the old callback-based Java In-Process Adapter SDK. If set to `true`, causes the Server to accept session creation requests expressed in TLCP 2.6 or later and targeted to this  Metadata Adapter. In fact, such requests are otherwise refused, because of the incompatibility between subscription specifications, which are based on item and field lists on the client side and on "group ids" and "schema names" on the Metadata Adapter side. With this flag set at `true`, upon a subscription request, the received lists of item and field names are converted in a "group id" and a "schema name" by joining the names in a space-separated fashion. Should an item or field name contain a space character, the whole subscription request would be refused. This assumption may or may not be correct. In case this Metadata Adapter is the LiteralBasedProvider or equivalent, this assumption is correct and the backward compatibility is ensured. Otherwise, it is up to the integrator to ensure that the subscriptions will be handled correctly. Note that the same restrictions hold, in general, for subscription requests expressed in TLCP 2.6 and targeted to an existing session that refers to this old Metadata Adapter.

**Type:** bool

**Default:** `true`
### [adapters.myAdapterSet.metadataProvider.inProcessMetadataAdapter.enableTableNotificationsSequentialization](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L4258)
     
Optional. If set to `true`, ensures that all Table (i.e. Subscription) lifecycle notifications pertaining to the same session will be sequential, with no overlapping; if set to `false`, then concurrent invocations will be possible. Note that these notifications are `notifyNewTables` and `notifyTablesClose` for Adapters leveraging the old callback-based Java In-Process Adapter SDK and `SubscriptionAdapter::onStart` and `SubscriptionAdapter::onClose` for Adapters leveraging the new object-based Java In-Process Adapter SDK v9+. Note that the final invocation to notify session termination is always guaranteed to occur after all the above notifications have terminated.

**Type:** bool

**Default:** `false`
### [adapters.myAdapterSet.metadataProvider.inProcessMetadataAdapter.exitOnFailure](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L4280)
     
Optional. Determines the effect of a `failure` invocation issued by the Adapter (according to the interface in use). - If set to `true`, it triggers the termination of the process, to   prevent the Server from doing wrong authorizations, because of   Adapter malfunctioning, without notice to the Clients. - Otherwise, the Adapter is shut down and the Adapter Set is made   invisible from the clients. In this case, currently established   Sessions are not closed and they can keep receiving data from the   Data Adapters on currently established subscriptions, but further   requests from them will be refused.   For Adapters leveraging the old callback-based Java In-Process   Adapter SDK, which doesn't provide a `shutdown` callback, the   Adapter, after notifying the failure, is responsible for any needed   cleanup.  If not specified, the default value depends on the interface in use: it is `true` for Adapters leveraging the old callback-based Java In-Process Adapter SDK and `false` for Adapters leveraging the new object-based Java In-Process Adapter SDK v9+ @default-- see description above.

**Type:** bool

**Default:** `nil`
### [adapters.myAdapterSet.metadataProvider.inProcessMetadataAdapter.initParams](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L4292)
     
Optional. Map of initialization parameters specific to the adapter. The various settings are not interpreted by Lightstreamer, but they are forwarded to the `init` method of the adapter.  In addition, the following parameter, with obvious meaning, is always provided by the Server: - `adapters_conf.id` Note that this parameter is reserved and cannot be overridden by configuration.

**Type:** object

**Default:** `nil`
### [adapters.myAdapterSet.metadataProvider.inProcessMetadataAdapter.installDir](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L4017)
     
Optional but mandatory if `classLoader` is set to `dedicated`. Specifies the directory (other than `.`) where the Metadata Adapter's own `lib` and `classes` folders are located in the provisioning source. The full path will be then available at `/deployed_adapters/<adapter-set-folder>/<installDir>` in the container. See `classLoader` for more details.

**Type:** string

**Default:** `nil`
### [adapters.myAdapterSet.metadataProvider.inProcessMetadataAdapter.messagesPool](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L4200)
     
Optional. Configures the specific `MSG` thread pool, expressly devoted to the calls of the method which handles messages sent by the client, against this Metadata Adapter. Note that the message-processing method is `notifyUserMessage` for Adapters leveraging the old callback-based Java In-Process Adapter SDK and `SessionAdapter::userMessageAsync` for Adapters leveraging the new object-based Java In-Process Adapter SDK v9+. This pool is always created, however the message-processing method is required to be implemented asynchronously, hence the calls are not supposed to keep threads engaged. In order to keep track of the pending asynchronous requests, they are counted in the global statistics as part of the pool task queue (but not as contributing to the pool queue wait).  By default, the pool has one fixed thread. If this setting is defined, its `maxSize` and `maxFree` values, with meaning similar to that of the global `load.serverPoolMaxSize` and `load.serverPoolMaxFree` settings, are optional, both with default `1`. In fact, it is not expected that more than one thread will ever be needed, since the implementations of the message-processing method are required to be fast and non-blocking and to perform any slow processing  asynchronously.  On the other hand, configuring the pool is recommended, to constrain the maximum number of pending requests to the Metadata Adapter through the optional `maxPendingRequests` setting (if set <= `0`, it poses no limitation; this is also the default). It is also possible to enforce a timeout check on the asynchronous requests, to prevent a buggy Adapter that never yields response to some requests from causing a memory leak. The checks are done lazily (if set <= `0`, no check will be done; this is also the default). The optional `maxQueue` subelement is also available, with meaning similar to the global `load.serverPoolMaxQueue`. If defined, the length of the queue of this pool, instead of being added to the length checked by `load.serverPoolMaxQueue`, will be checked against this limit, but with the same consequent backpressure actions.

**Type:** object

**Default:**

```
{"maxFree":1,"maxPendingRequests":0,"maxQueue":null,"maxSize":1,"taskTimeoutMillis":0}
```
### [adapters.myAdapterSet.metadataProvider.inProcessMetadataAdapter.messagesPool.maxFree](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L4208)
     
Optional. Maximum number of idle threads allowed for the `MSG` thread pool.

**Type:** int

**Default:** `1`
### [adapters.myAdapterSet.metadataProvider.inProcessMetadataAdapter.messagesPool.maxPendingRequests](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L4212)
     
Optional. Maximum number pending requests to the Metadata Adapter.

**Type:** int

**Default:** `0`
### [adapters.myAdapterSet.metadataProvider.inProcessMetadataAdapter.messagesPool.maxQueue](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L4220)
     
Optional. Maximum number of tasks allowed to be queued to enter the `MSG` thread pool before undertaking backpressure actions.

**Type:** int

**Default:** `nil`
### [adapters.myAdapterSet.metadataProvider.inProcessMetadataAdapter.messagesPool.maxSize](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L4204)
     
Optional. Maximum number of threads allowed for the `MSG` thread pool.

**Type:** int

**Default:** `1`
### [adapters.myAdapterSet.metadataProvider.inProcessMetadataAdapter.messagesPool.taskTimeoutMillis](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L4216)
     
Optional. Timeout check in milliseconds on the asynchronous requests. If set <= `0`, no check will be done.

**Type:** int

**Default:** `0`
### [adapters.myAdapterSet.metadataProvider.inProcessMetadataAdapter.mpnPool](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L4237)
     
Optional. Requests the creation of a specific `MPN REQUESTS` thread pool, devoted to the submission to the Remote Metadata Adapter of all the mobile push notification requests pertaining to sessions based on this Adapter Set.  If not defined, these calls are managed by the thread pool related to the Adapter Set, if, in turn, defined. If defined, the `maxSize` and `maxFree` settings are mandatory, with meaning similar to that of the global `load.serverPoolMaxSize` and `load.serverPoolMaxFree` settings. Note that `maxSize` also indicates the maximum number of pending requests to the Remote Metadata Adapter. Using a specific thread pool is advisable if the implementation of MPN operations (like `notifyMpnSubscriptionActivation` in both SDKs) may introduce delays.

**Type:** object

**Default:** `{}`
### [adapters.myAdapterSet.metadataProvider.inProcessMetadataAdapter.mpnPool.maxFree](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L4245)
     
Mandatory. Maximum number of idle threads allowed for the `MPN REQUESTS` thread pool.

**Type:** int

**Default:** `nil`
### [adapters.myAdapterSet.metadataProvider.inProcessMetadataAdapter.mpnPool.maxSize](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L4241)
     
Mandatory. Maximum number of threads allowed for the `MPN REQUESTS` thread pool.

**Type:** int

**Default:** `nil`
### [adapters.myAdapterSet.metadataProvider.proxyMetadataAdapter](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L4303)
     
One of this or `inProcessMetadataAdapter` must be provided. Configuration of the Proxy Metadata Adapter, which is embedded in the Lightstreamer Broker and available out of the box. The Proxy Metadata Adapter communicates with its remote counterpart through standard TCP sockets. It listens on a configurable port (see `requestReplyPort` setting) and waits its counterpart to connect. `inProcessMetadataAdapter` takes precedence over this setting if both are provided.

**Type:** object

**Default:**

```
{"authentication":{"credentialSecrets":[],"enabled":false},"authenticationPool":{"maxFree":1,"maxPendingRemoteRequests":0,"maxQueue":null,"maxSize":1},"closeNotificationsRecovery":"pessimistic","connectionRecoveryTimeoutMillis":-1,"connectionRetryMillis":10000,"enableClearingOnNewRemote":false,"enableClearingOnSessionClose":true,"enableRobustAdapter":false,"enableSupportForTLCP26Subscription":true,"enableTableNotificationsSequentialization":false,"firstConnectionTimeoutMillis":-1,"interface":null,"keepaliveHintMillis":null,"keepaliveTimeoutMillis":-1,"messagesPool":{"maxFree":1,"maxPendingRemoteRequests":0,"maxQueue":null,"maxSize":1},"mpnPool":{"maxFree":null,"maxSize":null},"notifyUserDisconnectionCode":null,"notifyUserDisconnectionMsg":null,"notifyUserOnDisconnection":null,"remoteAddressWhitelist":"","remoteHost":null,"remoteParamsConfig":{"initParams":null,"prefix":null},"requestReplyPort":6663,"sslConfig":{"allowCipherSuites":[],"allowProtocols":[],"enableHostnameVerification":true,"enableMandatoryClientAuth":false,"enabled":false,"enforceServerCipherSuitePreference":null,"keystoreRef":null,"removeCipherSuites":[],"removeProtocols":[],"truststoreRef":null},"timeoutMillis":10000,"userDataTimeoutMillis":10000}
```
### [adapters.myAdapterSet.metadataProvider.proxyMetadataAdapter.authentication](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L4548)
     
Optional. Authentication settings for the connection.

**Type:** object

**Default:** `{"credentialSecrets":[],"enabled":false}`
### [adapters.myAdapterSet.metadataProvider.proxyMetadataAdapter.authentication.credentialSecrets](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L4561)
     
Optional but ineffective if `enabled` is set to `false`. The reference to the secrets containing the credentials of the users allowed to connect. Every Secret must contain the keys `user` and `password`.

**Type:** list

**Default:** `[]`
### [adapters.myAdapterSet.metadataProvider.proxyMetadataAdapter.authentication.enabled](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L4555)
     
Optional. If set to `true`, enforces Remote Adapter authentication on the connection based on a user/password credential check. Note that the user names will be used in messages at `INFO` level or above, whereas the passwords won't.

**Type:** bool

**Default:** `false`
### [adapters.myAdapterSet.metadataProvider.proxyMetadataAdapter.authenticationPool](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L4373)
     
Optional. Configures the specific `AUTHENTICATION` thread pool, expressly devoted to the calls of Notify User against the Remote Metadata Adapter. This pool is always created and the Notify User calls to Proxy Adapters are performed asynchronously, hence they are not supposed to keep threads engaged. In order to keep track of the pending asynchronous requests, they are counted in the global statistics as part of the pool task queue (but not as contributing to the pool queue wait).  By default, the pool has one fixed thread. If this setting is defined, its `maxSize` and `maxFree` values, with meaning similar to that of the global `load.serverPoolMaxSize` and `load.serverPoolMaxFree`, are optional, both with default `1`. In fact, it is not expected that more than one thread will ever be needed, since the pool's only task is to forward the Notify User requests. On the other hand, configuring the pool is recommended, to constrain the maximum number of pending requests to the Remote Metadata Adapter through the optional `maxPendingRemoteRequests` settings (if set <= `0`, it poses no limitation; this is also the default). The optional `maxQueue` setting is also available, with meaning similar to the global `load.serverPoolMaxQueue`. If defined, the length of the queue of this pool, instead of being added to the length checked by `load.serverPoolMaxQueue`, will be checked against this limit, but with the same consequent backpressure actions.

**Type:** object

**Default:**

```
{"maxFree":1,"maxPendingRemoteRequests":0,"maxQueue":null,"maxSize":1}
```
### [adapters.myAdapterSet.metadataProvider.proxyMetadataAdapter.authenticationPool.maxFree](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L4381)
     
Optional. Maximum number of idle threads allowed for the `AUTHENTICATION` thread pool.

**Type:** int

**Default:** `1`
### [adapters.myAdapterSet.metadataProvider.proxyMetadataAdapter.authenticationPool.maxPendingRemoteRequests](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L4385)
     
Optional. Maximum number pending requests to the Remote Metadata Adapter.

**Type:** int

**Default:** `0`
### [adapters.myAdapterSet.metadataProvider.proxyMetadataAdapter.authenticationPool.maxQueue](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L4390)
     
Optional. Maximum number of tasks allowed to be queued to enter the `AUTHENTICATION` thread pool before undertaking backpressure actions.

**Type:** int

**Default:** `nil`
### [adapters.myAdapterSet.metadataProvider.proxyMetadataAdapter.authenticationPool.maxSize](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L4377)
     
Optional. Maximum number of threads allowed for the `AUTHENTICATION` thread pool.

**Type:** int

**Default:** `1`
### [adapters.myAdapterSet.metadataProvider.proxyMetadataAdapter.closeNotificationsRecovery](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L4628)
     
Optional but only effective if `enableRobustAdapter` is set to `true`. The strategy to be adopted whenever a new remote server is available in order to resend the state change notifications that could not or might not have been sent to the previous remote server. This involves the notifications of session closing and the optional notifications of table closing. Note that the Proxy Adapter has no way of knowing exactly if a notification has been processed by a remote server if no answer had been received at the time the connection was closed. Also consider that the answers from the remote server are not expected to come in the same sequence as the requests. Hence, no perfect recovery is possible and the remote server must be able to deal with an imperfect notification sequence. Currently, the only available options are:  - `pessimistic`    All notifications since the first one that could not or may not    have been processed by the previous remote server are resent to the    new one.    This ensures that all notifications are processed at least once,    but may cause some notifications to be issued for a second time.    Even notifications that did get an answer could be resent, in order    to preserve the original sequence.    Note that timed out requests (see the `timeoutMillis` setting) are    considered as processed.  - `optimistic`    Only notifications after the last one that got an answer by the    previous remote server are resent to the new one.  - `unneeded`    No notifications are resent. In case the close notifications are    ignored by the remote server implementation, this can save a    possibly long playback of unneeded messages.    Note that table notifications, for both opening and closing, are    already omitted, unless requested by the remote server through the    `wantsTablesNotification` method.

**Type:** string

**Default:** `"pessimistic"`
### [adapters.myAdapterSet.metadataProvider.proxyMetadataAdapter.connectionRecoveryTimeoutMillis](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L4577)
     
Optional but only effective if `enableRobustAdapter` is set to `true`. The timeout for initialization errors. After an unsuccessful attempt to achieve a connection from a remote server due to an error in configuration, network access or initialization, the Proxy Adapter will be allowed to retry listening for connections only after ensuring that at least this time has elapsed since the previous attempt. A negative value prevents further attempts, so that no remote server will be available.

**Type:** int

**Default:** `-1`
### [adapters.myAdapterSet.metadataProvider.proxyMetadataAdapter.connectionRetryMillis](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L4566)
     
Optional but only effective if `remoteHost` is set. Delay to be enforced before retrying a connection attempt to the Remote Server, to prevent a possible strict loop of unsuccessful attempts.

**Type:** int

**Default:** `10000`
### [adapters.myAdapterSet.metadataProvider.proxyMetadataAdapter.enableClearingOnNewRemote](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L4744)
     
Optional but only effective if `enableRobustAdapter` is set to `true`. If set to `true`, enforces the clearing of all internal caches when a new Remote Metadata Adapter instance is connected after the disconnection of the previous instance. In fact, some requests to the Remote Adapter involve aggregate data and are meant to be used to fulfill multiple subsequent requests from the Server, hence their responses are cached for a few seconds. However, for requests whose responses are not supposed to change with time, the cached responses are kept longer, so as to be used to fulfill further identical requests from the Server and save the submission of the related aggregate requests to the Remote counterpart. By setting `true`, responses obtained from a previous Remote Metadata Adapter instance will never be used to fulfill requests from the Server targeted to the new instance.

**Type:** bool

**Default:** `false`
### [adapters.myAdapterSet.metadataProvider.proxyMetadataAdapter.enableClearingOnSessionClose](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L4721)
     
Optional. If set to `false`, suppresses clearing of the cached profile data for a user when no sessions for the user are active. This is only for troubleshooting purpose, as profile data are always refreshed upon Notify User requests.

**Type:** bool

**Default:** `true`
### [adapters.myAdapterSet.metadataProvider.proxyMetadataAdapter.enableRobustAdapter](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L4321)
     
Optional. Enables the Robust Proxy Metadata Adapter to manage the case in which the remote counterpart is missing, by just refusing all new requests from the clients and storing all state change notifications that have to be sent to the backend (namely, session closing and table closing notifications). Meanwhile, this Metadata Adapter keeps waiting for connection from a new Remote Server; upon connection, it will flush pending notify requests, then start working normally. However, if the remote counterpart has restarted from scratch, then retrieving and restoring the state of the previously connected instance will be its own burden; for how to identify the involved Server instance, see `remoteParams.prefix`. Note that the unavailability of the Metadata Adapter is a severe issue for Lightstreamer and all client requests performed in this condition will fail with an `unexpected error` cause; this can be avoided only for requests for new sessions (see `notifyUserDisconnectionCode`).

**Type:** bool

**Default:** `false`
### [adapters.myAdapterSet.metadataProvider.proxyMetadataAdapter.enableSupportForTLCP26Subscription](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L4345)
     
Optional. Enables backward compatibility of new Clients with this Proxy Adapter. If set to `true`, causes the Server to accept session creation requests expressed in TLCP 2.6 or later and targeted to this Proxy Metadata Adapter (which leverages the old callback-based Java In- Process Adapter SDK). In fact, such requests are otherwise refused, because of the incompatibility between subscription specifications, which are based on item and field lists on the client side and on "group ids" and "schema names" on the Metadata Adapter side. With this flag set to `true`, upon a subscription request, the received lists of item and field names are converted in a "group id" and a "schema name" by joining the names in a space-separated fashion. Should an item or field name contain a space character, the whole subscription request would be refused. This assumption may or may not be correct. In case the associated Remote Metadata Adapter is always a remote version of the LiteralBasedProvider or equivalent, this assumption is correct and the backward compatibility is ensured. Otherwise, it is up to the integrator to ensure that the subscriptions will be handled correctly. Note that the same restrictions hold, in general, for subscription requests expressed in TLCP 2.6 and targeted to an existing session that refers to this old Metadata Adapter.

**Type:** bool

**Default:** `true`
### [adapters.myAdapterSet.metadataProvider.proxyMetadataAdapter.enableTableNotificationsSequentialization](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L4468)
     
Optional. If set to `true`, ensures that all Table (i.e. Subscription) notifications (that is, all the invocations to the Notify New Tables and Notify Tables Close methods) pertaining to the same session will be sequential, with no overlapping; if set to `false`, then concurrent invocations will be possible. Note that the final invocation to Notify Session Close is always guaranteed to occur after all the above notifications have terminated.

**Type:** bool

**Default:** `false`
### [adapters.myAdapterSet.metadataProvider.proxyMetadataAdapter.firstConnectionTimeoutMillis](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L4588)
     
Optional but only effective if `enableRobustAdapter` is set to `true`. The timeout for the first connection attempt. Upon the Proxy Adapter initialization at the Lightstreamer Broker startup, if a remote server connection is not available, the Lightstreamer Broker startup can be delayed until this timeout expires. A negative value stands for an unlimited timeout. Note that, when the Lightstreamer Broker startup completes, as long as a connection to a remote server is still missing, all client requests will be refused.

**Type:** int

**Default:** `-1`
### [adapters.myAdapterSet.metadataProvider.proxyMetadataAdapter.interface](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L4499)
     
Optional. The local network interface to bind to. Example: `192.168.1.1`

**Type:** string

**Default:** `will bind to any available interface`
### [adapters.myAdapterSet.metadataProvider.proxyMetadataAdapter.keepaliveHintMillis](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L4781)
     
Optional. Keepalive interval to be requested to the Remote Metadata Adapter. The value should be low enough to ensure that, if obeyed, the connection will pass the timeout checks (see `keepaliveTimeoutMillis`). A zero or negative value stands for no keepalive request, which still allows the Remote Metadata Adapter to send keepalives for its own purpose. The default depends on the setting of `keepaliveTimeoutMillis`: - if not configured: `-1` - if less than `4` seconds: half the `keepaliveTimeoutMillis` - otherwise: `2` seconds less than the `keepaliveTimeoutMillis`

**Type:** int

**Default:** `see description`
### [adapters.myAdapterSet.metadataProvider.proxyMetadataAdapter.keepaliveTimeoutMillis](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L4766)
     
Optional. Timeout for inactivity on the connection with respect to messages coming from the Remote Metadata Adapter. If neither replies nor keepalives are received within the specified timeout, the TCP connection will be considered broken and will be closed; as a consequence, a connection with a new Remote Metadata Adapter will be attempted. Setting a timeout is only meaningful if the Remote Metadata Adapter is configured to either send keepalive messages at a shorter interval, or obey the keepalive interval requested by this Proxy (see `keepaliveHintMillis`). A zero or negative value stands for an unlimited timeout.

**Type:** int

**Default:** `-1`
### [adapters.myAdapterSet.metadataProvider.proxyMetadataAdapter.messagesPool](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L4418)
     
Optional. Configures the specific `MSG` thread pool, expressly devoted to the calls of Notify User Message, which handle messages sent by the client, against the Remote Metadata Adapter. This pool is always created and the Notify User Message calls to Proxy Adapters are performed asynchronously, hence they are not supposed to keep threads engaged. In order to keep track of the pending asynchronous requests, they are counted in the global statistics as part of the pool task queue (but not as contributing to the pool queue wait).  By default, the pool has one fixed thread. If this setting is defined, its `maxSize` and `maxFree` values, with meaning similar to that of the global `load.serverPoolMaxSize` and `load.serverPoolMaxFree` settings, are optional, both with default `1`. In fact, it is not expected that more than one thread will ever be needed, since the pool's only task is to forward the Notify User requests. On the other hand, configuring the pool is recommended, to constrain the maximum number of pending requests to the Remote Metadata Adapter through the optional `maxPendingRemoteRequests` setting (if set <= `0`, it poses no limitation; this is also the default). The optional `maxQueue` setting is also available, with meaning similar to the global `load.serverPoolMaxQueue`. If defined, the length of the queue of this pool, instead of being added to the length checked by `load.serverPoolMaxQueue`, will be checked against this limit, but with the same consequent backpressure actions.

**Type:** object

**Default:**

```
{"maxFree":1,"maxPendingRemoteRequests":0,"maxQueue":null,"maxSize":1}
```
### [adapters.myAdapterSet.metadataProvider.proxyMetadataAdapter.messagesPool.maxFree](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L4426)
     
Optional. Maximum number of idle threads allowed for the `MSG` thread pool.

**Type:** int

**Default:** `1`
### [adapters.myAdapterSet.metadataProvider.proxyMetadataAdapter.messagesPool.maxPendingRemoteRequests](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L4430)
     
Optional. Maximum number pending requests to the Remote Metadata Adapter.

**Type:** int

**Default:** `0`
### [adapters.myAdapterSet.metadataProvider.proxyMetadataAdapter.messagesPool.maxQueue](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L4434)
     
Optional. Maximum number of tasks allowed to be queued to enter the `MSG` thread pool before undertaking backpressure actions.

**Type:** int

**Default:** `nil`
### [adapters.myAdapterSet.metadataProvider.proxyMetadataAdapter.messagesPool.maxSize](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L4422)
     
Optional. Maximum number of threads allowed for the `MSG` thread pool.

**Type:** int

**Default:** `1`
### [adapters.myAdapterSet.metadataProvider.proxyMetadataAdapter.mpnPool](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L4451)
     
Optional. Requests the creation of a specific `MPN REQUESTS` thread pool, devoted to the submission to the Remote Metadata Adapter of all the mobile push notification requests pertaining to sessions based on this Adapter Set.  If not defined, these calls are managed by the thread pool related to the Adapter Set, if, in turn, defined. If defined, the `maxSize` and `maxFree` settings are mandatory, with meaning similar to that of the global `load.serverPoolMaxSize` and `load.serverPoolMaxFree` settings. Note that `maxSize` also indicates the maximum number of pending requests to the Remote Metadata Adapter. Using a specific thread pool is advisable if the implementation of MPN operations (like Notify MPN Subscription Activation etc.) may introduce delays.

**Type:** object

**Default:** `{}`
### [adapters.myAdapterSet.metadataProvider.proxyMetadataAdapter.mpnPool.maxFree](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L4459)
     
Mandatory. Maximum number of idle threads allowed for the `MPN REQUESTS` thread pool.

**Type:** int

**Default:** `nil`
### [adapters.myAdapterSet.metadataProvider.proxyMetadataAdapter.mpnPool.maxSize](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L4455)
     
Mandatory. Maximum number of threads allowed for the `MPN REQUESTS` thread pool.

**Type:** int

**Default:** `nil`
### [adapters.myAdapterSet.metadataProvider.proxyMetadataAdapter.notifyUserDisconnectionCode](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L4663)
     
Optional if `notifyUserOnDisconnection` is not supplied; mandatory if `notifyUserOnDisconnection` is set to `send_code`; otherwise forbidden. An integer to be supplied as a custom error code by `notifyUser`, through a `CreditsException`, when the request is being refused because of the unavailability of the Remote Metadata Adapter. The code must be zero or negative, as positive codes are reserved by the Server.

**Type:** int

**Default:** `no code will be used, hence notifyUserOnDisconnection will be set as fail`
### [adapters.myAdapterSet.metadataProvider.proxyMetadataAdapter.notifyUserDisconnectionMsg](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L4672)
     
Optional but only effective if `notifyUserDisconnectionCode` is set. A string to be supplied as a custom error message by `notifyUser`, through a `CreditsException`, when the request is being refused because of the unavailability of the Remote Metadata Adapter. The message will be used in association with the error code configured through `notifyUserDisconnectionCode`.

**Type:** string

**Default:** `the error message is supplied by the Robust Proxy Metadata Adapter`
### [adapters.myAdapterSet.metadataProvider.proxyMetadataAdapter.notifyUserOnDisconnection](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L4652)
     
Optional but only effective if `enableRobustAdapter` is set to `true`. The action to be performed when the authentication of the request for a new Session (through `notifyUser`) cannot be carried out because of the unavailability of the Remote Metadata Adapter. Can be one of the following:  - `fail`   The request will fail as though an unexpected error had been   occurred.  - `force_retry`   The request will fail, but the server should also instruct the   client to retry the request.  - `send_code`   The request will be refused by throwing a CreditsException with a   custom error code that has to be specified through the   `notifyUserDisconnectionCode` parameter; in this way, the code will   be communicated to the client as a Metadata Adapter custom refusal   code.

**Type:** string

**Default:** `either send_code or fail, depending on whether or not the notifyUserDisconnectionCode parameter is supplied`
### [adapters.myAdapterSet.metadataProvider.proxyMetadataAdapter.remoteAddressWhitelist](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L4753)
     
Optional. Specifies a comma-separated list of hosts allowed to connect to this proxy adapter in order to act as remote adapters. If a list is specified, connections received from addresses not in the list will be turned down, otherwise any connection will be accepted. The addresses can be in any form accepted by the Java `InetAddress.getByName` method. Example: `localhost,192.168.0.190`

**Type:** string

**Default:** `""`
### [adapters.myAdapterSet.metadataProvider.proxyMetadataAdapter.remoteHost](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L4494)
     
Optional. If set, inverts the normal connection establishment behavior, by having the Proxy Adapter open a client socket on the configured request/reply port towards the Remote Adapter, using the host address specified here. This is not the preferred setting but it can be useful in some scenarios. See a discussion in the Adapter Remoting Infrastructure architecture document. Obviously, the setting requires a corresponding behavior by the Remote Server. When this setting is leveraged, most of the other settings and parameters are still valid (in particular, `sslConfig`), although some of their descriptions refer to the listening port case and should be reinterpreted; only the following ones are ignored: - `interface` - sslConfig.enforceServerCipherSuitePreference - sslConfig.enableClientAuth - remoteAddressWhitelist Note, in particular, that the keystore parameters are available, though optional. This allows for authentication of the Proxy Adapter by the Remote Server by requesting the Proxy Adapter's TLS client certificate.

**Type:** string

**Default:** `nil`
### [adapters.myAdapterSet.metadataProvider.proxyMetadataAdapter.remoteParamsConfig](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L4676)
     
Optional. Configuration of the custom initialization parameters to be sent to the remote.

**Type:** object

**Default:** `{"initParams":null,"prefix":null}`
### [adapters.myAdapterSet.metadataProvider.proxyMetadataAdapter.remoteParamsConfig.initParams](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L4708)
     
Optional but only effective if `prefix` is set. Map of custom initialization parameters to be sent to the remote counterpart. Every key is the name of the parameter and must start with the value specified in the `prefix` setting.

**Type:** object

**Default:** `nil`
### [adapters.myAdapterSet.metadataProvider.proxyMetadataAdapter.remoteParamsConfig.prefix](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L4701)
     
Optional. Determines the custom initialization parameters to be sent to the remote. The supplied value is meant as a prefix, such that all parameters supplied to this Proxy Adapter and whose names start with this prefix will be sent. The value must contain a `:` character, as all parameter names that don't contain a `:` character are reserved. Hence, the normal configuration parameters will not be sent to the remote counterpart, unless explicitly duplicated with a prefixed name. Anyway, the following parameters, with obvious meaning, will be provided by the Proxy Adapter and will also be sent: - `ARI.version` - `keepalive_hint.millis` (optional) - `adapters_conf.id` - `server.instance_id` - `proxy.instance_id` where the latter is added by the Robust Proxy Metadata Adapter and allows a Remote Metadata Adapter to detect if it is in replacement of a previous instance for the same Proxy Adapter instance, and to possibly recover the state, including the currently active sessions and the related users. Example: `remote:`

**Type:** string

**Default:** `"" (no custom initialization parameters will be sent)`
### [adapters.myAdapterSet.metadataProvider.proxyMetadataAdapter.requestReplyPort](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L4472)
     
Mandatory. The request/reply port to listen on. The connection on this port will carry the requests/replies channels.

**Type:** int

**Default:** `6663`
### [adapters.myAdapterSet.metadataProvider.proxyMetadataAdapter.sslConfig](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L4503)
     
Optional. TLS/SSL settings for the connection to the remote Metadata Adapter.

**Type:** object

**Default:**

```
{"allowCipherSuites":[],"allowProtocols":[],"enableHostnameVerification":true,"enableMandatoryClientAuth":false,"enabled":false,"enforceServerCipherSuitePreference":null,"keystoreRef":null,"removeCipherSuites":[],"removeProtocols":[],"truststoreRef":null}
```
### [adapters.myAdapterSet.metadataProvider.proxyMetadataAdapter.sslConfig.allowCipherSuites](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L4515)
     
See `servers.{}.sslConfig.allowCipherSuites`.

**Type:** list

**Default:** `[]`
### [adapters.myAdapterSet.metadataProvider.proxyMetadataAdapter.sslConfig.allowProtocols](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L4524)
     
See `servers.{}.sslConfig.allowProtocols`.

**Type:** list

**Default:** `[]`
### [adapters.myAdapterSet.metadataProvider.proxyMetadataAdapter.sslConfig.enableHostnameVerification](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L4545)
     
Optional but only effective if `remoteHost` is configured. If set to `false`, suppresses the check of the hostname in the TLS certificate, which, in this context, is received from the Remote Server. Setting to `false` is only meant to be used in a development/test scenario.

**Type:** bool

**Default:** `true`
### [adapters.myAdapterSet.metadataProvider.proxyMetadataAdapter.sslConfig.enableMandatoryClientAuth](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L4530)
     
See `servers.{}.sslConfig.enableMandatoryClientAuth`.

**Type:** bool

**Default:** `false`
### [adapters.myAdapterSet.metadataProvider.proxyMetadataAdapter.sslConfig.enabled](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L4506)
     
Optional. Enables the encryption.

**Type:** bool

**Default:** `false`
### [adapters.myAdapterSet.metadataProvider.proxyMetadataAdapter.sslConfig.enforceServerCipherSuitePreference](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L4521)
     
See `servers.{}.sslConfig.enforceServerCipherSuitePreference`.

**Type:** object

**Default:** `nil`
### [adapters.myAdapterSet.metadataProvider.proxyMetadataAdapter.sslConfig.keystoreRef](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L4512)
     
Mandatory. The reference to a keystore configuration (defined in `keystores`). See the `keystores.myServerKeystore` settings for general details on keystore configuration.

**Type:** string

**Default:** `nil`
### [adapters.myAdapterSet.metadataProvider.proxyMetadataAdapter.sslConfig.removeCipherSuites](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L4518)
     
See `servers.{}.sslConfig.removeCipherSuites`.

**Type:** list

**Default:** `[]`
### [adapters.myAdapterSet.metadataProvider.proxyMetadataAdapter.sslConfig.removeProtocols](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L4527)
     
See `servers.{}.sslConfig.removeProtocols`.

**Type:** list

**Default:** `[]`
### [adapters.myAdapterSet.metadataProvider.proxyMetadataAdapter.sslConfig.truststoreRef](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L4537)
     
Mandatory if `enableMandatoryClientAuth` is set to `true`. The reference to a keystore configuration (defined in `keystores`). See the `keystores.myServerKeystore` settings for general details on keystore configuration.

**Type:** string

**Default:** `nil`
### [adapters.myAdapterSet.metadataProvider.proxyMetadataAdapter.timeoutMillis](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L4715)
     
Optional. Timeout for sent requests. A negative value stands for an unlimited timeout. Timed out requests are considered as failed and later answers are ignored.

**Type:** int

**Default:** `10000`
### [adapters.myAdapterSet.metadataProvider.proxyMetadataAdapter.userDataTimeoutMillis](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L4727)
     
Optional but ineffective if `enableClearingOnSessionClose` is set to `false`. Sets the minimum time cached profile data are kept; these cached data are needed in order to manage request processing before a session is fully started.

**Type:** int

**Default:** `10000`
### [adapters.myAdapterSet.provisioning](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L3927)
     
Mandatory if either `metadataProvider.proxyMetadataAdapter` or at least one `dataProviders.{}.proxyDataAdapter` is defined. Defines the provisioning method of the Adapter Set. Either specify one of `fromPathInImage` or `fromVolume`.

**Type:** object

**Default:**

```
{"fromPathInImage":null,"fromVolume":{"name":null,"path":null}}
```
### [adapters.myAdapterSet.provisioning.fromPathInImage](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L3933)
     
The path to the Adapter Set resources in the image, e.g.: `/lightstreamer/adapters/my-adapter-set`. At startup, the path will be me mounted at the designated Adapter Set folder under the `/deployed_adapters` directory in the container.

**Type:** string

**Default:** `nil`
### [adapters.myAdapterSet.provisioning.fromVolume](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L3939)
     
The reference to a volume where the Adapter Set resources are stored. At startup, the resources will be copied to the designated Adapter Set folder under the `/deployed_adapters` directory in the container. The volume must be defined in `deployment.extraVolumes`.

**Type:** object

**Default:** `{"name":null,"path":null}`
### [adapters.myAdapterSet.provisioning.fromVolume.name](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L3942)
     
Mandatory. The name of the volume.

**Type:** string

**Default:** `nil`
### [adapters.myAdapterSet.provisioning.fromVolume.path](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L3946)
     
Optional. The path to the Adapter Set resources in the volume, e.g.: `/adapters/my-adapter-set`.

**Type:** string

**Default:** `nil`
### [adapters.welcomeAdapterSet](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L5224)
     
Predefined Adapter Set bundled with the Lightstreamer Broker and available in the official Docker image. Populates the demos on the welcome page. Disabled by default.

**Type:** object

**Default:**

```
{"dataProviders":{"chat":{"enabled":true,"inProcessDataAdapter":{"adapterClass":"com.lightstreamer.examples.chat_demo.adapters.ChatDataAdapter","installDir":"chat"},"name":"CHAT"},"roomBall":{"enabled":true,"inProcessDataAdapter":{"adapterClass":"com.lightstreamer.examples.roomball_demo.adapters.RoomBallAdapter","initParams":{"frameRate":10,"stepsPerFrame":4},"installDir":"roomball"},"name":"ROOMBALL"},"stocks":{"enabled":true,"inProcessDataAdapter":{"adapterClass":"com.lightstreamer.examples.stocklist_demo.adapters.StockQuotesDataAdapter","installDir":"stocklist"},"name":"STOCKS"},"telemetry":{"enabled":true,"inProcessDataAdapter":{"adapterClass":"com.lightstreamer.examples.race_telemetry_demo.adapters.DataProviderImpl","installDir":"telemetry"},"name":"TELEMETRY"}},"enabled":false,"id":"WELCOME","metadataProvider":{"inProcessMetadataAdapter":{"adapterClass":"com.lightstreamer.welcome.adapters.metadata.MixedMetadataAdapter","initParams":{"distinct_snapshot_length":30,"item_family_3":"chat_room","item_family_4":"item.*","item_family_5":"L_driver_1","item_family_6":"P_driver_1","item_family_7":"Players_list*","max_players":100,"modes_for_item_family_3":"DISTINCT","modes_for_item_family_4":"MERGE","modes_for_item_family_5":"DISTINCT","modes_for_item_family_6":"MERGE","modes_for_item_family_7":"COMMAND","word_size_x":478,"word_size_y":200},"installDir":"metadata"}},"provisioning":{"fromPathInImage":"/lightstreamer/adapters/welcome_res"}}
```

## Connectors settings
 
### [connectors](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L5298)
     
Optional. Connectors configuration.

**Type:** object

**Default:**

```
{"kafkaConnector":{"adapterClassName":"com.lightstreamer.kafka.adapters.pub.KafkaConnectorMetadataAdapter","adapterSetId":"KafkaConnector","connections":{"aConnectionConfiguration":{"authentication":{"credentialsSecretRef":null,"enabled":false,"gssapi":{"enableKeytab":false,"enableStoreKey":false,"enableTicketCache":false,"kerberosServiceName":null,"keytabFilePathRef":null,"principal":null},"iam":{"credentialProfileName":null,"roleArn":null,"roleSessionName":null,"stsRegion":null},"mechanism":null},"bootstrapServers":null,"consumerMode":"GROUP","enabled":false,"fields":{"enableNonScalarValuesMapping":false,"enableSkipFailedMapping":false,"mappings":{"aLightstreamerFieldName":"#{extraction_expression}","key":"#{KEY}"}},"groupId":null,"logger":{"appenders":[],"level":null},"name":null,"record":{"consumeFrom":"LATEST","consumeWithMaxPollIntervalMillis":30000,"consumeWithMaxPollRecords":500,"consumeWithOrderStrategy":"ORDER_BY_PARTITION","consumeWithSessionTimeoutMillis":45000,"consumeWithThreadNumber":1,"extractionErrorStrategy":"IGNORE_AND_CONTINUE","keyEvaluator":{"enableSchemaRegistry":false,"kvp":{"keyValueSeparator":"=","pairsSeparator":","},"localSchemaFilePathRef":null,"protobufMessageType":null,"type":"STRING"},"schemaRegistryRef":null,"valueEvaluator":{"enableSchemaRegistry":false,"kvp":{"keyValueSeparator":"=","pairsSeparator":","},"localSchemaFilePathRef":null,"protobufMessageType":null,"type":"STRING"}},"routing":{"enableTopicRegEx":false,"itemTemplates":null,"topicMappings":{"aTopicMapping":{"fromPartitions":[],"itemTemplateRefs":[],"items":[],"topic":null}}},"snapshot":{"distinctLength":10,"maxIdleSeconds":0,"mode":"NONE"},"sslConfig":{"allowCipherSuites":[],"allowProtocols":["TLSv1.2","TLSv1.3"],"enableHostnameVerification":false,"enabled":false,"keystoreRef":null,"protocol":"TLSv1.3","truststoreRef":null}}},"enabled":false,"localSchemaFiles":{"myKeySchema":null,"myValueSchema":null},"logging":{"appenders":{"dailyRolling":{"fileName":"kafka-connector.log","fileNamePattern":"kafka-connector-%d{yyyy-MM-dd}.log","pattern":"[%d] [%-10c{1}] %-5p %m%n","type":"DailyRollingFile","volumeRef":null},"stdout":{"pattern":"%d|%-10c{1}|%-5p|%m%n","type":"Console"}},"loggers":{"com.lightstreamer.kafka.adapters.pub.KafkaConnectorMetadataAdapter":{"appenders":["stdout"],"level":"INFO"},"org.apache.kafka":{"appenders":["stdout"],"level":"WARN"}}},"provisioning":{"fromGitHubRelease":null,"fromPathInImage":null,"fromUrl":null,"fromVolume":{"filePath":null,"name":null}},"schemaRegistries":{"mySchemaRegistry":{"azure":{"credentialsSecretRef":null},"confluent":{"basicAuthentication":{"credentialsSecretRef":null,"enabled":false},"sslConfig":{"allowCipherSuites":[],"allowProtocols":["TLSv1.2","TLSv1.3"],"enableHostnameVerification":false,"keystoreRef":null,"protocol":"TLSv1.3","truststoreRef":null}},"provider":"CONFLUENT","url":null}}}}
```
### [connectors.kafkaConnector](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L5301)
     
Optional. Lightstreamer Kafka Connector configuration.

**Type:** object

**Default:**

```
{"adapterClassName":"com.lightstreamer.kafka.adapters.pub.KafkaConnectorMetadataAdapter","adapterSetId":"KafkaConnector","connections":{"aConnectionConfiguration":{"authentication":{"credentialsSecretRef":null,"enabled":false,"gssapi":{"enableKeytab":false,"enableStoreKey":false,"enableTicketCache":false,"kerberosServiceName":null,"keytabFilePathRef":null,"principal":null},"iam":{"credentialProfileName":null,"roleArn":null,"roleSessionName":null,"stsRegion":null},"mechanism":null},"bootstrapServers":null,"consumerMode":"GROUP","enabled":false,"fields":{"enableNonScalarValuesMapping":false,"enableSkipFailedMapping":false,"mappings":{"aLightstreamerFieldName":"#{extraction_expression}","key":"#{KEY}"}},"groupId":null,"logger":{"appenders":[],"level":null},"name":null,"record":{"consumeFrom":"LATEST","consumeWithMaxPollIntervalMillis":30000,"consumeWithMaxPollRecords":500,"consumeWithOrderStrategy":"ORDER_BY_PARTITION","consumeWithSessionTimeoutMillis":45000,"consumeWithThreadNumber":1,"extractionErrorStrategy":"IGNORE_AND_CONTINUE","keyEvaluator":{"enableSchemaRegistry":false,"kvp":{"keyValueSeparator":"=","pairsSeparator":","},"localSchemaFilePathRef":null,"protobufMessageType":null,"type":"STRING"},"schemaRegistryRef":null,"valueEvaluator":{"enableSchemaRegistry":false,"kvp":{"keyValueSeparator":"=","pairsSeparator":","},"localSchemaFilePathRef":null,"protobufMessageType":null,"type":"STRING"}},"routing":{"enableTopicRegEx":false,"itemTemplates":null,"topicMappings":{"aTopicMapping":{"fromPartitions":[],"itemTemplateRefs":[],"items":[],"topic":null}}},"snapshot":{"distinctLength":10,"maxIdleSeconds":0,"mode":"NONE"},"sslConfig":{"allowCipherSuites":[],"allowProtocols":["TLSv1.2","TLSv1.3"],"enableHostnameVerification":false,"enabled":false,"keystoreRef":null,"protocol":"TLSv1.3","truststoreRef":null}}},"enabled":false,"localSchemaFiles":{"myKeySchema":null,"myValueSchema":null},"logging":{"appenders":{"dailyRolling":{"fileName":"kafka-connector.log","fileNamePattern":"kafka-connector-%d{yyyy-MM-dd}.log","pattern":"[%d] [%-10c{1}] %-5p %m%n","type":"DailyRollingFile","volumeRef":null},"stdout":{"pattern":"%d|%-10c{1}|%-5p|%m%n","type":"Console"}},"loggers":{"com.lightstreamer.kafka.adapters.pub.KafkaConnectorMetadataAdapter":{"appenders":["stdout"],"level":"INFO"},"org.apache.kafka":{"appenders":["stdout"],"level":"WARN"}}},"provisioning":{"fromGitHubRelease":null,"fromPathInImage":null,"fromUrl":null,"fromVolume":{"filePath":null,"name":null}},"schemaRegistries":{"mySchemaRegistry":{"azure":{"credentialsSecretRef":null},"confluent":{"basicAuthentication":{"credentialsSecretRef":null,"enabled":false},"sslConfig":{"allowCipherSuites":[],"allowProtocols":["TLSv1.2","TLSv1.3"],"enableHostnameVerification":false,"keystoreRef":null,"protocol":"TLSv1.3","truststoreRef":null}},"provider":"CONFLUENT","url":null}}}
```
### [connectors.kafkaConnector.adapterClassName](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L5355)
     
Mandatory. Java class name of the Kafka Connector Metadata Adapter. It is possible to provide a custom implementation by extending the factory class. See the [dedicated section](https://github.com/Lightstreamer/Lightstreamer-kafka-connector/tree/main?tab=readme-ov-file#customizing-the-kafka-connector-metadata-adapter-class) in the _README.md_ file of the _Lightstreamer Kafka Connector_ project on GitHub.

**Type:** string

**Default:** `"com.lightstreamer.kafka.adapters.pub.KafkaConnectorMetadataAdapter"`
### [connectors.kafkaConnector.adapterSetId](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L5347)
     
Mandatory. Defines the Kafka Connector Adapter Set and its unique ID, which will be used by the Clients to request this Adapter Set while setting up the connection to a Lightstreamer Server through a LightstreamerClient object.

**Type:** string

**Default:** `"KafkaConnector"`
### [connectors.kafkaConnector.connections](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L5435)
     
Mandatory. Maps of connection configurations. The Kafka Connector allows the configuration of different independent connections to different Kafka broker/clusters. Every entry in the map defines a connection configuration.

**Type:** object

**Default:**

```
{"aConnectionConfiguration":{"authentication":{"credentialsSecretRef":null,"enabled":false,"gssapi":{"enableKeytab":false,"enableStoreKey":false,"enableTicketCache":false,"kerberosServiceName":null,"keytabFilePathRef":null,"principal":null},"iam":{"credentialProfileName":null,"roleArn":null,"roleSessionName":null,"stsRegion":null},"mechanism":null},"bootstrapServers":null,"consumerMode":"GROUP","enabled":false,"fields":{"enableNonScalarValuesMapping":false,"enableSkipFailedMapping":false,"mappings":{"aLightstreamerFieldName":"#{extraction_expression}","key":"#{KEY}"}},"groupId":null,"logger":{"appenders":[],"level":null},"name":null,"record":{"consumeFrom":"LATEST","consumeWithMaxPollIntervalMillis":30000,"consumeWithMaxPollRecords":500,"consumeWithOrderStrategy":"ORDER_BY_PARTITION","consumeWithSessionTimeoutMillis":45000,"consumeWithThreadNumber":1,"extractionErrorStrategy":"IGNORE_AND_CONTINUE","keyEvaluator":{"enableSchemaRegistry":false,"kvp":{"keyValueSeparator":"=","pairsSeparator":","},"localSchemaFilePathRef":null,"protobufMessageType":null,"type":"STRING"},"schemaRegistryRef":null,"valueEvaluator":{"enableSchemaRegistry":false,"kvp":{"keyValueSeparator":"=","pairsSeparator":","},"localSchemaFilePathRef":null,"protobufMessageType":null,"type":"STRING"}},"routing":{"enableTopicRegEx":false,"itemTemplates":null,"topicMappings":{"aTopicMapping":{"fromPartitions":[],"itemTemplateRefs":[],"items":[],"topic":null}}},"snapshot":{"distinctLength":10,"maxIdleSeconds":0,"mode":"NONE"},"sslConfig":{"allowCipherSuites":[],"allowProtocols":["TLSv1.2","TLSv1.3"],"enableHostnameVerification":false,"enabled":false,"keystoreRef":null,"protocol":"TLSv1.3","truststoreRef":null}}}
```
### [connectors.kafkaConnector.connections.aConnectionConfiguration](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L5441)
     
At least one must be provided. A connection configuration. Since the Kafka Connector manages the physical connection to Kafka by wrapping an internal Kafka Consumer, several configuration settings are identical to those required by the usual Kafka Consumer configuration.

**Type:** object

**Default:**

```
{"authentication":{"credentialsSecretRef":null,"enabled":false,"gssapi":{"enableKeytab":false,"enableStoreKey":false,"enableTicketCache":false,"kerberosServiceName":null,"keytabFilePathRef":null,"principal":null},"iam":{"credentialProfileName":null,"roleArn":null,"roleSessionName":null,"stsRegion":null},"mechanism":null},"bootstrapServers":null,"consumerMode":"GROUP","enabled":false,"fields":{"enableNonScalarValuesMapping":false,"enableSkipFailedMapping":false,"mappings":{"aLightstreamerFieldName":"#{extraction_expression}","key":"#{KEY}"}},"groupId":null,"logger":{"appenders":[],"level":null},"name":null,"record":{"consumeFrom":"LATEST","consumeWithMaxPollIntervalMillis":30000,"consumeWithMaxPollRecords":500,"consumeWithOrderStrategy":"ORDER_BY_PARTITION","consumeWithSessionTimeoutMillis":45000,"consumeWithThreadNumber":1,"extractionErrorStrategy":"IGNORE_AND_CONTINUE","keyEvaluator":{"enableSchemaRegistry":false,"kvp":{"keyValueSeparator":"=","pairsSeparator":","},"localSchemaFilePathRef":null,"protobufMessageType":null,"type":"STRING"},"schemaRegistryRef":null,"valueEvaluator":{"enableSchemaRegistry":false,"kvp":{"keyValueSeparator":"=","pairsSeparator":","},"localSchemaFilePathRef":null,"protobufMessageType":null,"type":"STRING"}},"routing":{"enableTopicRegEx":false,"itemTemplates":null,"topicMappings":{"aTopicMapping":{"fromPartitions":[],"itemTemplateRefs":[],"items":[],"topic":null}}},"snapshot":{"distinctLength":10,"maxIdleSeconds":0,"mode":"NONE"},"sslConfig":{"allowCipherSuites":[],"allowProtocols":["TLSv1.2","TLSv1.3"],"enableHostnameVerification":false,"enabled":false,"keystoreRef":null,"protocol":"TLSv1.3","truststoreRef":null}}
```
### [connectors.kafkaConnector.connections.aConnectionConfiguration.authentication](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L5523)
     
Optional. Authentication settings for the connection.

**Type:** object

**Default:**

```
{"credentialsSecretRef":null,"enabled":false,"gssapi":{"enableKeytab":false,"enableStoreKey":false,"enableTicketCache":false,"kerberosServiceName":null,"keytabFilePathRef":null,"principal":null},"iam":{"credentialProfileName":null,"roleArn":null,"roleSessionName":null,"stsRegion":null},"mechanism":null}
```
### [connectors.kafkaConnector.connections.aConnectionConfiguration.authentication.credentialsSecretRef](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L5541)
     
Mandatory if `mechanism` is set to `PLAIN`, `SCRAM-SHA-256`, `SCRAM-SHA-512`. The name of the Secret containing the credentials. The Secret must contain the keys `user` and `password`.
Mandatory if `mechanism` is set to `PLAIN`, `SCRAM-SHA-256`, `SCRAM-SHA-512`. The name of the Secret containing the credentials. The Secret must contain the keys `user` and `password`.

**Type:** string

**Default:** `nil`
### [connectors.kafkaConnector.connections.aConnectionConfiguration.authentication.enabled](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L5527)
     
Optional. Enables the authentication of the connection against the Kafka Cluster.

**Type:** bool

**Default:** `false`
### [connectors.kafkaConnector.connections.aConnectionConfiguration.authentication.gssapi](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L5545)
     
Mandatory if `mechanism` is set to `GSSAPI`. The GSSAPI authentication settings.

**Type:** object

**Default:**

```
{"enableKeytab":false,"enableStoreKey":false,"enableTicketCache":false,"kerberosServiceName":null,"keytabFilePathRef":null,"principal":null}
```
### [connectors.kafkaConnector.connections.aConnectionConfiguration.authentication.gssapi.enableKeytab](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L5548)
     
Optional. Enables the use of a keytab.

**Type:** bool

**Default:** `false`
### [connectors.kafkaConnector.connections.aConnectionConfiguration.authentication.gssapi.enableStoreKey](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L5557)
     
Optional. Enables the storage of the principal key.

**Type:** bool

**Default:** `false`
### [connectors.kafkaConnector.connections.aConnectionConfiguration.authentication.gssapi.enableTicketCache](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L5567)
     
Optional. Enables the use of a ticket cache.

**Type:** bool

**Default:** `false`
### [connectors.kafkaConnector.connections.aConnectionConfiguration.authentication.gssapi.kerberosServiceName](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L5560)
     
Mandatory. The name of the Kerberos service.

**Type:** string

**Default:** `nil`
### [connectors.kafkaConnector.connections.aConnectionConfiguration.authentication.gssapi.keytabFilePathRef](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L5552)
     
Mandatory if `enableKeytab` is set to `true`. The ConfigMap name and key where the keytab file is stored.
Mandatory if `enableKeytab` is set to `true`. The ConfigMap name and key where the keytab file is stored.

**Type:** object

**Default:** `nil`
### [connectors.kafkaConnector.connections.aConnectionConfiguration.authentication.gssapi.principal](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L5564)
     
Mandatory if `enableTicketCache` is set to `false`. The name of the principal to be used.

**Type:** string

**Default:** `nil`
### [connectors.kafkaConnector.connections.aConnectionConfiguration.authentication.iam](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L5571)
     
Optional but only effective if `mechanism` is set to `AWS_MSK_IAM`.

**Type:** object

**Default:**

```
{"credentialProfileName":null,"roleArn":null,"roleSessionName":null,"stsRegion":null}
```
### [connectors.kafkaConnector.connections.aConnectionConfiguration.authentication.iam.credentialProfileName](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L5576)
     
Optional. The name of the AWS credential profile to use for authentication. These profiles are defined in the AWS shared credentials file.

**Type:** string

**Default:** `nil`
### [connectors.kafkaConnector.connections.aConnectionConfiguration.authentication.iam.roleArn](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L5582)
     
Optional. The Amazon Resource Name (ARN) of the IAM role that the Kafka Connector should assume for authentication with MSK. Use this when you want the connector to assume a specific role with temporary credentials.

**Type:** string

**Default:** `nil`
### [connectors.kafkaConnector.connections.aConnectionConfiguration.authentication.iam.roleSessionName](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L5586)
     
Optional but only effective if `roleArn` is set. The name of the session for the assumed IAM role.

**Type:** string

**Default:** `nil`
### [connectors.kafkaConnector.connections.aConnectionConfiguration.authentication.iam.stsRegion](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L5591)
     
Optional but only effective if `roleArn` is set. Specifies the AWS region of the STS endpoint to use when assuming the IAM role.

**Type:** string

**Default:** `nil`
### [connectors.kafkaConnector.connections.aConnectionConfiguration.authentication.mechanism](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L5536)
     
Optional. The SASL mechanism type. The Kafka Connector accepts the following authentication mechanisms: - `PLAIN` - `SCRAM-SHA-256` - `SCRAM-SHA-512` - `GSSAPI` - `AWS_MSK_IAM`

**Type:** string

**Default:** `nil`
### [connectors.kafkaConnector.connections.aConnectionConfiguration.bootstrapServers](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L5460)
     
Mandatory. The Kafka Cluster bootstrap server endpoint expressed as the list of host/port pairs used to establish the initial connect. Example: `broker:9092`

**Type:** string

**Default:** `nil`
### [connectors.kafkaConnector.connections.aConnectionConfiguration.consumerMode](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L5472)
     
Optional. The consumer mode for this connection. Possible values: - `GROUP`: The internal Kafka Consumer joins a consumer group and uses   the group coordination protocol (partition assignment, offset   commits via `__consumer_offsets`). The consumer group is identified   by the `groupId` parameter. - `MANUAL`: The internal Kafka Consumer operates independently, using   manual partition assignment without joining any consumer group and   without persisting offsets to Kafka. The `groupId` parameter is   ignored.

**Type:** string

**Default:** `"GROUP"`
### [connectors.kafkaConnector.connections.aConnectionConfiguration.enabled](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L5446)
     
Enables this connection configuration. If set to `false`, the Lightstreamer Broker automatically denies all subscription requests for this connection.

**Type:** bool

**Default:** `false`
### [connectors.kafkaConnector.connections.aConnectionConfiguration.fields](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L5824)
     
Mandatory. Record mappings configuration.

**Type:** object

**Default:**

```
{"enableNonScalarValuesMapping":false,"enableSkipFailedMapping":false,"mappings":{"aLightstreamerFieldName":"#{extraction_expression}","key":"#{KEY}"}}
```
### [connectors.kafkaConnector.connections.aConnectionConfiguration.fields.enableNonScalarValuesMapping](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L5879)
     
Optional. If set to `true`, allows mapping of non-scalar values to Lightstreamer fields.

**Type:** bool

**Default:** `false`
### [connectors.kafkaConnector.connections.aConnectionConfiguration.fields.enableSkipFailedMapping](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L5875)
     
Optional. If set to `true`, if a field mapping fails, that specific field's value will simply be omitted from the update sent to the Lightstreamer clients, while other successfully mapped fields from the same record will still be delivered.

**Type:** bool

**Default:** `false`
### [connectors.kafkaConnector.connections.aConnectionConfiguration.fields.mappings](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L5829)
     
Mandatory. Record data to Lightstreamer field mappings. Every entry in the map defines a mapping from the Kafka record to the Lightstreamer fields.

**Type:** object

**Default:**

```
{"aLightstreamerFieldName":"#{extraction_expression}","key":"#{KEY}"}
```
### [connectors.kafkaConnector.connections.aConnectionConfiguration.fields.mappings.aLightstreamerFieldName](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L5849)
     
At least one must be provided. Maps a Lightstreamer field (key) to data extracted from Kafka records (value) using extraction expressions. The extraction expressions follow the Data Extraction Language syntax. For a complete reference, see: https://github.com/lightstreamer/Lightstreamer-kafka-connector?tab=readme-ov-file#record-mapping-fieldfield_name.  Example: stock_name: "#{VALUE.name}" last_price: "#{VALUE.last_price}"  Dynamic Field Discovery: Use wildcards in both the entry (`*`) and extraction expression to automatically discover and map field names at runtime from the record structure.  Example: "*": "#{VALUE.*}"  Static field mappings take precedence over wildcards.

**Type:** string

**Default:** `"#{extraction_expression}"`
### [connectors.kafkaConnector.connections.aConnectionConfiguration.groupId](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L5483)
     
Optional but only effective if `consumer.mode` is set to `GROUP`. The name of the consumer group this connection belongs to. Sets the value for the `groupId` key used to configure the internal Kafka Consumer. See https://kafka.apache.org/41/configuration/consumer-configs/#consumerconfigs_group.id for details. If not specified, the default value is `kafkaConnector.adapterSetId + name + randomly generated suffix`. Example: `a-consumer-group`

**Type:** string

**Default:** `nil`
### [connectors.kafkaConnector.connections.aConnectionConfiguration.logger](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L5921)
     
Optional. Logger configuration for the connection.

**Type:** object

**Default:** `{"appenders":[],"level":null}`
### [connectors.kafkaConnector.connections.aConnectionConfiguration.logger.appenders](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L5925)
     
Optional. List of references to the appenders defined in `connectors.kafkaConnector.logging.appenders`.

**Type:** list

**Default:** `[]`
### [connectors.kafkaConnector.connections.aConnectionConfiguration.logger.level](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L5930)
     
Mandatory. The logger level. Example: `INFO`

**Type:** string

**Default:** `nil`
### [connectors.kafkaConnector.connections.aConnectionConfiguration.name](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L5455)
     
Mandatory and unique across all configurations. The connection name. This value will be used by the Clients to request real-time data from this specific Kafka connection through a Subscription object. The connection name is also used to group all logging messages belonging to the same connection. Example: `a-connection-configuration`

**Type:** string

**Default:** `nil`
### [connectors.kafkaConnector.connections.aConnectionConfiguration.record](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L5595)
     
Optional. Record processing settings. If not specified, all settings at their defaults will be used.

**Type:** object

**Default:**

```
{"consumeFrom":"LATEST","consumeWithMaxPollIntervalMillis":30000,"consumeWithMaxPollRecords":500,"consumeWithOrderStrategy":"ORDER_BY_PARTITION","consumeWithSessionTimeoutMillis":45000,"consumeWithThreadNumber":1,"extractionErrorStrategy":"IGNORE_AND_CONTINUE","keyEvaluator":{"enableSchemaRegistry":false,"kvp":{"keyValueSeparator":"=","pairsSeparator":","},"localSchemaFilePathRef":null,"protobufMessageType":null,"type":"STRING"},"schemaRegistryRef":null,"valueEvaluator":{"enableSchemaRegistry":false,"kvp":{"keyValueSeparator":"=","pairsSeparator":","},"localSchemaFilePathRef":null,"protobufMessageType":null,"type":"STRING"}}
```
### [connectors.kafkaConnector.connections.aConnectionConfiguration.record.consumeFrom](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L5607)
     
Optional but ineffective if `snapshot.mode` is set to any value other than `NONE`. Specifies where to start consuming events from: - `LATEST`: Start consuming events from the end of the topic   partition. - `EARLIEST`: Start consuming events from the beginning of the topic   partition. Sets the value of the `auto.offset.reset` key to configure the internal Kafka Consumer. See https://kafka.apache.org/documentation/#consumerconfigs_auto.offset.reset for details.

**Type:** string

**Default:** `"LATEST"`
### [connectors.kafkaConnector.connections.aConnectionConfiguration.record.consumeWithMaxPollIntervalMillis](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L5633)
     
Optional. The maximum delay between invocations of poll() when using consumer group management. This places an upper bound on the amount of time that the consumer can be idle before fetching more records. Sets the value of the `max.poll.interval.ms` key to configure the internal Kafka Consumer. See https://kafka.apache.org/41/configuration/consumer-configs/#consumerconfigs_max.poll.interval.ms for details.

**Type:** int

**Default:** `30000`
### [connectors.kafkaConnector.connections.aConnectionConfiguration.record.consumeWithMaxPollRecords](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L5615)
     
Optional. The maximum number of records fetched in each polling cycle. Sets the value of the `max.poll.records` key to configure the internal Kafka Consumer. See https://kafka.apache.org/41/configuration/consumer-configs/#consumerconfigs_max.poll.records for details.

**Type:** int

**Default:** `500`
### [connectors.kafkaConnector.connections.aConnectionConfiguration.record.consumeWithOrderStrategy](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L5650)
     
Optional but only effective if `consumeWithThreadNumber` is set to a value greater than `1` (which includes the default value). The order strategy to be used for concurrent processing of the incoming deserialized records. If set to `ORDER_BY_PARTITION`, maintains the order of records within each partition. If set to `ORDER_BY_KEY`, maintains the order among the records sharing the same key. If set to `UNORDERED`, provides no ordering guarantees.

**Type:** string

**Default:** `"ORDER_BY_PARTITION"`
### [connectors.kafkaConnector.connections.aConnectionConfiguration.record.consumeWithSessionTimeoutMillis](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L5623)
     
Optional. The timeout used to detect client failures when using Kafka's group management facility. Sets the value of the `session.timeout.ms` key to configure the internal Kafka Consumer. See https://kafka.apache.org/41/configuration/consumer-configs/#consumerconfigs_session.timeout.ms for details.

**Type:** int

**Default:** `45000`
### [connectors.kafkaConnector.connections.aConnectionConfiguration.record.consumeWithThreadNumber](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L5639)
     
Optional. The number of threads to be used for parallel processing of the incoming deserialized records. If set to `-1`, the number of threads will be automatically determined based on the number of available CPU cores.

**Type:** int

**Default:** `1`
### [connectors.kafkaConnector.connections.aConnectionConfiguration.record.extractionErrorStrategy](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L5760)
     
Optional but forced to `IGNORE_AND_CONTINUE` when `snapshot.mode` is set to any value other than `NONE`. The error handling strategy to be used if an error occurs while extracting data from incoming deserialized records. If set to `IGNORE_AND_CONTINUE`, the error is ignored and the processing of the record continues. If set to `FORCE_UNSUBSCRIPTION`, the processing of the record is stopped and the unsubscription of the items requested by all the Lightstreamer clients subscribed to this connection is forced.

**Type:** string

**Default:** `"IGNORE_AND_CONTINUE"`
### [connectors.kafkaConnector.connections.aConnectionConfiguration.record.keyEvaluator](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L5654)
     
Optional. Key evaluator configuration. If not specified, all settings at their defaults will be used.

**Type:** object

**Default:**

```
{"enableSchemaRegistry":false,"kvp":{"keyValueSeparator":"=","pairsSeparator":","},"localSchemaFilePathRef":null,"protobufMessageType":null,"type":"STRING"}
```
### [connectors.kafkaConnector.connections.aConnectionConfiguration.record.keyEvaluator.enableSchemaRegistry](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L5689)
     
Mandatory if `type` is set to `AVRO` or `PROTOBUF` and no local schema paths are provided. Enables the Confluent Schema Registry for validation of the key. If enabled, the reference to a Schema Registry configuration is mandatory through the `record.schemaRegistryRef` parameter.

**Type:** bool

**Default:** `false`
### [connectors.kafkaConnector.connections.aConnectionConfiguration.record.keyEvaluator.kvp](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L5699)
     
Optional but only effective if `type` is set to `KVP`. Specifies the configuration for the KVP (Key Value Pair) format.

**Type:** object

**Default:**

```
{"keyValueSeparator":"=","pairsSeparator":","}
```
### [connectors.kafkaConnector.connections.aConnectionConfiguration.record.keyEvaluator.kvp.keyValueSeparator](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L5703)
     
Optional. Specifies the symbol used to separate keys from values in a record key.

**Type:** string

**Default:** `"="`
### [connectors.kafkaConnector.connections.aConnectionConfiguration.record.keyEvaluator.kvp.pairsSeparator](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L5707)
     
Optional. Specifies the symbol used to separate multiple key-value pairs in a record key.

**Type:** string

**Default:** `","`
### [connectors.kafkaConnector.connections.aConnectionConfiguration.record.keyEvaluator.localSchemaFilePathRef](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L5682)
     
Mandatory if `type` is set to `AVRO` or `PROTOBUF` and `enableSchemaRegistry` is set to `false`. The reference to a local schema file (defined in `connectors.kafkaConnectors.localSchemaFiles`) for message validation of the key. The setting takes precedence over `enableSchemaRegistry` if the latter is set to `true`.

**Type:** string

**Default:** `nil`
### [connectors.kafkaConnector.connections.aConnectionConfiguration.record.keyEvaluator.protobufMessageType](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L5695)
     
Mandatory if `type` is set to `PROTOBUF` and a binary descriptor file is provided through `localSchemaFilePathRef`. Specifies the name of the Protobuf message type to be used for deserializing the key of a Kafka record.
Mandatory if `type` is set to `PROTOBUF` and a binary descriptor file is provided through `localSchemaFilePathRef`. Specifies the name of the Protobuf message type to be used for deserializing the key of a Kafka record.

**Type:** string

**Default:** `nil`
### [connectors.kafkaConnector.connections.aConnectionConfiguration.record.keyEvaluator.type](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L5674)
     
Optional. The format to be used to deserialize the key of a Kafka record. Possible values: - `AVRO` - `JSON` - `PROTOBUF` - `KVP` - `STRING` - `INTEGER` - `BOOLEAN` - `BYTE_ARRAY` - `BYTE_BUFFER` - `BYTES` - `DOUBLE` - `FLOAT` - `LONG` - `SHORT` - `UUID`

**Type:** string

**Default:** `"STRING"`
### [connectors.kafkaConnector.connections.aConnectionConfiguration.record.schemaRegistryRef](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L5766)
     
Mandatory if either `record.keyEvaluator` or `record.valueEvaluator` requires a Schema Registry. The reference to a Schema Registry configuration (defined in `connectors.kafkaConnector.schemaRegistries`).

**Type:** string

**Default:** `nil`
### [connectors.kafkaConnector.connections.aConnectionConfiguration.record.valueEvaluator](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L5711)
     
Optional. Value evaluator configuration. If not specified, all settings at their defaults will be used.

**Type:** object

**Default:**

```
{"enableSchemaRegistry":false,"kvp":{"keyValueSeparator":"=","pairsSeparator":","},"localSchemaFilePathRef":null,"protobufMessageType":null,"type":"STRING"}
```
### [connectors.kafkaConnector.connections.aConnectionConfiguration.record.valueEvaluator.enableSchemaRegistry](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L5731)
     
Mandatory if `type` is set to `AVRO` or `PROTOBUF` and no local schema paths are provided. Enables the Confluent Schema Registry for validation of the value. If enabled, the reference to a Schema Registry configuration is mandatory through the `record.schemaRegistryRef` parameter.

**Type:** bool

**Default:** `false`
### [connectors.kafkaConnector.connections.aConnectionConfiguration.record.valueEvaluator.kvp](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L5741)
     
Optional but only effective if `type` is set to `KVP`. Specifies the configuration for the KVP (Key Value Pair) format.

**Type:** object

**Default:**

```
{"keyValueSeparator":"=","pairsSeparator":","}
```
### [connectors.kafkaConnector.connections.aConnectionConfiguration.record.valueEvaluator.kvp.keyValueSeparator](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L5745)
     
Optional. Specifies the symbol used to separate keys from values in a record value.

**Type:** string

**Default:** `"="`
### [connectors.kafkaConnector.connections.aConnectionConfiguration.record.valueEvaluator.kvp.pairsSeparator](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L5749)
     
Optional. Specifies the symbol used to separate multiple key-value pairs in a record value.

**Type:** string

**Default:** `","`
### [connectors.kafkaConnector.connections.aConnectionConfiguration.record.valueEvaluator.localSchemaFilePathRef](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L5724)
     
Mandatory if `type` is set to `AVRO` or `PROTOBUF` and `enableSchemaRegistry` is set to `false`. The reference to a local schema file (defined in `connectors.kafkaConnectors.localSchemaFiles`) for message validation of the value. The setting takes precedence over `enableSchemaRegistry` if the latter is set to `true`.

**Type:** string

**Default:** `nil`
### [connectors.kafkaConnector.connections.aConnectionConfiguration.record.valueEvaluator.protobufMessageType](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L5737)
     
Mandatory if `type` is set to `PROTOBUF` and a binary descriptor file is provided through `localSchemaFilePathRef`. Specifies the name of the Protobuf message type to be used for deserializing the value of a Kafka record.

**Type:** string

**Default:** `nil`
### [connectors.kafkaConnector.connections.aConnectionConfiguration.record.valueEvaluator.type](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L5716)
     
Optional. The format to be used to deserialize the value of a Kafka record. See `record.keyEvaluator.type` for the list of supported formats.

**Type:** string

**Default:** `"STRING"`
### [connectors.kafkaConnector.connections.aConnectionConfiguration.routing](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L5769)
     
Mandatory. Record routings settings.

**Type:** object

**Default:**

```
{"enableTopicRegEx":false,"itemTemplates":null,"topicMappings":{"aTopicMapping":{"fromPartitions":[],"itemTemplateRefs":[],"items":[],"topic":null}}}
```
### [connectors.kafkaConnector.connections.aConnectionConfiguration.routing.enableTopicRegEx](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L5821)
     
Optional. Enables treating `connectors.kafkaConnector.routing.topicMappings.{}.topic` as a regular expression instead of a literal topic name. Not supported if `consumerMode` is set to `MANUAL`.

**Type:** bool

**Default:** `false`
### [connectors.kafkaConnector.connections.aConnectionConfiguration.routing.itemTemplates](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L5776)
     
Optional. Maps of item template expressions. Every entry in the map defines an expression composed as follows: - ITEM_PREFIX: the prefix of the item name - BINDABLE_EXPRESSIONS: a sequence of bindable extraction   expressions

**Type:** string

**Default:** `nil`
### [connectors.kafkaConnector.connections.aConnectionConfiguration.routing.topicMappings](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L5781)
     
Mandatory. Maps of Kafka topic mappings. Every entry in the map defines a topic mapping.

**Type:** object

**Default:**

```
{"aTopicMapping":{"fromPartitions":[],"itemTemplateRefs":[],"items":[],"topic":null}}
```
### [connectors.kafkaConnector.connections.aConnectionConfiguration.routing.topicMappings.aTopicMapping](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L5787)
     
At least one must be provided. Maps a Kafka topic as follows: - to one or more simple items - to one or more item templates - to any combination of the above

**Type:** object

**Default:**

```
{"fromPartitions":[],"itemTemplateRefs":[],"items":[],"topic":null}
```
### [connectors.kafkaConnector.connections.aConnectionConfiguration.routing.topicMappings.aTopicMapping.fromPartitions](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L5811)
     
Optional but only effective if `consumerMode` is set to `MANUAL`. Lists the partitions of the topic to be manually assigned to this consumer. Every entry in the list must be a valid partition number or an inclusive range (e.g. "0", "1", "2-4").

**Type:** list

**Default:** `[]`
### [connectors.kafkaConnector.connections.aConnectionConfiguration.routing.topicMappings.aTopicMapping.itemTemplateRefs](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L5802)
     
Mandatory if `items` is empty. List of item templates to which the topic must be mapped.

**Type:** list

**Default:** `[]`
### [connectors.kafkaConnector.connections.aConnectionConfiguration.routing.topicMappings.aTopicMapping.items](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L5796)
     
Mandatory if `itemTemplateRefs` is empty. List of simple items to which the topic must be mapped.

**Type:** list

**Default:** `[]`
### [connectors.kafkaConnector.connections.aConnectionConfiguration.routing.topicMappings.aTopicMapping.topic](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L5792)
     
Mandatory and unique across all topic mappings. The Kafka topic name. Example: `stock`

**Type:** string

**Default:** `nil`
### [connectors.kafkaConnector.connections.aConnectionConfiguration.snapshot](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L5882)
     
Optional. Item snapshot settings

**Type:** object

**Default:**

```
{"distinctLength":10,"maxIdleSeconds":0,"mode":"NONE"}
```
### [connectors.kafkaConnector.connections.aConnectionConfiguration.snapshot.distinctLength](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L5911)
     
Optional but only effective if `mode` is set to `DISTINCT`. The maximum idle time in seconds after which the snapshot of an item is discarded, so that the next incoming record starts a fresh one. Must be a non-negative integer; a value of `0` disables the idle check.

**Type:** int

**Default:** `10`
### [connectors.kafkaConnector.connections.aConnectionConfiguration.snapshot.maxIdleSeconds](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L5918)
     
Optional but only effective if `mode` is set to any value other than `NONE`. The maximum idle time in seconds after which the snapshot of an item is discarded, so that the next incoming record starts a fresh one. Must be a non-negative integer; a value of `0` disables the idle check.

**Type:** int

**Default:** `0`
### [connectors.kafkaConnector.connections.aConnectionConfiguration.snapshot.mode](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L5905)
     
Optional. Selects the snapshot behavior for subscribed items and, when not set to `NONE`, pins the Lightstreamer subscription Mode the connector is willing to serve. Any non-`NONE` value activates the eager pipeline: the consumer starts at adapter initialization, replays the topic from the beginning to seed the Server's item store, then transitic.mappingons to realtime tailing. Possible values: - `NONE`: Snapshot disabled. The consumer starts on the first client   client subscription and every record is delivered as a realtime   update. The subscription Mode is not constrained by the adapter. - `MERGE`: Snapshot enabled; subscription Mode pinned to MERGE. A   new subscriber receives a single snapshot event per item (the   current value), followed by realtime updates. - `DISTINCT`: Snapshot enabled; subscription Mode pinned to   DISTINCT. A new subscriber receives up to   `item.snapshot.distinct.length` snapshot events per item (the most   recent ones), followed by realtime updates. - `COMMAND`: Snapshot enabled; subscription Mode pinned to COMMAND.   A new subscriber receives all rows currently in the per-item   table. The connector synthesises the `command` field from each   record; you only map `field.key`.

**Type:** string

**Default:** `"NONE"`
### [connectors.kafkaConnector.connections.aConnectionConfiguration.sslConfig](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L5486)
     
Optional. TLS/SSL settings for the connection.

**Type:** object

**Default:**

```
{"allowCipherSuites":[],"allowProtocols":["TLSv1.2","TLSv1.3"],"enableHostnameVerification":false,"enabled":false,"keystoreRef":null,"protocol":"TLSv1.3","truststoreRef":null}
```
### [connectors.kafkaConnector.connections.aConnectionConfiguration.sslConfig.allowCipherSuites](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L5505)
     
Optional. List of enabled secure cipher suites. If not specified, all the available cipher suites in the running JVM will be used.

**Type:** list

**Default:** `[]`
### [connectors.kafkaConnector.connections.aConnectionConfiguration.sslConfig.allowProtocols](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L5498)
     
Optional. List of enabled secure communication protocols.

**Type:** list

**Default:** `["TLSv1.2","TLSv1.3"]`
### [connectors.kafkaConnector.connections.aConnectionConfiguration.sslConfig.enableHostnameVerification](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L5508)
     
Optional. Enables the hostname verification.

**Type:** bool

**Default:** `false`
### [connectors.kafkaConnector.connections.aConnectionConfiguration.sslConfig.enabled](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L5489)
     
Optional. Enables the encryption.

**Type:** bool

**Default:** `false`
### [connectors.kafkaConnector.connections.aConnectionConfiguration.sslConfig.keystoreRef](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L5520)
     
Optional. The reference to a keystore (defined in 'keystores') used if mutual TLS is enabled on Kafka brokers. See the `keystores.myServerKeystore` settings for general details on keystore configuration for the Kafka Connector.

**Type:** string

**Default:** `nil`
### [connectors.kafkaConnector.connections.aConnectionConfiguration.sslConfig.protocol](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L5495)
     
Optional. The SSL protocol to be used. Possible values: - `TLSv1.2` - `TLSv1.3`

**Type:** string

**Default:** `"TLSv1.3"`
### [connectors.kafkaConnector.connections.aConnectionConfiguration.sslConfig.truststoreRef](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L5514)
     
Optional. The reference to a keystore (defined in 'keystores') used to validate the certificates provided by the Kafka brokers. See the `keystores.myServerKeystore` settings for general details on keystore configuration for the Kafka Connector.

**Type:** string

**Default:** `nil`
### [connectors.kafkaConnector.enabled](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L5304)
     
Optional. Enables the Lightstreamer Kafka Connector.

**Type:** bool

**Default:** `false`
### [connectors.kafkaConnector.localSchemaFiles](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L5933)
     
Optional. Local schema files used for message validation.

**Type:** object

**Default:** `{"myKeySchema":null,"myValueSchema":null}`
### [connectors.kafkaConnector.localSchemaFiles.myKeySchema](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L5937)
     
Optional. The ConfigMap name and key where the local key schema file is stored.
Optional. The ConfigMap name and key where the local key schema file is stored.

**Type:** object

**Default:** `nil`
### [connectors.kafkaConnector.localSchemaFiles.myValueSchema](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L5943)
     
Optional. The ConfigMap name and key where the local value schema file is stored.
Optional. The ConfigMap name and key where the local value schema file is stored.

**Type:** object

**Default:** `nil`
### [connectors.kafkaConnector.logging](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L5358)
     
Mandatory. Logging configuration for the Kafka Connector.

**Type:** object

**Default:**

```
{"appenders":{"dailyRolling":{"fileName":"kafka-connector.log","fileNamePattern":"kafka-connector-%d{yyyy-MM-dd}.log","pattern":"[%d] [%-10c{1}] %-5p %m%n","type":"DailyRollingFile","volumeRef":null},"stdout":{"pattern":"%d|%-10c{1}|%-5p|%m%n","type":"Console"}},"loggers":{"com.lightstreamer.kafka.adapters.pub.KafkaConnectorMetadataAdapter":{"appenders":["stdout"],"level":"INFO"},"org.apache.kafka":{"appenders":["stdout"],"level":"WARN"}}}
```
### [connectors.kafkaConnector.logging.appenders](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L5363)
     
Optional. Map of appender configurations. Every entry in the map defines a specific appender configuration. Every logger must refer to one or more appenders defined here.

**Type:** object

**Default:**

```
{"dailyRolling":{"fileName":"kafka-connector.log","fileNamePattern":"kafka-connector-%d{yyyy-MM-dd}.log","pattern":"[%d] [%-10c{1}] %-5p %m%n","type":"DailyRollingFile","volumeRef":null},"stdout":{"pattern":"%d|%-10c{1}|%-5p|%m%n","type":"Console"}}
```
### [connectors.kafkaConnector.logging.appenders.dailyRolling](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L5368)
     
An appender configuration. You can use this configuration as a template to define your own appender configurations. In particular, `dailyRolling` defines a daily rolling file appender.

**Type:** object

**Default:**

```
{"fileName":"kafka-connector.log","fileNamePattern":"kafka-connector-%d{yyyy-MM-dd}.log","pattern":"[%d] [%-10c{1}] %-5p %m%n","type":"DailyRollingFile","volumeRef":null}
```
### [connectors.kafkaConnector.logging.appenders.dailyRolling.fileName](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L5383)
     
Mandatory if `type` is set to `DailyRollingFile`. The name of the log file.

**Type:** string

**Default:** `"kafka-connector.log"`
### [connectors.kafkaConnector.logging.appenders.dailyRolling.fileNamePattern](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L5387)
     
Mandatory if `type` is set to `DailyRollingFile`. The pattern to use for the log file.

**Type:** string

**Default:** `"kafka-connector-%d{yyyy-MM-dd}.log"`
### [connectors.kafkaConnector.logging.appenders.dailyRolling.pattern](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L5379)
     
Mandatory. The conversion pattern. See https://reload4j.qos.ch/apidocs/org/apache/log4j/PatternLayout.html for details.

**Type:** string

**Default:** `"[%d] [%-10c{1}] %-5p %m%n"`
### [connectors.kafkaConnector.logging.appenders.dailyRolling.type](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L5374)
     
Mandatory. The type of appender. Possible values: - `DailyRollingFile` - `Console`

**Type:** string

**Default:** `"DailyRollingFile"`
### [connectors.kafkaConnector.logging.appenders.dailyRolling.volumeRef](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L5392)
     
Optional but only effective if `type` is set to `DailyRollingFile`. The reference to a volume to use for the log file. The volume must be defined in `deployment.extraVolumes`.

**Type:** string

**Default:** `nil`
### [connectors.kafkaConnector.logging.appenders.stdout](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L5395)
     
The console appender configuration.

**Type:** object

**Default:**

```
{"pattern":"%d|%-10c{1}|%-5p|%m%n","type":"Console"}
```
### [connectors.kafkaConnector.logging.loggers](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L5401)
     
Optional. Global loggers configuration. Every entry in the map defines a logger configuration

**Type:** object

**Default:**

```
{"com.lightstreamer.kafka.adapters.pub.KafkaConnectorMetadataAdapter":{"appenders":["stdout"],"level":"INFO"},"org.apache.kafka":{"appenders":["stdout"],"level":"WARN"}}
```
### [connectors.kafkaConnector.logging.loggers."com.lightstreamer.kafka.adapters.pub.KafkaConnectorMetadataAdapter"](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L5416)
     
Logger for the default Kafka Connector Metadata Adapter implementation class.

**Type:** object

**Default:** `{"appenders":["stdout"],"level":"INFO"}`
### [connectors.kafkaConnector.logging.loggers."org.apache.kafka"](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L5404)
     
Logger for the internal official Java client activities.

**Type:** object

**Default:** `{"appenders":["stdout"],"level":"WARN"}`
### [connectors.kafkaConnector.logging.loggers."org.apache.kafka".appenders](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L5408)
     
Optional. List of references to the appenders to be used by the logger.

**Type:** list

**Default:** `["stdout"]`
### [connectors.kafkaConnector.logging.loggers."org.apache.kafka".level](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L5412)
     
Mandatory. The logger level.

**Type:** string

**Default:** `"WARN"`
### [connectors.kafkaConnector.provisioning](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L5310)
     
Mandatory. Defines the provisioning method of the Lightstreamer Kafka Connector. Either specify one of `fromPathInImage`, `fromGitHubRelease`, `fromUrl`, or `fromVolume`.

**Type:** object

**Default:**

```
{"fromGitHubRelease":null,"fromPathInImage":null,"fromUrl":null,"fromVolume":{"filePath":null,"name":null}}
```
### [connectors.kafkaConnector.provisioning.fromGitHubRelease](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L5323)
     
The Lightstreamer Kafka Connector release to download from the GitHub official repository at startup. Once downloaded, the package will be deployed to the `/deployed_adapters/kafka-connector` directory in the container. Example: "2.1.1"
The Lightstreamer Kafka Connector release to download from the GitHub official repository at startup. Once downloaded, the package will be deployed to the `/deployed_adapters/kafka-connector` directory in the container. Example: "2.1.1"

**Type:** string

**Default:** `nil`
### [connectors.kafkaConnector.provisioning.fromPathInImage](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L5316)
     
The path to the Kafka Connector deployment in the image, e.g.: `/lightstreamer/adapters/lightstreamer-kafka-connector`. At startup, the deployment folder will be mounted at `/deployed_adapters/kafka-connector` in the container.

**Type:** string

**Default:** `nil`
### [connectors.kafkaConnector.provisioning.fromUrl](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L5328)
     
The URL from which to download the Kafka Connector zip package at startup. Once downloaded, the package will be deployed to the `/deployed_adapters/kafka-connector` directory in the container.

**Type:** string

**Default:** `nil`
### [connectors.kafkaConnector.provisioning.fromVolume](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L5334)
     
The reference to a volume where the Kafka Connector zip package is stored. At startup, the package will be deployed to the `/deployed_adapters/kafka-connector` directory in the container. The volume must be defined in `deployment.extraVolumes`.

**Type:** object

**Default:** `{"filePath":null,"name":null}`
### [connectors.kafkaConnector.provisioning.fromVolume.filePath](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L5341)
     
The file path to the Kafka Connector zip package in the volume, e.g.: `/connectors/lightstreamer-kafka-connector-2.1.1.zip`.
The file path to the Kafka Connector zip package in the volume, e.g.: `/connectors/lightstreamer-kafka-connector-2.1.1.zip`.

**Type:** string

**Default:** `nil`
### [connectors.kafkaConnector.provisioning.fromVolume.name](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L5337)
     
Mandatory. The name of the volume.

**Type:** string

**Default:** `nil`
### [connectors.kafkaConnector.schemaRegistries](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L5951)
     
Optional. Map of Schema Registry definitions. Every entry in the map defines a specific Schema Registry configuration, which can then be referenced from the connector configurations through the `connection.{}.schemaRegistryRef` setting.

**Type:** object

**Default:**

```
{"mySchemaRegistry":{"azure":{"credentialsSecretRef":null},"confluent":{"basicAuthentication":{"credentialsSecretRef":null,"enabled":false},"sslConfig":{"allowCipherSuites":[],"allowProtocols":["TLSv1.2","TLSv1.3"],"enableHostnameVerification":false,"keystoreRef":null,"protocol":"TLSv1.3","truststoreRef":null}},"provider":"CONFLUENT","url":null}}
```
### [connectors.kafkaConnector.schemaRegistries.mySchemaRegistry.azure](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L6022)
     
Optional but only effective if `provider` is set to `AZURE`. Azure Schema Registry settings.

**Type:** object

**Default:** `{"credentialsSecretRef":null}`
### [connectors.kafkaConnector.schemaRegistries.mySchemaRegistry.azure.credentialsSecretRef](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L6027)
     
Mandatory. The name of the Secret containing the credentials for authentication with the Azure Schema Registry. The Secret must contain the keys `client_id`, `tenant_id`, and `client_secret`.
Mandatory. The name of the Secret containing the credentials for authentication with the Azure Schema Registry. The Secret must contain the keys `client_id`, `tenant_id`, and `client_secret`.

**Type:** string

**Default:** `nil`
### [connectors.kafkaConnector.schemaRegistries.mySchemaRegistry.confluent](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L5971)
     
Optional but only effective if `provider` is set to `CONFLUENT`. Confluent Schema Registry settings.

**Type:** object

**Default:**

```
{"basicAuthentication":{"credentialsSecretRef":null,"enabled":false},"sslConfig":{"allowCipherSuites":[],"allowProtocols":["TLSv1.2","TLSv1.3"],"enableHostnameVerification":false,"keystoreRef":null,"protocol":"TLSv1.3","truststoreRef":null}}
```
### [connectors.kafkaConnector.schemaRegistries.mySchemaRegistry.confluent.basicAuthentication](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L5975)
     
Optional. Basic HTTP authentication of a connection against the Schema Registry.

**Type:** object

**Default:** `{"credentialsSecretRef":null,"enabled":false}`
### [connectors.kafkaConnector.schemaRegistries.mySchemaRegistry.confluent.basicAuthentication.credentialsSecretRef](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L5983)
     
Mandatory if `enabled` is set to `true`. The name of the Secret containing the credentials. The Secret must contain the keys `user` and `password`.
Mandatory if `enabled` is set to `true`. The name of the Secret containing the credentials. The Secret must contain the keys `user` and `password`.

**Type:** string

**Default:** `nil`
### [connectors.kafkaConnector.schemaRegistries.mySchemaRegistry.confluent.basicAuthentication.enabled](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L5978)
     
Optional. Enables Basic HTTP authentication.

**Type:** bool

**Default:** `false`
### [connectors.kafkaConnector.schemaRegistries.mySchemaRegistry.confluent.sslConfig](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L5987)
     
Optional but effective only if the https protocol is specified in `url`. TLS/SSL settings.

**Type:** object

**Default:**

```
{"allowCipherSuites":[],"allowProtocols":["TLSv1.2","TLSv1.3"],"enableHostnameVerification":false,"keystoreRef":null,"protocol":"TLSv1.3","truststoreRef":null}
```
### [connectors.kafkaConnector.schemaRegistries.mySchemaRegistry.confluent.sslConfig.allowCipherSuites](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L6003)
     
Optional. List of enabled secure cipher suites. If not specified, all the available cipher suites in the running JVM will be used.

**Type:** list

**Default:** `[]`
### [connectors.kafkaConnector.schemaRegistries.mySchemaRegistry.confluent.sslConfig.allowProtocols](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L5996)
     
Optional. List of enabled secure communication protocols.

**Type:** list

**Default:** `["TLSv1.2","TLSv1.3"]`
### [connectors.kafkaConnector.schemaRegistries.mySchemaRegistry.confluent.sslConfig.enableHostnameVerification](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L6006)
     
Optional. Enables the hostname verification.

**Type:** bool

**Default:** `false`
### [connectors.kafkaConnector.schemaRegistries.mySchemaRegistry.confluent.sslConfig.keystoreRef](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L6018)
     
Optional. The reference to a keystore (defined in 'keystores') used if mutual TLS is enabled on the Schema Registry. See the `keystores.myKafkaConnectorKeystore` settings for general details on keystore configuration for the Kafka Connector.

**Type:** string

**Default:** `nil`
### [connectors.kafkaConnector.schemaRegistries.mySchemaRegistry.confluent.sslConfig.protocol](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L5993)
     
Optional. The SSL protocol to be used. Possible values: - `TLSv1.2`, - `TLSv1.3`

**Type:** string

**Default:** `"TLSv1.3"`
### [connectors.kafkaConnector.schemaRegistries.mySchemaRegistry.confluent.sslConfig.truststoreRef](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L6012)
     
Optional. The reference to a keystore (defined in 'keystores') used to validate the certificates provided by the Schema Registry. See the `keystores.myKafkaConnectorKeystore` settings for general details on keystore configuration for the Kafka Connector.

**Type:** string

**Default:** `nil`
### [connectors.kafkaConnector.schemaRegistries.mySchemaRegistry.provider](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L5962)
     
Optional. Specifies the Schema Registry provider to use. Possible values: - `CONFLUENT` - `AZURE`

**Type:** string

**Default:** `"CONFLUENT"`
### [connectors.kafkaConnector.schemaRegistries.mySchemaRegistry.url](https://github.com/Lightstreamer/helm-charts/blob/main/charts/lightstreamer/values.yaml#L5967)
     
Mandatory. The URL of the Schema Registry endpoint (either Confluent Schema Registry or Azure Schema Registry). Examples: `https://schema-registry:8084`, `https://my-namespace.servicebus.windows.net`.

**Type:** string

**Default:** `nil`

----------------------------------------------
Autogenerated from chart metadata using [helm-docs v1.14.2](https://github.com/norwoodj/helm-docs/releases/v1.14.2)