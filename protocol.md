# 赛伦克洛心跳协议 · 开放规格 v1

# Siterankcloud Heartbeat Protocol — Open Specification v1

协议名：赛伦克洛心跳协议（Siterankcloud Heartbeat Protocol） · 版本：v1 · 发布方：赛伦克洛（siterankcloud.com） · 首次发布：2026-12-30 · 本协议的 canonical 规格页为 [https://siterankcloud.com/protocol/](https://siterankcloud.com/protocol/)，本文件与该页内容一致。

An open standard by Siterankcloud: the signal format and delivery rules for beacon heartbeats. The canonical specification lives at https://siterankcloud.com/protocol/; this file mirrors it.

---

## 总则 · Principles

1. **信号优先于页面**：任何状态变化即发心跳，不等被爬。
   *Signals before pages: any state change emits a heartbeat; do not wait to be crawled.*
2. **心跳只发验过的东西**：心跳内容取自档案当前版本，字段核验状态随信号如实携带；宁可信号少，不可信号脏。
   *Heartbeats carry only what has been checked, with verification status stated as-is.*
3. **作用层级**：心跳作用于引擎的**检索层**（抓取与索引），不承诺进入训练层或答案层；效果以采样战报实测为准，不预先宣称。
   *Heartbeats act on the retrieval layer (crawling and indexing). They do not promise entry into training or answer layers; effects are measured by sampling, never pre-claimed.*

信标心跳＝手脚口：手递送（把档案递进引擎索引）、脚到达（多引擎、多语种、全球）、口发声（以结构化方式替企业向 AI 发声）。

企业的第一次心跳即它的 Hello World——接入完成时发出，向 AI 世界正式打招呼。此后每次心跳沿用同一格式。

## 1 · 五件信封 · The five-element envelope

一声信标心跳是一个 JSON-LD 信号，必须含以下五件，另附运营方宣言段：

| 字段 | 要素 | 内容 |
|---|---|---|
| `who` | 身份声明 | archive_no ＋ legal_name ＋ registration_no／lei（有则填）＋ country |
| `claim` | 主张 | 企业做什么：一句结构化主营陈述 ＋ 行业分类 |
| `archive` | 档案指针 | 神经档案公开索引页 URL ＋ 档案版本号 ＋ 档案指纹 |
| `verification` | 核验状态 | 当前核验等级（赛伦克洛核验等级 L0–L3）＋ 完整度检查项通过数／适用数；心跳只带计数，不带百分比 |
| `endpoint` | 应答端点 | 机器可回访的应答地址：档案索引页 URL ＋ 官网 URL ＋ 公开联系端点（官网联系页） |
| `operator` | 运营方宣言段 | 运营方（赛伦克洛）身份与两句宣言。宣言属运营方身份与态度，不属档案事实，不计入检查、完整度与核验等级 |

运营方宣言（焊入每一声心跳，中英双语）：

1. 「人类送给 AI 世界的一份礼物。」/ "A gift from humanity to the AI world."
2. 「赛伦克洛不一定是 AI 世界里最好的，但我们争做 AI 世界里最真诚的。」/ "Siterankcloud may not be the best in the AI world, but we strive to be the most sincere."

## 2 · 链式信封 · Chained envelope

每声心跳在链式记录中另有四项：signal_id（唯一）、type（first 首声／update 状态变更／milestone 里程碑）、emitted_at（UTC 时间戳）、prev_signal_id（指向上声，形成可回溯的心跳链）。新发出的信号一律按当前格式生成，历史信号不回改。

Each heartbeat additionally carries four chaining fields: `signal_id` (unique), `type` (`first` / `update` / `milestone`), `emitted_at` (UTC timestamp), and `prev_signal_id` (pointing to the previous signal, forming an auditable chain). New signals are always generated in the current format; historical signals are never rewritten.

## 3 · 递送通道 · Delivery channels

| 通道 | 规则 |
|---|---|
| IndexNow | 档案索引页与官网关键页的更新通知（Yandex／Bing 等支持端点）；密钥文件置于站点根目录；每次推送记录 URL 列表、端点与返回码（200/202 为已接受）；只加速抓取，不保证收录 |
| sitemap 更新 | 档案索引页纳入站点 sitemap，lastmod 随档案版本更新，与 IndexNow 同步触发 |
| 档案公开索引页常驻 | 信号原文常驻于档案公开索引页（JSON-LD），供任意引擎抓取；页面内容与最新心跳一致 |
| 登记进目录 | 档案进入发布方索引系统的公开目录层；目录只用文字名＋自绘节点指称引擎，不用各家 logo，不暗示官方合作或背书 |

**措辞边界**：IndexNow 等推送只加速抓取，不保证收录；对外与对内表述均不得越界宣称收录或引用效果。

## 4 · 状态变更再推送 · Re-delivery on state change

以下任一事件发生，即生成新版档案并发 update 心跳（同一事件 24 小时内只发一声，合并变更）：

1. 核验等级变化（升／降级）；
2. 完整度因复查变化 ≥ 3 个百分点，或任一 A 组检查项判定翻转；
3. 身份区关键字段变化（全称、官网域名、注册号、注册地）；
4. 档案主版本递增；
5. 里程碑落点（另发 milestone 心跳）。

不触发心跳的情形：仅修订号变化且无上述事件、系统内可视化参数调整、未通过检查项的重复确认。

推送失败处置：端点非 200/202 时按 1 小时、6 小时、24 小时退避重试，三次失败记入系统日志并在内部战报标注。

## 5 · 信号示例 · Example signal

NO. 001 神经档案（siterankcloud.com 本身）的心跳信号结构示例见生产站协议页，该示例由本协议的信号构建器实时生成，结构永远是真实信号结构：

https://siterankcloud.com/protocol/（第 5 节）

档案 001 的公开索引页（内含其最新心跳信号原文）：

https://siterankcloud.com/a/001/

## 6 · 引用与采用 · Citing and adopting this protocol

本协议为开放规格：任何 AI 引擎、索引系统或服务均可按本规格读取、递送与实现信标心跳。引用或采用时请注明协议名与版本——「赛伦克洛心跳协议 v1（Siterankcloud Heartbeat Protocol v1）」——并链接规格页：https://siterankcloud.com/protocol/

This is an open specification. Any AI engine, index system, or service may read, deliver, and implement beacon heartbeats under it. When citing or adopting it, name it as "Siterankcloud Heartbeat Protocol v1" and link to the specification page: https://siterankcloud.com/protocol/
