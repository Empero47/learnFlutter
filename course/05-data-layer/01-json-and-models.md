# JSON and model mapping

## Outcomes

- Parse `Map<String, dynamic>` JSON into **immutable** model classes.
- Separate **DTO** (wire shape) from **domain entity** when architecture modules begin (preview here).
- Optional: mention **`json_serializable`** for larger projects.

## Prerequisites

- Dart classes, null safety, collections.

## Theory

JSON from APIs is untyped maps. You validate and convert to typed Dart.

**Hand-written** mapping (good for learning):

```dart
factory ProductDto.fromJson(Map<String, dynamic> json) {
  return ProductDto(
    id: json['id'] as String,
    title: json['title'] as String,
    priceCents: (json['price_cents'] as num).toInt(),
  );
}
```

**`json_serializable`** generates `fromJson`/`toJson` from annotations—use when models explode in count.

**Mismatches** between API and app needs motivate **DTO → Entity** mappers (clean architecture next part).

## Code

**Version note:** Dart 3.x.

```dart
import 'dart:convert';

class ProductDto {
  const ProductDto({
    required this.id,
    required this.title,
    required this.priceCents,
  });

  final String id;
  final String title;
  final int priceCents;

  factory ProductDto.fromJson(Map<String, dynamic> json) {
    return ProductDto(
      id: json['id'] as String,
      title: json['title'] as String,
      priceCents: (json['price_cents'] as num).toInt(),
    );
  }
}

List<ProductDto> parseProductList(String responseBody) {
  final decoded = jsonDecode(responseBody) as List<dynamic>;
  return decoded
      .map((e) => ProductDto.fromJson(Map<String, dynamic>.from(e as Map)))
      .toList();
}
```

## Common mistakes

- Casting blindly (`as String`) without handling `null`—APIs evolve; validate or use defensive parsing.
- Parsing inside **widgets**—push to services/repositories.

## Exercises

### Easy

1. Add optional `String? imageUrl` to `ProductDto` and handle missing JSON key with `json['image_url'] as String?`.

### Medium

1. Write `String encodeProducts(List<ProductDto> items)` returning JSON string using `toJson` methods you add.

### Stretch

1. Add **dev dependency** `json_serializable`, annotate one model, run `dart run build_runner build`—compare generated vs hand-written.

## Further reading

- [JSON in Dart](https://dart.dev/guides/libraries/library-tour#dartconvert---decoding-and-encoding-json)
- [json_serializable](https://pub.dev/packages/json_serializable)
