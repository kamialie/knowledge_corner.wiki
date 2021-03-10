
# Contents

+ [DevOps](#devops)

# Devops

Azure DevOps service:
+ Boards
+ Repositories
+ Pipelines
+ Test plans
+ Artifacts

## Pipelines

Some parts can be ommitted. If there is only a single stage, `stages` can be
ommitted. Same with `jobs`.

[Extentions marketplace](https://marketplace.visualstudio.com/azuredevops?utm_source=vstsproduct&utm_medium=L1BrowseMarketplace&targetId=681f760f-5e95-4831-a5c0-e0ce7cd4bd2e)
+ Replace Token - replaces variables with values inside custom declared variable
tags (f.r. `#{` and `#}`); can specify root directory and match pattern for
files to consider

Templates can be used for repeatable steps. Save common tasks in steps block in
separate yaml file and include it in main pipeline file using `template`
keyword.

### Triggers

[Docs](https://docs.microsoft.com/en-us/azure/devops/pipelines/build/triggers?view=azure-devops)

Types:
+ repository
+ resource
+ scheduled

Disable triggers:
```yaml
trigger: none
```

### Variables

[Docs](https://docs.microsoft.com/en-us/azure/devops/pipelines/process/variables?view=azure-devops&tabs=yaml%2Cbatch)

Stored as strings and are mutable. Scoped to root, stage, or job-level,
depending where defined. System variables are read-only. Pipeline variables are
created in pipeline UI (top-right corner) and can be stored as secret as well.
Better idea to use variable groups for storing secret data.

Variable syntax (accessing):
+ macro `$(var)` - used during runtime, after template expansion
+ template expression `${{ variable.var }}` - processed at compile time and
replaced before runtime starts
+ runtime `$[variable.var]` - expanded at runtime

Output variables - ?

[Predifined variables](https://docs.microsoft.com/en-us/azure/devops/pipelines/build/variables?view=azure-devops&tabs=yaml).

[Variable group](https://docs.microsoft.com/en-us/azure/devops/pipelines/library/variable-groups?view=azure-devops&tabs=yaml)

### Job

Run on an agent in a pool; can use `dependsOn` and condition to control run;
`continueOnError` can be used to specify if job failure is pipeline failure

### Task

Build-in tasks:
+ Build - .NET, Ruby, Java, Docker
+ Utility - Archiving, Scripts, Bash
+ Test - App Center, Visual Studio Test
+ Packaging - containers, .NET Core package, Ant
+ Deployment - Azure ARM, AWS
+ Other - install 3rd party tools, like Docker cli, Helm, Go

### Stage

Logical grouping of jobs. Can manage parallel execution or execution on a
specific agent. May run on a different agent than a previous stage.

```yaml
stages:
- stage: string
  displayName: string
  dependsOn: string | [ string ]
  condition: string
  variables: # several syntaxes
  jobs: [ job | templateReference ]
```
