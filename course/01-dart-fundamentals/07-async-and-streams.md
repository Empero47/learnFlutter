# Async: Future and Stream

## Outcomes

- Explain what a `Future` represents.
- Write `async` functions and use `await`.
- Recognize `Stream` as a sequence over time (Bloc builds on this idea).

## Prerequisites

- [06-classes-and-oop.md](06-classes-and-oop.md)

## Theory

**Synchronous** code runs line by line; the call stack blocks until each step finishes.

**`Future<T>`** — a value of type `T` (or error) **available later**. Network responses, file reads, and timers return futures.

**`async` / `await`:** `async` marks a function that may suspend at `await` boundaries without blocking the whole system isolate (simplified: other Dart work can run between awaits in the event loop).

**`Stream<T>`** — multiple events over time. UI taps, websocket messages, and Bloc state updates often ride on streams conceptually.

## Code

**Version note:** Dart 3.x.

```dart
Future<String> fetchQuote() async {
  await Future<void>.delayed(const Duration(milliseconds: 200));
  return 'Build apps, not drama.';
}

Future<void> main() async {
  final quote = await fetchQuote();
  print(quote);
}
```

**Sequential vs parallel:**

```dart
Future<int> slow(int n) async {
  await Future<void>.delayed(Duration(milliseconds: 100));
  return n * 2;
}

Future<void> main() async {
  final a = await slow(1);
  final b = await slow(2); // waits after first completes
  print('$a $b');

  final results = await Future.wait([slow(1), slow(2)]); // parallel
  print(results);
}
```

## Common mistakes

- Calling an `async` function and **forgetting** `await`, then wondering why values are “not there” (you got a `Future` instead).
- Swallowing errors—use `try/catch` or `.catchError` and surface failures.

## Exercises

### Easy

1. Write `Future<int> tripleAfterDelay(int x)` that waits 300ms then returns `x * 3`.

### Medium

1. Write a function that fetches three “user names” with simulated delays using `Future.wait`, then prints them sorted.

### Stretch

1. Read [Asynchronous programming](https://dart.dev/codelabs/async-await) codelab and implement a tiny CLI that prints a countdown using `Stream.periodic`.

## Further reading

- [Asynchronous programming](https://dart.dev/language/async)
- [Futures and error handling](https://dart.dev/guides/libraries/library-tour#dartasync---asynchronous-programming)
