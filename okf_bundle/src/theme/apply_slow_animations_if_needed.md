---
okf_version: "0.2"
type: Function
title: apply_slow_animations_if_needed
description: "Checks the `SLINT_SLOW_ANIMATIONS` environment variable and slows down transition durations by 10x if set to \"1\"."
resource: src/theme.rs
tags:
  - "lang:rust"
  - "type:Function"
  - "module:src"
  - "domain:theme.rs"
  - "git:branch:master"
  - "git:repo:slintcn"
timestamp: "2026-07-25T15:15:23Z"
concept_id: src/theme/apply_slow_animations_if_needed
language: rust
---

# apply_slow_animations_if_needed

Checks the `SLINT_SLOW_ANIMATIONS` environment variable and slows down transition durations by 10x if set to "1".

## Signature

```rust
pub fn apply_slow_animations_if_needed(preview: &Preview)
```

## Visibility

- `pub`

## Docstring

Checks the `SLINT_SLOW_ANIMATIONS` environment variable and slows down transition durations by 10x if set to "1".

## Source
Lines 24–33 in `src/theme.rs`

## Relationships

| Type | Target |
|------|--------|
| related | [theme](/src/theme.md) |
| called_by | [main](/examples/preview/src/main/main.md) |
| called_by | [test_slow_animations_env](/tests/effects/test_slow_animations_env.md) |
