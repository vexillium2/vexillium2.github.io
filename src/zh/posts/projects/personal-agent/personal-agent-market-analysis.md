---
lang: zh-CH
title: 2026 中外 Personal Agent 市场格局与竞品深度分析：从开源“毛坯房”到云端“精装房”的路线分化
description: 基于 2025–2026 年中外公开一手资料，按策略、功能、体验、增长四维框架深度拆解全球及国内 20 余款核心 Personal Agent 产品、商业化定价、安全网关与战略机会。
date: 2026-12-14
category:
  - AI 产品分析
tag:
  - Personal Agent
  - 竞品分析
  - AI Agent
---

> **信息截止时间**：2026 年 12 月
>
> **阅读说明**：本文基于 2025–2026 年中美两地公开官方博客、技术文档、安全白皮书及权威行业报道交叉核验而成。对于尚处于邀请制内测、灰度放量、未披露官方价目或媒体传闻阶段的细节，文中均显式保留 `[待核实/内测]`、`[待核实/未公开]` 或 `[传闻/内部讨论]` 标注；为避免终端/构建公式解析冲突，全文货币单位统一采用「美元/月」或「元/月」。

---

## 执行摘要与核心结论

**核心判断**：2026 年的 Personal Agent（个人智能体）浪潮，本质上是从「被动回答问题的聊天框」跃迁为「拥有独立云端运行环境、持久化个人记忆与受控真实账号权限的 24/7 异步数字同事」。这场从极客开源玩具（OpenClaw）到大厂集体下场打造云端“精装房”的竞赛，已于 2026 年下半年在全球范围完成首轮卡位，并在中美两地分化出截然不同的演化路径。

### 1. 大厂集体下场的三大驱动力

1. **长程执行模型越过实用拐点**：随着 GPT-6 Astra（OpenAI）、Claude Opus 5.5（Anthropic，2026-09 发布，默认 1M 上下文）、Muse Spark（Meta）与 DeepSeek V4 等模型在长程规划与工具调用稳定性上的成熟，智能体终于能够连续无人值守运行数十分钟至数小时，不再像 2025 年初的早期浏览器代理那样步步卡死。
2. **记忆复利构筑高替换成本**：传统 Chatbot 几乎没有迁移门槛；一旦 Personal Agent 沉淀了用户半年的邮件往来、账单周期、日程习惯与常用工作流，更换产品的成本将呈指数级上升。各家纷纷把记忆升级为独立基础设施（如 OpenAI Dots 的中央记忆与 `@dotmail.com`、Google 的 Drive 与 Memory Bank、Microsoft 的 Work IQ、华为的 HPIC）。
3. **卡位“后 App 时代”超级分发入口**：谁拿到用户的跨应用 OAuth/MCP 授权与后台代办入口，谁就掌握了超越浏览器和传统应用商店的下一代意图分发枢纽。

### 2. 中美两条路线的核心分野

```text
+------------------------------------------------------------------------------+
|                  2026 中美 Personal Agent 核心路线分野                         |
+--------------------------------------+---------------------------------------+
|          海外路线（Open SaaS + Cloud） |          国内路线（Walled Garden + OS）  |
+--------------------------------------+---------------------------------------+
| 1. 运行主力：独立隔离云电脑 (VM/容器)    | 1. 运行主力：生态内官方协议 + 端云托管双轨 |
|    Dots / Muse / Grok Bot / Cowork   |    微信小微 / 小豆 / 千问 Go / 华为小艺   |
| 2. 连接方式：邮件 + OAuth + MCP + 浏览器 | 2. 连接方式：小程序双轨 / A2A / AHA 协议   |
|    开放 SaaS 工具链天然可互通           |    超级 App 围墙深厚，GUI 模拟点击遇强反制 |
| 3. 安全重心：防间接提示注入与外泄网关    | 3. 安全重心：凭证隔离、资金硬隔离与合规审计 |
|    Meta Sentinel / Auto-review       |    微信 AI 专属卡 / 蚂蚁 APASS / 华为 HPIC |
| 4. 商业模式：席位订阅 + Credits 用量计量 | 4. 商业模式：C 端免费抢入口 + 云虾积分订阅 |
|    20-200 美元/月或按 Credit 计量       |    29-199 元/月「百虾大战」+ 交易抽成预期  |
+--------------------------------------+---------------------------------------+
```

- **海外核心逻辑**：围绕浏览器、邮箱、Slack、Workspace 与 GitHub 等开放 SaaS 底座，标配**「每用户一台独立云电脑 + 独立安全网关 + 席位/Credits 计量」**；因为传统 20 美元/月纯包月制在 5–20 倍的 Agent Token 消耗面前普遍亏损，2026 年底全面转向高阶订阅或用量计量。
- **国内核心逻辑**：受制于微信、淘宝、美团、抖音等超级 App 的流量闭环与反爬风控，纯粹靠无障碍/视觉模拟点击破墙的路线在 **2026 年 12 月 14 日豆包手机助手下线系统级 GUI 服务**后基本见顶；国内头部玩家全面收敛至**「超级 App 生态内官方闭环 + 手机 OS 级意图协议（HMAF 2.0 / AHA）+ 云端托管 OpenClaw（29–199 元/月百虾大战）」**，并将**凭证隔离与资金防线**置于产品设计第一位。

---

## 一、市场演进与产品定义

### 1. 三代 AI 助理的范式跃迁

从 2025 年初到 2026 年底，个人 AI 助理经历了三代结构性演进：

| 对比维度 | 第一代：传统 Chatbot（对话顾问） | 第二代：Desktop / Coding Agent（桌面实习生） | 第三代：2026 Personal Agent（云端专属助理） |
| :--- | :--- | :--- | :--- |
| **交互关系** | 单轮/多轮被动问答，人类自己动手落地 | 借用用户本地电脑同步执行单次任务 | 拥有独立名字、工作台与职责的长期异步同事 |
| **运行环境** | 无状态 Web 对话框 | 依赖宿主机本地运行，合盖或关机即中断 | 专属云电脑（Linux + 虚拟浏览器 + 终端）或端云专属空间，24/7 异步运行 |
| **记忆形态** | 会话内短时记忆或浅层摘要 | 任务结束即清空，下次需重新交代背景 | 跨会话持久化记忆 + 专属云盘/收件箱 + 示教固化 Routine/Skill |
| **权限与连接** | 极低权限，仅限联网搜索或单文件上传 | 高风险宿主机本地文件与终端权限 | OAuth / MCP / A2A 连接外部应用 + 独立凭据库 + 关键节点 HITL 接管 |
| **触发方式** | 必须由人主动输入 Prompt 触发 | 必须由人在场发起并实时盯盘 | 支持自然语言配置 Cron 定时触发与外部事件（Event/Webhook）主动唤醒 |

### 2. 从开源“毛坯房”到大厂云端“精装房”

2025 年 11 月，开发者 Peter Steinberger 推出开源本地代理原型 **Clawdbot**（后因商标交涉于 2026 年 1 月短暂更名 Moltbot 并定名 **OpenClaw**，吉祥物为红龙虾，中文社区俗称“小龙虾”）。它首次向大众证明了“把 LLM 接上本地终端、浏览器和聊天软件后能 24 小时替人干活”的威力，在 2026 年 2 月创下 GitHub 18 万–25 万+ Stars 的纪录。

但 OpenClaw 是一套典型的极客“毛坯房”：用户需要自备 Mac Mini 或 VPS、配置防火墙与 API Key（社区戏称“养龙虾”），且很快暴露出**公网网关未设认证导致远程代码执行（RCE）、本地明文密钥被木马窃取、恶意技能（如 ClawHavoc）投毒、以及后台 Cron 失控烧穿百美元账单**等致命问题。

2026 年全年，中美大厂顺势接管了这场需求验证，将“毛坯房”改造成开箱即用的“精装房”：
- **产品实体与常见术语锚定**：下文涉及的高频产品名均以核验后的官方命名为准——包括海外的 **OpenClaw**、**xAI Grok Bot** 与 **Grok Build**（原 Cursor 被 SpaceX 收购后更名）、**Anthropic Claude Opus 5.5 / Cowork**、**Meta Muse**、**OpenAI Dots**、**Google Tasks in Gemini**、**Microsoft Copilot Cowork**、**Apple Siri AI**；以及国内的**腾讯 WorkBuddy**（承接停运的 QClaw）、**微信「小微」**、**蚂蚁「灵光 2.0」与支付宝「阿宝」**、**字节豆包「小豆」**、**阿里「千问 Go」**、**华为「小艺」**及 **DeepSeek Bot / DeepSeek Harness（DSH）** 生态。

### 3. 2025–2026 全球 Personal Agent 关键演进时间轴

```text
2025-01  OpenAI 发布浏览器代理研究预览 Operator（后并入 ChatGPT agent mode）
2025-03  Manus 爆发，普及「左侧对话 + 右侧云电脑沙盒」Glass Box 范式
2025-04  百度发布移动端通用代理「心响」，字节启动「扣子空间」内测
2025-08  智谱发布 AutoGLM 2.0，率先提出以「云手机」规避物理机占用
2025-11  OpenClaw 原型诞生引爆开源热潮；蚂蚁上线全模态助手「灵光」
2025-12  字节联合中兴推出豆包手机助手工程机 M153；Meta 宣布收购 Manus
2026-01  Anthropic 推出 Claude Cowork；OpenClaw 正式定名并迅速破 18 万 Stars
2026-03  国内大厂爆发「百虾大战」（QClaw/ArkClaw/JVS Claw/AutoClaw）；百度搭子上线
2026-04  Meta 收购 Manus 因监管叫停（后于 2026-09 联合腾讯等回购恢复独立）
2026-05  Google 关停高成本 Project Mariner (05-04)，于 I/O 发布 Gemini Spark (05-19)
2026-06  Microsoft Copilot Cowork GA (06-16)；微信开启「小微」灰度与 AI 专属卡；SpaceX 签约收购 Cursor
2026-08  xAI 发布 Grok Bot Beta (08-11)，SpaceX 完成 Cursor 收购并更名 Grok Build
2026-09  Meta 发布 Muse (09-08)；Apple iOS 27 上线 Siri AI；Claude Opus 5.5 (09-22)；OpenAI Dots (09-29)
2026-10  蚂蚁升级「灵光 2.0」独立云主机；阿里「千问 Go」启动邀测
2026-11  字节推出独立个人助理 App「小豆」邀请制公测 (11-24)
2026-12  Microsoft 启用 7 天滚动用量上限 (12-01)；蚂蚁合并灵光与阿宝团队；腾讯宣布 QClaw 停运并入 WorkBuddy；
         豆包手机助手正式下线系统级 GUI 智能体服务 (12-14)
```

---

## 二、市场格局与四大产品形态分类

截至 2026 年 12 月，全球 Personal Agent 已清晰沉淀出四大产品形态，它们在入口位置、运行载体与生态边界上各有取舍：

```text
                         高跨平台泛化能力（可操作任意网站/SaaS/文档）
                                          ^
                                          |
        [ IV. 开源自托管 / 插件型 ]        |        [ I. 云端沙箱 / 云电脑型 ]
        OpenClaw / DeepSeek DSH           |        OpenAI Dots / Meta Muse / Grok Bot
        Open-AutoGLM / AutoClaw BYOK      |        Claude Cowork / Manus 2.0 / 灵光 2.0
                                          |        Kimi Claw / JVS Claw / ArkClaw
  ----------------------------------------+---------------------------------------->
  独立 / 极客配置门槛                       |                       大厂生态零门槛开箱
                                          |
        [ III. OS / 终端原生型 ]           |        [ II. IM / 社交生态内嵌型 ]
        Apple Siri AI (iOS 27)            |        微信「小微」 / 支付宝「阿宝」
        华为小艺 (HMAF 2.0) / 荣耀 YOYO    |        字节「小豆」 / 阿里「千问 Go」
        小米超级小爱 2.0 / OPPO 小布        |        钉钉 DEAP / Copilot Actions
                                          |
                                          v
                         强生态交易闭环（深绑社交/支付/系统隐私数据）
```

| 产品形态 | 代表产品 | 核心运行环境 | 典型商业化模式 | 核心优势 | 结构性短板 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **I. 云端沙箱 / 云电脑型** | OpenAI Dots、Meta Muse、Grok Bot、Tasks in Gemini、Claude Cowork、Manus 2.0、蚂蚁灵光 2.0、无影 AC / JVS Claw、Kimi Claw、WorkBuddy WMA | 每用户隔离的云端 Linux 虚拟机/容器 + 内置浏览器 + 终端 | 阶梯订阅 + 算力积分（Credits）/ 算力周池 | 24/7 离线异步运行、跨网站通用性强、可交付复杂文件与代码 | 易遭电商/社媒反爬与 CAPTCHA 阻断；长程循环算力消耗快 |
| **II. IM / 社交生态内嵌型** | 微信「小微」、支付宝「支小宝/阿宝」、字节「小豆」、阿里「千问 Go」、钉钉 DEAP | 生态内官方 API / 小程序双轨 + 关联平台授权接口 | C 端免费导流，靠支付抽成、生态交易与企业席位变现 | 掌握真实身份、支付与高频刚需，能完成「下单-支付-售后」闭环 | 跨生态壁垒极深（微信难动淘宝）；深度读账单/聊天易引发隐私戒备 |
| **III. OS / 终端原生型** | Apple Siri AI（iOS 27）、华为「小艺」（HMAF 2.0）、荣耀 YOYO、小米超级小爱 2.0、OPPO 小布、（已收缩的豆包手机助手） | 端侧小模型 + 隐私云（PCC / HPIC）+ 系统意图框架（App Intents 2.0 / Intents Kit） | 硬件出厂免费预装，以硬件溢价与生态留存变现 | 天然掌控全局手势、系统通知与本地数据库，唤醒路径最短 | 必须说服三方 App 适配协议；国内 GUI 强模拟点击路线遭集体封杀 |
| **IV. 开源自托管 / 插件型** | OpenClaw（`@openclaw/lobster`）、DeepSeek Harness（DSH）、`Open-AutoGLM`、AutoClaw（BYOK） | 用户本地主机（Mac Mini / PC）、ADB 安卓机或自租 VPS / Docker | 核心开源免费（MIT/Apache）+ 第三方一键托管与模型 API 按量付费 | 数据完全私有、可高度定制、无官方功能阉割与生态审查 | 配置门槛高；早期裸奔部署安全事故频发；BYOK 重度用户账单易失控 |

---

## 三、海外大厂与全球标杆产品深度拆解

### 1. OpenClaw（开源先驱与云端托管衍生生态）

- **策略层**：2025 年 11 月由 Peter Steinberger 推出，定位为开源、本地优先（Local-first）的自主个人智能体框架（“毛坯房”标杆），服务极客、独立开发者与 Homelab 玩家。核心代码采用 MIT 协议免费分发，2026 年 2 月创始人加入 OpenAI 后移交 **OpenClaw Foundation** 治理；外围催生 RapidClaw、KiwiClaw、OneClickClaw 等一批一键云托管服务商。护城河在于 18 万–25 万+ Stars 的先发社区网络效应、海量 Skill 市场与原生确定性工作流引擎 `@openclaw/lobster`。
- **功能层**：运行在用户本地主机、VPS 或第三方托管 Docker 容器中；通过桥接器接入 WhatsApp、Telegram、Discord、Slack、Signal 等 IM 接收指令，操作本地文件系统、执行 Bash 与自动化浏览器；以本地状态文件、Session Compaction 检查点、本地向量库及 `SOUL.md`（人设与规则文件）构成记忆体系；内置 **Cron 定时任务**与 **Heartbeat（心跳）**后台巡检。
- **体验层**：Onboarding 门槛极高（需自配容器、LLM API Key、Webhook 与防火墙，俗称“养龙虾”）。在可控性上，`@openclaw/lobster` 支持在发邮件或高危命令前设置检查点并生成一次性 **Resume Token** 暂停审批。真实痛点极为突出：（1）**安全灾难频发**，公网曾暴露数万个未设认证的网关实例导致 RCE 漏洞，Infostealer 木马（如 RedLine/Lumma 变种）专门窃取明文存储的 API Key；（2）**供应链与间接提示注入**，社区市场曾爆出 *ClawHavoc* 恶意技能投毒，外部网页/邮件中的隐藏指令甚至能改写本地 `SOUL.md` 造成持久化劫持；（3）**账单失控**，后台循环极易让 API 月账单突破 100 美元/月。
- **增长与定价层**：借助“替用户砍价账单”、对接 AI 社交网络 Moltbook 等病毒式演示实现开源史上最快破 18 万 Stars 增长。软件本身免费；自建 VPS 约 5–25+ 美元/月，第三方托管标准版约 15–49+ 美元/月，模型侧采用 BYOK 按量付费（重度用户常超 100 美元/月）。

### 2. OpenAI Dots（及 Operator → ChatGPT Agent 演进线）

- **策略层**：历经两代产品试错——2025 年 1 月推出独立浏览器代理 **Operator**（2025 年中下线），2025 年 7 月合并为 **ChatGPT agent mode**（2026 年 8 月退役并入 ChatGPT Work），最终于 **2026 年 9 月 29 日**推出旗舰个人与职场代理 **Dots**，定位为“始终在线（Always-on）的跨平台云端代理”。目标人群覆盖 ChatGPT Plus/Pro 个人付费用户与 Business/Enterprise 企业客户，依靠数亿用户既有长期记忆、**4,000+ 第三方应用连接器**以及与 Codex CLI 的联动构筑壁垒。
- **功能层**：由 **GPT-6 Astra**（及 GPT-6.1 Terra / Sol）驱动，支持多网站深度调研、财务核查、线索挖掘与项目推进。每个 Dot 运行在独立的隔离云容器（托管 Linux + Chrome）中，关机后 24/7 照常运行，并分配专属邮箱 `@dotmail.com` 接收工作流邮件；本地电脑访问默认关闭。记忆与 ChatGPT 中央记忆库双向同步。具备**主动研究模式（Proactive Research Mode）**，可在空闲时以只读方式扫描已连接渠道主动发现问题并推送汇报。
- **体验层**：付费用户可在 `chatgpt.com/dots` 零门槛创建实例，并通过**三态活动视图（研究中 / 处理中 / 等待人工中）**实时监控。安全上引入二级审查层 **Auto-review** 与自定义规则（Custom Rules），对外发邮件、资金或生产代码修改强制触发 HITL 确认。三大真实槽点：（1）**“断开 ≠ 清除”记忆陷阱**——停用或断开连接不会自动清除已累积的上下文向量，必须显式删除整个 Dot 实例才能擦除；（2）部分复杂循环任务中审批弹窗频繁打断连贯性；（3）Enterprise 版默认启用 Dots 引发 IT 管理员对过度扫描内部敏感文档的焦虑。
- **增长与定价层**：不对免费用户开放，初期限 Pro/Business（100–500 美元/月），后逐步下放至 **ChatGPT Plus（20 美元/月）**。高价档位（200 / 500 美元/月）提供更高云电脑并发算力与 Astra Ultra 模型权限；ChatGPT Enterprise 处于促销豁免期，标准企业计费将于 **2027 年 1 月 14 日**正式生效。

### 3. Anthropic Claude Cowork & Computer Use

- **策略层**：2026 年 1 月率先推出桌面端代理，随后在 2026 年下半年合并进 Web/Mobile/Desktop 统一对话框，将服务程序员的 Claude Code 引擎降维开放给全量知识工作者。商业上不设独立产品订阅，而是共享 Claude 统一额度池，凭借高消耗率倒逼重度用户升级高价档位。护城河在于 **Claude 5.5 模型家族**（Opus 5.5 于 2026-09-22 发布并默认支持 1M 上下文；Sonnet 5.5 于 09-28 发布；Haiku 5.5 于 10-07 发布）以及 **MCP（Model Context Protocol）** 开放生态。
- **功能层**：采用混合沙箱架构——**Cloud Routines** 云端定时与 Webhook 事件任务运行在 Anthropic 隔离临时容器中（关机可用）；本地桌面软件协作则通过 macOS（Apple Virtualization Framework）或 Windows（Host Compute System）本地沙箱实现。调用严格遵循三级路由：官方 **Connectors**（M365、Google Workspace、Slack、Jira 等）→ 内置隔离浏览器 → 兜底 **Computer Use**（视觉识屏与模拟键鼠，SDK 工具集演进至 `computer_toolset_20260801`）。记忆绑定跨会话偏好与项目文件夹/托管 MCP。
- **体验层**：统一入口让用户在同一个聊天框里自然过渡到多步代理交付。提供 **Manual（逐步确认）**、**Auto-pilot（自动自检放行）**、**Skip-all（全跳过）**三档审批模式，永久删档等高危动作强制保留人工确认。核心痛点有三：（1）**额度蒸发极快**——多步代理循环 Token 消耗达普通对话的 **5–20 倍**，20 美元/月 Pro 用户极易撞上“5 小时滚动窗口”与周限额；（2）Anthropic 官方坦承外部网页/邮件仍存在**间接提示注入风险**；（3）纯云端定时任务无法触及处于关机状态的本地独占应用。
- **增长与定价层**：共享统一额度池：Pro 20 美元/月（年付约 17 美元/月）、**Max 100 美元/月（约 5 倍 Pro 额度）**、**Ultra 200 美元/月（约 10 倍 Pro 额度，已验证账号豁免 5 小时滚动窗口限制）**，以及 Team/Enterprise 席位制（含 SCIM 审计与连接器白名单）。

### 4. Meta Muse

- **策略层**：**2026 年 9 月 8 日**发布的消费级旗舰个人智能体，定位为泛大众消费者、家庭规划者与创作者的“日常事务行动助理”。商业上采用极具侵略性的**“全功能免费开放 + 按周算力（Muse Tokens）阶梯计费”**，力图以免费入口抢占生活消费中枢。护城河依托 **WhatsApp / Instagram / Facebook** 十亿级社交关系链、**Muse Spark** 模型（200+ tokens/s）极速响应，以及 2026 年 12 月上线的 **Adobe for Muse**（打通 Photoshop / Lightroom / Express / Acrobat）。
- **功能层**：覆盖旅行规划、日程协调、邮件分拣、比价下单、修图创作与家庭预算追踪。每位用户拥有独立的持久化云端虚拟机 **Muse Secure VM**（内置浏览器，后台长程运行）。由 Muse Spark / Muse Wonder 驱动跨会话记忆与自定义 Space（如“家庭计划”），连接 Gmail、日历、WhatsApp（含语音通话）与 Stripe Link 支付。
- **体验层**：支持 iOS、Android、Web（`muse.ai`）、macOS 与 WhatsApp 直接唤起。**核心工程亮点在于独立安全网关 Sentinel**：Meta 在主模型与互联网之间硬编码了一层系统级守门员，监控所有出站请求；一旦触发**发送邮件、发帖或支付转账**，Sentinel 会在主聊天框之外拉起独立强确认窗口，彻底防止网页提示注入劫持主代理。用户槽点集中在：（1）Amazon 等头部电商强力反爬导致“自动代购”常在最后一步受阻；（2）后台任务偶发卡死或编造权限状态；（3）大众用户对把主邮箱和支付权限交给 Meta 云端托管存在信任顾虑。
- **增长与定价层**：2026 年 12 月已向欧盟与香港等地扩展。全档位功能一致，仅按每周 Muse Tokens 与每日语音通话次数分层：Free 0 美元/月（1 亿 tokens/周）、Power 20 美元/月（5 亿 tokens/周 + 每日 10 次通话）、Maximum 100 美元/月（30 亿 tokens/周 + 每日 20 次通话）。

### 5. xAI Grok Bot & Grok Build（原 Cursor）

- **策略层**：SpaceX 于 **2026 年 6 月 16 日签约、8 月 14 日以 600 亿美元全股票完成收购 Cursor（Anysphere）**，将其更名为 **Grok Build**；xAI 团队随即将 Cursor Cloud Agents 的虚拟机工程架构注入于 **2026 年 8 月 11 日**推出的 **Grok Bot** Beta 中，定位面向创作者、超级个体与开发者的“全能数字同事”。护城河来自三大支柱：Cursor 遗产级云电脑预热环境与 **Demos over Diffs**（直接交付可预览网页与操作录屏）、**务实的跨模型动态路由**（复杂长程推理自动路由给 **Claude Opus 5.5**），以及 X 平台实时社交信号联动。
- **功能层**：支持热点信息监控、X 账号数据分析与复盘、视觉创作及多 Bot 分工（“幕僚长 Bot”调度子 Bot）。架构上极有特色：同一账号下多个 Bot 拥有各自独立的视觉操作屏幕，但**共享同一台持久化云端电脑的底层文件系统、Cookie 与凭证**；同时支持可选的本地执行模式（Execution on this computer）。具备**示教学习（Learning by Observation）**，可旁观人类操作一次并固化为 Routine；支持纯对话自然语言配置 Cron 定时任务；支持集成 1Password 或 Secure Forms 注入密码。
- **体验层**：采用“领养宠物/招聘助理”式引导——先起名、绑定账号、明确承诺“未经同意绝不对外发送”，在首次生成日报后主动追问“是否需要每天早 9 点定时发送”，顺滑完成 Cron 转化。在「电脑」视图下遇到 2FA、密码或人机校验时暂停，提示人工点击 **Take control** 实时接管；调取本机文件会触发二次安全弹窗。真实槽点：（1）云机房 IP 极易触发 GeeTest 与 reCAPTCHA v2/v3 阻断；（2）实测复杂多模态任务（如生成带中文配音的短视频）易退化为页面雷同的 PPT 且漏掉配音；（3）同账号下多 Bot 共享容器 Cookie 存在角色隔离隐患。
- **增长与定价层**：**2026 年 8 月 26 日**向 Cursor 付费用户及 SuperGrok 开放且初期**独立配额不扣原 Cursor 额度**，实现完美冷启动。后并入 The X Subscription 统一体系：Free 0 美元；Plus 8 美元/月（仅限自家 Grok 模型，**不含 Grok Bot**）；**Premium 30 美元/月（解锁 Grok Bot、Cloud Agents 与第三方模型门槛）**；Super 100 美元/月；Ultra 200 美元/月。在 Premium 及以上档位调用 **Claude Opus 5.5** 等外部模型**不走周用量池，需按标准 API 挂牌价从预付额度按量扣除**（Opus 5.5 约 4.00 美元/百万输入、20.00 美元/百万输出 tokens）。

### 6. Google Tasks in Gemini（原 Gemini Spark & Project Mariner 演进）

- **策略层**：2024 年 12 月推出的高成本视觉实验项目 Project Mariner 因速度慢且长期锁在 249.99 美元/月高墙后，于 **2026 年 5 月 4 日正式关停**。Google 随即于 5 月 19 日 I/O 推出云端代理 **Gemini Spark**，并在下半年整合更名为 **Tasks in Gemini（Task Mode）**，直接嵌入 Gemini 主框底部，走“核心国家免费试水抢入口 + 调度频次/算力配额分层变现”策略，对抗 Meta Muse。
- **功能层**：用户一键切换 `Chat / Task` 模式，下达长程调研、邮件整理与受预算约束的消费任务，任务在 Google 云端虚拟机后台异步运行。以 **Google Drive** 为个人长期记忆核心载体（Google Cloud 面向开发者将 Agent Memory RAM/Storage 拆分为按 GiB-小时计费的基础设施 SKU）。原生打通 Gmail、Calendar、Chrome（auto-browse）、Android、Google Pay 与 MCP，免费版支持按日定时调度，付费版解锁按小时高频巡检。
- **体验层**：完全无需新装 App，零门槛切换。HITL 采用 Checkpoint Interlocks，在付款、外发邮件或日程确认前强制暂停，提供 `Keep Activity` 与 `Personal Intelligence` 开关管理隐私。主要槽点在于多步 Task 消耗限额极快，且能力偏重在 Google Workspace 围栏内运作，部分自定义域名或未开通原生 Gmail 的企业/教育账号易触发映射报错。
- **增长与定价层**：面向美、加、日、韩、澳、印等核心国家成年用户开放免费版（Free 0 美元/月）；付费梯队为 Google AI Plus 4.99 美元/月、AI Pro 19.99 美元/月、AI Ultra 99.99–199.99 美元/月；Workspace / Gemini Enterprise 约 21–30 美元/席位/月。

### 7. Microsoft Copilot Cowork / Copilot Actions / Autopilot

- **策略层**：面向 M365 个人与中大型企业的“组织级数字同事与多智能体控制面”。2026 年 3 月预览，**2026 年 6 月 16 日全球 GA**（其中 Copilot Cowork 引入 Anthropic 代理技术），下半年补齐 24/7 主动代理 **Autopilot**。确立了典型的**“固定席位底薪 + 用量计量（Copilot Credits）+ 治理控制面附加费”**三段式 B2B 变现范式，护城河为 **Work IQ** 企业语义工作图谱与 **Agent 365** IT 治理中台。
- **功能层**：M365 Copilot 应用重构为 **Home / Chat / Cowork** 三区。Copilot Cowork 在微软云租户受控沙箱中端到端交付财务关账包、销售审计与 RFP 应标书；Copilot Actions 负责聊天内定时微任务；Autopilot 负责事件触发的后台业务流；Windows 11 Copilot+ PC 端另配本地隔离 **Agent Workspace**。Work IQ 图谱原生融合邮件、会议、Teams、SharePoint 与 OneDrive 上下文。
- **体验层**：外发邮件或修改核心文档前展示操作预览与风险提示并等待确认；管理员通过 Agent 365 配置 RBAC 与费用上限。两大尖锐槽点：（1）**2026 年 12 月 1 日微软对部分个人/高级订阅的 Cowork 与 Code 正式实施 7 天滚动用量上限**，引发用户的“限流焦虑”；（2）**“垃圾进，越权出”权限隐患**——Cowork 严格继承企业原本可能配置混乱的 SharePoint 共享权限，导致员工可借代理精准搜出本不该看到的敏感文档。
- **增长与定价层**：基础席位 M365 Copilot Enterprise **30 美元/席位/月**（Business 21 美元/席位/月，2026-12-31 前促销 18 美元）；重度 Cowork/Autopilot 与外部 Work IQ API 调用消耗 **Copilot Credits**（Azure 按量约 **0.01 美元/Credit** 或 200 美元/月 25,000 Credits 容量包）；IT 治理套件 **Agent 365** 另收约 **15 美元/席位/月**。

### 8. Apple Intelligence / 新一代 Siri AI（iOS 27）

- **策略层**：历经多次跳票后，Apple 引入 **Google Gemini 模型**协同支撑复杂推理，最终于 **2026 年 9 月随 iOS 27 正式上线**全新 **Siri AI**。它坚定不走“云端 Linux 虚拟机挂机”路线，而是定位为**端云协同、隐私优先的 OS 级跨应用个人执行总线**，靠硬件溢价变现与操作系统底层控制权构筑护城河。
- **功能层**：支持跨应用个人上下文检索、屏幕实时感知（Onscreen Awareness）与多步串联执行。运行在**端侧模型 + 无状态 Private Cloud Compute（PCC，执行完即销毁数据）**上。记忆依托系统级 **Spotlight 语义索引**与 App 贡献的 `IndexedEntity` 实体架构。**iOS 27 正式废弃旧版 SiriKit，强制全生态迁移至 App Intents 2.0**（包含 `@AppIntent(.tool)`、View Annotations 与类 `SKILL.md` 的技能指导），未适配应用将对 Siri AI 隐身。缺少原生的通用云端后台定时挂机（Cron）能力，主要依赖系统快捷指令。
- **体验层**：升级系统即启用，新增独立 Siri App 管理任务。开发者需在 Intent 清单中声明隐私边界并受系统弹窗授权管控。然而首发口碑遭遇四大反噬：（1）**劫持原生 Spotlight 下拉搜索**——主屏下拉被强接管为 LLM 搜索，老用户抱怨“0.2 秒秒开本地 App 变慢且不可预测”；（2）多轮连续对话流畅度仍逊于 Gemini Live，且缺乏云端自主长程干活能力，被批有“伪代理感”；（3）Apple Support 文档证实重度云端能力存在**隐性服务端调用上限**，高价硬件用户对限流极为不满；（4）因欧盟《数字市场法案》（DMA）对第三方互操作的合规僵局，iOS/iPadOS 版 Siri AI 在欧盟首发期间被直接封锁，VPN 无法绕过。
- **增长与定价层**：随硬件免费附带（0 美元订阅），重度云端请求设服务端次数上限，超出上限的付费扩展方案截至 2026 年 12 月尚属 `[待核实/未公开]`；业界关注其内部评估的“AI Agent App Store”模式 `[传闻/内部讨论]`。

---

## 四、国内大厂与本土头部产品深度拆解

国内市场的本质特征，是在**超级 App 围墙花园**与**《个人信息保护法》常态化审计**双重约束下的工程博弈：2026 年 12 月 14 日豆包手机助手下线系统级 GUI 服务成为关键分水岭——跨应用无障碍/视觉强点击遭遇数百家头部 App 通过 SAEP 协议与反爬风控集体封杀，行业全面转向**生态内官方闭环、OS 级标准协议（HMAF 2.0 / AHA）以及“云电脑托管 OpenClaw（百虾大战）”**。

### 1. 腾讯系：微信「小微」、WorkBuddy（整合 QClaw）与元宝

- **微信「小微」（`[待核实/内测]` 灰度放量中）**：
  - **策略层**：2026 年 6 月 20 日前后随微信 8.0.75 开启分账号灰度，常驻首页左上角（绿眼睛图标），旨在将微信百万小程序原子化，把微信升级为“超级 AI 操作系统”。
  - **功能与体验层**：支持一句话调用小程序点咖啡、订机酒、打车与控制微信设置，并首创**「小微 AI 社交」**（双方小微先代为沟通协调时间事项再交人类确认）。运行严格限定在**微信生态内 API 与《开发者接入微信 AI 生态的指引》双轨解析体系**，底层融合混元、WeLM 与 DeepSeek。最大设计亮点是微信支付于 2026 年 6 月 17 日推出的**「AI 专属卡」**——将 AI 消费额度与微信主零钱/银行卡硬隔离，强制「笔笔确认」严防盗刷。出于合规与防滥用，微信官方对外部 OpenClaw 微信渠道插件初期禁止接入群聊。
  - **增长与定价**：零获客成本国民级入口，目前 C 端免费 `[待核实/内测：高级额度与商户费率机制未公布]`。
- **腾讯「WorkBuddy」（整合 QClaw）与元宝/元器**：
  - **策略演进**：WorkBuddy 由腾讯云 CodeBuddy 团队推出（即早先视频口播中的 `water body`），提供本地桌面工作台与企业托管 **WorkBuddy Managed Agents（WMA）**。2026 年 3 月腾讯电脑管家曾推出基于 OpenClaw 的本地远控工具 QClaw，但腾讯于 2026 年 12 月宣布 **QClaw 将于 2026 年 12 月 24 日正式停运**（数据保留至 2027-03-24），全量用户一键迁移至 WorkBuddy 并获 1,000 积分补贴，以统一桌面与企业 Agent 入口。QQ 体系除早期 QClaw 机器人通道外，未见独立全功能 Personal Agent 公开实锤 `[待核实/内测]`。
  - **功能与体验**：主打批量本地文件整理、数据清洗、研报/PPT 交付与代码重构，原生支持混元、DeepSeek、Kimi、GLM、MiniMax 多模型及 MCP/OpenClaw Skills；读取本地目录需前置授权，但半年内产品整合也让部分用户产生迁移疲惫。
  - **商业化定价**：个人免费版约 500 积分/月；个人付费版折合约 58–696 元/年（2,000–4,000+ 积分/月），加量包 38 元/1,000 积分；**SaaS 企业版 198 元/人/月**（2,376 元/人/年，含 2,000 积分/人/月团队共享池）；**专有云企业版 316 元/人/月**（100 坐席起）。
  - **元宝与元器**：元宝定位为绑定微信公众号/视频号独家信源的强搜索桌面/移动通用 AI 助手，长程挂机能力已让位于 WorkBuddy 与微信小微。

### 2. 字节系：豆包「小豆」、豆包手机助手 12.14 转折与扣子空间 / ArkClaw

- **豆包「小豆」（`[待核实/内测]` 邀请制公测中）与豆包电脑版**：
  - **策略与历史转折**：字节曾呈“手机硬件 GUI + 独立 App 小豆 + 豆包电脑版”三线齐发。2025 年 12 月联合中兴发布努比亚 M153 工程机（3,499 元），2026 年 9 月推出消费版努比亚 NaviX Ultra 并引入让三方声明权限的 **SAEP（屏幕自动化操作声明协议）**。然而由于社交、电商、金融等数百家主流 App 通过 SAEP 集体拒绝自动化操作叠加合规调整，**2026 年 12 月 14 日豆包手机助手正式宣布当晚 22 时下线系统级 GUI 智能体服务**，仅保留基础语音功能。字节移动端重心由此全面收缩至 **2026 年 11 月 24 日开启邀请制公测的独立 App「小豆」**。
  - **功能与体验**：小豆与豆包共享账号与长期跨应用记忆（支持设置面板「记住/忘记」管理），通过**官方授权**打通抖音、飞书、高德、百度网盘与 Wind，聚焦主动事务跟踪（监控抖音优惠券降价、估算宠物粮消耗提醒补货、吃药运动督促）及 AI 代打电话订座；豆包电脑版则负责本地文件整理、跨页填表与手机派发 PC 任务。核心槽点在于：邀请码一码难求、打通订单/网盘/通话带来的**“数据裸奔感”**、估算偏差沦为“推销式打扰”，以及与豆包主端并立造成的矩阵冗余感。目前与豆包共享会员权益 `[待核实/内测：独立收费未公布]`。
- **扣子空间（Coze Space）与火山引擎 ArkClaw**：
  - 扣子空间（2025 年 4 月内测）对标 Manus，提供快速「探索模式」与可中途介入纠偏的「规划模式」（Glass Box），内置金融/研报专家并接入 MCP；火山引擎 **ArkClaw**（2026 年 3 月）则将 OpenClaw 搬上云端并深度适配飞书。
  - **定价明细**：扣子个人免费版 0 元/月、进阶版 49 元/月（2,000 积分）、高阶版 99 元/月（4,000 积分）、旗舰版 239 元/月（12,000 积分）、尊享版 699 元/月（40,000 积分）；团队版 198 元/月起，企业版 980 元/月起。ArkClaw 首月促销曾低至 9.9 元，常规 Lite 版参考价约 **40 元/月**。

### 3. 阿里与蚂蚁系：灵光 2.0 / 支小宝阿宝、千问 Go 与无影 AC / JVS Claw

- **蚂蚁「灵光 2.0」与支付宝「支小宝 / 阿宝」**：
  - **策略整合**：支付宝 2024 年推出独立生活应用「支小宝」，2026 年 6 月在端内主推超级服务智能体「阿宝」；蚂蚁集团 2025 年 11 月推出全模态助手「灵光」（6 天下载破 200 万），2026 年 10 月升级为定位于“能管事”的 **「灵光 2.0」**。**2026 年 12 月，蚂蚁正式合并「灵光」与支付宝「阿宝」产研团队**，由副总裁蔡伟带队，将灵光的云端长程托管与支付宝的商户政务服务及「AI 付」交易闭环合一（与医疗健康「阿福」形成双翼）。
  - **功能与安全架构**：灵光 2.0 配备**独立云主机沙箱**实现 7×24 小时挂机（梳理账单、核查遗忘自动续费、机票盯盘、班级群通知整理），支持 MCP/CLI 接入支付宝、钉钉、飞书与米家；阿宝覆盖近 200 项生活政务服务并通过 **AHA 协议**向外输出。安全上依托蚂蚁 **APASS** 底座将用户凭证与 Agent 执行环境分离加密托管，资金端坚持「AI 跑腿，扣款授权始终在本人手中」。槽点主要集中在“查账单/群聊带来的监控感”、“盯冷门机票等低频高权场景实用性争议”，以及价格/规则幻觉下长程挂机的误操作风险。基础功能当前免费 `[待核实/内测：云主机高阶长期收费未公布]`。
- **阿里「千问 Go」与夸克 AI**：
  - **2026 年 10 月**千问 App 内嵌推出 Personal Agent **「千问 Go！」**并启动邀测 `[待核实/内测]`，夸克则主攻 AI 超级框与垂类搜索专家。千问 Go 主打高难度消费维权与生活跑腿闭环：全网比价找隐藏券、核查淘宝历史订单并代交涉申请「价保退款」、航班延误索赔、代打电话预约 4S 店保养，并接入阿里云 Meoo 秒悟的「我的应用」零代码生成个人工具。痛点在于与三方客服“磨嘴皮子”遇非标扯皮或防刷拦截时易卡死，且邀测期页面改版偶发路径断裂。当前以免费邀测为主 `[待核实/内测：独立定价未公布]`。
- **钉钉 AI 助理（DEAP）与阿里云无影（Agentic Computer / JVS Claw）**：
  - 2026 年底阿里将千问办公、钉钉与 Qoder 整合入统一企业 AI 架构。钉钉 **DEAP（企业 AI 平台）**主打组织内部 RAG、MCP 管理及审批/工单/多维表闭环；阿里云无影转型为 Agent Infra，推出托管主流框架的**无影 Agentic Computer（AC）**云电脑（4C8G 标准版约 **75.45 美元/月**起、8C16G 标准版约 **90.93 美元/月**起）与面向个人工作流的 **JVS Claw**（7 天试用；先锋版 **29 元/月**；匠心版首月 39 元/日常 **129 元/月**含 1,600 积分与 1 个 24/7 云端 Clawbot；大师版首月 219 元/日常 **429 元/月**含 5,600 积分与 3 个 Clawbot；纯本地 BYOK 免费）。

### 4. 华为系（及国产手机 OS 阵营）

- **华为「小艺智能体」（HarmonyOS NEXT / HarmonyOS 7）**：
  - **策略层**：HDC 2025 发布**鸿蒙智能体框架（HMAF）**，年底随 Mate 80/X7 落地 A2A 协作，HDC 2026 随 HarmonyOS 7 升级 **HMAF 2.0**，官方公布小艺日活突破亿级。通过“天工计划”激励开发者将应用 Skill 化、元服务化，以 OS 级意图分发重构移动流量分配。
  - **功能与安全架构**：支持“小艺看世界”、调用数百项系统数据与上千项应用 Skill，实现多智能体 A2A 协作（如“规划马拉松训练 + 订票 + 写日程”一句话连线多垂域 Agent）。基于 **Intents Kit**（`@InsightIntentPage`、`@InsightIntentFunction`）+ HMAF 2.0（支持 Skill、A2A、MCP 与受控 GUI）。安全上推出核心基础设施 **HPIC（个人智能计算平台）**，通过泰尔实验室认证构建“可用不可见、不存储、不滥用”的云上个人专属加密空间、硬件沙箱与「文件盒子」记忆，并支持「空白通行证」及对单个三方 Agent 一键关闭授权。
  - **体验与商业化**：随硬件免费预装覆盖亿级存量用户。主要用户槽点在于高频敏感调用触发的**“套娃式权限确认弹窗”**令人点麻木、A2A 数据透传给三方垂域智能体带来的黑箱感，以及「小艺改进计划」默认勾选引发的隐私争议。
- **国产手机 OS 阵营横向对照**：
  - **荣耀 YOYO**（MagicOS 9/10/11）：引入系统级 Agent Harness 调度框架与 MCP 架构，主打上百步长程任务链与可视化控制小窗，已融合 DeepSeek 深度思考与三方智能体商店。
  - **小米超级小爱 2.0**（澎湃 OS 4）：绑定自研 Xiaomi MiMo 模型，“专家模式”支持 20 步跨应用任务链，差异化在于“三指上滑全局记忆”“码号上岛”及人车家全生态联动。
  - **OPPO 小布助手**（ColorOS 15/16）：务实走通生态互联路线，通过 **AHA 协议**直接调用支付宝「阿宝」近 200 项生活服务，并直连肯德基、淘宝闪购、曹操出行智能体实现免跳转下单。

### 5. 百度系：「心响」、「百度搭子」与「超能小度」

- **「心响」App**：2025 年 4 月 Create 大会发布，定位为“人人免费可用的移动端 AI 任务完成引擎”，覆盖 200+ 任务（旅游规划、智慧图表、金价/热点例行盯盘、健康/法律多专家分身会诊等）。体验短板在于复杂任务等待超 1 分钟导致的慢响应、部分场景输出像“预设模板填表”缺乏灵气，以及独立 App 在大厂超级入口挤压下的留存承压。
- **「百度搭子」与「超能小度」**：2026 年 3 月上线「百度搭子」主攻专业办公与企业工位，并注入小度硬件升级为家庭管家「超能小度」（闺蜜机/智能屏/音箱/看护摄像机），联合文库网盘 **GenFlow** 形成“移动心响 + 桌面搭子 + 家庭小度”矩阵。百度搭子采用“个人免费 + Pro/Max 阶梯包月”及“企业席位 + 共享资源点池（250,000 资源点起购）”计费，主要槽点是重度任务资源点消耗极快且复杂生成文档在非原生软件中存在排版兼容瑕疵。

### 6. 本土先锋与开源生态：智谱、Manus、Kimi、MiniMax 与 DeepSeek 生态

- **智谱 AutoGLM 2.0 & AutoClaw（澳龙）**：国内 Phone-Use 开拓者。2025 年 8 月发布 AutoGLM 2.0 率先以“云手机/云电脑”避免抢占用户物理机；2025 年底开源 `Open-AutoGLM`；2026 年 3 月发布国内首个一键安装本地桌面客户端 **AutoClaw（澳龙）**，注册赠 500 积分，入门约 **29 元/月**（5,000 积分）且支持 BYOK 零软件费运行。核心挑战是云手机登录三方 App 仍需面对异地与云机风控验证码。
- **Manus 2.0 / 个人 Agent「Cue」**：2025 年 3 月现象级爆发；2025 年 12 月 Meta 宣布超 20 亿美元收购，但该交易于 **2026 年 4 月**因监管原因叫停；**2026 年 9 月 1 日**创始团队联合腾讯、红杉中国、真格基金等回购股份恢复独立（腾讯成最大外部支持方之一），9 月底密集推出 **Manus 2.0** 与个人助理 **Cue**；10 月传推进超 5 亿美元新融资、估值目标 40 亿美元 `[待核实/内测]`；**2026 年 12 月**在北京成立全资新公司「北京蝴蝶新生科技」释放回归内地信号。海外版坚持“云端虚拟机 + Glass Box 实时接管”标杆体验，采用「Credits + 订阅」制（最高约 **199 美元/月**），内地市场定价尚待落地公布 `[待核实/内测]`。
- **Kimi Work & Kimi Claw**：月之暗面采用“本地 + 云端”双轨策略。**Kimi Work** 桌面客户端内置本地 Cron 定时引擎并支持手机端 Kimi App 远程审批（但本地 Cron 依赖电脑开机常驻，休眠不补跑）；**Kimi Claw** 则提供基于 OpenClaw 演进的 7×24 小时云端托管（内置 5,000+ Skills 与持久记忆），对应高级订阅通常约 **199 元/月**（如 Allegretto 档位）。
- **MiniMax MaxClaw**：主打全模态长程规划、全栈构建与“离开工位后通过移动端随时纠偏干预”的云端 OpenClaw 托管体验，基础版订阅约 **39 元/月**（部分海外/早期口径折合约 19 美元/月）。
- **DeepSeek 生态（DeepSeek Bot / DSH）与“百虾大战”全景**：DeepSeek 在 2026 年虽未主推封闭式 C 端云电脑硬件，却凭借年中全面切换的百万上下文、图文融合 **DeepSeek V4 系列**（`deepseek-v4-pro` / `deepseek-v4-flash`）成为国内代理生态的“事实标配大脑”。技术侧衍生出两条核心开源路线：（1）OpenClaw 官方插件 `@openclaw/deepseek-provider`，利用 API Cache Read/Write 大幅压低长程循环成本；（2）2026 下半年爆火的 **DeepSeek Harness（DSH）** 插件体系（如网易有道开源桌面 Agent LobsterAI 即从 OpenClaw 整体迁移至 DSH）——基于底层 Cordis 引擎实现模型、工具、沙箱与 UI 的时空可组合热插拔（卸载自动回滚副作用），并通过 append-only 日志实现 `resume / fork / replay` 完美回放。围绕 OpenClaw 改造，2026 年 3 月起国内大厂掀起“百虾大战”，C 端起步价集中在 **29 元/月 至 199 元/月**（AutoClaw 29 元、JVS Claw 29–429 元、MaxClaw 39 元、ArkClaw 约 40 元、WorkBuddy 折合 5–58 元起/企业 198 元/人/月、Kimi Claw 约 199 元）。

---

## 五、中外大厂全景横向对比矩阵

下表将海外 8 大标杆与国内 12 支主力阵营拉齐在同一坐标系下，对比其工程架构与商业化差异：

| 产品 | 所属生态 | 入口形态 | 运行环境 | 记忆机制 | 主动与定时能力 | 权限与 HITL 接管 | 生态连接 | 商业化定价 | 核心优势与短板 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **OpenClaw** | 开源社区 | IM 桥接 + CLI | 本地主机 / VPS / 第三方托管 Docker | 本地状态 + Compaction + `SOUL.md` | 原生 Cron + Heartbeat 心跳 | Lobster Resume Token 断点审批 | IM 渠道 + 社区 Skills + `@openclaw/deepseek-provider` | 开源免费；托管 15–49+ 美元/月 + BYOK | 极客自由度最高；公网 RCE、明文窃密与账单失控风险高 |
| **OpenAI Dots** | OpenAI | `chatgpt.com/dots` / Slack / Teams | 隔离 Linux+Chrome 云容器 + `@dotmail.com` | 与 ChatGPT 中央记忆双向同步 | Proactive Research 主动扫描与唤醒 | Auto-review + Custom Rules | 4,000+ 第三方连接器 + Codex CLI | Plus 20 美元/月起；Pro/Business 100–500 美元/月 | 零门槛继承记忆；断开不自动清记忆、企业默认开启焦虑 |
| **Claude Cowork** | Anthropic | Web / Mobile / Desktop 统一框 | Cloud Routines 云端容器 + 本地虚拟化 / Computer Use | 跨会话记忆 + 项目文件夹 + MCP | Cloud Routines 云定时 + Webhook | Manual / Auto-pilot / Skip-all 三档 | Connectors → 隔离浏览器 → Computer Use | Pro 20 / Max 100 / Ultra 200 美元/月（统一池） | 长程文档/代码完成度高；耗额 5–20 倍极快、5 小时窗口频繁撞限 |
| **Meta Muse** | Meta | iOS / Android / Mac / WhatsApp | 独立云端 Muse Secure VM | 跨会话主动记忆 + 定制 Space | 后台异步推进与定时提醒 | 独立网关 **Sentinel** 聊天窗外强拉起 | WhatsApp / IG / FB / Stripe / Adobe | Free 0（1 亿/周）/ Power 20 / Max 100 美元/月 | 全功能免费拉新 + 200+ tokens/s + 安全隔离；电商反爬封杀代购 |
| **Grok Bot** | xAI / Cursor | Web / Grok Build（原 Cursor） | 持久化共享云电脑（每 Bot 独立屏）+ 可选本地 | 云电脑文件 + 示教固化 Routine | 纯对话自然语言配置 Cron | **Take control** 接管 2FA/CAPTCHA + 本地弹窗 | X / 邮箱 / GitHub / Linear + 路由 Claude Opus 5.5 | 初期 Cursor 独立池；X Premium 30 美元/月起（Opus 5.5 另计） | 预热环境 + 跨模型路由极强；云机 IP 易撞验证码、同号共享 Cookie |
| **Tasks in Gemini** | Google | Gemini 主框 `Task` 模式 | Google 云端虚拟机（关机继续） | Google Drive + Cloud Memory Bank | 免费按日 / 付费按小时调度 | Checkpoint 关键动作拦截 + 隐私开关 | Workspace / Chrome / Android / Google Pay / MCP | 核心国 Free 0 / Plus 4.99 / Pro 19.99 / Ultra 99.99–199.99 美元/月 | 国民级免费试水、Drive 记忆天然联动；Workspace 围栏强且非标域名报错多 |
| **Copilot Cowork** | Microsoft | M365 Home/Chat/Cowork | 云租户沙箱 + Win11 Agent Workspace | **Work IQ** 企业语义工作图谱 | Copilot Actions 定时 + Autopilot 主动 | 预览风险提示 + **Agent 365** 管控 | M365 全家桶 + Dynamics + MCP | 席位 21–30 美元 + Credits（0.01 美元/个）+ Agent 365 15 美元 | 企业组织图谱与合规控制面最强；12.01 启用 7 天滚动上限、继承乱权限风险 |
| **Siri AI (iOS 27)** | Apple | 系统全局手势 + 独立 Siri App | 端侧优先 + 无状态 PCC 隐私云 | Spotlight 索引 + `IndexedEntity` | 偏实时意图与屏幕感知（缺云端 Cron） | 按 App Intent 声明隐私等级 + 系统弹窗 | **App Intents 2.0**（废弃 SiriKit）+ Gemini 协同 | 硬件附带 0 美元（重度云请求设上限，扩充价 `[待核实/未公开]`） | 系统深度原生与隐私口碑；强劫持 Spotlight、欧盟 DMA 首发封锁 |
| **微信「小微」** | 腾讯 | 微信首页左上角入口 | 微信生态内云端 | 微信聊天与服务上下文偏好 | 偏目标驱动与 AI 社交协作 `[待核实/内测]` | **AI 专属卡**资金硬隔离 + 笔笔确认 | 小程序双轨解析接入 + 官方生态 API | C 端免费 `[待核实/内测]` | 国民级高频交易与社交闭环；灰度极慢、完全无法跨出微信生态 |
| **WorkBuddy** | 腾讯 | PC 桌面端 + WMA 云端 | 本地桌面 + 云托管（整合 QClaw） | 本地项目目录 + 上下文 | 支持多 Agent 并行与微信远控潜力 | 目录授权 + 电脑管家安全隔离 | MCP + OpenClaw Skills + 混元/DeepSeek/Kimi 等 | 个人 58–696 元/年；SaaS 企业 198 元/人/月 | 企业与本地办公整合度高；半年两代龙虾切换引发迁移疲惫 |
| **豆包「小豆」** | 字节 | 独立 App（豆包电脑版协同） | 云端 + 官方授权 API | 与豆包共享账号与跨应用长期记忆 | 后台事务跟踪（优惠/补货）+ 代打电话 | 下单/外呼前人工确认 | 官方授权抖音/飞书/高德/网盘（手机助手 GUI 已于 12.14 下线） | 共享豆包会员 `[待核实/内测]` | 主动生活提醒贴近日常；邀请制门槛高、数据裸奔感与误报推销争议 |
| **扣子空间 / ArkClaw** | 字节 | Web 工作台 / 火山引擎云端 | 云端沙箱（7×24） | 工作区上下文与任务记录 | ArkClaw 支持 7×24 在线运行 | 扣子「规划模式」可中途人工调整 | MCP（飞书/高德/数据库） | 扣子 0/49/99/239/699 元/月；ArkClaw 约 40 元/月 | Glass Box 规划可控性好、飞书适配深；生成 PPT/网页积分扣减快 |
| **蚂蚁灵光 2.0 / 阿宝** | 蚂蚁 | 灵光独立 App / 支付宝阿宝 | **独立云主机沙箱**（7×24） | 账单/出行/群通知长期托管 | 账单核查、机票盯盘、定时跟进 | **APASS** 凭证隔离 + 资金本人确认 | 支付宝 200+ 服务（AHA 协议）+ MCP/CLI | 基础免费 `[待核实/内测：云主机收费未公布]` | 金融级隔离与交易闭环；查账单引发隐私戒备、低频高权场景实用性争议 |
| **千问 Go** | 阿里 | 千问 App 内嵌 | 云端 Pro + 生态 API | 淘宝历史订单与出行记忆 | 价保盯盘、航班延误自动追踪 | 执行轨迹实时可视化 + 随时叫停 | 淘宝/高德/大麦/夸克 + Meoo 秒悟 | 免费邀测 `[待核实/内测]` | 消费维权跑腿极具实用体感；三方客服非标扯皮易卡死、偶发路径断裂 |
| **JVS Claw / 无影 AC** | 阿里云 | 云端 Clawbot / 云电脑 | 7×24 云端专属沙箱 | 持久化云桌面与工作流记忆 | 7×24 离线后台执行 | 企业统一网关与审计控制 | 托管 OpenClaw / Claude Code / Codex / Kimi Code | JVS 29–429 元/月；无影 AC 75.45 美元/月起 | 云桌面 Infra 扎实、兼容多框架；重度积分包消耗仍需精细预算 |
| **华为小艺** | 华为 | HarmonyOS 系统全局中枢 | 端云协同 + **HPIC** 隐私空间 | 长期记忆「文件盒子」+ 系统数据 | A2A 多智能体协同调度 | 空白通行证 + 单三方 Agent 独立开关 | Intents Kit + HMAF 2.0 + A2A + MCP | 硬件预装免费（亿级 DAU） | OS 原生唤醒与隐私认证最强；「套娃式弹窗」繁琐、A2A 数据透传黑箱感 |
| **百度心响 / 搭子** | 百度 | 移动端 App / 办公桌面端 | 云端多智能体调度 | 文库网盘 GenFlow + 办公上下文 | 例行盯盘（金价/热点）+ 家庭看护 | 任务流程预览与确认 | MCP + 百度生态 + 小度硬件矩阵 | 心响免费；搭子个人包月 + 企业 25 万资源点起购 | 场景覆盖广且软硬一体；心响偏慢且模板化、搭子资源点消耗极快 |
| **AutoGLM 2.0 / AutoClaw** | 智谱 | 云手机 / 本地客户端 | 云端虚拟手机 / 本地桌面 | 云机环境与本地工作台状态 | 7×24 云手机执行 | 本地桌面端授权干预 | `Open-AutoGLM` 开源 + BYOK | 开源免费；AutoClaw 29 元/月起（BYOK 免费） | 云手机不抢占物理机、性价比高；云机登录三方 App 易撞风控验证码 |
| **Manus 2.0 / Cue** | 蝴蝶效应 | Web / 个人助手 | 云端虚拟机沙箱 | 个人邮件与项目空间上下文 | 异步长程规划与多步推进 | 右侧云电脑实时屏幕暂停接管 | 云浏览器 + 终端 + 办公账号 | 海外最高约 199 美元/月（内地待定 `[待核实/内测]`） | Glass Box 体验开创者、交付质量高；Credits 消耗快、回归国内合规待验证 |
| **Kimi / MaxClaw** | 月之暗面 / MiniMax | 本地+云托管 / 云托管+移动端 | 本地 Cron / 7×24 云端 OpenClaw | 持久云端记忆（5,000+ Skills） | Kimi Work 本地 Cron（关机不补）/ 云端 7×24 | 手机端远程审批与随时纠偏 | Skills 生态 + 全模态工具链 | Kimi Claw 约 199 元/月；MaxClaw 约 39 元/月起 | 手机远控+云端省心；本地端受关机限制、云端版同样面临长程算力成本 |

---

## 六、战略洞察：可借鉴点、不可抄点与差异化机会

### 1. 为什么 2026 Personal Agent“火得快、留存慢、耗额痛、安全翻车”？

复盘过去一年多款现象级产品的真实用户反馈，行业四大顽疾的根因已完全暴露：

1. **留存断崖（“尝鲜即弃”）**：绝大多数产品把 Cron 定时任务藏在复杂的 Workflow 画布后，普通用户根本不会配置；同时早期“查冷门机票、算宠物粮补货”等场景往往属于**低频但要求极高隐私权限的伪刚需**，算力消耗大却缺乏高频正反馈。
2. **经济账倒挂（“耗额痛”）**：单次多步 Agent 循环的 Token 消耗是普通聊天的 **5–20 倍**。无论海外 Anthropic 的 5 小时窗口限流、Microsoft 12 月新推的 7 天滚动上限，还是国内百度搭子/扣子空间/WorkBuddy 积分见底过快，都说明**用纯推理模型反复走开放式试错循环在商业上不可持续**。
3. **安全与隐私信任危机（“翻车与裸奔感”）**：主模型在阅读陌生网页/邮件时一旦遭遇 Indirect Prompt Injection，就会自己被骗着按下发送键或删库；而 OpenAI Dots“断开不删记忆”、Microsoft Copilot“忠实继承原本混乱的 SharePoint 权限”、国内“打通账单与聊天记录”的裸奔感，都在把普通用户推回观望。
4. **生态对抗与执行脆弱性**：海外面临 Amazon/Cloudflare/GeeTest 反爬与 CAPTCHA 频繁卡死；国内更在 2026 年底彻底见证了超级 App 对非授权 GUI 模拟点击的“围剿”。

### 2. 给大厂产品经理与独立/垂类团队的行动建议

#### 面向大厂 PM（生态型与平台型团队）

- **可借鉴（必须直接吸收的行业最佳实践）**：
  1. **云电脑 + Glass Box 实时接管**：云端沙箱扛下 90% 脏活累活，前端标配“三态监控面板 + 实时桌面流”，遇到 2FA/Captcha/支付立刻暂停并亮出 `Take control`（借鉴 Grok Bot 与 Manus 2.0）。
  2. **“Aha Moment 后顺势追问”式 Cron 转化**：不在冷启动期逼用户填定时任务表单，而是在用户首次拿到满意日报或调研结果后，由 Agent 用一句话自然追问“要不要每天早 9 点自动推给你？”（借鉴 Grok Bot 与 Tasks in Gemini）。
  3. **物理隔离的独立网关与资金卡**：判断“是否放行外发/支付”的守门员必须独立于主推理上下文（Meta Sentinel / OpenAI Auto-review 范式），涉及交易强绑定独立限额子账户（微信 AI 专属卡 / 蚂蚁 APASS）。
- **不可抄（千万避开的大坑）**：
  1. **不要强行劫持用户既有的确定性肌肉记忆入口**：Apple Siri AI 劫持原生 Spotlight 下拉搜索引发的口碑反噬证明，不能用慢速且不确定的 LLM 替换 0.2 秒确定性本地直达。
  2. **不要做“断开不删记忆”或盲目继承混乱权限**：必须首发内置**可查看、可编辑、可一键物理销毁的记忆面板**，并在接入企业/个人云盘前做权限最小化预检（避坑 Dots 与 Copilot）。
  3. **不要只靠“20 美元/199 元无限量”打价格战**：必须尽早设计“席位 + Credits/积分池 + 第三方重模型独立计价”双轨结构。
- **差异化破局方向**：
  - 国内大厂应放弃低效模拟点击，转向把**自家生态内最难人工扯皮的高摩擦闭环做透**（如千问 Go 的淘宝价保交涉、微信小微的熟人 Agent 预约协调）；OS 厂商则应借 **HPIC 级隐私认证 + 合并授权弹窗**解决“套娃确认麻木症”。

#### 面向独立开发者与垂类团队（创业与敏捷团队）

- **可借鉴（低成本撬动大体验的杠杆）**：
  1. **拥抱「一次探索、固化为确定性 Skill」架构**：借鉴 `@openclaw/lobster` 与 DeepSeek Harness（DSH）的时空可组合与日志回放理念——让昂贵大模型只负责首次把复杂链路跑通，随后自动沉淀为低成本、确定性的脚本/Skill 复用，将后续运行成本压低 90% 以上。
  2. **务实的跨模型动态路由**：不绑定单一模型，日常巡检与页面解析路由至高性价比模型（如 DeepSeek V4 / Haiku 5.5），关键规划才调用 Opus 5.5 / Astra（借鉴 Grok Bot 与 WorkBuddy）。
- **不可抄（必死无疑的正面硬刚）**：
  1. **严禁再押注通用跨 App GUI 模拟点击**：豆包手机助手 2026.12.14 下线已彻底宣判“无协议强点超级 App”在中国大陆市场商业不可行；同样不要在没有独立安全容器的情况下提供裸奔式本地全盘读写工具。
  2. **不要做同质化“一键套壳云龙虾”**：29–40 元/月的低价云托管已被火山、阿里云、MiniMax、智谱铺满，纯卖 Docker 托管没有定价权。
- **差异化机会（2027 年真正的蓝海）**：
  1. **高摩擦垂直行业的“领域 Skill 包 + 专属连接器”**：例如跨境电商自动申诉与店铺巡检、投研/法务合规底稿核查、财税对账自动化、独立站 SEO 与社媒矩阵经营——用行业 Know-how 和自有数据源/合规 API 接口建立大厂通用助理顾不上的护城河。
  2. **企业级 Agent 安全审计与权限防火墙工具（Middle-ware）**：伴随 Dots、WorkBuddy、Cowork 在企业内普及，“事前权限梳理、运行时 Prompt 注入拦截、事后记忆物理擦除与账单熔断”的独立 B2B 治理插件存在确定性买单需求。

> **延伸阅读与落地实操**：如果你正在立项、撰写 PRD 或进行研发/安全评审，请配合阅读本系列的工程化实操指南：[Personal Agent 产品经理落地 SOP](./ai-usage/personal-agent-pm-sop.md)。

---

## 七、参考来源与核验说明

本文核心事实均经公开一手文档与权威媒体交叉核验，信息截止日期为 **2026 年 12 月**。主要参考来源如下：

### 海外官方与权威参考来源

- **OpenClaw**：[OpenClaw Wikipedia](https://en.wikipedia.org/wiki/OpenClaw)、[OpenClaw Lobster GitHub](https://github.com/openclaw/lobster)、[CSA Enterprise OpenClaw Zero-Trust Hardening Guide (2026-03)](https://labs.cloudsecurityalliance.org/wp-content/uploads/2026/03/enterprise-openclaw-zero-trust-hardening-guide-v1.pdf)（核实日期：2026-12-14）
- **OpenAI Dots**：[Introducing Dots (OpenAI, 2026-09-29)](https://openai.com/index/introducing-dots/)、[Pricing and billing for Dots in ChatGPT Enterprise](https://help.openai.com/en/articles/20001641-pricing-and-billing-for-dots-in-chatgpt-enterprise)、[Introducing ChatGPT Agent](https://openai.com/index/introducing-chatgpt-agent/)、[Introducing Operator](https://openai.com/index/introducing-operator/)、[Dots Architecture & Security Audit](https://www.alekseialeinikov.com/en/blog/topics/ai/openai-dots-chatgpt-dots-explained-pricing-security-vs-openclaw)（核实日期：2026-12-14）
- **Anthropic Claude Cowork**：[Claude Cowork Web & Mobile](https://claude.com/resources/articles/cowork-web-mobile)、[Let Claude use your computer in Cowork](https://support.claude.com/en/articles/14128542-let-claude-use-your-computer-in-cowork)、[Claude Sonnet 5.5 (2026-09-28)](https://www.anthropic.com/claude-sonnet-5-5)（核实日期：2026-12-14）
- **Meta Muse**：[Meta Muse 官网](https://ai.meta.com/muse/)、[Meet Muse: Now in the EU (Meta Newsroom, 2026-12)](https://about.fb.com/news/2026/12/meet-muse-your-personal-ai-agent-now-in-the-eu/)、[Adobe Expands AI Assistant Connectors (2026-12-10)](https://blog.adobe.com/en/publish/2026/12/10/adobe-expands-ai-assistant-connectors)、[Muse (AI agent) Wikipedia](https://en.wikipedia.org/wiki/Muse_(AI_agent))（核实日期：2026-12-14）
- **xAI Grok Bot & Grok Build**：[Grok Bot More Plans (2026-08-26)](https://grok.com/news/grok-bot-more-plans)、[Grok Bot Computer & Apps Docs](https://docs.grok.com/grok-bot/computer-and-apps)、[Agent Computer Use (Cursor Blog)](https://cursor.com/blog/agent-computer-use)、[Cursor (company) Wikipedia](https://en.wikipedia.org/wiki/Cursor_(company))（核实日期：2026-12-14）
- **Google Tasks in Gemini**：[Tasks in Gemini (Google Blog)](https://blog.google/innovation-and-ai/products/gemini-app/tasks-in-gemini-free-new-features/)、[Google Closes Project Mariner (PCMag, 2026-05)](https://www.pcmag.com/news/google-closes-project-mariner-web-browsing-ai-shut-down-earlier-this-week)（核实日期：2026-12-14）
- **Microsoft Copilot Cowork**：[Copilot Cowork is now generally available (2026-06-16)](https://www.microsoft.com/en-us/copilot/blog/2026/06/16/copilot-cowork-is-now-generally-available/)、[Understand Copilot Credits (Microsoft Support)](https://support.microsoft.com/en-us/microsoft-365-copilot/understand-copilot-credits-microsoft-365)（核实日期：2026-12-14）
- **Apple Siri AI (iOS 27)**：[App Intents & Siri AI Developer Updates (Apple Developer)](https://developer.apple.com/news/?id=gdk2umrf)、[iOS 27 Wikipedia](https://en.wikipedia.org/wiki/IOS_27)、[Server-side Usage Limits for Apple Intelligence (Apple Support)](https://support.apple.com/en-ie/127901)（核实日期：2026-12-14）

### 国内官方与权威媒体参考来源

- **行业转折与合规底线**：[豆包手机助手 2026-12-14 下线系统级服务（凤凰网科技）](https://i.ifeng.com/c/8yqXzGd8R0p)、[亿邦动力 2026-12-14 报道](https://www.ebrun.com/20261214/728494.shtml)、[澎湃新闻反爬与风控分析](https://www.thepaper.cn/newsDetail_forward_33677317)、[君合律师事务所 Personal Agent 合规评述](https://www.junhe.com/law-reviews/2933)
- **腾讯系**：[微信「小微」灰度测试（极客公园 2026-06）](https://www.geekpark.net/news/370155)、[IT之家 2026-06](https://www.ithome.com/0/966/534.htm)、[微信支付 AI 专属卡（Moomoo 2026-06-17）](https://www.moomoo.com/hans/news/post/71659569/ai-exclusive-cards-arrive-as-wechat-completes-its-agent-ecosystem)、[OpenClaw 官方微信渠道文档](https://docs.openclaw.ai/zh-CN/channels/wechat)、[腾讯云 WorkBuddy 官方计费与文档](https://cloud.tencent.com/document/product/1831/134333)、[QClaw 停运迁移公告报道（凤凰网 2026-12）](https://web3.ifeng.com/c/8wfwDC3QIKg)、[腾讯云开发者社区 2026-12](https://developer.cloud.tencent.com/article/2751309)、[腾讯元宝报道（36氪）](https://m.36kr.com/p/4005697602228358)
- **字节系**：[豆包「小豆」公测报道（36氪 2026-11-24）](https://m.36kr.com/p/4083578123184773)、[腾讯新闻 2026-11-24](https://news.qq.com/rain/a/20261124A0CLGH00)、[扣子空间内测（财联社 2025-04）](https://m.cls.cn/detail/2011736)、[Coze 官方计费文档](https://docs.coze.cn/cozespace_coze_billing_overview)、[火山引擎 ArkClaw 定价报道（凤凰网 2026-03）](https://i.ifeng.com/c/8rQgx0fNmSA)、[36氪 2026-03](https://eu.36kr.com/zh/p/3722503066417798)
- **阿里与蚂蚁系**：[蚂蚁集团新闻稿](https://www.antgroup.com/hk/news-media/press-releases/1781596800000)、[蚂蚁灵光 2.0 与 APASS（亿欧 2026-10-27）](https://www.iyiou.com/briefing/202610271942367)、[灵光与阿宝团队合并（搜狐财经 2026-12）](https://timeline.sohu.com/news/nRMxf1dr1K)、[千问 Go 邀测（21世纪经济报道 2026-12-10）](https://m.21jingji.com/article/20261210/herald/5e5fc6f671238f86308a2b50d1d5c402.html)、[夸克 AI（财联社 2025）](https://m.cls.cn/detail/2057712)、[钉钉 AI 助理文档](https://open.dingtalk.com/document/aipass/automatically-generate-an-ai-assistant-1)、[阿里云无影 Agentic Computer 计费文档](https://www.alibabacloud.com/help/zh/jvs/agentic-computer-billing-instructions.md)、[阿里云 JVS Claw 文档](https://developer.aliyun.com/article/1723141)
- **华为及国产手机 OS**：[华为开发者博客 HMAF 2.0 与 HPIC](https://developer.huawei.com/consumer/cn/blog/topic/03229390719229029)、[HarmonyOS 7 与小艺亿级 DAU（C114 通信网 2026）](https://m.c114.com.cn/w3542-1317929.html)、[OPPO 小布与 AHA 协议（凤凰网科技）](https://tech.ifeng.com/c/8uitzwbrroz)、[什么值得买实测](https://post.m.smzdm.com/p/a26zlrp7/)
- **百度与本土先锋**：[百度心响（36氪 2025-04）](https://m.36kr.com/p/3259850334830341)、[OFweek 评测](https://m.ofweek.com/ai/2025-04/ART-201700-8110-30661972.html)、[百度搭子与超能小度（界面新闻 2026）](https://www.jiemian.com/article/15070000.html)、[百度智能云企业计费文档](https://cloud.baidu.com/discover/ent-billing-price.html)、[智谱 AutoGLM 2.0（智源社区 2025-08）](https://hub.baai.ac.cn/view/48293)、[Manus 2.0 / Cue 独立回购报道（36氪 2026-10）](https://m.36kr.com/p/4022822963269760)、[北京新公司成立报道（联合新闻网 2026-12）](https://udn.com/news/story/7333/9915939)、[Kimi Work 官方文档](https://www.kimi.com/resources/kimi-work-introduction)、[Kimi Claw 官方文档](https://www.kimi.com/resources/kimi-claw-introduction)、[国内百虾大战定价对比（36氪 2026）](https://m.36kr.com/p/3706821924106376)、[DeepSeek Harness 架构解析（腾讯新闻 2026-08）](https://news.qq.com/rain/a/20260813A0EB8Q00)
