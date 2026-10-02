# Technology Baseline — 技术基线

> 主体内容出自 `doc/02-基础设计/技术选型/CATs_技术基线_v1.0.md`（下称「基线书」）。
> 该文档是全套文档中**唯一审批栏完整签署**的文件，其余设计书的审批栏为空白草稿状态。

## 1. 锁定基线

| 组件 | 版本 | 备注 |
|---|---|---|
| rustc / cargo | **1.98.0**（2026-08-20 发布） | 2026-08-26 锁定；`rust-toolchain.toml` 同步 |
| Rust edition | **2021** | 2024 edition 待生态稳定后评估 |
| PostgreSQL | **18.6** | 跳过 18.5（已知被跳版本） |
| pgvector | **0.8.6** | 与 PG 18.6 兼容；HNSW 首选 + IVFFlat 备选 |
| CloudNativePG | **1.30+** | barman-cloud 备份、流复制 |
| actix-web | **4.x**（crate `4.9+`） | 替代 axum（决议 QA-022） |
| Tokio | **1.x**（crate `1.40+`） | |
| Tauri | **2.x**（crate `2.1+`） | Rust 核心 + Svelte 5 WebView |
| Svelte | **5** | 客户端内前端 + TypeScript |
| Next.js | **14+**（App Router） | Web 控制台 / BFF |

**镜像基线**：

| 用途 | 镜像 |
|---|---|
| PG | `postgres:18.6` / `pgvector/pgvector:pg18-trixie` |
| CNPG | `18.6-system-trixie` |
| CI runner | `rust:1.98.0-slim-bookworm` |
| Rust builder | `cc-debian12` |
| Node builder | `nodejs20-debian12` |
| 运行时 | `gcr.io/distroless/cc-debian12:nonroot` |
| LLM 推理 | `debian:12-slim` |

## 2. 基础设施版本

| 组件 | 版本 | 来源 |
|---|---|---|
| Kafka | **3.x+**，KRaft 模式，3 broker 起步，RF=3 | 技术选型书 ADR-20 |
| Valkey | 未标注精确版本 | ADR-19；替代 Redis 7.4+ 的 RSALv2/SSPL 许可变更 |
| K3s | 未标注精确版本 | 基线书 §4.3 |
| Envoy Gateway | 未标注精确版本 | 基线书 §4.3 |
| Keycloak | **26.x** | ADR-008（需要原生 Refresh Token 轮换） |
| cert-manager 证书 TTL | **24h**，前 12h 自动续期 | ADR-009 |

> **缺口**：MetalLB、PgBouncer、Harbor、Argo CD、Debezium、Prometheus、Grafana、Loki、Tempo、OTel Collector、MinIO、Tesseract、PaddleOCR、ffmpeg、LibreOffice、Python、Node.js 均**未标注精确版本**（仅 `nodejs20-debian12` 隐含 Node 20）。见 [Known Issues](/Known-Issues)。

## 3. 本地 LLM 推理栈（ADR-010）

| 组件 | 选择 |
|---|---|
| 推理框架 | **vLLM 0.6.x** |
| 模型 | **Qwen2.5-7B-Instruct-AWQ**（4-bit，约 5 GB） |
| 统一接入层 | **LiteLLM**（抽象为 OpenAI 兼容协议） |

策略为「C」：合规流量走本地 vLLM + Qwen，非合规流量走云端，LiteLLM 统一接入。

被否决的方案：全本地（硬件投入大）、全公有云（合规不可用）、8×H100 跑 70B（约 $300K，ROI 不匹配）。

## 4. Rust crate 版本锁定

出自 `doc/02-基础设计/技术选型/CATs_Rust技术选型书_v1.0.md` §17，并附再锁周期：

| Crate | 版本 | 周期 | Crate | 版本 | 周期 |
|---|---|---|---|---|---|
| tokio | 1.40+ | 6mo | rustls | 0.23+ | 6mo |
| actix-web | 4.9+ | 6mo | tauri | 2.1+ | 6mo |
| rdkafka | 0.36+ | 6mo | criterion | 0.5+ | 12mo |
| tonic | 0.12+ | 6mo | proptest | 1.5+ | 12mo |
| sqlx | 0.8+ | 6mo | mockall | 0.13+ | 12mo |
| serde | 1.0+ | 永久 | redis | 0.27+ | 6mo |
| prost | 0.13+ | 12mo | testcontainers | 0.20+ | 6mo |
| tracing | 0.1+ | 12mo | validator | 0.18+ | 12mo |
| opentelemetry | 0.27+ | 6mo | jsonwebtoken | 9.3+ | 12mo |
| reqwest | 0.12+ | 6mo | argon2 | 0.5+ | 永久 |
| thiserror / anyhow | 1.0+ | 永久 | ring | 0.17+ | 永久 |

§19.1 追加：`tokio-tungstenite 0.24+`、`sqlx-migrate 0.8+`、`deadpool-redis 0.18+`、`aws-sdk-s3 1.55+`、`metrics 0.23+`、`keyring 3.6+`、`secrecy 0.8+`、`zeroize 1.8+`、`cron 0.12+`、`rayon 1.10+`、`kube 0.95+`、`ffmpeg-next 7.1+`、`image 0.25+`、`cargo-nextest 0.9+`、`cargo-deny 1.16+`、`cargo-audit 0.21+`。

**可选**（§19.2）：`wiremock 0.6+`、`rstest 0.21+`、`tokio-test 0.4+`、`oauth2 5.0+` / `openidconnect 3.5+`、`webp 0.3+`、`gif 0.13+`、`lopdf 0.34+`、`bollard 0.15+`。

## 5. pgvector 性能基线

| 指标 | 目标 |
|---|---|
| 300 万句段检索延迟 | **< 50 ms**（`hnsw.ef_search=40`） |
| HASH 分桶 | 16 |
| HNSW 调参起点 | `m=16`，`ef_construction=64` |

## 6. 基线内部的不一致

| 项 | 冲突 |
|---|---|
| Builder 镜像 | Rust 选型书 §14.2 的 Dockerfile 模板写 `rust:1.83-slim-bookworm`，而同书 §3.1 与基线书都要求 `rust:1.98.0-slim-bookworm` —— 模板属陈旧样例 |
| `actix-web` | Rust 选型书 §19.1 把它列为必选依赖、§5.1 标为「强制」，但同一份文档的 §19.3「不采用的依赖」表里又列了 `actix-web`，理由写「与 Tokio 不完全兼容」—— 应为早期 axum 方案的复制残留 |
| ADR-003 升版引用 | 技术基线书与选型书都引用「ADR-003 v1.1」，但磁盘上只有 `CATs_ADR-003_数据存储选型_v1.0.md`，**v1.1 文件不存在**（悬空引用） |

## 相关页面

- [Architecture](/Architecture) — 组件在架构中的位置
- [Data Model](/Data-Model) — PG / pgvector 使用方式
- [Known Issues](/Known-Issues) — 全部已记录的不一致
