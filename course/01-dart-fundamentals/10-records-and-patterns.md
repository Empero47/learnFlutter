# Records, destructuring, and pattern matching

## Outcomes

- Create **records** `(T1, T2)` for lightweight structured returns.
- **Destructure** records and class fields in assignments and `switch`.
- Use **patterns** in `switch` cases for readable branching (Dart 3).

## Prerequisites

- [09-enums-and-enhanced-enums.md](09-enums-and-enhanced-enums.md)
- [04-collections-and-control-flow.md](04-collections-and-control-flow.md)

## Theory

A **record** is an anonymous, immutable aggregate. Syntax: `(x, y)` or `(:foo, :bar)` for **named** fields. Records are **values**—good for returning multiple things without defining a class for every pair.

**Patterns** generalize “compare shape and bind variables.” You will see `case` patterns with `&&`, `||`, and **guards** (`when`).

For Flutter, records appear in many APIs (e.g. **router** extra tuples); comfort here reduces confusion later.

## Code

**Version note:** Dart 3.x.

```dart
({int min, int max}) rangeOf(Iterable<int> nums) {
  var it = nums.iterator;
  if (!it.moveNext()) return (min: 0, max: 0);
  var lo = it.current;
  var hi = it.current;
  while (it.moveNext()) {
    final v = it.current;
    if (v < lo) lo = v;
    if (v > hi) hi = v;
  }
  return (min: lo, max: hi);
}

String quadrant(int x, int y) {
  return switch ((x, y)) {
    (0, 0) => 'origin',
    (final a, final b) when a >= 0 && b >= 0 => 'Q1',
    (final a, final b) when a < 0 && b >= 0 => 'Q2',
    (final a, final b) when a < 0 && b < 0 => 'Q3',
    _ => 'Q4',
  };
}

void main() {
  final r = rangeOf([3, 1, 9, 2]);
  final (:min, :max) = r;
  print('$min..$max');
}
```

## Common mistakes

- Confusing **records** with **`Map`**—records are fixed fields and typed at compile time.
- Over-nesting `switch` patterns where a small helper or enum is clearer.

## Exercises

### Easy

1. Write a function returning `(String name, int quantity)` for a cart line and destructure both in `main`.

### Medium

1. After [`16-class-modifiers-sealed.md`](16-class-modifiers-sealed.md), model `Result<T>` as a **`sealed`** union with success/failure cases and handle it with an **exhaustive** `switch`.

### Stretch

1. Read [Patterns](https://dart.dev/language/patterns) and list three places Flutter SDK uses patterns (search `switch` in docs or skim changelogs).

## Further reading

- [Records](https://dart.dev/language/records)
- [Patterns](https://dart.dev/language/patterns)
