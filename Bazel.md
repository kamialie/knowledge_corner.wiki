# Bazel

Bazel is artifact-based build system - artifacts need to be created and there
are dependencies between them.
Each target is composed of inputs, outputs and an action to generate outputs
from inputs. If a tool is needed for generation actions, it is also considered
as an input.

Other Bazel features:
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

## Caching

Each artifact and action has a corresponding generated fingerprint (hash).
Given the fingerprint of inputs and action, a fingerprint of output can be
generated. A cached artifact can then be retrieved from a key value store using
this fingerprint.

Reproducible build is the one that produces bit-by-bit same output given same
set of inputs, build environment and build command.

In Bazel an artifact should declare all it's dependencies; common rules expose:
+ srcs - list of files that need to be processed by the rule; some rules might
  expose additional parameters for input files, e.g. header files
+ deps - list of targets that the target depends on, only direct dependencies
+ data - list of files that are needed at runtime, e.g. config files, other
  binaries, etc

```starlark
filegroup(
    name = "config",
    srcs = ["config.json"],
)

cc_library(
    name = "lib",
    srcs = ["library.cpp"],
    hdrs = ["library.h"],
)

cc_binary(
    name = "hello_world",
    srcs = ["main.cpp"],
    data = [":config"],
    deps = [":lib"],
)
```

## External dependencies

`git_repository` - clone external git repository. With `new_git_repository` one
can also specify own BUILD and WORKSPACE files.

`http_archive` - download http archive, BUILD and WORKSPACE files can be
provided.

`http_file` - download a single file from URL and expose it as a file group.

`maybe` - add a repository only if it is not already present. To be used in
combination with `git_repository` and `http_archive`.
```starlark
maybe(
    name = "bazel_skylib",
    repo_rule = git_repository,
    remote = "...",
    tag = "...",
)
```

Import external dependency. After `@` specify the name of the dependency, after
`//` specify location of the target.
```starlark
load("@bazel_skylib//lib:versions.bzl", "versions")
```

Reference external dependency:
```starlark
cc_binary(
    name = "foo",
    deps = ["@external_dep_name//:target_a"],
)
```

## Dependency graph

Bazel query is used to show depenencies between targets. Depending on the build
phase (load, analize, build) different graphs are used.
+ query - after loading phase
+ cquery - after analysis phase (preferred, but doesn't have all the features
  of query)
+ aquery - also after analysis with a focus on actions

Usage:
+ Get dependencies of a specific target
    ```shell
    bazel cquery "deps(//taget)"
    ```
+ Is a target depending on another target? How?
    ```shell
    # All possible paths between 2 artifacts
    # ... represents any target
    bazel cquery "allpaths(//my_target, //folder/...)"
    # Get a single path between targets
    bazel cquery "somepath(//my_target, //folder:my_other_target)"
    ```
+ What targets are depending on this target?
    ```shell
    bazel cquery "rdeps(..., //my_target)"
    ```

Use `--notool_deps` and `--noimplicit_deps` to filter out implicit
dependencies, e.g. compiler.

# Tools

### Bazelisk

Bazelisk reads `.bazelversion` file, install and runs correct version of bazel.
+ 4.2.1
+ 4.x
+ latest
+ last_rc (latest release candidate)
+ last_green (last commit with green pipeline)


### Buildifier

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

### VSCode extention

Bazel VSCode extension:
+ Bazel: Buildifier Fix On Format - enable
+ Bazel: Enable Code Lens - enable
+ Bazel: Queries Share Server - enable

# BUILD file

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
`package(default_visibility = ["//visibility:private])`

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

