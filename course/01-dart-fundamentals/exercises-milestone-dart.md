# Milestone: Dart console — mini shop catalog

## Context

After the **core** lessons (01–08), you can attempt this milestone once; completing the **extended** lessons (09–22) first makes Tier D natural. Build a **console** program (no Flutter) that models a tiny product catalog and simulates loading data asynchronously. This mirrors later **repository** patterns in a simpler setting.

## Requirements

1. **`Product` class** — `id` (`String`), `title` (`String`), `priceCents` (`int`). Method `String get displayPrice` → e.g. `$12.99`.
2. **`CatalogService`** — `Future<List<Product>> loadProducts()` that waits ~500ms then returns at least three hard-coded products (simulated network).
3. **`CartLine`** — `productId`, `quantity`.
4. **`Cart`** — holds lines; `void add(String productId, int qty)`; `int subtotalCents(List<Product> catalog)` that resolves ids to prices (ignore unknown ids).
5. **`main`** — `await` catalog load, print products, add a few lines to cart, print subtotal in dollars.

## Rubric (self-check)

- [ ] `dart analyze` is clean.
- [ ] No Flutter imports; pure Dart.
- [ ] Uses **null-safe** types throughout.
- [ ] At least one **meaningful** `try/catch` OR explicit validation with `FormatException` for user input (optional: read quantity from stdin).

## Tier A — Easy extension

Print a sorted list of product titles.

## Tier B — Medium extension

Read product id + quantity from stdin in a loop until user types `checkout`. Handle unknown ids gracefully.

## Tier C — Stretch

Introduce a simple **interface**:

```dart
abstract class ProductSource {
  Future<List<Product>> fetchAll();
}
```

Provide `FakeProductSource` (your hard-coded list) and make `main` depend on `ProductSource` only.

## Tier D — Advanced (uses 09–22)

Apply only after the extended track (or selectively as you learn):

1. **`sealed` result** — Model `loadProducts` as `sealed class CatalogLoad` with `Loading`, `Ok(List<Product>)`, and `Err(String)` variants; use a **switch** on the result in `main` (`16-class-modifiers-sealed.md`).
2. **`enum` + enhanced** — Replace string status codes with an **enhanced enum** for `InventoryState` (in stock / low / out) on `Product` (`09-enums-and-enhanced-enums.md`).
3. **Mixin + extension** — Subclass `Product` (e.g. `ShelfProduct`) and add `mixin Describe on Product` with `String summary() => '$title (${displayPrice})'` via `super` fields; add an **extension** on `List<Product>` that returns a **bulleted** multiline catalog string (`13-mixins.md`, `14-extensions.md`).
4. **Isolate** — Move a **CPU-heavy** fake step (e.g. sorting or parsing 10k dummy JSON strings) off the main path with **`Isolate.run`** and print timings (`18-concurrency-isolates-and-the-event-loop.md`).

## Reflection

Write 5 sentences: where did `async` confuse you? How is `ProductSource` like a repository interface you will see in Flutter architecture?

## Further reading

- [Library tour](https://dart.dev/guides/libraries/library-tour)
- [Command-line apps](https://dart.dev/tutorials/server/cmdline)
