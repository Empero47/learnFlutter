# Generics

## Outcomes

- Define **generic** classes and functions (`Box<T>`, `T first<T>(List<T> ts)`).
- Understand **type parameters** with **`extends`** bounds.
- Recognize **covariance** pitfalls with generic collections (read-only vs mutable).

## Prerequisites

- [06-classes-and-oop.md](06-classes-and-oop.md)
- [05-functions.md](05-functions.md)

## Theory

**Generics** let one implementation work for many types while keeping **static type safety**. The compiler replaces type arguments at compile time (reification in Dart: generics **are** available at runtime for some checks, but **not** for `T` inside `new T()`—no reflective construction).

**Bounds:** `class NumberBag<T extends num>` ensures `T` supports `+` in spirit (still need careful API design).

Flutter uses generics everywhere: `ListView`, `Future<T>`, `Stream<T>`, `Map<K,V>`.

## Code

**Version note:** Dart 3.x.

```dart
class Cache<K, V> {
  final Map<K, V> _store = {};

  V? get(K key) => _store[key];

  void set(K key, V value) => _store[key] = value;
}

/// Returns first element satisfying [test], or null.
T? firstWhereOrNull<T>(Iterable<T> items, bool Function(T) test) {
  for (final e in items) {
    if (test(e)) return e;
  }
  return null;
}

num sumNums<T extends num>(List<T> values) =>
    values.fold<num>(0, (a, b) => a + b);

void main() {
  final c = Cache<String, int>();
  c.set('tea', 2);
  print(firstWhereOrNull([1, 2, 3], (x) => x.isEven));
  print(sumNums(<int>[1, 2, 3]));
}
```

## Common mistakes

- Using **`List<dynamic>`** because inference failed—annotate or fix the upstream type.
- Expecting **`List<int>`** to be assignable to **`List<num>`** in **mutable** positions (Dart’s generics are **covariant** for **read-only** interfaces in theory; in practice, prefer **copying** or using **`List.from`** with clear types).

## Exercises

### Easy

1. Implement `List<R> mapIndexed<T, R>(List<T> items, R Function(int index, T item) convert)`.

### Medium

1. Write a tiny **`Result<T, E>`** generic class with factory constructors `ok` / `err` and a `R fold<R>(...)`.

### Stretch

1. Read [Sound generic covariance](https://dart.dev/guides/language/type-system) sections on generics and summarize **why** `List<Cat>` vs `List<Animal>` assignments are subtle.

## Further reading

- [Generics](https://dart.dev/language/generics)
- [Type system](https://dart.dev/guides/language/type-system)
