# FAQ — 常见问题

> 来源：`doc/05-其他/运维/CATs_問い合わせ対応FAQ_v1.0.md`（CATs-OPS-FAQ-001，v1.0，2026-08-26）。
> 读者对象：客户成功一线 / SRE 值班 / 内部产品 / 销售支持。
>
> **阅读提示**：该 FAQ 部分条目提到 `billing-service`、Yjs 协同、浏览器扩展等，这些属于**与 ADR 体系同代的服务划分**，与当前架构设计书的 16 服务清单不一致。见 [Architecture](/Architecture) §7。

## 登录 / 认证

**Q：忘记密码怎么办？**
走 Keycloak 自助重置流程：登录页 → 忘记密码 → 邮箱链接 → 重置。未收到邮件时：① 检查垃圾邮件 ② 5 分钟后重发 ③ 仍未收到则升级工单。

**Q：启用了 MFA 但手机丢失？**
用 recovery code 登录（注册 MFA 时已生成 10 个一次性码）。recovery code 也丢失时，由客户支持手动重置 MFA，需企业管理员授权 + 身份核验。

**Q：SSO（OIDC / SAML）怎么接？**
客户提供 IdP metadata + 回调 URL，企业管理员在控制台「企业设置 → SSO」按 Keycloak 流程配置。首次配置需 SRE 协助验证 issuer / 签名。

**Q：多租户切换提示「无权限」？**
检查用户在该租户的角色（RBAC + ABAC）。角色正确仍报错时，附截图 + tenant ID + 用户 ID 升级工单。

## 翻译质量

**Q：翻译结果不准确 / 不通顺？**
① 检查 TM 召回 —— 可能匹配到低质量条目，引导标注 `tm.bad_match` 反馈 ② 检查术语表 —— 缺失术语会导致误译 ③ 如使用 LLM，可尝试切换模型 ④ 仍不达预期则走「质量反馈」工单。

**Q：LLM 翻译超时？**
检查 P99 延迟指标。平台侧问题查 Status page 并升级 SRE；仅客户项目问题则检查 prompt 长度 / context window。

**Q：敏感内容被阻断？**
这是**合规 fail-closed** 设计：敏感项目（`project.force_local_model=true`）调用云端 LLM 会被阻断。① 确认项目是否标记为敏感 ② 评估是否切换到本地模型 ③ **不允许绕过阻断**。

**Q：多模型投票结果差异大？**
正常现象，差异反映模型风格不同。引导用户在设置中选择主模型 + 投票权重。

## TM 召回

**Q：TM 没有匹配到相似句子？**
① 检查 TM 库是否包含该语种 ② 检查相似度阈值（**默认 0.75**）③ 检查是否启用了「上下文匹配」④ 模糊匹配（P95 < 300 ms）需 TM 库 > 1K 条，过小可能匹配不到。

**Q：TM 匹配到的译文不准确？**
用户可点 ❌ 标记为 bad_match 触发学习闭环。运营按周维度看 bad_match 率，**> 5% 触发 TM 评审**。

**Q：怎么导入 TMX / CSV？**
project-service 提供 TMX / CSV 导入。注意字段映射（`source` / `target` / `domain`），批量导入 > 10K 条走后台任务。

**Q：pgvector 检索慢？**
① 确认索引已建（`CREATE INDEX ... USING hnsw`）② TM 表行数 > 100K 需调 `ef_search` ③ 升级 SRE 评估分区或独立向量库。

## 协同冲突

**Q：多人编辑同一段落，冲突怎么解决？**
Yjs CRDT 自动合并，大多数情况无感合并；字符级冲突按时间戳保留。客户端显示「合并历史」可回滚。

**Q：协同中断 / 提示「离线」？**
检查网络。持续离线时本地 Yjs 自动保留离线编辑，重连后自动同步；超过 24 h 离线客户端提示「快照保存」。服务端异常则查 Status page + 升级 SRE。

**Q：我的修改没保存？**
① 检查浏览器控制台错误 ② 检查是否在受邀编辑的角色内 ③ 历史版本可恢复（project-service 提供 versioned history）。

## 性能

**Q：翻译速度慢？**
① 客户端网络（自查）② 服务端延迟（Status page）③ TM 库大小（> 100K 时模糊匹配可能慢）④ LLM 模型选择（本地 vs 云端）。

常规 P95 参考：**L0 < 100 ms / L1 < 300 ms / L2 < 1 s**（详见 [Testing](/Testing) §7）。

**Q：大文档导致卡顿？**
> 5K 段的文档建议分段处理；检查是否有大量 TM 浮窗（设置中可关闭）。

**Q：移动端能用吗？**
移动端**不在当前交付范围**。建议使用桌面 Chrome / Edge / Firefox。

## 运维与部署

**Q：怎么自己把服务拉起来？**
见 [Getting Started](/Getting-Started)。本地基础设施用 `ci/scripts/dev-up.ps1`，MVP 后端用 `deploy/docker-compose-mvp.yml`。

**Q：`cargo build` 报 `can't find crate for std` 怎么办？**
这是当前已知的 rustc 1.98 metadata bug（Windows + 多 crate 并行编译时触发）。已尝试的缓解手段都只是偶发绕过，彻底解决依赖工具链升级。详见 [Known Issues](/Known-Issues) §1。

**Q：本地同时起 translation-core 和 AI 网关端口冲突？**
两者默认端口都是 8090。显式设置不同的 `BIND_ADDR` / `REST_BIND_ADDR` 即可。见 [Services](/Services) §2。

**Q：告警规则在哪里？**
`deploy/` 下有 `alertmanager-rules.yaml`（8 条规则）；运维手册另有 10 条核心规则表。**当前状态：设计书标注为草稿未完全实现。** 见 [Deployment](/Deployment) §9。

## 项目与文档

**Q：文档里 18 个 crate 和 23 个 crate 到底哪个对？**
以 `Cargo.toml` 的 workspace members 为准，**是 23 个**。根 `README.md` 的「18 Crate 拓扑」一节已过期。见 [Known Issues](/Known-Issues) §2。

**Q：项目用什么许可证？**
**AGPL-3.0**（根 `LICENSE` 文件 + GitHub 识别一致）。`Cargo.toml` 中的 `Apache-2.0` 是笔误。见 [Known Issues](/Known-Issues) §3。

**Q：架构设计书和 ADR 说法不一样，该信哪个？**
本 wiki 的处理方式是**如实并列**：架构 / 部署 / 数据页以架构设计书 + 运维设计书 + 技术基线书为基线（三份互相一致且锁定版本），ADR 体系在 [Governance](/Governance) §3.1 中标注冲突，不做静默合并。

## 相关页面

- [Known Issues](/Known-Issues) — 最常被问到的问题都在这里
- [Getting Started](/Getting-Started) — 跑起来
- [Deployment](/Deployment) — 部署与运维
