# Adaptive layouts (overview)

## Outcomes

- Know when to use `LayoutBuilder`, `MediaQuery`, and breakpoints.
- Recognize **navigation** differences: phone vs tablet/desktop (e.g. `NavigationBar` vs `NavigationRail`).

## Prerequisites

- Layout lesson in Part 2.

## Theory

Real apps run on many **widths**. A common pattern:

- Read `MediaQuery.sizeOf(context).width`.
- Below ~600 dp: single column + bottom bar.
- Above ~840 dp: side rail + wider content.

Flutter does not force one layout system—combine:

- **`LayoutBuilder`** for local constraints.
- **`MediaQuery`** for global screen metrics.
- **`Adaptive` widgets** (some in Material library) and community packages (optional).

Avoid premature optimization: ship a solid phone layout first; add rail when you have real multi-column designs.

## Code

**Version note:** Flutter 3.x.

```dart
import 'package:flutter/material.dart';

class AdaptiveScaffold extends StatelessWidget {
  const AdaptiveScaffold({super.key, required this.child});

  final Widget child;

  @override
  Widget build(BuildContext context) {
    final width = MediaQuery.sizeOf(context).width;
    final useRail = width >= 720;

    if (!useRail) return child;

    return Row(
      children: [
        NavigationRail(
          selectedIndex: 0,
          onDestinationSelected: (_) {},
          destinations: const [
            NavigationRailDestination(icon: Icon(Icons.home), label: Text('Home')),
            NavigationRailDestination(icon: Icon(Icons.shopping_cart), label: Text('Cart')),
          ],
        ),
        const VerticalDivider(width: 1),
        Expanded(child: child),
      ],
    );
  }
}
```

## Common mistakes

- Hardcoding pixel widths from design tools without `dp` awareness.
- Rebuilding expensive subtrees on every resize—extract and memoize where needed.

## Exercises

### Easy

1. Print `width` and `orientation` with `debugPrint` in `build` of one screen (remove before production).

### Medium

1. On wide screens, show catalog **master** list + detail side-by-side (fake data); on narrow, only list with `go` to detail.

### Stretch

1. Read [flutter_adaptive_scaffold](https://pub.dev/packages/flutter_adaptive_scaffold) docs (optional package) and note pros/cons vs hand-rolled splits.

## Further reading

- [Adaptive design](https://docs.flutter.dev/ui/layout/adaptive-responsive)
- [NavigationRail](https://api.flutter.dev/flutter/material/NavigationRail-class.html)
