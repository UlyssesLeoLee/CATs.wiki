# Services — 服务清单与端口

> 本页数据直接来自 `Cargo.toml` workspace members 与各 crate `src/main.rs` 的 `BIND_ADDR` 默认值，
> 非文档转述。crate 数量以工作区实际成员为准。

## 1. 工作区规模

`Cargo.toml` 当前声明 **23 个 crate 成员**（共享层 2 + MVP 服务 9 + 翻译核心 1 + 媒体处理 6 + BFF 1 + 新增 4）。

> 注意：仓库根 `README.md`「18 Crate 拓扑」一节写的是 18，与工作区实际成员数不一致。
> 差异明细见 [Known Issues](/Known-Issues)。

## 2. 端口总表

所有服务统一约定 `GET /healthz` 作为存活探针与启动探针；端口走环境变量 `BIND_ADDR`，不在代码中写死。

| 端口 | 服务 | Env 变量 | 默认值来源 |
|---|---|---|---|
| 8081 | auth-service | `BIND_ADDR` | `crates/auth-service/src/main.rs:27` |
| 8082 | user-service | `BIND_ADDR` | `crates/user-service/src/main.rs:20` |
| 8083 | project-service | `BIND_ADDR` | `crates/project-service/src/main.rs:21` |
| 8084 | task-service | `BIND_ADDR` | `crates/task-service/src/main.rs:21` |
| 8085 | file-service | `BIND_ADDR` | `crates/file-service/src/main.rs:21` |
| 8086 | notification-service | `BIND_ADDR` | `crates/notification-service/src/main.rs:21` |
| 8087 | report-service | `BIND_ADDR` | `crates/report-service/src/main.rs:21` |
| 8088 | audit-service | `BIND_ADDR` | `crates/audit-service/src/main.rs:21` |
| 8089 | worker-service | `BIND_ADDR` | `crates/worker-service/src/main.rs:21` |
| 8090 | translation-core | `BIND_ADDR` | `crates/translation-core/src/main.rs:21` |
| 8090 | **cats-ai-gateway（REST）** | `REST_BIND_ADDR` | `crates/cats-ai-gateway/src/main.rs:41` |
| 50061 | **cats-ai-gateway（gRPC）** | `GRPC_BIND_ADDR` | `crates/cats-ai-gateway/src/main.rs:42` |
| 8091 | ingestion-service | `BIND_ADDR` | `crates/ingestion-service/src/main.rs:21` |
| 8092 | asr-service | `BIND_ADDR` | `crates/asr-service/src/main.rs:21` |
| 8093 | ocr-service | `BIND_ADDR` | `crates/ocr-service/src/main.rs:21` |
| 8094 | subtitle-service | `BIND_ADDR` | `crates/subtitle-service/src/main.rs:21` |
| 8095 | office-converter-service | `BIND_ADDR` | `crates/office-converter-service/src/main.rs:21` |
| 8096 | render-writer-service | `BIND_ADDR` | `crates/render-writer-service/src/main.rs:21` |
| 8097 | cats-bff | `BIND_ADDR` | `crates/cats-bff/src/main.rs:21` |

> **端口冲突**：`translation-core` 与 `cats-ai-gateway` 的 REST 默认端口都是 `8090`。
> 同机同时拉起两者会抢占同一端口，需要显式设置不同的 `BIND_ADDR` / `REST_BIND_ADDR`。
> 详见 [Known Issues](/Known-Issues)。

## 3. 按职责分组

### 3.1 共享层

| Crate | 作用 |
|---|---|
| `common`（包名 `cats-common`） | 共享类型、错误、日志；暴露 `version()` / `name()` 供 `/healthz` 返回应用元信息（`crates/common/src/lib.rs:39`） |
| `proto`（包名 `cats-proto`） | `tonic-build` 编译 `proto/cats/v1/*.proto` 生成的 gRPC 客户端与服务端代码 |

### 3.2 MVP 核心服务

| Crate | 职责要点 |
|---|---|
| `auth-service` | 认证；已含 e2e 测试 `tests/e2e_auth.rs`（含 `/healthz` 200 断言） |
| `user-service` | 用户；含 e2e `tests/e2e_t02.rs` |
| `project-service` | 项目 / 翻译任务容器 |
| `task-service` | 翻译任务生命周期 |
| `file-service` | 文件上传与对象存储 |
| `notification-service` | 通知分发 |
| `report-service` | 报表与统计 |
| `audit-service` | 审计日志 |
| `worker-service` | 异步任务执行 |

### 3.3 翻译核心

`translation-core` 是 MVP 阶段实现度最高的业务 crate，源码模块划分直接对应产品能力：

| 模块 | 能力 |
|---|---|
| `tm.rs` | 翻译记忆（TM）匹配与复用 |
| `glossary.rs` | 术语库强制统一 |
| `qa.rs` | 译后质量校验 |
| `ai_gateway.rs` | 对接 AI 网关发起模型调用 |
| `db.rs` | 数据访问 |
| `service.rs` | 编排层 |

### 3.4 媒体处理服务（阶段二）

`ingestion-service`（8091）负责媒体摄入，其后是 ASR（8092）、OCR（8093）、字幕（8094）、办公文档转换（8095）、渲染回写（8096）。

### 3.5 BFF

`cats-bff`（8097）是客户端 → 微服务的桥接聚合层。

### 3.6 新增 crate

| Crate | 说明 |
|---|---|
| `cats-rbac` | 角色访问控制（单一 `src/lib.rs` + `README.md`） |
| `cats-ai-gateway` | AI 网关，统一接入 GPT / Claude / Gemini / DeepSeek 等模型；模块含 `router` `provider` `compliance` `quota` `retry` `service` `api`；双端口 REST + gRPC |
| `cats-mock` | 回归测试基础设施；`data/` `db/` `http/` `infra/`（kafka、redis）四组 + `aci_emitter_helper.rs`，含回归报告 `docs/` |
| `m1-s0-smoke` | 工具链兼容性冒烟测试：`actix` `sqlx` `tauri` `tonic` `yrs` 五个 smoke 模块 |

## 4. AI 网关

`cats-ai-gateway` 是唯一同时监听 HTTP 与 gRPC 的服务：

- `REST_BIND_ADDR` 默认 `0.0.0.0:8090`，`GET /healthz`
- `GRPC_BIND_ADDR` 默认 `0.0.0.0:50061`
- 路由注册见 `crates/cats-ai-gateway/src/api/mod.rs:148`

## 5. 接口契约文件

| 路径 | 内容 |
|---|---|
| `proto/cats/v1/auth.proto` | 认证 gRPC 契约 |
| `proto/cats/v1/common.proto` | 公共类型 |
| `proto/cats/v1/media.proto` | 媒体处理 gRPC 契约 |
| `proto/cats/v1/translation_core.proto` | 翻译核心 gRPC 契约 |
| `api/openapi/cats-openapi-v1.yaml` | REST 契约 |
| `api/openapi/cats-openapi-v1.0.1.yaml` | REST 契约修订版 |

## 相关页面

- [Architecture](/Architecture) — 服务之间的调用关系
- [API Reference](/API-Reference) — 接口细节
- [Deployment](/Deployment) — 部署形态
