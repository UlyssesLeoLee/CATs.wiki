# Deployment — 部署与运维

> 仓库实况 + `doc/02-基础设计/架构设计/CATs_可热插拔部署与运维设计_v1.0.md`（下称「运维设计书」）。

## 1. 三种部署形态

| 形态 | 位置 | 用途 |
|---|---|---|
| **K3s + Helm + Argo CD** | `deploy/helm/`（18 chart）、`deploy/k3s/`、`deploy/argocd/` | 生产 / 测试集群，GitOps |
| **Docker Compose（MVP）** | `deploy/docker-compose-mvp.yml` | 单机 MVP 验证，**15 个服务** |
| **Docker 多阶段构建** | `deploy/docker/Dockerfile.rust`、`Dockerfile.client`、`deploy/Dockerfile.runtime` | 镜像构建 |

### 1.1 目录实况

```
deploy/
├── docker/            Dockerfile.rust, Dockerfile.client
├── helm/              18 个 chart
├── k3s/               cats-kafka-statefulset.yaml, cats-kafka-topics.yaml
├── argocd/            applicationset.yaml
├── kustomize/         （根 README 标注为占位，可选不实施）
├── scripts/           cargo-build-backend.py, mvp-backend-up.sh
├── docker-compose-mvp.yml
├── Dockerfile.runtime
├── envoy-mvp.yaml
├── MVP_BACKEND_RUNBOOK.md
├── BACKEND_STATUS_v0.1.md
└── kafka-physical-publish-design.md
```

**18 个 Helm chart**：`asr-service`、`audit-service`、`auth-service`、`cats-bff`、`cats-common`、`file-service`、`ingestion-service`、`notification-service`、`ocr-service`、`office-converter-service`、`project-service`、`render-writer-service`、`report-service`、`subtitle-service`、`task-service`、`translation-core`、`user-service`、`worker-service`。

> 18 个 chart **不含** `cats-rbac`、`cats-ai-gateway`、`cats-mock`、`m1-s0-smoke` —— Helm 资产落后于工作区成员数。

### 1.2 边缘代理

`deploy/envoy-mvp.yaml` 提供 MVP 用的 Envoy 配置。架构层面使用 **Envoy Gateway（Kubernetes Gateway API）** 作为 K3s 集群边缘，配合 **MetalLB**（L2/BGP）在裸金属局域网暴露 LoadBalancer IP。

## 2. 原子化部署：三级部署单元

出自运维设计书 §3.1：

```
┌─────────────────────────────────────────────────┐
│ L3: Feature Bundle  (例: PDF 文档翻译功能)        │
│ ┌──────────┐ ┌──────────┐ ┌──────────┐          │
│ │L2: office│ │L2:       │ │L2: render│          │
│ │converter │ │translation│ │ writer   │          │
│ │  v1.3.2  │ │ core     │ │  v1.2.0  │          │
│ │          │ │ v2.0.1   │ │          │          │
│ └────┬─────┘ └────┬─────┘ └────┬─────┘          │
│      │            │            │                │
│ ┌────▼─────┐ ┌────▼─────┐ ┌────▼─────┐          │
│ │L1: OCI   │ │L1: OCI   │ │L1: OCI   │          │
│ │镜像     │ │镜像     │ │镜像     │          │
│ │sha256..│ │sha256..│ │sha256..│ │          │
│ └──────────┘ └──────────┘ └──────────┘          │
└─────────────────────────────────────────────────┘
```

- **L1 镜像**：OCI 镜像
- **L2 服务**：K8s Deployment 资源集（Pod + Service + ConfigMap + Secret + PDB + HPA + NetworkPolicy）
- **L3 功能**：Feature Bundle —— 构成一个业务能力的一组特定服务版本

**镜像命名**（§3.2）：`{service}-{version}-{feature_set}-{git_sha}-{build_num}`，例如 `office-converter-1.3.2-stable-a1b2c3d4-42`。
`latest` = 最近一个 stable，**禁止在生产使用**；镜像 tag 不可变（Harbor 不可变标签策略）。

**Feature Bundle 示例**（§8.1）：
- `pdf-translation-v2` = ingestion v1.5.0 + ocr v2.0.0 + translation-core v2.1.0 + render-writer v1.3.0
- `video-subtitle-burn-in`
- `compliance-local-model` = translation-core v2.1.0 + ai-gateway v1.5.0

Manifest `apiVersion: feature.cats/v1`，`kind: FeatureBundle`，存放于 `manifests/features/`。

## 3. GitOps 流程

出自运维设计书 §3.3：

```
┌─────────────┐    git push     ┌─────────────┐
│  Developer  │ ───────────────▶│  Git Repo   │
└─────────────┘                  └──────┬──────┘
                                        │ webhook
                                        ▼
┌─────────────┐  build+test   ┌─────────────┐
│ CI Pipeline │ ◀─────────────│   Argo CD   │
│ (Gitea/     │  sync         │  (Sync)     │
│  Jenkins)   │               └─────────────┘
└──────┬──────┘
       │ push
       ▼
┌─────────────┐
│   Harbor    │  (镜像仓库)
└─────────────┘
       │ pull
       ▼
┌─────────────────────────────────────┐
│  K8s 集群                           │
│  ┌──────────────────────────────┐  │
│  │ Deployment (new)             │  │
│  │   replicas: N                │  │
│  │   image: foo:v1.3.2-stable   │  │
│  └──────────────────────────────┘  │
│           │                         │
│           ▼ RollingUpdate          │
│  ┌──────────────────────────────┐  │
│  │ old Pod ──▶ new Pod          │  │
│  │   readiness: ✓               │  │
│  └──────────────────────────────┘  │
└─────────────────────────────────────┘
```

## 4. 灰度与回滚

**灰度节奏**（§8.2）：`5%（30 min）→ 25%（30 min）→ 50%（1 h）→ 100%`，由 Envoy Gateway `HTTPRoute` 的 `backendRefs.weight` 实现。

**中止判据**：`error_rate_increase_pct: 0.5`、`p95_latency_increase_pct: 50`。
PROD 环境下晋升到 50% / 100% 需 ≥ 2 名 platform_admin 批准。

**回滚契约**（§3.5）：

| 操作 | 时限 |
|---|---|
| Argo CD Rollback | < 5 min |
| 自动回滚（Helm hooks） | < 10 min |
| 紧急金丝雀切回 | < 3 min |
| 数据库迁移 | < 30 min |

## 5. 数据库变更：Expand-Contract

出自运维设计书 §8.4，三步走：

1. **Expand** —— 加新列，应用双写 → 任意回滚
2. **Migrate** —— 回填数据，应用改读新列 → 需先停应用
3. **Contract** —— 删旧列（**仅在所有旧版本下线后**）→ **不可回滚，只能向前修**

工具链见 [Data Model](/Data-Model) §6。

## 6. 配置热更新

| 配置类型 | 生效时间 |
|---|---|
| ConfigMap + Reloader | < 30 s |
| Secret + External Secrets（SealedSecrets） | < 1 min |
| Feature flag 服务 | < 5 s |
| Valkey 运行参数 | 即时 |
| PostgreSQL 业务参数 | 即时（走缓存 TTL） |

## 7. 特性开关

按 **OpenFeature** 规范实现为独立的 feature-flag 服务：

- `GET /v1/flags/{flag_key}?context={user_id}&context={org_id}`
- `PUT /v1/flags/{flag_key}`（platform_admin）

五个类别：发布类 Release / 灰度类 Rollout / 实验类 Experiment / 运维类 Ops / 合规类 Compliance。

评估上下文：`user_id`、`org_id`、`project_id`、`domain`、`user_agent`、`client_version`、`request_id`。

实现方式：各服务内嵌 OpenFeature SDK，**启动时把全部 flag 拉到内存**并周期性刷新，**不在请求路径上发起网络调用**。

## 8. 插件机制

插件接口为 Rust trait / Python Protocol，先例是 `render-writer-service` 的 `ports::Renderer`。

插件类别：Renderer（5 种实现：subtitle_burn_in / pdf_relayout / office_passthrough / gif_reencode / webp_reencode）、OcrEngine、AsrModel、ModelProvider、Storage、NotificationChannel。

发现方式：编译期用 `inventory` crate / `entry_points`；运行期通过能力端点 + 特性开关。

> **注意**：设计书中的「热插拔」实际落地形态是 **Kubernetes RollingUpdate + 金丝雀权重路由 + 特性开关**，而不是运行期热加载代码。插件目前是编译期 `inventory` 注册的。

## 9. 运维监控

**监控栈**（运用手册 §）：Prometheus + Alertmanager / Grafana / Loki + Promtail / Tempo + OTel Collector / PG `audit.events`（append-only）/ Burrow-KEDA consumer-lag / pg_exporter。

**核心告警规则**：

| 告警名 | 表达式（简） | 持续 | 级别 | 通知 |
|---|---|---|---|---|
| `PodCrashLooping` | `rate(kube_pod_container_status_restarts_total[5m]) > 0` | 5 min | P2 | Slack |
| `HighErrorRate5xx` | 5xx 比例 > 0.01 | 5 min | P1 | PagerDuty |
| `PGReplicationLag` | `pg_last_xact_replay_timestamp - now() > 60s` | 2 min | P1 | PagerDuty |
| `KafkaConsumerLagHigh` | `kafka_consumergroup_lag > 10000` | 10 min | P1 | PagerDuty |
| `DiskPressure` | 可用空间 < 10% | 5 min | **P0** | PagerDuty + 短信 |
| `DLQBacklog` | 最新 offset - 最旧 offset > 100 | 30 min | P1 | Slack |
| `BarmanBackupFailed` | `absent(barman_backup_last_success_time)` | 26 h | **P0** | PagerDuty |
| `KeycloakDown` | `up{job="keycloak"} == 0` | 2 min | **P0** | PagerDuty |
| `YjsWSConcurrentHigh` | `cats_collab_ws_connections > 5000` | 10 min | P2 | Slack |
| `LLMGatewayTimeout` | 超时率 > 0.05 | 5 min | P1 | PagerDuty |

**通知 SLA**：P0 = PagerDuty + 短信 + 全体，5 min 响应；P1 = 15 min；P2 = 1 h；P3 = 1 工作日。

> 告警规则在模块设计书中标注为**未实现（草稿）**。

## 10. SLO 与错误预算

| SLO | 目标 | 错误预算（30 天） |
|---|---|---|
| 核心 API 可用性 | 99.9% | 43.2 min |
| 翻译 LLM 端到端成功率 | 99.5% | 216 min |
| PG 主写入 P95 延迟 | < 50 ms | — |
| TM 匹配 P95 延迟 | < 300 ms（L1 模糊） | — |
| LLM 首字 P95 | < 1 s（L2） | — |

错误预算燃尽 > 80% 时**自动冻结常规变更**。

## 11. RTO / RPO 分级

| 等级 | 故障 | RTO | RPO | 手段 |
|---|---|---|---|---|
| L1 | 单实例 / 单 Pod | < 5 min | 0 | 自愈 |
| L2 | 单服务全部副本 | < 15 min | 0 | HPA + PDB |
| L3 | 单 AZ 不可用 | < 30 min | < 5 min（PITR） | 跨 AZ 副本 |
| L4 | 主区域不可用 | < 4 h | < 15 min | 异地冷备激活 |
| L5 | 双区域不可用 | < 24 h | < 1 h | 异地对象存储 + 重建 |

> 需求规格书 §4.2 对 PG 集群写的是 **RPO = 0，RTO ≤ 30 s**，与上表 L3 冲突。已记录在 [Known Issues](/Known-Issues)。

## 12. 备份与 PITR

| 类型 | 工具 | 频率 | 保留 |
|---|---|---|---|
| WAL 归档 | CloudNativePG + barman-cloud | 每 5 min | 7 天 |
| 全量备份 | `pgBackRest` | 每日 02:00 JST | 30 天 |
| 周备份 | `pgBackRest` full | 每周日 02:00 | 12 个月 |
| Schema 备份 | `pg_dump --schema-only` | 每日 03:00 | 永久（异地） |
| Kafka topic 备份 | MirrorMaker 2 | 实时 | 7 天 |
| MinIO 对象 | `mc mirror` | 每日 04:00 | 90 天 |

**PITR 七步**：评估故障点 → 止血 → `SELECT pg_walfile_name(pg_last_xact_replay_timestamp())` → **创建新副本（不覆盖原集群）** → 校验 → CNPG `switchover` → 写 PG-PITR 报告（30 min 内）。

## 13. 变更管理

| 类别 | 示例 | 审批 | 窗口 |
|---|---|---|---|
| 标准变更 | 单服务 Patch 升级 | SRE Lead | 任意 |
| 常规变更 | 单服务 Minor 升级、配置变更 | CAB 周会 | 周二 / 四 10:00 |
| 重大变更 | 数据库 schema、跨服务 Feature Bundle | CAB + 客户通知 | 周末 02:00–06:00 |
| 紧急变更 | 安全 CVE 修复 | SRE Lead + 架构师（事后 24 h 报备） | 任意 |

**CVE 响应 SLA**：严重（CVE ≥ 9.0）24 h；高（7.0–8.9）7 天；中（4.0–6.9）30 天；低（< 4.0）下次维护窗口。

**冻结期**：错误预算燃尽 > 80%；客户重大活动期间；月末结算窗口（M-1 ~ D+1）；M3 上线前 2 周。

## 14. 扩容

**决策树**：Pod → HPA 自动；节点池 → Cluster Autoscaler 自动（5–10 min）；集群容量 → 手动评审 + CAB 审批。

**HPA 区间**：auth 3~20、user 3~15、project 3~15、task 3~12（CPU > 70% + Kafka lag > 5000，KEDA）、file 2~10、collab-ws 5~20（每副本 WS 连接 > 3000）、其余 2~3~5~10。
**PDB**：所有服务最小可用 **≥ 50%**。

**缩容被定义为风险行为**，必须走 P2 变更：缩容前确保至少 7 天稳定低于 30% 利用率，缩容后保留 50% headroom，节假日 / 大客户活动前 7 天禁止缩容。

**阈值升级阶梯**：L1 预警（达警戒 50% 持续 10 min）→ L2 扩容预警（80%）→ L3 紧急（多指标同时达警戒 / SLO 偏差 > 30%，P1）→ L4 雪崩（集群级容量耗尽，P0）。

## 15. MVP 实测部署状态

来自 `deploy/BACKEND_STATUS_v0.1.md`（2026-09-19）：

| 组件 | 状态 |
|---|---|
| PostgreSQL 18.6 + pgvector 0.8.6（容器 `cats-mvp-pg`） | ✅ 端口 56432 |
| Kafka 3.7.1 KRaft 1-broker（容器 `cats-mvp-kafka`） | ✅ 端口 9092 |
| 8 个逻辑库 | ✅ |
| 10 个 Kafka topic | ✅ |
| 各服务源码 | ✅ 已入 `main` |
| **服务 binary 编译** | ❌ **未通过（rustc 1.98 metadata bug）** |

详见 [Known Issues](/Known-Issues) §1。

## 相关页面

- [Architecture](/Architecture) — 部署目标拓扑
- [Services](/Services) — 端口与 crate
- [CI/CD](/CI-CD) — 构建与流水线
- [Data Model](/Data-Model) — 数据库高可用
