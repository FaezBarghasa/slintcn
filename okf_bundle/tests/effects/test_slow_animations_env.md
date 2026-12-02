---
okf_version: "0.2"
type: Function
title: test_slow_animations_env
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
concept_id: tests/effects/test_slow_animations_env
language: rust
---

# test_slow_animations_env

[test]

## Signature

```rust
fn test_slow_animations_env()
```

## Decorators

- `test`

## Docstring

[test]

## Source
Lines 60–80 in `tests/effects.rs`

## Relationships

| Type | Target |
|------|--------|
| related | [effects](/tests/effects.md) |
| calls | [init_test_backend](/tests/effects/init_test_backend.md) |
| calls | [apply_slow_animations_if_needed](/src/theme/apply_slow_animations_if_needed.md) |
