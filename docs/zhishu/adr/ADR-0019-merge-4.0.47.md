# ADR-0019：合并上游 v4.0.47

- 日期：2026-12-02；侵入等级：L3；复审：下一次同步或真实平台升级验收。
- 状态：用户要求合并指定 tag，并明确授权“允许采用本轮官方删除，保留智枢兼容”；仅为本地集成，不代表发布批准。

## 背景、场景与验收

当前 `ccs-dev` 已采用重建后的上游 WorkBuddy 加共存补丁，起点 `be4dd777cca01710ff1c796d2fbbd46b4901fbf8`，产品版本0.0.12；官方基线 v4.0.40 / `f19a9d4f4f08bda03106a7be87c77cbcdf55b019`。目标 v4.0.47 / `95d4ce7bfdd1814b239ec8961d6dd29cc69e4945` 包含224个提交、683个文件变化。

验收包括保留上游祖先、版本/身份、平台两阶段同步和账号边界、WorkBuddy 归属与旧条目认领、配置历史与共享 Skills 保护，完成前后端检查/全量回归及可追溯回退记录。旧文档中“ccs-dev 仍用二开 WorkBuddy”的描述已不符合当前代码，按本轮实查修订。

## 候选方案与选择

1. 挑选少量修复：容易遗漏跨版本依赖、安全及迁移，不采用。
2. 用官方整文件覆盖：会丢失智枢身份、审计和共存边界，不采用。
3. 从当前产品起点建立 `codex/sync-upstream-4.0.47`，语义三方合并、验证后快进本地 `ccs-dev`：采用。不重写历史、不动已有tag、不处理其他远程分支。

复用上游 Provider、CLI 配置、IPC、代理、MCP/Skills、DAO、云同步加密、账号及用量体系。原文件内部写入、迁移和固定入口不能仅靠外层模块替代：保留审计包装、Skills 目标归属校验、云端归属预检和智枢前缀，新增业务仍留在 zhishu 命名空间。没有复制平行核心。

## 数据、安全与兼容

- schema 27→28：CodeBuddy MCP/Skills开关并补齐开发分支缺列；28→29：ZCode开关；29→30：重建代理 CHECK 并增加 agy 行。保留旧OMP协调、savepoint、端口25721及已有设置，不扩大平台13应用白名单。
- 新CodeBuddy、ZCode和Antigravity路由/聚合复用上游。agy新增聚合前缀使用智枢 `zccs-`，拒绝原版 `ccs-` 归属；原Claude/Codex/Desktop前缀继续保留。
- WebDAV/S3采用上游可选AES-256-GCM加密、错密钥/明文覆盖保护；产品归属、旧无manifest目录和owner检查在任何远端写入前执行。密钥为本机设置，不随云同步，不宣称存入keyring。默认不自动启用或迁移远端快照。
- 官方Antigravity不再由客户端旧OAuth身份直接换令牌/查Google额度，使用其官方工具登录和额度接口；账号显式收录、被替换的未收录登录按上游暂存。此授权中心与平台OAuth链路独立。
- 平台OAuth/keyring、账号目录、两阶段同步、Key生命周期不变；WorkBuddy仅保留上游实现和当前两处共存补丁及旧智枢条目认领，不恢复二开Adapter。

## 官方删除的限定授权

本轮官方删除11个文件（旧Antigravity OAuth/额度、旧UI/工具及测试、广告资源）。AGENTS §8一般禁止删除，本轮用户明确授权采用本次官方删除并保留智枢兼容；授权不扩展到未来任务或真实数据删除。旧导入路径、旧用量helper、智枢更新IPC及其他仍需兼容入口继续保留。

## 验证、回退与剩余风险

具体执行结果、首轮失败及复测见 [同步报告](../upstream-sync/2026-12-02.md)，补丁见 [台账](../development/upstream-patches.md)。检查覆盖frozen install、类型/格式、前端全量/renderer、Rust fmt/Clippy all-targets/隔离全量及发布模拟；真实系统、CLI与跨平台验收单列。

代码回退用 `git revert -m 1 <本轮merge提交>`，第一父为上述产品起点。真实运行若已升到schema30，旧schema27程序不能直接打开；须停止应用、确认WAL checkpoint或使用SQLite一致性快照，恢复升级前独立完整备份，不能降低user_version或遗漏WAL。CLI配置、pending、历史恢复备份、账号暂存和keyring分别处理，不整目录覆盖。加密后的云快照需正确密钥，旧程序不能解密；回退代码不等于回退云端或用户数据，本轮不操作真实远端。

Windows/Linux编译、跨平台安装升级、系统keyring/平台OAuth、真实CLI/Antigravity/CodeBuddy/ZCode、双产品共存和云服务加密上传/恢复均需独立验收，自动回归不能替代。
