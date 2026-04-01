# Route parameters and nested navigation

## Outcomes

- Read **path parameters** from `GoRouterState`.
- Optionally use **`ShellRoute`** for persistent UI (tabs/scaffold with child navigator).

## Prerequisites

- [01-go-router-setup.md](01-go-router-setup.md)

## Theory

**Path parameters** appear as `:id` segments:

```dart
GoRoute(
  path: '/product/:productId',
  builder: (context, state) {
    final id = state.pathParameters['productId']!;
    return ProductScreen(productId: id);
  },
),
```

**Query parameters:** `state.uri.queryParameters['ref']`.

**`ShellRoute`** wraps child routes with a parent widget—classic for bottom navigation where the shell stays mounted.

## Code

**Version note:** `go_router` 14.x.

```dart
import 'package:flutter/material.dart';
import 'package:go_router/go_router.dart';

class ProductScreen extends StatelessWidget {
  const ProductScreen({super.key, required this.productId});

  final String productId;

  @override
  Widget build(BuildContext context) {
    final theme = Theme.of(context).textTheme;
    return Scaffold(
      appBar: AppBar(title: Text('Product $productId')),
      body: Center(child: Text('Detail for $productId', style: theme.titleLarge)),
    );
  }
}
```

**Shell sketch**

```dart
ShellRoute(
  builder: (context, state, child) {
    return ScaffoldWithNavBar(child: child);
  },
  routes: [
    GoRoute(path: '/a', builder: (_, __) => const ScreenA()),
    GoRoute(path: '/b', builder: (_, __) => const ScreenB()),
  ],
);
```

(Implements `ScaffoldWithNavBar` with `NavigationBar` that calls `context.go('/a')` etc.)

## Common mistakes

- Assuming `pathParameters` always exist—validate or show 404.

## Exercises

### Easy

1. Add `/product/:productId` to your router; navigate from list rows with `context.push('/product/$id')`.

### Medium

1. Pass an optional `?promo=summer` query param and display it on the product page if present.

### Stretch

1. Implement a **404** page with a catch-all or `redirect` (read go_router error handling topics).

## Further reading

- [Nested navigation](https://pub.dev/documentation/go_router/latest/topics/Nested%20navigation-topic.html)
- [Transition animations](https://pub.dev/documentation/go_router/latest/topics/Transition%20animations-topic.html)
