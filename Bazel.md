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
