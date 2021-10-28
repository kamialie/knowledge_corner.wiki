# Contents

+ [VPC](#virtual-private-Cloud)
	+ [ENI](#elastic-network-interface)
	+ [Monitoring](#monitoring)
	+ [Security group and ACL](#security-group-and-acl)
	+ [Endpoint](#endpoint)
	+ [Transit Gateway](#transit-gateway)
+ [VPN](#vpn)
+ [ELB](#elastic-load-balancing)
	+ [CLB](#classic-lb)
	+ [ALB](#application-lb)
	+ [ELB](#network-lb)
	+ [GLB](#gateway-lb)
+ [Routing and connection](#routing-and-connection)
	+ [EIP](#elastic-ip)
	+ [ACM](#amazon-certificate-manager)
	+ [Route 53](#route-53)
		+ [Record types](#record-types)
		+ [Routing policies](#routing-policies)
		+ [Health check](#health-check)
	+ [CloudFront](#cloudfront)
		+ [Origins](#origins)
		+ [Signed URL/Cookie](#singed-url/cookie)
		+ [Costs](#costs)
		+ [Field Level Encryption](#field-level-encryption)
	+ [Global Accelerator](#global-accelerator)
	+ [API Gateway](#api-gateway)
		+ [Endpoint types](#endpoint-types)
		+ [API types](#api-types)
		+ [Security](#security)
+ [Other services](#other-services)

# Virtual Private Cloud

[What is Amazon VPC](https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html).

AWS default `VPC`s has /16 (65536 hosts) subnet mask. Default subnets have /20
(4096 hosts) mask. `VPC` can span multiple AZs, but subnet is always mapped to
a single one. One `VPC` can have multiple and different type of gateways.

Classless Inter-Domain Routing (CIDR) is IP range based on network masks.

For public networking `Internet Gateway` must be present in the `VPC`. Custom
`VPC` doesn't come with `IGW`, thus, needs to be created by the user. Route
table should point to the `IGW`. Internet connectivity requirements:
+ `IGW` must be attached to `VPC`
+ instances must have either public or elastic IP
+ subnet route table must point to the `IGW`
+ ACL and security groups rules must be configured to allow in/out traffic

All traffic in the `VPC` traverses a route table (implied router). AWS sets the
first IP address in a subnet to the route table. Every subnet must be
associated with a route table (only one). Multiple subnets can use a single
route table.

`Virtual Private Gateway` - is used to establish VPN connection with resources
inside `VPC`.

`VPC peering` is enabling resources (instance-to-instance) from one `VPC` to
communicate with resources in another `VPC`. Possible between accounts too.
Must not have overlapping IP ranges. Inter-region peering does not support
IPv6. An instance in one `VPC` can't use `IGW`, NAT gateway, `Virtual Private
Gateway` and other peering in another `VPC`.

AZs have names and IDs. ID uniquely identifies an availability zone, while
names can differ between accounts.

`Transit VPC` sits between remote site(s) and `VPC`(s) and acts as an
intermediate `VPC`, which accepts VPN connections from remote site(s) and
forwards to the target `VPC`(s).

`VPC` connections
+ internet gateway
+ VPN
+ direct connect
+ transit gateway - connects 2 `VPC`s or on-prem network

```shell
# Query info on subnet given its CIDR block
$ aws ec2 describe-subnets --filters Name=cidr-block,Values="10.0.11.0/24"

# Create VPC
$ aws ec2 create-vpc --cidr-block <cidr_block>

# Create subet
$ aws ec2 create-subnet --vpc-id <vpc_id> --cidr-block <cidr_block> --availability-zone <availability_zone>
```

## Elastic Network Interface

Virtual network card. In AWS Management Console and in AWS documentation also
referred as `network interface`.

Can be created by the user and get attached or detached from `EC2`. Each
instance has a default _primary network interface_, which can not be detached.
One instance can have multiple `ENI`s. Security groups are actually attached to
`ENI`. `ENI` is a single AZ resource like `EC2` and subnet.

## Monitoring

Flow (5 tuple) - unidirectional stream of packets that share a common source IP
and port, destination IP and port, and protocol.

`VPC` flow logging creates one record for each flow in an approximate 10-minute
window (no real time). Log status (the last field in log entry) can be __OK__
(no problems), __NODATA__ (no traffic), __SKIPDATA__ (error, some flows weren't
logged).

Tuning includes choosing between accept or reject packet logging or both,
logging all `VPC`, subnet, or network interface traffic. Logs only show primary
private IP address of `VPC` resources. No logs are captures for DNS, DHCP, NLB,
or 169.254.196.x traffic.

Destination:
+ `CloudWatch Log Group`
+ `S3` bucket

## Security group and ACL

AWS creates default security group for new `VPC`. `SG` is locked down to a
given `VPC` it is created in.

[Security group](https://docs.aws.amazon.com/vpc/latest/userguide/VPC_SecurityGroups.html)
allows all outbound and denies all inbound traffic by default. Works at the
instance level; one instance can belong to multiple security groups. Rules are
only permissive. Rules can reference IP address or range or another `SG`. `SG`
is stateful - response traffic is allowed, if initial connection is allowed.
Good practice to maintain separate security group for SSH access. `time out`
response most likely means it is a `SG` issue, while `connection refused` means
it is an application issue. Other `SG`s can be referenced as a source when
setting a `SG` - that means instances that have that `SG` attached are
authorized to access newly created `SG`.

[Network ACL](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-network-acls.html)
(Access Control List) - optional security for `VPC` that acts as a firewall for
one or more subnets. Sits between subnet and route table. Default `ACL` allows
both inbound and outbound traffic, while custom `ACL` by default denies both
inbound and outbound traffic. Non-matching traffic is denied by explicit deny
rule. `Star` (asterisk) rule means if traffic doesn't match any other rule, it
is denied; this rule can not be removed. `ACL` is a list of numbered rules,
which are applied from lowest to highest (recommended increment is 100, so that
there is space for other rules to add later); when lower number rule is
matching, it is immediately applied, regardless of higher numbered rules. `ACL`
is stateless - responses for outbound traffic are subject to inbound rules.

Every subnet must be associated with an `ACL` (only one), if not, it is
associated with default `ACL`. `ACL` can have multiple subnets associated with
it.

It is recommended to use `SG`s for white-listing traffic and `ACL`s for
blacklisting traffic.

## Endpoint

Private connection (as opposed to internet) from `VPC` to AWS services, f.e.
`DynamoDB`. By default, traffic from resources in `VPC` to other AWS services
goes through public internet (`IGW`). By using `VPC Endpoint` costs are reduced
by eliminating egress traffic.

Create `Endpoint`:
1. select `VPC` and AWS service to connect to
2. select Route table in specified `VPC` - AWS will insert new entry to it with
  a chosen AWS service

AWS attaches a policy to `Endpoint`, which controls what actions can be
performed via that `Endpoint` (another security/permissions layer) - doesn't
not interfere or overwrite role policy attached to resources in `VPC`.

_pl_ in route table entry created by `VPC Endpoint` service stands for `prefix
lists`. View current prefix list with AWS CLI:
```shell
$ aws ec2 describe-prefix-lists
```

# VPN

Encrypted IPsec connection over internet.

Can be implemented as `Virtual Private Gateway` or `Transit gateway`.

`Virtual Private Gateway` establishes a VPN tunnel with only one `VPC` and
doesn't scale well.

## Transit gateway

`Transit Gateway` can connect `VPC`s and on-prem networks - supports `Direct
Connect`. Can also connect multiple `VPC`s together. Terminates VPN connection
- there is no need for `Virtual Private Gateway` and can be directly connected
to subnets. `Transit Gateway` route table controls traffic flow (can block
traffic as well). Supports multicast. Doesn't incur charges when there are no
attachments.

```shell
# Create a Transit Gateway
$ aws ec2 create-transit-gateway

# Attach Transit Gateway
$ aws ec2 create-transit-gateway-vpc-attachment --transit-gateway-id <transit_gateway_id> --vpc-id <vpc_id> --subnet-ids <subnet_id>
```

# Elastic Load Balancing

Managed load balancer service.

Operates on a regional level. Uses round-robin load balancing by default.

Provides:
+ spread load
+ expose single point of access
+ handle failures (healthcheck)
+ ssl termination (talks https to clients and http to backend)
+ enforce stickiness cookies
+ separate public from private traffic

Types:
+ Classic LB (2009, v1)
+ Application LB (2016, v2)
+ Network LB (2017, v2)
+ Gateway LB (2020, v2)

Load balancers (any type) have a static host name (do not resolve underlying IP).
LB 503 error indicates capacity issue or no registered targets. In connection
error event check security groups.

Integrates with `EC2`, `ECS` and `Lambda`.

SNI works with `ALB` and `NBL`.

_Connection draining_ (`CLB`) or _deregistration delay_ (`ALB`, `NLB`) allows
active connections to complete (within defined time period) before load
balancer stops sending traffic to de-registering or unhealthy target. Time
period can be set between 1 to 3600 seconds; default to 300 seconds. Can also
be disabled by setting value of 0.

---

It is possible to implement sticky session (session affinity), so that the same
client is always redirected to the same instance behind load balancer (`CLB`
and `ALB`). Implemented as a _cookie_ with an expiration date. Used to ensure
that a client doesn't lose his session data.

Application-based cookie:
+ custom - generated by target application, and can include any other custom
  attributes; cookie name must be specified for each target group, and can not
  be any of the reserved names - __AWSALB__, __AWSALBAPP__, __AWSALBTG__.
+ application - generated by load balancer, __AWSALBAPP__

Duration-based cookie - generated by load balancer, name is __AWSALB__ for
`ALB` and __AWSELB__ for `CLB`.

---

Cross-zone load balancing can be used to spread traffic evenly across all
instances in different AZs. When enabled, each node of load balancer can
forward traffic to any instance in any AZ. When disabled, each node forwards
traffic to instances in its AZ. Each node gets even share of total requests
from client - 50% for 2 AZs.

+ `ALB` - enabled by default, and can't be disabled; free of charge for inter
  AZ traffic
+ `NLB` - disabled by default, but can be enabled; pay for inter AZ traffic
+ `CLB` - disabled by default, but can be enabled; free of charge for inter AZ
  traffic

### Classic LB

Shown as deprecated and is not recommended to be used. Supports HTTP/S, TCP.
Provides HTTP or TCP based health checks, and fixed external hostname. Doesn't
support IPv6.

---

### Application LB

Layer 7 (HTTP/S) load balancer that forwards traffic to applications across
multiple instances (target groups) or multiple applications on the same machine
(containers). Supports HTTP/2 and WebSocket; IPv4 and IPv6 . Also able to
redirect HTTP to HTTPS. Client's IP is inserted as a `X-Forwarded-For` header
(also `X-Forwarded-Port` for port and `X-Forwarded-Proto` for protocol).
Provides fixed external hostname.

Target groups:
+ `EC2` instances
+ `ECS` tasks
+ `Lambda` functions
+ private IPs

Routing options:
+ URL path - `example.com/some_path`
+ hostname in URL - `one.example.com`
+ query strings and headers - `example.com/some_path?id=1`

`ALB` has it's own `SG` for controlling traffic, which can be references in
`EC2` instance's `SG`.

Great for micro-services and container-based application.

---

### Network LB

Layer 4 (TCP, UDP, TLS) high performance (millions of requests per second) and
low latency (100ms vs 400ms for ALB)load balancer. Not included in AWS free
tier.

Has one static IP per AZ set by AWS, and supports assigning `Elastic IP`
(instead of static IP by AWS).

`NLB` doesn't have a `SG`, thus, `EC2` instance's `SG` should allow access
based on IP.

Target groups:
+ `EC2` instances
+ private IPs
+ `ALB`

---

### Gateway LB

Layer 3 (IP) load balancer that forwards traffic to 3rd party network virtual
appliances before sending it to the original target. Virtual appliance could be
a firewall, Intrusion Detection and Prevention Systems (IDPS), packet
inspection, payload manipulator and so on. Appliance target group can either
drop the packet based on it's internal logic or send back to `GLB`, which in
turn will send it to original target.

Target groups:
+ `EC2` instances
+ private IPs

Uses __GENEVE__ protocol on port 6081.

# NAT

NAT device is used to provide internet access to resources in private subnet
(but prevent internet from initiating access).
+ NAT gateway (recommended)
+ NAT instance (runs as an instance in your subnet)

NAT gateway must be launched in public subnet (to have internet access) and have
an elastic IP (can be selected at launch time). Route table of private subnet
need to be updated to direct traffic to NAT gateway.

# Routing and connection

`Direct Connect` established dedicated access to AWS bypassing the internet.
Has 2 options:
+ dedicated - physical connection that terminates at `Direct Connect` location
+ hosted - "Last-mile" connection is provided by a `Direct Connect` partner

## Elastic IP

`EIP` is allocated per account and can be kept as long as it is needed. Bound
to `ENI` (which is connected to an instance) and can be moved to another `ENI`.
Only 5 per account (can be increased).

When `EIP` is assigned to an instance, its already existing public address gets
replaced. Incurs charge when not associated with running instance. AWS owned
IP address is bound to a single AWS region and can not be moved (also address
is picked randomly by AWS).

Generally bad practice, DNS resolution should be used instead.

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

# Amazon Certificate Manager

`ACM` issues TLS certificates to use with AWS services. Before issuing the
certificate, user must verify that it owns the DNS records for the domain.
Certificates are region specific.

Register a domain in `Route53`, double check hosted zones. Then go to `ACM` and
request a certificate. For domain names a good practice is to enter full domain
`example.com` and a wildcard `*.example.com` - to be able to include
`www.example.com` and custom subdomain as well. Chose DNS validation as it is
more reliable option. Once request is made, it is pending validation and
expects a custom __CNAME__ entry to be present. `Route53` can automatically
create it.

# Route 53

Fully managed and _authoritative_ (customer can update records) DNS solution
and Domain Registrar. The only AWS service with 100% availability SLA. `53`
references the traditional DNS port.

Functions:
+ domain registration
+ domain name system
+ health check for wep app
+ auto naming of service discovery

Provides both public and private (can be resolved only within VPC) hosted
zones. $0.50 per month per hosted zone.

### Record types

Supported record types:
+ A
+ AAAA
+ CNAME
+ NS
+ CAA, DS, NAPTR, PTR, SOA, TXT, SPF, SRV

Each record contains the following information/attributes:
+ domain/subdomain name (example.com)
+ record type (A, AAAA, etc)
+ value (IP address)
+ routing policy (how `Route53` should respond to queries)
+ TTL (in DNS resolvers)

__Alias__ is an extension to DNS functionality. Maps a hostname to a AWS
resource (A/AAAA). Recognizes changes in IP address. Works both for root and
non-root domains, as opposed to __CNAME__ (only for non-root). TTL is
automatically set by `Route53`. Can not be set to `EC2` DNS name. Requests are
free of charge.

---

### Routing policies

Define how `Route53` responds to DNS queries.

| Name	| Health check	| Description	| Use case	|
|:-----:|---------------|---------------|-----------|
| Simple	| not available	| typically, route to a single resource; multiple values can be specified, in which case client randomly chooses one; _alias_ should be pointed only to one AWS resource | -	|
| Weighted	| available	| (active-active redundancy) controls % of requests that goes to each target; traffic percentage is calculate by dividing target weight by sum of all weights (total doesn't have to be 100), weight of 0 means no traffic, all equal to 0 - all targets receive equal amount of traffic; DNS records must have the same name and type | load balancers in multiple regions, testing new version of application	|
| Latency	| available with fail over option	| routes to the target with lowest latency (between users and AWS region); specify which region IP belongs to, as AWS does not evaluate that | provide lowest latency to clients	|
| Failover	| mandatory for primary endpoint, optional for secondary	| (active-passive redundancy) whenever primary endpoint is not healthy, point to the secondary endpoint		| high availability	|
| Geolocation	| available	| route based on user location, specified as continent, country or US state - most precise location is selected; _default_ record must exist for non-matching requests	| website localization, restricted content distribution |
| Multiple-value	| available (used as filter to return only healthy entries)	| routing traffic to multiple resources (`Route53` returns multiple values) | client-side load balancing	|

`Geoproximity` routing is based on the location of users and resources. Allows
shifting traffic to resources based on bias - more traffic (1 to 99), less
traffic (-1 to -99). Resources can be AWS (specify region) or non-AWS
(specify longitude, latitude). Available as part of advanced feature - `Route53
Traffic Flow`.

Active-active redundancy means in normal circumstances both replicas handle
requests.

Active-passive (active-standby) redundancy means secondary replica does not
serve any user requests unless first (primary) one fails. Pilot light and warm
standby are possible architectures that implement active-passive redundancy.

---

### Health check

Health checkers are global and located outside VPC. Multiple checkers (about
15) send requests to endpoint - above 18% successful request is considered
healthy (2xx and 3xx responds).

Health checks are integrated with `CloudWatch` as metrics.

#### Endpoint

Send requests to applications, server or other AWS resources.

Configurations:
+ healthy/unhealthy threshold
+ interval - 30 or 10 seconds
+ HTTP/S or TCP
+ locations of health checkers
+ can be set up to read the received message - first 5120 bytes will be read

Firewall rules must accept incoming requests from `Route53` health checkers.

Can be used directly with `EC2`s, if no load balancer is used, or with load
balancers in multiple-regions. In general, a way to set up an automatic DNS
failover.

#### Calculated

Calculated health check combines the results of multiple health checks (up to
256) into single one. Can be combined with __OR__, __AND__ or __NOT__
operators.

It is also possible to specify how many children health checks have to pass to
make parent check pass.

#### CloudWatch alarm

Health checks can be based on `CloudWatch` alarm - when alarm is trigged,
health is considered unhealthy.

Can be used to check resources in private subnets or on-prem, since `Route53`
health checkers are located outside client `VPC` globally.

# CloudFront

Content Delivery Network (CDN) service. Traditionally supports static content
delivery, but now also supports dynamic content with intelligent caching.

Caches data closer to clients (in `Edge location` facilities). Integrates with
`Shield` and `WAF`, provides DDoS protection. Forwards original request along
with query strings and headers to the origin and caches response before sending
to the client.

Charges for retrieval and HTTP requests. Generally cheaper than `S3` fees. For
customer facing bucket deploy `CloudFront` that will get requested objects (no
associated costs for requests between `CloudFront` and `S3`) and cache them for
future requests.

### Origins

+ `S3` bucket - `CloudFront` distributes and cache files; can also be used as
  ingress to upload files to `S3`.
+ HTTP origin:
	+ `ALB` or `EC2`, `SG` must accept requests from `CloudFront` IPs.
	+ `S3` static website
	+ any other HTTP backend

`S3` can restrict access only to `CloudFront` through `OAI`, Origin Access
Identity, similar to a role.

_Multiple Origins_ feature allows routing to different origins based on path.

_Origin group_ consists of one primary and one secondary origin. Provides HA
and failover.

_Geo Restriction_ - restrict who can access distribution (country is determined
via 3rd party Geo-IP database):
+ whitelist - allow access only if a client is in one of the countries in the
  list of approved countries
+ blacklist - deny access only if a client is in one of the countries in the
  list of banned countries

---

### Signed URL/Cookie

Distribute premium shared content. Access is granted via path and can work with
any origin.

_Signed URL_ gives access to individual files, while _signed cookies_ give
access to multiple files.

Policy rules:
+ expiration date
+ IP ranges that can access it
+ _Trusted signers_ (which AWS accounts can create sign URLs)

---

### Costs

`Edge locations` have different pricing (per GB) depending on location. More
data transferred - lower the price per GB.

Number of `Edge locaitons` can be reduced for cost reduction. Configured
through Prices Classes:
+ All - all regions
+ 200 - most regions, but most expensive ones are excluded (100 + Africa and
  East)
+ 100 - least expensive regions (generally North America and Europe)

---

### Field Level Encryption

Encrypt specified fields to add extra security on top of HTTPS. Uses asymmetric
encryption. Client specifies which field(s) to encrypt (up to 10) in POST
request, which is done at `Edge location`.

---

### Examples

Provide public access to `S3` bucket through `CloudFront` distribution:
1. Create `CloudFront` Origin Access Identity
2. Create a bucket policy granting read-only access to bucket objects (object
   __CanonicalUser__ from `CloudFront` origin access identity)
	```json
	{
	    "Statement": [
	        {
	            "Effect": "Allow",
	            "Principal": {
	                "CanonicalUser": "..."
	            }
	            "Action": "s3:GetObject",
	            "Resource": "arn:aws:s3:::bucket-name/*"
	        }
	    ]
	}
	```
3. Create a distribution - specify `S3` bucket's domain, and `CloudFront`
   origin access Id

# Global Accelerator

Networking service that sends user's traffic through AWS's global network
infrastructure, improving network performance by 60%.

Utilizes `Edge locations` and uses IP based resolution instead of DNS.
Provides 2 Anycast IPv4 addresses that send traffic to the closest `Edge
Location`. Connection can be then forwarded to a resource in any AWS region.
Works with `EIP`, `EC2`, `ALB`, `NLB` - public or private. Health checks are
available.

Overall similar to `CloudFront`, thus, uses cases are:
+ non-HTTP protocol - gaming (UDP), IoT (MQTT), or voice over IP
+ static IP is required
+ instance failover (best fail-tolerance)

# API Gateway

Fully managed API management service.

Provides monitoring and metrics on API calls. Works with both `VPC` and
on-premise applications.

Key features:
+ WebSocket protocol support
+ API versioning
+ multiple environment management
+ authentication and authorization.
+ `Swagger` and Open API for import and export
+ request and response validation
+ API response caching
+ API keys
+ request throttling

Integrations:
+ `Lambda`
+ HTTP - on-prem, `ALB` and so on (rate limiting, caching, user authentication,
  etc)
+ any AWS service API

### Endpoint types

_Edge-optimized_ (default) is for global clients; requests are routed through
`Edge locations`, while API is still located (deployed) in a single region.

_Regional_ is used within one region. `CloudFront` can still be deployed
manually.

_Private_ type is only accessible from VPC via interface VPC endpoint (ENI).

---

### API types

+ HTTP
+ WebSocket
+ REST API
+ REST API private

---

### Security

_IAM Permissions_ - authorization policy is attached to user/group in AWS.
Leverages __Sig v4__ (credentials are placed in header). Works only for
identities already in AWS. Provides both authentication and authorization.
Request flow:
1. client accesses `API Gateway`
2. `API Gateway` contacts `IAM` and verifies received policy
3. `IAM` returns associated policy
4. based on policy `API Gateway` forwards request to backend

_Lambda Authorizer_ (formerly _Custom Authorizers_) - uses `Lambda` function to
validate token that is passed in request header. Function must return `IAM`
policy. Result of authentication can be cached. Helps to use OAuth, SAML or
other 3rd party type of authentication. Provides both authentication and
authorization. There are associated costs with each `Lambda` invocation.
Request flow:
1. client accesses `API Gateway` (along with token)
2. `API Gateway` invokes `Lambda` function
3. function verifies the token and returned associated `IAM` policy
4. based on policy `API Gateway` forwards request to backend

_Cognito User Pools_ - user is automatically verified by `Cognito`. Only
authenticates a user, but doesn't provide authorization. Request flow:
1. client accesses `Cognito` and receives a token
2. client accesses `API Gateway` (along with token)
3. `API Gateway` contacts `Cognito` to verify token, and forwards request to
   backend
4. backend must implement authorization

# Other services

+ [AWS Outposts](aws-outposts)
+ [Edge locations](edge-locations)

### AWS Outposts

Fully operational mini region inside customer's site.

---

### Edge locations

Also called `AWS Point of Presence`.

Global network of servers outside of regions. `CloudFront`, `Route53`, and
`Global Accelerator` leverage `Edge locations`.

`API Gateway` also can use `Edge location` alongside `Lambda at Edge`.
