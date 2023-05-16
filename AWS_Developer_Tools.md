# Contents

+ [X-Ray](#x-ray)
+ [CodeCommit](#codecommit)
+ [CodeBuild](#codebuild)
+ [CodeDeploy](#codedeploy)
+ [CodePipeline](#codepipeline)
+ [CodeArtifact](#codeartifact)

# X-Ray

Distributed tracing system. Helps to analyze and debug distributed
applications. Provides complete view of requests, filters visual data across
payloads, functions, traces, APIs, and more.

Integrates with many AWS services, such as `EC2`, `ECS`, `ELB`, `Lambda`,
`SNS`, and so on, and can also be integrated within the applications written in
Java, Node.js, Python, .NET, Go, and Ruby. Automatically captures API calls
metadata made to AWS services with AWS SDK. X-Ray agent needs to be installed
on `EC2`, and application needs to use AWS SDK in order to send trace data.
For applications running in containers in `ECS` X-Ray agent needs to run in a
separate container.

_Service map_ is a visual representation of an application - various parts that
communicate with each other via HTTP.

_Annotations_ are additional data about request that can be recorded alongside
it. It is a key-value pairs that are indexed that can later be filtered and
searched.

# CodeCommit

Managed source control service built on top of Git.

# CodeBuild

Automated build service - compiles source code, runs tests and produces
artifacts.

# CodeDeploy

Automated deployment service. Works with EC2, on-prem instance and Lambda.

__Revision__ is new version of application.

Deployment approaches:
| Name          | Description   |
|:-------------:|---------------|
| In-Place      | Application is stopped on each instance and new release is installed. Also called Rolling update. Capacity is reduced during update, as instances are updated one by one in-place. Doesn't support Lambda.  |
| Blue/Green    | New release is installed on new instances, blue representing active deployment, green - new release. Rollback can be easily done by switching traffic routing back to old deployment. Both environment remain active until terminated by user.    |

### AppSpec

__AppSpec__ file is a deployment configuration file, which defines various
parameters. EC2 deployment only supports YAML format, Lambda supports both JSON
and YAML. Must be placed at the root of the directory.

File structure:
| Field name    | Usage |
|:-------------:|-------|
| version       | Reserved field, currently allows only `0.0` value. |
| os            | Operating system, e.g. Linux, Windows. |
| files         | List of files with location and destinations that need to be copied over.  |
| hooks         | Lifecycle event hooks are scripts that are set to run at specific points during deployment lifecycle. |

---

### Lifecycle event hooks

Event hooks run in specific order, which is known as _Run Order_.

Hook list separated by 3 phases:
1. De-register from load balancer
    1. BeforeBlockTraffic - before de-registration
    2. BlockTraffic - de-registration
    3. AfterTraffic - after being de-registered
2. Application deployment
    1. ApplicationStop - gracefully stop the application
    2. DownloadBundle - copy revision file to temporary location
    3. BeforeInstall - run pre-installation scripts, e.g. backups, decrypting
       secrets
    4. Install - copy revision to final location
    5. AfterInstall - run post-installation scripts
    6. ApplicationStart - start any services that might have been stopped
       during ApplicationStop
    7. ValidateService - run tests
3. Re-register to load balancer
    1. BeforeAllowTraffic - before re-registration
    2. AllowTraffic - re-registration
    3. AfterTraffic - after being re-registered

# CodePipeline

Fully managed CI/CD orchestration service.

# CodeArtifact

Artifact repository for storing software packages.

Integrates with public repositories such as npm registry, Python Package Index,
Maven Central. In order to configure public repository create a _domain_ (where
repositories are located) in CodeArtifact, a repository, and an upstream
repository, which will be used for configuring external connection. Clients
connect to repository, which pulls from public repository through upstream
repository that is inside same _domain_.
