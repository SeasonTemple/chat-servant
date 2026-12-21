# 101: 新增最低档「手动档」——只把候选复制到剪贴板，不碰微信

**Status:** done · 2026-12-21 新增 `Copy` 档并设为默认；原因与风险见票 103（5/5 验收项通过）

## 一、需求

用户 2026-12-21 提出：微信上个月发布了禁止自动回复的条例，项目目前最低的 `Manual`（仅填入）
仍会用模拟键鼠把候选填进微信输入框。需要新增一档「手动档」：只提供候选可点击复制，
**不执行填入微信聊天栏这一步**——比原来的「只填入」档再少一步。

## 二、改动

1. `crates/core/src/dispatch.rs`：`Dispatch` 从两档扩为三档，按档位由低到高：
   `Copy`（仅复制到剪贴板，**默认**，会话结束回落）→ `Manual`（仅填入输入框）→
   `Auto`（自动发送，不二次确认）。`DeliveryReceipt` 新增终态 `Copied`；
   `explain()` 为「已复制」（原为「已复制到剪贴板——没有碰微信，自己去粘贴发送」；2026-12-21
   用户反馈过于啰嗦，缩句与回执样式修订见票 106），`replay_safe()` 为假（不重试）。
   守卫测试改名 `the_tier_set_is_exactly_three_and_named`（断言恰好三档与顺序）。
2. `crates/capture/src/inject.rs`：新增 `copy_text(&str)`——只做剪贴板写入 + 回读字节校验，
   不含任何找窗口 / 抢焦点 / 清空输入框 / Ctrl+V / 回车动作。
3. `ui/src-tauri/src/commands.rs`：`dispatch` 最前面处理 `Copy` 档（排在 Auto/Manual 之前），
   只调 `deliver_copy` → `candidate_text` → `inject::copy_text`；不找微信窗口、不 `note_sent`。
   `Copied` 作为新 outcome。`parse_tier` / `tier_id` / `tier_name` / 托盘回落 / `TierCell::default_copy`
   全部以 `Copy` 为最低档与默认值；旧 `Confirm` 与未知字符串继续降级到最低档（现在是 `Copy`）。
   新增源码守卫 `copy_tier_only_copies_and_never_touches_wechat`。
4. 前端：`Tier` 联合类型加 `Copy`；主面板纸底档位行、设置页 `TierSwitch` 都变三项：
   **仅复制（默认）/ 只填入 / 自动发送**；`Copied` 回执在面板上显示（不静默）。
   `Manual` / `Auto` 的说明文字标明会模拟键鼠操作微信、有封号风险。
   TLA+ 规约 `docs/tla/DispatchAndSessionGate.tla` 与可执行 BFS 模型同步三档 + `UserClickCopy`。
5. 文档：`AGENTS.md` 硬约束第 5 条、`CONTEXT.md`、`docs/设计规范.md` §10 3b、
   `README.md` / `README.en.md`、`CONTRIBUTING.md`、`docs/HANDOFF.md`、`docs/本机验收清单.md` 同步。

## 三、验收

- [x] `cargo test -p chatservant-core --lib`：**55 passed**（含三档集合、默认最低档、会话结束回落
      `Copy`、`Copied` 终态与回执只报「已复制」；「不再重复档位说明」的断言见票 106）。
- [x] `cargo test -p chatservant-reason -p chatservant-capture --lib` 通过（含剪贴板往返、MiniMax 列表）。
- [x] `cargo test -p chat-servant-app --bins`：**140 passed**（含新守卫
      `copy_tier_only_copies_and_never_touches_wechat`、`no_non_auto_tier_ever_auto_sends`、
      TLA BFS 模型检验、托盘状态行/默认档测试）。
- [x] 前端 `pnpm check` 0 errors / 0 warnings、`pnpm lint` 通过、`pnpm build` 通过。
- [x] 反向自证思路已由守卫覆盖：Copy 分支若出现 deliver/deliver_send/find_wechat/note_sent 等即红
      （见 `copy_tier_only_copies_and_never_touches_wechat` 的 banned 列表）。

## 四、未做 / 边界

- 未在真机上点击验证剪贴板复制后的微信手工粘贴（本机禁止输入注入）；`copy_text` 的剪贴板
  写入+回读由现有单元测试路径覆盖，真实 UI 点击由 `dispatch` → `deliver_copy` 产品路径接通。
- 未删除 `Manual` / `Auto`：用户只要求新增更低档；两者保留为显式升档，风险见票 103。
