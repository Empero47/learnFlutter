# Provider with ChangeNotifier

## Outcomes

- Register a `ChangeNotifier` above `MaterialApp` with `ChangeNotifierProvider`.
- Use `context.watch`, `context.read`, and `Consumer`.
- Separate **models** from **widgets**.

## Prerequisites

- [01-ephemeral-lifting-provider-intro.md](01-ephemeral-lifting-provider-intro.md)

## Theory

**`ChangeNotifier`** exposes `notifyListeners()`. Provider rebuilds dependents when you notify.

**`context.watch<T>()`** — subscribe: rebuilds when `T` changes.

**`context.read<T>()`** — one-shot access: no subscription (use in `onPressed`).

For granular rebuilds, `Selector` or `context.select` limits churn.

## Code

**Version note:** `provider` 6.x, Flutter 3.x.

```dart
import 'package:flutter/material.dart';
import 'package:provider/provider.dart';

class CartModel extends ChangeNotifier {
  final Map<String, int> _lines = {};

  Map<String, int> get lines => Map.unmodifiable(_lines);
  int get totalItems => _lines.values.fold(0, (a, b) => a + b);

  void add(String productId, [int qty = 1]) {
    _lines[productId] = (_lines[productId] ?? 0) + qty;
    notifyListeners();
  }
}

void main() {
  runApp(
    ChangeNotifierProvider(
      create: (_) => CartModel(),
      child: const CartApp(),
    ),
  );
}

class CartApp extends StatelessWidget {
  const CartApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      theme: ThemeData(useMaterial3: true, colorScheme: ColorScheme.fromSeed(seedColor: Colors.deepOrange)),
      home: const CartDemoPage(),
    );
  }
}

class CartDemoPage extends StatelessWidget {
  const CartDemoPage({super.key});

  @override
  Widget build(BuildContext context) {
    final total = context.watch<CartModel>().totalItems;
    return Scaffold(
      appBar: AppBar(title: Text('Cart items: $total')),
      body: Center(
        child: FilledButton(
          onPressed: () => context.read<CartModel>().add('sku-1'),
          child: const Text('Add mug'),
        ),
      ),
    );
  }
}
```

## Common mistakes

- Creating **two** `CartModel` instances accidentally—ensure **one** provider at the right level.
- Forgetting `notifyListeners()` after mutating model.

## Exercises

### Easy

1. Add `remove(productId)` and a list display of line items.

### Medium

1. Split UI: `CartPage` and `CatalogPage` both read same model from a `MultiProvider` setup.

### Stretch

1. Use `context.select((CartModel c) => c.totalItems)` and explain rebuild scope in a short note.

## Further reading

- [Simple app state](https://docs.flutter.dev/data-and-backend/state-mgmt/simple)
- [ChangeNotifier API](https://api.flutter.dev/flutter/foundation/ChangeNotifier-class.html)
