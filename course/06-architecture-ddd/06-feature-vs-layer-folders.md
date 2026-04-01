# Feature-first vs layer-first folders

## Outcomes

- Compare **`lib/catalog/...`** vs **`lib/domain/...`** top-level splits.
- Pick one default for your team and document it.

## Prerequisites

- Layers lesson.

## Theory

**Layer-first** (this course default):

```text
lib/domain/...
lib/data/...
lib/presentation/...
```

Pros: enforcing dependency rules is visible. Cons: one feature touches distant folders.

**Feature-first:**

```text
lib/features/catalog/
  data/
  domain/
  presentation/
```

Pros: vertical slices co-located. Cons: duplicate names; need discipline to avoid **cross-feature** spaghetti.

**Hybrid:** feature folders for UI + bloc; shared `core/domain` for cross-cutting entities.

## Guidance for learners

Start **layer-first** until uncomfortable; migrate hot features to feature folders when merge conflicts explode.

## Exercises

### Easy

1. List two features in your capstone and sketch both folder styles for them.

### Medium

1. Reorganize a toy project from layer-first to feature-first in git on a branch—observe import path churn.

## Further reading

- [package:strict dependency rules (community)](https://pub.dev/packages/strict) — optional tooling.
