# Operators, callable objects, and typedefs

## Outcomes

- Overload **`+`**, **`[]`**, **`==`**, and other **operators** where appropriate.
- Make a class **callable** with `call()`.
- Use **`typedef`** for concise function and type aliases.

## Prerequisites

- [05-functions.md](05-functions.md)
- [06-classes-and-oop.md](06-classes-and-oop.md)

## Theory

Dart supports a **fixed set** of overridable operators. Use them when the meaning is **standard** (`Money + Money`), not for surprising side effects.

**Callable objects** implement `Function` shape via `R call(...)` so instances can be invoked like functions—handy for **policy objects** and test fakes.

**Typedefs** shorten complex types: `typedef JsonMap = Map<String, dynamic>;`, `typedef Pred<T> = bool Function(T);`.

## Code

**Version note:** Dart 3.x.

```dart
class Vector2 {
  const Vector2(this.x, this.y);
  final double x;
  final double y;

  Vector2 operator +(Vector2 o) => Vector2(x + o.x, y + o.y);

  @override
  bool operator ==(Object other) =>
      other is Vector2 && x == other.x && y == other.y;

  @override
  int get hashCode => Object.hash(x, y);
}

class Multiplier {
  const Multiplier(this.factor);
  final int factor;

  int call(int value) => value * factor;
}

typedef IntPredicate = bool Function(int);

bool any(IntPredicate pred, Iterable<int> nums) {
  for (final n in nums) {
    if (pred(n)) return true;
  }
  return false;
}

void main() {
  const double = Multiplier(2);
  print(double(21)); // 42
  print(any((n) => n.isEven, [1, 3, 5, 7, 8]));
}
```

## Common mistakes

- Overriding `==` without compatible **`hashCode`**—breaks `Set`/`Map` keys.
- Using `call` without documenting that instances are meant to be invoked—can confuse readers.

## Exercises

### Easy

1. Add `Vector2 operator *(double s)` scalar multiply.

### Medium

1. Implement a **`Money`** class (integer cents) with `+`, `-`, and `==`/`hashCode` (no float rounding).

### Stretch

1. Read [Operators](https://dart.dev/guides/language/language-tour#a-note-for-java-developers) limiting table—list three operators you **cannot** overload.

## Further reading

- [Methods — Operators](https://dart.dev/language/methods#operators)
- [Typedefs](https://dart.dev/language/typedefs)
