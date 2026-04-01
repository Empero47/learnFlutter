# Hero animations and custom page transitions

## Outcomes

- Connect two widgets with matching **`Hero`** tags for shared element transitions.
- Customize routes with **`PageRouteBuilder`** or `go_router` transition configs.

## Prerequisites

- Navigation lesson.

## Theory

**Hero** flight animates a shared visual between routes. **Tags must be unique** on the current navigator stack.

**Custom transitions** use `transitionsBuilder` to combine `FadeTransition`, `SlideTransition`, etc.

## Code

**Hero pair (simplified)**

```dart
// List screen tile leading:
Hero(
  tag: 'product-image-${product.id}',
  child: ClipRRect(
    borderRadius: BorderRadius.circular(8),
    child: Image.network(product.imageUrl, width: 56, height: 56, fit: BoxFit.cover),
  ),
);

// Detail screen header:
Hero(
  tag: 'product-image-${product.id}',
  child: Image.network(product.imageUrl, height: 240, width: double.infinity, fit: BoxFit.cover),
);
```

**Custom route (imperative Navigator)**

```dart
Route<void> fadeRoute(Widget page) => PageRouteBuilder<void>(
      pageBuilder: (context, animation, secondaryAnimation) => page,
      transitionsBuilder: (context, animation, secondaryAnimation, child) {
        return FadeTransition(opacity: animation, child: child);
      },
    );
```

For **go_router**, see package docs for `CustomTransitionPage` patterns.

## Common mistakes

- Duplicate hero tags in the same route tree.
- Using Hero on widgets that change **layout ancestor** in ways that break flight (read framework error messages carefully).

## Exercises

### Easy

1. Hero animate a **circular avatar** from list to profile header.

### Medium

1. Combine **Hero** with **Fade** on route for non-shared content.

### Stretch

1. Implement staggered list entrance with [`flutter_staggered_animations`](https://pub.dev/packages/flutter_staggered_animations) (optional package).

## Further reading

- [Hero animations](https://docs.flutter.dev/ui/animations/hero-animations)
