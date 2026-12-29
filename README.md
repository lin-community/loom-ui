# loom-ui

English | [简体中文](README.zh-CN.md)

Pure-Lin zero-dependency responsive Web UI component library with **Lin Cyan Editorial** light/dark dual theme tokens, zero-trust XSS-hardened headless SSR rendering, and heavyweight ops dashboard widgets. Requires Lin `>=0.22.0`; compiles cleanly on native (`x86_64` / `aarch64`), `wasm32-wasi`, and `js-none`.

## Installation

```toml
[dependencies]
"lin-community/loom-ui" = "0.1.0"
```

## Features

- **Dual Theme Tokens (`src/theme.lin`)**:
  - `ThemeMode` (`Light` / `Dark`), `DefaultThemeTokens`, `GenerateThemeCss`, `GenerateDualThemeCss` (with `prefers-color-scheme: dark` fallback), `GenerateBaseStylesCss`.
  - `SanitizeCssValue` strips `;`, `{`, `}`, `<`, `>`, `\n`, `\r` to prevent CSS block / `<style>` breakout injections.
- **Zero-Trust Declarative `VNode` & Direct SSR (`src/vnode.lin`)**:
  - Strictly escapes `&`, `<`, `>`, `"`, `'` with bulk `StringBuilder.AppendSlice` flushes and `> 62` ASCII fast-skip.
  - Zero-allocation stack-buffer `IsSafeUrl` strips ASCII whitespace/control characters before checking scheme allow-list (`http`, `https`, `mailto`, `tel`, safe relative paths), blocking `javascript:`, `vbscript:`, `data:`, `blob:`, `file:`, protocol-relative `//host`, and backslash protocol-relative variants (`\\host`, `/\host`, `\/host`).
  - Restricts tag names to `[a-z0-9-]`, strips inline `on*` event handler attributes, sanitizes inline `style` attributes, and enforces `MAX_RENDER_DEPTH = 128`.
- **Core Components & Form Validation (`src/components.lin`)**:
  - `Button` (variant, size, loading, disabled, safe link-button), `Badge`, `Tag`, `Input`, `Select`, `FormField` + `ValidateField` / `ValidateForm`, `Tabs`, `Drawer`, `Modal`, `Toast`, `MetricCard`.
- **Data & Ops Widgets (`src/data_widgets.lin`)**:
  - `DataTable` (direct `StringBuilder` rendering, deterministic stable sorting, clamped pagination, empty state, strict cell escaping).
  - `TreeView` (nested nodes, expanded/selected ARIA state, hard max depth cap `HARD_TREE_MAX_DEPTH = 64`).
  - `TerminalView` (strictly HTML-escaped monospace WebSSH panel with bounded `maxLines`).
  - `AppShell` (responsive sidebar/topbar/breadcrumbs/theme-toggle layout with fail-closed RBAC `FilterNavByRoles`).

## Benchmarks

Measured with `lin bench --samples 5 .` on `aarch64-macos` (`lin 0.22.0-dev`):

| Benchmark | Baseline (`p3_base`) | Optimized | Speedup | Throughput | B/op | allocs/op |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| `BenchRenderDataTable100Rows` | `109.0 us` | `68.2 us` | **`-37.4%`** | - | `74.2 KB` | `7` |
| `BenchRenderAppShellDashboard` | `21.7 us` | `11.5 us` | **`-47.2%`** | - | `7.2 KB` | `6` (was `14`) |
| `BenchRenderTreeView200Nodes` | `130.0 us` | `43.7 us` | **`-66.4%`** | - | `94.0 KB` | `6` (was `206`) |
| `BenchEscapeHtml4KB` | `54.6 us` | `12.6 us` | **`-76.9%`** | **`308.9 MB/s`** | `8.0 KB` | `1` |

## License

Licensed under the Apache License, Version 2.0. See [LICENSE](LICENSE).
