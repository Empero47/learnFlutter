# Milestone: Product catalog screen (UI only)

## Context

Build **one** Flutter screen that lists at least **8** fake products (title + price). No navigation or network yet—pure UI.

## Requirements

1. `MaterialApp` with **Material 3** theme (`useMaterial3: true`, seed color of your choice).
2. `ListView.builder` (or `ListView.separated`) for the list.
3. Each row: product title (`titleMedium`), formatted price (`labelLarge`), subtle subtitle optional (e.g. SKU).
4. Tappable row: on tap, `SnackBar` shows product title.
5. Extract at least one **custom widget** (e.g. `ProductListTile`) in `lib/widgets/product_list_tile.dart`.

## Rubric

- [ ] No overflow on small emulator sizes.
- [ ] No deprecated `textTheme` names from Material 2.
- [ ] `flutter analyze` clean.

## Tier A — Easy

Add a search `TextField` **above** the list that filters client-side (case-insensitive substring).

## Tier B — Medium

Add “favorite” heart icon per row using `IconButton`; keep favorites in `setState` in the page `State`.

## Tier C — Stretch

Animate row press with `InkWell` + splash; ensure `Material` ancestor exists (use `Material` or `ListTile`).

## Tier D — Accessibility

After [`05-accessibility-and-semantics.md`](05-accessibility-and-semantics.md): give each product row a **`Semantics`** `label` (or use `ListTile` / merge semantics so TalkBack reads title + price in one pass). Verify with VoiceOver or TalkBack.

## Further reading

- [ListView](https://docs.flutter.dev/cookbook/lists/long-lists)
- [SnackBar](https://docs.flutter.dev/cookbook/design/snackbars)
