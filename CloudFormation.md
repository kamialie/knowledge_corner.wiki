# Content

+ [Overview](#overview)
+ [Template sections](#template-sections)
+ [CLI](#cli)

# Overview

Infrastructure as a code tool (free service). Templates are saved in `S3` and
can be written in JSON or YAML.  Provides drift detection to find changes in
infrastructure.

New AWS features are often not immediately available in `CloudFormation`, but
its `Lambda` function can be used (called) to create resources that are not
currently supported.

_Stack_ is a collection of resources that can be created, updated, and deleted
as a unit. Resources in a stack can also be managed individually.  _Parent
stack_ can span one or multiple _child stacks_ (created before other
resources). It can also reference values from _child stack_ that exposes them
as outputs in the form of key/value pairs. _StackSets_ allow to create, update,
or delete stacks across multiple accounts and regions.

## Template sections

Only resources section is mandatory.

+ Format version - what format and values to expect
	```yaml
	AWSTemplateFormatVersion: 2010-09-09
	```
+ Description - documentation and is visible after execution
	```yaml
	Description:
	  Simple example
	```
+ Metadata
+ Parameters - provide parameters at run-time.
    ```yaml
    Parameters:
      BucketName:
        Type: String
        Default: default-value
        Description: bucket to create
    ```
+ Conditions
+ Mappings - provide custom map of values, e.g. region
  corresponding to AMI.
    ```yaml
    Mappings:
      RegionMap:
        us-east-1:
          "HVM64": "ami-0ff8a91507f77f867"
        us-west-1:
          "HVM64": "ami-0bdb828fd58c52235"
    ```
+ Transform - reference macros, re-usable code, or external code,
  e.g. Lambda code.
+ Resources
+ Outputs
    ```yaml
    Outputs:
      WebsiteURL:
        Description: URL of website
        Value:
          !GetAttr [
            "WebsiteBucket",
            "WebsiteURL"]
    ```

### Exporting values

To share data between stacks export using `Outputs` block - `Export` field is
used to set the name of the resource to be exported. `Fn::ImportValue` function
is used to import value using this name.

Exporter:
```yaml
Outputs:
  SubnetId:
    Description:
    Value: !Ref Subnet
    Export:
      Name:
        Fn::Sub: ${AWS::StackName}-SubnetId
```

Importer:
```yaml
Parameter:
  ExporterStackName:
    Type: String
SubnetId:
  Fn::ImportValue:
    Fn::Sub: ${ExporterStackName}-SubnetId
```

---

### Nested stacks

Template within a template that allows re-using common resources.

```yaml
Resources:
  NestedStack:
    Type: AWS::CloudFormation::Stack
    Properties:
      TemplateURL: "https://s3.amazon.com/.../template.yaml"
      Parameters:
        Foo: "bar"
```

## Serverless Application Model

Extension of CloudFormation to define Serverless applications. Provides
simplified syntax for defining Serverless resources, e.g. API Gateway, Lambda,
etc. Also comes with its own CLI.
```shell
# Package application and upload to S3
$ sam package

# Deploy using CloudFormation
$ sam deploy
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

# View outputs values
$ aws cloudformation describe-stack
```
