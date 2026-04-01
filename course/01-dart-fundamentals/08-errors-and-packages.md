# Errors, exceptions, and packages

## Outcomes

- Throw and catch exceptions with `try` / `on` / `catch` / `finally`.
- Know when **exceptions** vs **Result-style** returns are discussed in larger apps.
- Add a dependency from **pub.dev** and import it.

## Prerequisites

- [07-async-and-streams.md](07-async-and-streams.md)

## Theory

Dart can **throw** objects (often `Exception` or `Error`). **Unchecked** model—no `throws` clause required.

**`try/catch`:** control flow for recoverable failures.

For **pure domain logic**, some teams avoid exceptions for expected cases (e.g. “not found”) and return `Result` types; this course touches that in architecture modules. For I/O, exceptions remain common.

**Packages** live on [pub.dev](https://pub.dev). Declare them in `pubspec.yaml` under `dependencies:` or `dev_dependencies:`.

```yaml
dependencies:
  http: ^1.2.0
```

Then run:

```bash
dart pub get
```

**Imports:** `package:name/path.dart` for dependencies; relative `../foo.dart` within your project.

## Code

**Version note:** Dart 3.x.

```dart
int parsePositive(String input) {
  final value = int.tryParse(input);
  if (value == null || value <= 0) {
    throw FormatException('Expected positive int, got: $input');
  }
  return value;
}

void main() {
  try {
    print(parsePositive('42'));
    print(parsePositive('-1'));
  } on FormatException catch (e) {
    print('Bad input: $e');
  } finally {
    print('done');
  }
}
```

## Common mistakes

- Catching **everything** and printing without rethrowing—hides bugs.
- Editing `pubspec.yaml` without running `dart pub get`.

## Exercises

### Easy

1. Throw `StateError` if a list is empty when asking for `first`; catch and print a friendlier message.

### Medium

1. Create a console package; add the `http` package; write a program that `GET`s `https://example.com` and prints status code only (handle socket errors).

### Stretch

1. Read [Pub dependencies](https://dart.dev/tools/pub/dependencies) and explain **caret** `^` versioning in your notes.

## Continuing the Dart track

Lesson 08 completes the **core** first pass (enough to start Flutter alongside supplemental reading). For a **full Dart 3 survey**—enums, records, generics, mixins, extensions, sealed hierarchies, isolates, and more—continue with **[09-enums-and-enhanced-enums.md](09-enums-and-enhanced-enums.md)** through **[22-types-casts-and-type-test.md](22-types-casts-and-type-test.md)** in order, then tackle the [milestone](exercises-milestone-dart.md).

## Further reading

- [Exceptions](https://dart.dev/language/error-handling)
- [The pub tool](https://dart.dev/tools/pub/cmd/pub-get)
- [Package layout conventions](https://dart.dev/tools/pub/package-layout)
