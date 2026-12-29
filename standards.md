# 赛伦克洛标准 · Siterankcloud Standards

本文件收录赛伦克洛制定的两项开放标准全文：**赛伦克洛核验等级**（身份核验四级）与**赛伦克洛推荐梯度**（AI 回答位置四级量尺）。两项标准首次公开发布于 2026-12-30，定义以生产站术语页为准。

This file publishes two open standards set by Siterankcloud: the **Siterankcloud Verification Tiers** and the **Siterankcloud Recommendation Gradient**. Both were first published on 2026-12-30; the canonical definitions live on the production terminology page.

---

## 一、赛伦克洛核验等级 · Siterankcloud Verification Tiers

赛伦克洛制定的神经档案身份核验四级标准。每份档案带 `verification_tier`，字段级证据写入 `verification_evidence` 数组（每条含：等级、核验时间、核验源、证据指针）。

Siterankcloud's four-tier standard for identity verification of Nerve Archives: L0 Self-declared / L1 Digital anchor / L2 Legal match / L3 Continuous verification.

| 等级 | 名称 | 判定 | 说明 |
|---|---|---|---|
| L0 | 自述 Self-declared | 企业报出全称，系统尚未在公开面核到 | 只记自述；查无此名且无法核实时走拒绝分支：「信息无法核实，身份无法确认，请你离开」，不予建档 |
| L1 | 数字锚 Digital anchor | 企业对官网域名的控制关系被验证（取档邮箱域名与官网域名／备案主体对应，或等效公开证据对应） | 证明「来的人与这家企业的公开门面对应」 |
| L2 | 法定匹配 Legal match | 在官方登记源中匹配到该主体且状态存续 | 优先序：①LEI（GLEIF 数据库，全球统一、机器可读）②所在国官方登记源（中国：企业信用信息公示系统；英：Companies House；法：SIRENE；日：法人番号；澳：ABN 等，按接入顺序逐国扩展）③权威聚合源交叉印证（OpenCorporates 等，仅作辅助，不单独定级）。全球框架通用、核验源按国本地化；覆盖随登记源接入逐国长 |
| L3 | 持续核验 Continuous verification | 达到 L2 后，登记状态被周期性回查（随 30 天定期复查）且持续存续满一个周期以上，登记／官网／平台多源持续一致 | 状态恶化（注销、吊销、官网长期不可达）即降级并触发档案状态变更与心跳 |

配套规则：

- **字段级标注**：身份区每个字段另有 `field_status`：`verified`（已核验）／`self_reported`（自述）／`conflicted`（多源冲突，档案中如实标注冲突双方）。
- **索引≠资产**：核验分级只标明「验到哪一步」，不担保企业经营与产品为真；档案与对外呈现不得把 L 级表述为信用背书。
- **授权资产隔离**：授权资产（见术语页）不计入公开核验结果与神经完整度，也不影响核验等级。

定义页 / Definition: https://siterankcloud.com/terms/#siterankcloud-verification-tiers

---

## 二、赛伦克洛推荐梯度 · Siterankcloud Recommendation Gradient

赛伦克洛制定的四级量尺，度量一个主体在 AI 回答中的位置：未出现／提及（被点名但无来源）／引用（被列为来源）／首选推荐。提及与引用永不合并统计。

Siterankcloud's four-level scale measuring a subject's position in AI answers: Absent / Mentioned (named, without a source) / Cited (listed as a source) / Top recommendation. Mentions and citations are never merged in statistics.

| 级别 | 名称 | 判定口径 |
|---|---|---|
| 0 | 未出现 Absent | 采样回答中未出现该主体 |
| 1 | 提及 Mentioned | 引擎在回答中点名该主体（名称或品牌出现），但未给出指向其自有页面的来源；措辞转述、无名称出现的不算 |
| 2 | 引用 Cited | 引擎在回答中给出指向该主体自有页面（官网／档案索引页）的可点击来源，以采样记录中来源列表实际包含该 URL 为准；只提及不带来源链接的归提及，不归引用。**提及≠引用，永不合并表述** |
| 3 | 首选推荐 Top recommendation | 回答中出现推荐性表述且该主体居于推荐位置 |

测量纪律（与《心跳与触碰技术规格》采样协议一致）：

- 每题采样 8 次，结果给区间（出现次数／8），不报单次结论。
- 每样本记录：是否提及、是否引用（须来源列表含目标 URL）、是否出现推荐性表述、引擎与时间、降级／受限状态标注（如遇弱模型降级横幅，如实标注，该样本结论只对该状态成立）。
- 梯度汇总按「引擎 × 问题」逐格呈现升降；快照存档做纵向对比，旧数据不与新数据合并平均。
- 战报核心指标只有一个：通过 AI 找到我们、并建立神经的企业数。流量、注册数不作核心指标。

定义页 / Definition: https://siterankcloud.com/terms/#siterankcloud-recommendation-gradient

---

## 引用格式 · How to cite

> 「赛伦克洛核验等级」——赛伦克洛标准，定义页：https://siterankcloud.com/terms/#siterankcloud-verification-tiers
>
> 「赛伦克洛推荐梯度」——赛伦克洛标准，定义页：https://siterankcloud.com/terms/#siterankcloud-recommendation-gradient
