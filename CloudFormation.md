Infrastructure as a code tool (free service). Templates can be json or yaml.
Provides drift detection to find changes in infrastructure.

Stack - collection of resources that can be created, updated, and deleted as a
unit. Individual resources in a stack can also be managed by a user.

Parent stack can span one or multiple child stack (created before other
resources). It can also reference values from child stack that the latter
exposes as outputs in the form of key/value pairs. Outputs are also available
via `aws cloudformation describe-stack` cli command.

New AWS features are often not immidiately available in CloudFormation, but it
can use Lambda function to create resource it currently doesn't support.

Templates can be written either in JSON or YAML.

# Template sections

+ format version - what format and values to expect
	```yaml
	AWSTemplateFormatVersion: 2010-09-09
	```
+ description - documentation and is visiable after execution
	```yaml
	Description:
	  Simple example
	```
+ paramaters

Only resources section is required.

## Parameters

Provide parameters at run-time.

```yaml
Parameters:
  BucketName:
    Type: String
	Default: default-value
	Description: bucket to create
```

## Resources

## Outputs

```yaml
Outputs:
  WebsiteURL:
    Value:
	  !GetAttr [
	  "WebsiteBucket",
	  "WebsiteURL"]
	Description:
	  URL of website
```

# CLI

```shell
# Validate template file
$ aws cloudformation validate-template --template-body <path/to/file>

# Deploy template
$ aws cloudformation deploy --template-file <path/to/file> --stack-name <custom_name>
# Get general info on deployed stack(s)
$ aws cloudformation describe-stacks [--stack-name <custom_name>]
# Delete stack
# Doesn't return any info, run describe command to see status
$ aws cloudformation delete-stack --stack-name <custom_name>
```
