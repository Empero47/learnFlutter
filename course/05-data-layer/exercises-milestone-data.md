# Milestone: Repository that combines API + cache

## Context

Implement **`ProductRepositoryImpl`** (name can vary) that:

1. Tries network **GET** products.
2. On success: parse to DTOs, **upsert** into `sqflite`.
3. On failure: return **cached** products if any; otherwise rethrow or return failure type your Bloc uses.

## Requirements

1. No JSON parsing inside the Bloc—only in repository or dedicated `ProductDto.fromJson`.
2. Unit-testable: accept **`http.Client`** mock or use `Client` subclass (advanced) — at minimum, design the constructor for injection.

## Rubric

- [ ] First cold start with airplane mode shows graceful UI state (empty or cached).
- [ ] Second launch offline shows cached list.

## Tier B — Medium

Add **timestamp** metadata; show `SnackBar` “Showing cached data from …” when served from DB after failure.

## Tier C — Stretch

Replace fake URL with a small **Express / Dart shelf** local mock server you run during dev (optional; document steps in YOUR personal notes—not required in this repo).

## Further reading

- [Testing package http](https://pub.dev/documentation/http/latest/testing/testing-library.html)
