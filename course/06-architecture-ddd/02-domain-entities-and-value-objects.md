# Domain entities, aggregates, and value objects

## Outcomes

- Model **entities** with identity versus **value objects** without.
- Treat **Order** as a small aggregate root enforcing simple invariants.
- Keep domain logic **inside** types instead of scattering across widgets.

## Prerequisites

- [01-clean-architecture-layers.md](01-clean-architecture-layers.md)

## Theory (pragmatic DDD)

**Entity** — has **identity** (`ProductId`, SKU). Two products with different ids are not interchangeable even if titles match.

**Value object** — defined by attributes; immutability common (`Money`, `Email`). In Dart, `final` fields + methods that return new instances instead of mutating.

**Aggregate** — cluster of entities with a **root** that outside code references (`Order`). Internal lines stay consistent via methods on root (`addLine` that checks quantities > 0).

You will not implement full tactical DDD patterns (domain events, specifications) here—mobile apps usually adopt a **subset**.

## Code (pure domain)

**Version note:** Dart 3.x. No Flutter imports.

```dart
// domain/entities/order_line.dart
class OrderLine {
  const OrderLine({
    required this.productId,
    required this.quantity,
    required this.unitPrice,
  });

  final String productId;
  final int quantity;
  final double unitPrice;

  double get lineTotal => quantity * unitPrice;
}

// domain/entities/order.dart
import 'order_line.dart';

class Order {
  Order({
    required this.orderId,
    required List<OrderLine> items,
    DateTime? createdAt,
  })  : items = List.unmodifiable(items),
        createdAt = createdAt ?? DateTime.now() {
    if (items.isEmpty) throw ArgumentError('Order requires at least one line');
  }

  final String orderId;
  final List<OrderLine> items;
  final DateTime createdAt;

  double get totalPrice => items.fold<double>(0, (sum, item) => sum + item.lineTotal);
}
```

## Common mistakes

- Using **JSON maps** as domain entities—couples business rules to wire format.

## Exercises

### Easy

1. Add `OrderLine describe()` method returning a readable string.

### Medium

1. Create `Money` value type storing integer cents with `+` operator—refactor `OrderLine` to use `Money` for `unitPrice` and `lineTotal`.

### Stretch

1. Add factory `Order.singleProduct` enforcing one line only—document why factory constructors express invariants.

## Further reading

- [Effective Dart — design](https://dart.dev/effective-dart/design)
