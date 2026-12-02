---
okf_version: "0.2"
type: Function
title: set_high_fidelity
description: Sets whether high-fidelity rendering effects (like shadows and soft gradients) are enabled.
resource: src/theme.rs
tags:
  - "lang:rust"
  - "type:Function"
  - "module:src"
  - "domain:theme.rs"
  - "git:branch:master"
  - "git:repo:slintcn"
timestamp: "2026-07-25T15:15:23Z"
concept_id: src/theme/set_high_fidelity
language: rust
---

# set_high_fidelity

Sets whether high-fidelity rendering effects (like shadows and soft gradients) are enabled.

## Signature

```rust
pub fn set_high_fidelity(preview: &Preview, enabled: bool)
```

## Visibility

- `pub`

## Docstring

Sets whether high-fidelity rendering effects (like shadows and soft gradients) are enabled.

## Source
Lines 18–21 in `src/theme.rs`

## Relationships

| Type | Target |
|------|--------|
| related | [theme](/src/theme.md) |
| called_by | [test_high_fidelity_fallback](/tests/effects/test_high_fidelity_fallback.md) |
