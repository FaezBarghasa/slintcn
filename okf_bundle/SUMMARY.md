---
description: 'Top-level OKF summary: 759 concepts across 6 domains and 11 modules'
git_branch: master
git_repo: slintcn
okf_version: '0.2'
timestamp: '2026-09-27T20:45:38Z'
title: slintcn — Knowledge Summary
type: Index
---

# slintcn — Knowledge Summary

> OKF v0.2 bundle | 759 concepts | 6 domains | 11 modules

## Stats

| Type | Count |
|------|-------|
| Dependency | 615 |
| Function | 126 |
| Module | 13 |
| Class | 5 |

| Language | Concepts |
|----------|----------|
| manifest | 615 |
| c | 107 |
| rust | 37 |

## Domain Map

Use these links to navigate the bundle or prime an AI agent with focused context.

### [benches](benches/index.md) — 6 concepts

- [benches/layout_bench](benches/layout_bench/index.md) (6 concepts)

### [build.rs](build.rs/index.md) — 2 concepts

- [build](build/index.md) (2 concepts)

### [examples](examples/index.md) — 2 concepts

- [examples/preview/src/main](examples/preview/src/main/index.md) (2 concepts)

### [referrence](referrence/index.md) — 107 concepts

- [referrence/microui/src/microui](referrence/microui/src/microui/index.md) (84 concepts) — Copyright (c) 2024 rxi
- [referrence/microui/demo/renderer](referrence/microui/demo/renderer/index.md) (13 concepts)
- [referrence/microui/demo/main](referrence/microui/demo/main/index.md) (10 concepts)

### [src](src/index.md) — 6 concepts

- [src/theme](src/theme/index.md) (5 concepts)
- [src/lib](src/lib/index.md) (1 concepts)

### [tests](tests/index.md) — 21 concepts

- [tests/effects](tests/effects/index.md) (8 concepts)
- [tests/foundation](tests/foundation/index.md) (7 concepts)
- [tests/interactive](tests/interactive/index.md) (6 concepts)

## Dependencies

> Full list at [`_dependencies/index.md`](/_dependencies/index.md) or `okf lookup --type Dependency`

| Ecosystem | Packages |
|----------|----------|
| cargo | 615 |

## Key Concepts

Highest-value concepts across all domains (Classes and Functions with rich descriptions).

| Concept | Type | Module | Description |
|---------|------|--------|-------------|
| [apply_slow_animations_if_needed](/src/theme/apply_slow_animations_if_needed.md) | Function | `src/theme.rs` | Checks the `SLINT_SLOW_ANIMATIONS` environment variable and … |
| [set_high_fidelity](/src/theme/set_high_fidelity.md) | Function | `src/theme.rs` | Sets whether high-fidelity rendering effects (like shadows a… |
| [mu_pool_init](/referrence/microui/src/microui/mu_pool_init.md) | Function | `referrence/microui/src` | ============================================================… |
| [mu_input_mousemove](/referrence/microui/src/microui/mu_input_mousemove.md) | Function | `referrence/microui/src` | ============================================================… |
| [mu_push_command(mu_Context *ctx, int type, int size)](/referrence/microui/src/microui/mu_push_command_mu_Context__ctx__int_type__int_size.md) | Function | `referrence/microui/src` | ============================================================… |
| [in_hover_root](/referrence/microui/src/microui/in_hover_root.md) | Function | `referrence/microui/src` | ============================================================… |
| [toggle_theme](/src/theme/toggle_theme.md) | Function | `src/theme.rs` | Toggles the global theme between light and dark modes at run… |

## Usage with OpenCode

```bash
# Prime full context
RUN cat ./okf_bundle/SUMMARY.md

# Prime specific domain
RUN cat ./okf_bundle/benches/index.md

# Find a concept
RUN find ./okf_bundle -name '<ConceptName>.md' | xargs cat
```
