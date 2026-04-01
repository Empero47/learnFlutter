# Clean Architecture layers in Flutter apps

## Outcomes

- Name the **presentation**, **domain**, and **data** layers.
- Explain **dependency direction** toward the domain.
- Map Flutter pieces (widgets, Bloc) to presentation.

## Prerequisites

- Data layer and Bloc lessons.

## Theory

**Presentation:** widgets, navigation, state management (Bloc/Cubit/Provider). Translates user intents to **use case** calls and renders **view models** or **states**.

**Domain:** **entities**, **value objects**, **use cases** (interactors), **repository interfaces** (abstract). Pure Dart—**no** `import 'package:flutter/...'`.

**Data:** REST clients, DTOs, mappers, SQLite, implementations of repository interfaces.

```
Presentation → Domain ← Data
```

Data depends on domain contracts. Presentation depends on domain (and indirectly data via DI wiring at the app edge).

## Project structure (canonical for this course)

```text
lib/
├── data/
│   ├── models/            # DTOs, json-shaped types
│   ├── datasources/       # remote/local raw APIs
│   ├── repositories/      # ProductRepositoryImpl
│   └── mappers/           # dto_to_entity.dart
├── domain/
│   ├── entities/
│   ├── value_objects/    # optional folder
│   ├── repositories/     # abstract ProductRepository
│   └── usecases/
└── presentation/
    ├── screens/
    ├── widgets/
    └── blocs/            # or features/catalog/bloc/
```

Large teams sometimes flip to **feature-first** folders—see [06-feature-vs-layer-folders.md](06-feature-vs-layer-folders.md).

## Common mistakes

- Domain importing **`dart:ui`** or Flutter—breaks purity and tests.
- Putting **use cases** inside widget files—hard to unit test.

## Exercises

### Easy

1. Draw your current pet project folders and label violations of dependency direction.

### Medium

1. Create empty folders in a scratch app matching the tree above; run `flutter analyze` (should be clean).

### Stretch

1. Read Uncle Bob’s Clean Architecture chapter summaries (blog) and compare “entities” vs your Flutter `Product` class naming.

## Further reading

- [Architecture samples — Flutter](https://docs.flutter.dev/app-architecture/case-study/ui-layer)
