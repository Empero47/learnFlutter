# Extension methods

## Outcomes

- Add **instance methods** and **getters** to existing types with **`extension ... on`**
- Scope extensions to avoid **API pollution**.
- Use **extension types** (Dart 3) at a glance for zero-cost wrappers (optional advanced).

## Prerequisites

- [06-classes-and-oop.md](06-classes-and-oop.md)
- [05-functions.md](05-functions.md)

## Theory

You cannot modify `String` or `int` from pub.dev—but you can extend them **in your library** with **extension methods**. The receiver is **statically dispatched** based on the **declared** type (extensions do not override like virtual methods—resolution has specific rules).

**Naming:** prefer `extension MyAppStringX on String` in app code to reduce clashes.

**Extension types** (`extension type Meters(double v)`) wrap a representation type with a **new** interface without runtime wrapper allocation in many cases—useful for **units** (see official docs).

## Code

**Version note:** Dart 3.x.

```dart
extension IterableNumSum on Iterable<num> {
  num get sum => fold<num>(0, (a, b) => a + b);
}

extension StringCatalog on String {
  String get slug => toLowerCase().trim().replaceAll(RegExp(r'\s+'), '-');
}

void main() {
  print([1, 2, 3.5].sum);
  print('  Hello   World  '.slug); // hello-world
}
```

**Extension type sketch**

```dart
extension type Meters(double value) {
  double get asKilometers => value / 1000;
}

void useMeters() {
  const m = Meters(1500);
  print(m.asKilometers);
}
```

## Common mistakes

- Expecting **dynamic** dispatch—if the static type is `Object`, your `extension on String` may not apply until you **cast**.
- Conflicting extension names imported from two packages—use **`hide` / `show`** or `import ... as`.

## Exercises

### Easy

1. Add `extension on DateTime` with `bool get isWeekend`.

### Medium

1. Add `Iterable<T> unique<T>() => ...` using `LinkedHashSet` to preserve order (import `dart:collection`).

### Stretch

1. Read [Extension types](https://dart.dev/language/extension-types) and model **`Email`** as extension type over `String` with a validating factory function in a sibling type.

## Further reading

- [Extension methods](https://dart.dev/language/extension-methods)
- [Extension types](https://dart.dev/language/extension-types)
