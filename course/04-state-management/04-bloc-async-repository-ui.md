# Bloc + async: loading, error, repository-shaped flow

## Outcomes

- Model UI states as **sealed**/`union` types: `loading`, `success`, `failure`.
- Call async code from **`Bloc`/`Emitter`** without blocking UI.
- Show **different widgets** per state (`BlocBuilder` / `switch` on state).

## Prerequisites

- [03-bloc-counter-and-events.md](03-bloc-counter-and-events.md)

## Theory

Production screens rarely use raw `int` state. Typical **network fetch**:

1. UI dispatches `LoadRequested`.
2. Bloc emits **loading**.
3. On success: emit **loaded(data)**.
4. On failure: emit **error(message)**.

Repository interface (real impl in data layer module) keeps HTTP details out of the bloc.

## Code

**Version note:** Dart 3 sealed classes.

```dart
import 'package:bloc/bloc.dart';
import 'package:flutter/material.dart';
import 'package:flutter_bloc/flutter_bloc.dart';

class Product {
  const Product({required this.id, required this.title});
  final String id;
  final String title;
}

abstract class ProductRepository {
  Future<List<Product>> fetchProducts();
}

class FakeProductRepository implements ProductRepository {
  @override
  Future<List<Product>> fetchProducts() async {
    await Future<void>.delayed(const Duration(milliseconds: 400));
    return const [
      Product(id: '1', title: 'Mug'),
      Product(id: '2', title: 'Tea'),
    ];
  }
}

sealed class ProductListEvent {}

final class ProductListLoadRequested extends ProductListEvent {}

sealed class ProductListState {}

final class ProductListInitial extends ProductListState {}

final class ProductListLoading extends ProductListState {}

final class ProductListLoaded extends ProductListState {
  ProductListLoaded(this.products);
  final List<Product> products;
}

final class ProductListFailure extends ProductListState {
  ProductListFailure(this.message);
  final String message;
}

class ProductListBloc extends Bloc<ProductListEvent, ProductListState> {
  ProductListBloc({required ProductRepository repository})
      : _repository = repository,
        super(ProductListInitial()) {
    on<ProductListLoadRequested>(_onLoad);
  }

  final ProductRepository _repository;

  Future<void> _onLoad(ProductListLoadRequested event, Emitter<ProductListState> emit) async {
    emit(ProductListLoading());
    try {
      final items = await _repository.fetchProducts();
      emit(ProductListLoaded(items));
    } catch (e) {
      emit(ProductListFailure(e.toString()));
    }
  }
}

class ProductListView extends StatelessWidget {
  const ProductListView({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Catalog')),
      body: BlocBuilder<ProductListBloc, ProductListState>(
        builder: (context, state) {
          return switch (state) {
            ProductListInitial() => const SizedBox.shrink(),
            ProductListLoading() => const Center(child: CircularProgressIndicator()),
            ProductListLoaded(:final products) => ListView.builder(
                itemCount: products.length,
                itemBuilder: (_, i) {
                  final p = products[i];
                  return ListTile(title: Text(p.title));
                },
              ),
            ProductListFailure(:final message) => Center(child: Text(message)),
          };
        },
      ),
      floatingActionButton: FloatingActionButton(
        onPressed: () => context.read<ProductListBloc>().add(ProductListLoadRequested()),
        child: const Icon(Icons.refresh),
      ),
    );
  }
}
```

Wire with:

```dart
BlocProvider(
  create: (_) => ProductListBloc(repository: FakeProductRepository())..add(ProductListLoadRequested()),
  child: const ProductListView(),
)
```

## Common mistakes

- Emitting after `await` without checking **`isClosed`** on long operations in older patterns—in modern `emitter` API, prefer cancellation tokens or `repository` that respects lifecycle (advanced).
- Putting **JSON parsing** inside the bloc—better in a repository/mapper (architecture module).

## Exercises

### Easy

1. Add **retry** button visible only in `Failure`.

### Medium

1. Debounce rapid refresh taps (simple `bool _inFlight` field inside bloc or stream transformer—optional).

### Stretch

1. Introduce **`Equatable`** on states to reduce redundant rebuilds (read package docs).

## Further reading

- [Bloc conventions](https://bloclibrary.dev/architecture/)
- [Emitter API](https://pub.dev/documentation/bloc/latest/bloc/Emitter-class.html)
