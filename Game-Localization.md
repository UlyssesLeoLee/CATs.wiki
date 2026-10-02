# Game Localization — 游戏本地化

> 内容出自 `doc/03-详细设计/模块设计/CATs_游戏本地化模块设计书_v1.0.md`（文档编号 CATs-DD-MOD-003，状态：**草稿**，2026-08-18）。
> 另需注意：`game-localization-service` 本身**尚未出现在**架构书的服务清单与数据库设计书中，属提案阶段（见 §8）。

## 1. 四类问题

| 环节 | 要解决的问题 |
|---|---|
| **① 抽取** Extract | 从引擎工程 / 构建产物中无损抽出字符串，并记录回写所需的全部上下文 |
| **② 保护** Protect | 富文本标签、占位符、复数规则、性别屈折在翻译中原样保留或按目标语言规则重排 |
| **③ 回写** Inject | 以引擎可读格式写回，且不破坏工程结构 |
| **④ 验证** Verify | UI 溢出 / 截断、缺字检测、伪本地化、真机截图回归 |

## 2. 适配器接口

`domain::ports::EngineAdapter` 只有三个方法：`extract()`、`inject()`、`protect_rules()`。

引擎差异全部收敛在适配器内部；一旦字符串成为 `GameLocaleUnit`，**后续 TM / 术语 / AI / QA 全部复用 translation-core，不建第二条翻译管线**。

**`unit_id` 编码**：

| 引擎 | unit_id 格式 | 说明 |
|---|---|---|
| Unity | `unity://{guid}#{fileID}` | guid 取自 `.meta`，fileID 定位序列化对象中的字段 |
| Unreal | `unreal://{Namespace}/{Key}` | 对应 `.locres` / Localization Dashboard |
| Godot | `godot://{pot_context}/{msgid_hash}` | gettext msgctxt；因 msgid 跨语言重复故必须带 context |

## 3. Unity

### 3.1 抽取来源（按优先级）

1. 官方 `com.unity.localization` String Table Collection —— **首选**。当 Project Settings = Force Text 时按 Unity YAML 解析。
2. 自定义 `ScriptableObject` —— 需要项目方提供字段映射配置，不做通用猜测。
3. `.prefab` / `.scene` 中硬编码的 `TextMeshPro` / `Text` —— 扫描 `m_text`，**标记为反模式**，仅出只读报告，**不做自动回写**（Prefab override 链有风险）。
4. C# 内联字符串字面量 —— 静态扫描 + 启发式（`[Localizable]` 属性或正则白名单），产出「待人工确认候选清单」，**明确不承诺 100% 召回**。

### 3.2 序列化

**YAML 文本模式（Force Text）= 首选支持路径**：服务端可直接解析，无需 Unity Editor；内部 `unity_yaml_parser` 模块处理 `---` 多文档与 `!u!` 标签。

**二进制模式**在 CI 中无法脱离 Unity 解析，需要 Editor 插件（见 §6），文档明确不承诺该模式下的全自动化。

### 3.3 AssetBundle / Addressables

**不支持**对构建产物做逆向工程；只做源码工程级抽取。仅能提供构建产物的客户属于付费定制，不在标准范围内。

### 3.4 回写

把译文写入 String Table `.asset` Entry 的 `m_Localized` 字段，且**仅做定点字符串替换**，保持其余字节不变（避免 Unity 字段顺序 / GUID 变动污染 diff）。

富文本保护：在既有 `tag_protector` 模块中新增 `unity_richtext` 方言，支持 `<b>`、`<color=#RRGGBB>`、`<sprite name=...>`。

## 4. Unreal

对齐官方管线，不自造抽取逻辑：

1. 项目侧运行 **Gather Text**，或在 CI 中执行
   `UnrealEditor-Cmd.exe -run=GatherText -config=Config/Localization/Game_Gather.ini`，
   产出 `.archive`（源文本 + 已有译文）与 `.manifest`（含 Namespace / Key / SourceLocation 的源清单）。两者都是 INI-like / JSON 文本，非二进制。
2. `UnrealAdapter.extract()` 解析 `.manifest` + `.archive` → `GameLocaleUnit`；`FText.SourceLocation`（文件 + 行号）作为 `context_hint`。
3. 回写 `.archive` Entry 的 `Translation` 字段。
4. **客户端仍需自行运行 Compile Text**
   （`-run=GatherText -config=Config/Localization/Game_Compile.ini`）把 `.archive` 编译为运行时 `.locres`。
   该步骤**不由 game-localization-service 执行**（需要特定引擎版本环境），以 CI 集成文档 / 脚本形式提供。

**UAsset / DataTable**：标准路径是把 `FString` 拷贝列迁移为 `FText` 并纳入 Gather 流程（有检测脚本生成迁移报告）。兼容路径用 C# 的 `UAssetAPI`，作为**可插拔子适配器隔离在独立 sidecar 进程 / 容器**中，明确「有限支持」，不承诺通用兼容。

**复数**：`FText::Format` 使用 `{PlayerName}` / `{ItemCount}|plural(...)`。占位符 / 复数解析器按**语法方言**参数化 —— 一套核心状态机 + 三张词法规则表（同时服务 Godot gettext 与 Unity Smart Format）。

## 5. Godot（集成成本最低）

| 来源 | 处理方式 |
|---|---|
| gettext `.po` / `.pot`（Godot 4.x 推荐） | 复用标准 `polib`（不自建）；`msgctxt` → `unit_id`；`msgid_plural` / `msgstr[n]` 原生映射到 `PluralSpec` |
| CSV 翻译表（旧方案） | 逐行解析，回写时增改目标语言列，复用通用表格文件逻辑 |
| `.tscn` / `.tres` 硬编码文案 | 文本格式可解析，但**仅出只读报告**，不自动回写（场景节点树有风险） |

Godot **没有编译步骤**（`.po` 直接加载，`.mo` 可选），是唯一能做到「抽取 → 翻译 → 回写」全自动闭环且无需 Editor 的引擎，因此被推荐为**首个试点**。

## 6. 项目配置文件

`cats-gameloc.yaml` 放在客户仓库内，与 CI 配置同处（配置即代码）。关键字段：

- `engine`: `unity` | `unreal` | `godot`
- `version_hint`
- `serialization`: `text` | `binary`（仅 Unity）
- `extract.{string_tables, scan_prefabs_readonly, scan_source_literals, custom_scriptable_objects[]}`
- `placeholder_dialect`: `icu` | `printf` | `unity_smartformat` | `unreal_ftext`
- `ui_constraint_source`: `none` | `figma_export` | `engine_reported`

## 7. 集成模式

| 模式 | 适用 | 实现 |
|---|---|---|
| **CI 离线管线**（首选） | 三个引擎的文本路径 | `cats-gameloc-cli`（Rust，复用 `cats-sdk-rs`），命令 `cats-gameloc-cli extract` / `inject`，通过 REST 调 game-localization-service；结果以 Git Diff / PR 形式返回 |
| **Editor 插件** | Unity 二进制模式 / Unreal DataTable / 编辑器内预览 | Unity `com.cats.localization-plugin` UPM 包（Editor Window + 上下文内预览）；Unreal Editor Utility Widget + Python（`unreal` 模块）封装 GatherText / CompileText；Godot EditorPlugin（GDScript / C#）作为便捷入口 |

两种模式**共用同一套后端 API 契约**；插件是瘦客户端，**不重新实现 extract / inject** —— 适配器逻辑始终在服务端，只有部署模式要求时才在客户端。

## 8. UI 溢出验证（`game-qa` 子模块）

| 检查项 | 方法 | 说明 |
|---|---|---|
| 伪本地化 Pseudo-localization | 抽取时可选的伪翻译（字符长度 +30–50%、重音注入、括号边界标记） | **最高优先级、低成本、高收益**，推荐作为首个演示 |
| 字符宽度估算溢出检测 | 结合 `GameLocaleUnit.ui_constraint` 的 px 宽高（来自 Unity `RectTransform` / Unreal `UMG Slot` / Godot `Control`）+ 目标字体字符宽度表（CJK 与拉丁差异显著） | 明确是**启发式估算，非精确渲染，非最终裁决** |
| 真机 / 引擎截图回归 | Editor 插件切换语言后截图场景，与基线做像素 / 结构 diff（复用通用图像 diff） | **不在** game-localization-service 内，属插件本地能力，结果以附件上传 |
| 字体缺字检测 | 抽取翻译后的完整字符集，与客户 TTF / OTF 的 `cmap` 表比对 | 产出「缺字清单」报告 |

## 9. 数据模型与增量抽取

`game_locale_units` 表加入**既有的 `project_db`**，明确**不新建数据库**。列定义：

```
id                   BIGSERIAL PK
project_id           UUID NOT NULL REFERENCES projects(id)
engine               TEXT CHECK (engine IN ('unity','unreal','godot'))
unit_id              TEXT NOT NULL
source_text          TEXT
context_hint         TEXT
placeholders_json    JSONB
plural_json          JSONB
ui_constraint_json   JSONB
rich_text_dialect    TEXT
engine_meta_json     JSONB NOT NULL
content_hash         TEXT NOT NULL
UNIQUE (project_id, engine, unit_id)
INDEX idx_glu_project_hash ON game_locale_units(project_id, content_hash)
```

**增量策略**：只有 `content_hash` 变化或新增的 `unit_id` 进入翻译批次；未变化的直接复用 TM 100% 匹配（复用既有 TM 匹配机制，不引入新的 diff 机制）。源码中已删除的 `unit_id` 标记为 **`orphaned`**，不物理删除，带宽限期。

**部署模式**：

- **云端处理模式** —— CI 只上传含文本的 `.asset` / `.archive` / `.po`
- **本地解析模式** —— 插件 / CLI 在客户内网跑 `extract()`，只上传 `GameLocaleUnit` JSON；回写也在本地完成

文档把后者称为「对游戏客户的关键差异化能力」，前提是适配器从第一天起就能作为独立二进制分发。

## 10. 分期

| 阶段 | 范围 | 理由 |
|---|---|---|
| **Phase 1** | Godot（gettext / CSV）+ Unity（YAML 文本 String Table） | 两者都是纯文本路径，无需 Editor |
| **Phase 2** | Unreal（Gather / Compile 集成） | 工作量在文档与客户支持，不在核心解析 |
| **Phase 3** | Unity 二进制 Editor 插件、Unreal UAsset / DataTable 兼容路径、game-qa 截图回归 | — |

## 相关页面

- [Architecture](/Architecture) — 服务全景
- [Data Model](/Data-Model) — `project_db` 承载 `game_locale_units`
- [Known Issues](/Known-Issues) — 该服务尚未进入架构书服务清单
