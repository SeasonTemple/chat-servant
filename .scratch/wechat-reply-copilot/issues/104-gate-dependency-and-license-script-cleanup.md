# 104: 清掉门禁红项——Rust/npm 依赖公告与 license 脚本的 UTF-8 解码

**Status:** done · 2026-12-21 依赖安全更新 + 脚本解码修复，完整门禁 ALL GREEN（4/4 验收项通过）

## 一、起因

票 101–103 完成后完整门禁仍红在三个与功能无关的地方：`cargo deny` 的传递依赖公告、
`npm audit` 的 16 条前端依赖公告、`scripts/check-license.ps1` 解析 `cargo metadata` 输出失败。

## 二、改动

1. **Cargo.lock**（`cargo update`，不改任何 Cargo.toml 声明）：
   - `url` 2.5.8 → **2.5.9**（RUSTSEC-2026-0592；连带 `form_urlencoded` 1.2.2 → 1.2.3）；
   - `cookie` 0.18.2 → **0.18.4**（RUSTSEC-2026-0594，advisory-db 更新后出现）；
   - `serde_json` 1.0.151 → **1.0.157**（RUSTSEC-2026-0649 / -0650 / -0659）；
   - `pin-project-lite` 0.2.17 → 0.2.19、`serde/serde_core/serde_derive` 1.0.229 → 1.0.230（清 yanked 警告）。
2. **前端依赖**（`ui/package.json` + `ui/pnpm-lock.yaml` + `ui/pnpm-workspace.yaml`）：
   - 直接依赖升到含修复的版本：`@sveltejs/kit` ^3.1.1（锁到 3.5.3）、`@sveltejs/adapter-static` ^4.0.1、`vite` ^8.3.7（锁到 8.4.4）；
   - overrides：`minimatch >=11.0.8`、`glob >=14.0.6`、`semver >=7.8.6`、`cross-spawn >=7.1.1`（均为公告最小修复版）；
   - `pnpm audit --registry=https://registry.npmjs.org --json` 复核为 **0 vulnerabilities**（16 → 0）。
3. **scripts/check-license.ps1**：
   - 成因：中文 Windows 下 pwsh 的 `[Console]::OutputEncoding` 是 gb2312，而 `cargo metadata` 输出是 UTF-8，
     成员中文 `description` 被解坏 ⇒ `ConvertFrom-Json` 报 `unexpected character ... Path 'packages[N].description'`。
   - 修法：只在 `cargo metadata` 调用前后临时切 `[Console]::OutputEncoding = UTF8Encoding(false)` 并在 `finally` 还原；
     同时保存 `$LASTEXITCODE` 后再判断，不依赖 try/finally 后的自动变量。

## 三、验收

- [x] `cargo deny check`：**advisories ok / bans ok / licenses ok / sources ok**。
- [x] `npm audit`：**no known vulnerabilities found**（`scripts/npmaudit.ps1` exit=0）。
- [x] `scripts/check-license.ps1` exit=0，6 个成员全一致 = BUSL-1.1；`pnpm check` / `pnpm lint` / `svelte-autofixer`（14 files） / `pnpm build` 全过。
- [x] 完整 `scripts/gate.ps1`：**GATE: ALL GREEN，exit=0**（`cargo test --workspace`、clippy、fmt、四轨全部步骤通过）。

## 四、边界

这是依赖安全更新，不改变产品行为；没有新增/删除任何运行时依赖，也没有改许可证白名单。
