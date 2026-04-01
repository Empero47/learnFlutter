# Mixins

## Outcomes

- Declare and apply **mixins** with **`mixin`** and **`with`**.
- Use **`mixin class`** (Dart 3) where a type is both a **class** and a **mixin**.
- Constrain mixin application with **`on`** to access `super` calls or sibling APIs.

## Prerequisites

- [12-inheritance-abstract-interfaces.md](12-inheritance-abstract-interfaces.md)

## Theory

A **mixin** is a bundle of methods/getters that can be **applied** to multiple classes without forcing a single superclass chain. It favours **composition** of behaviours (`Diagnosticable`, `TickerProviderStateMixin` in Flutter).

**Order:** `class X extends A with M1, M2 implements I` — learn the **linearization** rule at a high level: Dart builds a single chain; **conflicts** in method names require explicit overrides.

**`mixin M on SomeClass`** means `M` may only be applied to types that are **`SomeClass` or subclasses**—allows calling `super.foo()` where `SomeClass` defines `foo`.

**`mixin class`** declares a declaration usable both as a **class** (`extends`) and as a **mixin** (`with`). Useful for gradual API design; read linter rules in larger codebases.

## Code

**Version note:** Dart 3.x.

```dart
mixin Timestamped {
  DateTime get createdAt => _createdAt;
  final DateTime _createdAt = DateTime.now();
}

mixin ValidatedName on Object {
  String get name;

  bool get hasValidName => name.trim().isNotEmpty;
}

class User with Timestamped, ValidatedName {
  User(this.name);

  @override
  final String name;
}

/// Mixin limited to types that can `save`.
mixin AutoSave on PersistenceMixin {
  Future<void> persistAll() async {
    await save(); // provided by PersistenceMixin
  }
}

mixin PersistenceMixin {
  Future<void> save() async {}
}

class Document extends Object with PersistenceMixin, AutoSave {}
```

(Adjust imports/names if you split mixins across files in real projects.)

## Common mistakes

- Applying a mixin **`on`** a type that is not in the superclass chain—analyzer error.
- Using mixins to hide **god-object** responsibilities—split domain services instead.

## Exercises

### Easy

1. Add `mixin Identified { String get id; }` and apply it to two unrelated classes.

### Medium

1. Implement `mixin EquatableProps on Object` with `List<Object?> get props` and override `==` / `hashCode` in a subclass (simple hand-rolled Equatable-lite—do not ship to prod without reviewing edge cases).

### Stretch

1. Read [`class-modifiers`](https://dart.dev/language/class-modifiers) section on **`mixin class`** and convert one small example from `mixin` + `class` pair to `mixin class`.

## Further reading

- [Mixins](https://dart.dev/language/mixins)
- [Mixin tutorial](https://dart.dev/guides/language/language-tour#adding-features-to-a-class-mixins)
