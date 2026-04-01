# Class modifiers: `sealed`, `final`, `base`, `interface`

## Outcomes

- Use **`sealed class`** to enforce **exhaustive** subtyping in the **same library**.
- Distinguish **`final`**, **`base`**, and **`interface`** modifiers (Dart 3).
- Model **algebraic** state with **sealed** hierarchies (`Result`, `AsyncState`).

## Prerequisites

- [12-inheritance-abstract-interfaces.md](12-inheritance-abstract-interfaces.md)
- [10-records-and-patterns.md](10-records-and-patterns.md)

## Theory

Dart 3 **class modifiers** control **who can subclass or implement** a declaration **outside its library**.

| Modifier   | Rough meaning outside declaring library |
|-----------|----------------------------------------|
| `sealed`  | Cannot be extended/implemented/imixed **except** subtypes in **same library**; enables **exhaustive** switches. |
| `final`   | Cannot be extended, implemented, or mixed by **other libraries**. |
| `interface` | Can be **implemented**, not **extended**. |
| `base`    | Must be **extended** (not `implements`) when used as a supertype from other libraries. |

**Sealed unions** replace some uses of **visitor** patterns:

```dart
sealed class LoadState<T> {}

final class Loading<T> extends LoadState<T> {}

final class Data<T> extends LoadState<T> {
  Data(this.value);
  final T value;
}

final class ErrorState<T> extends LoadState<T> {
  ErrorState(this.message);
  final String message;
}
```

Then `switch (state) { ... }` must cover all subtypes in the same library.

## Common mistakes

- Putting **sealed** types in a file that grows huge—split with **`part` / `part of`** intentionally or reorganize packages (teams differ on `part` usage).

## Exercises

### Easy

1. Add a fourth case `Empty<T>` to `LoadState` and fix all `switch` statements.

### Medium

1. Mark a small domain type `base class Vehicle` in one library and try to `implements` it from another library—observe the analyzer error.

### Stretch

1. Read [Class modifiers](https://dart.dev/language/class-modifiers) and summarize when **final** classes help **API stability** for package authors.

## Further reading

- [Class modifiers](https://dart.dev/language/class-modifiers)
- [Sealed class](https://dart.dev/language/class-modifiers#sealed)
