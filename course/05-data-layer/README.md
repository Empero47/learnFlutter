# Data layer: JSON, HTTP, local storage

This part connects UI/state to the outside world using one continuous example: a **product catalog** backed by HTTP and cached locally.

## Lesson order

| # | Lesson |
|---|--------|
| 1 | [01-json-and-models.md](01-json-and-models.md) |
| 2 | [02-http-rest-calls.md](02-http-rest-calls.md) |
| 3 | [03-sqflite-cache.md](03-sqflite-cache.md) (includes **shared_preferences** overview) |
| 4 | [04-offline-first-overview.md](04-offline-first-overview.md) |
| — | [exercises-milestone-data.md](exercises-milestone-data.md) |

Next: [`../06-architecture-ddd/README.md`](../06-architecture-ddd/README.md).

## Dependencies (typical)

```yaml
dependencies:
  http: ^1.2.2
  sqflite: ^2.3.3
  path: ^1.9.0
```

Use current versions from [pub.dev](https://pub.dev).
