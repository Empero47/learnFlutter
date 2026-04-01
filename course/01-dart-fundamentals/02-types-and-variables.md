# Types and variables

## Outcomes

- Declare variables with `var`, explicit types, `final`, and `const`.
- Explain when `const` is allowed and why immutability helps.

## Prerequisites

- [01-hello-dart.md](01-hello-dart.md)

## Theory

Dart is **statically typed** with **inference**. You may write `var x = 1` and the compiler treats `x` as `int`. For public APIs and clarity, explicit types are common: `int count = 0`.

- **`final`**: assign once; value can be computed at runtime.
- **`const`**: compile-time constant; both the reference and (for objects) the value must be fixed at compile time where required by the language rules.

Use **naming convention**: `lowerCamelCase` for variables and functions; `UpperCamelCase` for types.

## Code

**Version note:** Dart 3.x.

```dart
void main() {
  var inferred = 42; // int
  int explicit = 7;
  final now = DateTime.now(); // OK: known only at runtime
  const pi = 3.14159;

  print('$inferred $explicit $now $pi');
}
```

## Common mistakes

- Using `const` with `DateTime.now()`—not compile-time.
- Assuming `final` makes deep structures immutable; it only fixes the **variable binding** (the list inside a `final list = []` can still be modified unless you use unmodifiable collections or immutable models).

## Exercises

### Easy

1. Declare `String username = 'student'` and print it.
2. Use `final` for today’s date (`DateTime.now()`) and print it.

### Medium

1. Declare two `double` variables representing prices, add them, print with two decimal places (`toStringAsFixed(2)`).

### Stretch

1. Read [effective Dart — design](https://dart.dev/effective-dart/design) and rename your variables to follow `lowerCamelCase` idioms.

## Further reading

- [Variables](https://dart.dev/language/variables)
- [Built-in types](https://dart.dev/language/built-in-types)
