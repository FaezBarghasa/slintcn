---
okf_version: "0.2"
type: Function
title: create_window_adapter
resource: tests/foundation.rs
tags:
  - "lang:rust"
  - "type:Function"
  - "module:tests"
  - "domain:foundation.rs"
  - "git:branch:master"
  - "git:repo:slintcn"
timestamp: "2026-07-25T15:15:19Z"
concept_id: tests/foundation/create_window_adapter
language: rust
---

# create_window_adapter

## Signature

```rust
impl TestPlatform { fn create_window_adapter(
                &self,
            ) -> Result<std::rc::Rc<dyn slint::platform::WindowAdapter>, slint::PlatformError> }
```

## Source
Lines 13–17 in `tests/foundation.rs`

## Relationships

| Type | Target |
|------|--------|
| related | [foundation](/tests/foundation.md) |
