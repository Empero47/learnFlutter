# Milestone: Multi-screen shop shell

## Context

Extend your catalog project with **`go_router`**.

## Requirements

1. Routes: `/` catalog, `/product/:id` detail, `/cart` cart (placeholder ok).
2. Catalog navigates to detail with **path param**.
3. App bar on detail has **back** that works on Android/Web (use default `AppBar` with implied leading).
4. **Bottom navigation** OR **NavigationBar** on mobile linking `/`, `/cart` using `ShellRoute` or a small manual wrapper.

## Rubric

- [ ] Deep link: typing `/product/123` on web (if you run web) shows detail (within reason).
- [ ] No duplicate `MaterialApp`.
- [ ] Analyze clean.

## Tier B — Medium

Pass product **title** via `extra` (`state.extra`) instead of re-fetching on detail page (document a TODO for real apps).

## Tier C — Stretch

Add a **guard** redirect: `/cart` redirects to `/` if “not logged in” bool hard-coded `false`—preview of auth routing.

## Further reading

- [URL strategies for web](https://docs.flutter.dev/ui/navigation/url-strategies)
