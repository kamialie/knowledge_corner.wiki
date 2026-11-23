# Bazel

Bazel exec properties as platform properties on the buildbarn runner, both part of Platform message of REAPI

+ [General concepts](#general-concepts)
    + [Bazel server](#Bazel-server)
    + [Label](#label)
    + [BUILD file](#build-file)
    + [Dependencies](#dependencies)
    + [Visibility](#visibility)
    + [Dependency graph](#dependency-graph)
    + [Configuration](#configuration)
    + [Hermeticity](#configuration)
+ [External Dependencies](#external-dependencies)
+ [Commands](#commands)
    + [Build](#build)
    + [Run](#run)
    + [Test](#test)
+ [Speed up builds](#speed-up-builds)
    + [Caching](#caching)
    + [Remote Execution](#remote-execution)
+ [Tools](#tools)
+ [Extending bazel](#extending-bazel)
    + [Macro](#macro)
    + [Rule](#rule)
+ [Configure](#configure)
    + [Platform](#platform)
    + [Toolchain](#toolchain)
    + [Workspace](#workspace)
+ [Links](#links)

Bazel is an artifact-based build system - _buildfiles_ describe a set of
artifacts to build; these artifacts are also referenced to declare dependencies.

Artifact corresponds to _target_, basic element in Bazel build file. In
simplest form a target includes a name, sources, and dependencies. Sources and
dependencies form inputs; tools that run these inputs to produce outputs are
also treated as inputs. _Action_ is the lowest-level composable unit - it
declares inputs, outputs and what tool needs to run to produce those outputs.

Some of Bazel features:
+ Hermeticity
+ Caching (build/test artifacts, repositories, action graph)
+ Remote API (remote cache, remote execution)
+ High parallelism

[Evaluation model](https://bazel.build/extending/concepts#evaluation-model)
+ loading (run load statements, instantiate rules, evaluate macros)
+ analysis (execute implementation functions of rules, which instantiate
  actions, thus, generate action graph)
+ execution (execute actions from action graph)

[Bazel glossary](https://bazel.build/reference/glossary).

# General concepts

Source files are organized in _repositories_ or _repos_, which is a directory
tree with a marker file at its root - either MODULE.bazel or REPO.bazel.
Repository where Bazel command is run is _main repo_. External repos are
created via repo rules; [external dependencies overview](https://bazel.build/external/overview).

_Workspace_ is an environment shared by all Bazel commands that run in the same
_main repo_, which also includes external repos.

A directory containing a __BUILD__ file defines a package (can also be called
__BUILD.bazel__), which is a primary unit of code organization. A directory
inside a package is part of that package only if it does not contain another
BUILD file inside.

_Targets_ are defined in BUILD files, and can be of type _file_ or _rule_ (rule
instantiation). Files can be source files or generated files, which are files
that are not checked in and are generated from source files.

[Package group](https://bazel.build/reference/be/functions#package_group) is a
special function that groups related packages to be used in visibility setup,
e.g. limit access to certain rules.

## Bazel server

Starts when the first command is run in the workspace, and keeps running
in the background; follow up commands use the same server. Caches
information of the analysis phase. Stop the server with `bazel
shutdown`.

## Label

_Label_ is a target identifier. The canonical format is
`@@repository_name//package_name/subpackage:target`. Depending on the context
some parts can be omitted. Omitting different parts assumes the
following:
+ `//package/subpackage:target` - same repository where label is located
+ `@//package/subpackage:target` - main repository
+ `//package/subpackage` - target with the same name as the package
  assumed, in this case target `subpackage`
+ `:target` - same package where label is located; colon may be omitted as
  well, by convention colon is omitted for files, but retailed for rules

Wildcards can be used to refer to multiple targets. :
+ `//package/subpackage:all` - all targets inside a package
+ `//package/...` - all targets from the package and subpackages

Targets marked with `tags = ["manual"]` are skipped when wildcards are used.
Same applies to targets that are not compatible with the target platform,
e.g. `target_compatible_with = ["@platforms//cpu:arm"]`.

[Documentation reference on target patterns](https://bazel.build/run/build#specifying-build-targets).

+ [target name specification](https://bazel.build/concepts/labels#target-names)
+ [package name specification](https://bazel.build/concepts/labels#package-names)

## BUILD file

BUILD file may be named `BUILD` or `BUILD.bazel` (latter takes precedence).
File is evaluated using [Starlark](https://github.com/bazelbuild/starlark/). In
general order of items doesn't matter.

To enforce clean separation between code and data (BUILD files should only
include data) functions are declared in `.bzl` files, and can be loaded with
`load("//foo/bar:file.bzl", "some_library")` statements - these can not include
variables, and must appear at top-level. First argument is a label, which can
also be relative - in that case it should start with a colon. Load supports
aliases - `load("//foo/bar:file.bzl", library_alias = "some_library")`. Symbols
that start with `_` in .bzl file can not be loaded.

[BUILD file style guide](https://bazel.build/build/style-guide).

Recursive globs, `glob(["**/*.java"])`, skip subdirectories that contain BUILD
files, and, thus, should be avoided for source files. It is much better to
define BUILD file per subdirectory, which will improve parallelism and caching.

## Dependencies

https://bazel.build/concepts/dependencies

Target's _direct_ dependencies are other targets that are reachable by a path
of length 1 in the dependency graph. _Transitive_ dependencies - any length.

_Actual_ dependency is the one that must be present and up-to-date for a
dependent target to be built correctly. A _declared_ dependency is the one that
has a dependency edge in dependency graph. For correct build declared
dependencies graph should be an overapproximation of actual dependency graph,
but not too much to have redundant dependencies that make builds slower and/or
artifacts larger - ideally every actual dependency should be declared, but not
more; indirect dependencies should not be declared (A depends on B, which
depends on C; for A only B should be declared, unless it also makes use of C
directly).

`data` attribute of rules reflect files that are needed during execution, but
not build, e.g. unit test needs a file to compare with an output file. In
tests, these files can be reached via `${TEST_SRCDIR}/workspace/path/to/data/file`.

It is not recommended to _depend_ on a directory, e.g. `data = [“testdata/”]`
to implicitly depend on all of its contents, as directories change only on file
addition/deletion, but not edits. Use [glob()](https://bazel.build/reference/be/functions#glob)
function instead - `data = glob([“testdata/**”])`. Only valid use case would be
file names that are not valid labels. __Directory__ labels can only be used in
`data` property.

[Runfiles](https://bazel.build/concepts/runfiles) are a set of files that a
target depends on during runtime (as opposed to build time). Usually rules come
with language specific libraries that allow to construct a proper path to
runfiles, e.g. add `deps = ["@rules_cc//cc/runfiles"]` for cc targets.

## Visibility

_Target visibility_ controls who can depend on given target - can specify it as
label in rule attributes. Visibility violation fails during analysis phase.

All rule targets have `visibility` attribute, that takes a list of labels.
+ `//visibility:public` - all packages can use it
+ `//visibility:private` - only targets within same package can use it
+ `//foo/bar:__pkg__` - grant access to `//foo/bar`, but not to its subpackages
+ `"//foo/bar:__subpackages__"` - grant access to `//foo/bar`, and to its direct
  and indirect subpackages
+ `//some_pkg:my_package_group` - grant access to all packages within the
  [package group](https://bazel.build/reference/be/functions#package_group);
  note that package group has different syntax

TODO: continue from https://bazel.build/concepts/visibility#rule-target-visibility.


Visibility check can be disabled (for prototyping) with a
`--check_visibility=false` flag.

By default packages are isolated from each other, and targets are visible only
to other targets within the same package. However, visibility can be configured
either individually for each target or for entire package:
  targets/packages

Provide default setting for a package:
```python
package(default_visibility = ["//visibility:private])
```

Provide explicit setting for a target:
```python
cc_binary(
    visibility = ["//visibility:public"],
)
```

## Dependency graph

Bazel query is used to show dependencies between targets. Depending on the build
phase (load, analyze, build) different graphs are used.
+ query - after loading phase; assumes all branches from the select
+ cquery - post-analysis query on dependency graph
+ aquery - query on post-analysis action graph (focus is on actions)

Usage:
+ Get dependencies of a specific target:
    ```shell
    bazel cquery "deps(//package:target)"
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
+ Where are targets located?
    ```shell
    bazel query --output=location @external_dependency//...
    ```
+ Source files of the dependencies of specified target:
    ```shell
    bazel query 'kind("source_file", deps(//package:target)' --noimplicit_deps
    ```
+ Build files of the dependencies:
    ```shell
    bazel query "buildfiles(deps(//package:target))" --noimplicit_deps
    ```
+ Discover available Java toolchains
    ```shell
    bazel query 'kind(java_runtime, @bazel_tools//tools/jdk:all)'
    ```

Use `--notool_deps` and `--noimplicit_deps` to filter out implicit
dependencies, e.g. compiler.

## Configuration

Set of common build options can be specified in `.bazelrc` file. This file can
be in a system RC file, workspace, home or at arbitrary location.
`--bazelrc=<path` can be passed to import arbitrary rc file and can be
specified multiple times; value of `/dev/null` means any subsequent values are
ignored.

`import`, `try-import` (do not fail if specified file does not exist), and
`try-import-if-bazel-version` (conditionally) can be used to import another rc
file. Options specified later overwrite previous ones; treat import as
literally placing contents in place.

`startup` options go before Bazel command. More on those - `bazel help
startup_options`. `common` options apply to all commands that support them;
options that are not supported by some commands are ignored, value should always
be valid for each command. `always` applies to all commands, and fails if some
commands don't support it. _command_ applies options only to specified command
and all commands that inherit from it, e.g. `test` inherits from `build`.
Arguments don't have to be only options, e.g. builds target is a valid
argument.

Options can be grouped by name by adding `:name` suffix. These are ignored by
default, unless `--config=name` is specified explicitly on the command line or
in rc file. Options are expanded in-place.
```
build:test --strip=never --test_timout=3600
```

To avoid unintentional name sharing personal rc file configs should be
prepended with `_`.

# Hermeticity

Hermetic builds are ensured via:
+ toolchains
+ filesystem sandboxing (via LXC on Linux, same as what is behind Docker)
+ network sandboxing

Basic sandboxing is file system sandbox is a working directory that contains
only known inputs. This doesn't restrict accessing entire filesystem though.
Proper restriction is enforced via namespaces on supported platforms - in those
environments processes can not reach or modify files outside working directory,
which ensures reproducibility; `execroot` directory is constructed for each
action, which contains all inputs.

[Troubleshooting non-hermetic builds](https://bazel.build/basics/hermeticity#troubleshooting-nonhermeticity).

# External dependencies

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

Convert sha-256 (hex) checksum to a value that can be passed in `integrity`
field for `http_archive` in MODULE.bazel (or for Bazel module):
```shell
echo -n 450841e28b8307ff8590954f40476bd722c2bffe4d6e981ed8ac7f62d34464a0 | xxd -r -p | base64
```

# Commands

[Label](#label)s are used to specify individual targets; these are also valid
target pattern for Bazel commands. However, target patterns can also specify
multiple targets with wildcards:
+ `//foo/bar:all` - all targets in `foo/bar` package
+ `//foo/…` - all rule targets in all packages beneath the directory `foo`
+ `//…` - all rule targets in the main repository

Many commands also accept a list of targets; all of them also accept `negation`
prefix, which is used to remove set of targets from preceding set; removal is
not guaranteed though - a specific target may be a dependency, and, thus, will
be built.
```shell
bazel build foo/... bar/...
bazel build -- foo/... -foo/bar/...
```

Targets with `tags = ["manual"]` are not included in the wildcards.

Build phases:

__Loading__ - all necessary BUILD files for initial targets and their transitive
dependencies are loaded, parsed and cached. Typical errors: package not found,
target not found, lexical and grammatical errors in BUILD files, and evaluation
errors. Bazel query runs on top of loading phase.

__Analysis__ - semantic analysis and validation of each build rule, construction
of dependency graph, determination what work has to be done. Results are
cached. Typical errors: inappropriate dependencies, invalid rule inputs,
rule-specific errors.

__Execution__ - actions executed to return requested artifacts. Typical errors:
missing source files, build tool errors, build tool failure to produce
expected result.

Bazel outputs is available in command log, which contains merged stdout and
stderr of the most recent Bazel command.
```shell
bazel info command_log
```

Output can be also altered by `--noshow_progress` (good for scripts to parse
later), and `--show_result n` (should be large to be able to include all
targets).

## Build

Builds specified targets. `bazel help build` - get all available options;
add `--long` to also include explanations.

Popular options:
+ `--keep_going` - build commands builds all dependencies that are needed
  for the target as well; this options changes the default behavior to stop
  on the first error, so that it tries to build as many targets as possible.
  None-zero exit code is returned, if error was found.
+ `--jobs=<n>` - number of jobs to run in parallel is decided by Bazel
  based on available and consumed CPU and RAM. This parameter further limits
  number of parallel jobs to run.
+ `--platform=//platforms:<name>` - specify target platform that is different
  than the system.
+ `--toolchain_resolution_debug=.\*` - informs on the different
  toolchains that were considered and the one that has been selected. Accepts a
  regular expression, `.\*` shows all information.
+ `--verbose_failures` - if a commands fails, prints the full command line
+ `--nobuild` - to force running only the analysis phase. Helps to narrow
  down analysis phase errors.
+ `--subcommands=pretty_print` - useful to know what commands get executed
  during a build. Produces a lot of output, useful only for debugging.
+ `--config=<name>` - pull additional options from .bazelrc file
    ```
    build:new_config --option1
    build:new_config --option2
    ```
+ `--announce_rc` - show all options taken from .bazelrc file
+ `--spawn_strategy=local` - disable sandbox for debugging hermeticity
+ [--show-result](https://bazel.build/docs/user-manual#show-result) - tune the
  final output of a build command; can be easily consumed by scripts

`fetch` command can be used to pre-fetch build dependencies. `--fetch=false`
with a build command will disable fetching during build.
```shell
# Fetch dependencies of the specified targets
bazel fetch //foo:bar //bar:baz
# Fetch all dependencies in the workspace
bazel fetch //...
# With Bzlmod fetch all dependencies
bazel fetch
```

## Run

Runs the specified targets. Pass parameters to the executable after `--`,
`bazel run <path>:<target> -- --arg1 --arg2`. All _build_ options can be used
with _run_ command; this also means that all _build_ options in the bazelrc
file are applied to _run_ command automatically.

Popular options:
+ `--run_under=<path>` - run target through another program, e.g.
  analyzers; `--run_under=/usr/bin/valgrind --quite`. Any command that
  accepts a program can be specified (including scrpits).

## Test

Builds and runs specified test targets. All bazel _build_ options can be
specified to bazel _test_. If nothing has changed, bazel doesn't rerun a
test that has passed before; in the summary it is marked as _cached_.

Popular options:
+ `test_output` - change test output behaviour
    + summary (default) - list of failed and succedeed test without logs
    + streamed - real time test logs, but tests won't run in parallel
    + errors - print logs of failed tests
    + all - logs of all tests
+ `--test_env=FOO=bar` - customize test runner environment (runs all tests); can be specified multiple times.
+ `--test_arg=arg1` - specify arguments to be passed to test
  executable; can be specified multiple times.
+ `--flaky_test_attempts=4` - if test fails, it is run up to N times, and it if
  passes, it is marked as flaky in the summary.

# Speed up builds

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
+ deps - list of targets that the target depends on, only direct dependencies, compile time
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

Different types of cache:
+ Bazel server
+ Output directory
+ Repository cache
+ Disk cache
+ Remote cache

Key value storage of fingerprint of the output (generated from fingerprints
of the set of inputs and the action and an artifact can be local (disk cache)
or remote.

### Output directory

Directory used by actions; contains final outputs and all intermediate
files. [Output directory layout](https://bazel.build/remote/output-directories).
`bazel clean` deletes contents of execroot, while `--expunge` options
deletes everything under `_bazel_$USER`.

### Repository cache

Stores the files downloaded when fetching external repositories; enabled by
default. Location can be found with `bazel info repository_cache`. Change
default location with `--repository_cache=<absolute_path>` (disable by
setting it to empty string). Files stored in repository cache are shared across
workspaces and Bazel installations. Each time a file is fetched, its time stamp
gets updated. Repository cache is never cleaned up automatically.

Bazel also may fetch its own implicit dependencies on the first run, which it
stores in repository cache. To achieve airgapped build this can be done once on
a machine with network access with a custom `--repository_cache` value and then
passed on to isolated machine.

### Disk cache

Local key value store of fingerprints and artifacts. Here Bazel writes
actions and action outputs. Useful if multiple of workspaces or branches of
the same projects are used. Disabled by default, enable with
`--disk_cache=<absolute_path>`. Might use a lot of disk space, and is not
automatically cleaned.

### Remote cache

Same as disk cache, but remote. Disabled by default, enable with
`--remote_cache=<uri_to_remote_cache>`. Disable uploading local results with
`---remote_upload_local_results=false`.

## Remote execution

[Home page](https://bazel.build/remote/rbe).

Once `--remote_executor` is set Bazel fetches as much prebuilt artifacts as
possible. To benefit from remote farm, but not fetch anything that was built
before pass big `--noremote_accept_cached` flag.

# Tools

### Bazelisk

[Bazelisk](https://github.com/bazelbuild/bazelisk) reads `.bazelversion` file,
installs and runs specified version of bazel. It is safe to simply alias `bazel`
to `bazelisk`.
+ 4.2.1
+ 4.x
+ latest
+ last_rc (latest release candidate)
+ last_green (last commit with green pipeline)

TODO: read https://bazel.build/release to add testing new version with bazelisk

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

To enable bazel completions, run `bazel build //scripts:fish_completion` and
copy the resulting script from `bazel-bin/scripts/bazel.fish` to
`~/.config/fish/completions/bazel.fish`.

### Buildozer

[Buildozer](https://github.com/bazel-contrib/buildtools/blob/main/buildozer/README.md)
is a command line tool to edit multiple BUILD files.

### Bazel watcher

[Bazel watcher](https://github.com/bazelbuild/bazel-watcher) monitors source
files and automatically runs builds/tests when they change.

### VSCode extention

Bazel VSCode extension:
+ Bazel: Buildifier Fix On Format - enable
+ Bazel: Enable Code Lens - enable
+ Bazel: Queries Share Server - enable

# Extending Bazel

## Macro

A function that instantiates Bazel rule. Helps to group rules and/or remove code
duplication. Evaluated during loading phase, after which rule is created by
macro is treated the same as all other code by Bazel.

Defined in `.bzl` file, then imported in BUILD file to be used.

+ .bzl:
    ```python
    def cc_google_test(name, srcs, deps, visibility = None, **kwargs):
        # Since cc_test rule is native, have to have a native prefix
        native.cc_test(
            name = name,
            srcs = srcs,
            deps = deps + [
                "googletest//:gtest",
                "googletest//:gtest_main",
            ],
            visibility = visibility,
            **kwargs
        )

    def cc_tested_library(name, srcs, hdrs, tests, lib_deps = None, test_deps = None, visibility = None):
        native.cc_library(
            name = name,
            srcs = srcs,
            hdrs = hdrs,
            deps = lib_deps,
            visibility = visibility,
        )

        cc_google_test(
            name = name + "_test",
            srcs = tests,
            deps = [name] + (test_deps if test_deps else []),
            visibility = ["//visibility:private"],
        )
    ```
+ BUILD
    ```python
    cc_library(
        name = "my_lib",
        srcs = ["my_lib.cpp"],
        hdrs = ["my_lib.h"],
    )

    cc_test(
        name = "my_lib_test",
        srcs = ["my_lib_test.cpp"],
        deps = [
            "my_lib",
            "googletest//:gtest",
            "googletest//:gtest_main",
        ]
    )

    cc_google_test(
        name = "my_lib_test",
        srcs = ["my_lib_test.cpp"],
        deps = ["my_lib"],
    )

    cc_tested_library(
        name = "my_lib"
        srcs = ["my_lib.cpp"],
        hdrs = ["my_lib.h"],
        tests = ["my_lib_test.cpp"],
    )
    ```

Test macro, shows the code after macro expansion. Additional 3
parameters help to identify where macro is located and which one is used:
`generator_name`, `generator_function`, `generator_location`:
```shell
bazel query ... --output=build
```

More on macros:
+ [Creating a Macro](https://bazel.build/rules/macro-tutorial)
+ [Macros](https://bazel.build/extending/macros)

## Rule

Bazel rule is a set of instructions that describe how to create
outputs/artifacts. In general a rule lists required inputs, what outputs would
be created, and action(s) that need to run to create these outputs.

["Bazel sandwich"](https://github.com/bazelbuild/bazel-website/blob/master/designs/_posts/2016-08-04-extensibility-for-native-rules.md)
principle is one of the properties of a good ruleset. This particular property
ensures that a ruleset is extensible and interoperable.

Simple rule:
+ .bzl
    ```bazel
    # Always one and only parameter - ctx
    def _sample_rule_impl(ctx):
        out = ctx.actions.declare_file(ctx.label.name)
        ctx.actions.write(
            output = out,
            content = "File generate by test rule",
        )
        return [DefaultInfo(files = depset([out]))]

    sample_rule = rule(
        implementation = _sample_rule_impl,
    )
    ```
+ BUILD
    ```bazel
    sample_rule(
        name = "generated_file",
    )
    ```

More complex rule. Common parameters can always be provides, so `name` doesn't have to be defined in the attribute.
+ .bzl
    ```bazel
    def _configure_file_impl(ctx):
        ctx.actions.expand_template(
            output = ctx.outputs.out,
            template = ctx.file.template,
            substitutions = ctx.attr.substitutions,
        )

    configure_file = rule(
        implementation = _configure_file_impl,
        attrs = {
            # Could be an output of another rule, so mark it as label
            "template": attr.label(
                # Allow only single file to be used, and limit extension
                allow_single_file = [".tpl"],
                mandatory = True,
            ),
            # Since output file is declared in attributes,
            # no need to use DefaultInfo provider to express
            # that this file can be used by targets
            "out": attr.output(mandatory = True),
            "substitutions": attr.string_dict(mandatory = True),
        }
    )
    ```
+ BUILD
    ```bazel
    configure_file(
        name = "configured_file",
        template = "template.tpl",
        out = "my_file.txt",
        substitutions = {
            "{NAME}": "foo",
            "{SURNAME}: "bar",
        }
    )
    ```


Common ctx actions:
+ write
+ declare_directory
+ declare_file
+ declare_symlink
+ do_nothing
+ expand_template
+ run
+ run_shell
+ symlink
+ write

More on rules:
+ [Rules](https://bazel.build/rules/)
+ [Rules tutorial](https://bazel.build/rules/rules-tutorial)
+ [Creating rules](https://bazel.build/extending/rules)
+ [How to optimize performance](https://bazel.build/rules/performance)
+ [How to test rules](https://bazel.build/rules/testing)
+ [Considerations for creating community rules](https://bazel.build/rules/testing)
+ [Template for creating a rules repository](https://github.com/bazel-contrib/rules-template)

### genrule

A rule that produces at least one output; inputs are optional. The action
invokes a bash command. [Docs](https://bazel.build/reference/be/general#genrule)

Simple genrule:
```python
# BUILD file
genrule(
    name = "env",
    outs = ["env.txt"],
    cmd_bash = "env > $@",
)
```

Predefined genrule variables:
+ `OUTS` - list of outputs; `$@` - single output file
+ `SRCS` - list of inputs; `$<` - single input file
+ `RULEDIR` - output directory of a rule

# Configure

+ exec configuration - building tools during the build
+ target configuration (request configuration) - what was ultimately requested,
  where the binary being built will run

Some tools must be built twice, if exec and target configurations differ, and
this might appear in the progress messages. It is also advisable to keep exec
and target configurations separate to avoid unnecessary rebuild, as some build
options are shared by default.

## Platform

TODO: review https://bazel.build/concepts/platforms
A constraint is distinguished property of a build or machine, e.g. CPU
architecture, OS, absence or presence of a GPU, etc; basically anything that can
meaningfully distinguish machines for orchestration. Simple constraint:
```bazel
constraint_setting(name = "rendering_drivers")

constraint_value(
    name = "opengl",
    constraint_setting = ":rendering_drivers",
))

platform(
    name = "windows_32_bits_opengl",
    constraint_values = [
        "@platforms//os:windows",
        "@platforms//cpu:x86_32",
        ":opengl",
    ]
)
```

A platform is a set of constraints; a custom constraint or set can also be
created. Constraints can be used to skip incompatible targets, use right
toolchain, select right dependency and more. `--platforms` defaults to
`@platforms//host` (aliased as `@bazel_tools//tools:host_platform`).
Simple custom platform:
```bazel
platform(
    name = "windows_32_bits",
    constraint_values = [
        "@platforms//os:windows",
        "@platforms//cpu:x86_32",
    ],
)
```

[Canonical Bazel Platforms](#https://github.com/bazelbuild/platforms)
maintained by Bazel team.

Bazel recognizes following environments:
+ Host - where Bazel is executed; `--host_platform`
+ Execution - where actions are run; for compile languages this is also where
  code is compiled
+ Target - where final targets are executed, `--platforms`

Build types:
+ single-platform - host, execution, target platforms are the same
+ cross-compilation - host and execution are the same, target is different
+ multi-platform - host, execution, and target are different

Platforms can be used to reflect compatibility. Incompatible targets are
skipped when building with wildcards (`//...` or `//:all`). 
```bazel
cc_library(
    name = "linux_only_lib",
    srcs = ["linux_only_lib.cpp"],
    target_compatible_with = [
        "@platforms//os:linux",
    ]
)
```

Special `@platforms//:incompatible` is used to explicitly reflect
incompatibility; makes sense only together with select statement - either
specify it as default branch or explicitly for certain branch.
```bazel
 cc_library(
    name = "unixish_lib",
    srcs = ["unixish_lib.cc"],
    target_compatible_with = select({
        "@platforms//os:osx": [],
        "@platforms//os:linux": [],
        "//conditions:default": ["@platforms//:incompatible"],
    }),
)
```

## Config and select

Custom configurations allow building different versions of a product.
These config settings can be used to conditionally select targets (select
statements). Platform constraints can also be used in select statements.

Flags can be of type int, boolean or string.

Only one branch of the select statement can be selected; in case none of the
branches match an error is thrown by bazel. Use `//conditions:default` to
to have an else clause. To specify a flag - `bazel run :sum_lib --//:sum=rounding`.
General form is `--<target>=<value`, e.g. `--//:sum=rounding` in the same repo,
`--@build_settings//:sum=rounding` in external repo.
```bazel
load("@bazel_skylib//rules:common_settings.bzl", "string_flag")

string_flag(
    name = "sum",
    # Default value
    build_setting_default = "accurate",
)

# Possible values of the flag
config_setting(
    name = "accurate_config",
    flag_values = {
        ":sum": "accurate",
    },
)

config_setting(
    name = "rounding_config",
    flag_values = {
        ":sum": "rounding",
    },
)

cc_library(
    name = "sum_lib",
    srcs = select({
        ":accurate_config": ["sum_lib.cpp"],
        ":rounding_config": ["sum_rounding_lib.cpp"],
        # "//conditions:default": [],
    })
)
```

## Toolchain

Toolchain describes a set of tools to be used by a rule. Contents depend on a
language and/or the rule.
[Documentation](https://bazel.build/extending/toolchains).

Depending on a platform different tools might be needed, thus, toolchain
compatibility can also be specified:
+ exec_compatible_with - execution environment constraints
+ target_compatible_with - target platform constraints

Custom toolchains can also be created. Provide one with
`--extra_toolchains` parameter in cli or .bazelrc file or
`register_toolchains` command in WORKSPACE file.

## Workspace

By default Bazel keeps metadata about the build in
`bazel-out/stable-status.txt` (all keys that start with `STABLE_`) and
`bazel-out/volatile-status.txt` (remaining keys).

`--workspace_status_command=<program>` can be used to append custom information
to status files - the program must output lines of key/value pairs (first space
is a separator), key is only upper case letters and underscores. Disable
retrieving workspace status with `--workspace_status_command=/bin/true`.

Bazel invalidates actions that depend on keys in the `stable-status` file,
thus, values should change rarely. _Volatile_ keys are expected to change all
the time - Bazel pretends that _volatile-status_ file never changes, and only
runs depended actions if other inputs have changed.

# Links

+ [Getting started](https://bazel.build/start/) - tutorials
+ [User guide](https://bazel.build/docs/) - deep dive into specific
  topic
+ [Reference](https://bazel.build/reference/) - very specific question,
  e.g. cli parameter or syntax detail
+ [Extending bazel](https://bazel.build/extending/)

Communications:
+ [Slack channel](https://slack.bazel.build/)
+ [Mailing list for bazel users](https://groups.google.com/g/bazel-discuss)
+ [Mailing list for bazel developers](https://groups.google.com/g/bazel-dev)

Hands on:
+ [Bazel examples](https://github.com/bazelbuild/examples)
+ [Community rules](https://bazel.build/community/recommended-rules)

# symbolic macros

when running bazel label must match the rule name inside the macro, not the
macro name.

Bazel treats disk cache as remote, so commands with disk_cache are affected
by flags like remote_download_minimal

# Resources

[awesome-bazel](https://awesomebazel.com/) - curated list of Bazel rules,
tooling and resources.
[ Build Systems and Build Philosophy](https://abseil.io/resources/swe-book/html/ch18.html) -
a chapter from _Software Engineering at Google_ book

https://bazel.build/configure/best-practices
