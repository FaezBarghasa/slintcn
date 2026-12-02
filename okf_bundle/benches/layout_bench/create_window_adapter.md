---
okf_version: "0.2"
type: Function
title: create_window_adapter
resource: benches/layout_bench.rs
tags:
  - "lang:rust"
  - "type:Function"
  - "module:benches"
  - "domain:layout_bench.rs"
  - "git:branch:master"
  - "git:repo:slintcn"
timestamp: "2026-07-25T15:15:18Z"
concept_id: benches/layout_bench/create_window_adapter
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
Lines 13–17 in `benches/layout_bench.rs`

## Relationships

| Type | Target |
|------|--------|
| related | [layout_bench](/benches/layout_bench.md) |
