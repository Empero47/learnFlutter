# Collections and control flow

## Outcomes

- Use `List`, `Map`, and `Set` with generics.
- Loop with `for`, `for-in`, and `collection for`.
- Branch with `if`/`else` and `switch` (including modern patterns in Dart 3).

## Prerequisites

- [03-null-safety.md](03-null-safety.md)

## Theory

**`List<E>`** — ordered, indexed. Literals: `[1, 2, 3]`.

**`Map<K,V>`** — key/value. Literals: `{'a': 1}`.

**`Set<E>`** — unique elements.

**Collection `for` and `if` (in collection literals):**

```dart
final nums = [for (var i = 0; i < 3; i++) i];
final maybe = [if (2 > 1) 'yes'];
```

Dart 3 **pattern matching** in `switch` is powerful; for beginners, classic `switch` on constants is enough until you meet sealed classes later in the course.

## Code

**Version note:** Dart 3.x.

```dart
void main() {
  final products = <String>['Mug', 'Notebook', 'Pen'];
  for (final p in products) {
    print(p.toUpperCase());
  }

  final prices = <String, int>{'Mug': 12, 'Notebook': 8};
  prices.forEach((name, cents) {
    print('$name: \$${(cents / 100).toStringAsFixed(2)}');
  });
}
```

## Common mistakes

- Using `[]` where a type inference picks `List<dynamic>` unintentionally—prefer `<Type>#[]` or typed variables.
- Confusing `map` on `Iterable` with `Map` type (same word, different concepts).

## Exercises

### Easy

1. Create a `List<int>` of five numbers and print their sum using a `for` loop.

### Medium

1. Build a `Map<String, int>` of product name → stock count. Print all entries with stock `< 5` (if none, print “all well stocked”).

### Stretch

1. Read [Patterns](https://dart.dev/language/patterns) and rewrite one `if`-chain as a `switch` expression on a simple record or object (optional if patterns feel heavy—come back later).

## Further reading

- [Collections](https://dart.dev/language/collections)
- [Loops](https://dart.dev/language/loops)
- [Control flow](https://dart.dev/language/control-flow)
