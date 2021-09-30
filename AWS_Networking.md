# Contents

+ [VPC](#virtual-private-Cloud)
	+ [Monitoring](#monitoring)
	+ [Security group and ACL](#security-group-and-acl)
+ [VPN](#vpn)
+ [ELB](#elastic-load-balancing)
+ [Routing and connection](#routing-and-connection)
	+ [EIP](#elastic-ip)
	+ [ACM](#amazon-certificate-manager)
	+ [Route 53](#route-53)
+ [Other services](#other-services)

The goal is to minimuze latency and maximize throughput.

VPC endpoint - connect AWS resources outside given VPC directly to this VPC
using private networks

Local zone - located in a big city and connected to the nearest region. User is
provided with a subset of services that are available in a normal AZ (EC2, EBS,
RDS). Client can also use Direct Connect or include Local zone resources in an
existing VPC.

Reasons to choose different region:
+ laws and regulations
+ user localtion
+ data location
+ cost (different regions may have different costs - good idea to spin up test
  environment in a less expensive region)

An instance exists in one availability zones and can not be moved.

Redundancy is achived by having instances in multiple subnets in different
zones.

# Virtual Private Cloud

[What is Amazon VPC](https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html).

AWS default `VPC`s has /16 (65536 hosts) subnet mask. Default subnets have /20
(4096 hosts) mask. `VPC` can span multiple availability zones, but subnet is
always mapped to a single one. Subnets are required to launch resources on the
VPC. One `VPC` can have multiple and different type of gateways.

Classless Inter-Domain Routing (CIDR) is simply an IP range based on masks.

For public networking Internet Gateway must be present in the VPC. Custom `VPC`
doesn't come with internet gateway, thus, needs to be created by the user. Route
table should point to the internet gateway. IGW requirements:
+ internet gateway must be attached to VPC
+ instances must have either public or elastic IP
+ subnet route table must point to the internet gateway
+ network access control and security groups rules must be configured to allow
in/out traffic

All traffic in the VPC traverses a route table (implied router). AWS sets the
first IP address in a subnet to the route table. Multiple subnets can use a
signle route table.

Every subnet must be associated with a route table (only one); route table can
have multiple subnets associated with it. Every subnet must be associated with
an `ACL` (only one), if not, it is associated with default `ACL`. `ACL` can have
multiple subnets associated with it.

`Virtual private gateway` - is used to establish VPN connection with resources
inside VPC.

`VPC peering` is enabling resources (instance-to-instance) from one VPC to
communicate with another VPC. Possible between accounts too. Must not have
overlapping IP ranges. Inter-region peering does not support IPv6. An instance
in one VPC can't use the Internet gateway, NAT gateway, virtual private gateway
and other peering in another VPC.

Availability zones have names and IDs. ID uniquely identifies an availability
zone, while names can differ between accounts.

`VPN` - creates an encrypted tunnel into `VPC`. Can be used to connect data
center or individual machines.
+ site-to-site - provide customer side and AWS side gateway addresses.
+ client

Transit VPC sits between remote site(s) and VPC(s) and acts as an intermediate
VPC, which accepts VPN connections from remote site(s) and forwards to the
target VPC(s).

Elastic Network Interface (ENI) represents a virtual network card. In AWS
Management Console and in AWS documentation refered as network interface. Can
be created by the user and attached or detached from EC2. Each instance has a
default _primary network interface_, which can not be detached. One instance can
have multiple ENIs. Security groups are actually attached to ENI. Is a single
AZ resource, as well as EC2 and subnet.

VPC connections
+ internet gateway
+ VPN
+ direct connect
+ transit gateway - connects 2 VPCs or on-prem network

```shell
# Query info on subnet given its CIDR block
$ aws ec2 describe-subnets --filters Name=cidr-block,Values="10.0.11.0/24"

# Create VPC
$ aws ec2 create-vpc --cidr-block <cidr_block>

# Create subet
$ aws ec2 create-subnet --vpc-id <vpc_id> --cidr-block <cidr_block> --availability-zone <availability_zone>
```

## Monitoring

Flow (5 tuple) - unidirectional stream of packets that share a common source IP
and port, destination IP and port, and protocol.

VPC flow logging creates one record for each flow in an approximate 10-minute
window (no real time). Log status (the last field in log entry) can be __OK__
(no problems), __NODATA__ (no traffic), __SKIPDATA__ (error, some flows weren't
logged).

Tuning includes choosing between accept or reject packet logging or both,
logging all VPC, subnet, or network interface traffic. Logs only show primary
private IP address of VPC resources. No logs are captures for DNS, DHCP, NLB,
or 169.254.196.x traffic.

Destination:
+ CloudWatch log group
+ S3 bucket

## Security group and ACL

AWS creates default security group for new VPC.

[Security group](https://docs.aws.amazon.com/vpc/latest/userguide/VPC_SecurityGroups.html)
allows all outbound and denies all inbound traffic by default. Works at the
instance level; one instance can belong to multiple security groups. Rules are
only permissive. `SG` are stateful (response traffic for outbound request is
always allowed, regardless of inbound rules). Good practice to maintain separate
security group for SSH access. `time out` response most likely means it is a
`SG` issue, while `connection refused` means it is an application issue. Other
`SG`s can be referenced as a source when setting a `SG` - that means instances
that have that `SG` attached are authorized to access newly created `SG`.

[Network ACL](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-network-acls.html)
(Access Control List) - optional security for VPC that acts as a
firewall for one or more subnets. Sits between subnet and route table. Default
`ACL` allows both inbound and outbound traffic, while custom `ACL` by default
denies both inbound and outbound traffic. Non-matching traffic is denied by
explicit deny rule. `Star` (asterisk) rule means if traffic doesn't match any
other rule, it is denied; this rule can not be removed. `ACL` is a list of
numbered rules, which are applied from lowest to highest (recommended increment
is 100, so that there is space for other rules to add later); when lower number
rule is matching, it is immediately applied, regardless of higher numbered
rules. `ACL` is stateless - responses for outbound traffic are subject to
inbound rules.

It is recommended to use `SG`s for white-listing traffic and `ACL`s for
blacklisting traffic.

# VPN

Encrypted IPsec connection over internet.

Can be implemented as Virtual private gateway or Transit gateway.

Virtual private gateway establishes a VPN tunnel with only one VPC and doesn't
scale well.

Transit gateway can connect VPCs and on-prem networks - supports `Direct
Connect`. Can also connect multiple VPCs together. Terminates VPN connection -
there is no need for Virtual private gateway and can be directly connected to
subnets. Transit gateway route table control traffic flow (can block traffic as
well). Supports multicast. Doesn't incur charges when there are no
attachements.

```shell
# Create a Transit Gateway
$ aws ec2 create-transit-gateway

# Attach Transit Gateway
$ aws ec2 create-transit-gateway-vpc-attachment --transit-gateway-id <transit_gateway_id> --vpc-id <vpc_id> --subnet-ids <subnet_id>
```

## Transit gateway

# Elastic Load Balancing

Operates on a regional level. Uses round-robin load balancing by default.

Provides:
+ spread load
+ expose single point of access
+ handle failures (healthcheck)
+ ssl termination (talks https to clients and http to backend)
+ enforce stickiness cookies
+ separate public from private traffic

types:
+ Classic LB (2009, v1)
+ Application LB (2016, v2)
+ Network LB (2017, v2)

Application LB (layer 7) allows to load balance multiple HTTP applications across
machines (target groups) or multiple applications on the same  machine
(containers). Load balancing can be done based on route or hostname in URL.
Great for micro-services and container-based application. ALB supports HTTP/S and
websocket protocols. Applications don't see real IP of the client, it is rather
inserted as a `X-Forwarded-For` header.

Network LB (layer 4) forwards TCP traffic, support for elastic IP, highest
performance.

Load balancers (any type) have a static host name (do not resolve underlying IP).
LB 503 error indicates capacity issue or no registered targets. At connection
error check security groups.

Integrates with `EC2`, `ECS` and `Lambda`.

# NAT

NAT device is used to provide internet access to resources in private subnet
(but prevent internet from initiating access).
+ NAT gateway (recommended)
+ NAT instance (runs as an instance in your subnet)

NAT gateway must be launched in public subnet (to have internet access) and have
an elastic IP (can be selected at launch time). Then update route table of
private subnet to direct traffic to NAT gateway.

# Routing and connection

`Direct Connect` established dedicated access to AWS bypassing the internet.
Has 2 options:
+ dedicated - physical connection that terminates at `Direct Connect` location
+ hosted - "Last-mile" connection is provided by a `Direct Connect` partner


`Global Accelerator` - networking service that sends your user's traffic
through AWS's global network infrastructure, improving network performance by
60%. Utilizes `Edge locations` and uses IP based resolution instead of DNS.
Provides 2 anycast IPv4 addresses that aren't tied to any AWS region.
Connection to Global accelerator then can be forwarded to resource in any AWS
region. Overall similar to `CloudFront`, thus, uses cases are:
+ non-HTTP protocol
+ static IP is required
+ instance failover (best fail-tolerance)

## Elastic IP

EIP is allocated per account and can be kept as long as it is needed. Bound to
ENI (which is connected to an instance) and can be moved to another ENI.

When EIP is assigned to an instance, its already existing public address gets
replaced. Incures charge when not associated with running instance.

| Amazon owned	| Customer owned	|
|---------------|-------------------|
| Bound to AWS region (can not be moved)	| Customer brings in address (BYOIP) |
| AWS picks an address	| Customer picks any address	|

```shell
# List existing addresses
$ aws ec2 describe-addresses
# Create EIP
# Outputs AllocationID among other info
$ aws ec2 allocate-address

# Release EIP
# No output implies success
$ aws ec2 releaes-address --allocation-id <allocation_id>

# Associate with ec2
$ aws ec2 associate-address --instance-id <instance_id> --allocation-id <allocation_id>
```

## Amazon Certificate Manager

ACM issues TLS certificates to use with AWS services. Before issuing the
certificate, user must verify that it owns the DNS records for the domain.
Certificates are region specific.

Register a domain in Route53, double check hosted zones. Then go to ACM and
request a certificate. For domain names a good practice is to enter full domain
`example.com` and a wildcard `*.example.com` - to be able to include
`www.example.com` and custom subdomain as well. Chose DNS validation as it is
more reliable option. Once request is made it is pending validation and expects
a custom CNAME entry to be present. Route53 can automatically create it.

## Route 53

AWS DNS solution. Also provides private DNS.

Able to control traffic flow.
+ latency routing (to the region with lowest latency)
+ geographical routing (to the nearest region)
+ health based routing
+ round robin routing

Functions:
+ domain registration
+ domain name system
+ health check for wep app
+ auto naming of service discovery

Active-active redundancy means in normal circumstances both replicas handle
requests. Weighted resource records are used to distribute traffic between
multiple sets based on record's weight.

Active-passive (active-standby) redundancy means secondary replica does not
serve any user requests unless first (primary) one fails. Pilot light and warm
standby are possible architectures that implement active-passive redundancy.

Create a record set:
1. Route53 -> Hosted zones -> Select hosted zone -> Create record
2. Select alias and choose the desired service (Load Balancer might take some
   time to pop up)
3. Redundancy strategy, select routing policy
	+ Weighted (active-active) - assign weight for each record
	+ Failover (active-passise) - assign primary and secondary records

Route53 health checks can be assign directly to endpoints (EC2) when no load
balancer is used to ensure that given instance is healthy.

# Other services

+ [API Gateway](api-gateway)
+ [AWS Outposts](aws-outposts)
+ [CloudFront](cloudfront)
+ [Edge locations](edge-locations)

### API Gateway
Fully managed API management service.

Provides monitoring and metrics on API calls; supports both `VPC` and
on-premise private applications.

---

### AWS Outposts

Fully operational mini region inside customer's building.

---

### CloudFront

Content Delivery Network (CDN) service.

Caches data closer to customers (in `Edge location` facilities). Edge locations
also run `Route 53` (DNS service).

---

### Edge locations

Global network of servers outside of regions used to support content delivery
(AWS CloudFront). Traditionally support static content delivery, but now also
dynamic content with intelligent caching. It is also possible to restrict
delivery of content to certain areas.

Lambda at edge.
