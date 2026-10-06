# Flutter

Open-source framework to build multi-platform applications from a single code
base (created by Google).

+ Cross-platform (mobile, web, Windows, Mac, Linux, and embedded devices)
+ Developer friendly
+ Fast (compiles to native, rendering engine runs UIs at 60fps)
+ Open source
+ Reliable

Dart is an OOP language developed by Google. It is strongly types, and syntax is
derived from C. It is used both for the business logic and UI. One of
distinguished features is _sound null safety_. Compiles to ARM and x64 machine
code that runs directly on the hardware (for web apps it is translated to
JavaScript).

Any program in Dart must have a _main_ method. Every instruction line must end
with a semicolon.
```dart
void main() {
  print("Hello Dart!"):
}
```

Simple variable types. String can be defined with either single or double
quotes. `final` keyword marks the variable as non changing, `const` can also be
used if the value will be computed at compile time and not change afterwards.
`var` keyword can be used to infer the variable type. Regular variables can not
change type after creation; `dynamic` keyword does allow that though.
```dart
String name = "Mike";
var anotherName = "Max";

dynamic text = "Hello";
text = 1;
```

A list is a dynamic array of items of any type.
```dart
List<String> colors = ["yellow", "blue", "green"];

colors.add("red");
colors.remove("blue");
for (int i = 0; i < colors.length; i++) {
  print(colors[i]);
}

for (String color in colors) {
  print(color);
}
```

Function can be created within functions. Single expression function can be
replaced by an arrow expression.
```dart
void someFunction() {
  bool ContainsColorRegular(String color) {
    return colors.contains(color);
  }
  bool ContainsColorShort(String color) =>
    colors.contains(color);
}
```

Ternary operator does exist in Dart.

## Object Oriented Programming

A class can have only one unnamed constructed and unlimited number of named
constructors. `this` keyword can be omitted in the body of a constructor.
```dart
void main() {
  IceCream vanilla = IceCream("Vanilla", true);

  IceCream chocolate = IceCream.withFlavour("Chocolate");

  Cone cone = Cone("Chocolate", false, true);
}

// Class name must be Pascal-cased
class IceCream {
  String flavor = "";
  bool isFruit = false;
  // Constructor
  IceCream(this.flavor, this.isFruit);
  // Named constructors
  IceCream.withFlavour(this.flavor);
  IceCream.fruitWithFlavour(this.flavor) {
    isFruit = true;
  }
}

// Inheritance
class Cone extends IceCream {
  bool isGlutenFree = false;
  Cone(String flavor, bool isFruit, this.isGlutenFree) : super(flavor,
  isFruit);
}
```

## Null safety

Set of features that prevent null object reference types of errors.

All variables can not be null by default (compile time error). Adding a
question mark after a time explicitly sets a variable as _nullable_:
```dart
String? color;
```

`late` keyword is a promise that properties will be set before being accessed
(typically set in the constructor):
```dart
class IceCream {
  late String flavor;
}
```

`null coalescing operator` allows handling assignment operations that involve
nullable and regular variables by basically providing a default value. `Null
assertion operator` (bang) is a way to tell Dart that a variable is not
null (if we are confident that it has a value) so that regular operations
with regular variables is allowed.
```dart
void main() {
  IceCream i = IceCream();
  // null coalescing operator
  String flavor = i.flavor ?? '';

  IceCream c = IceCream();
  c.flavor = "Chocolate";
  String myFlavor = c.flavor!;
}

class IceCream {
  String? flavor;
}
```

It is not possible to access attributes of a nullable object directly, but
using nullaware access operator; not-null assertion operator can be used, if we
are sure that variable is not null.
```dart
String? flavor = c.flavor;
// If object is null, null is returned
print(flavor?.length)
// Treat variable as not null
print(flavor!.length)
```

`null coalesching assign operator` assigns value to a variable only if it is
currently null, otherwise it is just ignored:
```dart
myFlavor ??= "Vanilla";
```

## Installation

iOS build can only be performed on macOS, as Xcode is required. Android is
supported on all platforms, which requires installation of Android Studio. Web
target requires Chrome. Flutter SDK is required for all types of sources and
targets.

```shell
# Check flutter SDK installation
$ flutter doctor
```

1. [Manual Flutter SDK installation](https://docs.flutter.dev/install/manual)
2. [Set up Android development](https://docs.flutter.dev/platform-integration/android/setup)
    + Android SDK Command-line tool needs to be installed to accept Android
      licenses - can be done Android Studio settings -> Languages & Frameworks
      -> Android SDK -> SDK Tools

+ [Troubleshooting Flutter installation](https://docs.flutter.dev/install/troubleshoot).
+ [Troubleshooting Android Studio installation](https://developer.android.com/studio/troubleshoot).

VS Code Flutter extension automatically applies hot-reload on save changes
during debug run (otherwise press on lightning icon). Some changes, such as
adding packages and assets to `pubspec.yaml` file still need a full restart.

## Project setup

Flutter project name must be lower case with underscores to separate words.
```shell
# -e stands for empty
$ flutter create -e <name_of_project>
```

Command above sets up all necessary files and directories. Dart code goes into
`lib` directory. `pubspec.yaml` is sort of a configuration file - dependencies,
assets (images, fonts), app versions, etc.

`material.dart` library is part of Flutter frameworks and contains graphical
components like widgets.

`main` function is an entrypoint of any Dart program. Specifically for Flutter,
`runApp` function must be called in `main`.

https://stackoverflow.com/questions/26697118/android-studio-unable-to-find-valid-certification-path-to-requested-target

To make items from other directories available in current file use `import`
statement:
```dart
import 'package:<application_name>/path/to/file';
import 'package:<mindful_app>/screens/intro_screen.dart';
```

## Widget

Everything you see is a widget in Flutter. Widget is a description of a part of
user interface, e.g. layout (greet, column), object (button), even entire
application is a widget. Widget is a Dart class.

To paste a basic template for a stateless (doesn't require any state
management) widget in VS Code start typing `stless`.

Every object that extends StatelessWidget must override `build` method - it
described how an elements looks like. It is never called directly, but by the
framework every time widget needs to be displayed (thus, must return Widget).

```dart
class IntroScreen extends StatelessWidget {
  // const means constant instances of this class can be created, which helps
  // to improve the performance of the app - allow Flutter to rebuild only
  // widgets that need updating.
  // keys are used to uniquely identify widgets; curly bracer mean this is an
  // optional parameter.
  const IntroScreen({super.key});

  @override
  Widget build(BuildContext context) {
    return const Placeholder();
  }
}
```

Common pattern in Flutter is widgets containing other widgets. For example, to
center a text wrap it with Center widget:
```dart
Center(child: Text("Welcome"))
```

Suggestions can be viewed by placing cursor on widget (Text) and clicking
suggest icon (light bulb).

fontSize is expressed in device independent pixels.

DevTools Widget Inspector (Widget Tree) - lens in a box icon in debug toolbar.

ElevatedButton

### MaterialApp

`MaterialApp` is a widget that acts as a container for several widgets required
for typical material design applications, e.g. navigation, localization, etc.
`home` property contains a widget for default root - first screen that will be
shown to users.

### Scaffold

`appBar` property contains AppBar widget, which acts as a toolbar at the top of
the screen - text, buttons and other widgets can be put there.

### Layout widgets

Specific widgets that are meant to contain other widgets and affect their
position on the screen like Center widget.

Stack widgets allows placing multiple widgets in non-linear fashion, for
example, if one has to overlap the other. Stack elements take the default
alignment, which is top left, if position is not specified, for example via
Positioned or Center widgets.

Positioned widget controls how contained widget is placed precisely within
Stack and how it fills available space. `fit` constructor take all space of the Stack.

Align widget can be used to set relative positioning. Alignment widgets takes x
and y, which can be in range from -1 to 1; 0,0 is center of the screen, -1,-1
is top left corner.
```dart
Align(
  // Place vertically at the 3/4 of the screen
  alignment: Alignment(0, 0.5)
  child: ...
)
```

## Image

Image has several constructors that represent distinct sources to load from:
+ `Image.network` - remote server
+ `Image.asset` - application bundle
+ `Image.memory` - device memory
+ `Image.file` - device filesystem

Assets must be placed under `flutter.assets` key in `pubspec.yaml` file. Adding
a directory (appending slash) will make all files within available anywhere in
the code.
```yaml
flutter:
  assets:
    - assets/
```

Applying changes to `pubspec.yaml` file requires _updating packages_ (`Get
packages` button in VS Code, top right).

# Resources

+ [Home page](https://flutter.dev/)
+ [DartPad](https://dartpad.dev/)
