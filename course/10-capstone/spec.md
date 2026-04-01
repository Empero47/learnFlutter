# Capstone specification: “ShopLeaf” retail companion

## Product vision

**ShopLeaf** helps a small retailer show a **product catalog**, manage a **shopping cart**, and **submit orders** (mocked backend acceptable). The app must feel coherent on **phone** and tolerate **offline-ish** behavior using cached catalog data.

You may rename the app and branding; keep the **technical** requirements.

## Core user stories

### Catalog

- Browse a paginated or scrollable list of at least **30** products (fake generator ok).
- View product detail: title, price, description, hero image (network or local asset).
- Search by title substring; client-side filter ok.
- Pull-to-refresh triggers repository reload.

### Cart

- Add/remove line items; change quantities with sane lower bound (≥ 0, remove at 0).
- Running **subtotal** visible on cart screen.
- Cart survives **process death** via local persistence (**sqflite** or equivalent).

### Checkout (mocked)

- Collect **shipping** fields with validation (name, address line, city).
- “Place order” calls a **fake** delay then shows confirmation **reference id**; store last order summary locally for history screen.

### Account-shaped flow (lightweight)

- Simple **sign-in** screen: email + password fields; no real auth server required.
- Use a **hard-coded** “success” path and a **Bool** `SessionStore` (Provider/Bloc) gating **checkout** (must be “signed in” to place order). Document this as `TODO: replace with OAuth/JWT`.

## Architecture requirements (must)

- **Clean layering:** `domain` / `data` / `presentation` packages or folders.
- **At least three use cases**, examples:
  - `GetProductCatalog`
  - `AddLineItemToCart` / `UpdateCart` (combine if you prefer)
  - `PlaceOrder`
- **Repository interfaces** in domain with **≥ 2** implementations or swap-able fakes (e.g. `FakeCatalogRepository` + `HttpCatalogRepository`).
- **State management:** Bloc for **at least one** complex flow (catalog load or checkout); Provider or Bloc for the rest.

## Data requirements

- **Remote:** HTTP JSON list for products (public test API, static JSON, or local mock server).
- **Local:** SQLite cache of catalog OR cart (your milestone from Part 5 informs this).
- Map **DTO → entity** in data layer; **no `Map<String,dynamic>` in domain entities.**

## Quality requirements

- **Tests:**  
  - 1+ **unit test** for a core use case.  
  - 1+ **`blocTest`** (or equivalent) for loading/error states.  
  - 1+ **widget test** for a primary screen.
- **`flutter analyze` clean** with recommended lints (see [`05-analysis-options-and-flutter-lints.md`](../08-testing-tooling/05-analysis-options-and-flutter-lints.md)).
- **`README.md`** in your project: how to run, test, and where you’d plug real auth.

## Optional polish (credit in rubric / portfolio)

- **Accessibility:** meaningful **Semantics** / Material widgets on primary flows ([`05-accessibility-and-semantics.md`](../02-first-flutter-app/05-accessibility-and-semantics.md)).
- **i18n:** **gen-l10n** with at least two locales, or a short README note on why deferred ([`04-internationalization-l10n.md`](../09-platform-shipping/04-internationalization-l10n.md)).

## Non-goals (do not require)

- Payments (Stripe, IAP).
- Push notifications.
- Admin web portal.

## Deliverables

1. **Git repository** (your own) with meaningful commits.
2. **Demo video** or **screenshots** in README (optional but strongly recommended for portfolios).
3. Written **reflection** (½–1 page): biggest architecture mistake and what you refactored.

## Milestones suggestion

| Week | Goal |
|------|------|
| 1 | Navigation shell + fake data + Bloc catalog |
| 2 | Repositories + caching + cart persistence |
| 3 | Checkout + session gate + tests + polish |

Adjust to your schedule.
