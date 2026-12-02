---
okf_version: "0.2"
type: Function
title: set_dark_mode
description: Sets the global dark mode state.
resource: src/theme.rs
tags:
  - "lang:rust"
  - "type:Function"
  - "module:src"
  - "domain:theme.rs"
  - "git:branch:master"
  - "git:repo:slintcn"
timestamp: "2026-07-25T15:15:23Z"
concept_id: src/theme/set_dark_mode
language: rust
---

# set_dark_mode

Sets the global dark mode state.

## Signature

```rust
pub fn set_dark_mode(preview: &Preview, dark: bool)
```

## Visibility

- `pub`

## Docstring

Sets the global dark mode state.

## Source
Lines 12–15 in `src/theme.rs`

## Relationships

| Type | Target |
|------|--------|
| related | [theme](/src/theme.md) |
| called_by | [test_theme_switching_runtime](/tests/effects/test_theme_switching_runtime.md) |
