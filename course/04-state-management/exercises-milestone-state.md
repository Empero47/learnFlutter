# Milestone: Cart with Provider + catalog with Bloc

## Context

Combine patterns: **Provider** for a shared **CartModel** and **Bloc** for **ProductList** loading states (fake repository ok).

## Requirements

1. `CatalogScreen` uses `ProductListBloc` with loading/loaded/failure (from lesson).
2. Each product row has “Add to cart” calling into **`CartModel`** via Provider (`context.read<CartModel>().add(...)`).
3. `CartScreen` shows total quantity and line summary; lives on its own route (go_router).

## Rubric

- [ ] Bloc does not import UI widgets; only Flutter for `flutter_bloc` wiring is in UI files.
- [ ] No business rules duplicated between Bloc and CartModel for pricing (cart can stay qty-only for now).

## Tier B — Medium

Lift `ProductRepository` registration: pass **real interface** from `main` using `RepositoryProvider` from `provider` or manual constructor injection.

## Tier C — Stretch

Add **event** `ProductListRefreshSilently` that does **not** show full-screen loader—only a small `RefreshIndicator` overlay state.

## Further reading

- [RepositoryProvider](https://pub.dev/documentation/provider/latest/provider/RepositoryProvider-class.html)
