# API Reference — 接口参考

> 本页区分**磁盘上真实存在**的契约文件与**仅存在于 Markdown 设计文档**的接口。
> 两者的差异本身就是重要信息，已在 §5 列出。

## 1. REST 接口

### 1.1 auth-service

| Method | Path | 用途 | 鉴权 | 状态 |
|---|---|---|---|---|
| POST | `/v1/auth/login` | 账号密码登录，返回 JWT access / refresh | 无 | ✅ 已实现 |
| POST | `/v1/auth/refresh` | refresh_token 换新 access_token | refresh token 本身 | ✅ 已实现 |
| POST | `/v1/auth/logout` | 吊销当前 Session | Bearer | ✅ 已实现 |
| GET | `/v1/auth/me` | 当前用户信息 | Bearer | ✅ 已实现 |
| GET | `/healthz` | 健康检查，永远返回 200 `{status, service}` | 无 | ✅ 已实现 |
| POST | `/v1/auth/oidc/callback` | OIDC 回调换取 Token | 无 | ⬜ 远期，未实做 |
| GET | `/v1/auth/roles` | 角色 / 权限定义列表 | Bearer + `role:admin` | ⬜ 未实做 |
| POST | `/v1/auth/roles/{role_id}/bindings` | 绑定角色到用户 | Bearer + `role:admin` | ⬜ 未实做 |

### 1.2 user-service

设计文档列出 7 个端点，**实际实现 4 个**：

| Method | Path | 状态 |
|---|---|---|
| GET | `/v1/users/{id}` | ✅ |
| PUT | `/v1/users/{id}` | ✅ |
| POST | `/v1/users` | ✅ |
| GET | `/v1/orgs/{id}/members` | ⬜ 设计 |
| POST | `/v1/orgs/{id}/members/invite` | ⬜ 设计 |
| GET | `/v1/orgs/{id}/subscription` | ⬜ 设计 |
| PUT | `/v1/orgs/{id}/subscription` | ⬜ 设计 |

> 接口设计书 §6.2.1 列有 `GET /v1/users/me`，但模块设计书 §11.2 明确指出**物理服务没有该端点**。以模块设计书为准。

### 1.3 project-service

| Method | Path |
|---|---|
| POST | `/v1/projects` |
| GET | `/v1/projects/{id}` |
| GET | `/v1/projects/{id}/glossary` |
| POST | `/v1/projects/{id}/glossary` |
| PUT | `/v1/projects/{id}/glossary/{term_id}` |
| GET | `/v1/projects/{id}/tm/search`（参数 `q, source_lang, target_lang, top_k`） |
| PUT | `/v1/projects/{id}/compliance-policy` |

### 1.4 task-service

| Method | Path | 备注 |
|---|---|---|
| POST | `/v1/tasks` | |
| GET | `/v1/tasks/{id}` | |
| GET | `/v1/tasks/{id}/events` | SSE 事件流 |
| POST | `/v1/tasks/{id}/cancel` | |
| POST | `/v1/tasks/{id}/retry` | |
| POST | `/internal/v1/tasks/{id}/stage-progress` | 内部，mTLS，`Idempotency-Key = event_id` |

### 1.5 file-service

| Method | Path | 备注 |
|---|---|---|
| POST | `/v1/files/presign-upload` | 预签名上传 |
| POST | `/v1/files` | |
| GET | `/v1/files/{id}` | |
| GET | `/v1/files/{id}/download` | |
| POST | `/v1/files/{id}/versions` | mTLS |
| DELETE | `/v1/files/{id}` | 软删除 |

### 1.6 其余服务

| 服务 | 端点 |
|---|---|
| notification-service | `WS /v1/ws/notify`、`GET /v1/notifications`、`POST /v1/notifications/{id}/read`、`PUT /v1/notification-prefs`、`POST /v1/notify/test` |
| report-service | `GET /v1/reports/usage`、`GET /v1/reports/billing`、`GET /v1/reports/qa-stats`（均需 `role:org_admin`） |
| audit-service | `GET /v1/audit-logs`、`GET /v1/audit-logs/{id}`（均需 `role:platform_admin`） |
| translation-core（内部） | `GET /internal/v1/translation-core/cache-stats`、`POST /internal/v1/translation-core/cache/invalidate` |
| 媒体服务（仅内部） | `GET /internal/health`、`GET /internal/metrics` |

## 2. gRPC 契约（磁盘实况）

`proto/cats/v1/` 下**只有 4 个文件**，全部 `package cats.v1`，
全部 `option go_package = "github.com/cats/proto/v1;catsv1"`。

| 文件 | Service | RPC |
|---|---|---|
| `auth.proto` | `AuthService` | `Login`、`RefreshToken`、`ValidateToken` |
| `media.proto` | `MediaProcessingService` | `TranscribeAudio`、`ExtractOCR`、`BurnSubtitles` |
| `translation_core.proto` | `TranslationCoreService` | `MatchTM`、`TranslateSegment`、`RunQA`、`BatchTranslate` |
| `common.proto` | *(无 service)* | 消息与枚举：`ErrorBody`、`Pagination`、`PageMeta`、`ErrorCode`、`LanguageCode`、`TaskStatus` |

### 2.1 消息与枚举

- `auth.proto`：`LoginRequest{username, password, tenant_id}`、
  `LoginResponse{access_token, refresh_token, expires_in, user_id, tenant_id, repeated roles}`、
  `RefreshTokenRequest/Response`、
  `ValidateTokenRequest{token}`、
  `ValidateTokenResponse{valid, user_id, tenant_id, repeated permissions}`
- `media.proto`：`SubtitleSegment{index, start_time_ms, end_time_ms, text, confidence}`、
  `TranscribeAudioRequest{file_id, audio_url, LanguageCode spoken_language, prompt_vad}`、
  `OCRBoundingBox{x, y, width, height, text, confidence}`、
  `ExtractOCRRequest{file_id, image_url, repeated target_langs}`、
  `BurnSubtitlesRequest{video_file_id, repeated subtitles, font_family, font_size}`
- `translation_core.proto`：`TMMatchItem{tm_id, source_text, target_text, similarity, is_exact}`、
  `TermItem{source_term, target_term, forbidden}`、
  `TranslateSegmentRequest{segment_id, source_text, source_lang, target_lang, injected_terms, tm_hints, model_provider, fail_closed}`、
  `QAViolation{rule_id, rule_category, message, start_pos, end_pos, severity}`、
  `RunQARequest/Response{passed, violations}`

**枚举**：

- `LanguageCode`：`LANG_ZH_CN, LANG_ZH_TW, LANG_EN_US, LANG_JA_JP, LANG_KO_KR, LANG_DE_DE, LANG_FR_FR, LANG_ES_ES, LANG_RU_RU`
- `TaskStatus`：`PENDING, PARSING, TRANSLATING, QA_REVIEWING, RENDERING, COMPLETED, FAILED`

## 3. OpenAPI

| 文件 | 版本 | 覆盖范围 |
|---|---|---|
| `api/openapi/cats-openapi-v1.yaml` | 1.0.0 | `/auth/login`、`/projects`（GET/POST）、`/tasks`（POST）。无 `components.schemas.ErrorBody`（共 91 行） |
| `api/openapi/cats-openapi-v1.0.1.yaml` | 1.0.1 | 增加 `/auth/refresh`、`/auth/logout`、`/auth/me`、`/healthz`；含 `components.schemas.{ErrorBody, ErrorCode, Pagination}` 与 `components.responses.{BadRequest, Unauthorized, NotFound, Conflict, RateLimited, InternalError}`（共 346 行） |

## 4. Kafka 事件

### 4.1 Topic 规划

命名规则 `<domain>.<entity>.<event>`：

| Topic | Partition Key | 分区 | 副本 | 保留 |
|---|---|---|---|---|
| `user.events` | `org_id` | 6 | 3 | 7 天 |
| `project.events` | `project_id` | 6 | 3 | 7 天 |
| `task.events` | `task_id` | 12 | 3 | 14 天 |
| `task.media.asr.requested` / `.completed` | `task_id` | 6 | 3 | 3 天 |
| `task.media.ocr.requested` / `.completed` | `task_id` | 6 | 3 | 3 天 |
| `task.media.subtitle.requested` / `.completed` | `task_id` | 6 | 3 | 3 天 |
| `task.media.office.requested` / `.completed` | `task_id` | 6 | 3 | 3 天 |
| `task.media.render.requested` / `.completed` | `task_id` | 6 | 3 | 3 天 |
| `audit.events` | `org_id` | 6 | 3 | 90 天 |
| `notification.events` | `user_id` | 6 | 3 | 3 天 |
| `<topic>.retry.<N>`（N=1,2,3） | 同源 | 同源 | 3 | 同源 |
| `<topic>.dlq` | 同源 | 同源 | 3 | 30 天 |

`file.events` 由 `file-service` 产出（`file.uploaded`、`file.version_added`），但**在架构书 §6.2 的 topic 表中没有对应行**。
`auth.events` 未单独建 topic，接口设计书写明「复用 `user.events`」。

### 4.2 事件类型

- `user.events`：`user.created`、`org.member_added`、`org.subscription_changed`
- `project.events`：`project.glossary_updated`、`project.tm_updated`、`project.compliance_policy_changed`
- `task.events`：`task.created`、`task.completed`
- `file.events`：`file.uploaded`、`file.version_added`
- 媒体：`task.media.{asr,ocr,subtitle,office,render}.{requested,completed}`

### 4.3 消费约定

- **重试链**：重试 1（10s）→ 重试 2（1min）→ 重试 3（10min）→ `.dlq`
- **Consumer Group**：命名 `<service>-group`（如 `notification-service-group`），组内实例数 ≤ 分区数
- **幂等**：`dedup:{event_id}` Valkey key，TTL 24h + 业务表唯一约束兜底

## 5. 契约漂移（设计文档 vs 磁盘实况）

| 项 | 设计文档 | 磁盘实况 |
|---|---|---|
| `AuthInternal { rpc AuthCheck }` | 接口设计书 §3.1，package `cats.auth.v1` | ❌ 不在任何 `.proto` |
| `ProjectInternal { GetGlossary, SearchTM }` | 接口设计书 §3.3，package `cats.project.v1` | ❌ 不在磁盘 |
| `TranslationCore { Translate(stream), TranslateBatch, TMMatch, QACheck }` | 接口设计书 §3.10，package `cats.translation.v1` | ⚠️ 方法名不一致：磁盘上是 `MatchTM` / `TranslateSegment` / `RunQA` / `BatchTranslate` |
| `UserService { GetUser, CreateUser, UpdateUser, GetMe }` | 接口设计书 §6.2.3，声称路径 `proto/cats/v1/user.proto` | ❌ 该文件不存在 |
| proto 目录结构 | 接口设计书 §5：`proto/cats/auth/v1/`、`project/v1/`、`task/v1/`、`translation/v1/` | ⚠️ 实际是扁平布局 `proto/cats/v1/*.proto` |
| `media_type` 枚举 | OpenAPI：`[TEXT, AUDIO, VIDEO, PDF, OFFICE, GAME]`；接口设计书与 DB 书：`{text, audio, video, pdf, docx, xlsx, pptx, odt, ods, odp, gif, webp}` | ⚠️ 三方不一致 |

## 6. 错误码

### 6.1 分类

| 类别 | 前缀 | v1.0 条数 |
|---|---|---|
| 客户端请求 | `invalid_*` | 5 |
| 鉴权 | `*token*` / `*credentials*` | 8 |
| 资源 | `*_not_found` / `*_conflict` | 6 |
| 限流 / 配额 | `rate_limited` / `quota_exceeded` | 2 |
| 服务端 | `server_*` | 4 |
| 业务规则 | `*_inactive` / `*_mismatch` 等 | 3 |
| **合计** | — | **28 条（去重后 27 unique）** |

### 6.2 代表性错误码

| 枚举 | HTTP | 含义 | 客户端可否重试 |
|---|---|---|---|
| `invalid_request` | 400 | 请求体缺少必填字段 | ✗ |
| `unsupported_version` | 400 | API 版本不兼容 | ✗ |
| `invalid_credentials` | 401 | 用户名 / 密码错 | ☐ 防爆破 |
| `token_expired` | 401 | access_token 过期 | ✅ 自动 refresh |
| `token_revoked` | 401 | jti 已被撤销（轮换 / logout） | ✗ 强制重登 |
| `invalid_authorization_scheme` | 401 | 非 `Bearer` scheme | ✗ |
| `user_inactive` | 401 | 用户被禁用 | ✗ |
| `user_not_found` | 404 | user_id 不存在 | ✗ |
| `token_not_found` | 404 | jti 找不到 | ✗ |
| `email_conflict` | 409 | email 已注册 | ✗ |
| `token_already_revoked` | 409 | jti 已撤销（幂等保护） | ✗ |
| `operation_not_permitted` | 403 | RBAC 拒绝 | ✗ |
| `rate_limited` | 429 | API QPS 超限 | ✅ 指数退避 |
| `quota_exceeded` | 429 | 用户配额超限 | ✗ |
| `server_error` | 500 | 内部未捕获错误 | ✅ |
| `server_misconfigured` | 500 | 启动时配置缺失 | ✗ |
| `dependency_unavailable` | 503 | DB / Kafka / Redis 不可用 | ✅ |
| `dependency_timeout` | 504 | 下游调用超时 | ✅ |

### 6.3 传输格式

REST `ErrorBody` 三字段：`{error (enum), message, detail?}`。

响应头：`X-Cats-Request-Id`、`X-Cats-Error-Code`（与 body 冗余，供网关快速路径）、401 时的 `WWW-Authenticate: Bearer realm="cats", error="invalid_token"`。

gRPC 侧 `details` 承载序列化后的同一份 `ErrorBody`。

示例：

```json
{"error":"token_expired","message":"auth.error.token_expired","detail":"expired at 2026-09-11T18:00:00Z, use /v1/auth/refresh to renew"}
```

### 6.4 告警分级（**尚未实现**）

| 条件 | 级别 | 动作 |
|---|---|---|
| `server_error` | P1 | page on-call |
| `dependency_unavailable` | P1 | page on-call |
| 同一 `user_id` 的 `invalid_credentials` 5 分钟内 ≥ 10 次 | P2 | 疑似爆破 → 临时锁定 30 min + Slack `#security-alerts` |
| `rate_limited` | P3 | 仅观测，Slack `#observability` |

> 状态：**Alertmanager 规则仍是草稿**，未实现。

## 相关页面

- [Architecture](/Architecture) — 同步 / 异步边界
- [Data Model](/Data-Model) — 8 逻辑库与 Outbox
- [Services](/Services) — 契约文件在仓库中的位置
