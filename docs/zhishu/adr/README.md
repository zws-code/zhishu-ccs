# 架构决策记录（ADR）

涉及 L3/L4、持久化数据、应用身份、签名及自动更新策略的变更必须建立 ADR。模板包含背景、目标、候选方案、选择与理由、上游合并影响、风险、测试、迁移与回滚、批准状态及复审日期。

| 记录 | 范围与后续关系 |
| --- | --- |
| [ADR-0001：4.0.21 合并兼容](ADR-0001-merge-4.0.21.md) | 历史合并与 v23 OMP 兼容；当前 schema 已到 v24，见 ADR-0007 |
| [ADR-0002：模块归位与历史整理](ADR-0002-structure-and-history.md) | 2026-10-29 的目录迁移映射，旧路径仅作追溯 |
| [ADR-0003：Windows EXE 与 Linux 暂停](ADR-0003-windows-exe-release.md) | 当前打包策略；具体发布例外按版本记录 |
| [ADR-0004：客户端专用 API](ADR-0004-client-api-only.md) | 替代客户端 Key 生命周期；账号目录位置由 ADR-0005 延伸 |
| [ADR-0005：账号目录与清理退出](ADR-0005-account-local-cleanup.md) | 当前账号存储、旧 v2 迁移及清理边界 |
| [ADR-0006：独立历史整理分支](ADR-0006-zws-history-without-harness.md) | 当时剔除二开 Harness；不代表当前分支不支持上游 DSH |
| [ADR-0007：合并上游 4.0.22](ADR-0007-merge-4.0.22.md) | 当前上游 DSH 与 v24 迁移；状态仍按原决策保留，不等于发布批准 |
| [ADR-0008：平台与上游边界收敛](ADR-0008-upstream-patch-convergence.md) | Claude 平台档位、平台适配/夹具迁出、通用元数据更新和无效补丁撤回 |
| [ADR-0009：产品共存隔离](ADR-0009-product-coexistence.md) | 派生资源命名、配置归属、后台恢复、云同步与共享 Skills 保护 |
| [ADR-0010：移除开发隔离](ADR-0010-remove-development-isolation.md) | 正常开发路径、保留签名/测试隔离、旧开发数据不自动迁移 |
| [ADR-0011：合并上游 v4.0.25](ADR-0011-merge-4.0.25.md) | 4.0.23 → v4.0.25，代理/MCP/投影/用量更新与智枢身份、共存边界 |
| [ADR-0012：合并上游 v4.0.26](ADR-0012-merge-4.0.26.md) | v4.0.25 → v4.0.26，DAO/后台 IPC/窗口查询/代理/DSH 与平台边界 |
| [ADR-0013：合并上游 v4.0.28](ADR-0013-merge-4.0.28.md) | v4.0.26 → v4.0.28，Codex 路由新形态、会话迁入、切分提示与智枢投影边界 |
| [ADR-0023：合并上游 v4.0.65](ADR-0023-merge-4.0.65.md) | schema 32、Step Code、Grok Build Desktop、Claude 聚合四档绑定、官方删除保留，保留平台/共存边界 |
| [ADR-0022：合并上游 v4.0.57](ADR-0022-merge-4.0.57.md) | 每官方账号一卡、路由id保留、技能令牌隔离、官方删除恢复保留，保留平台/共存边界 |
| [ADR-0021：合并上游 v4.0.52](ADR-0021-merge-4.0.52.md) | WorkBuddy国际版、Codex工具模式、agy修复，保留平台/共存边界 |
| [ADR-0020：合并上游 v4.0.50](ADR-0020-merge-4.0.50.md) | Qoder CLI、schema31、全部应用目录覆盖与agy思考档位，保留平台/共存边界 |
| [ADR-0019：合并上游 v4.0.47](ADR-0019-merge-4.0.47.md) | schema30、账号/代理/云加密、新应用和官方删除授权，保留平台/共存边界 |
| [ADR-0018：重建分支合并 v4.0.40 与 WorkBuddy 共存补丁](ADR-0018-merge-4.0.40-upstream-workbuddy-coexistence.md) | `reorg/upstream-4.0.40`：对齐主线的非 WorkBuddy 取舍，上游 WorkBuddy 加归属字段与目录覆盖补丁，认领旧版智枢条目 |
| [ADR-0017：合并上游 v4.0.33 并改用上游 WorkBuddy](ADR-0017-merge-4.0.33-upstream-workbuddy.md) | `reorg/upstream-4.0.33` 线性重建（原编号 ADR-0015，与主线冲突后改号） |
| [ADR-0016：合并上游 v4.0.40](ADR-0016-merge-4.0.40.md) | WAL/一致性备份、安全加固、Skills 拆分与智枢兼容 |
| [ADR-0015：合并上游 v4.0.37](ADR-0015-merge-4.0.37.md) | WorkBuddy、schema 27、代理/Skills/更新、DAO 重构与官方删除授权 |
| [ADR-0014：合并上游 v4.0.29](ADR-0014-merge-4.0.29.md) | Copilot CLI、schema 25、七语与 Codex 路由修复；保留简易模式、平台和共存边界 |

ADR 保留做出决策时的事实；当前代码能力见 [基线](../development/baseline.md)，实际执行结果见 [验证记录](../history/validation.md)。
