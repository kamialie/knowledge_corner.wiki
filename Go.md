# Go

+ [Data types](#data-types)
	+ [Simple types](#simple-types)
	+ [Pointer](#pointer)
	+ [Constant](#constant)
        + [iota](#iota)
    + [Aggregate data types](#aggregate-data-types)
+ [Code structure](#code-structure)
	+ [Function](#function)
	+ [Package](#package)
	+ [Documentation](#documentation)
+ [Program flow](#program-flow)
	+ [Conditionals](#conditionals)
	+ [Loops](#loops)
	+ [Deferred function](#deferred-function)
	+ [Panic](#panic)
	+ [Goto](#gopo)
+ [Object orientation and polymorphism](#object-orientation-and-polymorphism)
    + [Method](#method)
    + [Interface](#interface)
    + [Generic](#generic)
+ [Concurrency](#concurrency)
+ [Standard library](#standard-library)
+ [CLI](#cli)
    + [doc](#doc)
+ [IDE](#ide)
+ [Frameworks](#frameworks)
+ [Resources](#resources)

Language characteristics:
+ Strong, static type system
+ C-inspired syntax
+ Multi-paradigm (procedural and object-oriented)
+ Garbage collector
+ Fully compiled
+ Rapid compilation
+ Single binary (however, intermediate libraries, plug-in systems are
  available)
+ Composite type system

Use cases:
+ Web services (moving data between servers)
+ Web applications (end user, html, etc)
+ DevOps space
+ GUI
+ Machine learning

Semi-colons are automatically added by compiler to the end of lines that do not
end with a symbol.

Sample program:
```go
package main

import (
	"fmt"
)

func main() {
	fmt.Println("Hello world!")
}
```
For build tool to produce an executable there must be a `main` function, which
will be an entrypoint, and it must reside in the `main` package.

# Data types

Go is statically-typed language. Variables can be declared explicitly or use
implicit initialization syntax (compiler determines the type).

Good rule of thumb is to use `var` when declaring variables that will be
initialized to their zero value, and to use short variable declaration, `:=`
when extra initialization of function call is to be provided.

## Simple types

[Go builtin](https://pkg.go.dev/builtin) - about simple types and more.

Declaring a variable:
```go
package main

func main() {
    // Verbose
    var i int
    i = 42

    // One line
    var f float32 = 3.14

    // Implicit initialization syntax
    var name = "Mike"
    // Short declaration syntax ":="
    firstName := "Name"

    // Complex type
    c := complex(3, 4)
    // Split real and imaginary parts; similarly declare multiple variables at
    // once
    r, i := real(c), imag(c)
    a, b := 3, 5

    // Variable block (does not require implicit declaration syntax `:=`):
    var(
        index = 1
    )
}
```

Dividing integers always is performed as integer division (remainder is
dropped); the result of a floating number division is a decimal number.

### Strings

String types:
+ "example" (with quotes) - interpreted string, handles escape characters as
  well
+ \`example\` (backticks) - raw string

---

### Numbers

Numeric types include integers, unsigned integers, floating point numbers, and
complex numbers. Common examples are int, uint, float32 and float64, complex64,
complex128 respectively.

---

### Boolean

Simply `true` or `false` value.

---

### Error types

Conventional interface for representing an error condition, with the nil value
representing no error. Represents almost any type or data type that has an error
method, meaning it can report what the actual error was.

## Pointer

Uninitialized pointer equals `nil`. Value can not be assigned through
uninitialized pointer, thus, it should be initialize with `new()` function
or getting an address of a pre-existing variable.
```go
package main

import "fmt"

func main() {
    var firstName *string = new(string)
    firstName = "Name"

    foo := "bar"
    ptr := &foo
    *ptr = "updated_bar"
    fmt.Println(ptr, *ptr)
}
```

## Constant

Constant must be declared at the time as initialization (same line). Value type
must be known at compile time. Implicitly typed constant (type is reevaluated
for each case) can be also declared on a package level (outside of any
function): either standalone or as `const` block.

Implicitly typed declaration marks a variable as a literal, which allows it to
be used in other contexts, e.g. assigning integer constant to floating point
variable type. Explicitly typed constant enforces that variable to be used only
when that specific type is allowed to be used.

Uninitialized constant gets the _constant expression_ of a previous constant,
e.g. 2 * 5.
```go
package main

import "fmt"

const(
    foo = "bar"
    b // "bar"
)

// Implicitly typed
const pi = 3.14

func main() {
    const pi float32 = 3.14

    const c = 3
    fmt.Println(c + 2)
    fmt.Println(c + 1.5)
}
```

### iota

Used only in the context of constant variables. Represents an expression, not a
literal value, which gets incremented on position within a block. Can also be
used in expressions. The value of `iota` resets with a new constant block.
```golang
package main

const(
    a = iota     // 0
    b            // 1
    c = 3 * iota // 6
)

const(
    d = iota // 0
)

const(
    e = 5
    f = iota // 1
)
```

## Aggregate data types

### Array

Fixed sized collection. All items must be of the same type. 2 arrays can be
compared, using `==` operator, - first, length and type are compared, then each
item is compared for equality.
```go
var arr [3]int
arr[0] = 1

implicit_arr := [3]int{1, 2, 3}

fmt.Println(len(arr))

// Arrays are copied by value
// arr2 is a distinct array with exactly same value
arr2 := arr
```

---

### Slice

Dynamically sized collection (reference type). Doesn't actually hold its own
data, but rather refers to underlying array (if data changes in that array, it
is also reflected in the slice as well). 2 slices can not be compared.
```go
// As opposed to array, no need to specify size
slice := []int{1, 2, 3}

// Add elements to the slice, put slice itself as first argument
slice = append(slice, 4)
// Remove elements from the slice; remove indices 1 and 2
// Requires experimental slices package as of 1.19
slice = slices.Delete(slice, 1, 3)

# starting from 1st element
s2 := slice[1:]
# up to but not including
s3 := slice[:2]
# starting and ending indexes
s4 := slice[1:2]

arr := [3]int{1, 2, 3}

# slice operator
# any changes to array are reflected in a slice and vice versa
# slice is sort of pointing to the array
slice := arr[:]
```

---

### Map

Similar to slice, map is a reference type - actual data is stored elsewhere. 2
maps can not be compared.
```golang
# Key of type string, value of type int
# All keys and all values should be of the same type as defined
m := map[string]int{"foo": 42}
fmt.Println(m["foo"])

// Update existing item or create new
m["bar"] = 21

delete(m, "foo")
```

Queries always return a result; for non-existing key the default value for the
type is returned, e.g. 0 for int. _Comma ok_ syntax can be used to determine,
if a value came from the map or not. `ok` is just a conventional name for
variable in this context; is of type boolean.
```go
v, ok := m["foo"]
```

---

### Struct

Fields can be any of types, but are fixed at compile time. Declaration and
definition must be separate. Each field is initialized to _zero value_.
Struct is a value type, like arrays, which means assignment operation creates a
separate value copy.
```go
// Anonymous structure
var s struct {
    name string
}

// Custom structure
type user struct {
	ID int
	firstName string
	lastName string
}

var u user
u.ID = 1
u.firstName = "Alex"

u2 := user{ID: 1, firstName: "Alex", lastName: "Dot"}
```

# Code structure

All `init` functions in any source file that are part of a program will be called
before the `main` functions.

[embed](https://pkg.go.dev/embed) allows to natively make external files
available in the program by including them in the binary.

## Function

```
func functiona_name(parameters)(return values) {
  function_body
}
```

### Parameters

Function parameters can stay unused - this won't cause compile error.
Parameters of the same type can be listed under single type as a list.

```go
func function_name(param1 int, param2 string) {
}

func function_name(param1, param2 int) {
}

func function_name(param1, param2 int) bool {
	return true
}
```

Variadic parameter transforms the type to a collection. Within a function acts
as a slice. Only one variadic parameter can be specified, and it must be
specified last. Function call accepts multiple values separated by comma.
```go
func print_names(names ...string) {
    for _, n : range names {
        println(n)
    }
}
// print_names("Alex", "Max", "Sam")
```

---

### Return value

Return value is optionally set. Multiple values can be returned. Common practice
is to return a value alongside _error_ (pointer type) in case function
encounters a problem. To ignore a return value use _write only variable_.
```go
import "errors"

func function_name(param1, param2 int) error {
	return errors.New("smth went wrong")
}

func function_name(param1, param2 int) (int, error) {
	return 1, nill
}

// write only variable
_, err = function_name()
```

Return values can also be _named_; in this case also a _naked_ return statement
can be used, _normal_ return statement can still be used as well (rarely used):
```go
func function_name(param1, param2 int) (result int, status error) {
    result := 1
    var status error = nil
	return // naked return, values can be optionally specified
    // return result, status
}
```

## Package

A _package_ is a directory located in the same space as `go.mod`, which
contains collection of source files that are compiled together (at least one
file). Packages can also be nested - another directory within a package that
has at least one source file is also a package (subpackage).

Any source file starts with a `package <value>` statement, _package
declaration_. All source files in a directory must use the same package name; by
convention that is either `main` or name of the directory. Should be short,
concise, and lowercase; prefer single word nouns, for multi-word names chain
names without spaces or underscores all in lowercase.

`main` package signals to Go command that it should be compiled into
executable; an executable must have a `main` package, which in turn must have a
`main()` function.

### Visibility mode

Functions, types, variables, and constants defined in sources files are members
of a package.

There are 2 visibility modes: package and public. Visibility mode determines
what importing code can see from a package. Package mode makes all members
visible within a package by default. Capitalized members, e.g. `type User
struct` have a public visibility, become part of public API of a package.
Public members are visible in imported packages. Same applies to structure
members.

---

### Package identifier

Name of directory becomes the name of the package. Package can be referenced
from the root package by appending it to path after slash.

Fully Qualified Package Name is used for imports; check also [identifiers](https://go.dev/ref/spec#Exported_identifiers).
To import a `bar` package in the root package in a module named `foo` (look in
`go.mod` file) the following identified is used - `foo/bar`.

---

### Imports

Standard library functions are located where Go is installed, `GOROOT`; custom
packages are located inside `GOPATH`, path to your workspace. Given `GOPATH` is
set to `/home/project:/home/libraries`, and Go is installed under `foo/bar` the
lookup order for `net/http` package would be:
```
/foo/bar/src/pkg/net/http
/home/project/src/net/http
/home/libraries/src/net/http
```

Remote imports can fetch packages from DVCS like GitHub. `go build` command
would still search packages under `GOPATH`, while `go get` fetches remote
package and places it on local disk.
```go
import "github.com/spf13/viper"
```

_Named import_ gives a package a new name; useful if there is more than one
packages with the same name (last folder name).
```go
import (
    "fmt"
    myfmt "mylib/fmt"
)
```

Blank identifier before a package listing in an import block allows
initialization (`init` functions) from a package to occur, even if no
identifiers are used.
```go
import(
  _ "github.com/sample"
)
```

---

### Init

Each package can define one or multiple `init()` function that are executed
before `main` function; good way to initialize variables, setup packages,
perform other bootstrapping. This function doesn't take any arguments, and
doesn't return any values. Multiple init functions with a single file are
executed in the same order as they are defined, across multiple files - based
on file name (alphabetically).

init function can work with other packages and variables, which means those are
executed before init function.

To enforce init function execution from a package that is not being referenced,
a blank identifier can be used.

---

### Internal package

Members are only accessible by parent and its children. Allows better
organization without leaking details. Declared by creating a `internal`
directory within a package.

## Module

A _module_ is a collection of related Go packages that are released together.

```shell
# Create go.mod file
$ go mod init <name>

# Add dependencies. Also creates go.sum file, if it didn't exist and updates
# go.mod. Version is optional.
$ go get <package_name>@<version>
# Upgrade all dependencies
$ go get -u

# Remove no longer used packages
# go mod tidy
```

Module versioning follows `v<major>.<minor>.<patch>-<pre_release>` model.
+ `v0.x.x` denotes module in development

### Vendoring

Basically managing all dependencies within the project instead of downloading
them to shared location. This means entire code can be built in isolated
environment.

```shell
# Enable vendoring. Creates "vendor" directory, where external dependencies
will be stored. "vendor/modules.txt" lists all dependencies.
$ go mod vendor -v
```

## Documentation

Comments follow C notation:
```go
// single line comment
var i // same line comment

/*
multiline comment
*/
```

Documentation is expected in certain places of any Go program. First, explain
what package provides and what it is used for. Start with _Package <name>_.
```go
// Package user provides ...
package user
```

Any public members of a package are also expected to be documented, such as
variables and functions. Start with the name of a member, e.g. _GetByID_
searches...:
```
// MaxUsers controls how many user can be handled at once.
const MaxUsers = 100

// GetByID searches for users using their employee ID.
func GetByID(id int) (User, bool) {}
```

# Program flow

If statements. _Initilizer_ can also be optionally specified; valid only on
first if clause, if multiple branches are also specified.
```go
i := 1
j := 2

if i == j {
	println("equal")
} else if i < 2 {
	println("less")
} else {
	println("more")
}

if k := 1, k == 1 {
    println("if with initializer")
}
```

Switch statements. _Break_ is implicit. Multiple case expression can be
specified, in which case OR logic is applied. _Initializer_ syntax can be used
here as well, similarly to if statements.
```go
method := "POST"
switch method {
case "POST":
    println("POST")
case "GET", var:
    println("GET")
    fallthrough
case "PUT":
    println("PUT")
default:
    println("default")
}
```

Logical switch is the one that has test expression set to `true`, so each case
checks if it evaluates to `true`. Since this is a common use case, `true` can
be omitted, in which case it is implied.
```go
switch i := 2, true {
case i < 5:
    println("i is less that 5")
case i < 10:
    println("i is less that 10")
default:
    println("i is greater or equal to 10")
}
```

`defer` keyword schedules an instruction to be executed after the function
returns; gets executed even if the function panics or terminates unexpectedly.
Commonly used when working with files:
```go
func reaFile() {
    file, err := os.Open("example.txt")
    if err != nil {
        return nil, err
    }

    defer file.Close()
}
```

## Loops

Basic loops:
+ infinite loop
	```go
	var i int
	for {
		if i == 5 {
			break
		}
		println(i)
		i += 1
	}
	```
+ loop till condition
	```go
	var i int
	for i < 5 {
		if i == 1 {
			continue
		}
		if i == 3 {
			break
		}
		i += 1
	}
	```
+ loop till condition with post clause
	```go
	for i := 0; i < 5; i++ {
		...
	}
	```

Looping over collections structure follows the form
`for key, value := range collection { ... }`. For slice and array a key is an
index.
```go
slice := []int{1, 2, 3}
// range keyword tells that the following identifier represents
// a collection, and returns key/value pair on each iteration
for i, v := range slice {
    println(i, v)
}

m := map[string]int{"one": 1, "two": 2}
for k, v := range m {
    println(k, v)
}
# Retrieve only keys
for k := range m {
    println(k)
}
# Retrieve only values using blank identifier
for _, v := range m {
    println(v)
}
```

## Deferred function

Perform additional statements after function exit and before returning focus to
the called. _Deferred statements_ are identified by `defer` keyword, and are
executed in the opposite order - last one registered is executed first.
```go
func main() {
    println("main 1")
    defer println("defer 1")
    println("main 2")
    defer println("defer 2")
}

/*
main 1
main 1
defer 2
defer 1
*/
```

## Panic

`panic` keyword immediately stops the execution of the current function and
returns focus to the called. If no recovery steps are present, this repeats
until program ultimately exits. Any type of data can be passed to a `panic`
function, e.g. string, slice, object.
```go
func example() {
    println("One")
    panic("Error message")
    println("Two")
}
```

Recover is done with `defer` concept and `recover` function. The latter
returns everything that was passed to `panic`. Once `recover` function is
called, Go assumes that _panic_ was handled and continues normal execution
of the calling function.
```go
func example() {
    defer func() {
        fmt.Prinln(recover())
    }()
    fmt.Prinln("One")
    panic("Error message")
    fmt.Prinln("Two")
}
```

Anonymous function executes even if no _panic_ occurred. `return` function
return `nil`, if _panic_ has no occurred, which can be used in an if statement
to perform recovery steps or not.

## Goto

```go
func example() {
    i := 10
    if i < 15 {
        goto my_label
    }
my_label:
    j := 42
    for ; i < 15; i++ {
        ...
    }
}
```

`goto` statement in Go follows 4 rules:
1. Can leave a block, e.g. if statement, for loop
2. Can jump to a containing block, e.g. function
3. Can no jump after variable declaration - if variable was not declared as
   part of normal sequential execution, it will not be known.
4. Can not jump directly into another block, e.g. any block at the same level
   as the block that was left.

# Object orientation and polymorphism

## Method

Multiple functions can be grouped via struct, thus, becoming _methods_. Method
needs a type to bind to. A _method receiver_ is between `func` and name of the
method. Thus, methods represents a tight coupling between a function and a
type - method only works in the context of a specific type.
```go
type someStruct struct {}

func (ss someStruct) func_name(param1 int, param2 string) {}

var newStruct someStruct
result = newStruct.func_name(35, "string")
```

### Method receiver

Receiver could be of type value or pointer. When data has to be shared between
the caller and a method, a pointer should be used.
```go
type user struct {
  id    int
  name  string
}

func (u user) String() string {
  return fmt.Sprintf(..)
}

func (u *user) UpdateName(n name) {
    u.name = name
}
```

## Interface

Similar to struct, but contains methods that must be implemented. Once an
interface variable is created, and particular type is assigned to it, only
interface methods are visible.

_Value receiver_ (between `func` and function name) binds the function to
specified receiver type, thus, it can only be called from values and pointers of
that type. Best practice is to declare pointer receiver, since the method most
likely will need to manipulate the state; value receiver can be declared if no
manipulation is needed. Methods declared with value receiver can be called by
interface type values that contain both values and pointers, with pointer
receiver - values that contain only pointers.
```go
type Reader interface {
  Read([]byte) (int, error)
}

type File struct {...}
func (f File) Read(b []byte) (n int, err error)

type TCPConn struct {...}
func (t TCPConn) Read(b []byte) (n int, err error)

var f File
var t TCPConn

var r Reader
r = f
r.Read(...)

r = t
r.Read(...)
```

```go
var f File
var r Reader = f
// A compile time error, since Go doesn't know the underlying type of an
// interface in general.
var f2 File = r

// Type assertion - tell explicitly what type does the variable contain. If
wrong, a runtime panic occurs.
f2 = r.(File)
// Safe type assertion
f2, ok := r.(File)
```

To test an interface for multiple underlying types use _type switch_:
```go
var f File
var r Reader = f

switch v := r.(type) {
case File:
  // v is now a File object
case TCPConn:
  // v is now a TCPConn object
default:
  // if v is none of the objects types above
}
```

Naming convention for interfaces: if there is only one method, the name should
end with _er_, otherwise name should relate to generic behavior.

## Generic

Interface loses the original identity of an object, thus, requiring type
assertion to be able to access all other properties of a given object. _Generic
function_ allows to temporary treat an object to act as another type and return
to its original form outside this function.

Generic type is defined after a function name, but before parenthesis for
parameter list. `any` is a built-in constraint, which represents an interface
with 0 or more methods.
```go
//Accepts any time of slice
func clone[V any](s []V) []V { ... }
```

For generic function that deals with maps `any` can not be used for the key, as
it has to be some type that can be compared; `comparable` represent such types.
```go
//
func clone[K comparable, V any](m map[K]V) map[K]V { ... }
```

### Custom type constraint

Some operations, such as addition, can not be performed for all types, `any`.
Thus, an explicit interface must be created, where each type is listed, to
allow Go to check, if that type can performed certain actions. Adding boolean
to the interface will cause an error.
```go
type addable interface {
  int | float64
}

func add[V ](s []V) V {
  var result V
  ...
    result += V
}
```

[Constraints](https://pkg.go.dev/golang.org/x/exp/constraints) package contains
more types that are not built-in.

# Concurrency

Once the `main` function returns, the program terminates. Go runtime also
terminates remaining goroutines. Thus, its best to cleanly terminate all
goroutines before letting `main` function return.

`sync.WaitGroup` is one way to track when goroutine is finished, making it act
as a counting semaphore - each goroutine decrements its value as it finishes
its work.
```go
var waitGroup sync.waitGroup

waitGroup.Add(count) // count represents number of goroutines
waitGroup.Done() // decrement
waitGroup.Wait() // block execution until value is 0
```

## Goroutine

Goroutine is a function that runs concurrently with other goroutines, including
entry point of the program. Multiple goroutines run on a single thread; use
less memory than thread. Go runtime automatically schedules the execution of
goroutines on configured logical processors (OS thread).

```go
func log(msg string) {
... some logging code here
}

// Elsewhere in our code after we've discovered an error.
go log("something dire happened")
```

## Channel

Channel is a data structure that enables safe data communication between
goroutines. In principal one goroutine passes data through a channel, while
another goroutine is waiting; the exchange is synchronized and both goroutines
know that exchange has been made. Doesn't provide Data access protection:
pointers to data are passed, each goroutine still needs to be synchronized if
reads and writes will be performed.

# Standard library

net and net/http

```go
package main

import(
    "io"
    "net/http"
    "os"
)

func main() {
    http.HandleFunc("/", Handler)
    http.ListenAndServe(":3000", nil)

    func Handler(w http.ResponseWriter, r *http.Request) {
        f, _ := io.Open("./file.txt")
        io.Copy(w, f)
    }
}
```

os, fmt, bufio

```go
package main

import(
    "bufio"
    "fmt"
)

func main() {
    fmt.Println("Enter text")

    // Wrap raw Stdin with reader decorator
    in := bufio.NewReader(os.Stdin)
}
```

log (supports concurrency). By default is set to write logs to `stderr` device.
```go
import(
  "log"
  "os"
)

func writeLog() {
  file, err := os.OpenFile("logs.txt", os.O_APPEND|os.O_CREATE|os.O_WRONLY, 0644)
  if err != nil {
    log.Fatal(err)
  }
  log.SetOutput(file)

  log.Println("sample log entry")
}
```


# Sort out

```go
var = flag.String(name, default_value, description)

flag.Parse()
```

```go
package main

import (
    "log"
    "net/http"
)

func main() {
    http.HandleFunc(path, func(w http.ResponseWriter, r *http.Request) {
        w.Write([]byte("Hello, world!"))
    })

    err := http.ListenAndServe(":3000", nil)

    if err != nil {
        log.Fatal(err)
    }
}
```

# CLI

```golang
$ go version

# initialise project
$ go mod init

# run single file
$ go run main.go
```


Most go subcommands accept package identifier, both local and from standard
library.

+ `env` prints available env vars; can also modify, unset and add more
+ `fmt` (calls `gofmt`) applies a predetermined layout; just like `vet` usually
  ran before commit or even on save. More info with `go doc cmd/gofmt`.
+ `get` downloads and installs (by default) packages (also modifies go.mod)
+ `generate` looks for `//go:generate ...` directive in source code and invokes
  specified command line commands. Check [impl](https://github.com/josharian/impl)
  for examples.
+ `list` lists packages, `-f` flags accepts a template to output additional
  info (check with `go help list`), e.g. `go list -f {{.Deps}} net/http`. Use
  `-e` flag to force command to succeed (output empty array) if some error
  occurred, e.g. package was not found.
+ `vet` checks for common errors and best practices; a good check to run before
  commit. More info with `go doc cmd/vet`. Some common checks:
  + Bad parameters to in Printf-style function calls
  + Method signature errors for common method definitions
  + Bad struct args
  + Unkeyed composite literals

## Build and run

Go `run` command builds and runs an application in place without leaving a
binary on disk. Provide path to the source file as a command parameter.
Imported dependencies must be included in the 

Go `build` compiles the packages - binaries are saved, but libraries are
discarded by default. However, this behavior can be changed with various flags.
```shell
# Save library after build
$ go build -a package_name.a package_name

# Save intermediate dependecies (pkg directory)
$ go build -i binary_name

# See escape analysis and other memory related stuff
$ go build -gcflags="-m" main.go

$ go build main.go # binary will be called main
$ go build . # binary will be called the name of the module
# Package identifier can be ommitted, which default to current package
$ go build <package_identifier>

$ go clean # remove all build artifacts
```

Name of the binary is the name of the directory where `main` package is
declared.

## doc

```shell
# Pull docs in terminal
$ go install golang.org/x/tools/cmd/godoc@latest
$ go doc <package_name>
$ go doc <package_name>.<symbol>
$ go doc cmd/<cli_subcommand>

# Start browsable session locally. Provides documentation for std library
# functions and source code under GOPATH.
$ godoc -http=:6060
```

Custom that follows specific conventions will also be included in generated
documentation. For example, comments directly above identifiers such as
packages, functions, types, and global variables. Both slashes and
slash-asterisk style work.
```go
// Some helpful description
func Example() (foo, bar) {
// ...
}
```

For a large block of text to document a package a separate `doc.go` file, which
declares same package, can be added. Package into needs to be placed above
package declaration in that file.

# IDE

VSCode

Shift + CMD + P -> Go: Install/Update Tools (needs gopls first - language
server)

## Debugging

To be able to pass input to the program and debug it add the following to
launch configuration:
```json
{
    "configurations": [
        "console": "integratedTerminal"
    ]
}
```

[Delve](https://github.com/go-delve/delve).
```shell
# Start debugging main package in the current directory
$ dlv debug .
```

Some often used command:
+ continue
+ help
+ restart
+ list `<file_name>:<line_number>` - show contents of a file around the
  indicated line number
+ break `<file_name>:<line_number>` - set breakpoint
+ breakpoints - list currently set breakpoints, delv also has some preset
  breakpoints, which will be listed
+ step - step into underlying function call
+ args - list function argument values
+ locals - list local variable values
+ next - move to the next line
+ stack - output complete stack trace
+ threads - list available threads (to later switch between them if needed)
+ stepout - continue execution until it is out of current function
+ clear `<number>` - remove specific breakpoint
+ clearall - remove all breakpoints

---

Debugging containers with VS Code:
```dockerfile
FROM golang

WORKDIR /usr/src/app

RUN go install github.com/go-delve/delve/cmd/dlv@latest

COPY go.mod go.* ./
RUN go mod download && go mod verify

COPY . .
RUN go build -gcflags="all=-N -l" -v -o /usr/local/bin/app ./...

CMD ["dlv", "debug", "--listen=:1234", "--headless=true", "--api-version=2", "--accept-multiclient"]
```

launch.json:
```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": "Connect to server",
      "type": "go",
      "request": "attach",
      "mode": "remote",
      "remotePath": "/usr/src/app/",
      "port": 1234,
      "host": "127.0.0.1",
      "cwd": "${workspaceFolder}",
      "trace": "verbose"
    }
  ]
}
```

```shell
$ docker run --security-opt="seccomp=unconfined" \
    --cap-add=SYS_TRACE
    -p1234:1234 # debugger port
    -p5678:5678 # app port
    godebug
```

# Frameworks

### Network services

+ [Go kit](https://gokit.io) - comprehensive microservice framework
+ [Gin](gin-gonic.com) - fast, lightweight web framework
+ [Gorilla Toolkit](https://gorillatoolkit.org) - collection of useful tools

### Command Line

+ [Cobra](https://github.com/spf13/cobra) - framework for building CLI apps

# Resources

+ [Home page](https://go.dev/)
+ [Effective Go](https://go.dev/doc/effective_go)
+ [FAQ](https://go.dev/doc/faq)
+ [Wiki](https://go.dev/wiki/)
+ [Standard library](https://pkg.go.dev/std)
+ [The Go Blog](https://go.dev/blog/)
+ [Go proverbs](https://go-proverbs.github.io/)

---

+ [Gophercon Europe](https://gophercon.eu/)
