# 105: DeepSeek 官方 API 预设同步（2026-12-21 文档）

**Status:** done · 2026-12-21 预设模型名与端点对齐官方文档；本机未配官方 Key，未真调（3/3 验收项通过）

## 一、事实（2026-12-21 读取官方文档）

- 官方 [Models & Pricing](https://api-docs.deepseek.com/quick_start/pricing)：现役模型
  **`deepseek-flash`**（服务 DeepSeek-V4.1-Flash-1214）与 **`deepseek-v4-pro`**；
  OpenAI 格式 Base URL `https://api.deepseek.com`，Anthropic 格式 `https://api.deepseek.com/anthropic`。
- 旧名 `deepseek-chat` / `deepseek-reasoner` 已于 2026-07-24 退役；`deepseek-v4-flash` 为旧别名。
- 本机状态：项目原先已有 `Provider::DeepSeek` 预设（设置页可选），但模型清单是旧的
  `["deepseek-chat"]`、端点是 `https://api.deepseek.com/v1/`，且**没有配置 DeepSeek 官方 Key**
  （凭据管理器只有 `chat-servant/llm/minimax` 与 `chat-servant/decision/typesafe`，环境变量 `DEEPSEEK_API_KEY` 未设）。

## 二、改动

- `crates/reason/src/transport.rs`：
  - `Provider::DeepSeek.preset_base_url()`：`https://api.deepseek.com/v1/` → **`https://api.deepseek.com/`**（对齐官方 OpenAI 格式文档）；
  - `Provider::DeepSeek.models()`：`["deepseek-chat"]` → **`["deepseek-flash", "deepseek-v4-pro"]`**（默认 `deepseek-flash`）；
  - 更新 Provider 文档与测试期望（`switching_provider_*`、`the_two_groups_*`），新增
    `official_deepseek_preset_matches_the_current_documented_models` 钉死现役/退役模型名与端点。
- 无 Key 探测：`https://api.deepseek.com/chat/completions`、`/v1/chat/completions`、`/anthropic/v1/messages`
  均返回 HTTP 401（路径存在、需鉴权），不是 404。

## 三、验收

- [x] `cargo fmt --all --check` + `cargo clippy --workspace --all-targets -- -D warnings` 通过。
- [x] `cargo test -p chatservant-reason --lib` 全过（含新增 DeepSeek 预设文档测试）。
- [x] 设置页仍列出 `deepseek` 预设；本机未配置官方 Key，因此未做真实调用/端到端；
      如需使用：设置 → 回复模型/决策模型 → 供应商 `deepseek` → 填 DeepSeek 官方 API Key → 模型选 `deepseek-flash`。
