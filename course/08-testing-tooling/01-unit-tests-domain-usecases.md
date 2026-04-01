# Unit tests: domain use cases with fakes

## Outcomes

- Test **`GetProducts`** with a **fake** `ProductRepository`—no Flutter binding.
- Run tests with `flutter test` or `dart test` (pure packages).

## Prerequisites

- Use case + repository abstraction complete.

## Theory

**Unit tests** validate business orchestration **in isolation**. Fakes return deterministic data; no network.

Keep tests **fast** and **stable**—no `sleep` in unit tests unless testing timing utilities.

Flutter projects usually run these with **`flutter test`** and `package:flutter_test/flutter_test.dart`. A **pure Dart** package (no Flutter) can use `package:test/test.dart` and **`dart test`** instead—same `expect` style.

## Code

**`test/get_products_test.dart`** — replace `your_app_name` with the **`name:`** from your `pubspec.yaml`.

```dart
import 'package:flutter_test/flutter_test.dart';

import 'package:your_app_name/domain/entities/product.dart';
import 'package:your_app_name/domain/repositories/product_repository.dart';
import 'package:your_app_name/domain/usecases/get_products.dart';

class FakeProductRepository implements ProductRepository {
  @override
  Future<List<Product>> fetchProducts() async {
    return const [
      Product(id: '1', name: 'Test Product', price: 9.99),
    ];
  }
}

void main() {
  test('GetProducts returns data from repository', () async {
    final repository = FakeProductRepository();
    final useCase = GetProducts(repository);

    final products = await useCase.execute();

    expect(products, isNotEmpty);
    expect(products.first.name, equals('Test Product'));
    expect(products.first.price, closeTo(9.99, 0.001));
  });
}
```

Replace `your_app_name` with your package name from `pubspec.yaml`.

## Common mistakes

- Wrong package name in **`import 'package:...'`** paths—must match `pubspec.yaml` `name` (use lowercase + underscores).
- Importing **`flutter/material.dart`** in domain tests unnecessarily. If you only test plain Dart, consider a **`test/`** package import of `test` and run `dart test` from a `packages/domain` subpackage.

## Exercises

### Easy

1. Add a second fake returning **empty** list; assert `isEmpty`.

### Medium

1. Test **`GetFeaturedProducts`** (your extension use case) with a fake that returns mixed prices.

### Stretch

1. Use **`mocktail`** to `verify` `fetchProducts` called exactly once from a higher-level use case.

## Further reading

- [Unit testing introduction](https://docs.flutter.dev/cookbook/testing/unit/introduction)
