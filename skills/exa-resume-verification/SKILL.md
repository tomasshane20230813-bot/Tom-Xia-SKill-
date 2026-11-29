---
name: exa-resume-verification
description: 使用 Exa 官方 MCP 对 LinkedIn URL 和公开职业履历进行证据核验；适用于猎头寻访、推荐评估、简历审查和 Active 信号核实。
---

# Exa 招聘履历核验 Skill

## 触发条件
收到候选人的 LinkedIn /in/ URL、简历或姓名公司组合，且需要核实职业履历时，优先检查 Exa 是否可用。此 Skill 仅是数据核验子流程，不取代现有项目 JD、评分规则或工作流规范。

## 安装和工具
官方匿名托管地址：https://mcp.exa.ai/mcp
Codex：`codex mcp add exa --url https://mcp.exa.ai/mcp`（若同名已存在，先核对，不覆盖）。
官方默认工具：web_search_exa、web_fetch_exa。使用 `category:people` 搜索职业资料；已知 URL 优先 web_fetch_exa。高级搜索 web_search_advanced_exa 可按官方文档启用。
用户提供的兼容接口：
https://mcp.exa.ai/mcp?tools=web_search_exa,web_fetch_exa,people_search_exa,company_research_exa,linkedin_search_exa
people_search_exa、linkedin_search_exa、company_research_exa 属旧兼容工具，必须以实际 tools/list 为准。匿名服务有速率限制，部分功能可能需授权。不要宣称所有工具永久免费或完整读取成功。

## 执行 SOP
1. 规范化 LinkedIn URL（去掉跟踪参数），按项目台账去重并检查最近查询缓存。已有可靠证据且足够时不重复查。
2. 已知 URL：调用 web_fetch_exa 获取 Exa 可合法提供的公开网页内容。若失败，调用 web_search_exa，以 category:people 加姓名、公司、职位、地区及 URL 作为身份匹配线索；可用且适用时使用兼容 people/LinkedIn 工具。公司核验使用 category:company 或公司官网。不得登录 LinkedIn、提交 Cookie、规避访问控制或反复请求 403/429。
3. 核实身份至少匹配 URL 或姓名与两项职业线索；同名、冲突、旧缓存须明确标注。返回的是 Exa 索引或公开来源，不等于 LinkedIn 实时完整履历。
4. 提取现职、公司、地点、逐段工作经历（公司/职位/起止时间/职责原文）、教育、技能、证书；逐项保存来源 URL、查询日期、证据摘要和缺失字段。不得编造缺失起止日期、职责或业绩。
5. 按当前项目 JD 分别判断岗位匹配、证据可信度及 Active 信号；Active 需有时间和原文证据，裁员或任期仅是弱信号。按既定项目阈值打分，未证实字段标记待核，不把缺证当不匹配。
6. Exa 不足时依次利用已授权的 Clay、Apollo、Prospeo 等履历工具补证；共享台账记录已查工具和失败状态，按缺失字段批量转交，避免重复扣费。保留所有候选人结果，包括待核和不匹配。遵守数据保留、删除请求及客户保密要求。
7. 输出：姓名、规范化 URL、现职、时间线、教育技能、每项来源及查询时间、冲突/缺口、匹配优势劣势及结论；不得把搜索摘要写成完整履历。只读，不解锁联系方式，不发送邮件，不提交非公开简历到公共搜索端点。遇认证错误或访问限制应停止并如实披露。

## 验收
配置存在 ≠ 工具已加载 ≠ 查询成功 ≠ 履历完整。新会话实际列出工具，并用公开测试资料验证；失败记录状态，不伪造。
参考：https://github.com/exa-labs/exa-mcp-server
https://github.com/exa-labs/exa-mcp-server/blob/main/README.md
https://github.com/exa-labs/exa-mcp-server/blob/main/skills/search/references/searching.md
