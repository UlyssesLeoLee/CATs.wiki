# Documentation — 文档库索引

> 完整设计文档都在仓库的 `doc/` 目录。本页是导航地图，内容不重复。

## 目录结构

```
doc/
├── 01-需求/           # 需求输入与规格说明
├── 02-基础设计/        # 架构设计、技术选型、UI/UX、ADR
├── 03-详细设计/        # 模块设计、接口设计、数据库设计、类图、画图、逻辑
├── 04-测试/           # 测试设计、ST、UAT
└── 05-其他/           # 运维手册、评审记录、迁移、管理台账、模板
```

## 核心有效文档（当前基线）

| 阶段 | 文档 | 本 wiki 对应页 |
|---|---|---|
| 需求规格 | `01-需求/需求规格说明/CATs_需求规格说明书_v2.0.md` | [Roadmap](/Roadmap) §8 |
| 转型与命名 | `02-基础设计/架构设计/CATs_命名变更说明.md` | — |
| 基础架构 | `02-基础设计/架构设计/CATs_微服务架构设计书_v1.0.md` | [Architecture](/Architecture) |
| 部署与运维设计 | `02-基础设计/架构设计/CATs_可热插拔部署与运维设计_v1.0.md` | [Deployment](/Deployment) |
| 技术选型 | `02-基础设计/技术选型/CATs_技术选型书_v2.0.md` | [Technology Baseline](/Technology-Baseline) |
| Rust 选型 | `02-基础设计/技术选型/CATs_Rust技术选型书_v1.0.md` | [Technology Baseline](/Technology-Baseline) §4 |
| 技术基线 | `02-基础设计/技术选型/CATs_技术基线_v1.0.md` | [Technology Baseline](/Technology-Baseline) |
| UI/UX | `02-基础设计/UI/CATs_UI-UX设计书_v1.0.md` | — |
| 架构决策（10 份） | `02-基础设计/决策/CATs_ADR-001..010` | [Governance](/Governance) §3 |
| 模块设计 | `03-详细设计/模块设计/CATs_模块设计书_v2.0.md` | [Services](/Services) |
| 游戏本地化 | `03-详细设计/模块设计/CATs_游戏本地化模块设计书_v1.0.md` | [Game Localization](/Game-Localization) |
| 接口设计 | `03-详细设计/接口设计/CATs_接口设计书_v2.0.md` | [API Reference](/API-Reference) |
| 数据库设计 | `03-详细设计/数据库设计/CATs_数据库设计书_v2.0.md` | [Data Model](/Data-Model) |
| 类图 | `03-详细设计/类图/CATs_类图_v1.0.md` | — |
| 画图 | `03-详细设计/画图/CATs_画图_v1.0.md` | — |
| SQL 集萃 | `03-详细设计/SQL/CATs_SQL集萃_v1.0.md` | [Data Model](/Data-Model) |
| 逻辑设计 | `03-详细设计/逻辑/CATs_ロジック設計書_v1.0.md` | — |
| 测试设计 | `04-测试/测试设计书/CATs_测试设计书_v1.0.md` | [Testing](/Testing) |
| 运用手册 | `05-其他/运维/CATs_运用マニュアル_v1.0.md` | [Deployment](/Deployment) §9–13 |
| 保守手册 | `05-其他/运维/CATs_保守マニュアル_v1.0.md` | [Deployment](/Deployment) |
| 事故对应 | `05-其他/运维/CATs_インシデント対応プレイブック_v1.0.md` | [FAQ](/FAQ) |
| 容量管理计划 | `05-其他/运维/CATs_キャパシティ管理計画_v1.0.md` | [Deployment](/Deployment) §14 |
| 询问 FAQ | `05-其他/运维/CATs_問い合わせ対応FAQ_v1.0.md` | [FAQ](/FAQ) |
| 迁移设计 | `05-其他/迁移/CATs_迁移设计书_v1.0.md` | [Roadmap](/Roadmap) |
| 工作流 | `05-其他/CATs_工作流文档_v1.0.md` | [Governance](/Governance) |
| 项目管理计划 | `05-其他/管理/CATs_项目管理计划书_v1.0.md` | [Roadmap](/Roadmap) §1 |
| 错误码表 | `05-其他/管理/CATs_错误码表_v1.0.md` / `v1.0.1` | [API Reference](/API-Reference) §6 |
| 权限矩阵 | `05-其他/安全/CATs_权限矩阵_v1.0.md` | [Governance](/Governance) §6 |
| 技术选型决议 | `05-其他/管理/CATs_技术选型决议_v1.0.md` | [Governance](/Governance) |
| 成果物管理台账 | `05-其他/管理/CATs_成果物管理台帳_v1.0.md` | — |
| 工数管理表 | `05-其他/管理/CATs_工数管理表_v1.0.md` | — |

## 历史基线文档（OFCAT 单机原型阶段）

这些文档作为从单机 OFCAT 到微服务 CATs SaaS 演进的**设计与算法溯源**保留，**不作为当前实现依据**：

- `01-需求/需求规格说明/OFCAT_需求定义书_v1.1.md`
- `02-基础设计/架构设计/OFCAT_基础设计书_v1.0.md`
- `02-基础设计/技术选型/OFCAT_技术选型书_v1.0.md`
- `03-详细设计/模块设计/OFCAT_模块设计书_v1.0.md`
- `03-详细设计/数据库设计/OFCAT_数据库设计书_v1.0.md`
- `01-需求/原始需求/CATs_AsIs系统构成图_v1.0.md`
- `01-需求/原始需求/CATs_AsIs业务流程图_v1.0.md`
- `01-需求/原始需求/20260625-初版构想-AI增强型CAT浏览器工作台.md`

> OFCAT 需求定义书**带优先级字段**，当前的 CATs 需求规格书 v2.0 不带 —— 两份文档的可追溯粒度不同。

## 文档编写与维护约定

出自 `doc/README.md` §4：

1. **格式规范**：正文用 Markdown，表格与列表严格对齐；需要可筛选数据时由 `_build/build_*.py` 统一生成配套 `.xlsx` 工作簿。
2. **图表规范**：推荐用 Mermaid 代码块内嵌流程图、时序图与状态机。
3. **元数据要求**：每篇正式文档顶部必须包含标准元数据表格 —— 文档编号、文档名、版本、创建日、作者、状态、密级、上游 / 下游文档、修订履历、审批栏。

## 仓库中的其他文档

| 路径 | 内容 |
|---|---|
| `README.md` | 项目主入口（注意：crate 数量一节已过期，见 [Known Issues](/Known-Issues)） |
| `V1.1-PLAN.md` | v1.1 计划与进展 |
| `docs/reports/` | DDD Review、EXPLAIN Review、分支审计、GAP 审计等评审报告 |
| `deploy/MVP_BACKEND_RUNBOOK.md` | MVP 后端运行手册 |
| `deploy/BACKEND_STATUS_v0.1.md` | MVP 后端启动状态最终报告（含编译阻塞的诚实披露） |
| `deploy/kafka-physical-publish-design.md` | Kafka 物理发布设计 |
| `crates/*/README.md` | 19 个 crate 各自的说明（`cats-ai-gateway` 暂无 README） |

## 相关页面

- [Home](/Home) — 项目总览
- [Governance](/Governance) — 编号约定与评审链
- [Known Issues](/Known-Issues) — 文档与代码不一致处
