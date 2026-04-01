# Keys and performance notes (practical)

## Outcomes

- Use **`Key`s** when widget **identity** must persist across rebuilds (`ValueKey`, `ObjectKey`).
- Recognize **`const`** constructors and **`repaint boundaries** as cheap wins.
- Know where to read official **performance** guidance.

## Prerequisites

- Lists with reorder/add/remove.

## Theory

Flutter reconciles widget trees. When list items **reorder**, stable keys help preserve `State` and animations.

**`ValueKey(someId)`** common for dynamic lists.

**`GlobalKey`** powerful but heavy—use sparingly (forms, focus).

Performance hygiene:

- Avoid heavy work in `build`.
- Prefer `ListView.builder` over giant `Column`.
- Split large `build` methods; use `const` widgets.
- Profile with DevTools **Performance** page when guessing stops working.

## Code

```dart
ListView.builder(
  itemCount: products.length,
  itemBuilder: (context, index) {
    final p = products[index];
    return ProductTile(
      key: ValueKey(p.id),
      product: p,
    );
  },
);
```

## Common mistakes

- Random keys (`UniqueKey()` per build) destroy state every frame—bad.

## Exercises

### Easy

1. Remove `ValueKey` from a reorderable list demo and observe wrong state attachment.

### Medium

1. Open DevTools timeline and identify one expensive rebuild to cache with `RepaintBoundary`.

## Further reading

- [When to use keys](https://docs.flutter.dev/ui/widgets/keys)
- [Performance best practices](https://docs.flutter.dev/perf/best-practices)
