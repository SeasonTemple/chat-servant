# 102: MiniMax 订阅（M Plan）已提供 DeepSeek，模型清单同步

**Status:** done · 2026-12-21 用本机订阅 Key 真调并同步（4/4 验收项通过）

## 一、事实（2026-12-21 实测）

- 官方文档：`https://platform.minimaxi.com/docs/m-plan/faq`、`/docs/guides/text-models-matrix`、
  `/docs/faq/models.md`。M Plan 四个档位（Go / Explore / Build / Scale）均支持语言模型
  **M4、M3.1 Flash、DeepSeek V4.1 Flash**；模型矩阵里 DeepSeek 那一行的**模型名是 `DeepSeek-Flash`**。
- 本机 Windows 凭据管理器已有 `chat-servant/llm/minimax` 的订阅 Key（不打印值）。
  用该 Key 真调 `https://api.minimaxi.com/v1/chat/completions`：
  - `DeepSeek-Flash` → **HTTP 200**（回复思考在独立字段 `reasoning_content`）；
    追加一次 512 tokens 的 JSON 提示实测：`finish_reason=stop`，`content` 为干净的
    `{"candidates":[{"text":"OK","probability":0.9}]}`（48 字符），思考 372 字符在
    `reasoning_content` 独立字段 ⇒ 与本项目「从 content 解析 JSON」的路径兼容。
  - `MiniMax-M4` / `MiniMax-M3.1-Flash` / `MiniMax-M3` → **HTTP 200**；
  - `DeepSeek-V4.1-Flash` / `deepseek-v4.1-flash` → **HTTP 400 unknown model**（宣传语不是模型 ID）；
  - `MiniMax-M4-Highspeed` → **HTTP 400 unknown model**（仅按量付费开放）；
  - `MiniMax-M2.7` / `MiniMax-M2.5` 仍返回 200，但官方模型列表已标注下线（M Plan 旧名路由到 M3.1 Flash），
    不再作为可选模型展示。
- `GET https://api.minimaxi.com/v1/models` 与 `https://api.minimax.cn/v1/models` 用订阅 Key 均 200；
  现有预设端点 `https://api.minimaxi.com/v1/` **无需更换**，已存的 key 也无需重填。

## 二、改动

- `crates/reason/src/transport.rs` 的 `Provider::MiniMax.models()` 同步为
  `["MiniMax-M3.1-Flash", "DeepSeek-Flash", "MiniMax-M4", "MiniMax-M3"]`（默认仍是
  `MiniMax-M3.1-Flash`：更轻、额度消耗更慢，且思考走独立字段 content 干净）。
- 更新模型清单守卫 `the_minimax_list_only_holds_models_that_answered`，新增
  `deepseek_flash_is_the_subscription_model_id_not_the_headline_label`（钉死 `DeepSeek-Flash` 与
  `DeepSeek-V4.1-Flash` / `MiniMax-M4-Highspeed` / 旧 M2.7、M2.5 不得回清单）。
- 设置页模型选择器由 Rust `Route::models()` 动态渲染，无需前端改代码；重建后即可在 MiniMax
  一组里选到 `DeepSeek-Flash`。

## 三、验收

- [x] 用本机订阅 Key 对候选模型逐个真调（结果见上；不把 key 写进任何文件/日志）。
- [x] `cargo test -p chatservant-reason --lib`：**111 passed**（含新的 DeepSeek ID 守卫）。
- [x] 确认 `GET /v1/models` 与对话补全在 `api.minimaxi.com`、`api.minimax.cn` 均可达；沿用现有预设端点。
- [x] 文档/注释更新：`Provider::MiniMax` 与模型清单注释、`strip_think` 说明。

## 四、使用方式

重建应用后打开设置 → 回复模型（或决策模型）→ 供应商选 MiniMax → 模型清单里选
**DeepSeek-Flash**（无需重新填 key，现有订阅 Key 已能用；若之前填的是按量付费 API Key，
需要换成 `套餐管理` 里的订阅 Key）。想用旗舰模型可选 `MiniMax-M4`。
