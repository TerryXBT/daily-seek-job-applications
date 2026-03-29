# daily-seek-job-applications

[English](README.md) | 简体中文

帮助应届生和早期求职者，用规则化 AI 工作流节省 SEEK 重复投递时间。

这是一个面向 AI Agent 的 SEEK 求职自动化工作流模板，适用于 Claude Code、基于 OpenAI 的 Agent，或其他具备浏览器自动化能力的工具。

这个仓库把一套个人使用的 SEEK 投递流程，整理成了一个可以公开分享、复用和改造的开源模板。它强调的是清晰规则、受控投递、本地记录，以及可选的 Notion 同步，而不是“见岗就投”的黑箱行为。

更实际一点说，它首先是一个帮助应届生或早期求职者节省重复投递时间的工具。

核心原则很简单：

**能通过过滤规则的，就投。工作量过大、风险过高或判断不清的，就进入 Review First。**

## 这个项目为什么存在

手动投简历里有很多重复劳动：

- 每天重复搜同一批职位
- 反复检查同样的资格要求
- 为不同岗位切换不同简历
- 重复回答类似的雇主问题
- 手动记录哪些岗位已经投过

这个项目的目标，就是把这些重复动作整理成一套更容易看懂、更容易复用、也更容易迭代的工作流。

## 你能得到什么

- 一份可复用的 SEEK Quick Apply Skill 模板
- 一套 PM / Data 双线路的规则化投递逻辑
- 一种把浏览器操作、本地记录和 Notion 跟踪结合起来的方式
- 一个适合做 AI 自动化、个人流程系统、求职工作流实验的参考项目

## 适合谁

- 想减少重复投递劳动的应届生和早期求职者
- 想尝试 AI 辅助求职工作流的人
- 正在使用 Claude Code、OpenAI Agent 或类似工具的人
- 对个人自动化、Agent Workflow、Career Ops 感兴趣的人

## 这不是什么

- 不是一个看不见规则的黑箱机器人
- 不是用来强行绕过外部 ATS 的工具
- 不是一个保证长期适配平台页面变化的系统
- 不是替代真实信息和人工判断的方案

## 核心能力

- 用规则过滤，而不是主观打分
- 按 PM / Data 线路自动选择简历
- 只聚焦 SEEK Quick Apply 场景
- 识别外部 ATS，并分流到 Review First
- 自动写入 cover letter 模板
- 处理常见 employer questions
- 维护本地 CSV 和 markdown 日志
- 避免短期内重复投同公司同线路岗位
- 可选同步到 Notion 做统一跟踪

## 默认安全边界

- 只有 SEEK 内部 Quick Apply 才自动提交
- 外部 ATS 职位一律进入 `Review First`
- 需要公民、PR 或安全许可的职位直接跳过
- 需要 Key Selection Criteria 的职位直接跳过
- 无法确定该用哪份简历的职位不自动投

## 当前范围

目前公开版应该明确定位为：**先把 Seek 做扎实。**

这是更稳妥的说法，因为：

- 目前这套工作流真正写过、试过、整理过的对象是 SEEK
- 规则、页面处理方式和示例文档也都是围绕 SEEK 写的
- 先把一个平台讲清楚，比一开始就宣传“多平台支持”更可信

从结构上看，这个项目未来是可以扩展到 LinkedIn 或其他平台的，但现阶段更适合把它描述成“可扩展”，而不是“已经支持”。

## 工作流概览

1. 用 `quickapply=true` 搜索 SEEK 结果页
2. 批量提取结果页职位信息
3. 先过滤掉排除标题、重复公司和明显不合适的岗位
4. 对候选职位再读取职位描述并做规则判断
5. 将职位分成 `skip`、`review_first`、`auto_apply`
6. 只对 SEEK 内部 Quick Apply 职位执行自动提交
7. 把所有处理结果写入本地日志
8. 把结果同步到 Notion
9. 生成每日摘要

## 仓库里包含什么

- [skill/daily-seek-job-applications.md](skill/daily-seek-job-applications.md)：公开分享用的 Skill 模板
- [docs/configuration.md](docs/configuration.md)：使用前需要改哪些配置
- [docs/usage.md](docs/usage.md)：别人最方便的使用方式说明
- [docs/repo-metadata.md](docs/repo-metadata.md)：GitHub 仓库简介、topics 和发布文案
- [docs/community-post.md](docs/community-post.md)：社区宣传帖草稿
- [docs/github-publishing.md](docs/github-publishing.md)：发布到 GitHub 的步骤说明
- [templates](templates)：cover letter 和问答模板
- [examples](examples)：示例资料、日报和日志样例

## 仓库结构

```text
daily-seek-job-applications/
├── README.md
├── README.zh-CN.md
├── CHANGELOG.md
├── LICENSE
├── .gitignore
├── CONTRIBUTING.md
├── DISCLAIMER.md
├── skill/
│   └── daily-seek-job-applications.md
├── docs/
│   ├── architecture.md
│   ├── configuration.md
│   ├── notion-schema.md
│   ├── examples.md
│   ├── usage.md
│   ├── repo-metadata.md
│   ├── community-post.md
│   ├── github-publishing.md
│   ├── launch-checklist.md
│   └── safety-and-limitations.md
├── templates/
│   ├── cover_letter_pm.txt
│   ├── cover_letter_data.txt
│   └── quick_answer_bank.md
└── examples/
    ├── profile.example.md
    ├── daily-report-example.md
    └── applications_log_example.csv
```

## 使用前需要配置的内容

在真正使用之前，你需要把模板里的占位符换成你自己的信息，并认真检查规则。

通常需要改的内容包括：

- 联系方式
- 签证和工作权利说明
- 不同线路的薪资口径
- 简历文件名
- 职位关键词和排除词
- 本地日志路径
- Notion 数据库 ID
- 同公司去重时间窗口

完整清单见 [docs/configuration.md](docs/configuration.md)。

## 使用者需要准备什么

如果别人想把这套东西改成自己的版本，至少要自己提供这些内容：

- 姓名和联系方式
- 签证与工作权利说明
- 薪资预期
- 简历名称
- 目标职位关键词
- 跳过规则和去重规则
- 本地日志路径
- 可选的 Notion 数据库信息

另外，雇主问题默认回答和 cover letter 模板也一定要先改成自己的真实内容，不能直接照抄就投。

## 上手方式

1. 先看 [docs/configuration.md](docs/configuration.md)，把模板替换成你自己的内容，最好在私有副本中完成。
2. 阅读 [skill/daily-seek-job-applications.md](skill/daily-seek-job-applications.md)，理解公开版 Skill 是如何组织的。
3. 按需要修改 [templates](templates) 里的问答模板和 cover letter 模板。
4. 先做一次不提交的演练，再决定是否开启自动投递。
5. 不要把你的真实个人信息、密钥和私有路径直接放进公开仓库。

如果想知道别人最方便的使用方式，见 [docs/usage.md](docs/usage.md)。

## 开源定位建议

如果你准备把这个项目公开分享，最好的定位不是“自动海投工具”，而是：

**一个面向结构化求职执行的 AI 工作流模板。**

公开版的 [skill/daily-seek-job-applications.md](skill/daily-seek-job-applications.md) 已经故意改成占位符模板，避免把个人敏感信息直接打包进开源仓库里。别人可以据此改造成自己的版本。

## 安全和使用责任

这个仓库适合个人自动化实验和工作流设计参考。使用者需要自行负责：

- 遵守 SEEK 平台规则和当地法律
- 确保提交的信息真实准确
- 定期检查过滤规则是否还合理
- 自己判断是否适合无人值守运行

这个项目目前的边界比较保守：

- 只自动提交 SEEK 内部 Quick Apply
- 外部 ATS 不强行自动化，而是进入人工复核
- 公民、PR 和安全许可岗位直接跳过

更多说明见 [docs/safety-and-limitations.md](docs/safety-and-limitations.md) 和 [DISCLAIMER.md](DISCLAIMER.md)。

## 开源发布配套材料

如果你要发布或宣传这个项目，仓库里已经包含这些材料：

- [docs/community-post.md](docs/community-post.md)：宣传帖草稿
- [docs/repo-metadata.md](docs/repo-metadata.md)：GitHub 仓库简介和 topics
- [docs/github-publishing.md](docs/github-publishing.md)：GitHub 发布步骤
- [docs/launch-checklist.md](docs/launch-checklist.md)：公开前自检清单
- [CHANGELOG.md](CHANGELOG.md)：首个版本说明

## 后续可以继续完善的方向

- 把个人资料进一步拆成独立配置文件
- 支持多城市和更多岗位线路
- 提升同公司去重逻辑
- 增加“提交前人工确认”模式
- 支持更多记录和同步目标，而不只限于 Notion

## 许可证

MIT，见 [LICENSE](LICENSE)。
