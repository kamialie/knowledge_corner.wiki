[Compute services](https://docs.aws.amazon.com/whitepapers/latest/aws-overview/compute-services.html)

[Deep dive serverless](https://aws.amazon.com/getting-started/deep-dive-serverless/)

# Content

+ [EC2](#elastic-compute-cloud)
	+ [AMI](#amazon-machine-image)
	+ [Placement groups](#placement-groups)
	+ [Pricing models](#pricing-models)
	+ [Spot instance](#spot-instance)
	+ [ASG](#auto-scaling-group)
	+ [CLI](#ec2-cli)
+ [Elastic Beanstalk](#elastic-beanstalk)
+ [ECS](#elastic-container-service)
+ [Fargate](#fargate)
+ [EKS](#elastic-kubernetes-service)
+ [ECR](#elastic-container-registry)
+ [Lambda](#lambda)
+ [Other services](#other-services)

# Elastic Compute Cloud

Virtual machine manager.

_Fixed_ performance offers guaranteed number of vCPUs at all times (general
purpose m5 family). _Burstable_ performance (f.e. t3) provides baseline level
of vCPUs with the ability to _burst_ above the baseline - use 20% of available
power and bank the rest for future use. _Burstable_ has standard (once bank
tokens are used, falls back to baseline level) and unlimited (if no tokens are
available, charges on-demand pricing) modes of operation.

[Instance types](https://aws.amazon.com/ec2/instance-types/) ([comparison tool](https://instances.vantage.sh/)):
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
	+ dedicated instance - VM stays on host that is only used by you (physical
	  host may change)
	+ dedicated host - physical host is reserved
+ multi-tenant

`EC2 User Data` - bootstrap script (runs as root).

`EC2 Hibernate` - stop option, which preserves RAM (so that app on VM can start
up faster). Requires root volume to be `EBS`. Dumps RAM to root volume, which,
therefore, must be encrypted. Use cases are long-running processing or services
that take time to initialize. Not supported on all instance families.

vCPU configuration represents a thread that is running on CPU, therefore,
multiple threads can be on a single CPU, providing more vCPUs. Number of cores
and threads per core can be changed in launch configuration (see available
options).

Capacity reservation can be used to ensure availability. Billed at the time of
planned date. Requests are made per AZ. Can be combined with
`Reserved Instances` and `Savings Plan`.

`EC2 Enhanced Networking` (SR-IOV) can be used to get higher bandwidth, higher
PPS, and lower latency. Best current option is to use `Elastic Network
Adapter` (up to 100Gpbs). `Elastic Fiber Adapter` gives even better
performance, but works only with Linux (actually bypasses OS for connections) -
good use for tightly coupled workloads.

`Batch` service runs and manages multi-node parallel jobs.

`Compute Optimizer` analyzes (machine learning) historical utilization data and
provides recommendations on performance improvement and cost reductions.

Instance Metadata (IMDS) allows EC2 instance to learn about itself without
using an IAM Role at `http://169.254.169.254/latest/meta-data`. Both metadata
and userdata (launch script) are available. IMDSv1 is accessing the endpoint
directly, while IMDSv2 (default in 2023) requires additional steps:
+ Get session token
    ```shell
    TOKEN=`curl -X PUT "http://169.254.269.254/latest/api/token" -H "X-aws-ec2-metadata-token-ttl-seconds: 21600"
    ```
+ User requested token in IMDS requests:
    ```shell
    curl -X PUT "http://169.254.269.254/latest/metadata/profile" -H "X-aws-ec2-metadata-token: $TOKEN"
    ```

### Amazon Machine Image

Customizable OS image for VM instances. Region level resource, however, can be
copied over regions.

The basic and free of charge is Amazon Linux 2 AMI. Can be downloaded as a VM
(iso format) to run on VM software, such as VMWare, Hyper-v, etc, on-prem.
Custom VM can also be imported to run on `EC2` or be saved for DR.

---

### Placement groups

Specify how instances should be launched.

Available strategies are:
+ cluster - low-latency	group in a single AZ (same hardware); best network
  performance, but high risk of simultaneous failure; can be used for BigData
  job
+ spread - each instance is placed on distinct rack; can span across multiple
  AZs within a region; max 7 instances per AZ per group; used for  critical
  applications to avoid simultaneous failure
+ partition - instances are grouped as partitions that are placed on distinct
  racks; can span across multiple AZs within a region; max 7 instances per AZ
  per group; partition information is available as VM metadata; use cases are
  Kafka, Cassandra, and so on

---

### Pricing models

| Option		| Savings	|  Use case	| Description	|
|:-------------:|:---------:|-----------|---------------|
| On-demand		| on demand	| short-term, uninterrupted workloads	| pay as you go (per second after the first minute for Linux and Windows, per hour for the rest), no payment for stopped or terminated instances	|
| Compute Savings Plan	| up to 66% (3 year term, all upfront)	| -	| commitment to a consistent amount of compute usage of 1 or 3 year term; applied automatically, regardless of instance family, type, size, tenancy, region; also applies to `Fargate` and ` Lambda`	|
| EC2 Savings Plan	| up to 72% (3 year term, all upfront)	| -	| commitment to usage of individual instance family in a region regarding of AZ, size, OS or tenancy |
| Reserved Instances	| up to 75% (3 year term, all upfront)	| steady-state apps, f.e. databases	| standard, convertible (1 or 3 year term) or scheduled (1 year term); requires management and applies to specific instance (does not require a consistent amount of compute usage); reserved instances can be sold in the market; standard or convertible (be able to change instance type and size); applies to specific region 	|
| Spot Instance	| up to 90%	| batch jobs, data analysis, image processing, distributed workloads	| bid if available (spare servers in AZ), may terminate with a 2 minute notice; if bit is higher than the spot price, client pays the lower; once spot is lost, VM can be terminated, hibernated or stopped	|
| Dedicated Host| on demand, with reservation up to 70%	| compliance requirements, server-bound software licences	| physical servers with `EC2` capacity fully dedicated to the client; 3 year reservation is available	|
| Dedicated Instance	| -			| -	| dedicated instance, but may share hardware with other instances in the same account	|

Reserved instances vs savings plan comparison:
+ [cloudhealthtech](https://www.cloudhealthtech.com/blog/reserved-instances-vs-aws-saving-plans)
+ [gorillastack](https://www.gorillastack.com/blog/cost-optimization/aws-savings-plans-reserved-instances/)

_Instance size flexibility_ (applies only to Linux VMs) allows applying large
VMs reservation to 2 medium sized VMs or about 50% of extra large VM.

If `EBS` is attached, and VM is stopped or terminated, AWS still charges for
it. Charges also apply for any data transfer out of region.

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
6 hours). AWS launches instances, only if it is guarantied to run for specified
amount of time (in rare cases can still be interrupted).

`Spot` instance allocation strategies:
+ lowest price - generally short workload, cheapest pool
+ diversified - distributed across all pools, best for long workload, great for
  availability
+ capacity optimized - pool with the optimal capacity

---

### Auto Scaling Group

Defines min, max, and desired number of instances. Performs health checks on
each instance. Exists within one or more AZs in a single region. Works with
on-demand and spot instances. Launch template defines instance configuration.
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
average CPU, number of requests, etc.

Scaling policies:
+ dynamic
	+ target tracking (easiest for setup) - set selected metric to desired
      value, e.g. average CPU to 40%; automatically creates `CloudWatch` alarms
	+ simple - execute scaling action based on custom `CloudWatch` alarm.
      Specify action and capacity units or percent of the group
	+ step - similar to `simple`, but perform scaling action in steps
+ predictive - scaling based on AWS continuous forecast, which is based on
  historical metrics data. Good metric to scale on are __CPUUtilization__,
  __RequestCountPerTarget__, __Average Network In/Out__.
+ scheduled actions - change size settings on schedule

_Scaling cooldown_ is a time period after scaling event, when `ASG` will not
add or terminate additional instances to allow metrics to stabilize. Default is
300 seconds.

Termination policies:
+ default - find AZ with most number of instances and delete the one with
  oldest launch configuration

Lifecycle hooks allow additional steps to be performed, while instance is in
_pending_ or _terminating_ state.

_Launch configuration_ is now legacy and is getting replaced by _launch
template_. Configuration has to be recreated on any change, while template can
have versions, create parameter subsets to be inherited and re-used, and allows
provisioning of both `On-Demand` and `Spot` instances.

_Instance Refresh_ replaces running instances with new ones (e.g. new version
of _launch template_). Minimum healthy percentage setting specifies how many
instances must be running at any point in time, warm-up time setting specifies
how long to wait before assuming new instance is in ready state.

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
scaling web apps and services. Free of charge - pay only for underlying
resources. Supports applications written in Java, PHP, Python, Ruby, Go, .NET,
and Node.js. Also supports Packer Builder, single, multi-container or
preconfigured Docker; even custom platform (advanced).

Client is responsible for code and configuration settings, while `Beanstalk`
manages necessary resources for deploying and running the application: capacity
adjustment, load balancing, automatic scaling, app health monitoring (free), S3
buckets, RDS, etc.

_Application_ is a collection of `Beanstalk` components with configurations.
_Application version_ is iteration of application. _Environment_ is a
collection of components running a particular _application version_ (only one
at a time is possible).

Environment tiers:
+ web server environment - traditional web application with load balancer
  exposed to clients
+ worker environment - exposed `SQS` queue receives tasks, while workers
  pull them

Worker environment can also run jobs on schedule. Requires `cron.yaml` file in
the root directory to define schedule. More on
[worker environment](https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/using-features-managing-env-tiers.html).

RDS can be deployed as part of `Beanstalk` or separately. First option is
useful for testing and quick deployment, because database will be deleted as
part of `Beanstalk` environment. Production setup mostly deploys database
separately. For external RDS deployment additional configuration must be
supplied/specified, e.g. security group rules and connection string
information (environment properties).

Docker integration allows deploying Docker container either to a single EC2
instances or `ECS` cluster.

`Elastic Beanstalk Cloning` feature allows quickly creating a duplicate
environment (primary use is testing).

### Deployment options

[Documentation summary](https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/using-features.deploy-existing-version.html).

| Strategy Name | Description   |
|:--------------|---------------|
| All at once   | Deploy to all hosts concurrently  |
| Rolling       | Deploy new version in batches     |
| Rolling with additional batch | Deploy new version in additional batch of instances, thus, maintaining full capacity   |
| Immutable     | Deploy new version on new set of hosts before deleting old ones. Fits best mission critical production systems    |
| Traffic splitting | Perform Immutable deployment, and direct percentage of traffic to new deployment. Enables canary testing  |

Deployment modes:
+ single instance - includes a single EC2 instance with Elastic IP and optional
  RDS database
+ HA with load balancer - includes all components for production deployment -
  load balancer, HA RDS, ASG across multiple AZs

---

### Customize environment

Use _Buildfile_, _Procfile_ and/or _platform hooks_ to configure and run custom
code during provisioning.

Buildfile is used for commands that run for short period and exit upon
completion. Should be placed in the root directory and follow the format
`<process_name>:<command>`, e.g. `make: ./build.sh`.

Procfile is used for long-running processes, e.g. your application. Location
and format is same as for Buildfile. Specified commands are run continuously,
are being monitored and restarted if process terminates.

Platform hooks are used for running custom scripts during specified stage of
EC2 provisioning process. Depending on the stage, files must be placed in
different directory:
+ `.platform/hooks/prebuild` - before configuring and setting up application
  and web server
+ `.platform/hooks/predeploy` - after configuring and setting up application
  and web server, but before their deployment
+ `.platform/hooks/postdeploy` - after application has been deployed

---

### Beanstalk Lifecycle Policy

Beanstalk can store at most 1000 application versions per account. Lifecycle
policy is used for removing old versions - based on time or space (too many
versions). A separate option can still keep the bundle in S3 for recovery.

---

### Beanstalk Extensions

All parameters set in UI can be configured via code - `.ebextensions`
directory. Config file supports JSON and YAML, file extension must be
`.config`. Can also contain CloudFormation resources to provision any
additional AWS resources.

# Elastic Container Service

Container management service.

Use cases:
+ long running apps
+ batch processing
+ microservices

Containers are defined in [task definition](#task-definition). _Tasks_ can be
run individually or as part of a _service_, which can manage multiple _tasks_
simultaneously.  _Tasks_ can be invoked by `EventBridge`.

Can be integrated with `EFS` for persistent multi-AZ shared storage.

## Launch configuration

`ECS` launch type - client manages and provisions the infrastructure (`EC2`
instances). `ECS` agent is launched on agents (uses preconfigured `AMI`) and
gets registered with `ECS` cluster.

If _task_ is launched without a specific port, it is assigned a random port on
`EC2` instance. `ALB` can still forward traffic to _tasks_ in a group by
registering with a _service_ and using _dynamic port_ mapping. That means any
port must be allowed on `EC2` instance for incoming traffic from `ALB`.

`Fargate` launch type - containers are launched on the platform. Each _task_
gets its own unique `ENI`, thus, unique IP. For load balancing `ENI` security
group must allow traffic on exposed port for `ALB`.

## Task definition

Up to 10 containers can be defined in a single task definition.

Metadata in JSON format that describes how to run a Docker container.
+ image name
+ port binding (container and optionally host binding for EC2 launch type)
+ memory, CPU requirements
+ environment variables
+ network info
+ IAM role
+ logging configuration

If host port mapping is skipped, Dynamic Host Port mapping is assigned. ALB
still finds the correct port due to integration.

Data Volumes (Bind Volumes) is a way to share storage between multiple
containers. EC2 Tasks use EC2 storage, and, therefore, tied to EC2 lifecycle.
Fargate Tasks use ephemeral storage, which is tied to containers using them.

## Task placement

Defines where to place new tasks based on available CPU, memory and ports.
Works only with EC2 launch configuration.

Task scheduling follows the process below (in the same order):
1. Identify instances that satisfy CPU, memory and ports requirements
2. Identify instances that satisfy _task placement constraints_
3. Identify instances that satisfy _task placement strategy

Task placement strategies:
+ Binpack - least available CPU and memory; helps minimizing number of
  instances in use
+ Random
+ Spread - place tasks evenly based on specific value - instanceId, AZ, etc

Task placement constraints:
+ distinctInstance - place each task on different container instance
+ memberOf - place task on instances that satisfy an expression (Cluster Query
  Language)

## Security

_Instance profile_ (role) is used by `ECS` agent to make calls to `ECS`, send
container logs to `CloudWatch`, pull images from `ECR`, fetch secrets from
`Secrets Manager` or `SSM Parameter Store`.

`ECS` _Task Role_ is attached directly to the task providing specific
permissions required for application. Best practice is to create a separate
_role_ for each service. _Role_ is defined in _task definition_.

## Scaling

### ECS Service Auto Scaling

Automatically increase/decrease the desired number of ECS tasks. _Service_
scaling changes number of _tasks_ in the cluster. `Service CPU Usage`
`CloudWatch` metric can be used to trigger scaling - to add or remove _task_.

`ECS Auto Scaling` uses `AWS Application Auto Scaling`, which exposes 3
metrics:
+ ECS Service average CPU
+ ECS Service average memory utilization
+ ALB request count per target

Scaling strategies:
+ Target Tracking - based on specific CloudWatch metric
+ Step Scaling - based on CloudWatch Alarm
+ Scheduled Scaling - based on specified date/time

---

### EC2 launch type Auto Scaling

Scale infrastructure to accommodate ECS Service Auto Scaling.

+ ASG scaling
+ ECS Cluster Capacity Provider - automatically provision and scale
  infrastructure based ECS Tasks.

## Rolling updates

`ECS` version update can control how many _tasks_ can be started and stopped,
and in which order. Represented with 2 settings (actual running capacity is
100%):
+ minimum healthy percent - if less than 100%, allows `ECS` terminate some
  portion of current version
+ maximum percent - indicates how many _tasks_ with the new version can be
  launched

# Fargate

Serverless platform for running containers. AWS runs containers based on
CPU/RAM requirements.

Manages server infrastructure (cluster) for `ECS` or `EKS`.

# Elastic Kubernetes Service

Manager Kubernetes cluster.

Supported node types:
+ Managed Node Group - EKS manages ASG
+ Self-managed Node Group - create, manage and register nodes in the cluster
  yourself; can still leverage ASG and use prebuilt AMIs as well
+ Fargate

Data volumes are exposed via Kubernetes StorageClass, supported services are:
+ EBS
+ EFS (works also with Fargate)
+ FSx for Lustre
+ FSx for NetApp ONTAP

# Elastic Container Registry

Provides private and public repositories (`http://gallery.ecr.aws`). Images are
backed by S3.

```shell
# Acquire login credentials
$ aws ecr get-login-password --region <region> | docker login --username AWS
--password-stdin <aws_account_id>.dkr.ecr.<region>.amazonaws.com
```

# Lambda

Serverless event-driven compute service. Runs virtual functions on demand.
Pricing is based on # of requests, compute time and memory amount used.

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

Lambda Container Image can be used to run code in other languages (must
implement Lambda Runtime API).

Handler - `<filename_without extention>.<function_name>`

By default, executes in AWS owned `VPC`, which grants it access to public
internet, and, therefore, all public endpoints and services of AWS. Optionally
enable `VPC` access, if Lambda needs to interact with private resources -
subnet ID and security group ID are needed (ENI is set up in private `VPC` to
enable connection to resources within this `VPC`). This also makes the function
a subject to routing rules. Internet access can be configured by routing
outbound traffic to `NATGW`.

### Limits

| Component	| Maximum value	| Description	|
|:---------:|:-------------:|---------------|
| Execution time	| 15 minutes	|	|
| Memory	| 10 GB	| Minimum is 128MB with 1MB increments; increasing RAM also improves CPU and network	|
| Environment variables	| 4KB	|	|
| "Function container"	| 512MB	|  `/tmp` directory - can be used to load files at startup	|
| Deployment file size	| 50MB	| compressed .zip	|
| Concurrent executions	| 1000	| can be increased	|

Code + dependencies (uncompressed) - max 250MB.

There is also a concurrent execution limit across all functions in a region,
which acts as a safety feature. Default is 1,000 per region; if exceeded
`TooManyRequestsException` error is shown with status code 429. Can be
increased through request to AWS support. _Reserved concurrency_ guarantees
that a set number of executions is always available, but also acts as a limit.

---

### Versions

`$LATEST` marks the latest code uploaded to Lambda. _Aliases_ can be used to
reference different _versions_ of code, e.g. development/prod environments.
First, a new _version_ has to be published (AWS also exposes it via unique ARN,
which include version number at the end). Then an _alias_ can be created, which
point to specific version. AWS also creates another ARN for _alias_.

_Weighted alias_ defined percentage-wise how much traffic will be served
between specified versions to be able to test changes without full roll out.

---

### @Edge

Deploy function alongside `CloudFront` instead of a specific region. `Lambda`
can be used to change requests and responses of `CloudFront`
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
