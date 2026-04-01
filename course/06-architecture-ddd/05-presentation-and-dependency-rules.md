# Presentation layer wiring and DI

## Outcomes

- Instantiate **`ProductRepositoryImpl`** once at app start.
- Inject **`GetProducts`** into **`ProductListBloc`** via constructor.
- Keep widgets free of `http.Client`.

## Prerequisites

- Repository implementation lesson; Bloc async lesson.

## Theory

**Composition root** (`main.dart` or `bootstrap.dart`) is where concrete classes meet:

```dart
void main() {
  final client = http.Client();
  final repo = ProductRepositoryImpl(
    client: client,
    apiUrl: Uri.parse('https://api.example.com/products'),
  );
  final getProducts = GetProducts(repo);

  runApp(
    BlocProvider(
      create: (_) => ProductListBloc(getProducts: getProducts)..add(LoadRequested()),
      child: const MyApp(),
    ),
  );
}
```

Alternative: **`get_it`**, **`injectable`**, **`riverpod`** for larger apps.

## Dependency checklist

| Layer        | May import        | Must not import (typical) |
|-------------|-------------------|---------------------------|
| Domain      | `dart:*` only     | Flutter, DTOs, `http`     |
| Data        | Domain, `http`, sqlite | Widgets, Bloc        |
| Presentation| Flutter, domain, state mgmt | DTOs directly     |

Presentation **can** depend on abstractions defined in domain; concrete bindings assembled at root.

## Common mistakes

- Creating **`http.Client()`** per request without disposal strategy.
- Importing **`product_dto.dart`** inside a widget “temporarily.”

## Exercises

### Easy

1. Move API URL to `--dart-define` or `const String.fromEnvironment` and read Flutter docs on compile-time env.

### Medium

1. Provide **two** `ProductRepository` implementations (fake + real) selectable with a `bool kUseFake`.

### Stretch

1. Sketch module boundaries for **`auth`** vs **`catalog`** as mini bounded contexts—separate `domain/auth` folders.

## Further reading

- [Dependency injection](https://docs.flutter.dev/development/data-and-backend/state-mgmt/options#dependency-injection)
