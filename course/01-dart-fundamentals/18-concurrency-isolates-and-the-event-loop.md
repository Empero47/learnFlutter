# Concurrency: event loop, isolates, and `Isolate.run`

## Outcomes

- Explain the **single main isolate** and **microtask** / **event** queues at a high level.
- Run CPU-heavy work on a **background isolate** with **`Isolate.run`** (Dart 2.19+).
- Know when **`async`/`await`** is enough versus when isolates help.

## Prerequisites

- [07-async-and-streams.md](07-async-and-streams.md)

## Theory

Dart threads are **isolates**: **no shared mutable memory** (except **`SendPort`/`ReceivePort`** message passing). By default your Flutter app runs UI + much logic on the **main isolate**’s **event loop**.

**`async`/`await`** yields to the loop—it does **not** move work to another CPU core. Long pure-CPU tasks (huge JSON decode, image encode) can **jank frames**; **`Isolate.run`** runs a closure on a worker isolate and returns the result.

**`compute` function** (`flutter/foundation`) wraps isolate messaging for Flutter (legacy convenience); **`Isolate.run`** is the modern Dart-core primitive.

## Code

**Version note:** Dart 3.x. **`Isolate.run`** requires **`dart:isolate`** import.

```dart
import 'dart:async';
import 'dart:convert';
import 'dart:isolate';

/// Heavy work: decode [size] times (artificial).
List<int> decodeMany(int size) {
  final s = List.generate(size, (i) => '{"n":$i}').join();
  final v = jsonDecode('[$s]') as List<dynamic>;
  return v.map((e) => (e as Map)['n'] as int).toList();
}

Future<List<int>> decodeOffMain(int size) {
  return Isolate.run(() => decodeMany(size));
}

Future<void> main() async {
  final r = await decodeOffMain(5000);
  print(r.last);
}
```

## Common mistakes

- Passing **closures** that capture **non-sendable** state—arguments to isolates must be **sendable** (see docs).

## Exercises

### Easy

1. Measure wall time of `decodeMany(20000)` on main vs `Isolate.run` with `Stopwatch` in a CLI app.

### Medium

1. Read **sendability** rules and list three types you must not pass to another isolate naively.

### Stretch

1. Skim **`Isolate.spawn`** and **`TransferableTypedData`** for large binary buffers.

## Further reading

- [Concurrency in Dart](https://dart.dev/language/concurrency)
- [Isolate.run](https://api.dart.dev/stable/dart-isolate/Isolate/run.html)
