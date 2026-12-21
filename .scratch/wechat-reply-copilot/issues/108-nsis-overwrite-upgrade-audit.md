# 108: NSIS 覆盖安装实测与升级边界（2026-12-21）

**Status:** done · 2026-12-21 运行中静默覆盖 `/S` exit 0（4.4s），Restart Manager 关闭旧进程；数据/凭据保留，内存配置按设计重置（3/3 验收项通过）

## 一、实测：应用运行中静默覆盖同版 NSIS 安装包

- 起点：已安装 0.2.1，进程 PID 2876 正在运行（面板+托盘）。
- 复测（修正代理文案后的构建）：运行中 PID 5400，再次 `/S` 覆盖 exit 0；装后进程为空，启动后新 PID 27852，设置页为新文案。
- 执行 `chat-servant_0.2.1_x64-setup.exe /S`：**exit 0，4.4s**。
- 安装器经 Restart Manager 关闭了运行中的应用（装后进程为空）；`/S` 不带 `/R` **不会自动拉起**；
  手动启动后新 PID 5400，正常出候选，默认档仍为「仅复制」。
- 安装落点不变：`%LOCALAPPDATA%\chat-servant`；注册表 `DisplayVersion=0.2.1`、`InstallLocation` 不变；
  安装目录内主程序 / `uninstall.exe` / 3 个 OCR 权重文件齐全；exe SHA256 与本次安装包产物一致。
- 保留：`%APPDATA%\dev.chatservant.app\mark_shape.txt` 哈希不变；Windows 凭据管理器里两个目标仍在
  （`chat-servant/llm/minimax`、`chat-servant/decision/typesafe`，只核对了 target 名，未读取/输出密钥）。
- **会重置（设计如此，不是安装器删的）**：档位回 `Copy`；模型组 / 思考等级 / 代理 / 自定义端点 / 会话等运行态
  都在内存里（`build_loop_config` 注释明说「不落盘」），重启后回到启动默认。需要重新选模型、重新填代理。

## 二、升级到更高版本时（读生成的 `target/release/nsis/x64/installer.nsi`）

- 这是 Tauri 2 标准 NSIS 模板：`INSTALLMODE=currentUser`、固定 `UNINSTKEY=...\Uninstall\chat-servant`、
  安装目录从注册表 `HKCU\Software\chatservant\chat-servant` 恢复；同 ProductName/标识 ⇒ 覆盖同一份安装。
- GUI 安装器用 `SemverCompare` 区分同版/升级/降级：新版会进「upgrade」页（英文），默认第一项
  `Uninstall before installing`（先跑旧卸载器，再装）；第二项 `Do not uninstall` 直接覆盖。
  不建议把旧版卸载页里的 `Delete the application data` 勾上（会删 `mark_shape.txt` 等漫游偏好；凭据仍不动）。
- 安装/卸载两处都会 `CheckIfAppIsRunning`：用 Restart Manager 找占用 exe 的进程，GUI 弹出是否结束，
  静默直接强制结束；强制结束可能丢当前轮正在做的事，所以**稳妥做法是先退出言侍再运行新安装包**。
- GUI 完成页默认有 `Run chat-servant-app` 勾选（`MUI_FINISHPAGE_RUN`）；静默请加 `/R` 或手动启动。
- `ALLOWDOWNGRADES=true`，降级也能装；MSI 是另一套（perMachine 需管理员、`MajorUpgrade` 按版本），
  与 NSIS 混用/互升未实测，建议继续统一用 NSIS setup.exe。

## 三、当前边界 / 待办

- 当前四个版本位仍是 **0.2.1**（根 Cargo.toml、ui/package.json、tauri.conf.json、ui/src-tauri/Cargo.toml；
  promo 下载链接也写 0.2.1）。这次只是同版重装；下一版必须一起 bump（门禁 `version consistency` 会盯），
  GUI 才会走「升级」页、注册表版本号才会变。
- 本轮未真正构建 0.2.2 走一遍 GUI 升级页（只核对了生成脚本与同版静默覆盖的实际行为）。

## 四、验收

- [x] 运行中 `/S` 覆盖安装 exit 0；旧进程被安装器结束，文件/注册表落点正确。
- [x] 持久项（mark_shape、凭据 target）保留；非持久项（模型/代理/档位）按设计回默认。
- [x] 生成脚本核对：SemverCompare、升级页、Restart Manager、GUI finish 页 Run、`/R`。