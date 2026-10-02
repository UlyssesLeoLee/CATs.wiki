# Data Model — 数据模型

> 主体内容出自 `doc/03-详细设计/数据库设计/CATs_数据库设计书_v2.0.md`（下称「DB 书」），逐节标注。
> 与 [Architecture](/Architecture) 的服务清单口径一致。

## 1. 8 个逻辑库

**逻辑隔离 ≠ 物理隔离**：阶段 1/2 中 8 个逻辑库**共用一个 CNPG 集群实例**（DB 书 §9）。

| 逻辑库 | 归属服务 | 运行角色 | 迁移角色 | 只读角色 | 主要表 |
|---|---|---|---|---|---|
| `auth_db` | auth-service | `svc_auth` | `migrator_auth` | — | `users_credential`、`sessions`、`roles`、`role_bindings` |
| `user_db` | user-service | `svc_user` | `migrator_user` | — | `orgs`、`users_profile`、`org_members`、`subscriptions`、`outbox_event` |
| `project_db` | project-service **+** translation-core | `svc_project`、`svc_translation`（仅 TM/术语表） | `migrator_project` | — | `projects`、`terms`、`glossary_versions`、`translation_memory`、`tm_vectors`、`outbox_event` |
| `task_db` | task-service（媒体服务经其 API 间接读写） | `svc_task` | `migrator_task` | `svc_report_ro`（仅 `tasks` / `task_media_items`） | `tasks`、`task_media_items`、`media_assets`、`asr_transcripts`、`subtitle_segments`、`task_events_outbox` |
| `file_db` | file-service | `svc_file` | `migrator_file` | — | `files`、`file_versions`、`outbox_event` |
| `notification_db` | notification-service | `svc_notify` | `migrator_notify` | — | `notifications`、`notification_prefs` |
| `report_db` | report-service | `svc_report` | `migrator_report` | — | `usage_daily`、`billing_items`、`qa_stats` |
| `audit_db` | audit-service | `svc_audit` | `migrator_audit` | — | `audit_logs` |

要点：

- **`media_job_db` 被刻意不创建** —— 媒体派生数据并入 `task_db`（DB 书 §1）。
- 运行角色**永不授予 DDL 权限**；口令经 K8s Secret + SealedSecrets 注入（DB 书 §2）。
- `game_locale_units` 表也挂在既有 `project_db`，不新开库（游戏本地化模块设计书 §10.1）。

## 2. 命名约定

以下为文档中**观察到**的约定（文档未将其写成显式规范）：

- **表**：`snake_case`，多数为复数（`users_profile`、`org_members`、`glossary_versions`、`media_assets`、`asr_transcripts`、`subtitle_segments`、`billing_items`、`qa_stats`、`audit_logs`、`file_versions`）；例外是单数复合名词：`users_credential`（原文如此）、`task_media_items`、`task_events_outbox`、`outbox_event`。
- **索引**：普通 / 部分索引用 `idx_<table>_<cols>`，唯一索引用 `uq_<table>_<cols>`，例如 `uq_terms_project_source`、`idx_user_profile_email_unique`。
- **分区子表**：HASH 分区为 `<table>_p00..p15`，RANGE 分区为 `<table>_YYYY_MM`。
- **Outbox 表列结构在各库完全一致**：`id, event_id UUID, aggregate_type, aggregate_id, event_type, payload JSONB, schema_version INT DEFAULT 1, created_at`。
- **跨库引用一律为逻辑引用，不建物理外键**：`users_credential.org_id → user_db.orgs`、`users_profile.id = auth_db.users_credential.id`、`tasks.source_file_id → file_db.files.id`、`task_media_items.result_file_id → file_db.files.id`。

## 3. 分区策略

| 表 | 方式 | 粒度 | 理由 |
|---|---|---|---|
| `project_db.translation_memory` | HASH by `project_id` | 16 分区 | 百万级句对写入分散 + partition pruning |
| `project_db.tm_vectors` | **不分区** | — | HNSW 本身近似检索足够，千万级再评估 |
| `report_db.usage_daily` | RANGE by `usage_date` | 月粒度，滚动创建 | 按月归档 |
| `audit_db.audit_logs` | RANGE by `occurred_at` | 月粒度，滚动创建 | 用 DROP / DETACH PARTITION 做元数据操作 |
| `task_db.{tasks,task_media_items,asr_transcripts,subtitle_segments}` | **暂不分区** | — | 50–3000 用户量级增长可控；阈值 5000 万行或 P95 劣化后再评审 |

分区维护（预建未来分区 + 清理过期分区）由 **worker-service** 承担（DB 书 §6）。

## 4. pgvector 与 TM 检索

- 扩展：`CREATE EXTENSION IF NOT EXISTS vector;`（pgvector 0.8.6，ADR-30）
- 向量列：`tm_vectors.embedding vector(1024)`，对应 **bge-m3** 嵌入维度
- 索引：`CREATE INDEX idx_tm_vectors_hnsw ON tm_vectors USING hnsw (embedding vector_cosine_ops);`
- HNSW 调参起点：`m=16, ef_construction=64`
- 精确匹配伴随索引：`idx_tm_exact_match ON translation_memory (project_id, source_lang, target_lang, source_hash)`，其中 `source_hash = sha256(normalize(source_text))`

**TM 检索算法**（逻辑设计书 §2.3）——三路并行后加权：

| 通道 | 判定 |
|---|---|
| 精确 | `source_hash` 命中 |
| 模糊（trigram） | `pg_trgm.similarity > 0.5` |
| 语义（向量） | `pgvector.cosine_distance < 0.2` |

综合分：`0.6 · vector_sim + 0.3 · trgm_sim + 0.1 · exact_boost`

**性能基线**（技术基线书 §3.2）：300 万句段检索 < 50 ms（`hnsw.ef_search=40`），16 个 HASH 分桶。

## 5. CDC 与 Outbox

| 逻辑库 | Outbox 表 | Publication | Debezium connector | 目标 topic 前缀 |
|---|---|---|---|---|
| `task_db` | `task_events_outbox` | `task_outbox_pub` | `cats-task-outbox-connector` | `task.events` / `task.media.*.*` |
| `project_db` | `outbox_event` | `project_outbox_pub` | `cats-project-outbox-connector` | `project.events` |
| `user_db` | `outbox_event` | `user_outbox_pub` | `cats-user-outbox-connector` | `user.events` |
| `file_db` | `outbox_event` | `file_outbox_pub` | `cats-file-outbox-connector` | `file.events` |

`auth_db` / `notification_db` / `report_db` / `audit_db` **不接 CDC** —— 它们是事件终点，不是发布方（DB 书 §8.1）。

**Debezium 配置**（`task_db` 示例，DB 书 §8.2）：

```
plugin.name=pgoutput
slot.name=task_outbox_slot
table.include.list=public.task_events_outbox
transforms.outbox.type=io.debezium.transforms.outbox.EventRouter
transforms.outbox.route.by.field=event_type
transforms.outbox.route.topic.replacement=${routedByValue}
heartbeat.interval.ms=10000
```

PostgreSQL 侧：`ALTER SYSTEM SET wal_level='logical'`、
`CREATE PUBLICATION task_outbox_pub FOR TABLE task_events_outbox`、
角色 `debezium_task WITH REPLICATION`。

运维约定：slot lag > 500 MB 告警；已确认转发的 outbox 行在 7 天后由 worker-service 清理。

## 6. 迁移工具

| 语言 | 工具 | 理由 |
|---|---|---|
| Rust | `sqlx-migrate`（CI 跑 `sqlx migrate run --dry-run`） | 原生集成，纯 SQL 迁移文件 |
| Python | Alembic | 支持自动生成 diff |
| Node.js / TypeScript | Prisma Migrate | 与 TS 类型生成集成 |
| 其余非 Python | Flyway（兜底） | 语言维度细化 |

策略：**Expand-Contract**，作为 Argo CD `PreSync` Hook Job 执行。

已落地的迁移文件：

- `crates/auth-service/migrations/0001_init.sql`
- `crates/auth-service/migrations/0002_add_email.sql`
- `crates/auth-service/migrations/0003_refresh_token_revoke.sql`
- `crates/auth-service/migrations/0004_audit_log.sql`
- `crates/user-service/migrations/0001_init_user_db.sql`

生产环境建索引必须用 `CREATE INDEX CONCURRENTLY` 并标注 `-- sqlx-migrate: no-transaction`。

## 7. 保留策略与高可用

| 数据 | 策略 |
|---|---|
| `task_db.tasks` | 在线 180 天 → Parquet 归档后删除；free / trial 可为 30 天 |
| `file_db.files` | 软删除 `status='deleted'` + 30 天后物理清理 |
| `project_db.translation_memory` / `terms` | 长期保留，不自动过期 |
| `audit_db.audit_logs` | 在线 180 天，之后用 `DETACH PARTITION`（**不是 DROP**）转冷存储，保留 ≥ 3 年 |
| `notification_db.notifications` | 90 天硬删除 |

**高可用**：CNPG 1 主 2 备（同步 + 异步流复制），WAL 连续归档 + 每日全量备份，全量保留 30 天 / WAL 保留 7 天，季度恢复演练。

**监控**：所有逻辑库启用 `pg_stat_statements` + `postgres_exporter`；Grafana 对 P95 > 200 ms 告警。

## 8. 跨库访问红线

运维设计书 §10.5 规定：

- **禁止**：服务 A 直连服务 B 的数据库、跨服务物理外键、跨服务事务（XA / Saga）
- **允许**：API 调用、由事件派生数据、Kafka 传播
- **唯一例外**：`report-service` 通过 `svc_report_ro` 只读访问 `task_db` / `project_db` 的 `tasks` 与 `task_media_items`

> 架构书 §5.2 写的是「禁止跨库授权」的绝对规则，与上述例外冲突。已记录在 [Known Issues](/Known-Issues)。

## 相关页面

- [Architecture](/Architecture) — 服务与数据边界
- [API Reference](/API-Reference) — 接口与事件契约
- [Deployment](/Deployment) — 数据库高可用部署
