# Internationalization (i18n) and `gen-l10n`

## Outcomes

- Enable Flutter’s **codegen** for localized strings (**`gen-l10n`**).
- Know the roles of **ARB** files, **`AppLocalizations`**, and **`MaterialApp`** delegates.
- Plan for **locale** resolution (`localeListResolutionCallback`, user preference, device default).

## Prerequisites

- [02-first-flutter-app/03-material-theme-m3.md](../02-first-flutter-app/03-material-theme-m3.md)
- [03-navigation](../03-navigation/README.md) comfort with `MaterialApp`/`MaterialApp.router`.

## Theory

**Internationalization** separates **user-visible strings** from code so translators can work in **ARB** (JSON-like) files without touching Dart logic.

Flutter’s recommended flow:

1. Add **`flutter:` `generate: true`** and **`l10n.yaml`** (with `arb-dir`, `template-arb-file`, `output-localization-file`).
2. Put `app_en.arb`, `app_es.arb`, … under `lib/l10n/` (path configurable).
3. Run **`flutter gen-l10n`** (or build/run so codegen runs).
4. Use generated **`AppLocalizations.of(context)!`** (or your configured class name) for strings.

**`intl` package** underpins message formatting (plurals, dates). Flutter pulls it in as needed for generated code.

**Accessibility link:** screen readers use **language** metadata; shipping multiple locales improves non-visual UX too.

## `l10n.yaml` sketch

```yaml
arb-dir: lib/l10n
template-arb-file: app_en.arb
output-localization-file: app_localizations.dart
```

**`pubspec.yaml`**

```yaml
flutter:
  generate: true
```

**`lib/l10n/app_en.arb`**

```json
{
  "@@locale": "en",
  "appTitle": "ShopLeaf",
  "@appTitle": {
    "description": "Application title"
  }
}
```

**`MaterialApp` wiring** (names vary slightly by Flutter version—verify against the tutorial output on your machine)

```dart
import 'package:flutter/material.dart';
import 'package:flutter_gen/gen_l10n/app_localizations.dart';

MaterialApp(
  localizationsDelegates: AppLocalizations.localizationsDelegates,
  supportedLocales: AppLocalizations.supportedLocales,
  home: const Home(),
);

// In a child of MaterialApp:
// Text(AppLocalizations.of(context)!.appTitle)
```

Add **`flutter_localizations`** from the Flutter SDK to `pubspec.yaml` as shown in the official **Internationalization** page (SDK version pins them for you).

Exact import paths depend on **`l10n.yaml`** and Flutter version—follow the **official tutorial** for your SDK.

## Common mistakes

- Editing **generated** `app_localizations*.dart` by hand—always change **ARB** and regenerate.
- Forgetting **Material/Cupertino** delegates—date pickers and Material widgets need `GlobalMaterialLocalizations`.
- Hard-coding **`Locale('en')`** only—test at least one **RTL** locale (`ar`) in a smoke test when you ship globally.

## Exercises

### Easy

1. Add a second string `greeting` to **English** ARB and reference it from `Text` via `AppLocalizations`.

### Medium

1. Add **`app_es.arb`** with Spanish translations and switch the device/emulator language to verify.

### Stretch

1. Implement **plural** message with `{count, plural, ...}` in ARB (see Flutter i18n guide) for “N items in cart”.

## Further reading

- [Internationalization](https://docs.flutter.dev/ui/accessibility-and-internationalization/internationalization)
- [intl package](https://pub.dev/packages/intl)
- [Flutter gen-l10n](https://docs.flutter.dev/tools/flutter-tool#localization)
