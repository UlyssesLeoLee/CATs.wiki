# Contributing — 参与贡献

> 仓库根目录**没有** `CONTRIBUTING.md`。本页依据 `doc/05-其他/治理/CATs_開発者ガイド_v1.0.md`（CATs-IMPL-054）与 CI 配置整理，是事实上的贡献指南。

## 开工前

### 环境

| 组件 | 版本 |
|---|---|
| Rust | **1.98.0**（`rust-toolchain.toml` 自动锁定） |
| PostgreSQL | 18.6 |
| pgvector | 0.8.6 |
| Node.js | 建议 20（`nodejs20-debian12` 基础镜像隐含） |

```bash
rustup toolchain install 1.98.0 --component rustfmt clippy rust-src
```

### 本地基础设施

```powershell
./ci/scripts/dev-up.ps1     # WSL 内装 PG 18.6 + pgvector 0.8.6 + 8 逻辑库
./ci/scripts/dev-down.ps1    # 停止
```

`dev-up.ps1` 通过 `$env:UbuntuPW` 以管道方式向 WSL 传口令，**不要把口令写进命令行，也不要提交进仓库**。

## 必须通过的检查

提交前本地跑通这五条，与 CI 流水线一一对应：

```bash
cargo fmt --all -- --check
RUSTFLAGS='-D warnings' cargo clippy --workspace --all-features --all-targets
cargo build --workspace
cargo test --workspace --all-features
cargo deny check licenses
```

或用封装脚本：`./ci/scripts/lint-all.ps1`、`./ci/scripts/test-all.ps1`。

修改 `.proto` 后必须重新生成代码：

```powershell
./ci/scripts/proto-gen.ps1
```

## 硬约束（来自 workspace lint 与 CI）

- **禁止 `unsafe`** —— `workspace.lints.rust.unsafe_code = "forbid"`
- **许可证白名单** —— `deny.toml` 管控，新增依赖必须通过 `cargo deny check licenses`
- **密钥不进仓库** —— 使用 `gitleaks` 做 PR 门禁与历史回扫
- **不打印 PII / 凭据 / TM 原文** —— 适用日志规范

## 提交与分支

| 项 | 现状 |
|---|---|
| 默认分支 | `main` |
| 实际开发分支 | `dev` |
| CI 触发分支 | `main`、`develop`、`feature/**` |

> ⚠️ CI 触发的是 `develop` / `feature/**`，而实际开发在 `dev`。向 `dev` 推送时多数 workflow 不会触发。这是已知问题，见 [Known Issues](/Known-Issues) §5。

多任务并行开发时建议一个工作一个分支一个 worktree。

## 代码结构约定

所有服务统一：

- `Cargo.toml`：`name = "cats-<x>"`，`version.workspace = true`，`edition = "2021"`，`rust-version = "1.98.0"`
- `src/main.rs`：actix-web 4，`GET /healthz` 返回 `200 OK + JSON`，监听地址走 `BIND_ADDR` 环境变量
- `src/lib.rs`：暴露 `pub fn version() -> &'static str` + `pub fn name()`
- `tests/smoke.rs`：至少 1 个测试验证 `version()` / `name()`
- `README.md`：概述 + API 端点 + 数据边界 + 上下游 + 基线引用

**分层规则**（模块设计书 §1.1）：API 层 → 领域层 → 仓储层 → 基础设施层。领域层不得 import web 框架类型；仓储层是唯一允许写 SQL 的层；Outbox 写入固定在同一个仓储事务方法内。

**端口**走环境变量，**不写死**。当前端口表见 [Services](/Services)。

## 文档贡献

新增文档需遵守仓库约定（见 [Documentation](/Documentation)）：

- 顶部必须有标准元数据表格：文档编号、文档名、版本、创建日、作者、状态、密级、上游 / 下游文档、修订履历、审批栏
- 图表用 Mermaid 代码块
- 文件名格式 `CATs_<文档类型>_<主题>_<版本>.md`
- 编号遵循 `CATs-<类别>-<子系统>-<序号>`，见 [Governance](/Governance) §4

> 注意：仓库中**文件名普遍比内容版本号落后一版**（文件名 `_v1.0.md`，内容写「第 1.1 版」）。新增文档请保持两者一致。

## 许可

仓库采用 **AGPL-3.0**（见根 `LICENSE`）。贡献代码即表示同意以该许可发布。

## 相关页面

- [Getting Started](/Getting-Started) — 环境与命令
- [CI/CD](/CI-CD) — 流水线细节
- [Governance](/Governance) — 评审与文档约定
