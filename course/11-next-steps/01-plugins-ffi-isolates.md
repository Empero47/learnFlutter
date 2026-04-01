# Plugins, FFI, and isolates

## Plugins

You already use **pub.dev** packages. **Publishing** your own plugin requires:

- A clear Dart API.
- Per-platform implementations (Android/Kotlin, iOS/Swift, etc.) or FFI.
- CI testing strategy—especially tricky across platforms.

Read: [Developing packages & plugins](https://docs.flutter.dev/packages-and-plugins/developing-packages)

## Dart FFI (Foreign Function Interface)

**FFI** lets Dart call **C** libraries (`.so`, `.dylib`, `.dll`). Useful for mature native SDKs without a Flutter plugin wrapper.

Trade-offs: **memory safety**, **build complexity**, **ABI stability**.

Read: [C interop with FFI](https://dart.dev/guides/libraries/c-interop)

## Isolates

Dart’s default memory model is **single isolate** for UI + much async I/O work routed via event loop. **Cpu-heavy** tasks (big JSON parse, image decode batches) can **jank frames** if done on UI isolate.

**Isolates** run separate memory heaps; communicate via **ports** (`ReceivePort` / `SendPort`).

Read: [Concurrency in Dart](https://dart.dev/language/concurrency)

## Exercise

1. List one **CPU-heavy** task in a hypothetical catalog app where `compute`/`Isolate.run` might help.
2. Skim [`Isolate.run` docs](https://api.dart.dev/stable/dart-isolate/Isolate/run.html) and note when to prefer it over raw isolate spawning.

## Further reading

- [Performance best practices](https://docs.flutter.dev/perf/best-practices)
