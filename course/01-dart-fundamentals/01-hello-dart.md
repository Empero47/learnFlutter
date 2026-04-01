# Hello, Dart

## Outcomes

- Run a small Dart program with a `main` entry point.
- Use `print` for output and recognize `//` comments.

## Prerequisites

- Dart SDK installed (via Flutter or standalone).
- Optional: `dart create -t console lesson01`.

## Theory

A **Dart program** is a set of files. The **entry point** for scripts is a top-level function named `main`. When you run `dart run bin/lesson01.dart` (or `dart run` in a console package), the VM starts at `main`.

`print` writes a line to stdout—enough for early learning. In Flutter you will use logging and the IDE more, but `print` remains fine for quick checks.

## Code

**Version note:** Dart 3.x.

```dart
// My first Dart program
void main() {
  print('Hello, Dart!');
}
```

Run:

```bash
dart run path/to/file.dart
```

## Common mistakes

- Missing `main` or wrong name (`Main`).
- Running the command outside the folder that contains the file (path confusion).

## Exercises

### Easy

1. Print your name on two lines using two `print` calls.
2. Add a comment above `main` describing what the program does.

### Medium

1. Print the result of `2 + 2` using string interpolation: `'2 + 2 = ${2 + 2}'`.

### Stretch

1. Read about [string literals](https://dart.dev/language/built-in-types) and print a multiline string using triple quotes.

## Further reading

- [Dart language tour — variables](https://dart.dev/language/variables)
- [Dart tools (`dart run`)](https://dart.dev/tools/dart-run)
