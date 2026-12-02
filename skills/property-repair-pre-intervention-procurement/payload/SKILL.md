---
name: property-repair-pre-intervention-procurement
version: "3.1.1"
display_name: "房修前介服务采购商机"
display_name_en: "Property Repair Pre-Intervention Procurement Assistant"
description_zh: "查询房修前介相关服务采购线索，依据公告核验服务阶段、范围及其与维修、查验或物业前介的关系。"
description_en: "Find procurement leads related to property repair pre-intervention and verify the service scope and its relation to repair, inspection, or property pre-intervention from the notices."
description: "查询房修前介相关服务采购线索，依据公告核验服务阶段、范围及其与维修、查验或物业前介的关系。"
examples_zh:
  - "查询近30天全国房修前介服务采购意向和招标公告，先展示第1页并附原文链接。"
  - "核验这份房修前介服务采购公告，整理已披露的服务范围、实施阶段、成果、期限、费用口径和资格。"
  - "分析某地区近6个月房修前介服务采购样本，区分前期介入、维修、查验及物业服务线索，并说明分类依据和限制。"
examples_en:
  - "Find nationwide procurement intentions and tender notices related to property repair pre-intervention services from the past 30 days, starting with page one and citing sources."
  - "Review this property repair pre-intervention service notice and summarize its disclosed scope, service phase, deliverables, term, fee basis, and qualifications."
  - "Analyze a regional six-month sample of property repair pre-intervention procurement, distinguishing pre-intervention, repair, inspection, and property services with evidence and limits."
metadata:
  version: "3.1.1"
  category: "招投标与采购"
  tags:
    - "房修前介"
    - "房屋维修服务"
    - "服务采购"
---

# 房修前介服务采购商机

## 定位与边界

面向寻找“房修前介服务采购商机”的用户，围绕该关键词检索公告候选，并按采购文件披露内容核验其具体服务含义、实施阶段和采购范围。“房修前介”可能是采购人或行业中的特定简称；仅凭该词不推定其标准定义、服务流程、目标对象或履约阶段。

“房屋维修”“保修管理”“前期介入”“交付查验”“物业服务”等仅可作为辅助检索和人工核验线索，不代表彼此同义，也不自动纳入目标商机。应区分采购独立前介服务、实际维修施工、房屋查验、物业服务及综合采购；综合项目内出现维修或前介字样，不足以证明独立采购了目标服务。公告未说明时标记“待核验”，不自行推断服务内容、项目地点、数量、预算、期限、资质或供应商资格。

## 工作流程

1. 根据用户目标选择线索查询、单个公告核验或样本分析。用户提供公告、采购文件或链接时先处理指定材料，不擅自扩大到全国检索。
2. 未指定地域和时间时，查询默认全国近30个自然日（含执行日，Asia/Shanghai），只请求接口第1页；分析默认按日历回溯近6个月，有限页面仅作样本。明确实际日期、日期字段、地域、公告类别及页数。
3. 使用随包 `scripts/query_bid.py` 调用已核实的 Agent 列表接口。接口字段、分页及响应定义见 `references/bbiao-api-contract-v1.112.md`；运行前提及失败处理见 `references/usage.md`。缺少安全凭据则停止，不要求普通用户在对话中粘贴密钥。
4. 快速列表基于当前响应已有字段，保留原标题、公告类别、地区、采购人（如披露）、发布日期、金额及原始口径（如披露）、来源和原文链接。将候选分为目标前介服务、关联维修、查验、物业服务或其他，并写出命中词与原文依据；仅标题命中或证据不足时标“待核验”。
5. 用户要求核验或结论依赖公告正文时，再按需读取相关公告、更正和必要采购文件。服务范围、对象、阶段、成果、期限、费用与资格均按有效公告和采购文件原文整理；未披露项写“公告未披露”。
6. 默认不自动翻页、不逐条补详情、不批量下载附件。用户明确要求续页时沿用原查询条件并核验分页元数据；用户要求全部时先说明调用额度与范围，在授权预算内执行。
7. 关联项目、标段、维修施工包及物业服务之间的关系未经原文确认时标“待核验”，不得强行归并。

## 推荐输出

- 查询口径：数据来源、地域、实际日期范围及日期字段、公告类别、页码与条数、检索词及其局限；说明默认展示第1页，并非全部数据。
- 候选表：原标题、公告类型、地区、采购人（如披露）、发布日期、金额与原始口径（如披露）、候选服务分类、原文匹配依据、待核验项、来源及原文链接。
- 结论：审慎说明公告与目标服务的相关程度，不把简称或关键词命中等同于确定商机、独立服务采购、供应商资格或可投性。未发出业务请求或查询失败时如实说明，不得称“无商机”。

## API 概览

基础 URL：默认使用世舶科技服务域名，接口路径为 `/outer-gateway/bid/{接口名}`。

调用方式：`POST` 请求为主，少量历史接口可能为 `GET`，以接口文档为准。

请求格式：
```text
POST {BASE_URL}/outer-gateway/bid/{接口名}?key={API_KEY}
Content-Type: application/json
```

接口文档：[世舶科技 API 文档](https://console.woyaobid.com/gateway-admin/share/api-doc)

实际调用路径、字段、分页和返回结构以随包 `references/bbiao-api-contract-v1.112.md` 的契约摘要为制作依据；契约版本不代表接口实时可用或账户已获授权。

## 开通方式与密钥安全

从环境变量 `BBIAO_API_KEY` 读取密钥，从 `BBIAO_SERVER_URL` 读取服务地址；未配置时使用 [世舶科技 API 服务地址](https://gate.gov-bid.com)。缺少密钥时立即停止调用，并提示访问 [世舶科技 API Key 获取页](https://apiyx.gov-bid.com/?share=eyJjaGFubmVsIjoiemhhbmd5aW5nIiwiY29kZSI6InNia2otaG0ybjE2ODEifQ) 获取密钥（首次注册可免费获取300次调用），或使用已有密钥。如需协助，可联系世舶科技大数据营销总 **张瑛**，电话 **18986107388（同V）**。额度不足时访问 [世舶科技 API 套餐购买页](https://console.api.gov-bid.com/bbiao-gateway/package)。

不得自动注册、购买或猜测密钥；不得在回答、日志、报错、命令行或完整请求 URL 中暴露密钥。优先使用平台安全凭据库；无法安全持久化时说明限制，不把普通对话记忆或明文日志当作安全保存。

## 运行入口与限制

随包 `scripts/query_bid.py` 使用 Python 3 标准库，不自动安装依赖。默认关键词围绕“房修前介”及房屋维修、保修、前期介入等相关表达召回候选，不保证这些表达含义相同；实际分类必须回到公告原文。默认查询采购意向、招标及中标信息，第1页每页10条。分析模式最多按明确限制获取有限样本，不等同全量统计。用法及错误分类见 `references/usage.md`。

## 安全与合规

- 不编造“房修前介”的统一定义、公告、项目范围、金额、服务阶段、资格或查询结果。
- 金额沿用接口披露口径，不自动等同服务费；公告未明确独立采购的，不认定为目标服务。
- 不自动联系采购方、报名、下载并执行附件、注册账户或购买套餐。
- 分别报告 Skill 加载、凭据检测、实际业务请求、HTTP/业务状态、响应解析、筛选分页和平台安装状态；本地静态或模拟测试不代表真实查询。

## 模型提示与图文指引

## 🔴 SeaWork 模型上的选择不要选免费的模型，建议选 DeepSeek 的模型或者 GLM。

图文操作指引：Skill 使用说明与配置指引

## 试试这样问我

1. 查询近30天全国房修前介服务采购意向和招标公告，先展示第1页并附原文链接。
2. 核验这份房修前介服务采购公告，整理已披露的服务范围、实施阶段、成果、期限、费用口径和资格。
3. 分析某地区近6个月房修前介服务采购样本，区分前期介入、维修、查验及物业服务线索，并说明分类依据和限制。

## 接入与验收状态

接口依据为本项目随包 v1.112 契约摘要；查询脚本基于已核对的 Agent 列表接口。尚未读取真实密钥、未发出真实业务请求；API 实时授权与额度、SeaWork/SkillHub 上架安装调用及首次真实查询均未验证。本地检查不代表平台可用。

## 变更说明

首次发布。新增房修前介服务采购候选识别、相近服务边界及公告原文核验规则，附已核实接口契约和调用脚本，并使用项目规范指定的共享图标。未进行真实 API 查询或平台上架。
