# Accessibility: semantics, labels, and touch targets

## Outcomes

- Expose meaningful **`Semantics`** (or rely on widgets that already do, like `Semantics` wrappers from Material).
- Set **labels** and **hints** where custom hit targets are not obvious.
- Hit **minimum touch target** guidance (about **48×48 logical pixels** on mobile) and **contrast** awareness.

## Prerequisites

- [01-widget-basics.md](01-widget-basics.md)
- [03-material-theme-m3.md](03-material-theme-m3.md)

## Theory

Assistive technologies (TalkBack, VoiceOver, keyboards, switch control) read a **semantics tree** parallel to the visual UI. Flutter builds it from:

- **explicit** `Semantics` widgets,
- **implicit** semantics from `Button`, `TextField`, `AppBar`, etc.

Custom painted or purely visual widgets may expose **nothing** unless you add semantics.

**Touch targets:** interactive regions smaller than ~48×48 dp are hard to tap and fail many accessibility audits. Use **`minimumSize`** on `ButtonStyle`, `SizedBox`, or `ConstrainedBox`.

**Color contrast:** text on backgrounds should meet WCAG-style ratios; use **theme** roles (`onSurface` on `surface`) instead of arbitrary low-contrast pairings.

## Code

**Version note:** Flutter 3.x, Material 3.

```dart
import 'package:flutter/material.dart';

class AccessibleTile extends StatelessWidget {
  const AccessibleTile({super.key, required this.title, required this.onTap});

  final String title;
  final VoidCallback onTap;

  @override
  Widget build(BuildContext context) {
    return Semantics(
      button: true,
      label: title,
      hint: 'Double tap to open details',
      child: InkWell(
        onTap: onTap,
        child: ConstrainedBox(
          constraints: const BoxConstraints(minHeight: 48, minWidth: 48),
          child: Padding(
            padding: const EdgeInsets.all(12),
            child: Text(title, style: Theme.of(context).textTheme.titleMedium),
          ),
        ),
      ),
    );
  }
}
```

**Merge / exclude:** use `MergeSemantics` to combine child nodes into one announcement, or **`ExcludeSemantics`** when decorative (purely visual, no meaning).

## Common mistakes

- **`GestureDetector`** on a `Container` with only color—no **semantics** and no **Material** ripple—bad for both a11y and UX. Prefer **`InkWell`** / **`IconButton`** / **`FilledButton`**.
- **Redundant** labels—`IconButton` already takes `tooltip`, which feeds semantics; don’t duplicate unintelligibly.

## Exercises

### Easy

1. Turn on **TalkBack** (Android) or **VoiceOver** (iOS) and navigate your catalog list milestone; note one confusing announcement.

### Medium

1. Wrap a custom card in **`Semantics`** with `label` and verify the announcement improves.

### Stretch

1. Read [Accessibility testing](https://docs.flutter.dev/testing/accessibility) and run **`flutter test`** with a semantics matcher from `package:flutter_test` on one widget.

## Further reading

- [Accessibility & localization overview](https://docs.flutter.dev/ui/accessibility-and-localization)
- [Semantics class](https://api.flutter.dev/flutter/widgets/Semantics-class.html)
- [Understanding Flutter’s accessibility](https://docs.flutter.dev/ui/accessibility)
