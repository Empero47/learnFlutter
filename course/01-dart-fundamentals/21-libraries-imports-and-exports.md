# Libraries: `import`, `export`, `part`, and visibility

## Outcomes

- Structure **`lib/`** files as **libraries** (implicitly one per file).
- Control visibility with **`_` prefix** (library-private).
- Use **`import ... show/hide`** and **`export`** to shape your package API.
- Know when **`part` / `part of`** appear (generated code, rare hand-written bundles).

## Prerequisites

- [08-errors-and-packages.md](08-errors-and-packages.md)

## Theory

Each Dart file is a **library**. **`import`** brings another library’s public declarations into scope.

**Privacy:** top-level names starting with **`_`** are visible **only inside the defining library** (same file, or same `part` bundle).

**`export 'foo.dart'`** re-exports another library—common in **`package:mypkg/mypkg.dart`** barrel files so consumers get one import.

**`library`** / **`library name`** directives are optional in modern Dart; use **`library`** comments for docgen if needed.

**`part`:** splits implementation across files while keeping **one** library scope—typical with **`*.g.dart`** from code generation.

## Code

**`lib/src/crypto.dart`**

```dart
String _salt(String input) => '${input}_salt';

String sign(String token) => _salt(token).hashCode.toString();
```

**`lib/shop_core.dart`**

```dart
export 'src/models/product.dart';
export 'src/crypto.dart' show sign;
```

**Consumer**

```dart
import 'package:shop_core/shop_core.dart';

void main() {
  print(sign('tok'));
}
```

## Common mistakes

- Importing **`lib/src/...`** from **other packages**—`src` is a **convention** for private implementation; export only through **`lib/shop_core.dart`**.

## Exercises

### Easy

1. Create two files in a console package; call a **private** `_helper` from the same library and watch errors when you move it to another file without `part`.

### Medium

1. Build a **`api.dart`** barrel that **exports** three feature libraries with **`show`** filtering.

### Stretch

1. Read [Libraries and imports](https://dart.dev/language/libraries) and explain **deferred imports** in one paragraph (when used for web perf).

## Further reading

- [Libraries and imports](https://dart.dev/language/libraries)
- [Effective Dart — usage](https://dart.dev/effective-dart/usage)
