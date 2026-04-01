# Use cases and repository interfaces

## Outcomes

- Declare **repository interfaces** in domain implementing classes in data.
- Write **use case** classes with an `execute`/`call` method orchestrating repositories.
- Prepare for Bloc to call use cases instead of HTTP clients directly.

## Prerequisites

- Entities lesson.

## Theory

**Repository interface** describes **what** the app needs from persistence/network, not **how**.

**Use case** (interactor) is a single application-specific action: “get products for catalog,” “submit order.” Keeps Bloc event handlers thin.

Naming conventions:

- `GetProducts`, `RefreshCatalog`, `PlaceOrder`.
- Single public method `Future<Result> call()` or `execute()`.

## Code (domain)

**Version note:** Dart 3.x.

```dart
// domain/entities/product.dart
class Product {
  const Product({required this.id, required this.name, required this.price});

  final String id;
  final String name;
  final double price;
}

// domain/repositories/product_repository.dart
import '../entities/product.dart';

abstract class ProductRepository {
  Future<List<Product>> fetchProducts();
}

// domain/usecases/get_products.dart
import '../entities/product.dart';
import '../repositories/product_repository.dart';

class GetProducts {
  GetProducts(this._repository);

  final ProductRepository _repository;

  Future<List<Product>> execute() => _repository.fetchProducts();
}
```

Bloc later:

```dart
on<LoadProducts>(
  (event, emit) async {
    emit(Loading());
    try {
      final items = await _getProducts.execute();
      emit(Loaded(items));
    } catch (e) {
      emit(Failed(e.toString()));
    }
  },
);
```

## Common mistakes

- Giant **“God use case”** doing 12 things—split.

## Exercises

### Easy

1. Add `GetProductById` use case and interface method `Future<Product?> findById(String id)`.

### Medium

1. Compose use case `GetFeaturedProducts` that calls repository then filters in domain (e.g. price < threshold).

### Stretch

1. Introduce **either**/`Result` type (third-party or hand-rolled) instead of throwing in repository—discuss trade-offs.

## Further reading

- [Library tour — dart:core patterns](https://dart.dev/guides/libraries/library-tour)
