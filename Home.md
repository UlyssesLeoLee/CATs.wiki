# CATs

**全媒体 AI 辅助翻译 SaaS 平台** —— 把传统 CAT 工具「复制 / 粘贴 / 导入 / 导出 / 上传 / 下载」的多步流程，压缩为「看到 → 选中 → 翻译 → 确认」。

> 仓库：https://github.com/UlyssesLeoLee/CATs
> 许可：AGPL-3.0 · 主语言 Rust · 面向**局域网私有化部署**，目标规模 50–3000 并发用户。

---

## 这是什么

CATs 是一个多租户的企业级翻译平台，覆盖**文本、PDF、办公文档、音视频、截图 OCR、游戏引擎资源**六类输入形态。核心思路是让确定性的机器能力（翻译记忆 TM、术语库、标签保护）先跑，只有真正需要语义生成的句子才交给大模型，从而降低模型开销并保证专业一致性。

| 能力 | 说明 |
|---|---|
| **翻译记忆（TM）** | 精确匹配零 Token 消耗直接返回；模糊匹配走 RapidFuzz + pgvector 混合检索 |
| **术语库优先** | 权威术语构造成强约束 Prompt 注入大模型，译后再做术语校验 |
| **标签 / 占位符保护** | 富文本标签、`{placeholder}`、复数规则在翻译中原样保留或按目标语言规则重排 |
| **多模型协同** | GPT / Claude / Gemini / DeepSeek 并行调用 + 评审取优 |
| **合规 fail-closed** | 敏感项目强制路由内网私有模型，内网不可用时**直接阻断上云**而非降级 |
| **游戏本地化** | Unity / Unreal / Godot 引擎适配器，抽取 → 翻译 → 回写 → UI 溢出验证 |
| **离线与弱网** | 客户端 SQLite 离线队列 + 离线 TM 匹配，恢复后双向同步 |

## 技术栈

```
客户端      Tauri 2.x（Rust 核心 + Svelte 5 WebView）
控制台      Next.js 14+
后端        Rust 微服务 + Python，Kafka 事件驱动
AI 网关     统一接入 GPT / Claude / Gemini / DeepSeek / 本地 vLLM
存储        PostgreSQL 18.6 + pgvector 0.8.6 + Valkey
媒体处理    ASR（faster-whisper）/ OCR（PaddleOCR）/ 字幕 / Office / 渲染回写
编排        K3s + Envoy Gateway + Argo CD（GitOps）
```

版本锁定见 [Technology Baseline](/Technology-Baseline)。

## 快速开始

```bash
git clone https://github.com/UlyssesLeoLee/CATs.git
cd CATs

cargo build --workspace
cargo test --workspace --all-features
```

本地起 PostgreSQL 18.6 + pgvector + 8 逻辑库：

```powershell
./ci/scripts/dev-up.ps1
```

完整步骤见 **[Getting Started](/Getting-Started)**。

## 系统长什么样

16 个微服务分四个域：身份 / 账户域（auth、user）、项目 / 任务域（project、task）、媒体处理域（ingestion、asr、ocr、subtitle、office-converter、render-writer）、翻译核心域（translation-core），外加 file / notification / report / audit / worker 五个支撑服务。

同步链路走 Envoy Gateway → auth 鉴权 → 业务服务 → PostgreSQL；媒体处理走 Kafka 事件驱动，PostgreSQL outbox 表经 Debezium CDC 投递到 Kafka，消费端做幂等处理。

架构图、事件总线图、Outbox 事务见 **[Architecture](/Architecture)**。

## 当前状态

| 项 | 状态 |
|---|---|
| 阶段 | **M1 Sprint 2**（三阶段 M1/M2/M3 中的第一个） |
| 工作区 | **23 个 crate** |
| 数据层 | ✅ PostgreSQL 18.6 + pgvector 0.8.6 + 8 逻辑库 + 10 Kafka topic |
| 服务源码 | ✅ 12 核心服务 + translation-core + AI 网关 + BFF + Tauri 客户端 |
| **服务 binary 编译** | ❌ 受 rustc 1.98 metadata bug 阻塞（Windows + 并行编译） |

> 项目文档中「MVP 100% 完成」指的是**代码就绪层面**。binary 编译这一项未通过，报告本身就做了这个限定。完整说明见 **[Known Issues](/Known-Issues)**。

## 文档地图

本 wiki 是仓库的入口索引，**完整设计文档都在 `doc/` 目录**。按用途找：

| 你想知道 | 去这里 |
|---|---|
| 怎么跑起来 | [Getting Started](/Getting-Started) |
| 系统怎么分层、组件怎么选 | [Architecture](/Architecture) · [Technology Baseline](/Technology-Baseline) |
| 有哪些服务、各占哪个端口 | [Services](/Services) |
| 数据怎么存、怎么分库 | [Data Model](/Data-Model) |
| 接口长什么样 | [API Reference](/API-Reference) |
| 游戏本地化怎么做 | [Game Localization](/Game-Localization) |
| 怎么部署、怎么运维 | [Deployment](/Deployment) |
| 测试标准与覆盖率门槛 | [Testing](/Testing) |
| 流水线跑什么 | [CI/CD](/CI-CD) |
| 项目进展与功能清单 | [Roadmap](/Roadmap) |
| 决策记录与评审流程 | [Governance](/Governance) |
| 全量文档索引 | [Documentation](/Documentation) |
| 遇到问题先看这里 | **[Known Issues](/Known-Issues)** · [FAQ](/FAQ) |
| 参与贡献 | [Contributing](/Contributing) |

## 文档状态说明

本 wiki 对**文档与代码不一致的地方一律标注而不静默合并**。已知的主要不一致：

1. 根 `README.md` 写 18 个 crate，工作区实际 **23** 个
2. `LICENSE` 与 GitHub 识别都是 **AGPL-3.0**，`Cargo.toml` 写 `Apache-2.0`
3. 10 份 ADR 描述的是**另一代架构**（15 服务、React、PG 16、Redis 7），与架构设计书的 16 服务 / Svelte 5 / PG 18.6 / Valkey 直接冲突
4. `translation-core` 与 `cats-ai-gateway` 默认端口都是 8090
5. CI 触发分支是 `develop` / `feature/**`，实际开发在 `dev`

完整清单及出处见 **[Known Issues](/Known-Issues)**。

---

<sub>本页内容由 Mavis 依据仓库 `doc/` 文档库、代码实况与 GitHub 远端状态整理生成，每条事实均标注了来源文件与行号。</sub>
