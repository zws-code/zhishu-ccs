# ADR-0023：合并上游 v4.0.65

- 日期：2026-12-29；侵入等级：L3；复审：下一次同步或真实平台升级验收。
- 状态：用户要求合并指定 tag；仅为本地集成，不代表发布批准。本轮上游官方删除了 51 个文件（46 张移动端/商店/旧托盘图标、3 张赞助商图、1 张提取图标与 `src-tauri/src/services/config.rs`），用户未给出删除授权，按 AGENTS §8 保留文件，不采纳官方删除。

## 背景、场景与验收

当前 `ccs-dev` 已合入 v4.0.57，起点 `001affdd5`（0.0.15），上游基线 v4.0.57 / `3580f33c0860df60035ef643aeb44f96ca0c805b`。目标 v4.0.65 / `ce808d425fad3a4bc1fecab286e06749cb2ff9c8`（tag 对象 `47121b6396e54b4aab3117cb7f00a05fd5e9977b`），包含 244 个提交、870 个文件变化（+90065/−15611）。

验收包括保留上游祖先、产品 0.0.15/身份、`.zhishu-ccs` 数据目录、平台两阶段同步与 13 应用白名单、WorkBuddy 归属与旧条目认领、配置历史与共享 Skills 保护，完成静态检查与前后端全量回归，记录 schema 32 数据兼容和回退方式。

## 候选方案与选择

1. 挑选少量修复：容易遗漏 schema 32、Step Code、Grok Build Desktop、Claude 聚合四档绑定及代理修复，不采用。
2. 用官方整文件覆盖：会丢失智枢身份、审计包装、共存守卫和平台边界，不采用。
3. 从当前产品起点建立 `sync/upstream-4.0.65`，语义三方合并、验证后快进本地 `ccs-dev`：采用。不重写历史、不动已有 tag、不推送或发布。

复用上游 Provider、CLI 配置、IPC、代理、MCP/Skills、DAO、账号及用量体系；新增智枢业务仍留在 zhishu 命名空间。原文件内部写入、迁移和固定入口不能仅靠外层模块替代：保留审计包装、Skills 全应用目标归属校验、智枢路由表/占位符/前缀、退出共存守卫与平台隔离，不复制平行核心。

## 数据、安全与兼容

- 数据库 schema 从 `31` 升至 `32`（`mcp_servers` 与 `skills` 表新增 `enabled_stepcode` 列），同时在表初始化阶段幂等补齐 `proxy_request_logs` 的 `reasoning_effort`/`pricing_tier` 与 `session_log_sync.reasoning_effort_synced` 可空/默认值列；保留 `needs_omp_schema_reconciliation` 协调检查，并采纳上游“升级已有库前备份失败默认 fail-closed（`AppError::PreMigrationBackup`）、更高版本数据库启动即拒绝”的安全门禁。
- 上游新增 Step Code、Grok Build Desktop 原生能力与用量钩子、Claude 聚合模式四档绑定（`set_stack_role_bindings`）、Codex Gemini Native 上游协议、Codex 图像工具发现、用量导出 Excel/CSV、初次启动按需启用应用引导与启用门控（`crate::scope`）；平台同步白名单保持原 13 应用，不自动扩展。
- Provider 服务层采纳上游 `*_with_outcome` 与 `crate::scope::require_enabled` 检查，同时保留 `config_history::with_operation_action` 的 `add_provider`/`remove_provider` 审计包装与 Step Code 写入分支；`lib.rs` 的 Codex 历史迁入同时受 `scope::app_enabled(&AppType::Codex)` 与智枢 `coexistence::private_codex_home()` 双重门控，保留 `PlatformAuthState` 并接入上游 `DesktopApps` 状态。
- Skills 同步继续对所有受管应用执行目标归属校验（不回退为上游的白名单应用列表），未启用清理分支采纳上游 `is_own_deployment`（内部仍走 `inspect_pi_skill_destination` 含智枢部署指纹），保留 `remember_skill_copy`/`copy_to_app` 并接入全平台 `repair_agy_skill_links`。
- 上游官方删除的 51 个文件（46 张图标、3 张赞助商图、1 张提取图标与 `services/config.rs`）按 AGENTS §8 全部保留；上游 v4.0.65 重新引入的 `ManagedAccountSelect.tsx` 采纳新版实现；为满足 `localeParity.test.ts` 对保留旧组件（v4.0.57 保留的 `CodebuddyOfficialAccountField.tsx`/`WorkBuddyOfficialSection.tsx`）的翻译键检查，八语字典在三方键合并后恢复这 21 个键，共 5353 键一致。
- `src-tauri/src/zhishu` 与 `src/zhishu` 相对起点零改动；平台 OAuth/keyring、账号目录与两阶段同步契约不变。

## 验证、回退与剩余风险

具体执行结果见 [同步报告](../upstream-sync/2026-12-29.md)，补丁见 [台账](../development/upstream-patches.md)。检查覆盖 frozen install、类型/格式、前端全量/renderer、Rust fmt/Clippy all-targets/隔离全量及发布模拟；真实系统、CLI 与跨平台验收单列。

代码回退用 `git revert -m 1 af9c7cbcc`，第一父为 `001affdd5`。因 schema 已从 31 升至 32 且新增了 Step Code/Grok Build Desktop 与用量列数据，回退前必须停止应用、完成 WAL checkpoint 或保留升级前完整 SQLite 一致性备份并恢复旧库，不能仅降低 `user_version` 或丢弃 WAL；回退代码不等于回退云端或用户数据，本轮不操作真实远端。

Windows/Linux 编译、跨平台安装升级、系统 keyring/平台 OAuth、真实 CLI/WorkBuddy/agy/Qoder/DSH/Step Code/Grok Build Desktop 运行、双产品共存、5 项非交互环境跳过的 `/bin/bash -i` 用例及云服务加密上传/恢复均需独立验收，自动回归不能替代。
