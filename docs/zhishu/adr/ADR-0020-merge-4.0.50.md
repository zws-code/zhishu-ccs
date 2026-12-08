# ADR-0020：合并上游 v4.0.50

- 日期：2026-12-08；侵入等级：L3；复审：下一次同步或真实平台升级验收。
- 状态：用户要求合并指定 tag；仅为本地集成，不代表发布批准。本轮官方没有删除文件，AGENTS §8 的保留下游代码要求不变。

## 背景、场景与验收

当前 `ccs-dev` 已合入 v4.0.47，起点 `8b7b830d9`（0.0.13），上游基线 v4.0.47 / `95d4ce7bfdd1814b239ec8961d6dd29cc69e4945`。目标 v4.0.50 / `b0950d3d7aec1bdc25b23ec89fb401349e533609`（tag 对象 `e1712360cba44fba91a3ea5302f11efb0aa8cc53`），包含 106 个提交、454 个文件变化。

验收包括保留上游祖先、产品 0.0.13/身份、平台两阶段同步与账号边界、WorkBuddy 归属与旧条目认领、配置历史与共享 Skills 保护，完成静态检查与前后端全量回归，记录数据兼容和回退方式。

## 候选方案与选择

1. 挑选少量修复：容易遗漏跨版本依赖与迁移，不采用。
2. 用官方整文件覆盖：会丢失智枢身份、审计和共存边界，不采用。
3. 从当前产品起点建立 `codex/sync-upstream-4.0.50`，语义三方合并、验证后快进本地 `ccs-dev`：采用。不重写历史、不动已有 tag、不处理其他远程分支。

复用上游 Provider、CLI 配置、IPC、代理、MCP/Skills、DAO、账号及用量体系。原文件内部写入、迁移和固定入口不能仅靠外层模块替代：保留审计包装、Skills 目标归属校验、云端归属预检和智枢前缀，新增业务仍留在 zhishu 命名空间。没有复制平行核心。

## 数据、安全与兼容

- schema 30→31：MCP/Skills 增加 Qoder 列；保留旧 OMP 协调、savepoint、端口 25721 与已有设置，开发分支 v22 库可空时间戳继续由代理表重建的 `COALESCE` 兜底。
- 新应用 Qoder CLI（国际版/国内版同一应用）与全部 19 个应用的配置目录覆盖来自上游；平台同步白名单不扩大，Qoder 不进入平台目录/Key 同步。
- Antigravity 上游改为 `@effort-` 编码的思考档位；智枢继续使用 `zccs-` 前缀并拒绝原版 `ccs-` 模型 id，聚合/路由行为随上游。
- 工作台引导教程、托盘、Codex 会话归档筛选、WebView 加速门槛等上游功能按原实现接入；平台账号、目录、Key 生命周期与两阶段同步不变。
- WorkBuddy 的上游实现现在原生支持配置目录覆盖；智枢 `get_override_dir(AppType::WorkBuddy)` 补丁与 `zhishuCcsProviderId` 归属字段继续保留，旧条目认领逻辑不变。
- 本轮官方未删除文件，无新增删除授权；AGENTS §8 对其他任务的禁止删除要求不变。

## 验证、回退与剩余风险

具体执行结果见 [同步报告](../upstream-sync/2026-12-08.md)，补丁见 [台账](../development/upstream-patches.md)。检查覆盖 frozen install、类型/格式、前端全量/renderer、Rust fmt/Clippy all-targets/隔离全量及发布模拟；真实系统、CLI 与跨平台验收单列。

代码回退用 `git revert -m 1 <本轮merge提交>`，第一父为 `8b7b830d9`。真实运行若已升到 schema 31，旧 schema 30 程序不能直接打开；须停止应用、确认 WAL checkpoint 或使用 SQLite 一致性快照，恢复升级前独立完整备份，不能降低 `user_version` 或遗漏 WAL。加密后的云快照需正确密钥；回退代码不等于回退云端或用户数据，本轮不操作真实远端。CLI 配置、pending、历史恢复备份、账号暂存和 keyring 分别处理，不整目录覆盖。

Windows/Linux 编译、跨平台安装升级、系统 keyring/平台 OAuth、真实 CLI/WorkBuddy/agy/Qoder、双产品共存和云服务加密上传/恢复均需独立验收，自动回归不能替代。
