# Offline-first and caching strategies (overview)

## Outcomes

- Name common strategies: **cache-then-network**, **network-then-cache**, **SWR**-like refresh.
- Recognize consistency challenges (stale data, conflicts).

## Prerequisites

- HTTP + SQLite lessons.

## Theory

Mobile networks fail. **Offline-first** UIs still open and show **last known** data.

Patterns:

1. **Stale-while-revalidate:** show cache immediately; refresh in background; diff UI subtly (banner “Refreshing…”).

2. **Queue writes:** mutations stored locally when offline; sync when online—requires **conflict resolution** (last-write-wins, CRDTs—usually beyond intro courses).

3. **TTL:** if cache older than N minutes, show stale badge.

Architecture layers help: repository decides policy; Bloc sees unified **`ProductRepositoryResult`**.

## Code

No single canonical snippet—sketch of policy inside a repository method:

```dart
Future<List<ProductDto>> loadCatalog({bool forceRefresh = false}) async {
  if (!forceRefresh) {
    final cached = await _db.allProducts();
 if (cached.isNotEmpty) return cached.map(ProductDto.fromRow).toList();
  }
  try {
    final fresh = await _api.fetchProducts();
    await _db.upsertProducts(fresh);
    return fresh.map(ProductDto.fromJson).toList();
  } catch (_) {
    final cached = await _db.allProducts();
    if (cached.isEmpty) rethrow;
    return cached.map(ProductDto.fromRow).toList();
  }
}
```

(`fromRow` you implement.)

## Common mistakes

- Treating **local cache** as source of truth for financial balances without server reconciliation.
- Infinite retry loops without backoff.

## Exercises

### Easy

1. List three user-visible signals that data might be stale.

### Medium

1. Implement `forceRefresh` parameter plumbed from UI pull-to-refresh to repository.

### Stretch

1. Read about **idempotency keys** for POST/PUT (blog or Stripe API docs) and summarize why offline queues need them.

## Further reading

- [connectivity_plus](https://pub.dev/packages/connectivity_plus) for reachability hints (not perfect offline detection).
