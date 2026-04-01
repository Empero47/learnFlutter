# Functions

## Outcomes

- Define functions with positional and named parameters.
- Use required named parameters and default values.
- Use arrow syntax for one-expression functions.
- Pass functions as values (callbacks)—essential for Flutter.

## Prerequisites

- [04-collections-and-control-flow.md](04-collections-and-control-flow.md)

## Theory

**Positional parameters** are ordered. **Named parameters** use `{ }` or `required` and call sites use labels: `greet(name: 'Ada')`.

**Optional positional** uses `[ ]` brackets.

**First-class functions:** you can store a function in a variable and pass it to another function. Flutter’s `onPressed: () { }` is exactly this idea.

## Code

**Version note:** Dart 3.x.

```dart
double totalPrice(List<double> prices, {double taxRate = 0.07}) {
  final subtotal = prices.fold<double>(0, (a, b) => a + b);
  return subtotal * (1 + taxRate);
}

void forEachProduct(List<String> names, void Function(String) onProduct) {
  for (final n in names) onProduct(n);
}

void main() {
  print(totalPrice([9.99, 4.50]));
  forEachProduct(['tea', 'coffee'], (p) => print('ship $p'));
}
```

## Common mistakes

- Mixing up `required` named vs optional—read call sites carefully.
- Forgetting `()` when you mean to **call** a function vs pass a **reference**.

## Exercises

### Easy

1. Write `int max3(int a, int b, int c)` returning the largest value.

### Medium

1. Write `String formatMoney(int cents, {String symbol = r'$'})` returning e.g. `$12.34`.

### Stretch

1. Implement `List<R> mapList<T, R>(List<T> items, R Function(T) convert)` without using `Iterable.map` (manual loop)—then compare with the stdlib version.

## Further reading

- [Functions](https://dart.dev/language/functions)
- [Typedefs](https://dart.dev/language/typedefs)
