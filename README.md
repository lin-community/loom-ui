# loom-ui

English | [简体中文](README.zh-CN.md)

Pure-Lin zero-dependency responsive Web UI component library with **Lin Cyan Editorial** light/dark dual theme tokens, zero-trust XSS-hardened headless SSR rendering, and heavyweight ops dashboard widgets. Requires Lin `>=0.22.0`; compiles cleanly on native (`x86_64` / `aarch64`), `wasm32-wasi`, and `js-none`.

## Installation

```toml
[dependencies]
"lin-community/loom-ui" = "0.1.2"
```

## Features

- **Dual Theme Tokens (`src/theme.lin`)**:
  - `ThemeMode` (`Light` / `Dark`), `DefaultThemeTokens`, `GenerateThemeCss`, `GenerateDualThemeCss` (with `prefers-color-scheme: dark` fallback), `GenerateBaseStylesCss`.
  - `SanitizeCssValue` strips `;`, `{`, `}`, `<`, `>`, `\n`, `\r` to prevent CSS block / `<style>` breakout injections.
- **Zero-Trust Declarative `VNode` & Direct SSR (`src/vnode.lin`)**:
  - Strictly escapes `&`, `<`, `>`, `"`, `'` with SIMD `core.simd.U8x16` scanning & direct chunk writes (`EscapeHtml`, `EscapeHtmlInto`, `EscapeHtmlBytesInto`, `RenderIntoBytes`).
  - Zero-allocation stack-buffer `IsSafeUrl` strips ASCII whitespace/control characters before checking scheme allow-list (`http`, `https`, `mailto`, `tel`, safe relative paths), blocking `javascript:`, `vbscript:`, `data:`, `blob:`, `file:`, protocol-relative `//host`, and backslash protocol-relative variants (`\\host`, `/\host`, `\/host`).
  - Restricts tag names to `[a-z0-9-]`, strips inline `on*` event handler attributes, sanitizes inline `style` attributes (zero-alloc for `<=256` bytes), and enforces `MAX_RENDER_DEPTH = 128`.
- **Core Components & Form Validation (`src/components.lin`)**:
  - `Button` (variant, size, loading, disabled, safe link-button), `Badge`, `Tag`, `Input`, `Select`, `FormField` + `ValidateField` / `ValidateForm`, `Tabs`, `Drawer`, `Modal`, `Toast`, `MetricCard`.
- **Data & Ops Widgets (`src/data_widgets.lin`)**:
  - `DataTable` (direct `StringBuilder` rendering, deterministic stable sorting, clamped pagination, empty state, strict cell escaping).
  - `TreeView` (nested nodes, expanded/selected ARIA state, hard max depth cap `HARD_TREE_MAX_DEPTH = 64`).
  - `TerminalView` (strictly HTML-escaped monospace WebSSH panel with bounded `maxLines`).
  - `AppShell` (responsive sidebar/topbar/breadcrumbs/theme-toggle layout with fail-closed RBAC `FilterNavByRoles`).

## Benchmarks

Measured with `lin bench --opt speed --samples 5 --time 200ms` on `aarch64-macos` (**Lin `0.22.0-rc.1`**, all XSS/URL/style/depth checks active):

| Benchmark | `0.1.1` Baseline | `0.1.2` Optimized | Speedup | Throughput | B/op (`0.1.1` -> `0.1.2`) | allocs/op |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| `BenchRenderDataTable100Rows` | `68.5 us` | **`36.4 us`** | **1.88×** | - | `74.2 KB` -> **`35.6 KB`** (-52%) | `7` -> **`6`** |
| `BenchRenderTreeView200Nodes` | `51.7 us` | **`30.1 us`** | **1.72×** | - | `94.0 KB` -> **`47.2 KB`** (-50%) | `6` -> **`2`** |
| `BenchRenderAppShellDashboard` | `11.0 us` | **`7.6 us`** | **1.45×** | - | `7.2 KB` -> **`4.0 KB`** (-44%) | `6` -> **`2`** |
| `BenchEscapeHtml4KB` (dense XSS) | `12.3 us` | **`6.7 us`** | **1.84×** | **`585.9 MB/s`** | `8.0 KB` -> **`5.5 KB`** (-31%) | `1` -> **`1`** |
| `BenchEscapeHtmlBytesInto4KB` | — | **`6.0 us`** | **2.05×** | **`651.7 MB/s`** | **`0 B`** | **`0`** |
| `BenchEscapeHtmlClean4KB` (clean text) | — | **`297.6 ns`** | — | **`12.61 GB/s`** | **`0 B`** | **`0`** |

## License

Licensed under the Apache License, Version 2.0. See [LICENSE](LICENSE).
