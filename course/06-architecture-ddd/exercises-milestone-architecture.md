# Milestone: Vertical slice `GetProducts` end-to-end

## Context

Wire **domain → data → presentation** for catalog products.

## Requirements

1. **Domain:** `Product` entity, `ProductRepository` interface, `GetProducts` use case.
2. **Data:** `ProductDto`, mapper, `ProductRepositoryImpl` with `http` (fake server or mock JSON file URL).
3. **Presentation:** `ProductListBloc` using **only** `GetProducts` (no `http` in bloc).
4. **`main.dart`:** compose dependencies and provide bloc.

## Rubric

- [ ] `dart analyze` on `domain` folder theoretically clean of Flutter—verify by moving domain to a small `packages/domain` package (optional stretch).
- [ ] Swap `ProductRepositoryImpl` with `FakeProductRepository` without changing Bloc code.

## Tier B — Medium

Add **second use case** `SearchProducts(String query)` reusing same repository list (in-memory filter OK).

## Tier C — Stretch

Publish `domain` as **path package** in a monorepo-style folder (`packages/domain/pubspec.yaml`) and depend on it from app—taste of modularization.

## Further reading

- [Creating packages](https://docs.flutter.dev/packages-and-plugins/developing-packages)
