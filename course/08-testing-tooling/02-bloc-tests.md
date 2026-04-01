# Bloc tests with bloc_test

## Outcomes

- Use **`blocTest`** to assert emitted states for event sequences.
- Compare equality of **state classes** (Equatable or manual `==`).

## Prerequisites

- Bloc lesson; unit test basics.

## Theory

`blocTest` from **`bloc_test`** wraps async event pumping and optional `expect` on emitted states.

Pattern:

```dart
blocTest<ProductListBloc, ProductListState>(
  'emits loading then loaded',
  build: () => ProductListBloc(getProducts: fakeGetProducts),
  act: (bloc) => bloc.add(LoadRequested()),
  expect: () => [isA<ProductListLoading>(), isA<ProductListLoaded>()],
);
```

## Code

**Version note:** `bloc` 8.x / `bloc_test` 9.x — align versions.

```dart
import 'package:bloc_test/bloc_test.dart';
import 'package:flutter_test/flutter_test.dart';

void main() {
  group('ProductListBloc', () {
    blocTest<ProductListBloc, ProductListState>(
      'load success',
      build: () {
        final repo = FakeProductRepository();
        final getProducts = GetProducts(repo);
        return ProductListBloc(getProducts: getProducts);
      },
      act: (b) => b.add(LoadRequested()),
      expect: () => [
        isA<ProductListLoading>(),
        isA<ProductListLoaded>(),
      ],
    );
  });
}
```

Define `ProductListBloc` to match your app (constructor names).

## Common mistakes

- **Order-sensitive** expectations wrong when initial state already matches first expected—set `seed` or adjust `skip` parameter (read `bloc_test` docs).

## Exercises

### Easy

1. Add failure path test with fake throwing `Exception`.

### Medium

1. Use **`mocktail`** for repository verifying no duplicate calls on rapid double-tap (debounce lesson tie-in).

## Further reading

- [bloc_test](https://pub.dev/packages/bloc_test)
- [Testing recipes — Bloc](https://bloclibrary.dev/testing/)
