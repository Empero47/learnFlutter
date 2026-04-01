# Classes, objects, and composition

## Outcomes

- Define a class with fields, constructors, and methods.
- Prefer **composition** (owning helper objects) over deep inheritance for app models.
- Use `extends` when “is-a” is truly stable; use `implements` for contracts.

## Prerequisites

- [05-functions.md](05-functions.md)

## Theory

**Class** — blueprint for objects. **Instance** — a concrete object in memory.

**Constructor** — builds instances. Dart supports:

- Generative constructors: `Product(this.id, this.name);`
- Named constructors: `Product.empty() : id = '', name = 'unknown';`
- Factory constructors — useful for caching or returning subtypes (later).

**Getters / setters** — computed properties with `get` / `set`.

**Composition:** a `Order` **has** `List<OrderLine>` rather than inheriting from a giant `OrderBase`. This mirrors Flutter UI: small pieces combined.

**Inheritance** is not evil—`CustomPainter` and framework classes use it—but **domain models** and **widgets** usually grow healthier with composition.

## Code

**Version note:** Dart 3.x.

```dart
class OrderLine {
  OrderLine({required this.productId, required this.quantity, required this.unitPrice});

  final String productId;
  final int quantity;
  final double unitPrice;

  double get lineTotal => quantity * unitPrice;
}

class Order {
  Order({required this.id, required this.lines});

  final String id;
  final List<OrderLine> lines;

  double get grandTotal => lines.fold<double>(0, (sum, line) => sum + line.lineTotal);
}

void main() {
  final order = Order(
    id: 'A-1',
    lines: [
      OrderLine(productId: 'sku-1', quantity: 2, unitPrice: 9.5),
      OrderLine(productId: 'sku-2', quantity: 1, unitPrice: 4.25),
    ],
  );
  print(order.grandTotal);
}
```

## Common mistakes

- Mutable collections exposed without copying—callers can break invariants. Prefer `List.unmodifiable` when exposing internal lists from domain types (later lesson tie-in with DDD).

## Exercises

### Easy

1. Add a `String describe()` method on `OrderLine` that returns e.g. `2x sku-1 @ 9.5 = 19.0`.

### Medium

1. Create a `CatalogItem` class (`id`, `title`, `priceCents`) and a function to build an `OrderLine` from a `CatalogItem` and quantity.

### Stretch

1. Read [Effective Dart — design](https://dart.dev/effective-dart/design) sections on `getters` vs methods; convert one method that takes no args into a getter if appropriate.

## Further reading

- [Classes](https://dart.dev/language/classes)
- [Methods](https://dart.dev/language/methods)
- [Class modifiers](https://dart.dev/language/class-modifiers) (skim; `final class`, `sealed` matter more in advanced APIs)
