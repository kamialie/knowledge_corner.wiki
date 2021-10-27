[Compute services](https://docs.aws.amazon.com/whitepapers/latest/aws-overview/compute-services.html)

[Deep dive serverless](https://aws.amazon.com/getting-started/deep-dive-serverless/)

# Content

+ [EC2](#elastic-compute-cloud)
	+ [AMI](#amazon-machine-image)
	+ [Placement groups](#placement-groups)
	+ [Auto scaling](#auto-scaling-group)
	+ [Pricing models](#pricing-models)
	+ [Spot instance](#spot-instance)
	+ [CloudWatch agent](#cloudwatch-agent)
	+ [CLI](#ec2-cli)
+ [Elastic Beanstalk](#elastic-beanstalk)
+ [ECS](#elastic-container-service)
+ [Fargate](#fargate)
+ [EKS](#elastic-kubernetes-service)
+ [Lambda](#lambda)
+ [Other services](#other-services)

# Elastic Compute Cloud

Virtual machine manager.

`EC2`'s general resource configuration consists of choosing vCPUs, memory,
storage, and network. There are also extra options, such as GPU, FPGA, and
burstable.

_Fixed_ performance offers guaranteed number of vCPUs at all times (general
purpose m5 family). _Burstable_ performance (f.e. t3) provides baseline level
of vCPUs with the ability to _burst_ above the baseline - use 20% of available
power and bank the rest for future use. _Burstable_ has standard (once bank
tokens are used, falls back to baseline level) and unlimited (if no tokens are
available, charges on-demand pricing) modes of operation.

[Instance types](https://aws.amazon.com/ec2/instance-types/), [comparison tool](https://instances.vantage.sh/):
+ general purpose
+ compute optimized - batch processing, media transcoding, HPC, scientific
  modeling, machine learning, gaming servers
+ memory optimized - databases, distributed web scale cache stores, real-time
  processing of big unstructured data
+ accelerated computing (f.e. GPU, good for machine learning)
+ storage optimized - high frequency OLTP (online transaction processing)
  systems, databases, distributed file systems, data warehousing apps

Instance type naming convention (f.e. `m5.2xlarge`):
+ `m` - instance class
+ `5` - generation (AWS improves it over time)
+ `2xlarge` - size

Root device (storage) types:
+ `Instance store` - hard disk on host; all data is lost, when VM is stopped or
  terminated (ephemeral)
+ `EBS` - network drive

Tenancy option:
+ dedicated
	+ dedicated instance - your EC2 stay on host that is only used by you
	(physical host may change)
	+ dedicated host - you get physical host
+ multi-tenant

Termination protection - toggle in `Actions->Instance settings->Change
 Termination Protection` that disables the confirmation button on termination
command (extra layer, bla-bla).

To enable access to other AWS resources, attach roles with corresponding
permissions (`Actions->Instance settings->Attach/Replace IAM Role`) to VM.

`EC2 User Data` - bootstrap script (runs as root).

`EC2 Hibernate` - VM stop option, which preserves RAM (so that app on VM can
start up faster). Under the hood RAM is dumped to root `EBS` (therefore must be
encrypted). Use cases are long-running processing or services that take time to
initialize. Is not supported on all instance families.

vCPU configuration represents a thread that is running on CPU, therefore,
multiple threads can be on a single CPU, providing more vCPUs. Number of cores
and threads per core can be changed in launch configuration (see available
options).

Capacity reservation can be used to ensure availability. Billed at the time of
planned date. Requests are made per AZ. Can be combined with
`Reserved Instances` and `Savings Plan`.

### Amazon Machine Image

Customizable OS image for VM instances.

Region level resource, however, can be copied over regions.

The basic and free of charge is Amazon Linux AMI(outdated).

---

### Placement groups

Specify how instances should be launched.

Available strategies are:
+ cluster - low-latency	group in a single AZ (same hardware); best network
  performance, but high risk of simultaneous failure; can be used for BigData
  job
+ spread - each instance is placed on distinct rack; can span across multiple
  AZs with a region; max 7 instances per AZ per group; used for  critical
  applications to avoid simultaneous failure
+ partition - instances are groups as partitions that are placed on distinct
  racks; can span across multiple AZs with a region; max 7 instances per AZ per
  group; partition information is available as VM metadata; use cases are
  Kafka, Cassandra, and so on

---

### Auto scaling group

Defines min, max, and desired number of instances. Performs health checks on
each instance. Exists within one or more AZs in a single region. Works with
on-demand and spot instances. Launch template defines instance configuration.

Auto scaling types:
+ dynamic - respond to changing demand
+ predictive - scheduled spin up of the right number of instances

---

### Pricing models

| Option		| Savings	|  Use case	| Description	|
|:-------------:|:---------:|-----------|---------------|
| On-demand		| on demand	| short-term, uninterrupted workloads	| pay as you go (per second after the first minute for Linux and Windows, per hour for the rest), no payment for stopped or terminated instances	|
| Savings Plan	| up to 66% (3 year term, all upfront)	| -	| commitment to a consistent amount of compute usage of 1 or 3 year term; applied automatically, regardless of instance family, type, size, tenancy, region; also applies to `Fargate` and ` Lambda`	|
| Reserved Instances	| up to 75% (3 year term, all upfront)	| steady-state apps, f.e. databases	| standard, convertible (1 or 3 year term) or scheduled (1 year term); requires management and applies to specific instance (does not require a consistent amount of compute usage); reserved instances can be sold in the market; standard and convertible  (choose instance type and size) 	|
| Spot Instance	| up to 90%	| batch jobs, data analysis, image processing, distributed workloads	| bid if available (spare servers in an AZ), may terminate with a 2 minute notice; if bit is higher than the spot price, client pays the lower; once spot is lost, VM can be terminated, hibernated or stopped	|
| Dedicated Host| on demand, with reservation up to 70%	| compliance requirements, server-bound software licences	| physical servers with EC2 capacity fully dedicated to the client; allocated for 3 year reservation	|
| Dedicated Instance	| -			| -	| dedicated instance, but may share hardware with other instances in the same account	|

Reserved instances vs savings plan comparison:
+ [cloudhealthtech](https://www.cloudhealthtech.com/blog/reserved-instances-vs-aws-saving-plans)
+ [gorillastack](https://www.gorillastack.com/blog/cost-optimization/aws-savings-plans-reserved-instances/)

Reserved instances also offers scheduled option. _Instance size flexibility_
(applies only to Linux VMs) allows applying large VMs reservation to 2 medium
sized VMs or about 50% of extra large VM.

If `EBS` is attached, it AWS still charges for it, even if VM is stopped or
terminated. Charges also apply for any data transfer out of region.

---

### Spot instance

Spot instance is launched via `Spot request`:
+ maximum price
+ desired number of instances
+ launch specifications
+ request type
	+ one-time
	+ persistent
+ validity (from, until)

Canceling a `Spot request` does not terminate instances. First, cancel
request, then terminate associated instances.

`Spot fleet` - a set of `Spot` and, optionally `On-Demand` instances. Specify
possible launch pools: number of instances, type, OS, AZ, etc. AWS chooses best
fitting pool and launches it. `Spot block` - specify the minimum duration (1 to
6 hours). AWS launches instances, only if it is guarantied to run for that
amount of time (in rare cases can still be interrupted).

`Spot` instance allocation strategies:
+ lowest price - generally short workload, cheapest pool
+ diversified - distributed across all pools, best for long workload, great for
  availability
+ capacity optimized - pool with the optimal capacity

---

### Auto Scaling Group

Free of charge, pay only for underlying resources being launched.

Attributes:
+ Launch configuration
	+ `AMI` and instance type
	+ `EC2` User Data
	+ `EBS` volumes
	+ `Security Groups`
	+ SSH key pair
+ min/desired/max size
+ network and subnets information
+ load balancer information
+ scaling policies

Scaling can be triggered by `CloudWatch` alarms. Alarm can monitor any metrics,
f.e. average CPU (metrics are computed as average across all instances). It is
also possible to add custom metrics that application exposes, such as number of
connected users.

`ASG` rules are various metrics that can be set directly in a group, such as
average CPU, number of requests, etc. `ASG` also supports scheduled scaling.

Scaling policies:
+ dynamic
	+ target tracking - most easy for setup; f.e. set desired average CPU to
	  40% - automatically creates `CloudWatch` alarms
	+ simple - execute scaling action based on `CloudWatch` alarm; specify
	  action and capacity units or percent of the group
	+ step - similar to `simple`, but perform scaling action in steps
+ predictive - scaling based on AWS continuous forecast, which is based on
  historical metrics data. Good metric to scale on are __CPUUtilization__,
  __RequestCountPerTarget__, __Average Network In/Out__.
+ scheduled actions - change size settings on schedule

Scaling cooldown is a time period after scaling event, when `ASG` will not add
or terminate additional instance to allow metrics to stabilize. Default is 300
seconds.

Termination policies:
+ default - find AZ with most number of instances and delete the one with
  oldest launch configuration

Lifecycle hooks allow additional steps to be performed, while instance is in
_pending_ or _terminating_ state.

Launch configuration is now legacy and is getting replaced by launch template.
Configuration has to be recreated on any change, while template can be
versions, create parameter subsets to be inherited and re-used, and allows
provisioning of both `On-Demand` and `Spot` instances.

---

### CloudWatch agent

`CloudWatch` provides some default metrics for monitoring `EC2`, but agent
provides even more metrics.

+ [quick start](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/QuickStartEC2Instance.html)
+ [installation](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/install-CloudWatch-Agent-on-EC2-Instance.html)
+ [configuration](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/create-cloudwatch-agent-configuration-file-wizard.html)

```shell
# Start the agent
$ sudo /opt/aws/amazon-cloudwatch-agent/bin/amazon-cloudwatch-agent-ctl -a fetch-config -m ec2 -c file:/opt/aws/amazon-cloudwatch-agent/bin/config.json -s
```

---

### EC2 CLI

```shell
# Launch ec2
# Optional SSH key name
$ aws ec2 run-instances --subnet-id <subnet_id> --image-id <ami> --instance-type <instance_type> --key-name <key_name>

# Terminate instance
$ aws ec2 terminate-instances --instance-ids <instance_id>
```

Metadata is accessible inside an instance in the following URL. Append path to
see metadata contents. Append slash, if path is a placeholder for other paths
and values.
```shell
$ curl http://169.254.169.254/latest/meta-data/
```

# Elastic Beanstalk

Managed service that provides a platform (single interface) for deploying and
scaling web apps and services.

Client is responsible for code and configuration settings, while `Beanstalk`
manages necessary resources for deploying and running the application: capacity
adjustment, load balancing, automatic scaling, app health monitoring (free),
etc.

`Beanstalk` is free as a service - pay only for underlying resources.

Application is a collection of `Beanstalk` components with configurations.
Application version is iteration of application. Environment is a collection of
components running a particular application version (only one at a time is
possible).

Environment tiers:
+ web server environment - traditional web application with load balancer
  exposed to clients
+ worker environment - exposed `SQS` queue receives tasks, while workers
  pull them

# Elastic Container Service

Container management service.

Use cases:
+ long running apps
+ batch processing
+ microservices

Containers are defined in _task_ definition. _Tasks_ can be run individually or
as part of a _service_, which can manage multiple _tasks_ simultaneously.

_Tasks_ can be invoked by `EventBridge`.

Can be integrated with `EFS` for persistent multi-AZ shared storage.

### Launch configuration

`ECS` launch type - client manages and provisions the infrastructure (`EC2`
instances). `ECS` agent is launched on agents (use preconfigured `AMI`) and
gets registered with `ECS` cluster.

If _task_ is launch without a specific port, it is assigned a random port on
`EC2` instance. `ALB` can still forward traffic to _tasks_ in a group by
registering with a _service_ and using _dynamic port_ mapping. That means any
port must be allowed on `EC2` instance for incoming traffic from `ALB`.

`Fargate` launch type - containers are launched on the platform. Each task gets
its own unique `ENI`, thus, unique IP. For load balancing `ENI` security group
must allow traffic on exposed port for `ALB`.

---

### Security

__Instance profile__ (role) is used by `ECS` agent to make calls to `ECS`, send
container logs to `CloudWatch`, pull image from `ECR`, fetch secrets from
`Secrets Manager` or `SSM Parameter Store`.

`ECS` __Task Role__ are attached directly to task providing specific
permissions required for application. Best practice to create a separate role
for different services. Role is defined in _task definition_.

---

### Scaling

_Service_ scaling changes number of _tasks_ in the cluster. `Service CPU Usage`
`CloudWatch` metric can be used to trigger scaling - to add or remove _task_.

`EC2` launch type also provides optional `ESC Capacity Provider`, which
launches additional instances, if there are not enough resources - `EC2`
instances scaling.

---

### Rolling updates

`ECS` version update can control how much _tasks_ can be started and stopped,
and in which order. Represented with 2 settings (actual running capacity is
100%):
+ minimum healthy percent - if less than 100%, allows `ECS` terminate some
  portion of current version
+ maximum percent - indicates how many __tasks__ with the new version can be
  launched

# Fargate

Serverless platform for running containers. AWS runs containers based on
CPU/RAM requirements.

Manages server infrastructure (cluster) for ECS or EKS.

# Elastic Kubernetes service

Manager Kubernetes cluster.

Supports `EC2` and `Farget` deployment options.

# Lambda

Serverless event-driven compute service. Runs virtual functions on demand.
Pricing is based on # of request and compute time.

Use cases:
+ backend processing
+ event processing
+ stream processing
+ data processing

Supported languages:
+ Node.js
+ Python
+ Java
+ C# (.NET or Powershell)
+ Go
+ Ruby
+ Custom Runtime API (open source)

Lambda Container Image (must implement Lambda Runtime API)

Handler - `<filename_without extention>.<function_name>`

### Limits

| Component	| Maximum value	| Description	|
|:---------:|:-------------:|---------------|
| Execution time	| 15 minutes	|	|
| Memory	| 10 GB	| Minimum is 128MB with 1MB increments; increasing RAM also improves CPU and network	|
| Environment variables	| 4KB	|	|
| "Function container"	| 512MB	|  `/tmp` directory - can be used to load files at startup	|
| Deployment file size	| 50MB	| compressed .zip	|
| Concurrent executions	| 1000	| can be increased	|

Code + dependencies (uncompressed) - 250MB

---

### @Edge

Deploy function alongside `CloudFront` instead of a specific region. `Lambda`
can be used to change requests and responses of `CloudFront`:
+ viewer request - modify client's request
+ origin request - modify `CloudFront`'s request
+ origin response - modify origin's response to `CloudFront`
+ viewer response - modify `CloudFront` response to client

Use cases:
+ web site security and privacy
+ dynamic web app
+ search engine optimization (SEO)
+ intelligent routing across origins and data centers
+ real-time image transformation
+ A/B testing
+ authentication and authorization
+ user tracking and analytics

# Other services

+ [LightSail](#lightsail)

### LightSail

Preconfigured OSs, web apps, and development stacks. Popular choices are
Wordpress, Windows OS, Ubuntu, Node.js.
