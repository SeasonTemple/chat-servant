# 106: Copy 档回执缩句与回执排版归位

**Status:** done · 2026-12-21 回执缩为「已复制」并改为 14px 仿宋铅笔灰；重新打包安装实机验证（4/4 验收项通过）

## 一、用户反馈

用户贴出真机回执截图「已复制到剪贴板——没有碰微信，自己去粘贴发送」，问：
「这个说明是否过于废话？且字体、颜色都不符合统一设计？」

## 二、判断

- 文案：回执只需交代刚才那下做成了什么。档位名已经是「仅复制」，纸底档位行与票 101/103
  已经把「不碰微信」讲清楚；成功回执再写一遍安全边界 = 把说明当反馈。改成 **「已复制」**。
- 字体/颜色：旧 `.cs-act-note` 是 12px 继承的系统雅黑 + `--cs-ink` 墨色；它既不在
  仿宋状态句族里，也抢了「墨 = 你写下的 / 选中项」的颜色分工，还是面板唯一小于 14px 的字。
  ⇒ 回执是机器对动作的交代，跟状态句同族：**14px 仿宋 400 / `--cs-pencil`（5.73:1）**。
  失败才转红，且由旧 `--cs-pencil-red`（4.28:1）改为更深的 `--cs-live-dim`（5.15:1）过 AA。

## 三、改动

- `crates/core/src/dispatch.rs`：`DeliveryReceipt::Copied.explain()` → `"已复制"`；
  守卫测试改为 `copied_is_terminal_and_says_only_that_it_was_copied`，断言回执恰为「已复制」、
  不出现「可能已经发出去了」，并注释记录旧句为何删。
- `ui/src-tauri/src/commands.rs`：复制失败回执去掉尾巴「（没有碰微信）」；前缀「复制到剪贴板失败：」保留，
  具体原因仍来自 `inject::copy_text` 的脱敏错误串。
- `ui/src/lib/PaperPanel.svelte`：`.cs-act-note` 改 14px 仿宋 400 / 铅笔灰 / 行高 1.5 / 字距 0.01em；
  `.cs-act-note-bad` 改 `--cs-live-dim`。
- 文档：`docs/设计规范.md` §4.3 / §10 3b、`docs/本机验收清单.md`、`CONTEXT.md`、票 101 同步；
  修正旧文里并列提及但源码已不存在的 `.cs-act-warn`。

## 四、验收

- [x] 定向 Rust 测试：core 回执断言、app 源码守卫通过；`cargo fmt --check` / clippy 通过（完整门禁内实测）。
- [x] 前端 `pnpm check` 0 errors 0 warnings、`pnpm lint`、autofixer、`pnpm build` 通过（完整门禁内：14 files AUTOFIXER_ALL_CLEAN）。
- [x] 完整 `scripts/gate.ps1` 输出 `GATE: ALL GREEN`（exit=0；本票 gate 日志 `target/probe/gate-106.log`）。
- [x] 重新打包 NSIS 并安装（`pnpm tauri build` exit=0；静默安装 exit=0；新进程 PID 2876）；
      实机（仅复制档）点击候选后 UIA 读到回执文本只剩「已复制」，旧长句消失；
      剪贴板 23 字符，与所点候选 23 字一致；截图见 `target/probe/copy-receipt-after.png`（仅本机 probe）。