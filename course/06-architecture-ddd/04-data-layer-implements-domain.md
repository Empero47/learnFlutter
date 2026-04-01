# Data layer: DTOs, mappers, and repository implementation

## Outcomes

- Implement `ProductRepository` using `http` + JSON DTOs.
- Map DTOs ↔ domain **entities** in one place (`ProductMapper`).
- Keep **exceptions** at the data boundary; convert if needed.

## Prerequisites

- Use cases lesson; HTTP lesson.

## Theory

**Implementation class** lives in `data/repositories/`. It coordinates:

- Remote data source (`ProductRemoteDataSource`).
- Local cache (`ProductLocalDataSource`) optional.

The **mapper** converts `ProductDto` → `Product` entity so domain never sees `Map<String,dynamic>`.

## Code

**Version note:** Dart 3.x. Snippet omits some imports for brevity—students wire `dart:convert` and `http`.

```dart
// data/models/product_dto.dart
class ProductDto {
  const ProductDto({required this.id, required this.name, required this.price});

  final String id;
  final String name;
  final double price;

  factory ProductDto.fromJson(Map<String, dynamic> json) {
    return ProductDto(
      id: json['id'] as String,
      name: json['name'] as String,
      price: (json['price'] as num).toDouble(),
    );
  }
}

// data/mappers/product_mapper.dart
import '../../domain/entities/product.dart';
import '../models/product_dto.dart';

extension ProductDtoX on ProductDto {
  Product toDomain() => Product(id: id, name: name, price: price);
}

// data/repositories/product_repository_impl.dart
import 'dart:convert';

import 'package:http/http.dart' as http;

import '../../domain/entities/product.dart';
import '../../domain/repositories/product_repository.dart';
import '../mappers/product_mapper.dart';
import '../models/product_dto.dart';

class ProductRepositoryImpl implements ProductRepository {
  ProductRepositoryImpl({required this.client, required this.apiUrl});

  final http.Client client;
  final Uri apiUrl;

  @override
  Future<List<Product>> fetchProducts() async {
    final response = await client.get(apiUrl);
    if (response.statusCode != 200) {
      throw Exception('Failed to load products (${response.statusCode})');
    }
    final list = json.decode(response.body) as List<dynamic>;
    return list
        .map((e) => ProductDto.fromJson(Map<String, dynamic>.from(e as Map)).toDomain())
        .toList();
  }
}
```

## Common mistakes

- Returning DTOs from repository implementation—defeats entity encapsulation.

## Exercises

### Easy

1. Add logging of URL and status in debug mode only (`assert`-guarded or `kDebugMode` in Flutter file—note: repository pure Dart can accept a `Logger` abstraction).

### Medium

1. Inject `ProductLocalDataSource` and implement **cache** path from data layer milestone.

### Stretch

1. Write a **fake** `ProductRepository` in `test/support/` returning fixed entities for tests.

## Further reading

- [App architecture guide](https://docs.flutter.dev/app-architecture/guide)
