# Content

+ [Overview](#overview)
+ [Template sections](#template-sections)
+ [CLI](#cli)

# Overview

Infrastructure as a code tool (free service). Templates are saved in `S3` and
can be written in JSON or YAML.  Provides drift detection to find changes in
infrastructure.

New AWS features are often not immediately available in `CloudFormation`, but
it `Lambda` function can be used (called) to create resources that are not
currently supported.

_Stack_ is a collection of resources that can be created, updated, and deleted
as a unit. Resources in a stack can also be managed individually.  _Parent
stack_ can span one or multiple _child stacks_ (created before other
resources). It can also reference values from _child stack_ that exposes them
as outputs in the form of key/value pairs. _StackSets_ allow to create, update,
or delete stacks across multiple accounts and regions.


Outputs are also available
via `aws cloudformation describe-stack` cli command.

# Template sections

+ [Parameters](#parameters)
+ [Resources](#resources)
+ [Outputs](#outputs)
+ [Mappings](#mappings)
+ [Conditionals](#conditionals)
+ [Metadata](#metadata)
+ Format version - what format and values to expect
	```yaml
	AWSTemplateFormatVersion: 2010-09-09
	```
+ Description - documentation and is visible after execution
	```yaml
	Description:
	  Simple example
	```

Only resources section is mandatory.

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
    Description: URL of website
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
