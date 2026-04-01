# Clean Architecture and pragmatic DDD

You organize code so **business rules** survive framework changes and remain **testable**.

## Lesson order

| # | Lesson |
|---|--------|
| 1 | [01-clean-architecture-layers.md](01-clean-architecture-layers.md) |
| 2 | [02-domain-entities-and-value-objects.md](02-domain-entities-and-value-objects.md) |
| 3 | [03-use-cases-and-repository-interfaces.md](03-use-cases-and-repository-interfaces.md) |
| 4 | [04-data-layer-implements-domain.md](04-data-layer-implements-domain.md) |
| 5 | [05-presentation-and-dependency-rules.md](05-presentation-and-dependency-rules.md) |
| 6 | [06-feature-vs-layer-folders.md](06-feature-vs-layer-folders.md) |
| — | [exercises-milestone-architecture.md](exercises-milestone-architecture.md) |

Next: [`../07-advanced-ui/README.md`](../07-advanced-ui/README.md).

## Dependency rule (preview)

**Domain** knows nothing about Flutter or `http`. **Data** implements domain ports. **Presentation** orchestrates UI and calls use cases.
