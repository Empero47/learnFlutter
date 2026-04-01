# Inheritance, `abstract` classes, and `implements`

## Outcomes

- Use **`extends`** for subclassing and **`super`** constructors.
- Define **abstract** methods and classes.
- **`implements`** multiple interfaces and explain how it differs from **`extends`**.
- Know how **mixins** combine with `extends` / `implements` (see [13-mixins.md](13-mixins.md)).

## Prerequisites

- [06-classes-and-oop.md](06-classes-and-oop.md)

## Theory

**Subclassing (`extends`)** creates an “is-a” relationship. The child inherits **implementation** where not overridden.

**`abstract class`** cannot be instantiated directly; it may declare **abstract** members (no body). Forces subclasses to implement.

**`implements`** promises the public **API** of a type without inheriting **implementation**. Common for **testing doubles** and **composition via interface**.

Dart has **implicit interfaces**: every class defines an interface that others can `implement`.

## Code

**Version note:** Dart 3.x.

```dart
abstract class DataSource {
  Future<List<String>> loadIds();
}

class RemoteSource implements DataSource {
  @override
  Future<List<String>> loadIds() async => ['a', 'b'];
}

abstract class BaseLogger {
  void log(String message);
}

class ConsoleLogger extends BaseLogger {
  @override
  void log(String message) => print('[log] $message');
}

class AuditedLogger extends ConsoleLogger {
  int _count = 0;

  @override
  void log(String message) {
    _count++;
    super.log('(#$_count) $message');
  }
}
```

## Common mistakes

- **`implements`** a class but forgetting an override—analyzer will list missing members.
- Deep inheritance trees for **domain models**—prefer **composition** (course theme); inheritance is still right for some framework patterns.

## Exercises

### Easy

1. Add `debugLabel` abstract getter on `DataSource`; implement in `RemoteSource`.

### Medium

1. Create `InMemorySource implements DataSource` returning a modifiable list copy.

### Stretch

1. Read [Effective Dart — design](https://dart.dev/effective-dart/design) on `extends` vs `implements` and paraphrase the guidance.

## Further reading

- [Classes](https://dart.dev/language/classes)
- [Abstract classes](https://dart.dev/language/class-modifiers#abstract)
