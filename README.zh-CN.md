# loom-ui

[English](README.md) | 简体中文

纯 Lin 零依赖响应式 Web UI 组件库，内置 **Lin Cyan Editorial** 亮/暗双主题 Token、零信任防 XSS 无头 SSR 渲染引擎以及运维大盘重型组件。要求 Lin `>=0.22.0`，零 FFI，无缝编译运行于原生（`x86_64` / `aarch64`）、`wasm32-wasi` 与 `js-none`。

## 安装

```toml
[dependencies]
"lin-community/loom-ui" = "0.1.2"
```

## 核心能力

- **双主题 Token 与 CSS 生成器（`src/theme.lin`）**：
  - `ThemeMode`（`Light` / `Dark`）、`DefaultThemeTokens`、`GenerateThemeCss`、`GenerateDualThemeCss`（含 `prefers-color-scheme: dark` 回退）与 `GenerateBaseStylesCss`。
  - `SanitizeCssValue` 过滤 `;`、`{`、`}`、`<`、`>`、`\n`、`\r`，防止 CSS 声明块与 `<style>` 逃逸注入。
- **零信任 `VNode` 与直写式 SSR（`src/vnode.lin`）**：
  - 严格转义 `&`、`<`、`>`、`"`、`'`，结合 `core.simd.U8x16` SIMD 扫描与直接块写入（`EscapeHtml`、`EscapeHtmlInto`、`EscapeHtmlBytesInto`、`RenderIntoBytes`）。
  - **零堆分配**栈缓冲 `IsSafeUrl`：先剥离 ASCII 空白与控制字符，再校验白名单协议（`http`/`https`/`mailto`/`tel` 与安全相对路径），严拒 `javascript:`、`vbscript:`、`data:`、`blob:`、`file:`、协议相对 `//host` 及反斜杠变体（`\\host`、`/\host`、`\/host`）。
  - 标签名限定 `[a-z0-9-]`、无条件剥离 `on*` 内联事件属性、零分配过滤 `<=256` 字节危险内联 `style` 并强制 `MAX_RENDER_DEPTH = 128`。
- **基础组件与表单校验（`src/components.lin`）**：
  - `Button`（变体/尺寸/加载/禁用/安全链接按钮）、`Badge`、`Tag`、`Input`、`Select`、`FormField` + `ValidateField` / `ValidateForm`、`Tabs`、`Drawer`、`Modal`、`Toast`、`MetricCard`。
- **数据与运维大盘组件（`src/data_widgets.lin`）**：
  - `DataTable`（直写 `StringBuilder`、稳定排序、安全夹紧分页、空态、严格转义）。
  - `TreeView`（嵌套展开/选中 ARIA 状态、硬深度上限 `HARD_TREE_MAX_DEPTH = 64` 防炸弹）。
  - `TerminalView`（严格转义的等宽终端面板，适用于 WebSSH，支持 `maxLines` 截断）。
  - `AppShell`（响应式侧边栏/顶栏/面包屑/主题切换布局，内置 fail-closed RBAC `FilterNavByRoles`）。

## 基准测试

实测环境：`aarch64-macos`、**Lin `0.22.0-rc.1`**、`lin bench --opt speed --samples 5 --time 200ms`（保留全部 XSS/URL/style/深度校验）：

| 基准项 | `0.1.1` 基线 | `0.1.2` 优化后 | 加速比 | 吞吐率 | B/op（`0.1.1` -> `0.1.2`） | allocs/op |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| `BenchRenderDataTable100Rows` | `68.5 us` | **`36.4 us`** | **1.88×** | - | `74.2 KB` -> **`35.6 KB`**（-52%） | `7` -> **`6`** |
| `BenchRenderTreeView200Nodes` | `51.7 us` | **`30.1 us`** | **1.72×** | - | `94.0 KB` -> **`47.2 KB`**（-50%） | `6` -> **`2`** |
| `BenchRenderAppShellDashboard` | `11.0 us` | **`7.6 us`** | **1.45×** | - | `7.2 KB` -> **`4.0 KB`**（-44%） | `6` -> **`2`** |
| `BenchEscapeHtml4KB`（密集 XSS） | `12.3 us` | **`6.7 us`** | **1.84×** | **`585.9 MB/s`** | `8.0 KB` -> **`5.5 KB`**（-31%） | `1` -> **`1`** |
| `BenchEscapeHtmlBytesInto4KB` | — | **`6.0 us`** | **2.05×** | **`651.7 MB/s`** | **`0 B`** | **`0`** |
| `BenchEscapeHtmlClean4KB`（纯文本） | — | **`297.6 ns`** | — | **`12.61 GB/s`** | **`0 B`** | **`0`** |

## 许可证

采用 Apache License 2.0 许可协议，详见 [LICENSE](LICENSE)。
