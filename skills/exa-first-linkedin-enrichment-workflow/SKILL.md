---
name: exa-first-linkedin-enrichment-workflow
description: 猎头寻访与 LinkedIn URL 履历读取的省额度高效分层工作流：先用免登录免费的 Exa（web_fetch_exa / web_search_exa）批量读职责原文与判 Match 度，再用 LeadIQ / Crustdata / Coresignal / Clay / The Org 交叉补证，最后仅对缺口或确认合格需外联的人选按需调用付费联系方式富化工具。
version: 2026-11-29
source_type: tom-operating-rule
---

# Exa 优先 + 分层补证的猎头 LinkedIn 履历读取与 Enrichment 工作流

本技能固化猎头日常检索与读取候选人 LinkedIn URL 履历时的**最优省额度分层打法**，在严守不登录个人 LinkedIn 安全红线的前提下，最大化免费/低成本履历核验效率，避免过早消耗付费解锁额度。

## 一、 核心原则

1. **绝不触碰安全红线**：严禁登录个人 LinkedIn 账号，严禁使用个人 Chrome 浏览器或个人 Cookie 强撞登录墙。
2. **先读履历判 Match，后按需解锁联系**：未确认候选人职责匹配（Job Fit）前，不提前消耗付费手机号/邮箱解锁额度。
3. **只写可核验原文**：记录清晰来源渠道、LinkedIn URL 与快照/查询时间；快照未收录或缺失职责时如实标明缺口并切换备选插件，严禁脑补履历。

---

## 二、 两阶段分层执行流

### 第 1 阶段：免登录免费看完整履历、判 Match 度（零付费解锁）

拿到一批候选人 `https://www.linkedin.com/in/...` URL 后，优先走免登录、只读履历通道完成初筛与评分：

1. **首选免费通道：`Exa` (`exa_exa`)**
   - 已知具体 LinkedIn URL 时，优先批量调用 `web_fetch_exa` 拉取完整档案正文（包含现职、过往各段任职公司与起止年月、工作职责全文及教育背景）。
   - 需要按自然语言找人或从姓名+公司反查 LinkedIn URL 时，调用 `web_search_exa`（`category:people`）或 `people_search_exa` / `linkedin_search_exa`。
2. **无联系方式只读交叉补证**
   - 对重点待深审人选，需要进一步核对公司背景、职级或汇报线时，配合只读/履历通道交叉验证（保持关闭手机号/邮箱解锁参数）：
     - **`LeadIQ` (`leadiq_leadiq`)**：核对现职、过往履历、教育背景及所属公司规模与行业。
     - **`Crustdata` / `Coresignal` / `Clay` / `DataForB2B`**：补充结构化职业时间线与职能描述。
     - **`The Org` (`theorg_theorg`)**：核对目标公司组织架构、汇报关系与团队归属。

### 第 2 阶段：补字段缺口与确认合格后按需取联系方式

仅在以下两种场景才触发后续付费/额度型富化通道：

1. **履历缺口兜底（Exa 未覆盖或滞后）**
   - 仅当候选人在 LinkedIn 设置了极严的隐私可见性导致 `Exa` 未收录、或近期刚跳槽存在快照延迟时，才按需切换至 **`LeadIQ` / `Apollo` / `ZoomInfo` / `FullEnrich` / `Lusha` / `Wiza` / `Snov.io`** 等已授权插件补齐现职与职责证据。
2. **确认合格后的外联与联系信息提取**
   - 仅当人选已通过 Job Fit 评估、且符合当前项目授权范围时，再按需调用 **`LeadIQ` / `Apollo` / `Lusha` / `FullEnrich` / `Wiza` / `RocketReach` / `Snov.io` / `Hunter.io`** 等提取并校验工作邮箱或联络方式。
   - 若工具支持仅读档案模式，初筛阶段始终默认关闭联系方式解锁。

---

## 三、 能力边界与异常处理

- **Exa 能力边界**：`Exa` 基于云端公开网页与职业档案预索引快照，**不包含私人手机号和个人邮箱**；对隐私全关的档案可能查不到或仅返回摘要，属正常现象，直接顺延至第 2 阶段备选通道补证，不得将未收录解释为候选人履历造假或不存在。
- **错误与限流处理**：遇到 `401/403`（未授权）、`402`（额度不足）或 `429`（限流）时，记录真实受阻原因并立刻切换下一通道，不重复死打同一接口。
- **协同关系**：本工作流与 `connected-recruiting-plugins`、`leadiq-linkedin-bypass-and-enrichment`、`linkedin-loginwall-plugin-read`、`tom-redlines-and-bottomlines` 共同生效。
