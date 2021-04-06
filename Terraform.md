Terraform files can be in terraform or in json format (including var files).

# Contents

+ [Installation](#installation)
+ [First run](#first-run)
+ [State](#state)
	+ [Backend](#backend)
+ [Output](#output)
+ [Variables](#variables)
+ [Data sources](#data-sources)
+ [Meta arguments](#meta-arguments)
	+ [lifecycle](#lifecycle)
+ [Expressions](#blocks)
	+ [dynamic](#dynamic)
+ [Functions](#functions)
+ [Provisioner](#provisioner)
+ [Provider](#provider)
+ [Modules](#modules)
+ [Workspace](#workspace)
+ [Remote](#remote)
+ [Tricks](#tricks)
+ [AWS](#aws)
	+ [aws resources](#aws-resources)
+ [Certification](#certification)

# Installation

+ mac via Homebrew

	```shell
	$ brew tap hashicorp/tap
	$ brew install brew install hashicorp/tap/terraform
	```

Auto complete for bash or zsh (run, then open new session):

```shell
$ terraform -install-autocomplete
```

# First run

```terraform
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 2.70"
    }
  }
}

provider "aws" {
  profile = "default"
  region  = "us-west-2"
}

resource "aws_instance" "example" {
  ami           = "ami-830c94e3"
  instance_type = "t2.micro"
}
```

+ `terraform` block is used to provide list of providers to download from
[Terraform registry](https://registry.terraform.io/).
[More info](https://www.terraform.io/docs/configuration/provider-requirements.html)
+ `provider` block configures the named provider; explicit `default` will look
at `~/.aws/credentials` file
+ `resource` block defines a piece of infrastructure; first argument is
provider-specific resource type, while second is the resource name; [provider
documentation](https://www.terraform.io/docs/providers/index.html) to help fill
in required and optional fields for resource

Then initialize the directory (that is download defined plugins for providers)
with `terraform init`.

`terraform fmt` (fix formatting) and `terraform validate` (syntax, attributes,
value types, etc) ensure config file is easy to read and is valid. `validate`
also checks provider specific errors, but doesn't look into state file.

`terraform apply` to create defined resources, upon creation `terraform.tfstate`
file is created to reflect all properties of the resources to be able to further
manage or destroy them (this file is shared for collaborative purposes).
Inspect current state with `terraform show`. `terraform state` command (along
with subcommands) is used for advanced state management,
[docs](https://www.terraform.io/docs/commands/state/index.html).

To change infrastructure make changes to tf file and run `terraform apply`,
terraform will display what changes are going to be performed.

`terraform destroy` to remove all resources defined in the configuration file.

# State

State can be inspected with `terraform state` command, which outputs the list
of names of the resources, which could further be inspected with
`terraform show NAME_OF_RESOURCE` command. `show` command has a `-json`
option, which outputs in corresponding format that can be used by other
wrappers, like `jq`, for example, to run queries.

`terraform state` subcommands:
```shell
# List object in state data
$ terraform state list

# Output state to stdout
$ terraform pull
```

Visual representation can be achieved by using `terraform graph` command, which
outputs infrastructure in DOT syntax, which can be pasted inserted info
[webgraphviz](http://webgraphviz.com/) to output visual graph representation.

[add about saving state to remote repo for team collaboration]
`terraform.tfstate` file is a json file that represents the current state of
the infrastructure (managed by terraform). Can be saved in remote (AWS, Azure,
Terraform Cloud, NFS) using backend block for team collaboration.
`terraform.tfstate.backup` is created on subsequent run in case new one got
corrupted.

`.terraform.tfstate.lock.info` - is a lock info file that prevents concurrent
runs on the configuration (if operating locally, it is deleted right after
terraform is done performing changes).

## Backend

Remote state store (`terraform.tfstate` and `.terraform.tfstate.lock.info` is
called backend. For AWS storage option terraform uses S3 (for state) and
DynamoDB (for locking data).

Backend options:
+ Console
+ AWS S3
+ Azure Storage
+ Google Cloud Storage

Setting up remote configuration. Data can be specified inside configuration or
passed as command line argument on `terraform init` run.
```terraform
terraform {
  backend "s3" {
	region=us-east-2
  }
}
```

```shell
$ terraform init \
	-backend-config="bucket=bucket_name" \
	-backend-config="key=path/to/file" \
	-backend-config="dynamodb_table=table_name" \
	-backend-config="access_key=value" \
	-backend-config="secret_key=value" \
```

When migrating existing local state file, just add backend configuration and
run `terraform init`, and terraform will prompt to migrate existing state to
backend.


# Output

To show specific information upon `apply` or for later inspection via
`terraform output {var}` use `output` block, which can be specified in any file

outputs.tf:
```terraform
output "ip" {
  value = aws_eip.ip.public_ip
}
```

To access output values from the module, first, they should be exposed by the
module, and second, should be accessed by root module:
```terraform
output "dns" {
  value = module.module_name.output_variable
}
```

# Variables

Significance order from least:
+ default
+ environment value (with `TF_VAR` prefix)
+ `terraform.tfvars`, `terraform.tfvars.json` or `*.auto.tfvars`
+ command line `-var` or `-var-file` options
+ command line prompt, if not specified by other means

Variable types:
+ string
+ number (integer and fractional)
+ boolean
+ list
+ set (like list, but unordered)
+ map (values must be of the same type)
+ object (like a struct in C; value can be of any type)
+ tuple (similar to object, but stricter conversion rules)

Complex example:
```terraform
variable "ec2_setting" {
  type = map(object({instance_type=string, monitoring=bool}))
  default = {
    "DEV" = {
	  instance_type = "t2.micro",
	  monitoring = false
	},
    "QA" = {
	  instance_type = "t2.micro",
	  monitoring = true
	}
  }
}
```

All files ending with `.tf` in the current directory are loaded.

variables.tf:
```terraform
variable "region" {
  type    = string # can be ommited, because it's a default
  default = "us-east-2"
}
```

In main configuration file access variables defined elsewhere with `var` prefix

main.tf:
```terraform
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 2.70"
    }
  }
}

provider "aws" {
  profile = "default"
  region  = var.region
}

resource "aws_instance" "example" {
  ami           = "ami-830c94e3"
  instance_type = "t2.micro"
}
```

To provide values (other than default or if there is no default) to variables
use `name.tfvars` file. Terraform automatically loads `terraform.tfvars` and
`*.auto.tfvars` files, anything else must be provided with `-var-file` flag).
Example of `terraform.tfvars`:
```terraform
region = "us-east-2"
```

Provide variables from command line, to override default values:
```shell
$ terraform apply -var 'region=us-east-1'
```

Variables can also be loaded from environment variables (must be prefixed with
`TF_VAR`, only string type variables):
```shell
$ export TF_VAR_region=us-east-2
```

If variables are not specified in any of the previous form, then terraform will
ask to input those when you run it (UI).

On other types of variables refer to
[examples and docs](https://learn.hashicorp.com/tutorials/terraform/aws-variables?in=terraform/aws-get-started)

Variable validation:
```terraform
variable "var" {
  type    = string
  default = "eu-east-1"

  validation {
    condition     = substr(var.region, 0, 3) == "eu-"
	error_message = "Please, enter EU region"
  }
}
```

String interpolation uses `${var}` syntax. Conditional directive uses `%{ }`
syntax. `if else endif` for conditionals, `for endfor` for loops.
```terraform
"${var-prefix}-app
"%{ if var.prefix != ""}${var.prefix}-app%{ else }generic-app%{ endif }"
```

## locals

[to be continued]

# Data sources

Snippet below will query amazon for AMI owned by current user
```terraform
data "aws_ami" "webserver_ami" {
  most_recent = true

  owners = ["self"]
  tags = {
    Name   = "Webserver"
	Deploy = "true"
  }
}

resource "aws_instance" "web" {
  ami = data.aws_ami.webserver_ami.id
}
```

---

### http

`data.http.my_ip.body` contains the IP of the caller.
```terraform
data "http" "my_ip" {
  url = "http://ifconfig.me"
}
```

---

### consul

[to be continued]

# Meta arguments

Meta arguments add logic to code interpretation by Terraform

+ single meta argument, for example, `count = 2` would create 2 instances
+ block meta arguments, should go at the end of block definition (following
example implements behavior of first creating a resource, before destroying
old one):

	```terraform
	resource "aws_instance" "one" {
	  lifecycle {
	    create_before_destroy = true
	  }
	}
	```

Style conventions: first meta arguments, then single arguments, then block
arguments, and last section is block meta arguments (all logical blocks are
separated by empty line)

### lifecycle

+ `create_before_destroy` - change the order of resource update; some resources
can not be created, if previous one still exists (f.e. with the same name) and
resource has an implicit `create_before_destroy` set to true, and it makes
sense to explicitly set it to false
+ `prevent_destroy` - absolutely prevent destroying the resource
+ `ignore_changes` - accepts list of properties that will be ignored to qualify
for resource recreation

```terraform
resouce "aws_instance" "some" {
  lifecycle {
    create_before_destroy = true
	ignore_changes = ["ami", "user_data"]
  }
}
```

---

### depends_on

Accepts a list of resources that should be created before the current one.
Should be considered last thing and contain good explained of why it was used.
Added in 0.13.

```terraform
resouce "aws_instance" "some" {
  depends_on = ["aws_instance.db"]
}
```

---

### count

Create multiple resource (can specify for modules as well). Provides
`count.index` variable that can be used inside the block to reference the
current iteration (starts from zero).

Example:
```terraform
resource "aws_instance" "example" {
  count         = 3

  ami           = "ami-830c94e3"
  instance_type = "t2.micro"

  tags {
    Name = "example-${count.index}"
  }
}
```

---

### for_each

Accepts a map and iterates over it's contents. Provides `each.key` and
`each.value` variable to access contents on each iteration.

```terraform
variable "vpc_settings" {
  default {
    prod = "10.10.0.0/16"
    dev = "10.20.0.0/16"
  }
}

# default aws value for vpc_cidr will be used
module "some" {
  count  = 2

  source = "./path/to/module"
  env      = "demo-${count.index + 1}"
}

module "other" {
  for_each = var.vpc_settings

  source   = "./path/to/module"
  env      = each.key
  vpc_cidr = each.value
}
```

---

### provider

Terraform can specify multiple providers. Add alias to provider to be able to
specify it, when creating resources.

```terraform
provider "aws" {
	# configs
	alias = "aws-1"
}

resource "aws_instance" "example" {
	# configs
	provider = aws.aws-1
}
```

# Expressions

Blocks used inside terraform resources.

### dynamic

Used to generate repeating blocks. Example below for multiple ports for ingress
traffic in security group:
```terraform
resource "aws_security_group" "prod" {
  name = "Dynamic security group"

  dynamic "ingress" {
    for_each = ["80", "443", "8080"]
	content {
	  from_port   = ingress.value
	  to_port     = ingress.value
	  protocol    = "tcp"
	  cidr_blocks = ["0.0.0.0/0"]
	}
  }
}
```

# Functions

[Docs](https://www.terraform.io/docs/language/functions/index.html)

Common categories:
+ numeric
+ string
+ collection
+ filesystem
+ IP network
+ date and time

Functions can be chained, that is a function call can be an argument for
another function.

### examples

+ `merge` function is used to merge objects of the same type into one (for
example, two maps - common tags from `variables.tf` and individual tag of the
resource):

	```terraform
	resource "aws_instance" "webserver" {
	  ami                    = "ami-830c94e3"
	  instance_type          = "t2.micro"

	  vpc_security_group_ids = [aws.security_group.wb_sg.id] # dependency

	  tags = merge(var.common_tags, { Name = "my instance" })
	}
	```
+ `cirdsubnet` function helps to break a range into multiple subnets; second
argument adds that number of bits to the mask, third specifies which range to
take; `cirdhost` returns the numbered host IP in the given range (second
argument specifies the order), first is taken as network address:

	```terraform
	variable "network_info" {
		default = "10.1.0.0/16"
	}

	# Returns 10.1.0.0/24
	cird_block = cirdsubnet(var.network_info, 8, 0)

	# Returns 10.1.0.5/16
	host_ip = cirdhost(var.network_info, 5)
	```
+ `lookup` function is used to get the value from a map, passing a default
value as well (3rd argument), if key doesn't exist:

	```terraform
	variable "amis" {
		type = "map"
		default = {
			"us-east-1" = "ami-1234"
			"us-west-1" = "ami-5678"
		}
	}

	ami = lookup(var.amis, "us-east-1", "default-value")
	```


# Provisioner

Provisioners are used to do post-deployment configuration. Can be local
(executes on local machine) or remote (executes on remote machine that is has
been configured for). Also can run on creation and/or destruction of an object.
Can include multiple provisioners, which will execute in the same order they
appear in configuration file. If provisioner fails, terraform does not destroy
the object, but just informs the user of the error.

Provisioner needs the connection block that defines how provisioner will
connect to resource; can reside inside object or inside provisioner.

Common provisioners:
+ `file` - copy single file or contents of a directory
+ `local-exec` - run commands on local machine
+ `remote-exec` - run commands on remote resource

```terraform
resource "aws_instance" "server" {
	# bla-bla

	connection {
		type        = "ssh"
		host        = self.public_ip # self is reserved variable for current resource
		user        = "ubuntu" # AMI specific
		private_key = file("path/to/private_key.pem")
	}

	provisioner "remote-exec" {
		inline = [
			"sudo apt update",
			"sudo apt install nginx -y",
			"sudo service nginx restart"
		]
	}
}
```

# Modules

Consists of:
+ `main.tf`
+ `variables.tf` - example above
+ `output.tf` - example above
+ README.md (autogenerated?)

Provides a way to couple logical stuff together. By default everything is
working in `root` module. It is possible to set up remote modules, provide
versioning and set up separate provider block. `registry.terraform.io` - module
registry.

By conventions it is preferred to call terraform resources `this`, since they
don't have identity until they are deployed.

Have to call `terraform init`, if module is added. Remote modules are placed in
`.terraform` directory alongside plugins. Local modules are accessed directly.

To access module's output, refer to it's label and the name of output variable.

Call module:
```terraform
module "web_server" {
  source = "./modules/servers" # local

  # passing variables
  web_ami     = "ami-something"
  server_name = "prod-web"
}

resource "aws_s3_bucket_object" {
	key = module.web_server.id
}
```

# Workspace

```shell
# Create a workspace
$ terraform workspace new NAME

# List workspaces
$ terraform workspace list
```

Workspace isolates separate state files and organizes them in
`terraform.tfstate.d` directory.

The name of current workspace is stored in `terraform.workspace` variable.

State can also be used as data source. The requested information should be
exposed as output and can be accessed like
`data.terraform_remote_state.name.outputs.property`.
```terraform
data "terraform_remote_state" "name" {
  # specify backend type
  backend = "consul"

  # specify connection details
  config = {
    path    = var.path
	address = var.consul_address
	scheme  = var.scheme
  }
}
```

# Tricks

### Import

Importing existing resources into terraform. Add appropriate resources and run
`terraform plan` to acquire configuration identifier.

```shell
# ADDR - configuration resource identifier
# f.e. module.vpc.aws_subnet.public[2]
# ID - provider specific resource identifier
# f.e. subbet-adj594df
$ terraform import [options] ADDR ID
```

---

### Templates

Template data source (in-line syntax requires double `$` to indicate nested
variable). To get the value of the template reference its `rendered` attribute -
`data.template.example.rendered`. Template argument value can also be a path to
external template file.
```terraform
data "template_file" "example" {
  count    = 2
  template = "$${var1}-$${current_count}"

  var = {
    var1 = var.some_string
	current_count = count.index
  }
}
```

`templatefile` function works as a shortcut of template data source with
external file. Takes path to template and map of variables to pass as
parameters.
```terraform
resource "aws_instance" "webserver" {
  ami                    = "ami-830c94e3"
  instance_type          = "t2.micro"

  vpc_security_group_ids = [aws.security_group.wb_sg.id] # dependency

  # tpl is common convention for this type of files
  # second argument is used for providing variables of various types
  user_data              = templatefile("init.sh.tpl", {
	name = "learner"
	chapters = ["terraform", "aws", "that's it really"]
  }))
```

External file:
```shell
#!/bin/bash
yum -y update
yum -y install httpd
myip =`curl http://169.254.169.254/latest/meta-data/local-ipv4`
echo "<h2>My webserver at $myip<h2>" > /var/www/html/index.html
cat <<EOF > /var/www/html/index.html
<h2>My name is ${name}</h2>
Here is list of chapters already covered:<br>
{% for chapter in chapters ~}
- ${chapter}
{% endfor ~}
EOF
sudo service httpd start
chkconfig httpd on
```

---

### Taint

```shell
$ terraform taint [options] address

# Example, also specify list of resources or even a module
# Use list command to find exact address
$ terraform taint aws_instance.example

$ terraform untaint [options] address
```

Mark a resource for recreation. Depended resources are not automatically
tainted.

---

### Environment variables

+ __TF_IN_AUTOMATION__ - let's terraform know it runs in automation framework,
so don't produce output that can mess it up; set to any value (better to
__TRUE__)
+ __TF_LOG__ - sets the verbosity level; one of __TRACE__, __DEBUG__, __INFO__,
__WARN__ or __ERROR__; __TRACE__ is the default (if something else was
specified) and the most verbose option; start with __INFO__ or __WARN__
+ __TF_LOG_PATH__ - set to path of file, where to write logs instead of stdout 
+ __TF_INPUT__ - terraform errors out if encounters a situation requiring user
input; set to __FALSE__
+ __TF_VAR_name__ = "value"
+ __TF_CLI_ARGS__ = "-input=false"

---

+ `random_integer` resource (it's inside a separate plugin)
+ retrieve a list of resources (if f.e. `count` was used) and return it to a
parameter that expects a list of items

	```terraform
	resource "aws_elb" "main" {
		# configs

		instances = aws_instance.web[*].id
	}
	```
+ refer to resource that has more than one instances

	```terraform
	resource "aws_eip_association" "prod_web" {
	  instance_id   = aws_instance.prod_web[0].id
	  # instance_id   = aws_instance.prod_web.0.id # also available dot syntax
	  allocation_id = aws_eip.prod_web.id
	}

	resource "aws_default_subnet" "default_az1" {
	  availability_zone = "us-east-1"
	}

	resource "aws_elb" "prod_web" {
	  name            = "prod-web"
	  instances       = aws_instance.prod_web[*].id
	  subnets         = [aws_default_subnet.default_az1.id]
	  security_groups = [aws_security_group.prod_web.id]

	  listener {
		instance_port     = 80
		instance_protocol = "http"
		lb_port           = 80
		lb_protocol       = "http"
	  }
	}

	```


+ dependency example (webserver); `from_port` and `to_port` are used to define
a range, so if single port is appointed, both variables have the same value:

	```terraform
	# user_data section is for bootsraping
	# don't leave whitespace in front
	resource "aws_instance" "webserver" {
	  ami                    = "ami-830c94e3"
	  instance_type          = "t2.micro"

	  vpc_security_group_ids = [aws.security_group.wb_sg.id] # dependency

	  user_data	             = <<EOF
	#!/bin/bash
	yum -y update
	yum -y install httpd
	myip =`curl http://169.254.169.254/latest/meta-data/local-ipv4`
	echo "<h2>My webserver at $myip<h2>" > /var/www/html/index.html
	sudo service httpd start
	chkconfig httpd on
	EOF

	}

	resource "aws_security_group" "wb_sg" {
	  name          = "WebServer Security Group"

	  ingress {
		from_port   = 80
		to_port     = 80
		protocol    = "tcp"
		cidr_blocks = ["0.0.0.0/0"]
	  }

	  ingress {
		from_port   = 443
		to_port     = 443
		protocol    = "tcp"
		cidr_blocks = ["0.0.0.0/0"]
	  }

	  egress {
		from_port   = 0
		to_port     = 0
		protocol    = "-1" # any
		cidr_blocks = ["0.0.0.0/0"]
	  }
	}
	```

+ using external static files (provide shell script from previous example):

	```terraform
	resource "aws_instance" "webserver" {
	  ami                    = "ami-830c94e3"
	  instance_type          = "t2.micro"

	  vpc_security_group_ids = [aws.security_group.wb_sg.id] # dependency

	  user_data              = file("user_data.sh") # relative to this file
	}
	```

+ decouple `aws_eip` into `aws_eip_association`, so that first one becomes
independent of instance:

	```terraform
	resource "aws_eip_association" "prod_web" {
	  instance_id   = aws_instance.prod_web.id
	  allocation_id = aws_eip.prod_web.id
	}

	resource "aws_eip" "prod_web" {
	  tags {
		"Terraform" : "true"
	  }
	```

+ best practice - add tag `Terraform` - `true` to any resource to easily
distinguish terraform managed resource while in AWS UI

+ to get information from provider about various resource (not necessary
created by you) use [data sources](https://www.terraform.io/docs/language/data-sources/index.html).

	```terraform
	data "aws_availability_zones" "available" {}

	output "aws_availability_zones" {
	  value = data.aws_availability_zones.available.names
	}
	```
	Other good aws data sources:
	+ `aws_caller_identity`
	+ `aws_vpc`
	+ `aws_vpcs`
	+ `aws_ami` - for automated instance creation, without looking up the exact
	ami in particular zone; to find owner id go to Amazon AMIs page, public
	images and insert ami (info will be in details), for value get the
	unchanged part of the name followed by wildcard

		```terraform
		data "aws_ami" "latest_ubuntu" {
		  owners = ["read-text-above-for-value"]
		  most_recent = true

		  filter {
		    name = "name" # choose type of filter
			values = ["read-text-above-for-value-*"]
		  }
		}
		```

### console

```shell
$ terraform console

# Exit console with `exit`
```

Great way to test functions and other stuff. Must run `terraform init` first.
F.e. to check contents of generated dynamic file (before actually applying to
infrastructure) simply run `templatefile` with the same arguments to see the
result.

# AWS

### aws resources

+ `aws_s3_bucket` - storage
+ `aws_default_vpc` - special `default` VPC configuration, also possible to
create custom vpc
+ `aws_security_group` - firewall configuration
+ `aws_instance` - EC2, virtual machine
+ `aws_eip` (elastic ip) - static ip address
+ `aws_elb` - load balancer
+ `aws_autoscaling_group`
	```terraform
	resource "aws_launch_template" "prod_web" {
	  name_prefix   = "prod-web"
	  image_id      = "ami-something"
	  instance_type = "t2.micro"
	}

	resource "aws_autoscaling_group" "prod_web" {
	  avalibility_zones = ["us-east-1"]
	  desired_capacity  = 1
	  max_size          = 1
	  min_size          = 1

	  launch_template {
	    id      = aws_launch_template.prod_web.id
		version = "$latest"
	  }
	  # usual tags format is not supported for asg
	  # because it has also to assign to instances as well
	  tag {
	    key                 = "Terraform"
		value               = "true"
		propogate_at_launch = true
	  }
	}

	resource "aws_autoscaling_attachment" "prod_web" {
	  autoscaling_group_name = aws_autoscaling_group.prod_web.id
	  elb                    = aws_elb.prod_web.id
	}
	```

# Certification

+ [study guide from Terraform](https://learn.hashicorp.com/tutorials/terraform/associate-study?in=terraform/certification)
