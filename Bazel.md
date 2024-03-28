# Bazel

+ Incremental builds
+ Cache for artifacts
+ Cache for test results
+ Parallel builds
+ Remote execution


Hermetic builds:
+ toolchain definition
+ file sandboxing
+ network sandboxing

Build phases:
+ loading
+ analysis
+ execution

# Setup

Bazelisk reads `.bazelversion` file, install and runs correct version of bazel.
+ 4.2.1
+ 4.x
+ latest
+ last_rc (latest release candidate)
+ last_green (last commit with green pipeline)

Buildifier helps with formatting Bazel files and detects bad practices and
deprecated functionality. Can also automatically fix some issue.

```shell
# By default runs in fix mode
buildifier --mode=check --lint=off -v -r .

# Run fix mode for lint issues
buildifier --mode=fix --lint=fix -v -r .
# View issue that were not fixed automatically
buildifier --mode=fix --lint=warn -v -r .
```

To enable bazel completions, run bazel build //scripts:fish_completion and copy the resulting script from bazel-bin/scripts/bazel.fish to ~/.config/fish/completions/bazel.fish.


Bazel VSCode extension:
+ Bazel: Buildifier Fix On Format - enable
+ Bazel: Enable Code Lens - enable
+ Bazel: Queries Share Server - enable
## BUILD file

BUILD - defines a build unit, separate directory (package)

## Label

Define target

// - root of the repo

1. optional repo name
2. path after slashes defines the package, then a colon
3. target name (could be a rule or file)

Omitting a target name implifies a default target name, should have the same
name as the package (last part in the path, meaning name of directory)

If already in the same directory as the target, full path can be ommitted
(:main)

## Visibility

BP is limitting visibility as much as possible.
`package(default_visibility = ["//visibility:private])

## Imports

`load("<label>", "target")`

# Outputs

bazel-bin/path/to/package/target (read only)

# bazel run

pass `--` to split arguments to the program
```
bazel run <path>:<target> -- --arg1 --arg2
```

## Testing

attributes:
shard_count
tags:
    local
    remote
    exclusive - run by itself

# Artifacts

Bazel is artifact-based build system - artifacts need to be created and there
are dependencies between them.

Each target is composed of inputs, outputs and an action to generate outputs
from inputs. If a tool is needed for generation actions, it is also considered
as an input.

