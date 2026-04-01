# Documentation comments and annotations

## Outcomes

- Write **`///` docs** with references (`[Class.method]`) for good API hygiene.
- Use static analysis annotations: **`@Deprecated`**, **`@override`**, **`@immutable`** (Flutter), **`@visibleForTesting`**.
- Know **`dart:mirrors` is unavailable** in Flutter—no runtime reflection for release apps.

## Prerequisites

- [01-hello-dart.md](01-hello-dart.md)
- [06-classes-and-oop.md](06-classes-and-oop.md)

## Theory

Dart uses **`///`** (or `/** */`) for API documentation consumed by **`dart doc`**.

**Annotations** are metadata **constants** attached to declarations. Some are interpreted by the **analyzer** (`@override`, `@Deprecated('Use y')`) or by **build_runner** packages.

Flutter adds many annotations (`@immutable`, `@mustCallSuper`). Dependencies declare them in **`meta`** or framework libraries.

## Code

**Version note:** Dart 3.x. Import `package:meta/meta.dart` when using `@visibleForTesting` in non-Flutter packages.

```dart
/// {@template money}
/// Fixed-point money stored as integer cents.
/// {@endtemplate}
class Money {
  /// {@macro money}
  const Money(this.cents);

  final int cents;

  /// Total of [this] and [other] without overflow checks.
  Money operator +(Money other) => Money(cents + other.cents);
}

@Deprecated('Use fetchCatalogV2')
Future<void> fetchCatalogV1() async {}
```

## Common mistakes

- Relying on **comments** instead of **types** for contracts—prefer APIs that the analyzer enforces.
- Misusing **`@visibleForTesting`** to expose internals—rethink design if tests need leaks.

## Exercises

### Easy

1. Run **`dart doc`** on a small package and open generated HTML (or use `dart doc --dry-run` to validate).

### Medium

1. Add **`// ignore: ...`** once deliberately and explain why **ignores** should be rare and justified.

### Stretch

1. Read [Effective Dart — documentation](https://dart.dev/effective-dart/documentation) and fix one of your public APIs’ doc comments.

## Further reading

- [Documentation](https://dart.dev/effective-dart/documentation)
- [Annotations](https://dart.dev/language/metadata)
