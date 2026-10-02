# Roadmap — 路线图与当前进展

## 1. 项目参数

| 项 | 值 |
|---|---|
| 项目名 / 编号 | CATs（Computer-Assisted Translation）/ `CATs-2026-001` |
| 起止 | 2026-08-25 ~ 2027-12-31 |
| 团队规模 | 峰值 9.5 人 / 均值 8.6 人 |
| 预算 | 138 人月（按 ¥5 万/人月折算 ¥8,335,000） |
| 治理 | PM + Sponsor + CAB |
| 仓库 | https://github.com/UlyssesLeoLee/CATs |

## 2. 里程碑

| ID | 里程碑 | 日期 | 关键 Gate |
|---|---|---|---|
| M0 | 立项决议 | 2026-08-25 | Charter / 计划书批准 |
| M1-S0 | Sprint 0 | 2026-09-10 | 开发环境 + CI |
| M1-S3 | Sprint 3 | 2026-12-15 | 15 服务 + API |

**三阶段窗口**：M1 = 2026-09 ~ 11，M2 = 2026-12 ~ 2027-Q1，M3 = 2027-Q1 ~ Q2。

**当前所处阶段**：**M1（M1/M2/M3 三阶段中的第一个）**，具体在 **M1 Sprint 2**；Sprint 1 已复盘，Sprint 3 尚未启动。

## 3. M0 脚手架（已完成）

2026-08-25 立项，commit `855fb59`「M0 monorepo scaffold」建立 18 个微服务的 Cargo workspace。

M0 阶段的强约束（写在根 `README.md`）：

1. 不写业务逻辑（仅脚手架 + 占位 + 路径）
2. 无 `unsafe` —— workspace 设 `rust.unsafe_code = "forbid"`
3. 不引入新 crate 依赖
4. 不写 SQL / 迁移
5. 不写死编码（端口 / 路径全走 env var）
6. `proto/` `api/` `doc/` 文件不动

## 4. Sprint 1（2026-08-31 ~ 2026-09-27）

启动会 10 项决议的落地状态：

| # | 决议 | 状态 |
|---|---|---|
| 1 | 接口设计 v2.0+2 + OpenAPI v1.0.1 + proto v1.0.1 | ✅ 完成 |
| 2 | 模块设计 v2.2（提前 12 天）+ T-04 EXPLAIN 复核 | ✅ 完成 |
| 3 | Sprint 1 窗口 4 周 | 🟡 12 天临时复盘落地 |
| 4 | RACI SLA 24 h，决议 1–10 责任人明确 | ✅ 完成 |
| 5 | token-OLU 框架 v0.1 | ✅ 完成（逾期） |
| 6 | SRE 独立估算 v1.0（T-05 unblock） | ✅ 完成（逾期） |
| 7 | user-service schema 3 字段补全 | ✅ 完成 |
| 8 | OI-6 跨项目同步 | ✅ 完成 |
| 9 | Sprint 复盘模板 + 概要模板 | ✅ 完成（逾期 7 天） |
| 10 | Kafka 物理发布 + 错误码表闭环 | 🟡 设计落地，K3s 阶段二待 |

**决议完成度 95%（9.5 / 10）**。

## 5. Sprint 2

| 段落 | commit 数 |
|---|---|
| Sprint 2 W3-W4（6 个 worktree） | 30 |
| Sprint 2 100% Final | 20 |
| 合计 | **50** |

W3-W4 的 worktree 拆分：

| Worktree | 分支 | commit | 关键交付 |
|---|---|---|---|
| `wt-mvp-app` | `feat/mvp-app` | 7 | Tauri 2.x 客户端壳 + BFF 6 endpoints + offline SQLite |
| `wt-mvp-backend` | `feat/mvp-backend` | 6 | common error + project/task/file/notification/report |
| `wt-mvp-data` | `feat/mvp-data` | 3 | 8 个 service migrations + PG18 docker-compose |
| `wt-mvp-aigw` | `feat/mvp-aigw` | 4 | 4 个 mock provider + router + quota + retry + compliance |
| `wt-mvp-sre` | `feat/mvp-sre` | 4 | namespaces + PG + Kafka + Envoy + SCOPE |
| `wt-mvp-docs` | `feat/mvp-docs` | 6 | 5 篇 MVP 商业版 doc |

W3-W4 的代码行数影响约 19,340 行。

## 6. MVP 商业产品标准 9/9 验收

| 验收项 | 状态 | 证据 |
|---|---|---|
| Tauri 桌面客户端 | ✅ | 7 commit + 3 路由 + offline |
| 8 核心服务 + translation-core + AI GW | ✅ | 9 个 service crate + translation-core 完整 |
| BFF 6 endpoints | ✅ | cats-bff 完整 |
| 数据库 v2.0 DDL + EXPLAIN v1.1 | ✅ | 8 migrations + T-04 v1.1，5 条 query < 1 ms |
| 监控告警 8 规则 | ✅ | `alertmanager-rules.yaml` |
| 部署 + GitOps | ✅ | k3s + kustomize + argocd |
| 5 篇 MVP 商业版 doc | ✅ | `doc/05-其他/MVP商业版/` |
| 8 域 RBAC 集成 | ✅ | `cats-rbac` + 各 service 集成 |
| 离线模式 | ✅ | SQLite + offline queue |

> **重要限定**：这份 9/9 是「代码就绪」层面的验收。同一份文档的结论是「MVP 代码 100%，数据层 100%，**binary 0%**（rustc 1.98 metadata bug）」。详见 [Known Issues](/Known-Issues) §1。

## 7. Sprint 3 待办（已声明的开放缺口）

| 项 | 性质 | 估算 |
|---|---|---|
| 真实 AI provider 接 OpenAI / Anthropic | 🔴 P0 | 5 天 |
| `cargo check --workspace` 真实跨 crate 校验 | 🔴 P0 | 1 天 |
| 真实 secret 注入（Vault） | 🟡 P1 | 2 天 |
| translation-core 接真 project_db + pgvector 嵌入 | 🟡 P1 | 3 天 |
| 真 mTLS 服务间通信（per ADR-009） | 🟡 P1 | 5 天 |
| UI/UX 4 原则实施 | 🟡 P1 | 5 天 |
| RLS 多租户隔离 | ⚠️ | 留 V2 |

Sprint 3 建议节奏：W1 = 真 AI provider + 真 secret + cargo check；W2 = 真 mTLS + e2e（5 user 模拟）。

## 8. 功能需求 F01–F11

出自 `doc/01-需求/需求规格说明/CATs_需求规格说明书_v2.0.md`。

| ID | 名称 | 承接微服务 / 模块 | 测试设计项 |
|---|---|---|---|
| F01 | 多租户与工作空间管理 | `auth-service`、`user-service` | TS-01 |
| F02 | 极简客户端与通用输入采集 | Tauri 客户端、`ingestion-service` | TS-02 |
| F03 | 确定性 TM 与术语优先匹配 | `translation-core`、`project-service` | TS-03 |
| F04 | AI 多模型协同与合规网关 | `translation-core`、AI Gateway | TS-04 |
| F05 | 音视频 ASR 与时间轴字幕流水线 | `asr-service`、`subtitle-service` | TS-05 |
| F06 | 复杂 PDF 版面保留与 OCR 引擎 | `ocr-service`、`render-writer-service` | TS-06 |
| F07 | 办公文档全格式转换与写回 | `office-converter-service`、`render-writer-service` | TS-07 |
| F08 | 游戏本地化多引擎深度适配 | `game-localization-service` | TS-08 |
| F09 | 智能质量校验体系 | `translation-core`（QA 模块） | TS-09 |
| F10 | 交付物渲染与导出 | `render-writer-service`、`file-service` | TS-10 |
| F11 | 配额控制、审计与运维管理 | `report-service`、`audit-service`、admin-console | TS-11 |

> 需求规格书 v2.0 **不携带优先级字段，也没有逐功能的验收标准**。相对地，历史基线 OFCAT 需求定义书是带优先级的。

## 9. 术语

| 术语 | 含义 |
|---|---|
| CAT | Computer-Assisted Translation，计算机辅助翻译 |
| TM | Translation Memory，翻译记忆库 |
| TB | Termbase，术语库 |
| ASR | Automatic Speech Recognition，语音转文本 |
| OCR | Optical Character Recognition，光学字符识别与版面结构还原 |
| Tag Protection | 标签与占位符保护机制 |
| Fail-Closed | 合规阻断：敏感数据路由失败时直接拒绝上云，杜绝降级泄密 |

## 10. 进展数字的口径冲突

同一时间点附近的三份文档给出**三个不同的完成度**：

| 完成度 | 出处 |
|---|---|
| **28%** | 某进展文档 |
| **65%** | 另一份进展文档 |
| **100%** | Sprint2 FINAL 完成度报告（按「代码就绪」口径） |

另有「守门合规 12 维」一处写 11/12、另一处写 12/12。

> 本 wiki 采用**可核验的口径**：以代码实况（crate 数、端口、迁移文件、CI 配置）为准，其余进展数字标注冲突而不合并。详见 [Known Issues](/Known-Issues)。

## 相关页面

- [Architecture](/Architecture) — 系统全貌
- [Governance](/Governance) — 评审与决策链
- [Known Issues](/Known-Issues) — 口径冲突全表
