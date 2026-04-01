# Custom widgets and composition

## Outcomes

- Encapsulate repeated UI in **parameterized** `StatelessWidget`s.
- Prefer **composition** over deep subclassing of framework widgets.
- Know when **custom render objects** are rarely needed (see appendix link).

## Prerequisites

- Material 3 theming; layout lesson.

## Theory

Custom widgets clarify intent: `ProductCard` reads better than a bare `Card` with five nested widgets copy-pasted.

**Composition:** build complex UIs from smaller widgets passing **callbacks** (`onTap`, `onFavorite`).

**Custom render objects:** for bespoke layout/painting perf—last resort; official docs explain `RenderBox` pipeline.

## Code

**Version note:** Flutter 3.x, Material 3 (`TextTheme` names).

```dart
import 'package:flutter/material.dart';

/// Reusable catalog card with title, supporting text, and optional tap.
class CatalogCard extends StatelessWidget {
  const CatalogCard({
    super.key,
    required this.title,
    required this.subtitle,
    this.onTap,
  });

  final String title;
  final String subtitle;
  final VoidCallback? onTap;

  @override
  Widget build(BuildContext context) {
    final textTheme = Theme.of(context).textTheme;
    return Card(
      elevation: 2,
      clipBehavior: Clip.antiAlias,
      child: InkWell(
        onTap: onTap,
        child: Padding(
          padding: const EdgeInsets.all(16),
          child: Column(
            crossAxisAlignment: CrossAxisAlignment.start,
            children: [
              Text(title, style: textTheme.titleLarge),
              const SizedBox(height: 8),
              Text(subtitle, style: textTheme.bodyMedium),
            ],
          ),
        ),
      ),
    );
  }
}
```

## Common mistakes

- Making widgets **too** granular—balance readability vs file count.
- Omitting `const` constructors where all fields are compile-time const-able.

## Exercises

### Easy

1. Add optional trailing `Badge` with stock count.

### Medium

1. Split inner `Column` into `CatalogCardContent` private widget in same file.

### Stretch

1. Add `Semantics` labels for accessibility—read [Accessibility](https://docs.flutter.dev/accessibility-and-localization/accessibility).

## Further reading

- [Building custom widgets](https://docs.flutter.dev/ui/widgets/composition)
- [CustomPaint (often enough before low-level layout)](https://api.flutter.dev/flutter/widgets/CustomPaint-class.html)
