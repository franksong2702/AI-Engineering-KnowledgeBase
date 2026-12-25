---
type: dated-snapshot
abstraction_layer: 时效资料（带日期的快照）
date: 2026-12-25
as_of: 2026-12-25
review_by: 2027-03-31
status: active
scope: 帮助非技术读者了解 Personal Agent 产品的大致面貌，不是购买建议
versions: 各产品以表中标注的日期为准，未逐一核对版本号
evidence: 官方页面优先；二手报道在表中注明
course: everyday-ai-guide
tags: [PersonalAgent, 现状快照, 时效资料]
---

# Personal Agent 现状快照（2026 年 12 月）

> [!warning] 这一页会过期
> 资料截至 **2026 年 12 月 25 日**，最迟在 **2027 年 3 月 31 日**复核。如果你看到它时已经过了复核日期，请把下面的内容当历史读。原理见[认识 Personal Agent](01_认识PersonalAgent.md)，那一页过时得慢得多。
>
> 我们没有亲自试用和比较这些产品，下面只整理公开资料，**不是推荐**。本页由 Claude 协助整理，而 Claude Duet 是同一家公司的产品，请以各家官方资料为准。

## 一年里发生了什么

| 时间 | 事件 |
|---|---|
| 2025 年 11 月 | OpenClaw 的前身[首次发布](https://en.wikipedia.org/wiki/OpenClaw)，2026 年 1 月底改用现名 |
| 2026 年 5 月 19 日 | Google [公布 Gemini Spark](https://blog.google/innovation-and-ai/products/gemini-app/next-evolution-gemini-app/) |
| 2026 年 8 月 11 日 | xAI [发布 Grok Bot 测试版](https://grok.com/news/introducing-grok-bot) |
| 2026 年 9 月 8 日 | Meta [发布 Muse](https://about.fb.com/newsroom/2026/09/introducing-muse-personal-ai-agent/) |
| 2026 年 9 月 29 日 | OpenAI [发布 dots](https://openai.com/index/introducing-dots/) |
| 2026 年 10 月 21 日 | Anthropic [发布 Claude Duet 研究预览版](https://claude.com/resources/articles/claude-duet)，12 月 10 日[取消候补名单](https://claude.com/changelog/claude-duet-out-of-research-preview) |
| 2026 年 10 月至 11 月 | 国内多家公司[推出或测试个人 Agent](https://mobile.bjd.com.cn/pages/article/detail?id=s6b16821ce4b039a8e2f485f5) |

可以看出，这类产品先在技术爱好者中流行，再由大公司推向普通用户。

## 两种类型

- **托管型**：厂商负责运行，注册就能用。省事，但数据和规则由厂商管理。
- **自己部署型**：装在自己的电脑或服务器上。控制权大，维护和安全也归自己。

## 国际产品

这里只收录讨论较多、又能查到公开资料的几个，**不是完整名单**。没有列入的还有 Microsoft Copilot Cowork、Perplexity Computer、Manus、Poke 和 Lindy 等。

| 产品 | 类型 | 公开资料说它能做什么 | 使用条件 |
|---|---|---|---|
| OpenAI dots | 托管 | 在自己的云端电脑上持续工作，可设定哪些操作允许、要审批或禁止 | [官方页面](https://openai.com/index/introducing-dots/)称已在 Plus、Pro 和 Business 方案全球提供；[二手报道](https://onthewire.ai/article/how-to-set-up-a-chatgpt-dot-now-rolling-out-on-plus-to-uk-users-aged-18-and-over)引用帮助中心称需年满 18 岁 |
| Meta Muse | 托管 | 发邮件、订行程、购物；[官方](https://about.fb.com/newsroom/2026/09/introducing-muse-personal-ai-agent/)称敏感操作前会询问 | 9 月从美国开始，之后扩展到多地；[欧盟](https://about.fb.com/news/2026/12/meet-muse-your-personal-ai-agent-now-in-the-eu/)要求年满 18 岁，其他地区未核实 |
| Claude Duet | 托管 | [官方介绍](https://claude.com/resources/articles/claude-duet)称它用自己的虚拟机在后台工作，会定时查看已连接的账号、发送晨间简报。发邮件、购物等重要操作前会询问，但你预先安排的任务可能不再逐次询问 | 需付费方案；[帮助中心](https://support.claude.com/en/articles/17631495-get-started-with-claude-duet)称按账单地区在 153 个国家提供，不含欧洲经济区、英国和瑞士；Claude 的消费者账号[需年满 18 岁](https://support.claude.com/en/articles/15171100-age-assurance-on-claude) |
| Grok Bot | 托管，偏工作和团队 | [官方文档](https://docs.grok.com/grok-bot/overview)称它有自己的云端电脑，会记住偏好、文件和登录状态，可定时运行。自动审查默认开启，但[官方也说明](https://docs.grok.com/grok-bot/security/approvals-and-auto-review)那是模型的判断，不是硬性拦截 | 包含在 [SuperGrok 和部分 Cursor 付费方案](https://grok.com/news/grok-bot-more-plans)里；地区和年龄要求没有查到 |
| Gemini 的 Tasks（原名 Gemini Spark） | 托管 | 连接 Google 应用，处理定时和多步任务 | [二手报道](https://ppc.land/googles-gemini-agent-now-shares-a-name-with-its-8-year-old-to-do-app/)称 11 月改名，并在美、日、韩、加、澳、印对符合条件的用户免费；[另一篇](https://insidea.com/blog/ai/how-to-use-gemini-spark)称需年满 18 岁 |
| OpenClaw | 自己部署，开源 | 通过聊天软件指挥，可装技能、定时运行 | 需要动手能力；[沙箱默认关闭](https://docs.openclaw.ai/gateway/sandboxing.md) |
| Hermes Agent | 自己部署，开源 | [官方仓库](https://github.com/NousResearch/hermes-agent)称有跨会话记忆、定时任务，并能自己积累技能 | 需要动手能力 |

## 国内产品

以下来自[北京日报客户端](https://mobile.bjd.com.cn/pages/article/detail?id=s6b16821ce4b039a8e2f485f5)（2026 年 12 月 7 日）和 [21 经济网](https://www.21jingji.com/article/20261125/herald/62f81c477416ec38d9d4342f15616813.html)（2026 年 11 月 25 日）的报道，没有逐一到官方页面核实，年龄要求也没有查到。

| 产品 | 公司 | 报道时的状态 |
|---|---|---|
| 小豆 | 字节跳动（豆包） | 11 月 24 日开始公测，独立 App；北京日报称采用邀请制 |
| 千问 Go | 阿里巴巴 | 嵌入千问 App，逐步开放体验资格 |
| 灵光 2.0 | 蚂蚁集团 | 10 月推出，独立 App |
| 小微 | 腾讯 | 6 月起在微信内小范围测试，需要用户干预和多步确认 |
| 小元 | 腾讯 | 11 月开始招募首批内测用户 |

## 从这些产品里能看出什么

1. **“先问你再做”成了常见卖点。** 几家厂商都强调敏感操作前确认。至于实际问不问、问得清不清楚，要自己在设置里检查。特别留意**定时任务**：你安排一次之后，它可能不会每次都再问你。
2. **能不能进入别的 App 是一道坎。** 21 经济网报道，截至 2026 年 10 月，已有超过 150 款 App 拒绝豆包手机助手用模拟点击的方式操作。Agent 的能力不只取决于模型，也取决于别人让不让它进门。
3. **名字变得很快。** 同一个产品半年内就可能改名。记住“它能看什么、能做什么、谁来拦”，比记住名字有用。

## 复核时要查什么

- 每个产品是否还在，名字、地区、价格和年龄要求有没有变；
- 表中标为二手的内容，能否换成官方来源；
- 有没有新的重大安全事件；
- 改完后更新 `as_of` 和 `review_by`；如果不再维护，把 `status` 改为 `stale`。
