# HTTP clients and REST calls

## Outcomes

- Perform `GET`/`POST` with package **`http`**.
- Handle **status codes** and **exceptions** meaningfully for UI states.
- Sketch **timeouts** and **cancellation** concepts.

## Prerequisites

- JSON models lesson; async/await.

## Theory

**`http` package** provides `Client` for connection pooling. For production apps some teams prefer **`dio`** (interceptors, cancel tokens). This course uses `http` to stay small.

**Errors** can be:

- Transport failure (no network).
- HTTP 4xx/5xx.
- Malformed JSON.

Map these to **typed failures** your Bloc or repository can emit.

## Code

**Version note:** `http` 1.x.

```dart
import 'dart:convert';

import 'package:http/http.dart' as http;

class ProductApi {
  ProductApi({http.Client? client, required this.baseUri})
      : _client = client ?? http.Client();

  final http.Client _client;
  final Uri baseUri;

  Future<List<Map<String, dynamic>>> fetchProducts() async {
    final url = baseUri.replace(path: '${baseUri.path}/products');
    final response = await _client.get(url).timeout(const Duration(seconds: 8));

    if (response.statusCode != 200) {
      throw HttpException('Bad status ${response.statusCode}');
    }

    final data = jsonDecode(response.body);
    if (data is! List) throw const FormatException('Expected list JSON');
    return data.map((e) => Map<String, dynamic>.from(e as Map)).toList();
  }
}

class HttpException implements Exception {
  HttpException(this.message);
  final String message;
}
```

**Fake API for learners:** use [JSONPlaceholder](https://jsonplaceholder.typicode.com/) or a static JSON file on GitHub raw URL—verify Terms of Use for your teaching context.

## Common mistakes

- Not closing custom `Client` if you own lifecycle—`http.Client()` should be disposed when long-lived objects dispose (advanced).
- Ignoring **charset** and **compression** (rare for beginners).

## Exercises

### Easy

1. Wrap `fetchProducts` in `try/catch` for `SocketException` and rethrow a domain-friendly message.

### Medium

1. Add **`GET /products/:id`** method returning a single map.

### Stretch

1. Read [http.Client](https://pub.dev/documentation/http/latest/http/Client-class.html) and explain why injecting `Client` helps tests.

## Further reading

- [http package](https://pub.dev/packages/http)
- [Fetch data from internet](https://docs.flutter.dev/cookbook/networking/fetch-data)
