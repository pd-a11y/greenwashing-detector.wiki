# GreenCheck — 重建总览(Rebuild Playbook)

> **这份文档是什么**:从零复现 GreenCheck 的入口索引。完整的"照图施工"细节已升级为三份独立的重建手册(随仓库 `docs/rebuild/` 分发),按部署单元划分,任何工程师或编码代理(coding agent)都可以按手册独立执行各自部分。
>
> **这份文档不是什么**:它不重复手册内容,只负责"谁读哪份、按什么顺序、契约在哪"。

---

## 三份重建手册(双版本)

手册随仓库 `docs/rebuild/` 分发,**两个版本任选其一执行,内容契约一致**:

- **v3 新手版**(推荐首次全栈/首次协作的团队):《第 0 册 · 起步共同篇》三人共读,A/B/C 三册逐命令手把手,每步含"做什么/敲什么/应该看到/原理/陷阱/过关条件"。
- **v2 速通版**(适合有经验的工程师或编码代理):同一脊柱的紧凑版,直接给契约、签名与验证命令。

| 手册 | 部署单元 | 复现内容 | 读者 |
|------|---------|---------|------|
| **重建手册 A — 前端** | Vercel(静态 + rewrites) | React UI 全部五屏、轮询状态机、Evidence Drawer、降级 banner、设计资产接入 | 前端工程师 / agent |
| **重建手册 B — 后端与数据库** | Railway web-service + Supabase | FastAPI 路由层、三层缓存、规范化器、PDF 生成、NFR-09 relay 读侧 | 后端工程师 / agent |
| **重建手册 C — 分析服务** | Railway analysis-service | 抓取(含 snippet 降级)、证据组装、AI fallback 链、权重三分量、relay 写侧 | 算法/管线工程师 / agent |

**执行顺序**:三份手册的 Phase 0–1(环境与契约共读)三方并行;此后 A/B/C 各自独立推进,只在手册标注的 **联调里程碑(M1–M5)** 处汇合验收。

---

## 契约地图(唯一真相来源)

任何手册与代码冲突时,以下列 Wiki 文档为准;Wiki 之间冲突时,以更具体的为准:

| 契约 | 位置 | 内容 |
|------|------|------|
| HTTP API | `05-API-Design` | 端点、双命名字段、fail_reason 四值表、错误信封、NFR-09 relay 语义 |
| DB schema | `06-Database-Schema` | 建表 SQL、JSONB 字段、env 变量清单 |
| 系统架构 | `07-System-Architecture` | 服务划分、请求流(含 snippet 分支与 relay)、AI fallback 链 |
| AI prompt + 评分 | `08-Prompt-Design` | system prompt 全文(照抄,一字不改)、rubric、weight band、输出 schema |
| 证据管线 | `10-Evidence-Pipeline` | evidence schema(含三分量)、**Weight Component Schema(权威)**、snippet 降级语义 |
| 质量门槛 | `03-Non-Functional-Requirements` | 容错矩阵、永不 5xx、断库兜底 |
| 范围边界 | `09-System-Scope` | 做/不做、v1 验收清单 |

---

## 跨团队硬规则(三份手册共同遵守)

1. **前端永远只见对象**:evidence 的字符串→对象转换在 web-service 层做掉(`coerce_evidence_objects` 是唯一转换点)。
2. **completed 可以携带 fail_reason**:`scraping_snippet_fallback` 是与成功共存的数据质量注记,前端先按 `status` 分支。
3. **snippet 态永不遮蔽 blocked 态**:摘要不足 200 字时必须维持 `scraping_blocked` → 手动输入路径。
4. **AI 判 relevance,工程保下限与带宽**:权重公式与 Tier-1 名单只在 `10-Evidence-Pipeline` 定义,代码与 fixture 与其逐字一致。
5. **结果先写 relay 再写库**:写库失败不丢报告(NFR-09);web-service 读不到时回查 `GET /result/{job_id}`。
6. **公共 API 永不有意 5xx**:基础设施故障降级为统一错误信封或缓存/兜底结果。
