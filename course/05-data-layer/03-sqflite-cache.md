# Local persistence with sqflite

## Outcomes

- Create a **SQLite** database with **`sqflite`** on mobile/desktop paths where supported.
- Define a simple `products` table; upsert rows from network responses.
- Read cache on startup when offline (conceptually).

## Prerequisites

- Async Dart; basic SQL comfort helps.

## Theory

**SQLite** is an on-device relational database. **`sqflite`** wraps platform-native SQLite for Android/iOS; desktop support varies—check package page for your targets.

**Pattern:**

1. Open DB file (`getDatabasesPath()` + `openDatabase`).
2. `CREATE TABLE IF NOT EXISTS` in `onCreate`.
3. Use **transactions** for batch writes.

For larger schemas consider **Drift** (typed SQL builder). This lesson stays imperative SQL for transparency.

## Code

**Version note:** `sqflite` 2.x; `path` for file paths.

```dart
import 'package:path/path.dart' as p;
import 'package:sqflite/sqflite.dart';

class ProductCacheDb {
  ProductCacheDb(this._db);
  final Database _db;

  static Future<ProductCacheDb> open() async {
    final dir = await getDatabasesPath();
    final path = p.join(dir, 'shop_cache.db');
    final db = await openDatabase(
      path,
      version: 1,
      onCreate: (db, version) async {
        await db.execute('''
CREATE TABLE products (
  id TEXT PRIMARY KEY,
  title TEXT NOT NULL,
  price_cents INTEGER NOT NULL
);
''');
      },
    );
    return ProductCacheDb(db);
  }

  Future<void> upsertProducts(List<Map<String, dynamic>> rows) async {
    final batch = _db.batch();
    for (final r in rows) {
      batch.insert(
        'products',
        r,
        conflictAlgorithm: ConflictAlgorithm.replace,
      );
    }
    await batch.commit(noResult: true);
  }

  Future<List<Map<String, dynamic>>> allProducts() {
    return _db.query('products');
  }
}
```

## Key-value storage: `shared_preferences`

For **small flags** (theme mode, last-sync timestamp string, onboarding complete), a relational DB is often unnecessary. The [`shared_preferences`](https://pub.dev/packages/shared_preferences) plugin stores a few primitive keys on device.

**When to choose what**

- **SharedPreferences** — booleans, ints, strings, string lists; tiny footprint; no queries.
- **SQLite (`sqflite` / Drift)** — relational data, many rows, joins, migrations.

Never put **secrets** (tokens, passwords) in SharedPreferences without encryption—use platform keychains or a vetted secrets package for real apps.

## Common mistakes

- Doing DB I/O on the UI isolate wrongly—`sqflite` calls are async but still can block if batches huge—chunk work.
- Forgetting migrations when bumping **`version`** (use `onUpgrade`).

## Exercises

### Easy

1. Add `DELETE FROM products` before bulk re-import (simple sync strategy).

### Medium

1. Add `last_fetched_at` column storing milliseconds since epoch.

### Stretch

1. Read [Drift](https://pub.dev/packages/drift) intro and list one advantage over raw SQL strings.

2. Save one string (e.g. `last_sync_iso`) with **shared_preferences** after a fake sync and read it on the next launch.

## Further reading

- [sqflite](https://pub.dev/packages/sqflite)
- [Persist data with SQLite](https://docs.flutter.dev/cookbook/persistence/sqlite)
- [Store key-value data on disk](https://docs.flutter.dev/cookbook/persistence/key-value)
