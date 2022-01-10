print Python principles:
```python
> import this
```

# Contents

+ [Text](#text)
+ [Files](#files)
+ [CLI](#cli)
	+ [os](#os)
	+ [sys](#sys)
	+ [subprocess](#subprocess)
	+ [argparse](#argparse)
	+ [click](#click)
	+ [fire](#fire)
+ [OOP](#oop)
+ [References](#references)

# Modules

## Global variables

`__name__` global variable is set to `__main__` when the module is called
directly on the command line. To avoid code running on import event, but to
automatically run it if invoked on the command line, put function invokation
inside test block:
```python
def function():
	pass

if __name__ == '__main__':
	function()
```

# Text

+ [Strings](#strings)
+ [Encryption](#encryption)
+ [Regex](#regex)
+ [Output](#output)

## Strings

[Format specification mini-language](https://docs.python.org/3/library/string.html#format-specification-mini-language)

## Encryption

Built-in `hashlib` module
```python
import hashlib

secret = "password"
binary_secret = search.encode()
m = hashlib.md5(binary_secret)

m.digest()
```

`cryptography` third-party tool
```shell
$ pip install cryptography
```

`Fernet` is an implementation of AES algorythm (symmetric encryption - data is
encrypted and descrypted with the same key)
```python
from cryptography.fernet import Fernet

# if need to save key to a file, choose binary data type 
key = Fernet.generate_key()

f = Fernet(key)
message = b"secret message"
encrypted = f.encrypt(message)
descrypted = f.decrypt(encrypted)
```

`RSA` is a popular asymmetric encryption algorythm (public key to encrypt data,
private key to decrypt)
```python
from cryptography.hazmat.backends import default_backend
from cryptography.hazmat.primitives.asymmetric import rsa

private_key = rsa.generate_private_key(public_exponent=65537,
										key_size=4096,
										backend=default_backend())

from cryptography.hazmat.primitives.asymmetric import padding
from cryptography.hazmat.primitives import hashes

message = b"secret message"
padding = padding.OAEP(mgf=padding.MGF1(algorithm=hashes.SHA256()),
						algorithm=hashes.SHA256(),
						label=None)
encrypted = private_key.encrypt(message, padding)
decrypted = private_key.decrypt(encrypted, padding)
```

## Regex

Parse CLF
```python
import re

line = '127.0.0.1 - rj [13/Nov/2019:14:43:30] "GET HTTP/1.0" 200'

pattern = r'(?P<IP>\d+\.\d+\.\d+\.\d+)'
pattern += r' - (?P<User>\w+) '
pattern += r'\[(?P<Time>\d\d/\w{3}/\d{4}:\d{2}:\d{2}:\d{2})\]'
pattern += r' (?P<Request>".+")'

matched = re.search(pattern, line)

matched.group('IP')
matched.group('User')
matched.group('Time')
matched.group('Request')

matched = re.finditer(pattern, access_log)
for m in matched:
	print(matched.group('IP)
```

## Output

`pprint` function pretty prints Python nested objects
```python
from pprint import pprint

pprint(object)
```

# Filesystem

+ [Handling files](#handling-files)
	+ [JSON](#json)
	+ [YAML](#yaml)
	+ [CSV](#csv)
	+ [Pandas](#pandas)
+ [OS](#os)

## Handling files

```python
fh = open("file_path", 'r')

all_text = fh.read()
list_of_lines = fh.readlines()
fh.close()

with open("other_path"):
	pass
```

Dealing with big files
```python
# process line by line
# automatically deals with different new line characters in OSs
for line in fh:
	# process line

# read by chunks, if binary file
chunk = fh.read(1024)
```

---

### JSON

```python
import json

with open("file.json") as fh:
	object = json.load(fh)

with open("result.json", "w") as fh:
	updated_object = {'nested': {'list_of_numbers': [1, 2, 3,], 'key': 'value'}}
	result = json.dump(updated_object, fh)
```

---

### YAML

For YAML file most commonly used library is `PyYAML` (install via pip)

```python
import yaml

with open("playbook.yaml") as fh:
	playbook = yaml.safe_load(fh)

with open("result.json", "w") as fh:
	# updated_object = ...
	yaml.dump(updated_object, fh)
```

---

### CSV

```python
import csv

with open("file.csv") as fh:
	off_reader = csv.reader(fh, delimiter=",")
	for _ in range(5):
		print(next(off_reader))
```

---

### Pandas

```python
import pandas as pd

df = pd.read_csv('sample.csv')

# Get statistical insight
df.describe()

# Show top 3 rows
df.head(3)

# Show single column
df['column']
```

# CLI

When creating command line tool, insert the following line on top to avoid
explicitly calling `python`:
```python
#!/usr/bin/env python
```

Popular Python argument parser modules - _argparse_ (standard library), _click_
and _python-fire_.

## os

Dealing with files:
```python
import os

os.listdir('.')
os.rename('old_name', 'new_name')
os.chmod('file_path', mode)
os.mkdir('/path/to/dir')
os.mkdirs('/path/to/dir') # recursively
os.remove('file_path')
os.rmdir('/path/to/dir')
os.rmdirs('/path/to/dir') # recursively
os.stat('file_path')
os.chmod
os.chmod
```

OS related methods:
```python
# Get the current working directory
os.getcwd()

# Change current directory
os.chdir('/tmp')

# Get or set environment variable
os.environ.get('LOGLEVEL')
os.environ['LOGLEVEL'] = 'DEBUG'

# Get current user
os.getlogin()
```

## sys

```python
import sys

# Little or big endian
sys.byteorder

sys.platform

# Execute actions depending on the Python version
if sys.version_info.major < 3:
    print("You need to update your Python version")
elif sys.version_info.minor < 7:
    print("You are not running the latest version of Python")
else:
    print("All is good.")
```

Simplest way to process arguments from cli - `sys.argv`:
```python
import sys

print('first argument -', sys.argv[0])
print('second argument -', sys.argv[0])
```

## subprocess

Used to run applications outside Python - command line tools, Bash scripts,
etc. `subprocess.run()` returns __CompletedProcess__ instance once the process
completes. Pass `check=True` parameter to raise exception, if subprocess
reports error.

```python
import subprocess

cp = subprocess.run(['ls', '-l'], capture_output=True, universal_newlines=True)
print(cp.stdout)
```

## argparse

Part of [Standard Library](https://docs.python.org/3/library/argparse.html).

```python
import argparse

if __name__ == '__main__':
    parser = argparse.ArgumentParser(description='Echo your input')
    parser.add_argument('message', help='Message to echo')
    parser.add_argument('--twice', '-t', help='Do it twice', action='store_true')

    args = parser.parse_args()

    print(args.message)
    if args.twice:
        print(args.message)
```
+ `description` parameter of constructor is displayed with help message
+ if name begins with a dash, `-`, it is treated as an optional flag argument,
  otherwise positional-dependent command; arguments are saved as attributes of
  the parser object
+ `action='store_true` stores optional argument as boolean

It is also possible to create a hierarchy of commands like git cli has.

## click

[Documentation page](https://click.palletsprojects.com/en/8.0.x/). Install from
PyPI - `pip install click`. Only `--help` option is available by default.

```python
import click

@click.command()
@click.option('--greeting', default='Hiya', help='How do you want to greet?')
@click.option('--name', default='Tammy', help='Who do you want to greet?')
def greet(greeting, name):
	print(f"{greeting} {name}")

if __name__ == '__main__':
	greet()
```
+ `click.command` indicates that a function should be exposed as command-line
  access
+ `click.option` adds argument and automatically links it  to function
  parameter of the same name

## fire

[GitHub page](https://github.com/google/python-fire)

```python
import fire

def greet(greeting='Hiya', name='Tammy'):
    print(f"{greeting} {name}")

if __name__ == '__main__':
    fire.Fire(greet)
```

Can enter an interactive mode making all functions and objects available - can
be used for debugging and introducing yourself to new code:
```shell
$ ./script.py -- --interactive
```

# OOP

Everything in Python is an object (even classes).

The other way to access attributes (except dot notation) is using `getattr()`
and `setattr()` functions. Information about an object's class is contained in
`__class__`.

A `type` is the foremost type that any class can be inherited from, therefore,
if the type of class is requested, `type` is returned. In all other cases
returns the class that was used in instantiate the object. (returns a new type
object when type() is called with three arguments). Type on an object returns
score where it resides and class that was used to instantiate it - `<class
'__main__.Class'>`.

Class variables are specified in class definition. Instance variables are
specifed using `self` reference or instance itself. Instance's dictionary
(`__dict__`) - contains all it's contents (doesn't include class variables).
Class's dictionary includes it's variables. Defining instance variable with the
same name as class variable makes the latter inaccessible for instance.

`isinstance` function can be used to determine if a given object is an instance
of a class.

`super()` is a reference to a parent class. Can be used to call it's
constructor for whatever reason - `super().__init__()`.

Method Resolution Order (MRO) - when method is called, it is first searched in
the current class, then in depth-first order from left to right. First found
method definition is executed.

## Methods

### Class method

Class method refers to the class itself, not the instance of the class. First
arguments is _cls_ (by convention) to refer to class methods and attributes.
```python
class Example:
	__internal_counter = 0

	def __init__(self, value):
		Example.__internal_counter += 1

	@classmethod
	def get_internal(cls):
		return f'# of objects created: {cls.__internal_counter}'
```

Class method can also be used as an alternative constructor to handle more or
different parameters.
```python
class Car:
    def __init__(self, vin):
        print('Ordinary __init__ was called for', vin)
        self.vin = vin
        self.brand = ''

    @classmethod
    def including_brand(cls, vin, brand):
        print('Class method was called')
        _car = cls(vin)
        _car.brand = brand
        return _car

car1 = Car('ABCD1234')
car2 = Car.including_brand('DEF567', 'NewBrand')
```

---

### Static method

Static method does not require nor expect a parameter indicating class object
or class itself. Used as a utility method, when a particular function fits the
class context. Can not access nor change the state of object or class.

```python
class Bank_Account:
    def __init__(self, iban):
        print('__init__ called')
        self.iban = iban

    @staticmethod
    def validate(iban):
        if len(iban) == 20:
            return True
        else:
            return False
```

---

### Magic methods

Operators and function calls are translated to special methods that the class
must defined. Use `dir()` and `help()` functions to discover available magic
methods.

On binary operations (such as `+`) left operand's method is called, while right
operand becomes the argument of the call.

---

### Extended function arguments

`*args` - refers to tuple of __additional, not explicitly expected__ positional
arguments; in other words, collects all unmatched positional arguments

`**kwargs` (key word arguments) - refers to a dictionary of all unexpected
arguments that were passed in the form of key=value pairs 

To pass extended arguments to the next function, they should be unpacked:
```python
def fun1(*args, **kwargs):
	pass

def fun2(a, b, *args, **kwargs):
	fun1(*args, **kwargs)
```

Proper order of all types of function arguments:
```python
def fun(a, b, *args, c=20, **kwargs):
	pass
```

## Decorator

Basic principal is based on wrapping the original function with a new
_decorating_ function (or class). Original function is passed as a parameter to
decorating function. Decorator returns a function that can be called later.
Python is able to decorate functions, methods, and classes.

Can be used to perform operations befor or after or prevent execution of
wrapped object at all.

Once function is decorated it no indicates the original function, but to the
object that decorator return.

```python
def simple_hello():
    print("Hello from simple function!")

def simple_decorator(function):
    print('We are about to call "{}"'.format(function.__name__))
    return function

@simple_decorator
def simple_hello_d():
	print('Hello')

decorated = simple_decorator(simple_hello)
decorated()

simple_hello_d()
```

Python allows multiple decorators to be applied to a single object. Execution
order is similar to a stack: outer decorator is called first, which then calls
inner decorator, which calls the original function. Once original function is
finished, inner decorator gets control, and once finished, hands it to the
outer decorator.

A decorator can be a class - since a decorator must be callable, decorator
class must implement `__call__` method. When decorator class is called with an
argument, it is passed to class's `__init__` method, while decorated function
is passed to `__call__`.

A class can be decorated as well - object creation will go through decorator
and will be extended in some way. Just like decorated functions, the original
class is not longer available - decorator creates and returns an object.

## Abstract class

Acts as a blueprint for other classes - sets required methods that must be
implemented (abstract methods). Can also contain methods with definitions,
therefore, any class with at least one abstract method is an abstract class. It
is impossible to instantiate an abstract class - all methods must be
overwritten by a subclass in order to be able to instantiate it.

`abc` (Abstract Base Classes) module provides helper class (`ABC`) to create an
abstract class and `abstractmethod` decorator to mark a method as abstract.
```python
import abc

class BluePrint(abc.ABC):
    @abc.abstractmethod
    def hello(self):
        pass

class GreenField(BluePrint):
    def hello(self):
        print('Welcome to Green Field!')


gf = GreenField()
gf.hello()
```

## Attribute encapsulation

`property` decorator designates a method, which will be called when
encapsulated attribute is read (getter). The name of the method is the same as
the name of the attribute. Should be defined before methods for setting and
deleting the value.

Setter and deleter methods should be named after the attribute by convention.

Properties are also inherited and can be called as if they were attributes.

```python
class Example:
    def __init__(self):
        self.__var = 0

    @property
    def var(self):
        return self.__var

    @var.setter
    def var(self, value):
		self.__var = value

    @var.deleter
    def var(self):
		self.__var = None
```

# Useful modules

+ random
+ datetime

# References

+ Python for DevOps
