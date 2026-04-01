# Null safety

## Outcomes

- Distinguish non-nullable `String` from nullable `String?`.
- Use `?.`, `??`, `!`, and `late` responsibly.
- Understand **flow promotion** after null checks.

## Prerequisites

- [02-types-and-variables.md](02-types-and-variables.md)

## Theory

Dart **sound null safety** means types declare whether `null` is allowed:

- `String name` — must not be `null`.
- `String? nickname` — may be `null`.

**Safe navigation:** `user?.name` is `null` if `user` is `null`.

**Coalesce:** `name ?? 'Guest'` picks the left side unless it is `null`, then the right.

**Assertion `!`:** tells the compiler “I know this is not null.” If you are wrong, you get a **runtime** crash. Prefer checks, early returns, or `??`.

**Promotion:**

```dart
void greet(String? name) {
  if (name == null) return;
  print(name.length); // name promoted to String
}
```

**`late`:** deferred initialization; use sparingly. Good for fields initialized in `initState` in Flutter; dangerous if you forget to assign before read.

## Code

**Version note:** Dart 3.x.

```dart
String firstNonEmpty(String? a, String? b) {
  if (a != null && a.isNotEmpty) return a;
  if (b != null && b.isNotEmpty) return b;
  return '—';
}

void main() {
  print(firstNonEmpty(null, 'hi')); // hi
  print(firstNonEmpty('', null)); // —
}
```

## Common mistakes

- Sprinkling `!` everywhere instead of fixing logic.
- Returning `null` from a function declared as non-nullable `String`.

## Exercises

### Easy

1. Write a function `String label(String? input)` that returns `'(empty)'` when `input` is null or empty string, otherwise returns `input`.

### Medium

1. Write a function that parses a string to `int?` using `int.tryParse` and returns double the number, or `null` if parsing fails.

### Stretch

1. Read [Understanding null safety](https://dart.dev/null-safety/understanding-null-safety) and explain **definite assignment** in your own words in a short note.

## Further reading

- [Null safety](https://dart.dev/null-safety)
- [Booleans and null](https://dart.dev/language/boolean)
