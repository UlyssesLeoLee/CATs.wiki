# CI/CD — 持续集成与交付

> 本页内容来自 `ci/github-actions/` 下的 8 份 workflow 与 `ci/scripts/` 下的 5 个 PowerShell 脚本。

## 1. 流水线总览

| Workflow 文件 | 名称 | 触发条件 | 关键 env |
|---|---|---|---|
| `ci-rust-fmt.yaml` | `ci-rust-fmt` | push / PR：`main`、`develop`、`feature/**`；手动 | — |
| `ci-rust-clippy.yaml` | `ci-rust-clippy` | 同上 | `CARGO_TERM_COLOR=always` |
| `ci-rust-build.yaml` | `ci-rust-build` | 同上 | `RUST_BACKTRACE=full` |
| `ci-rust-test.yaml` | `ci-rust-test` | 同上 | `RUST_BACKTRACE=full`、`LLVM_PROFILE_FILE=target/coverage/%p-%m.profraw` |
| `ci-rust-deny.yaml` | `ci-rust-deny` | 同上 + `schedule` 定时 | `CARGO_TERM_COLOR=always` |
| `ci-proto-check.yaml` | `ci-proto-check` | 同上 + `paths` 过滤（proto 变更） | — |
| `ci-helm-lint.yaml` | `ci-helm-lint` | 同上 | — |
| `ci-docker-build.yaml` | `ci-docker-build` | push 到 `main` / `v*` tag，PR 到 `main` | `REGISTRY=harbor.cats.internal`、`IMAGE_PREFIX=cats` |

所有 workflow 统一设置：

```yaml
group: ${{ github.workflow }}-${{ github.ref }}
cancel-in-progress: true
```

即同一分支上的新提交会**取消同组正在运行的旧任务**。

## 2. 分支约定

CI 监听的分支名是 `main`、`develop`、`feature/**`。

> 仓库当前实际开发主分支为 `dev`（见根 `README.md` 与本地分支列表），与 CI 配置里的 `develop` 不一致。
> 详见 [Known Issues](/Known-Issues)。

## 3. 镜像仓库

`ci-docker-build` 推送目标为内部 registry：

```
REGISTRY=harbor.cats.internal
IMAGE_PREFIX=cats
```

镜像构建使用 `deploy/docker/Dockerfile.rust`（后端多阶段构建）与 `deploy/docker/Dockerfile.client`（客户端）。

## 4. 本地等价命令

`ci/scripts/` 提供与流水线对应的本地脚本：

| 脚本 | 对应 |
|---|---|
| `lint-all.ps1` | fmt + clippy 批量执行 |
| `test-all.ps1` | `cargo test` 批量执行 |
| `proto-gen.ps1` | `ci-proto-check` 之前的代码生成 |
| `dev-up.ps1` | 起本地 PG 18.6 + pgvector 0.8.6 + 8 逻辑库 |
| `dev-down.ps1` | 停本地环境 |

裸 cargo 等价命令：

```bash
cargo fmt --all -- --check
RUSTFLAGS='-D warnings' cargo clippy --workspace --all-features --all-targets
cargo build --workspace
cargo test --workspace --all-features
cargo deny check licenses
```

## 5. 覆盖率

`ci-rust-test` 设置 `LLVM_PROFILE_FILE=target/coverage/%p-%m.profraw`，即使用 LLVM 原生覆盖率插桩，产物落在 `target/coverage/`。覆盖率基线要求见 [Testing](/Testing)。

## 6. 部署侧产物

| 目录 | 内容 |
|---|---|
| `deploy/helm/` | 18 个 Helm chart |
| `deploy/k3s/` | Kafka StatefulSet、Kafka Topic 声明 |
| `deploy/argocd/` | ArgoCD ApplicationSet |
| `deploy/kustomize/` | Kustomize overlay |
| `deploy/scripts/` | `cargo-build-backend.py`、`mvp-backend-up.sh` |

详见 [Deployment](/Deployment)。
