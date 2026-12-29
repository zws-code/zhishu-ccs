# AGENTS.md

> 文档与源码路径最近核对：2026-12-29（合并v4.0.65）。以当前代码、IPC注册、脚本和测试为准；入口存在不代表本次已执行或真实平台已验收。

## 0. 二开标准与文档入口

- **必读标准**：[《Zhishu CCS 二次开发实施标准》](docs/zhishu/development/standard.md)（ZCCS-DEV-001，v1.0，2026-10-29 生效）是本项目强制执行的二开工程标准；修改前先阅读，并结合本文件的具体业务边界执行。目标是持续保留上游可合并性，实现自有业务隔离、上游最小补丁、数据可迁移和发布可回滚。
- **实施前说明**：明确用户场景、验收标准、可复用的上游能力、拟新增/修改文件、L0–L4 侵入等级，以及数据、安全、跨平台风险和验证方案。优先复用 Provider、CLI 配置、MCP、Skills、代理、DAO 和 IPC，不复制整套核心平行维护。
- **模块与补丁边界**：新增智枢业务优先放在 `src/zhishu/`、`src-tauri/src/zhishu/`，通过 Adapter 复用上游服务；导航和 command 注册保持薄接入。修改上游已有文件时说明无法仅靠新增模块或包装解决的原因，并更新补丁登记；L3 核心改动需 ADR、备选方案、测试及回退计划，L4 默认禁止，须单独架构决策批准。继续遵守本文件“禁止删除上游代码”的要求。
- **规范与现状核对**：标准中的目标目录、示例接口和 remote 命名不能直接视为当前实现；命令、路径、存储及接口以当前代码核验。发现规范与现有行为或本文件约束冲突时，明确记录差异和替代方案，必要时通过 ADR 修订；不得静默突破红线，也不得借本次任务擅自迁移凭据、改写配置或调整远程。
- **上游同步与交付**：同步前核对真实 remote、基线 tag/SHA 和补丁清单，在独立同步分支保留祖先关系，不重写已发布主线历史；同步后记录冲突处理、兼容性、测试和回退方案。交付说明须包含改动范围、上游复用点、侵入等级、补丁/文档变化、已执行及未执行验证和剩余风险，不以构建或合并成功代替实际验收。

| 文档 | 用途 |
| --- | --- |
| [开发与维护入口](docs/zhishu/README.md) | 自有模块归属、代码位置和功能文档索引 |
| [二次开发实施标准](docs/zhishu/development/standard.md) | 架构边界、L0–L4 分级、开发流程、安全与验收要求 |
| [Fork 基线与限制](docs/zhishu/development/baseline.md) | 已记录的上游基线、remote、产品身份及已知差异；操作前重新核对 |
| [上游补丁登记](docs/zhishu/development/upstream-patches.md) | 上游文件改动原因、替代方案、风险等级与关联测试 |
| [架构决策记录（ADR）](docs/zhishu/adr/README.md) | 核心改动、持久化数据、应用身份、签名及更新策略的决策要求 |
| [上游同步报告](docs/zhishu/upstream-sync/README.md) | 每次同步的来源 SHA、冲突、影响面、验证和回退记录 |
| [验证记录](docs/zhishu/history/validation.md) | 历史检查结果与未验证项，不代表本次任务已执行 |
| [打包、发布与更新](docs/zhishu/releases/README.md) | 发行操作入口；涉及发布时先读，遵守本文件发布边界 |

## 1. 项目定位与边界

- `zhishu-ccs` 是 cc-switch 的二开桌面应用，用于管理和切换 Claude Code、Codex、Gemini CLI 等工具的供应商配置。
- 技术栈：Tauri 2、React 18、TypeScript、Vite 7、Tailwind CSS、TanStack Query 5；后端使用 Rust、Tokio、Serde、SQLite/rusqlite。
- 上游继承能力包括供应商管理、CLI 配置适配、MCP、Skills、提示词、会话及本地代理；这些主干在本分支也有修改，不能直接用上游文件覆盖。
- 本项目新增的平台 OAuth2 登录、会话恢复、平台基础数据、供应商同步和订阅额度，主要位于前后端的 `platform*` 模块；它们与授权中心的 Codex/Copilot/xAI OAuth 是不同链路。
- WorkBuddy 使用上游原生实现（默认显示），二开 WorkBuddy 代码已整体删除，上游实现带归属字段与目录覆盖两处共存补丁；平台供应商同步经上游 `workbuddy_config` 写入，并认领旧版智枢写入的未标记平台条目，有回归用例。上游 4.0.22 的 DeepSeek Harness 原生适配已接入平台供应商同步；代码支持不等于目标工具的真实运行验收。
- 登录或会话恢复成功后只自动拉取一次「平台基础数据」快照，不改写供应商列表；接入由用户在「接入到工具」向导中确认：模式应用可选直连、路由或聚合（聚合仅 Claude、Codex、Claude Desktop），累加式应用加入供应商列表。也可在各应用手动同步供应商列表。本地同步不检测外部修改，也不做覆盖确认。
- 应用可见性、MCP、Skills、增量供应商、路由和 Stack 模式使用不同白名单，见 `src/config/appSpecs.ts` 的 `APP_SPECS`/`appHas()`（上游 v4.0.33 起统一能力表）、`src/config/appConfig.tsx` 及后端 `AppType::spec()`；不要以出现在应用列表中推断所有功能均支持。
- README、CONTRIBUTING 和部分功能文档可能滞后；登录后只刷新平台基础数据快照，接入由用户确认的向导或手动同步完成。当前切换式应用采用关键字段投影，不应照旧说明恢复整份配置回填。

## 2. 目录结构速查

- `src/main.tsx`：启动、全局 Provider、错误边界及平台登录门禁；`src/App.tsx`、`src/lib/navigation.ts`：基于 React 状态的页面切换及导航持久化。
- `src/components/`、`src/hooks/`：界面、交互及业务 Hook。
- `src/config/`：应用定义、供应商预设及模型元数据；新增应用需同时检查前后端类型。
- `src/lib/api/`：上游 Tauri `invoke` 封装；自有 API 位于 `src/zhishu/api/` 和 `src/zhishu/config-history/api/`，`platformAuth.ts`、`platformModels.ts`、`platformUsage.ts`、`configHistory.ts` 定义平台登录、两阶段同步、订阅额度和配置修改记录契约；共享类型另见 `src/types.ts`、`src/lib/api/types.ts`。
- `src/lib/query/`：上游查询入口；自有查询位于 `src/zhishu/models/query/` 和 `src/zhishu/config-history/query/`，平台目录、订阅额度和配置修改记录分别见 `platformCatalog.ts`、`platformUsage.ts`、`configHistory.ts`；平台同步能力白名单见 `src/zhishu/models/platformConfig.ts`。
- `src/zhishu/auth/PlatformAuthContext.tsx`：账户态、恢复重试、可见窗口活动上报和退出缓存清理；`src/zhishu/auth/PlatformLogin.tsx` 同时包含登录门禁及恢复失败页。
- `src/zhishu/models/components/PlatformCatalogPage.tsx`、`PlatformCatalogDetails.tsx`、`PlatformCatalogKey.tsx`：平台基础数据、分组/模型详情及显式 Key 查看；`PlatformConnectButton.tsx`：当前应用的本地供应商同步。
- `src-tauri/src/lib.rs`：后端启动、插件、共享状态和 command 注册。
- `src-tauri/src/commands/`、`src-tauri/src/services/`：IPC 入口及业务实现；平台 command 由 `src-tauri/src/zhishu/commands/mod.rs` 导出，自有业务位于 `zhishu/services/`，存储位于 `zhishu/storage/`。
- `src-tauri/src/config.rs`、`codex_config.rs`、`gemini_config.rs`：路径解析、格式读写、兼容及原子写入。
- `src-tauri/src/live/`、`src-tauri/src/mode/`：关键字段投影、文件补丁、写锁、模式状态及崩溃恢复。
- `src-tauri/src/database/`、`settings.rs`、`app_store.rs`：SQLite、设备设置和应用数据目录覆盖。
- `src-tauri/src/zhishu/services/platform_auth.rs`：平台认证与刷新；`src-tauri/src/zhishu/storage/` 中的 `platform_session.rs`、`platform_storage.rs` 负责七天闲置、系统凭据库和设备路径；`src-tauri/src/zhishu/services/platform_http_log.rs` 负责 HTTP 脱敏诊断。
- `src-tauri/src/zhishu/services/platform_models/mod.rs`：平台/本地两阶段同步；同目录 `base_data.rs` 存取账号快照，`catalog.rs` 解析模型能力，`connection.rs` 调和模型目录，`sync_report.rs` 生成同步报告。工具格式适配位于 `src-tauri/src/zhishu/integrations/ccswitch/platform_models.rs`；清理退出编排位于 `src-tauri/src/zhishu/services/platform_cleanup.rs`。
- `src-tauri/src/zhishu/storage/config_history.rs`、`src-tauri/src/zhishu/commands/config_history.rs`：配置修改记录、内部写入指纹、同步操作报告、备份定位及文件还原；前端入口见 `src/zhishu/config-history/ConfigChangeHistoryPanel.tsx`。
- `src-tauri/src/workbuddy_config.rs`（上游）：WorkBuddy `models.json` 读写与归属，带两处智枢共存补丁（归属字段 `zhishuCcsProviderId`、`data_dir()` 先读设置页目录覆盖）；账号与额度见上游 `services/workbuddy_account/`、前端 `src/components/providers/forms/WorkBuddyProviderForm.tsx`。二开 `workbuddy.rs`、`workbuddy_config.rs` 与 `src/zhishu/tools/workbuddy/` 已删除。平台同步的 WorkBuddy 格式在 `src-tauri/src/zhishu/integrations/ccswitch/platform_models.rs`，旧版智枢未标记平台条目的认领在同目录 `workbuddy_migration.rs`。
- `tests/`、`src-tauri/tests/`：前端测试及 Rust 集成/金标测试；Rust 单元测试也与源码同文件。

## 3. 常用命令

命令定义已核对 `package.json`、`CONTRIBUTING.md`、[打包发布文档](docs/zhishu/releases/README.md)和 `.github/workflows/ci.yml`；入口存在不代表每次执行均已通过。

- pnpm 版本以 `package.json` 的 `packageManager` 为准；Rust 工具链以 `rust-toolchain.toml` 为准，当前为 1.95。
- 仓库没有 `lint`/ESLint 脚本；前端检查使用 TypeScript 和 Prettier，后者覆盖 `src/` 和 `tests/`。

| 用途 | 从仓库根目录执行 |
| --- | --- |
| 安装依赖 | `pnpm install --frozen-lockfile` |
| 桌面开发 | `pnpm dev` |
| 查看开发启动参数，不启动程序 | `pnpm dev --help` |
| 本机正式构建与打包 | `pnpm build` |
| 仅构建前端 | `pnpm build:renderer` |
| 前端类型检查 | `pnpm typecheck` |
| 前端格式检查 | `pnpm format:check` |
| 前端测试 | `pnpm test:unit` |
| Rust 格式检查 | `cargo fmt --check --manifest-path src-tauri/Cargo.toml` |
| Rust Clippy 检查 | `cargo clippy --manifest-path src-tauri/Cargo.toml -- -D warnings` |
| Rust 测试，macOS/Linux 隔离示例 | `CC_SWITCH_TEST_HOME="$(mktemp -d)" cargo test --manifest-path src-tauri/Cargo.toml` |

- 前端单元测试使用 `pnpm test:unit`。
- `pnpm dev` 直接调用 `tauri dev`，沿用正常应用数据和工具配置路径，不使用自有通用启动器或开发签名脚本。详见[开发启动](docs/zhishu/development/development.md)。
- 工具写入测试需使用各自目录覆盖/夹具；Rust 测试用 `CC_SWITCH_TEST_HOME`，同时检查已有目录覆盖和 `WORKBUDDY_CONFIG_DIR` 等变量，不能修改智能体自身的 `HOME`/`CODEX_HOME` 来隔离。
- Rust 编译前需存在 `dist/`；打包始终启用更新包签名，需要配置发布私钥，具体配置见[底层打包命令](docs/zhishu/releases/README.md#打包命令)。CI 后端使用 nextest；本地未安装该扩展时使用上表的 `cargo test`，不要把扩展缺失报告成代码失败。

### 打包、发布与更新

- **唯一操作文档：[智枢客户端下载、打包、发布与更新](docs/zhishu/releases/README.md)。** 涉及发布、签名、安装包、下载清单或更新时先读该文档。
- 正式发布只走 `zws-code/zhishu-ccs` 的 GitHub Actions → 腾讯云 COS/CDN。手动运行或推送专用分支 `codex/cos-validation` 只构建并校验；推 `vX.Y.Z` tag 才上传并切换稳定清单，COS 成功后由独立作业复用同一份 payload 创建 GitHub Release 下载入口。首次正式发布不兼容旧测试客户端更新入口。当前无自有域名，先用广州桶 `zhishu-ccs-release-1252121424` 的 COS 默认 HTTPS 地址直连，CDN 尚未接入。
- 二开旧 SSH 发布工具、服务器脚本和配置示例已删除；原 `release:init/server/build/publish/import/help` 命令已移除。上游 GitHub Release/R2 实现保留，但不在智枢仓库执行；智枢使用独立 Release 作业，仅该作业授予 `contents: write`。
- `pnpm release:check` 校验 COS 配置（不连接云端）；`pnpm test:release` 运行 Node 发布回归；`pnpm test:release-cos` 运行 Python 模拟上传回归。底层 `build` 仅用于本机构建验证。
- GitHub Repository Variables 配置平台与 CDN 地址、公钥及 COS 桶/地域/前缀；更新私钥放 Repository Secrets，COS 凭据可放 `cos-production` Environment Secrets。不提交或输出密钥。
- 正式构建已保存原 payload、上传脚本需要修复时，可用 `resume-cos-release.yml` 恢复：核对原正式 tag/提交/产物来源并再次验签与校验哈希，不重编译、不移动 tag；该工作流的手动运行会实际发布。后台专用分支 `codex/cos-resume` 需提交说明带 `Resume-Release-Run: <原正式run_id>`。
- 历史发布和验签事实见 `docs/zhishu/releases/0.0.1.md`、`0.0.2.md`、`0.0.3.md`；各次 Latest 状态、验收例外仅适用于当时，源码当前为 0.0.3，跨版本实机升级仍按记录待验收。上传器四路并发，`COS_UPLOAD_ACCELERATE` 默认关闭且只读仓库变量（本机环境变量不生效）；仅显式启用时使用已开启的桶全球加速，累计上传读取上限 3 GB/次（含重试），不改变客户端更新地址。
- COS 版本目录不可覆盖，全部文件与签名校验并通过公网检查后才发布稳定清单；禁止降版本或遗漏已发布平台。失败重试复用原产物，不重新编译覆盖同版本。两个清单逐个发布，不宣称对象存储支持跨对象事务。
- 默认 macOS 使用 Developer ID 签名/公证；显式 `adhoc` 模式跳过公证，不能称已公证。Tauri 更新签名始终独立保留。
- Git remote 已于 2026-11-03 统一：`origin` 是智枢 GitHub（`git@github.com:zws-code/zhishu-ccs.git`），`upstream` 是官方 CC Switch（`git@github.com:farion1231/cc-switch.git`），`gitlab` 是内网 GitLab（`http://172.16.32.4:8929/hunanzs/zhishu-ccs.git`）。操作前仍须核对；发布 tag 仅推到 `origin`，不推上游。
- 云端资源与真实平台验收状态以文档和本次实测为准，不以工作流存在推断桶、CDN、证书、Secrets 已配置或安装/升级已验收。

## 4. 主干禁区

### CLI 配置路径、schema 与格式转换

- 为什么：错误的字段、认证形态或整份覆盖会导致 CLI 无法启动，并可能删除用户自己的设置。
- Claude Code：默认 `~/.claude/settings.json`，兼容已有 `~/.claude/claude.json`；供应商字段主要在 `env`，MCP 默认另存 `~/.claude.json` 的 `mcpServers`。
- Codex：默认 `~/.codex/config.toml` 和 `auth.json`；供应商行使用 `{ auth, config }`，其中 `config` 是 TOML 字符串。
- Codex 当前第三方路由投影到智枢独立的 `[model_providers.zhishu]`，Key 写入 `experimental_bearer_token`；上游 4.0.28 起有 ChatGPT 登录时路由/聚合改写为内置 openai 形态（不写选路、顶层 `openai_base_url` 指本地代理），无登录、统一历史开启或行内含内置表达不了的客户端设置时仍写智枢表，任何路径不写 `custom` 表。旧 `custom` 输入仍可解析，但原版表不自动清理，历史桶不批量改写。派生目录为 `zhishu-ccs-model-catalog.json`（上游 4.0.28 起绝对配置目录写绝对指针）；迁移、后台归属和共存边界见 [ADR-0009](docs/zhishu/adr/ADR-0009-product-coexistence.md) 与[共存说明](docs/zhishu/development/coexistence.md)。不要退回仅向 `auth.json.OPENAI_API_KEY` 写 Key 的旧方案。
- Gemini：默认 `~/.gemini/.env` 和 `settings.json`；行结构为 `{ env, config }`，关注 `GEMINI_API_KEY`、`GOOGLE_GEMINI_BASE_URL`、`security.auth.selectedType`、`model.name`。
- WorkBuddy（上游实现 + 共存补丁）：`workbuddy_config::data_dir()` 依次解析设置页目录覆盖（`settings::get_override_dir(&AppType::WorkBuddy)`）、`WORKBUDDY_CONFIG_DIR` 和默认 `~/.workbuddy`，`config_path()` 指向其中的 `models.json`；兼容模型数组和含 `models` 数组的对象。智枢写入的条目用 `zhishuCcsProviderId` 标记归属，原版 CC Switch 的 `ccSwitchProviderId` 条目和无标记的用户条目不接管，`availableModels` 白名单按上游规则维护；同一模型 ID 只能属于一张卡。平台 WorkBuddy 行的 `url` 是完整 `/chat/completions` 地址；平台同步会把旧版智枢（0.0.x）写入、无标记但 `url`/`apiKey` 与当前账号平台供应商一致的条目认领为 `zhishuCcsProviderId`。
- 所有路径必须调用已有路径函数，保留设置覆盖和隔离环境的优先级；不要把上述默认路径硬编码进新逻辑。
- 要改先做什么：读对应 `*_config.rs`、`live/floor.rs`、`live/project/` 和 `live/patch/`，补充格式往返、未知字段保留及金标回归。

### Tauri command 接口契约

- 为什么：命令名、参数大小写、可选值或返回形状改变，会直接破坏现有前端调用。
- 例如 `switch_provider({ app, id })` 返回 `{ warnings, route? }`；不能改成裸布尔值或吞掉非致命警告。
- `get_providers({ app })` 返回供应商映射；`add_provider`、`update_provider`、`delete_provider` 返回布尔值，参数以 `src/lib/api/providers.ts` 为准。
- 要改先做什么：对照前端 wrapper、Rust 签名、Serde 属性及 `generate_handler!`，同步类型、调用方、测试与 mock；保留现有错误形状。

### 备份、恢复、并发与原子写入

- 为什么：配置文件、数据库指针和代理模式必须一致；写到一半失败时，简单恢复整份旧文件可能覆盖 CLI 的新修改。
- 通用引擎的首写备份位于设备目录 `~/.zhishu-ccs/backups/live-first-write/`；`live-state.json` 保存本机模式与 pending，二者不跟随数据库目录覆盖。
- `mode/operation.rs` 在发布前失败时放弃；开始发布后按 pending 前滚恢复，并保留检测到的外部修改。不要统一改成“失败就全量回滚”。
- 平台供应商同步通过 `ProviderService` 复用各工具的配置写入与恢复路径；旧单模型接入命令及其专用 `snapshot.rs` 已移除。不要恢复整库或整个配置目录。
- 平台供应商同步不做同步前检测、确认或备份：外部修改不阻塞同步，同步直接按本机目录数据调和托管供应商；未变化的托管行不改写原生文件，外部编辑因此保留。`zhishu/services/platform_models/sync_report.rs` 在同步前后快照托管供应商与受监测文件哈希，`ProviderSyncReport` 按差值记录增删改与变更文件，失败或部分失败同样留痕。
- 配置修改记录区分供应商数据库变更与实际文件变更；`ProviderSyncReport` 记录增删改、变更文件及备份路径，新同步不再创建 `backups/platform-sync/` 备份，仅历史记录可能带有备份路径，既有入口仍可打开。同步报告不能作为单文件历史还原。
- 聚合模式增删成员写独立的操作摘要记录（`config_history::record_operation_summary`，`ConfigOperationSummary`）：即使只改派生的模型目录（仅记指纹）或文件完全没变也留痕；摘要不是文件级记录，同样不能作为单文件还原。
- 单文件历史还原必须保留路径归属、当前内容、解析和路由模式检查，先保存独立 `config-change-history/restore-backups/` 备份，再走既有原子发布/pending 恢复。清空历史不能删除恢复备份。
- WorkBuddy 由上游 `workbuddy_config` 原子写入整份 `models.json`，不受通用写入引擎的首写备份/pending 保护；二开的局部回滚路径已随二开实现删除。
- 要改先做什么：读实际调用链，保留应用级锁、hash 比较、首写备份和原子发布；覆盖解析失败、写入失败、并发修改及重启恢复。

### API Key、密码与 token 存储

- 为什么：本项目同时使用内存、系统凭据库和明文配置；混淆它们会造成泄漏、丢失登录或退出后凭据残留。
- 普通供应商 Key 随 `settings_config` 以 JSON 文本存入 SQLite，默认数据库为 `~/.zhishu-ccs/cc-switch.db`；生效时还可能写入 CLI 配置，不能宣称统一由 keyring 加密。
- Codex 原生登录需尊重 `cli_auth_credentials_store` 的 `file/keyring/auto/ephemeral` 语义；沿用 `codex_config.rs` 和 `services/provider/codex_direct.rs` 的判断。
- 平台 OAuth2 授权码、PKCE verifier 和 access token 仅在 Rust 中处理；refresh token 默认持久化到系统 keyring，service 为 `com.zhishu.ccswitch.desktop.platform-session`。它们均不返回前端，不进入 localStorage、SQLite、配置导出或云同步；不要恢复为每次重启都需登录的旧实现。
- `platform-session.json` 只保存平台地址、用户 ID、凭据条目 ID 和最后使用时间；位于 Tauri `app_local_data_dir()`。凭据 ID 按存储目录区分，文件使用私密原子写入。
- 按用户要求彻底移除密码登录遗留代码：不再读写或清理旧版密码 keyring service，不再维护登录账号历史。旧版凭据和历史文件保留原处，本次不执行真实数据清理。OAuth2 登录账号由浏览器授权确定，登录页可填写服务器地址，会话仍由独立的 `platform-session` service 恢复。
- 账号密码持久化脚本、macOS 钥匙串读写探针及自有开发签名脚本已删除；Windows/Linux 同样不保留平台密码存储。用户明确保留 OAuth2 自动恢复，`platform-session` 继续通过跨平台 keyring 保存 refresh token；该会话存储不依赖开发签名脚本。
- 平台分组模型 Key 则保存在设备本地按平台地址和用户 ID 分隔的 `platform-catalogs/<账号摘要>.json`（旧单文件 v2 可按归属迁移），应用后还可能在供应商 SQLite 行和 CLI 配置中出现；目录文件使用私密原子写入（Unix 0600），不是 keyring 加密存储，不进入数据库导出或云同步。普通目录摘要不含 Key；只有 `platform_get_catalog_key` 显式查看/复制入口返回单个分组 Key，不得放入前端查询缓存。
- 授权中心另有 `codex_oauth_auth.json`、`copilot_auth.json`、`xai_oauth_auth.json` 文件存储；不要与平台会话的存储/清理规则混用。
- 要改先做什么：列清读取、落盘、备份、退出和删除路径；保留私密文件权限及日志脱敏，验证 keyring 不可用时不会改用明文密码兜底。

### 平台登录与会话恢复

- 为什么：登录、会话恢复与账户切换涉及系统凭据库、本机快照和托管配置；误改可能串号、丢失登录或留下退出后可恢复的凭据。
- 登录 IPC 只保留 `platform_login_oauth({ baseUrl })`，返回 `authenticated`，成功可带 `persistenceWarning`；密码登录、客户端 TOTP 及密码读取 IPC 已移除，取消授权复用 `platform_cancel_login()`。平台未启用 OAuth2 时提示并允许重试配置，不回退密码登录。会话持久化失败可保留本次登录并提示，不能用明文 token/密码兜底。
- `platform_get_account({ active })` 返回 `{ baseUrl, user: { id, email, username, role, balance } }` 或 `null`；平台错误保持 `{ code, message }`。前端按页面可见性传 `active`，后端还检查主窗口可见且未最小化；后台检查不延长闲置期限。
- 重启从 keyring 恢复 refresh token，向平台刷新并验证账户；连续超过七天未使用、确认凭据失效或用户身份变化时清除会话。401 按现有路径刷新，轮换结果先保存再继续请求；暂时断网或凭据库故障保留可重试状态。
- `PlatformAuthContext` 每分钟及窗口重新可见、网络恢复时查询账户。已有账户遇到暂时网络错误仍可使用本地功能；启动恢复失败进入 `recoveryPending` 重试页，可主动退出后重新登录，但没有未验证的离线入口。
- 配置及会话 HTTP 路径使用 `/api/zhishu/v1/client` 前缀：`/config`、`/account`、`/auth/refresh`、`/auth/logout`；OAuth2 授权码交换使用 `/api/zhishu/v1/oauth/token`。客户端白名单不再接受密码登录和 TOTP 路径。OAuth2 授权与订阅网页地址来自 config；缺少 refresh token 时明确提示不能自动续期，不复用旧账号令牌。人机验证、密码及 TOTP 在平台网页完成，不绕过平台验证。
- 普通主动退出先失效本机会话指针并清理会话 keyring，再尽力撤销服务端 refresh token，同时清理前端查询缓存；保留本机目录、供应商数据库和工具配置中的 API Key，不改写原生配置。退出后平台目录与 Key 查看/同步仍需登录并校验账户归属；同账号重新登录可继续使用本机目录。
- 显式「退出并清除此账号本机数据」调用 `platform_logout_and_clear_account({ baseUrl, userId })`：操作锁内校验当前身份，复用全应用安全供应商删除，再清理账号目录，最后退出会话。不处理旧版登录历史及密码凭据；相关兼容和管理代码已按用户要求删除。部分失败仍退出并用可关闭弹窗展示逐项报告；无安全备用项保留。其他账号、自建项、授权中心账号、配置修改记录和恢复备份保留，不撤销共享模型 Key。IPC 验证前失败不宣称已退出。实现与迁移见 ADR-0005；不是多会话登录或安全擦除。
- 要改先做什么：核对 `platform_auth.rs`、`platform_oauth.rs`、`platform_session.rs`、门禁和 Context；覆盖重启恢复、轮换后断网、凭据库故障、七天边界、OAuth2 授权/取消、切换账号、主动退出与迟到响应。

### 平台基础数据与供应商同步

- 为什么：平台拉取会管理服务端 Key，本地同步会写供应商和工具配置；两阶段副作用不同，不能把按钮重新合并为隐式联网与自动应用。
- 平台层：`platform_sync_catalog()` 仅通过 `POST /api/zhishu/v1/client/access` 获取授权分组、专用 Key、模型、连接与额度，保存版本 2 的账号独立目录文件；旧单文件 v2 可按归属迁移，v1 不迁移字段或接管凭证，需重新同步。客户端不管理 Key 生命周期，私密原子保存快照，返回目录摘要；不修改 Agent 供应商。整体拉取失败保留上一快照，分组失败保留失败标记。
- 本地层：`platform_get_catalog()` 返回当前账户本机摘要或 `null`；`platform_sync_providers({ agent })` 只从本机目录生成指定工具的供应商，不发平台请求、不创建/撤销 Key，也不触发平台额度刷新，且不做同步前检测或覆盖确认。登录/恢复不自动调用；「接入到工具」向导用只读 `platform_preview_group_options({ agent })` 列出模式应用可用的分组（默认当前托管分组，否则目录首项），用户确认后对所选应用调用同步命令，再按所选直连/路由/聚合方式接入（聚合仅 Claude、Codex、Claude Desktop）；累加式应用不选分组，加入该应用的全部平台供应商。缺快照或旧版本快照返回 `CATALOG_REQUIRED`，需先同步平台数据；格式损坏或目录项凭证明文为空返回 `CATALOG_STORE`。客户端已移除旧显式凭证清理分支，不再生成清理状态。
- 应用页右上角「更多」中的「一键删除平台供应商」调用 `platform_delete_providers({ agent, baseUrl, userId })`，删除当前应用、当前账户的平台托管行；「平台基础数据」页面的同名按钮传 `agent: null`，遍历全部已支持应用（含未显示应用），返回总计及逐应用 `apps` 结果，单个应用失败不阻塞其他应用。复用操作锁和 `ProviderService`，无安全备用项的当前供应商保留并提示。该操作不依赖平台目录、不联网、不改平台目录、不撤销服务端 Key，部分失败也记录 `platform_delete` 报告；后续同步可重新添加供应商。
- 同步返回 `{ added, removed, skipped, warnings }`，另有可选 `updated`、`nativeFilesChanged`。部分成功仍需展示 warnings。供应商行有变化不代表原生配置文件已变化。
- 目录摘要为 `{ baseUrl, userId, syncedAt, groups, warnings }`，`syncedAt` 为 Unix 毫秒，模型展示字段使用白名单。`platform_get_catalog_key({ baseUrl, userId, groupId })` 只读本机单个 Key，并校验当前身份、快照归属及分组；查看详情不触发同步。
- 平台层只调用客户端专用 API。共享 Key 唯一来源为 `/access`，客户端不做分组前缀授权推断、Key 命名查找/创建/替换/删除，也不请求独立模型目录或旧 credentials 回退。登录 JWT 与模型 Key 分离。
- 专用 Key 的授权、共享与生命周期由服务端管理；客户端删除 Provider 或退出不能删除 Key。额度与 `keyAvailable` 独立展示；服务端仍返回的过期/暂停订阅和目录失败组保留本地项，成功快照中消失的分组按撤销授权协调。
- 协调和清理保留 `meta.platformManaged` 的来源、用户、分组与订阅类型判断；不修改本地自建项和其他账号项。一般不主动切换当前供应商；删除当前项需要先找到安全备用项，否则保留并提示。刷新模型目录时保留未知字段、未报告参数和用户选择，目录失败不能当作空列表删除。
- 当前前后端平台白名单为 `claude`、`claude-desktop`、`codex`、`gemini`、`grokbuild`、`opencode`、`openclaw`、`hermes`、`pi`、`workbuddy`、`mcode`、`kimi`、`dsh`；`agy` 尚不在其中。新增应用必须同时核对 `zhishu/integrations/ccswitch/platform_models.rs::AGENTS` 和 `src/zhishu/models/platformConfig.ts::PLATFORM_SYNC_APPS`，一致性回归见 `tests/zhishu/config/platformConfig.test.ts`。
- 订阅额度通过 `platform_get_subscription_usage` 在 Rust 中只读 `/api/zhishu/v1/client/usage/summary`，返回账户隔离的 `{ baseUrl, userId, syncedAt, balance, groups }`，按分组保留全部订阅；前端按账户缓存、五分钟刷新。过期、暂停、进度缺失及查询失败不能显示为不限量或退回钱包余额。
- 要改先做什么：核对 `APPLY_LOCK`、本地身份校验、目录解析与存储、`sync_report`、局部恢复及前端缓存失效；用模拟响应和临时目录验证两阶段互不越界。

## 5. 可以放心改的叶子区域

- React 组件布局、样式、图标摆放、文案和纯展示格式，可在不改变数据语义、交互入口及可访问性的前提下局部修改。
- 纯函数提取、重复展示代码合并和局部命名调整，可在输入输出保持一致且类型检查通过时进行。
- 表单序列化、供应商 ID、query key、登录门禁、配置编辑器和同步按钮行为涉及契约，不因位于组件目录就视为叶子区域。

## 6. 代码约定

- 页面导航沿用 `App.tsx` 与 `lib/navigation.ts` 的状态模型；局部 UI 使用 React state，平台账户态使用 `PlatformAuthContext`。
- 后端数据沿用 TanStack Query；供应商缓存键包含应用 ID，例如 `["providers", appId]`。平台目录键为 `["platformCatalog", baseUrl, userId]`，订阅额度键也包含平台地址和用户 ID；跨账户不得复用数据，退出后的迟到响应不得重建已清空的缓存。
- mutation 后按实际副作用失效缓存：本地供应商同步刷新对应应用列表、相关原生配置/代理状态和 `configChangeHistory`，不刷新 `platformUsage`；平台目录更新只更新对应账户的目录查询。沿用调用方现有范围，不用全局失效把本地同步变成隐式平台请求。
- 上游 IPC 封装在 `src/lib/api/`，自有 IPC 位于 `src/zhishu/api/` 或对应功能子目录，再由 query/hook 调用；平台 HTTP 认证和供应商协调继续由 Rust 处理。
- 普通错误按现有场景使用 `extractErrorMessage` 和国际化兜底；平台错误使用 `platformAuthError`，不展示任意 IPC 异常或服务端原始响应。
- 通用通知使用 `src/lib/toast.ts` 的去重封装；用户文案使用 i18n，修改共享翻译键时检查 `zh`、`zh-TW`、`en`、`ja`、`tr`、`ko`、`ru`、`de`。
- Rust 业务层沿用 `Result<T, AppError>`，通过 `?` 传播并附带路径/上下文；上游 command 多数直接返回可序列化的 `AppError`，平台 command 保留 `PlatformAuthError`，既有智枢兼容入口按原契约处理。
- Rust 使用 `log`；前端已有 `reportFrontendError`、`logFrontendInfo` 和 Tauri 日志插件。平台 HTTP 诊断沿用 `platform_http_log::RequestLog`，先脱敏再截断，只记录可解析的安全摘要；不直接记录密码、token、完整认证头、原始响应或含 Key 的配置。
- 新 command 流程：实现 `#[tauri::command]` → 在 `commands/mod.rs` 声明/导出 → 加入 `lib.rs` 的 `generate_handler!` → 添加前端 wrapper、类型及相关测试。
- 只有 `#[tauri::command]` 标记不代表已暴露；新增共享状态还需在启动阶段注册，参数命名按现有 camelCase IPC 约定核对。

## 7. 改动后的验证清单

- [ ] 前端代码改动通过 `pnpm typecheck`；按改动范围完成格式检查、相关测试和构建，并记录未执行项。仅文档改动核对引用路径、命令和代码事实，不把未运行的检查写成通过。
- [ ] 写入后的 JSON/TOML/YAML/.env 可被对应解析器读取；用户无关字段、注释及文件权限符合该适配器的既有约定。
- [ ] 在隔离配置下切换供应商后，实际启动受影响 CLI，验证地址、模型及认证；缺少运行环境时明确记录未验证。
- [ ] 配置写入改动验证备份存在，并覆盖写入失败、并发编辑、恢复或回滚失败；不能仅验证成功切换。
- [ ] 平台会话覆盖重启恢复、七天闲置边界、后台不续期、刷新令牌轮换、keyring 故障和退出后不再恢复；401 尝试刷新，确认失效后返回登录页，临时错误不误清账户态。
- [ ] 启动恢复失败有重试入口；仍无未登录离线进入主界面的入口，不能把 `recoveryPending` 描述为离线模式。
- [ ] 平台目录刷新不写 Agent 配置；Agent 同步不发平台请求、不新建/撤销 Key、不刷新额度；缺快照或凭证已清理时提示先同步平台数据。
- [ ] 覆盖首次已有配置、外部编辑、正常内部切换和部分失败；同步不做检测与确认，外部修改不阻塞同步，报告准确区分数据库与原生文件变化，部分失败同样留痕。
- [ ] 同步超时或部分失败能提示并重试，不阻塞已登录状态下的本地供应商使用；失败分组、过期/暂停订阅、本地自建项及其他账号项不误删。
- [ ] 普通退出后保留目录、供应商和工具配置中的 API Key，登录会话不可恢复；未登录不能经平台接口查看或同步 Key，同账号重新登录可复用目录。验证账号独立快照、旧 v2 迁移、v1 拒绝、前端缓存清理及迟到响应隔离；清理退出须覆盖其他账号保护、部分失败、安全保留项与 keyring 清理失败。
- [ ] command 改动同时验证前端参数/返回类型、Rust 序列化和 mock；新应用另测原生配置样例及平台白名单边界。

相关回归入口：`tests/zhishu/lib/platformAuth.test.ts`、`platformModels.test.ts`，`tests/zhishu/components/PlatformLogin.test.tsx`、`PlatformCatalogPage.test.tsx`、`PlatformConnectButton.test.tsx`、`PlatformUsageFooter.test.tsx`、`ConfigChangeHistory.test.tsx`；后端见 `src-tauri/src/zhishu/services/platform_auth.rs`、`platform_models/` 和 `src-tauri/src/zhishu/storage/` 对应实现的同文件测试。

## 8. 智能体工作纪律

- 先读相关实现、调用方和测试，再修改；开始前检查工作区，保留用户已有未提交改动。
- **禁止删除上游代码**：品牌、数据目录和功能扩展可以做必要适配，但必须保留上游文件、组件、函数、类型、API、兼容入口及其依赖；不得以未使用、冗余、重构或清理为由删除。整理提交时发现既有的上游清理删除，应恢复后验证，不能直接压入新历史。品牌相关文件改名须保留对应实现，不视为删除功能。
- 2026-11-21 的 v4.0.37 同步已获用户明确允许采纳官方未使用代码删除，同时保留智枢所需兼容；仅限本次范围，见 [ADR-0015](docs/zhishu/adr/ADR-0015-merge-4.0.37.md)（主线记录；本分支 2026-11-24 合并 v4.0.40 时按同一结论对齐主线取舍），不改变其他任务的一般禁止删除要求。
- 2026-12-02的v4.0.47同步已获用户明确允许采用本轮官方删除、保留智枢兼容，见[ADR-0019](docs/zhishu/adr/ADR-0019-merge-4.0.47.md)；仅限本轮官方范围，不授权删除真实用户数据或未来任意清理。2026-12-08的v4.0.50同步官方未删除文件，不涉及新的删除授权，见[ADR-0020](docs/zhishu/adr/ADR-0020-merge-4.0.50.md)。2026-12-11的v4.0.52同步同样无官方删除，见[ADR-0021](docs/zhishu/adr/ADR-0021-merge-4.0.52.md)。2026-12-18的v4.0.57同步官方删除了3张赞助商图片与3个旧官方账号表单组件，但未获用户删除授权，已按本节要求恢复保留，见[ADR-0022](docs/zhishu/adr/ADR-0022-merge-4.0.57.md)。2026-12-29的v4.0.65同步官方删除了51个文件（46张图标、3张赞助商图、1张提取图标与`services/config.rs`），同样未获用户删除授权，已按本节要求恢复保留，见[ADR-0023](docs/zhishu/adr/ADR-0023-merge-4.0.65.md)。
- 每次变更只解决一个明确问题，小步提交；不要把无关格式化、重命名或用户改动混入提交。
- 不手改 `dist/`、`src-tauri/target/` 等构建产物；锁文件随依赖工具更新，金标快照通过测试提供的更新入口生成并逐项审查。
- 改 Tauri command 必须同步前后端契约、注册、类型和测试，不以“前端暂时没报错”替代验证。
- 涉及配置文件写入必须保留原始备份及既有恢复路径；新路径缺少备份时先补齐，禁止直接覆盖真实用户配置试验。
- 测试使用隔离目录；不要通过修改 `HOME` 或 `CODEX_HOME` 来挪用当前智能体/用户的工作环境，也不要删除 pending、备份来掩盖失败。
- 根目录 `AGENTS.md` 已被 Git 跟踪，虽然 `.gitignore` 仍有同名规则；修改会正常进入 diff，不要再当成仅本机未跟踪文件。当前 `origin` 指向智枢 GitHub，`upstream` 指向官方，`gitlab` 指向内网 GitLab；推送/发布前核对目标 remote 及 push URL，正式发布只使用 `origin`。当前 `ccs-dev` 跟踪 `origin/ccs-dev`，`main` 仍跟踪 `upstream/main`；操作前核对实际跟踪关系和分歧，不得把旧 `main` 当作产品主线。

## 待人工确认项

- 截至2026-12-29，当前产品ccs-dev已合入官方v4.0.65 / `ce808d425fad3a4bc1fecab286e06749cb2ff9c8`（tag对象`47121b63`），产品0.0.15、schema 32，见代码基线、ADR-0023及同步报告。官方删除的51个文件本轮未采纳、已恢复保留。WorkBuddy已使用上游实现及共存/旧条目认领补丁；不恢复旧二开Adapter。CodeBuddy、ZCode、Qoder、Copilot、Step Code与agy没有加入平台同步白名单。Codex保留现有内置openai/智枢zhishu投影和归属边界，不写custom表。
- 当前登录失效返回登录页，恢复暂时失败进入重试页；未实现未经验证的离线入口。若改变产品策略须另行确认与评审。
- 客户端协议以 `docs/zhishu/api/client-api.md` 和 ADR-0004 为准；真实多设备共享 Key、系统凭据库和 CLI 端到端验收仍待执行。
- TODO：补充上游 WorkBuddy 实现下真实 `models.json` 与平台同步的运行验收，包括旧版智枢未标记条目的认领、与原版 CC Switch（`ccSwitchProviderId`）共用同一 `models.json` 时的同名模型冲突；平台同步已实现，不能再列为尚未接入。
- TODO：补充 macOS、Windows、Linux 上系统凭据库与七天会话恢复的实际验收记录；已有模拟测试不替代真实系统、断网和重启验证。
