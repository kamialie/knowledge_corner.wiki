Stack - collection of resources that can be created, updated, and deleted as a
unit. Individual resources in a stack can also be managed by a user.

Parent stack can span one or multiple child stack (created before other
resources). It can also reference values from child stack that the latter
exposes as outputs in the form of key/value pairs. Outputs are also available
via `aws cloudformation describe-stack` cli command.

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
