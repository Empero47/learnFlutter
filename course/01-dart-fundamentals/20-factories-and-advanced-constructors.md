# Factories, redirecting constructors, and tear-offs

## Outcomes

- Use **factory constructors** for caching, subtypes, or subtype selection.
- Use **redirecting constructors** `Named(...) : this(...)` to DRY up logic.
- Apply **constructor tear-offs** where types align (`trim` on `Iterable<String>`).

## Prerequisites

- [06-classes-and-oop.md](06-classes-and-oop.md)
- [11-generics.md](11-generics.md)

## Theory

**Generative constructors** create instances in the usual way.

**Factory constructors** may return a **new** object, an **existing** cached instance, or an instance of a **subtype**. Common for JSON decoding (`fromJson`) and **flyweight**-style identity for immutable refs.

**Redirecting** forwards from one named constructor to another in the same class.

**Const constructors** demand fields that are compile-time friendly; **`const`** instances are canonicalized when possible.

**Tear-offs:** where a function value is expected, a **constructor reference** like `MyClass.named` can stand in for a lambda when parameters match (`dart analyze` validates).

## Code

**Version note:** Dart 3.x.

```dart
class ApiConfig {
  ApiConfig._(this.baseUrl);
  final Uri baseUrl;

  static ApiConfig? _instance;

  factory ApiConfig.instance() {
    _instance ??= ApiConfig._(Uri.parse('https://api.example.com'));
    return _instance!;
  }
}

/// Flyweight-style handle; same [id] shares one instance.
class ProductRef {
  ProductRef._(this.id);
  final String id;

  static final Map<String, ProductRef> _cache = {};

  factory ProductRef(String id) {
    return _cache.putIfAbsent(id, () => ProductRef._(id));
  }
}

/// Redirecting generative constructor.
class Customer {
  Customer.registered(this.id, this.name);

  Customer.guest(String name)
      : this.registered('guest-${name.hashCode}', name);

  final String id;
  final String name;
}

String trimLeading(String s) => s.trimLeft();

void useTearOff(List<String> lines) {
  final trimmed = lines.map(trimLeading).toList();
  print(trimmed);
}

void main() {
  final a = ProductRef('sku-1');
  final b = ProductRef('sku-1');
  print(identical(a, b)); // true
  useTearOff(['  a', ' b ']);
}
```

## Common mistakes

- Using **singleton** factories for **testability** without reset hooks—prefer **DI** at app composition root.
- Wrong **`map` tear-off**: `ints.map(String.fromCharCode)` only works when types line up; otherwise use a lambda.

## Exercises

### Easy

1. Add `const Point(double x, double y)` with `const Point.origin() : this(0, 0);` (named redirecting).

### Medium

1. Implement `factory Order.fromJson(Map<String, dynamic> json)` returning an `Order` or throwing `FormatException` on bad input.

### Stretch

1. Read [Factory constructors](https://dart.dev/language/constructors#factory-constructors) and note when **`factory`** can return **`Future`**—(hint: it cannot—use static async methods instead).

## Further reading

- [Constructors](https://dart.dev/language/constructors)
- [Migration: constructor tear-offs](https://github.com/dart-lang/language/blob/main/working/0216%20-%20constructor%20tearoffs/tearoffs-libraries.md) (language repo — conceptual)
