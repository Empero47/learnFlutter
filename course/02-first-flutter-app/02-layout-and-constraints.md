# Layout and constraints

## Outcomes

- Use `Row`, `Column`, `Expanded`, and `Flexible`.
- Wrap overflowing content with `SingleChildScrollView`.
- Sketch the constraint flow: parent passes max; child picks size.

## Prerequisites

- [01-widget-basics.md](01-widget-basics.md)

## Theory

Flutter Layout is **constraint-driven**. Parents offer constraints; children propose sizes; parents position them.

Practical rules:

- **`Expanded`** (inside `Row`/`Column`) consumes **flex** space along the main axis.
- **`Flexible`** similar but with `FlexFit.loose` by default—child may be smaller.
- **`SizedBox`** fixes dimensions; **`Padding`** wraps with insets.
- **`Spacer`** is an `Expanded` that paints nothing (flex space).

If children need **more vertical space** than the screen, wrap them in **`SingleChildScrollView`** or use list builders (`ListView`) later.

## Code

**Version note:** Flutter 3.x, Material 3.

```dart
import 'package:flutter/material.dart';

class ProductRow extends StatelessWidget {
  const ProductRow({super.key, required this.title, required this.priceLabel});

  final String title;
  final String priceLabel;

  @override
  Widget build(BuildContext context) {
    return Padding(
      padding: const EdgeInsets.symmetric(horizontal: 16, vertical: 8),
      child: Row(
        children: [
          Expanded(child: Text(title, style: Theme.of(context).textTheme.titleMedium)),
          Text(priceLabel, style: Theme.of(context).textTheme.labelLarge),
        ],
      ),
    );
  }
}

class ProductListPreview extends StatelessWidget {
  const ProductListPreview({super.key});

  @override
  Widget build(BuildContext context) {
    final items = List.generate(30, (i) => ('Product $i', r'$9.99'));
    return Scaffold(
      appBar: AppBar(title: const Text('Catalog preview')),
      body: SingleChildScrollView(
        child: Column(
          crossAxisAlignment: CrossAxisAlignment.stretch,
          children: [
            for (final (title, price) in items) ProductRow(title: title, priceLabel: price),
          ],
        ),
      ),
    );
  }
}
```

## Common mistakes

- **RenderFlex overflow** yellow/black stripes—put scrollable or use `Expanded`/`Flexible` correctly.
- Nesting many `SingleChildScrollView`s without clear need; prefer `ListView.builder` for long lists.

## Exercises

### Easy

1. Build a `Row` with icon + label; give the label `Expanded`.

### Medium

1. Create a screen with 50 dummy rows; fix overflow using `ListView.builder` instead of `Column` (read [`ListView`](https://api.flutter.dev/flutter/widgets/ListView-class.html)).

### Stretch

1. Read [Understanding constraints](https://docs.flutter.dev/ui/layout/constraints) and draw a tiny diagram (paper or Excalidraw) of a `Row` with two `Expanded` flex values 2 and 1.

## Further reading

- [Layout tutorial](https://docs.flutter.dev/ui/layout/tutorial)
- [Common layout widgets](https://docs.flutter.dev/ui/widgets/layout)
