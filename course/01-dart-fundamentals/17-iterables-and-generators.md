# Iterables, `sync*`, `async*`, and `yield`

## Outcomes

- Implement **custom iterables** with **`Iterator`** or generator functions.
- Use **`sync*`** / **`yield`** for lazy sequences.
- Use **`async*`** / **`Stream`** generators for async sequences (bridge to **`await for`**).

## Prerequisites

- [04-collections-and-control-flow.md](04-collections-and-control-flow.md)
- [07-async-and-streams.md](07-async-and-streams.md)

## Theory

**`Iterable<E>`** describes **synchronous** lazy sequences (`.map`, `.where`, `.take`).

**`sync*`** functions return **`Iterable`** built from **`yield`** / **`yield*`** without manually writing an `Iterator` class—great for **parsed lines**, **dfs** walks, etc.

**`async*`** returns **`Stream`**; **`yield`** emits events; **`yield*`** forwards another stream.

Bloc and many Flutter plugins use streams; recognising **`async*`** helps you read operator implementations.

## Code

**Version note:** Dart 3.x.

```dart
Iterable<int> naturals(int n) sync* {
  var k = 0;
  while (k < n) {
    yield k++;
  }
}

Iterable<int> chainSkip(Iterable<int> a, Iterable<int> b) sync* {
  yield* a;
  yield -1; // sentinel
  yield* b;
}

Stream<int> ticks(int count) async* {
  for (var i = 0; i < count; i++) {
    await Future<void>.delayed(const Duration(milliseconds: 50));
    yield i;
  }
}

Future<void> main() async {
  print(naturals(5).toList());
  await for (final t in ticks(3)) {
    print(t);
  }
}
```

## Common mistakes

- Mixing **`async*`** with bare **`return value;`**—use **`yield`** or change to **`async` + `StreamController`** pattern.
- Infinite **`sync*`** without `.take()`—easy **hang** in eager `.toList()`.

## Exercises

### Easy

1. Write `Iterable<int> evenUpTo(int max)` with **`sync*`** and `yield`.

### Medium

1. Implement `Stream<String> linesFromFile(String path)` using `dart:io` `openRead` + `utf8.decoder` + `LineSplitter` (console project only).

### Stretch

1. Read [Dart streams tutorial](https://dart.dev/tutorials/language/streams) and compare **`Stream.periodic`** to your **`ticks`**.

## Further reading

- [Generators](https://dart.dev/language/functions#generators)
- [Iterable](https://api.dart.dev/stable/dart-core/Iterable-class.html)
