# 107: 代理留空语义订正——自动探测 ≠ 直连 / 免代理

**Status:** done · 2026-12-21 已订正为「留空=自动，不是免代理」并重新打包安装；实测 Jev 仍需本机 Clash（3/3 验收项通过）

## 一、实测（2026-12-21）

- 设置页代理输入框为空（UIA 读到的值只有占位符 `http://127.0.0.1:7897（空=直连）`）。
- 本机 `verge-mihomo` 监听 `127.0.0.1:7897`；重启后的应用进程有 **2 条到 `127.0.0.1:7897` 的 ESTABLISHED TCP 连接**
  ⇒ 代理框留空时，程序已经自动探测并走了本机代理；用户不需要在设置里填地址。
- `curl.exe --noproxy '*' https://api.typesafe.ai/v1/models` ⇒ **HTTP 451**（Cloudflare，CF-RAY 出口 LAX）；
  同请求走 `-x http://127.0.0.1:7897` ⇒ **HTTP 403**（未带 key，但已到 TypeSafe 上游，有 `x-typesafe-request-id`）。
  ⇒ Jev 直连被挡；本机要用 Jev **仍需开着 Clash**，程序并不自带隧道/VPN。

## 二、加速到底做了什么（`crates/reason/src/transport.rs`）

1. **境内外分流**：`Provider::needs_acceleration()` 只给 `TypeSafe / OpenRouter / OpenAI / Anthropic`
   开自动加速；国内预设（MiniMax / DeepSeek 等）直连。显式代理则两组都走它。
2. **本机代理自动探测**：显式配置优先；未配置时先读 `CHATSERVANT_PROXY / HTTPS_PROXY / HTTP_PROXY / ALL_PROXY`，
   再探测 `127.0.0.1` 的 `7897 / 7890 / 10809 / 10808`（25ms 超时，结果缓存 10s）。
3. **DoH 回退**：没有代理时，Jev 专用 reqwest client 用 `https://223.5.5.5/resolve` 解析并 pin IPv4；
   它只解决 DNS 污染，不能绕过 HTTP 451 的地区拦截。
4. **连接复用**：Jev client 按 `(代理, host)` 缓存，复用连接池/TLS 会话；传输失败会清缓存重建重试一次。
   （默认思考等级最低/关闭是延迟优化，另计。）

## 三、改动

- `ui/src/lib/PanelSettings.svelte`：占位符「空=直连」→「留空=自动」；清空后的反馈改为
  「已清空，恢复自动：境外模型探测本机代理，国内模型直连。」；表单下方常驻一行
  「留空 = 自动，不是免代理：境外模型先探测本机已开的代理，国内模型直连。」
- 注释同步记下这次实测与语义，避免以后又把留空写回直连。

## 四、验收

- [x] 设置页实测（新装 PID 27852）：占位符「留空=自动」、常驻说明出现；代理框为空；旧「空=直连/现在直连」不再出现。
- [x] `pnpm check` 0 errors/0 warnings、Prettier 修正排版、autofixer 14 files clean、`pnpm build` 通过；完整门禁 `GATE: ALL GREEN`（`target/probe/gate-107.log`）。
- [x] 重新打包 `pnpm tauri build` exit=0，运行中 `/S` 覆盖安装 exit=0 后重启（PID 27852）；应用正常出候选，并有 2 条到 `127.0.0.1:7897` 的 ESTABLISHED 连接。