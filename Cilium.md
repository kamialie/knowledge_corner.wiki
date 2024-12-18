# Cilium

+ [General](#general)
    + [Features](#features)
    + [Terminology](#terminology)
+ [Components](#components)
+ [Hubble](#hubble)
    + [Network flow](#network-flow)
+ [Observability](#observability)
+ [Installation](#installation)
+ [Links](#links)

# General

Open-source and cloud native solution for providing, securing, and observing
network connectivity between workloads. Works on top of eBPF. Was created to
solve [these challenges](https://cilium.io/blog/2018/04/24/cilium-security-for-age-of-microservices/).
Main advantage is the ability to define network, observability and security
features directly into the kernel.

## Features

+ Networking
+ Network policy
+ Encryption
+ Load balancing
+ Observability
+ Service mesh

### Networking

Cilium implements a simple flat Layer 3 network. By default an _overlay_
networking model is used; requires minimal effort for deployment, only IP
connectivity between hosts. Traffic is encapsulated for transport between
hosts. _Native_ routing is also supported, where regular routing tables on the
nodes are used to route traffic to Pods; works well in native IPv6 networks and
in conjunction with cloud network routers, or pre-existing routing daemons.

### Network policy

Network policies define which workloads are permitted to communicate with each
other. Cilium assigns an identity to a group of applications, e.g. Kubernetes
labels. This allows to avoid usage of Linux firewall rules, thus, scales better.
Cilium supports multiple network policy formats; all can be used at the same
time, but this might lead to unintended behavior.
+ standard Kubernetes NetworkPolicy (supports layer 3 and 4)
+ CiliumNetworkPolicy (supports layer 3, 4, and 7)
+ CiliumClusterwideNetworkPolicy (applies to entire cluster)

CiliumNetworkPolicy is an extension of NetworkPolicy. Additional capabilities
are (allow defining rules like "Allow HTTP GET to /foo/bar", "Require HTTP
header X-Foo: <value> in all requests"):
+ L7 HTTP policy rules, limiting Ingress and Egress to specific HTTP paths
+ Additional Layer 7 protocols, DNS, Kafka, gRPC.
+ Service name based Egress policy for internal cluster communication
+ L3/L4 Ingress/Egress using [entity matching](https://docs.cilium.io/en/latest/security/policy/language/#entities-based)
+ L3 Ingress and Egress policy using DNS FQDN matching

When L7 policy is applied and is active for any endpoint on a node, a
local-only HTTP proxy is started by Cilium, and eBPF programs are instructed to
direct incoming traffic to this proxy, so the latter can interpret and apply
policy rules. This proxy also provides L7 observability. __Path__, __Method__,
__Host__, __Headers__ can be specified to match network traffic; if omitted,
all traffic is allowed. L7 policy basically extends L4 - start with L4, then
add `rules` section to define L7 logic.

+ [Policy overview and examples](https://docs.cilium.io/en/latest/security/policy/).
+ [Visualization tool](https://networkpolicy.io/) - preexisting policies can be
  uploaded; also accepts Hubble flows.
+ [L7 examples](https://docs.cilium.io/en/stable/security/policy/language/#layer-7-examples)

Whether to write Ingress or Egress policy depends on the intent:
+ Ingress - control which pods can initiate communication with a particular
  service or endpoint
+ Egress - control what a pod can send information to

### Encryption

Cilium provides simple encryption between nodes using IPSec or WireGuard.

### Load balancing

Can fully replace kube-proxy for this purpose, and even be used as a
standalone load balancer; this feature is implemented in eBPF using hash
tables.

kube-proxy implements Kubernetes services models by adjusting iptables ruleset,
usually multiple iptables rules for each backend a service is serving; for each
added service the list of rules to be traversed grows exponentially leading to
performance issues in large clusters.

By default Cilium only handles per-packet in-cluster load balancing of
ClusterIP services, while kube-proxy handles NodePort and LoadBalancer
services, and ExternalIPs. Cilium can perform all these tasks including
HostPort allocations, if containers define them.

Cilium CLI can detect absence of kube-proxy and modify Helm template
configuration during installation.

Helm values example:
```yaml
kubeProxyReplacement: strict
k8sServiceHost: <api-server host>
k8sServicePort: <api-server port>
```

### Observability

Hubble is a dedicated network observability component of Cilium. Identity
concept is used to easily identify and filter out traffic. Includes:
+ Visibility into Layer 3/4 (IP address and port) and Layer 7 (API protocol)
+ Event monitoring, e.g. dropped packet includes a lot of metadata such as full
  label information of sender and receiver
+ Prometheus metrics
+ Graphical UI for network traffic

### Service mesh

Cilium supports both Kubernetes Ingress and Gateway API to provide fully
functional [service mesh](https://isovalent.com/blog/post/cilium-service-mesh/).

## Terminology

Cilium Endpoint is application containers that share a common IP. This is
similar to a Pod in Kubernetes, thus, Cilium Endpoint is essentially a Pod.

Cilium identity is determined by _labels_ and is unique cluster-wide. An
_endpoint_ is assigned an identity based on it's _security relevant labels_;
endpoints, which share same set of security relevant labels, will share same
identity. Unique numeric identifier is associated with each identity and is
what's used by eBPF programs and Hubble.

Security relevant labels are meaningful labels, which exclude metadata, e.g.
creation timestamp. User has to provide list of string prefixes of meaningful
label prefixes; standard behavior is `id` prefix - `id.service1`, `id.service2`.

Each agent is responsible to update eBPF maps with numeric identities relevant
to endpoints running locally bye watching relevant Kubernetes resources.

[Docs](https://docs.cilium.io/en/stable/gettingstarted/terminology/).

# Components

[Architecture](https://docs.cilium.io/en/stable/_images/cilium-arch.png).

Cilium operator (a single instance) - manages duties in the cluster, which
generally is handled once for entire cluster. Isn't part of critical path for
forwarding or network policy decision; may also be shortly unavailable.

Cilium agent (daemonset):
+ synchronize cluster state with api server
+ load eBPF programs and update eBPF maps via Linux kernel
+ fetch newly scheduled workloads from CNI plugin executable via filesystem
  socket
+ create DNS and envoy proxies
+ create Hubble gRPC services when the latter is enabled

Cilium client - part of agent daemonset, mostly used to inspect the state of
agent (client communicates via agent's REST API).

Cilium CNI plugin - installed by agent on node's filesystem; agent also
reconfigures node's CNI to make use of newly installed plugin. When required
plugin can communicate with agent via filesystem socket.

Hubble server (embedded into Cilium agent) - runs on each node and retrieves
eBPF-based visibility from Cilium. Offers gRPC service to retrieve flows and
Prometheus metrics.

Hubble relay - acts as intermediate between Hubble gRPC services and Hubble
Observers. Whenever it is enabled, Cilium agents are restarted to enable gRPC
services; Hubble Observer service and Hubble Peer service are added alongside.
Peer service allows relay to be detect new Hubble-enabled Cilium agents. Users
interact with Observer via UI and CLI.

Cilium Mesh API server (optional, when service mesh is enabled) - allows
Kubernetes services to be shared amongst multiple clusters. Deploys an etcd
key-value store in each cluster, to hold information about Cilium identities.
Also exposes a proxy service for each of these etcd stores. Cilium agents running
in any member of the same Cluster Mesh can use this service to read information
about Cilium identity state globally across the mesh. This allows to create and
access global services that span the Cluster Mesh. Once the Cilium Cluster Mesh
API service is available, Cilium agents running in any Kubernetes cluster that
is a member of the Cluster Mesh are then able to securely read from each
cluster’s etcd proxy thus gaining knowledge of Cilium identity state globally
across the mesh. This makes it possible to create global services that span the
cluster mesh.

# Hubble

Distributed network observability platform; built on top of Cilium and eBPF.

Provides answers to:
+ Service dependency and communication map - what services communicate with
  each other, how frequently, what does dependency graph look like, what HTTP
  calls were made
+ Network monitoring and alerting - is and why network communication is
  failing, is it DNS, layer 4 or layer 7
+ Application monitoring - rate of 4xx or 5xx codes for a particular service,
  latency between applications
+ Security observability - which connections have been blocked due to network
  policy, which services were accessed outside of cluster

---

### Setup

__Hubble server__ - runs on each node as part of Cilium agent operations.
Implements gRPC observer service, which provides access to network flows on a
node; implements gRPC peer service used by Hubble Relay to discover peer Hubble
servers.

__Hubble peer__ (service) - used by Hubble Relay to discover Hubble
servers.

__Hubble relay__ (deployment) - communicates and keeps consistent gRPC API
connections with Hubble server via peer service, exposes API for observability.

__Hubble relay__ (service) - used by Hubble UI, can be exposed to be used by
Hubble CLI as well.

__Hubble UI__ (deployment) - backend for UI.

__Hubble UI__ (service) - endpoint for client.

---

### CLI

To install Hubble components via CLI run `cilium hubble enable --ui`.

While inside Cilium agent container run the following command to see the flow
of events on that particular node:
```shell
$ hubble observe --follow

# Get help page describing all possible filter options
$ hubble observe --follow

# Example with from and to label arguments to filter out communication between
# particular set of pods
$ kubectl -n kube-system exec -ti pod/cilium-<hash> -c cilium-agent -- hubble observe --from-label "class=tiefighter" --to-label "class=deathstar" --verdict DROPPED --last 1 -o json
```

Hubble CLI can also be installed locally to observe cluster-wide flows.
```shell
# First hubble service should be exposed locally
$ cilium hubble port-forward &

# Verify that hubble is accessible
$ hubble status

# Sample command
$ hubble observe --to-label "class=deathstar" --verdict DROPPED --all
```

## Network flow

Similar to network packet, but designed to help to understand how the packet
_flows_ in the cluster; includes context information: where packet is coming
from, where it is going, and whether it was dropped or forwarded. Since in
Kubernetes environment IP addresses are ephemeral, _flows_ provide more durable
context information. This context information can also be exposed as labels in
Prometheus metrics.

# Encryption

Transparent encryption may be needed in a situation when network that
Kubernetes setup is running on is not trusted. PCI and HIPAA also now started
to require encryption of data transmitted between networked services. Cilium
provides this via WireGuard or IPSec (protocols that provide in-kernel
transparent traffic encryption). This only encrypts traffic inside the cluster
across nodes (external traffic or node-local communications are not affected)!
WireGuard is a lightweight virtual Private Network solution built into Linux
kernel; peer-based VPN - exchanging public keys, similar to SSH keys. IPsec is
a similar, but older FIPS-compliant solution.

[Configuration tutorial](https://isovalent.com/blog/post/tutorial-transparent-encryption-with-ipsec-and-wireguard/).

Helm values to enable encryption:
```yaml
encryption:
  enabled: true
  type: wireguard
```

Verification steps:
```shell
# Might need to restart daemonset after Helm upgrade to apply changes
$ kubectl rollout restart daemonset/cilium -n kube-system

# Verify if # of peers is consistent with number of Cilium enabled nodes
$ kubectl exec -n kube-system -ti ds/cilium -- cilium status | grep Encryption
# Also new network device is created, cilium_wg0
$ kubectl exec -n kube-system -ti ds/cilium -- ip link | grep cilium
```

# Observability

Both Cilium and Hubble can also expose Prometheus metrics (independently of
each other). Cilium provides information on how its components are operating,
while Hubble provides information on network performance and _flows_.
[Configuring metrics collection](https://docs.cilium.io/en/stable/observability/metrics/).

Cilium operator and agent Prometheus metrics are enabled via Helm chart options,
which starts embedded Prometheus server, and annotates pods for easy discovery.
Additionally a headless `cilium-agent` Kubernetes Service is defined.
[Agent exposed metrics](https://docs.cilium.io/en/stable/observability/metrics/#exported-metrics),
[Operator exposed metrics](https://docs.cilium.io/en/stable/observability/metrics/#id6).
Helm values files for enabling metrics:
```yaml
prometheus:
  enabled: true
operator:
  prometheus:
    enabled: true
```

[Hubble exposed metrics](https://docs.cilium.io/en/stable/observability/metrics/#hubble-exported-metrics).
When Hubble metrics are enabled, an annotated headless `hubble-metrics`
Kubernetes Service is also created for Prometheus discovery. Since no Hubble
metrics are enabled by default, one has to explicitly configure desired Hubble
metrics with the _flow_ context mapped to Prometheus labels. Since Hubble
provides very rich context, not all information should be mapped to labels;
and is configurable. Source and destination labels are configuration and can be
filled in with any context information that fits best in the concrete case,
e.g. `sourceContext=ip` for IP address to represent source. Additional labels
can be populated from _flow_ information using `labelContext` option.
Sample Helm values files:
```yaml
hubble:
  enabled: true
  metrics:
    enabled:
      - dns
      - drop
        # Add context information (as Prometheus labels)
        #- drop:sourceContext=pod;destinationContext=pod
      - tcp
      - flow
      - port-distribution
      - httpV2
```

# Installation

Via CLI:
```shell
# Automatically reads current kubectl context and identifies cluster info
# such as kind of cluster, components present, etc
$ cilium install

# Get status on all Cilium components
$ cilium status

# Enable UI, status can be checked with previous command
cilium hubble enable --ui

# Test the setup, expect to take at least 10 minutes, 50 minutes 3-node EKS setup
$ cilium connectivity test --request-timeout 30s --connect-timeout 10s
```

# Links
