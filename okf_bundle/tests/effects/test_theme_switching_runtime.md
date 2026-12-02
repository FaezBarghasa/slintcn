---
okf_version: "0.2"
type: Function
title: test_theme_switching_runtime
description: "[test]"
resource: tests/effects.rs
tags:
  - "lang:rust"
  - "type:Function"
  - "module:tests"
  - "domain:effects.rs"
  - "git:branch:master"
  - "git:repo:slintcn"
timestamp: "2026-07-25T15:15:19Z"
concept_id: tests/effects/test_theme_switching_runtime
language: rust
---

# test_theme_switching_runtime

[test]

## Signature

```rust
fn test_theme_switching_runtime()
```

## Decorators

- `test`

## Docstring

[test]

## Source
Lines 28–43 in `tests/effects.rs`

## Relationships

| Type | Target |
|------|--------|
| related | [effects](/tests/effects.md) |
| calls | [init_test_backend](/tests/effects/init_test_backend.md) |
| calls | [toggle_theme](/src/theme/toggle_theme.md) |
| calls | [set_dark_mode](/src/theme/set_dark_mode.md) |
