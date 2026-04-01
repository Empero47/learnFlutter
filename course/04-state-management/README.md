# State management: Provider, then Bloc

**Order matters:** learn **lifting state** and **Provider** first, then **Bloc** for event-driven architecture.

## Lesson order

| # | Lesson |
|---|--------|
| 1 | [01-ephemeral-lifting-provider-intro.md](01-ephemeral-lifting-provider-intro.md) |
| 2 | [02-provider-change-notifier.md](02-provider-change-notifier.md) |
| 3 | [03-bloc-counter-and-events.md](03-bloc-counter-and-events.md) |
| 4 | [04-bloc-async-repository-ui.md](04-bloc-async-repository-ui.md) |
| 5 | [05-riverpod-appendix.md](05-riverpod-appendix.md) (optional) |
| — | [exercises-milestone-state.md](exercises-milestone-state.md) |

Next: [`../05-data-layer/README.md`](../05-data-layer/README.md).

## Dependencies

```yaml
dependencies:
  provider: ^6.1.2
  flutter_bloc: ^8.1.6
  equatable: ^2.0.7  # optional but common for value equality in states
```

(Versions: bump to current compatible set on pub.dev.)
