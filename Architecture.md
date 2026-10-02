# Architecture — 总体架构

> 本页主体内容出自 `doc/02-基础设计/架构设计/CATs_微服务架构设计书_v1.0.md`（下称「架构书」），
> 逐段标注章节号。**注意**：仓库内 10 份 ADR 描述的是另一代架构（服务名与服务数都不同），
> 冲突明细见本页 §7 与 [Known Issues](/Known-Issues)。

## 1. 定位与规模

CATs 面向**局域网内部署**，不是公网大规模互联网 SaaS。目标规模 **50–3000 并发用户**（架构书 §1.1）。

三阶段路线（架构书 §18.1–18.3）：

| 阶段 | 并发目标 |
|---|---|
| MVP | 50–200 |
| 扩容 | 500–1500 |
| 高可用 | 1500–3000+ |

## 2. 整体拓扑

以下为架构书 §2 的原始拓扑图（逐字保留）：

```
┌──────────────────────────────────────────────────────────────────────────┐
│  局域网用户层                                                              │
│  ┌────────────────────────┐        ┌───────────────────────────────────┐ │
│  │ CATs 客户端 (Tauri 2.x)  │        │ 浏览器 → CATs Web 控制台 (Next.js)   │ │
│  │ Rust 核心 + Svelte UI    │        │ 自助管理/项目/术语/账单/管理后台      │ │
│  │ 日常翻译工作台            │        │                                     │ │
│  └───────────┬─────────────┘        └───────────────┬───────────────────┘ │
└──────────────┼──────────────────────────────────────┼─────────────────────┘
               │ HTTPS/REST/gRPC/WebSocket（内网 DNS + TLS，内部 CA）        │
               ▼                                       ▼
┌──────────────────────────────────────────────────────────────────────────┐
│  接入层：Envoy Gateway（Kubernetes Gateway API）— K3s 集群边缘               │
│  Gateway(cats-gw) → HTTPRoute / GRPCRoute 按 Host+Path 分流                │
│  能力：TLS 终结、HTTP/2、gRPC、WebSocket 升级、限流(RateLimitPolicy)、        │
│        熔断/重试(BackendTrafficPolicy)、灰度分流(权重路由)                    │
│  LB 接入：MetalLB（裸金属局域网 L2/BGP 模式对外暴露 LoadBalancer IP）         │
└───────────────────────────────┬─────────────────────────────────────────┘
                                 ▼
┌──────────────────────────────────────────────────────────────────────────┐
│  核心业务微服务层（K3s 工作节点，Namespace: cats-core）                        │
│                                                                            │
│  身份/账户域           项目/任务域              媒体处理域（新增/全媒体扩展）    │
│  ┌───────────┐        ┌───────────┐          ┌──────────────────┐        │
│  │auth-service│        │project-svc│          │ ingestion-service │        │
│  │user-service│◀──────▶│task-service│◀───────▶│ asr-service        │        │
│  └───────────┘  gRPC   └───────────┘  gRPC    │ ocr-service         │        │
│                                                │ subtitle-service    │        │
│  支撑域                                        │ office-converter-svc│        │
│  ┌───────────┐        ┌───────────┐          │ render-writer-svc   │        │
│  │file-service│        │notif-svc  │          └──────────────────┘        │
│  │report-svc  │        │audit-svc  │          翻译核心域                    │
│  │worker-svc  │        └───────────┘          ┌──────────────────┐        │
│  └───────────┘                                │ translation-core  │        │
│                                                │（TM/术语/QA/编排）  │        │
│                                                └──────────────────┘        │
└───────┬──────────────┬──────────────┬─────────────────┬──────────────────┘
        │ 同步 SQL      │ 缓存/限流/锁   │ 异步事件(Kafka)   │ CDC(Debezium)
        ▼              ▼               ▼                 ▼
┌───────────────┐ ┌───────────┐  ┌─────────────────┐ ┌──────────────────┐
│ PostgreSQL 集群 │ │  Valkey   │  │ Kafka (KRaft)     │ │ Kafka Connect     │
│ (CloudNativePG) │ │ 缓存/会话  │  │ 3 broker          │ │ + Debezium        │
│ 逻辑库隔离       │ │ 限流/锁    │  │ topic-per-domain  │ │ 监听 outbox 表/WAL │
│ + PgBouncer      │ │ 热数据缓存 │  │                   │ │                   │
│ + pgvector       │ └───────────┘  └─────────────────┘ └──────────────────┘
└───────────────┘
        ▲
        │ 镜像拉取/推送
┌───────┴────────────────────────────────────────────────────────────────┐
│  平台支撑层（Namespace: cats-platform）                                    │
│  Harbor(私有镜像仓库) │ Prometheus+Alertmanager+Grafana │ OTel Collector    │
│  +Tempo(链路) │ Loki+Promtail(日志) │ Argo CD(GitOps) │ Gitea/CI(构建)      │
└───────────────────────────────────────────────────────────────────────-─┘

K3s 集群拓扑：
  控制面 × 3（HA，跨机架/物理机） ── etcd 内嵌 HA（--cluster-init）
  工作节点 × N（按角色打标签/污点分池）：
    pool=general      （通用业务微服务，无 GPU）
    pool=media-cpu     （ffmpeg/LibreOffice/OCR CPU 推理，CPU 密集）
    pool=media-gpu     （ASR/OCR GPU 加速，打 GPU 污点，需 toleration）
    pool=data          （PostgreSQL/Kafka/Valkey 有状态组件，本地盘/独立存储）
```

架构书 §20 给出的最终收敛形态（数据流闭环原文）：

> 用户请求 → Envoy Gateway → 核心业务服务（同步）→ PostgreSQL（唯一权威）→ Outbox → Debezium → Kafka → 媒体处理/通知/审计/报表（异步消费）→ 结果回写 PostgreSQL/file-service → 通知用户

## 3. 基础设施选型（架构书 §3）

| 层 | 组件 | 强制程度 |
|---|---|---|
| 编排 | K3s | 必须 |
| 接入 | Envoy Gateway（Gateway API） | 必须 |
| 裸金属 LB | MetalLB（L2/BGP） | 必须 |
| 主存储 | PostgreSQL 18.6 + CloudNativePG 1.30+ | 必须 |
| 连接池 | PgBouncer | 必须 |
| 向量 | pgvector 0.8.6 | 必须 |
| 缓存 | Valkey | 必须 |
| 消息 | Kafka（KRaft） | 必须（阶段二起） |
| CDC | Debezium（Kafka Connect） | 必须（阶段二起） |
| 镜像仓库 | Harbor | 必须 |
| 监控 | Prometheus + Alertmanager + Grafana | 必须 |
| 链路 | OpenTelemetry + Tempo | 必须 |
| 日志 | Loki + Promtail | 必须 |
| CI/CD | Argo CD（GitOps） | 必须 |
| 高可用代理 | HAProxy + Keepalived（VIP） | 可暂缓 |
| 服务网格 | Linkerd / Istio | 可暂缓 |
| Saga 引擎、独立向量库、ZooKeeper、SPIFFE/SPIRE、多机房容灾 | — | 判定为过度设计 |

## 4. 服务清单与数据边界（架构书 §4.1）

| 服务 | 逻辑库 | 职责 | 对外接口 | 阶段 |
|---|---|---|---|---|
| auth-service | `auth_db` | 认证 / OIDC / Session / Token 签发 / RBAC 角色定义 | `POST /v1/auth/login`、`POST /v1/auth/refresh`、gRPC `AuthCheck` | MVP |
| user-service | `user_db` | 用户 / 组织 / 租户资料、成员邀请、订阅套餐 | `GET/PUT /v1/users/{id}` | MVP |
| project-service | `project_db` | 项目、语言对、术语库 / TM 元数据、敏感策略 | `POST /v1/projects`、`GET /v1/projects/{id}/glossary` | MVP |
| task-service | `task_db` | 任务生命周期状态机 + 媒体类型路由分发 | `POST /v1/tasks`、`GET /v1/tasks/{id}`（SSE） | MVP |
| file-service | `file_db` + 对象存储 | 原始 / 中间 / 最终产物存取、预签名 URL、版本管理 | `POST /v1/files` | MVP |
| notification-service | `notification_db` | 站内信 / WebSocket / 邮件通知 | WebSocket `/v1/ws/notify` | MVP |
| report-service | `report_db` | 用量统计、计费明细、质量报表 | `GET /v1/reports/usage` | MVP |
| audit-service | `audit_db` | 关键操作审计日志 | `GET /v1/audit-logs` | MVP |
| worker-service | 无独立库 | 通用异步任务 / Cron 调度 | 无对外 API | MVP |
| translation-core | 复用 `project_db` | 编排：TM 匹配 → 术语注入 → 标签保护 → 模型翻译 → 术语校验 → QA | gRPC `Translate(stream)`、`TMMatch`、`QACheck` | MVP |
| ingestion-service | `task_db` | 统一接收各媒体原始文件，识别类型并拆解任务 | `POST /v1/ingest` | 阶段二 |
| asr-service | 无独立库 | faster-whisper 转写，带时间戳 | 消费 `task.media.asr.requested` | 阶段二 |
| ocr-service | 无独立库 | 图片 / 扫描件 / 视频帧 / GIF 帧 OCR（PaddleOCR） | 消费 `task.media.ocr.requested` | 阶段二 |
| subtitle-service | 无独立库 | srt / vtt / ass 生成、时间轴对齐、分段切分 | 消费 ASR / 翻译结果事件 | 阶段二 |
| office-converter-service | 无独立库 | Office / ODF 结构化抽取与回填、老格式转换 | 消费 `task.media.office.requested` | 阶段二 |
| render-writer-service | 无独立库 | 渲染回写（字幕烧录 / PDF 重排 / Office 回填 / GIF 重编码，预留 TTS） | 消费 `task.media.render.requested` | 阶段二 |

架构书 §4 明确约束：五个媒体处理服务**无独立数据库**，消费 Kafka 事件、调用 file-service、通过 task-service 的 API 上报进度。

## 5. 同步 / 异步边界（架构书 §4.2）

| 调用关系 | 方式 | 理由（文档原述要点） |
|---|---|---|
| 客户端 / 控制台 → 核心服务 | 同步 REST（+ SSE / WebSocket 流式） | — |
| task-service → 媒体服务 | 异步 Kafka | 耗时不确定，需削峰 / 重试 / 多消费者 |
| project-service ↔ task-service | Outbox + Kafka（`project.events`） | 最终一致 |
| auth-service 鉴权校验 | 同步 gRPC `AuthCheck` + Valkey 短 TTL 缓存 | 高频低延迟 |
| 各服务 → audit-service | 异步 Kafka `audit.events` | 审计不阻塞主流程 |
| 各服务 → notification-service | 异步 Kafka `notification.events` | — |
| translation-core ↔ project-service（TM / 术语读取） | 同步 gRPC | 读多写少，需请求内即时返回 |

**同步链路**（架构书 §1.1，原文单行）：

> Tauri 客户端 → Envoy Gateway(HTTPRoute /api/v1/*) → auth-service（鉴权）→ project-service/task-service → PostgreSQL（project_db/task_db）→ 返回

**异步媒体链路**（架构书 §1.1，原文）：

> 客户端上传视频 → Envoy Gateway → ingestion-service（落盘对象存储/共享卷 + 写 task_db + 写 outbox 表）→ Debezium 捕获 outbox → Kafka(topic: task.media.events) → asr-service/ocr-service/subtitle-service 消费 → translation-core 消费翻译请求事件 → render-writer-service 消费"翻译完成"事件产出目标格式文件 → notification-service 消费"任务完成"事件推送客户端（WebSocket/SSE）

## 6. 事件驱动与 Outbox

### 6.1 中心事件总线

出自 `CATs_可热插拔部署与运维设计_v1.0.md` §4.1，构成为：**单一 Kafka 集群（KRaft）+ Outbox 模式 + Debezium CDC + Schema Registry**。

```
                          ┌──────────────────────────────┐
                          │  Schema Registry             │
                          │  (主题 schema 版本化)        │
                          └──────────────────────────────┘
                                      ▲    │
                                      │    ▼
┌──────────────┐  Outbox ──▶ Debezium │    │ Validation
│  Service A   │ ─────────▶ CDC ──────┤    │
│ (PostgreSQL) │                      │    │
└──────────────┘                      ▼    ▼
┌──────────────┐  Outbox ──▶ Debezium ┌─────────────────┐
│  Service B   │ ─────────▶ CDC ─────▶│  Kafka Cluster  │
│ (PostgreSQL) │                      │  (3 brokers)     │
└──────────────┘                      │                 │
┌──────────────┐  Outbox ──▶ Debezium │  topic-per-     │
│  Service C   │ ─────────▶ CDC ─────▶│  domain         │
│ (PostgreSQL) │                      └────────┬────────┘
└──────────────┘                               │
                                                │
              ┌─────────────────────────────────┼─────────────────────────────────┐
              │                                 │                                 │
              ▼                                 ▼                                 ▼
     ┌────────────────┐              ┌────────────────┐              ┌────────────────┐
     │ Domain: task   │              │ Domain: file   │              │ Domain: ...    │
     │   topic.media.*│              │   events       │              │                │
     │   .requested   │              │                │              │                │
     │   .completed   │              │                │              │                │
     └────────┬───────┘              └────────┬───────┘              └────────┬───────┘
              │                                 │                                 │
              ▼                                 ▼                                 ▼
     ┌────────────────┐              ┌────────────────┐              ┌────────────────┐
     │ Consumer A     │              │ Consumer B     │              │ Consumer N     │
     │ (asr-service)  │              │ (ingestion-    │              │ (notification- │
     │                │              │  service)      │              │  service)      │
     └────────────────┘              └────────────────┘              └────────────────┘
              │                                 │                                 │
              ▼                                 ▼                                 ▼
        On success:                  On success:                    On success:
        commit offset                 commit offset                  commit offset

        On failure:                  On failure:                    On failure:
        retry 1 (10s)                retry 1 (10s)                  retry 1 (10s)
        retry 2 (1min)               retry 2 (1min)                 retry 2 (1min)
        retry 3 (10min)              retry 3 (10min)                retry 3 (10min)
        DLQ: {domain}.dlq            DLQ: {domain}.dlq              DLQ: {domain}.dlq
```

### 6.2 Outbox 事务（架构书 §7.3）

```
BEGIN;
  INSERT INTO tasks(...) VALUES (...);                       -- 业务写
  INSERT INTO task_events_outbox(aggregate_type, aggregate_id,
      event_type, payload) VALUES ('task', :task_id,
      'task.created', :payload_json);                        -- 事件写（同事务）
COMMIT;
-- 事务提交后，Debezium 通过 PostgreSQL 逻辑复制槽异步捕获 outbox 表的 INSERT，
-- 转换为 Kafka 消息发布到对应 Topic（按 event_type 路由 Topic，aggregate_id 作为 Partition Key）
```

Debezium 配置要点（架构书 §7）：`plugin.name=pgoutput`，
`table.include.list=public.task_events_outbox`，用 **Outbox Event Router** SMT 把 `aggregate_id` 映射为 Kafka Key、`event_type` 映射为 topic 后缀。

消费幂等：`event_id` + Valkey `SETNX` 短期去重 + 业务表唯一约束。

### 6.3 Topic 规划（架构书 §6.2）

命名规则 `<domain>.<entity>.<event>`：

| Topic | 分区 | 副本 | 保留 |
|---|---|---|---|
| `user.events` | 6 | 3 | 7 天 |
| `project.events` | 6 | 3 | 7 天 |
| `task.events` | 12 | 3 | 14 天 |
| `task.media.{asr,ocr,subtitle,office,render}.{requested,completed}` | 6 | 3 | 3 天 |
| `audit.events` | 6 | 3 | **90 天（合规留痕）** |
| `notification.events` | 6 | 3 | 3 天 |
| `<topic>.retry.<N>`（N=1,2,3） | — | — | — |
| `<topic>.dlq` | 3 | — | **30 天** |

Partition Key 取业务实体 ID，以保证同一实体的消息有序（架构书 §6.2）。

> 运维设计书 §4.6 给出的保留策略与此不同：业务事件 7 天、DLQ 30 天、**审计事件 365 天**、通知事件 1 天。两处口径不一致，已记录在 [Known Issues](/Known-Issues)。

## 7. 与 ADR 体系的冲突（重要）

仓库内 `doc/02-基础设计/决策/` 下 10 份 ADR 全部标记「已接受」（2026-08-26），但它们描述的是**另一代架构**：

| 维度 | 架构书（设计基线） | ADR 体系 |
|---|---|---|
| 服务数与命名 | 16 服务（auth / project / task / …） | **15 服务**，含 `tm`、`term`、`llm-gateway`、`translate-orchestrator`、`qa-engine`、`collab-ws`、`billing`、`gateway-bff` 等架构书中不存在的服务名 |
| 前端 | Svelte 5（Tauri WebView） | **React 18 + Tiptap + Yjs + WXT 浏览器扩展**（ADR-004 明确否决 Svelte） |
| 主存储 | PostgreSQL **18.6** | ADR-003 写 **PostgreSQL 16** |
| 缓存 | **Valkey**（因 Redis ≥7.4 转 RSALv2/SSPL） | ADR-003 写 **Redis 7 Cluster** |
| mTLS | 阶段 1/2 **不引入**完整网格，用 NetworkPolicy + 应用层 JWT | ADR-009 判定**应用层 mTLS（cert-manager）为当前强制决策** |

**本 wiki 的处理方式**：架构、部署、数据三类页面以**架构书 + 运维设计书 + 技术基线书**为基线（这三份互相一致且已锁定版本），ADR 体系在 [Governance](/Governance) 中如实列出并标注冲突，不做静默合并。

> 另注：架构设计书与运维设计书的审批栏为**空白**（状态为「评审前草稿」），不应被描述为「已批准」。详见 [Known Issues](/Known-Issues)。

## 8. 服务发现与流量治理

出自 `CATs_可热插拔部署与运维设计_v1.0.md` §6.3：

- 集群内：K8s DNS `{service}.{namespace}.svc.cluster.local`
- 外部 → 内部：Envoy Gateway + JWT，入口 `https://api.cats.internal/v1/...`
- 灰度：Envoy Gateway `HTTPRoute` 权重路由
- 可选服务依赖：服务发现 + 能力宣告，支持降级

**能力宣告端点**：每个服务须实现 `GET /internal/v1/capabilities`，返回 service / version / build / runtime / capabilities / dependencies / health（§6.2）。消费方包括运维 UI、客户端（无流式能力时降级）、插件系统、灰度路由。

**接口版本约定**（§6.1）：URL 前缀 `/v1/`，gRPC 包名 `cats.task.v1`，事件类型 `cats.task.completed.v1`；旧版本保留 **2 个发布周期（约 6 个月）**。

## 9. 可观测性

**跨服务事件链路**（运维设计书 §4.5）：

```
Event: task.task.created.v1
trace_id: 4bf92f3577b34da6a3ce929d0e0e4736
span_id: 00f067aa0ba902b7
parent_span_id: 00f067aa0ba902a0  (来自 HTTP API)

   task-service (created event)
   ├── span: create_task
   │   ├── span: db_insert (PostgreSQL)
   │   └── span: outbox_write (PostgreSQL)
   ├── debzium (CDC)
   │   └── span: kafka_publish
   ├── asr-service (consume)
   │   ├── span: kafka_consume
   │   ├── span: asr_inference
   │   └── span: db_insert (asr_transcripts)
   └── render-writer (consume)
       └── ...
```

**HPA 策略**（§5.2）：多数服务按 CPU >70% 扩缩；**媒体服务与 translation-core 按 Kafka consumer lag** 扩缩（KEDA / Prometheus Adapter）。

## 相关页面

- [Technology Baseline](/Technology-Baseline) — 锁定版本
- [Data Model](/Data-Model) — 8 逻辑库
- [Services](/Services) — 仓库实际的 23 crate
- [Deployment](/Deployment) — 部署与热插拔
- [Governance](/Governance) — ADR 与冲突记录
