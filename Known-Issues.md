# Known Issues — 已知问题与口径冲突

> 本页记录**仓库当前实际状态**与**文档 / 配置之间不一致**的地方。
> 原则：宁可标注缺口，不做无证据的断言。

## 1. 后端 binary 编译受 rustc 1.98 阻塞

来源：`deploy/BACKEND_STATUS_v0.1.md`（2026-09-19）

| 项 | 状态 |
|---|---|
| 数据层（PG 18.6 + pgvector 0.8.6 + 8 逻辑库 + 10 Kafka topic） | ✅ 就绪 |
| 各服务源码 | ✅ 代码就绪，已入 `main` |
| **服务 binary 编译** | ❌ **未通过** |

报错（Windows + 多 crate 并行编译时触发）：

```
error[E0463]: can't find crate for `std`
error: only metadata stub found for `rlib` dependency `core`
error: internal compiler error: could not resolve trait item being implemented
error: could not compile `cc` (lib) due to 1094 previous errors
```

已尝试的缓解手段及其结果：

- `-j 2` 限制并行 —— 仍偶发
- `cargo clean` 后重建 —— 仍偶发
- 逐 crate 顺序编译 —— 可绕过，但耗时 30–50 分钟且不可控

文档给出的根因是 rustc 1.98 在 Windows 上的 metadata 撞锁问题，彻底解决依赖 rustc 2.x，被列为 Sprint 3 / V2 范围。

> 应对路径：改用 Docker 内 Linux rustc 多阶段构建（`deploy/Dockerfile.runtime`），或等待工具链升级。

## 2. `README.md` 的 crate 数量与工作区不一致

| 口径 | 数值 | 来源 |
|---|---|---|
| 根 `README.md`「18 Crate 拓扑」 | 18 | `README.md` L123-133 |
| `Cargo.toml` `[workspace] members` | **23** | `Cargo.toml` L8-38 |

多出的成员：`m1-s0-smoke`、`cats-rbac`、`cats-ai-gateway`、`cats-mock`。

完整清单以 [Services](/Services) 为准（该页直接读自 `Cargo.toml` 与各 `main.rs`）。

## 3. License 标注冲突

| 位置 | 声明 |
|---|---|
| 根 `LICENSE` 文件 | **GNU AGPL v3**（`GNU AFFERO GENERAL PUBLIC LICENSE Version 3, 19 November 2007`） |
| GitHub 仓库 license 识别 | `AGPL-3.0` |
| `Cargo.toml` `[workspace.package] license` | `Apache-2.0` |

**结论**：仓库实际许可为 **AGPL-3.0**，以 `LICENSE` 文件与 GitHub 识别为准；`Cargo.toml` 中的 `Apache-2.0` 是遗留笔误，尚未修正。

## 4. 默认端口冲突（8090）

| 服务 | 默认端口 | Env |
|---|---|---|
| `translation-core` | 8090 | `BIND_ADDR` |
| `cats-ai-gateway`（REST） | 8090 | `REST_BIND_ADDR` |

同机同时拉起两者需显式改写其中之一的环境变量。见 [Services](/Services) 端口表。

## 5. CI 分支名与实际开发分支不一致

| 位置 | 分支 |
|---|---|
| `ci/github-actions/*.yaml` 触发分支 | `main`、`develop`、`feature/**` |
| 仓库实际开发主分支 | `dev`（另有 20+ 个 `feat/mvp-*`、`integrate/*` 分支） |

后果：向 `dev` 分支推送时，多数 workflow 不会被触发。需要统一分支命名或补一条 `dev` 触发规则。

## 6. Docker Compose 服务数与文档表述不一致

| 口径 | 数值 |
|---|---|
| `deploy/docker-compose-mvp.yml` 实际 `services:` 条目 | **15**（postgres、kafka、ai-gateway、translation-core、9 个核心服务、cats-bff、envoy） |
| `BACKEND_STATUS_v0.1.md` L22 表述 | 「docker compose up 14 service 未执行」 |

## 7. 端口与基础设施端口在 MVP 中的差异

MVP 实测环境（`BACKEND_STATUS_v0.1.md` §1）：

| 组件 | MVP 实际端口 |
|---|---|
| PostgreSQL（容器 `cats-mvp-pg`） | 56432 |
| Kafka 3.7.1 KRaft 1-broker（容器 `cats-mvp-kafka`） | 9092 |

Kafka 版本为 **3.7.1**。

## 相关页面

- [Services](/Services) — 权威端口与 crate 清单
- [Roadmap](/Roadmap) — 阶段进展
- [Documentation](/Documentation) — 文档库索引
