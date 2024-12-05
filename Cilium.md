# Cilium

Open-source and cloud native solution for providing, securing, and observing
network connectivity between workloads. Works on top of eBPF. Was created to
solve [these challenges](https://cilium.io/blog/2018/04/24/cilium-security-for-age-of-microservices/).
Main advantage is the ability to define network, observability and security
features directly into the kernel.

Capabilities:
+ Networking

### Networking

Cilium implements a simple flat Layer 3 network. By default an _overlay_
networking model is used; requires minimal effort for deployment, only IP
connectivity between hosts. Traffic is encapsulated for transport between
hosts. _Native_ routing is also supported, where regular routing tables on the
nodes are used to route traffic to Pods; works well in native IPv6 networks and
in conjunction with cloud network routers, or pre-existing routing daemons.

### Network policy

Network policies define which workloads are permitted to communicate with each
other. Cilium can utilize Kubernetes NetworkPolicies, or its own enhanced
CiliumNetworkPolicy.

Cilium assigns an identity to a group of applications, e.g. Kubernetes labels.
This allows to avoid usage of Linux firewall rules, thus, scales better.

Cilium can also secure Layer 7 (HTTP, gRPC, Kafka), providing network policy
conditions, such as "Allow HTTP GET to /foo/bar", "Require HTTP header X-Foo:
<value> in all requests".

### Encryption

Cilium provides simple encryption between nodes using IPSec or WireGuard.

### Load balancing

Can fully replace kube-proxy for this purpose, and even be used as a
standalone load balancer; this feature is implemented in eBPF using hash
tables.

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
