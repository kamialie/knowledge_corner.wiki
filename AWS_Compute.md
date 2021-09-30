# Content

+ [EC2](#ec2)
+ [Elastic Beanstalk](#elastic-beanstalk)
+ [ECS](#elastic-container-service)
+ [Elastic Beanstalk](#elastic-beanstalk)
+ [Lambda](#lambda)
+ [Other services](#other-services)

[Compute services](https://docs.aws.amazon.com/whitepapers/latest/aws-overview/compute-services.html)

# Elastic Compute Cloud

Virtual machine manager.

`AMI` (Amazon Machine Image) - OS image that serves as a base to VM instance.
The basic and free of charge is Amazon Linux AMI(outdated).

General resources:
+ vCPUs
+ memory
+ storage
+ network

Extra options:
+ burstable - unused capacity is banked for possible excess workload in the
  future (to get more processing power than the current option provides)
+ GPU
+ FPGA

[Instance types](https://aws.amazon.com/ec2/instance-types/):
+ general purpose
+ compute optimized
+ memory optimized
+ accelerated computing (f.e. GPU, good for machine learning)
+ storage optimized

Root device (storage) types:
+ Instance store - hard disk on host (lost if VM is shut down)
+ `EBS` - network drive

`EC2` instance with `instance store volumes` loses all data when it is stopped
or terminated (as `instance store volumes` are physically attached to the host
of the VM).

Tenancy option:
+ dedicated
	+ dedicated instance - your EC2 stay on host that is only used by you
	(physical host may change)
	+ dedicated host - you get physical host
+ multi-tenant

`Elastic IP` - static IP that can be attached to any vm (don't pay if attached
to a running instance??)

Termination protection - toggle in `Actions->Instance settings->Change
 Termination Protection` that disables the confirmation button on termination
command (extra layer, bla-bla).

Metadata is accessible inside an instance in the following url(can also append
individual tag to access the value):
```shell
$ curl http://169.254.169.254/latest/meta-data/
```

To enable access to other aws resources attach roles with corresponding
permissions (`Actions->Instance settings->Attach/Replace IAM Role`)

### Pricing

Rricing models:
| Option		| Description	|
|:--------------|---------------|
| on demand		| pay as you go, no payment for stopped or terminated instances	|
| savings plan	| reduced costs by committing to a consistent amount of compute usage of 1 or 3 year term; applied automatically, regardless of instance family, type, size, tenancy, region; also applies to `Fargate` and ` Lambda`	|
| reserved instances	| standard, convertible (1 or 3 year term) or scheduled (1 year term); requires management and applies to specific instance (do not require a consistent amount of compute usage); include 3 options - all upfront, partial upfront and no upfront	|
| spot instance	| bid if available (spare servers), may terminate with 2 minute notice	|
| dedicated host| physical servers for clients to use	|

Reserved instances vs savings plan comparison:
+ [cloudhealthtech](https://www.cloudhealthtech.com/blog/reserved-instances-vs-aws-saving-plans)
+ [gorillastack](https://www.gorillastack.com/blog/cost-optimization/aws-savings-plans-reserved-instances/)

---

### Auto scaling group

Defines min, max, and desired number of instances. Performs health checks on
each instance. Exists within one or more AZs in a single region. Works with
on-demand and spot instances. Launch template defines instance configuration.

Auto scaling types:
+ dynamic - respond to changing demand
+ predictive - scheduled spin up of the right number of instances

---

### CloudWatch agent

`CloudWatch` provides some default metrics for monitoring `EC2`, but setting up
an agent on an instance adds more metrics.

+ [quick start](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/QuickStartEC2Instance.html)
+ [installation](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/install-CloudWatch-Agent-on-EC2-Instance.html)
+ [configuration](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/create-cloudwatch-agent-configuration-file-wizard.html)

```shell
# Start the agent
$ sudo /opt/aws/amazon-cloudwatch-agent/bin/amazon-cloudwatch-agent-ctl -a fetch-config -m ec2 -c file:/opt/aws/amazon-cloudwatch-agent/bin/config.json -s
```

---

### CLI

```shell
# Launch ec2
# Optional SSH key name
$ aws ec2 run-instances --subnet-id <subnet_id> --image-id <ami> --instance-type <instance_type> --key-name <key_name>

# Terminate instance
$ aws ec2 terminate-instances --instance-ids <instance_id>
```

# Elastic Beanstalk

Platform for scaling and deploying web apps and services; given code and
configuration settings the service deploys the resources necessary to perform:
capacity adjustment, load balancing, automatic scaling, app health monitoring
(free); `EC2` customization is available.

# Elastic Container Service

Use cases:
+ long running apps
+ batch processsing
+ microservices

# Lambda

Use cases:
+ backend processing
+ event processing
+ stream processing
+ data processing

# Other services

+ [LightSail](#lightsail)

### LightSail

preconfigured OSs, web apps, and development stacks. Popular
choices are Wordpress, Windows OS, Ubuntu, Node.js.
