# Type tests, casts, and `cast<T>()`

## Outcomes

- Use **`is`** and **`as`** safely with promotion.
- Understand **`as`** can throw at runtime.
- Use **`Iterable.cast<T>()`** and **`List.castFrom`** when modeling legacy APIs.

## Prerequisites

- [03-null-safety.md](03-null-safety.md)
- [11-generics.md](11-generics.md)

## Theory

**`x is T`** promotes `x` to `T` in the true branch. **`x as T`** coerces the static type and throws **`TypeError`** if wrong at runtime.

**`List.cast<T>()`** returns a **lazy** view (may fail on access)—prefer **mapping** to correct types when you control creation.

**`Object?`** top type; avoid **`dynamic`** unless interop forces it.

## Code

**Version note:** Dart 3.x.

```dart
num totalLength(List<Object?> items) {
  var sum = 0;
  for (final item in items) {
    if (item is String) {
      sum += item.length; // promoted
    } else if (item is int) {
      sum += item;
    }
  }
  return sum;
}

List<int> asInts(List<Object?> raw) {
  return raw.map((e) => e as int).toList();
}

void main() {
  print(totalLength(['ab', 3, 'c']));
}
```

## Common mistakes

- **`as`** chains hiding bugs—prefer **`switch`/pattern** or **`sealed`** for known shapes.
- Using **`dynamic`** to silence analyzer—fix the type at the boundary.

## Exercises

### Easy

1. Write `String describe(Object? o)` returning `string(len n)` / `int v` / `other` using **`switch (o)`** patterns.

### Medium

1. Benchmark mentally **`cast<int>()`** vs `.map((e) => e as int)`—read doc comments on **`CastList`**.

### Stretch

1. Read [Type casting](https://dart.dev/guides/language/type-system#type-casts) and **avoid** “cast gymnastics” checklist.

## Further reading

- [Type system](https://dart.dev/guides/language/type-system)
