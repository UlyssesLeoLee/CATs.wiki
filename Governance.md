# Governance — 决策记录与治理

## 1. 评审与批准链

| 阶段 | Gate 文档 | 编号 | 触发条件 |
|---|---|---|---|
| 要件评审 RD Review | `CATs_要件评审纪要_v1.0.md` | CATs-RD-002 | 跨部门要件评审 |
| 要件承認 · 基线化 | `CATs_要件承認決議書_v1.0.md` | CATs-RD-001 | 正式批准要件作为基线 |
| BD Review（基本设计） | `CATs_BD评审纪要_v1.0.md` | CATs-BD-RV-001 | 评审通过 → 进入详细设计 |
| DD Review（详细设计） | `CATs_DD评审纪要_v1.0.md` | CATs-DD-RV-001 | 评审通过 → 进入实现 |
| CAB（变更控制委员会） | `CATs_CAB-001_B0.0_初始基线决议书_v1.0.md` | CATs-CAB-001 | 基线升版 / 变更批准 |
| DDD Review（6 角色代码评审） | `docs/reports/DDD-REVIEW-M1-Sprint1-001.md` | CATs-REV-DDD-001 | 21 commit × 7 维 = 147 检查项 |
| DBA 评审 | `docs/reports/T04-EXPLAIN-REVIEW-v1.0.md` | CATs-DBA-EXPLAIN-001 | SQL 执行计划复核 |
| Go/No-Go | 模板 `CATs_GoNoGo决议书テンプレート_v1.0.md` | — | 发布判定 |
| GoLive | 模板 `CATs_GoLive决议书テンプレート_v1.0.md` | — | 正式上线 |
| 検収（验收） | — | — | 客户正式验收 |
| 完了判定 | — | — | 项目完成判定 |

## 2. CAB

**组成**：PM（召集人）+ 架构师 + BA + QA + SRE + DBA + 客户代表
**频度**：月度例会 + 紧急会议
**决策规则**：6/7 多数通过；**客户方对业务 / 合同事项有 1 票否决权**

**变更流程**：

```
变更请求（CR）→ 影响分析（IA）→ CAB 评审 → 批准/拒绝/暂缓
                                          ↓
                                   基线更新（Baseline +1）
```

### 2.1 CAB-001（当前唯一已批准的治理记录）

| 字段 | 值 |
|---|---|
| 决议号 | CAB-001 |
| 主题 | CATs v1.0 技术基线升 **B0.0 初始基线** |
| 决议日 | 2026-08-27 16:33 JST |
| 状态 | **已批准（生效）** |
| 季度评估窗口 | W1 = 2026-11 |

**后续升版规则**：

| 版本 | 含义 | 批准层级 |
|---|---|---|
| B0.1 / B0.x | 文档级增量变更 | CAB 批准 |
| B1.0 | 重大基线（需求 / 架构重大变更） | CAB 重大级批准 |
| B2.0+ | 主版本变更 | Sponsor 批准 |

**M1 启动条件检查表**（CAB-001 时点）：
✅ 评审会通过 · ✅ RBAC 矩阵已建 · ✅ 迁移设计书已建 · ✅ 8 逻辑库 + 8 user 已建 · ✅ auth-service endpoint 实装（16/16 测试 pass） · 🟡 端到端 e2e 测试 · 🟡 rdkafka 验证

## 3. 架构决策记录（ADR）

`doc/02-基础设计/决策/` 下共 10 份 ADR，全部标记「已接受」（2026-08-26）。

| ADR | 标题 | 决策 | 被否决的方案 |
|---|---|---|---|
| ADR-001 | 微服务架构选型 | 采用微服务（15 服务 + 4 共享库） | 单体（扩展粒度粗 / 单点）、Serverless Fn（冷启动 / 不适合长连接） |
| ADR-002 | 服务间通信协议 | gRPC (proto3) + 异步 Kafka + BFF 转 REST/JSON | REST+JSON（体积大 / 无强类型）、GraphQL（N+1） |
| ADR-003 | 数据存储与检索 | PG 中心化 + 多专用存储分层；pgvector HNSW 同库 | Milvus / Weaviate / Qdrant（制造第二权威源）、Elasticsearch（集群成本） |
| ADR-004 | 前端技术栈 | React 18 + TypeScript + Vite + Tiptap + Yjs + WXT | Vue 3 / **Svelte** / Solid（生态不成熟、招聘难） |
| ADR-005 | 认证、授权与多租户隔离 | Keycloak OIDC + RS256；RBAC + ABAC 混合；PG schema 隔离 | 自建（重复造轮子）、Auth0 / Okta（成本 / 数据出境）、共享库 + 租户列 |
| ADR-006 | 事件溯源与 Outbox | Outbox 强制落地作可靠投递底座；核心域不引入 ES | 部分核心域 ES、全 ES（双写 / projection / 工作量爆炸） |
| ADR-007 | gRPC 失败处理与重试 | 标准重试 + 熔断 + DLQ；非关键降级；不引入 Saga | 全异步化（破坏流式低延迟）、Saga 编排（过设计） |
| ADR-008 | JWT 密钥轮换与刷新 | Access 15 min + Refresh 7 d HttpOnly 滚动轮换；每租户独立密钥 | 长 Access 24 h+ 黑名单（泄露窗口不符等保） |
| ADR-009 | 服务间 mTLS | 应用层 mTLS via cert-manager + NetworkPolicy；不引入完整网格 | Linkerd sidecar（每 Pod ~50 MB + 代理延迟）、Istio（SRE 2 人无法运维）、仅 NetworkPolicy（不解决嗅探 / 伪造） |
| ADR-010 | LLM 部署与推理策略 | 合规走本地 vLLM + Qwen2.5-7B-AWQ，非合规走云端，LiteLLM 统一 | 全本地、全公有云、8×H100 跑 70B（约 $300K） |

**ADR-007 的具体参数**：仅在 `UNAVAILABLE` / `DEADLINE_EXCEEDED` / `RESOURCE_EXHAUSTED` 上重试，3 次，指数退避基数 100 ms × 2，上限 2 s，±20% 抖动；熔断滑动窗口 10 s，错误率 > 50% 触发，打开 30 s，半开 1 次探测；关键 DLQ topic `cats.dlq.critical.v1`。

### 3.1 ⚠️ ADR 体系与架构设计书的冲突

10 份 ADR 与架构设计书**描述的是两代不同的架构**，且全部处于「已接受」状态：

| 维度 | 架构设计书 / 技术基线 | ADR 体系 |
|---|---|---|
| 服务拓扑 | 16 服务 | 15 服务，含 `tm`、`term`、`llm-gateway`、`collab-ws`、`billing` 等架构书中不存在的服务名 |
| 前端 | Svelte 5 | React 18 + 浏览器扩展（ADR-004 明确否决 Svelte） |
| 主存储 | PostgreSQL 18.6 | ADR-003 写 PostgreSQL 16 |
| 缓存 | Valkey | ADR-003 写 Redis 7 Cluster |
| mTLS | 阶段 1/2 不引入完整网格 | ADR-009 判定为当前强制 |

**本 wiki 的处理**：架构 / 部署 / 数据三类页面以架构设计书 + 运维设计书 + 技术基线书为基线（这三份互相一致且锁定了版本），ADR 体系在此如实列出并标注冲突。**不做静默合并。**

## 4. 文档编号约定

格式：`CATs_<类别>-<子系统>-<序号>`；文件名 `CATs_<文档类型>_<主题>_<版本>.md` / `.xlsx`。

| 类别码 | 用途 | 实例 |
|---|---|---|
| `CATs-ADR-NNN` | 架构决策记录 | `CATs_ADR-001_微服务架构_v1.0.md` … `ADR-010` |
| `CATs-REQ-NNN` | 需求 | `CATs-REQ-001/002/003` |
| `CATs-RD-NNN` | 需求评审 | `CATs-RD-001` 要件承認決議書 |
| `CATs-BD-RV-001` | 基本设计评审 | — |
| `CATs-DD-RV-001` | 详细设计评审 | — |
| `CATs-CAB-NNN` | 变更控制 | `CATs-CAB-001`；下一个编号 `CAB-002` 已预留 |
| `CATs-PMO-NNN` | PMO 文档 | 工作流、应补文档清单、项目管理计划书、WBS 跟踪 |
| `CATs-IMPL-NNN` | 实施文档 | `CATs-IMPL-053` CI/CD 構築運用手順書、`054` 開発者ガイド |
| `CATs-ARC-NNN` | 架构文档 | `CATs-ARC-040` 迁移设计书 |
| `CATs-REV-DDD-001` | DDD 评审报告 | `docs/reports/DDD-REVIEW-M1-Sprint1-001.md` |
| `CATs-DBA-EXPLAIN-001` | DBA 评审报告 | `docs/reports/T04-EXPLAIN-REVIEW-v1.0.md` |
| `CATs-SEC-013` | 安全 | 权限矩阵 |
| `BASE-README` | 根 README | `README.md` |

**版本号格式**：`v<major>.<minor>[+<n>]`，例如 `v2.0+2`（接口设计书）、`v1.0.1`（错误码表）、`v1.1.1`（V1.1-PLAN）。

> **系统性现象**：文件名普遍比内容版本号落后一版。文件名 `_v1.0.md` 的文档内容常写「第 1.1 版」。引用时应以**内容版本**为准。

## 5. 文档库目录约定

| 层级 | 路径 |
|---|---|
| 需求 | `doc/01-需求/` |
| 基础设计 | `doc/02-基础设计/` |
| 详细设计 | `doc/03-详细设计/` |
| 测试 | `doc/04-测试/` |
| 其他（PMO / 评审 / 管理） | `doc/05-其他/` |

详见 [Documentation](/Documentation)。

## 6. 角色与权限模型

仓库中存在**五套互不打通的角色模型**：

| 模型 | 出处 | 角色 |
|---|---|---|
| A 业务参与者 | 需求规格书用例图 | 系统管理员、租户管理员、项目经理 / PM、专业译员 / 审校、访客 / 查看者 |
| B 租户 RBAC | 需求规格书 F01 | 租户管理员、项目主管、资深审校、初级译员、只读审计员 |
| C 平台 / 基础设施 RBAC | `CATs_权限矩阵_v1.0.md`（CATs-SEC-013） | super-admin、SRE Lead、domain-lead、service-user、audit-reader |
| D 测试组织 | 测试设计书 RACI | 测试负责人、测试工程师、开发工程师、架构师、SRE/运维、产品/需求方、合规/安全 |
| E 事故指挥 | 事故对应手册 | IC（事故指挥官）、通信官、操作用、SME、架构师 |

### 6.1 模型 C 的 5 个角色（权限矩阵文档）

| 角色 | 数量 | 持有方 | 作用域 | MFA | 审计 |
|---|---|---|---|---|---|
| **super-admin** | 1 | Sponsor | 跨域超管，含 K3s / CNPG / Kafka 集群 root + GitOps 全部权限 | 必须 | 所有操作 100% 强制审计 |
| **SRE Lead** | 1 | 平台域 Lead（独立任命，不兼任业务域 Lead） | K3s / CNPG / Kafka / Harbor / ArgoCD / Prometheus / Grafana | — | 平台操作全量审计 |
| **domain-lead** | 5 | 见下 | 仅本域服务的代码 / 部署 / 配置变更；跨域只读 | 推荐 | 域内全量 + 跨域访问增量审计 |
| **service-user** | 16（1 服务 1 user） | 各 service 在 K8s pod 内独立身份 | 仅本服务的 SQL + Kafka topic 范围 | N/A | 服务间调用全量审计 |
| **audit-reader** | 1 | 合规 / 审计 / DBA | 只读所有 8 逻辑库 + Kafka audit topic + 平台监控数据 | 必须 | 读操作全量审计 |

**5 个 domain-lead**（**互不兼任**）：

- `identity-domain-lead` —— auth / user / audit / notification
- `project-domain-lead` —— project / task / worker / report
- `media-domain-lead` —— ingestion / asr / ocr / subtitle / office-converter / render-writer
- `translate-domain-lead` —— translation-core / llm-gateway
- `platform-domain-lead` —— cats-bff + Envoy Gateway + 平台组件运维（不与 SRE Lead 兼任）

**操作词汇**：C=Create、R=Read、U=Update、D=Delete（审计强化 + 二级审批）、X=Execute、A=Admin；`*M` = 需 MFA 二级验证，`*A` = 全量审计。

**服务间认证**：每个服务在响应前调用 `auth-service` gRPC `AuthCheck(Claims)`；短期 JWT 15 分钟 TTL；Claims 携带 `sub`(user_id) + `domain` + `service`；auth-service 查 Valkey 缓存（TTL 60 s）；返回**三态** Allow / Deny / QuotaExceeded。

**文档自陈的缺口**：CASL / Casbin 策略引擎未决；多租户隔离现状是 1 租户，未来多 org 需在 Claims 加 `org_id`；跨域访问 audit log 增量待落库。

## 7. 关于文档签署状态

阅读本 wiki 引用的设计文档时，有两点需要知道：

1. **架构设计书、运维设计书、Rust 技术选型书的审批栏为空白**，文档状态是「评审前草稿」。它们不应被理解为「已批准」。
2. 自 2026-08-26 起，进展 / 评审 / 决议文档的签署栏中，多个角色由单一 agent 身份代签人类所有者签署。因此这些文档的状态是**流程意义上的批准，而非独立人工评审**。

唯一完整走完批准流程的治理记录是 **CAB-001**。

## 相关页面

- [Architecture](/Architecture) — 设计基线本身
- [Documentation](/Documentation) — 文档库索引
- [Known Issues](/Known-Issues) — ADR 冲突与其他不一致
