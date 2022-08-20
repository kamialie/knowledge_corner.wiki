# Go

+ [Data types](#data-types)
	+ [Pointer](#pointer)
	+ [Constant](#constant)
+ [Collections](#collections)
+ [Code structure](#code-structure)
	+ [Package](#package)
	+ [Function](#function)
+ [Program flow](#program-flow)
	+ [Conditionals](#conditionals)
	+ [Loops](#loops)
	+ [Panic](#panic)
+ [Standard library](#standard-library)
+ [CLI](#cli)

Hello world:
```go
package main

import (
	"fmt"
)

func main() {
	fmt.Println("Hello world!")
}
```

Language characteristics:
+ Strong, static type system
+ C-inspired syntax
+ Multi-paradigm (procedural and object-oriented)
+ Garbage collector
+ Fully compiled
+ Rapid compilation
+ Single binary (however, intermediate libraries, plug-in systems are
  available)

Use cases:
+ Web services (moving data between servers)
+ Web applications (end user, html, etc)
+ DevOps
+ GUI
+ Machine learning

Semi-colons are automatically added by compiler to the end of lines that do not
end with a symbol.

## Keywords

`defer`

```go
import (
	"log"
	"os"
)

func main() {
	f, err := os.Open("file")
	if err != nil {
		log.Fatal(err)
	}
	defer f.Close()
}
```

# Data types

Go is statically-typed language. Variables can be declarated explicitly or use
implicit initialization syntax (compiler determines the type).

Primitives:
+ int
+ float32, float64
+ string
+ complex()

```go
package main

func main() {
	// verbose
	var i int
	i = 42

	// one line
	var f float32 = 3.14

	// implicit initialisation syntax ":="
	firstName := "Name"

	// complex type
	c := complex(3, 4)
	// split real and imaginary parts
	r, i := real(c), imag(c)
}
```

Variable block (does not require implicit declaration syntax `:=`):
```go
var(
	index = 1
)
```

### Pointers

Uninitialized pointer equals `nil`. Value can not be assigned through
uninitialized pointer, thus, it should be initialize with `new()` function.
Also a pointer can be created to a pre-existing variable.
```go
package main

import "fmt"

func main() {
	var firstName *string = new(string)
	firstName = "Name"

	foo := "bar"
	ptr := &foo
	fmt.Println(ptr, *ptr)
}
```

---

### Constant

Constant must be declared at the time of initialization (same line). Value type
must be known at compile time. Implicitly typed constant (type is reevaluated
for each case). Can be also declared on a package level (outside of any
function): either standalone or as `const` block.
```go
package main

import "fmt"

const(
	foo = "bar"
)

const pi = 3.14

func main() {
	const pi float32 = 3.14

	const c = 3
	fmt.Println(c + 2)
	fmt.Println(c + 1.5)
}
```

#### iota

Every call to `iota` increments its value. Can also be used in expressions.
Uninitialized constant gets the _constant expression_ of a previous constant
with incremented `iota`. The value of `iota` resets with a new constant block.
Code below returns `0 1 5 6 0`. 
```golang
package main

const(
	first = iota
	second = iota
	third = iota + 3
	fourth
)

const(
	fifth = iota
)

func main() {
	fmt.Println(first, second, third, fourth, fifth)
}
```

## Collections

### Array

Fixed sized entity.
```go
var arr [3]int
arr[0] = 1

implicit_arr := [3]int{1, 2, 3}
```

---

### Slice

Dynamically sized entity.
```go
slice := []int{1, 2, 3}
slice = append(slice, 4)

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

```golang
# key of type string, value of type int
# all keys and all values should be of the same type as defined
m := map[string]int{"foo": 42}
fmt.Println(m["foo"])

delete(m, "foo")
```

---

### Struct

Fields can be any of types, but are fixed at compile time. Declaration and
definition must be separate. Each field is initialized to _zero value_.
```go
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

## Package

A _package_ is a collection of source files in the same directory that are
compiled together. Functions, types, variables, and constants defined in one
source file are visible to all other source files within the same _package_.

Package is a directory located in the same space as `go.mod`. Name of directory
becomes the name of the package. Package can be reference from the root package
by appending it to path after slash.

Fully Qualified Package Name is used for imports.

https://go.dev/ref/spec#Exported_identifiers

## Module

A _module_ is a collection of related Go packages that are released together. 

## Functions

Function parameters can stay unused - this won't cause compile error.
Parameters of the same type can be listed under single type as a list.

Return value is optionally set. Multiple value can be returned. Common practice
to return a value alongside _error_ (pointer type) in case function encounters
a problem. To ignore a return value use _write only variable_.
```go
func function_name(param1 int, param2 string) {
}

func function_name(param1, param2 int) {
}

func function_name(param1, param2 int) bool {
	return true
}

import "errors"
func function_name(param1, param2 int) error {
	return errors.New("smth went wrong")
}

func function_name(param1, param2 int) (int, error) {
	return 1, nill
}

// write only variable - can be not used
_, err = function_name()
```

Multiple functions can be grouped via struct, thus, becoming _methods_.
```go
type someStruct struct {}

func (ss someStruct) func_name(param1 int, param2 string) {}
```

# Program flow

### Conditionals

```go
i := 1
j := 2

if i == j {
	println("equal")
} else if i < 2{
	println("less")
} else {
	println("more")
}
```

```go
// implicit break
switch r.Method {
case "GET":
	println("GET")
case "POST":
	println("GET")
	fallthrough
case "PUT":
	println("PUT")
default:
	println("default")
}
```

---

### Loops

Loop types:
+ loop till condition
	```go
	var i int
	for i < 5 {
		i++
		if i == 1 {
			continue
		}
		if i == 3 {
			break
		}
		println(i) // built in, primarily for debugging
	}
	```
+ loop till condition with post clause
	```go
	for i := 0; i < 5; i++ {
		...
	}
	```
+ infinite loop
	```go
	var i int
	for ; ; {
		if i == 5 {
			break
		}
		println(i)
		i++
	}

	for {
		if i == 5 {
			break
		}
		println(i)
		i++
	}
	```
+ loop over collections
	```go
	slice := []int{1, 2, 3}
	// range keyword tells that the following identifier represents
	// a collection, and returns index/value pair on each iteration
	for i, v := range slice {
		println(i, v)	
	}

	m := map[string]int{"one": 1, "two": 2}
	for k, v := range m {
		println(k, v)	
	}
	for _, v := range m {
		println(v)	
	}
	for k := range m {
		println(k)	
	}
	```

---

### Panic

```go
println("Start")
panic("Error message")
println("Start")
```
# Standard library

# CLI

```golang
# initialise project
$ go mod init

# run single file
$ go run main.go
```

go env - prints available env vars, can also modify, unset and add more
go fmt (calls gofmt standalone) - applies best practices for formatting source
code.

go get - get (download and install) packages (also modifies go.mod)
go list -m all - list all packages

go doc - prints the documentation of the package or symbols inside it

## Build and run

Go `run` command build and runs an application in place without leaving a
binary on disk. Provide path to the source file as a command parameter.
Imported dependencies must be included in the 

Go `build` compiles the packages - binaries are saved, but libraries are
discarded by default. However, this behavior can be changed with various flags.
```shell
# save library after build
$ go build -a package_name.a package_name

# save intermediate dependecies (pkg directory)
$ go build -i binary_name
```
