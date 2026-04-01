# Capstone rubric

Score each category **0–4** (0 missing, 4 excellent). Total **40** points if all categories used.

## Architecture and domain (12 pts)

| Criterion | 0 | 2 | 4 |
|-----------|---|---|---|
| Layer separation | Mixed concerns everywhere | Mostly separated; leaks in a few files | Clear domain/data/presentation; dependency rule respected |
| Use cases | None / only widgets | Some orchestration; thin or inconsistent | Well-named use cases; bloc/UI call them instead of HTTP directly |
| Repository pattern | Concrete classes only in UI | Partial interfaces | Interfaces in domain; swappable implementations |

## State and UX (8 pts)

| Criterion | 0 | 2 | 4 |
|-----------|---|---|---|
| State mgmt | Stateful spaghetti | Mix ok | Bloc (or Cubit) for complex flow; predictable states |
| Navigation | Broken back stacks | Works on one platform | go_router (or equivalent) coherent; params handled |
| Resilience | Crashes offline | Basic handling | Loading/error/empty states; cache behavior explained in README |

## Data (8 pts)

| Criterion | 0 | 2 | 4 |
|-----------|---|---|---|
| Remote + mapping | Inline JSON in UI | Partial DTOs | DTOs + mappers; entities clean |
| Persistence | None | Only prefs | SQLite (or justified alternative) for cart or cache |

## Quality (8 pts)

| Criterion | 0 | 2 | 4 |
|-----------|---|---|---|
| Tests | None | One layer only | Unit + bloc/widget coverage as per spec |
| Tooling | analyze fails | analyze pass | analyze pass + format discipline; optional CI noted |
| README | Missing | Sparse | Run/test/env vars/auth TODOs documented |

## Polish (4 pts)

| Criterion | 0 | 2 | 4 |
|-----------|---|---|---|
| Visual, motion, a11y / i18n | Rough | Material defaults ok; or one polish axis (Semantics / second locale) started | Thoughtful spacing + motion; screen reader–friendly key flows and/or **gen-l10n** with a second ARB |

## Narrative feedback prompts

Answer briefly:

1. What would you refactor first with one extra week?
2. Where did tests force a better design?
3. What is still “fake” in production terms?
