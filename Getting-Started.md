# Getting Started — 快速开始

> 本页命令均按仓库当前实际文件编写（`rust-toolchain.toml`、`Cargo.toml`、`ci/`、`deploy/`）。
> 若与文档库 `doc/` 描述不一致，以 [Known Issues](/Known-Issues) 记录的口径为准。

## 1. 环境要求

| 组件 | 版本 | 来源 |
|---|---|---|
| Rust | **1.98.0**（工具链锁定，`rust-toolchain.toml`） | `rust-toolchain.toml` `[toolchain] channel` |
| Cargo | 随 Rust 1.98.0，profile `minimal` | `rust-toolchain.toml` |
| 组件 | `rustc` `cargo` `rustfmt` `clippy` `rust-src` | `rust-toolchain.toml` `components` |
| PostgreSQL | **18.6** | `ci/scripts/dev-up.ps1` L45-51 |
| pgvector | **0.8.6** | `ci/scripts/dev-up.ps1` L46, L62-63 |
| Node.js | 未在仓库中锁定 | — |

> 安装 Rust 1.98.0：`rustup toolchain install 1.98.0 --component rustfmt clippy rust-src`

## 2. 克隆

```bash
git clone https://github.com/UlyssesLeoLee/CATs.git
cd CATs
```

仓库默认分支为 `main`；MVP 相关的开发主要在 `dev` 分支进行。

## 3. 构建与校验

```bash
# 全 workspace 编译（23 个 crate）
cargo build --workspace

# 格式
cargo fmt --all -- --check

# 严格 clippy
RUSTFLAGS='-D warnings' cargo clippy --workspace --all-features --all-targets

# 测试
cargo test --workspace --all-features

# 许可证白名单检查
cargo deny check licenses
```

Windows PowerShell 下 clippy 严格模式：

```powershell
$env:RUSTFLAGS = '-D warnings'
cargo clippy --workspace --all-features --all-targets
Remove-Item Env:RUSTFLAGS
```

## 4. 本地基础设施

`ci/scripts/` 提供 5 个 PowerShell 开发脚本：

| 脚本 | 用途 |
|---|---|
| `dev-up.ps1` | 在 WSL Ubuntu 24.04 上装 PG 18.6 + pgvector 0.8.6，建 8 逻辑库 + 8 user |
| `dev-down.ps1` | 停止本地开发环境 |
| `test-all.ps1` | 批量测试 |
| `lint-all.ps1` | 批量 lint |
| `proto-gen.ps1` | 由 `proto/cats/v1/*.proto` 生成 Rust 代码 |

`dev-up.ps1` 的完成判据是 `SELECT version();` 返回 `PostgreSQL 18.6 ...`（脚本 L11, L67-72）。
该脚本通过 `$env:UbuntuPW` 以管道方式向 WSL 传递口令，**不要把口令写进命令行或提交进仓库**。

> 当前阶段说明：`dev-up.ps1` 头部注释（L6-7）写明当前为「WSL PG 18.6 + pgvector」形态，后续计划升级为 kind/k3d + CNPG 1.30+。

## 5. 启动后端（MVP）

仓库提供一份 MVP 用 Docker Compose：

```bash
cd deploy
docker compose -f docker-compose-mvp.yml up -d
```

`deploy/docker-compose-mvp.yml` 中定义的容器：**postgres、kafka、ai-gateway、translation-core、auth-service、user-service、project-service、task-service、file-service、notification-service、report-service、audit-service、worker-service、cats-bff、envoy**。

启动后逐个服务探测健康端点：

```bash
curl http://localhost:8081/healthz   # auth-service
curl http://localhost:8090/healthz   # ai-gateway (REST)
```

完整端口表见 [Services](/Services)。

## 6. 客户端

客户端是 Tauri 2.x + Svelte 5，位于 `apps/cats-client/`：

```bash
cd apps/cats-client
npm install
npm run dev
```

目录包含 `src/`（Svelte 页面：Login / Projects / Translate）与 `src-tauri/`（Rust 侧 API 与命令层）。

## 7. 部署到 K3s

- 集群内对象：`deploy/k3s/`（Kafka StatefulSet、Kafka Topics）
- Helm chart：`deploy/helm/` 下 **18** 个 chart
- GitOps：`deploy/argocd/`
- 构建脚本：`deploy/scripts/cargo-build-backend.py`、`mvp-backend-up.sh`
- 镜像：`deploy/docker/Dockerfile.rust`、`Dockerfile.client`；MVP 另有 `deploy/Dockerfile.runtime`
- 边缘代理：`deploy/envoy-mvp.yaml`

详见 [Deployment](/Deployment)。

## 相关页面

- [Architecture](/Architecture) — 系统怎么分层
- [Services](/Services) — 每个 crate 干什么、监听哪个端口
- [CI/CD](/CI-CD) — 提交后会自动跑什么
- [Known Issues](/Known-Issues) — 文档与代码不一致的地方
