---
okf_version: "0.2"
type: Function
title: toggle_theme
description: Toggles the global theme between light and dark modes at runtime.
resource: src/theme.rs
tags:
  - "lang:rust"
  - "type:Function"
  - "module:src"
  - "domain:theme.rs"
  - "git:branch:master"
  - "git:repo:slintcn"
timestamp: "2026-07-25T15:15:23Z"
concept_id: src/theme/toggle_theme
language: rust
---

# toggle_theme

Toggles the global theme between light and dark modes at runtime.

## Signature

```rust
pub fn toggle_theme(preview: &Preview)
```

## Visibility

- `pub`

## Docstring

Toggles the global theme between light and dark modes at runtime.

## Source
Lines 6–9 in `src/theme.rs`

## Relationships

| Type | Target |
|------|--------|
| related | [theme](/src/theme.md) |
| called_by | [test_theme_switching_runtime](/tests/effects/test_theme_switching_runtime.md) |
