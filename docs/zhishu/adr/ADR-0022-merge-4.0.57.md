# ADR-0022：合并上游 v4.0.57

- 日期：2026-12-18；侵入等级：L3；复审：下一次同步或真实平台升级验收。
- 状态：用户要求合并指定 tag；仅为本地集成，不代表发布批准。本轮上游官方删除了 6 个文件，但用户未给出删除授权，按 AGENTS §8 保留文件，不采纳官方删除。

## 背景、场景与验收

当前 `ccs-dev` 已合入 v4.0.52，起点 `5480ad8a6`（0.0.14），上游基线 v4.0.52 / `74136b06f997d59f3f5847bb4529596e30b52ba9`。目标 v4.0.57 / `3580f33c0860df60035ef643aeb44f96ca0c805b`（tag 对象 `3b9f8cd759eed695c4663dc0b600203569f40401`，经 `upstream` 与 `git ls-remote upstream refs/tags/v4.0.57` 核对），包含 167 个提交、630 个文件变化（+66664/−14250）。

验收包括保留上游祖先、产品 0.0.14/身份、`.zhishu-ccs` 数据目录、平台两阶段同步与 13 应用白名单、WorkBuddy 归属与旧条目认领、配置历史与共享 Skills 保护，完成静态检查与前后端全量回归，记录数据兼容和回退方式。

## 候选方案与选择

1. 挑选少量修复：容易遗漏跨版本依赖与迁移，不采用。
2. 用官方整文件覆盖：会丢失智枢身份、审计和共存边界，不采用。
3. 从当前产品起点建立 `codex/sync-upstream-4.0.57`，语义三方合并、验证后快进本地 `ccs-dev`：采用。不重写历史、不动已有 tag、不处理其他远程分支。

复用上游 Provider、CLI 配置、IPC、代理、MCP/Skills、DAO、账号及用量体系；新增智枢业务仍留在 zhishu 命名空间。原文件内部写入、迁移和固定入口不能仅靠外层模块替代：保留审计包装、Skills 目标归属校验、云端归属预检、智枢路由表/占位符/前缀、平台密钥环隔离，不复制平行核心。

## 数据、安全与兼容

- schema 保持 31（本轮无新迁移）；采纳上游 proxy_config 重建时按列默认值补齐 NULL 的通用兜底，保留旧分支协调与 25721 端口。上游新增迁移测试的默认端口断言同步为 25721。
- Codex 路由：上游 v4.0.53 起保留用户自选的 `model_provider` id。智枢在 `is_cc_switch_route_id` 中同时识别智枢路由 id（`zhishu`、`zhishu-ccs`/`zhishu-ccs-N`、`zhishu-ccs-official`）与上游旧 id（`custom`、`cc-switch`/`cc-switch-N`、`cc-switch-official` 及已知旧预设），统一归一到 `zhishu` 表；live 中已有的原版旧表按共存策略保留、不删除或收养，智枢自身历史表的清理仍限定在 `zhishu*` 前缀。`resync_codex_if_behind` 保留共存守卫，并采纳上游拆分出的代理/直连目录刷新逻辑。
- 每个官方账号一张供应商卡片、账号只在授权中心管理、已绑定官方卡不可解绑/换绑等上游 v4.0.53 行为按原实现接入；合并重复的 `delete_inner` 时保留公开 `delete` 的配置审计包装和上游守卫。上游流式开关、MCP 未纳管扫描导入、应用页多安装渠道管理、供应商表单一次校验、modelinfo.dev 定价数据源、额度节奏显示开关、Codex 官方模型列表升级后刷新等按原实现接入；平台同步仍限定原 13 应用，不因新应用/能力扩大白名单。
- 上游新增私有技能仓库访问令牌：本地索引改存 `~/.zhishu-ccs/skill-repo-tokens.json`（经 `get_default_app_config_dir`，与 settings.json 同根），macOS/Windows 凭据服务改为 `com.zhishu.ccswitch.desktop.skill-repo`，避免与原版 CC Switch 共用文件或钥匙串条目。该功能为本次新引入，不迁移任何既有凭据；测试仅使用临时目录/内存实现。
- 上游官方删除了 3 张赞助商图片（`dmx-en.jpg`、`dmx-zh.jpeg`、`rightcode.jpg`）和 3 个旧官方账号表单组件（`CodebuddyOfficialAccountField.tsx`、`WorkBuddyOfficialSection.tsx`、`ManagedAccountSelect.tsx`）；用户未授权本轮采纳删除，按 AGENTS §8 从起点恢复保留，新代码已不再引用，类型检查与构建通过。后续如要采纳官方删除须单独确认。
- 上游 `SelectTrigger` 新增无障碍必填属性（`id`/`aria-label`/`aria-labelledby`）；智枢配置历史面板的应用筛选补充 `aria-label`（复用八语已有 `usage.appFilter.label`）。
- 八语字典按 base/ours/theirs 键级三方合并，共 5684 键一致；唯一叶子冲突 `confirm.unifyCodexHistory.message` 采纳上游新语义，并把备份路径改为 `~/.zhishu-ccs/backups`（德语同键同步修正，英文保留 Zhishu 品牌）。上游在贡献指南加入的 `pnpm knip` 检查在本分支非门禁且会因既有兼容导出失败，未纳入本分支检查清单。
- 平台 OAuth/keyring、账号目录、两阶段同步与 13 应用平台白名单未改；`src-tauri/src/zhishu` 未改，`src/zhishu` 仅上述筛选下拉无障碍属性变更。

## 验证、回退与剩余风险

具体执行结果见 [同步报告](../upstream-sync/2026-12-18.md)，补丁见 [台账](../development/upstream-patches.md)。检查覆盖 frozen install、类型/格式、前端全量/renderer、Rust fmt/Clippy all-targets/隔离全量及发布模拟；真实系统、CLI 与跨平台验收单列。

代码回退用 `git revert -m 1 d6c9a593d`，第一父为 `5480ad8a6`。schema 保持 31，但 v4.0.53–v4.0.57 增加了新的供应商/官方账号卡数据与技能令牌文件；回退前应停止应用并保存独立完整的 SQLite 一致性备份（含 WAL checkpoint/快照），恢复升级前备份，不能仅降低 `user_version`。新令牌索引与钥匙串条目位于智枢命名空间，旧版代码不会读取；回退代码不等于回退用户数据或云端，本轮不操作真实远端。

Windows/Linux 编译、跨平台安装升级、系统 keyring/平台 OAuth、真实 CLI/WorkBuddy/agy/Qoder/DSH 模型调用、双产品共存和云服务加密上传/恢复均需独立验收，自动回归不能替代。
