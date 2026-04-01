# Enumerations and exhaustive `switch`

## Outcomes

- Declare plain and **enhanced enums** with fields, methods, and `const` constructors.
- Use **`switch`** on enums and understand **exhaustiveness checking** in Dart 3.
- Know when **`EnumName.values`** and **`byName`** / indexing are appropriate.

## Prerequisites

- [04-collections-and-control-flow.md](04-collections-and-control-flow.md)
- [06-classes-and-oop.md](06-classes-and-oop.md)

## Theory

An **enum** names a fixed set of alternatives. **Enhanced enums** (Dart 2.17+) can carry **fields**, **getters**, and **methods**, which is useful for UI labels, API codes, and analytics keys without parallel maps.

**Exhaustive `switch`:** with sound null safety and **non-abstract** enums, the analyzer errors if you omit a case. Combined with **`sealed`** hierarchies (later lesson), `switch` becomes a lightweight “pattern matcher.”

## Code

**Version note:** Dart 3.x.

```dart
enum PaymentStatus {
  pending('PENDING', 'Awaiting payment'),
  paid('PAID', 'Completed'),
  failed('FAILED', 'Could not charge');

  const PaymentStatus(this.code, this.userMessage);

  final String code;
  final String userMessage;

  bool get isTerminal => this == PaymentStatus.paid || this == PaymentStatus.failed;
}

String describe(PaymentStatus s) {
  return switch (s) {
    PaymentStatus.pending => 'Still waiting…',
    PaymentStatus.paid => 'Thank you!',
    PaymentStatus.failed => 'Try another card.',
  };
}

void main() {
  final s = PaymentStatus.values.byName('PAID');
  print(s.userMessage);
  print(describe(s));
}
```

## Common mistakes

- Using **stringly-typed** APIs where an enum would prevent typos.
- Forgetting that **`values.byName`** throws if the string is unknown—use **`try/catch`**, an **`asNameMap()`** lookup, or a small **`byNameOrNull`** extension.

## Exercises

### Easy

1. Add `PaymentStatus.refunded` with a new code/message and update all `switch`es until the analyzer is happy.

### Medium

1. Write `PaymentStatus? parseStatus(String? raw)` returning `null` for null/unknown strings (use `tryByName` if available, or a small map fallback).

### Stretch

1. Read [Enumerations](https://dart.dev/language/enums) and compare **plain** vs **enhanced** enum bytecode size implications (skim “Effective Dart” style guidance).

## Further reading

- [Enums](https://dart.dev/language/enums)
- [Switch expressions](https://dart.dev/language/patterns#switch-statements-and-expressions)
