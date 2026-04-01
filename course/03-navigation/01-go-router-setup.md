# go_router setup

## Outcomes

- Replace imperative `Navigator.push` thinking with a **`GoRouter`** configuration.
- Mount `MaterialApp.router` with `routerConfig`.

## Prerequisites

- Flutter UI milestone comfortable with `MaterialApp`.

## Theory

**`go_router`** maps **location strings** (`/`, `/product/42`) to **widgets**. Benefits:

- Centralized table of routes.
- Web-friendly URLs.
- Redirect hooks for auth (later).

You still compose normal Flutter screens; the router chooses which sits in the stack/shell.

## Code

**Version note:** Flutter 3.16+, `go_router` 14.x (adjust to current stable).

**`pubspec.yaml`**

```yaml
dependencies:
  flutter:
    sdk: flutter
  go_router: ^14.6.2
```

**`lib/main.dart` (sketch)**

```dart
import 'package:flutter/material.dart';
import 'package:go_router/go_router.dart';

void main() => runApp(const ShopApp());

final _rootNavigatorKey = GlobalKey<NavigatorState>();

class ShopApp extends StatelessWidget {
  const ShopApp({super.key});

  static final GoRouter _router = GoRouter(
    navigatorKey: _rootNavigatorKey,
    routes: [
      GoRoute(
        path: '/',
        builder: (context, state) => const HomeScreen(),
      ),
      GoRoute(
        path: '/about',
        builder: (context, state) => const AboutScreen(),
      ),
    ],
  );

  @override
  Widget build(BuildContext context) {
    return MaterialApp.router(
      routerConfig: ShopApp._router,
      theme: ThemeData(
        colorScheme: ColorScheme.fromSeed(seedColor: Colors.indigo),
        useMaterial3: true,
      ),
    );
  }
}

class HomeScreen extends StatelessWidget {
  const HomeScreen({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Home')),
      body: Center(
        child: FilledButton(
          onPressed: () => context.push('/about'),
          child: const Text('About'),
        ),
      ),
    );
  }
}

class AboutScreen extends StatelessWidget {
  const AboutScreen({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('About')),
      body: const Center(child: Text('Hello from /about')),
    );
  }
}
```

## Common mistakes

- Keeping **`MaterialApp`** instead of **`MaterialApp.router`** while using `GoRouter`.
- Duplicating `GoRouter` instances—usually **`static final`** or a top-level variable / provider of one router.

## Exercises

### Easy

1. Add a third route `/cart` with a placeholder screen.

### Medium

1. Replace `push` with **`go`** for `/about` and observe back-stack differences on Android.

### Stretch

1. Read [Navigation overview](https://docs.flutter.dev/ui/navigation) and summarize `go` vs `push` in 3 bullet points.

## Further reading

- [go_router package](https://pub.dev/packages/go_router)
- [Redirection](https://pub.dev/documentation/go_router/latest/topics/Redirection-topic.html)
