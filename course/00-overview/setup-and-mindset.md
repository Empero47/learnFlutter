# Setup, tooling, and mindset

## Outcomes

- Install Flutter and verify the toolchain with `flutter doctor`.
- Understand emulator vs physical device vs web/desktop targets.
- Know how to follow this course: documentation here, code on your machine.
- Open DevTools once and know it exists for later debugging.

## Prerequisites

- None for programming; you need administrator access to install software.

## Theory

### What is Flutter?

**Flutter** is a UI toolkit from Google. You write **Dart** code that describes **widgets** (UI elements). Flutter draws pixels using its own engine (Skia / Impeller), not the system’s native widgets—so you get consistent visuals and fast iteration.

### What is Dart?

**Dart** is the language Flutter uses. It is **statically typed** (with inference), **null-safe** by default, and compiles to native code for mobile/desktop and to JavaScript for web. Learning Dart well makes Flutter easier; that is why this course starts with Dart fundamentals.

### Install Flutter

Follow the official guide for your OS:

- [Install Flutter](https://docs.flutter.dev/get-started/install)

After install:

```bash
flutter doctor -v
```

Fix every **red** item you need for your targets (Android SDK, Xcode on macOS for iOS, Chrome for web, etc.). Yellow hints are often optional for beginners.

### Choose an IDE

- **VS Code:** lightweight; install the **Flutter** and **Dart** extensions.
- **Android Studio:** heavier; strong Android emulator integration and Flutter plugin.

Both work. Pick one and learn its **Flutter: Run** / **Dart: Run** commands and the built-in debugger.

### Emulator vs device

- **Android Emulator** / **iOS Simulator:** convenient; no cable. Can be slow on low-RAM machines.
- **Physical device:** real performance and sensors; enable developer mode / USB debugging (Android) or trust computer (iOS).

You can complete Dart-only chapters without any device.

### Optional: Dart CLI only

```bash
dart create -t console my_dart_playground
cd my_dart_playground
dart run
```

Use this for early Dart exercises without Flutter noise.

## Minimal checklist

```text
[ ] flutter --version shows stable channel
[ ] flutter doctor has no blocking reds for your target
[ ] flutter create temp_app && cd temp_app && flutter run works once
[ ] You can find the “Problems” or “Debug Console” in your IDE
```

## Mindset: reading errors

A **stack trace** is not shame—it is a message. Read from **bottom to top** or find the first line that names **your** file (`lib/...`). The compiler is literal: “type X is not a subtype of Y” means you passed the wrong type.

### Use official docs first

Bookmark:

- [Dart language tour](https://dart.dev/language)
- [Flutter widgets intro](https://docs.flutter.dev/ui/widgets-intro)

## DevTools (peek ahead)

When you run a Flutter app, terminal often prints a link to **Flutter DevTools**. You can inspect the widget tree, performance, and logs. You will use it more after the first Flutter modules.

## Common mistakes

- Running `flutter` in the wrong folder (must be inside a Flutter project root).
- Multiple Flutter installs; `which flutter` / `flutter doctor` should point to one coherent SDK.
- Ignoring `flutter pub get` after editing `pubspec.yaml`.

## Exercises

### Easy

1. Run `flutter doctor -v` and write down one yellow item and whether you need it this month.
2. Create `hello_course` with `flutter create` and change the app bar title to your name.

### Medium

1. Break the default counter app on purpose (remove a semicolon). Read the analyzer error; restore the file.
2. Run the same app on two targets (e.g. Chrome and Android emulator) if both are available.

### Stretch

1. Enable Android Studio’s “Flutter performance” or VS Code’s “Dart: Open DevTools” and capture one screenshot of the widget tree for your hello app.

## Further reading

- [Set up an editor](https://docs.flutter.dev/get-started/editor)
- [Test drive](https://docs.flutter.dev/get-started/test-drive)
- [Dart overview](https://dart.dev/overview)
