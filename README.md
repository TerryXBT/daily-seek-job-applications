# daily-seek-job-applications

简体中文 | [English](README.en.md)

帮助应届生和早期求职者，用规则化 AI 工作流节省 SEEK 重复投递时间。

这是一个面向 AI Agent 的 SEEK 求职自动化工作流模板，适用于 Claude Code、基于 OpenAI 的 Agent，或其他具备浏览器自动化能力的工具。

这个项目的定位很直接：

- 先把 SEEK 做扎实
- 重点解决重复投递劳动
- 用清晰规则控制行为，而不是做黑箱式“自动海投”

## 3 分钟开始

如果你只是想知道怎么用，按这个顺序就够了：

1. clone 或下载这个仓库
2. 做一份你自己的私有副本
3. 把模板里的占位符换成你的真实信息
4. 检查 SEEK 里的简历名称是否和模板一致
5. 修改问答模板和 cover letter，让它们符合你的真实情况
6. 如果需要 Notion，同步前先按 [docs/notion-schema.md](docs/notion-schema.md) 配好字段
7. 用 Claude Code、OpenAI Agent 或其他类似工具，在你的本地私有目录里运行
8. 真正提交前，先做一次不提交的演练

## 它适合谁

- 想减少重复投递劳动的应届生和早期求职者
- 想尝试 AI 辅助求职工作流的人
- 正在使用 Claude Code、OpenAI Agent 或类似工具的人

## 它能做什么

- 搜索 SEEK 上的目标职位
- 按规则过滤职位
- 按岗位线路切换简历
- 自动写入 cover letter
- 回答常见 employer questions
- 维护本地日志
- 可选同步到 Notion

## 当前范围

目前公开版明确是 **SEEK-first**。

这样做更可信，因为：

- 目前真正写过、试过、整理过的对象是 SEEK
- 规则、页面处理方式和示例文档也都是围绕 SEEK 写的
- 先把一个平台讲清楚，比一开始就宣传多平台支持更稳

未来可以扩展到 LinkedIn 或其他平台，但现在更适合说“可扩展”，而不是“已经支持”。

## 使用前需要准备什么

每个用户至少需要准备并替换这些内容：

- 姓名和联系方式
- 签证与工作权利说明
- 薪资预期
- SEEK 账户里的简历名称
- 目标职位关键词
- 跳过规则
- 本地日志路径
- 可选的 Notion 数据库信息

完整清单见 [docs/configuration.md](docs/configuration.md)。

## 关键文件

- [skill/daily-seek-job-applications.md](skill/daily-seek-job-applications.md)
  公开分享用的 Skill 模板
- [docs/configuration.md](docs/configuration.md)
  每个用户需要替换的配置项
- [docs/notion-schema.md](docs/notion-schema.md)
  可选的 Notion 字段说明
- [docs/safety-and-limitations.md](docs/safety-and-limitations.md)
  边界、风险和限制
- [templates](templates)
  cover letter 和问答模板
- [examples](examples)
  示例格式，方便照着改成自己的版本

## 仓库结构

```text
daily-seek-job-applications/
├── README.md
├── README.en.md
├── LICENSE
├── .gitignore
├── CONTRIBUTING.md
├── DISCLAIMER.md
├── skill/
│   └── daily-seek-job-applications.md
├── docs/
│   ├── configuration.md
│   ├── notion-schema.md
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

## 重要使用原则

- 公开仓库只是模板，不是你最终直接运行的私人版本
- 真正执行时，应该在本地私有副本里运行
- 不要把你的真实个人信息、私有路径、令牌或敏感资料提交回公开仓库
- 真正自动提交前，先做一次不提交的演练

## 常见问题 FAQ

### 1. 我应该怎么开始？

先 clone 或下载这个仓库，做一份自己的私有副本，然后把模板里的个人信息、简历名称、问答模板和路径都换成你自己的，再交给 Claude Code 或类似工具在本地运行。

### 2. 我可以直接把 GitHub 链接丢给 Agent 吗？

不建议。公开仓库更适合作为模板。真正执行时，应该用你自己的本地私有副本，因为只有那里才应该包含你的真实资料和配置。

### 3. 没有 Notion 能不能用？

可以。Notion 是可选的，主要作用是同步记录。没有 Notion 也可以只用本地日志。

### 4. 现在支持 LinkedIn 或其他平台吗？

目前不建议这样宣传。公开版现在是 SEEK-first。以后可以扩展，但当前说明、规则和模板都是按 SEEK 写的。

### 5. 它会不会自动乱投？

这个模板本身是按规则控制的，不是无脑海投。它会跳过一些明显不合适的职位，也会把复杂情况放进 `Review First`。但最终怎么配置、怎么运行，还是要由使用者自己负责。

### 6. 如果我有问题，可以联系你吗？

可以。

- Email: [tche1230@gmail.com](mailto:tche1230@gmail.com)
- X: [@Terry_XBT](https://x.com/Terry_XBT)

如果是私密问题、较长问题，建议发 email。  
如果是公开交流、轻量提问，建议发 X。

## 安全和使用责任

这个仓库适合个人自动化实验和工作流设计参考。使用者需要自行负责：

- 遵守 SEEK 平台规则和当地法律
- 确保提交的信息真实准确
- 定期检查过滤规则是否还合理
- 自己判断是否适合无人值守运行

更多说明见 [docs/safety-and-limitations.md](docs/safety-and-limitations.md) 和 [DISCLAIMER.md](DISCLAIMER.md)。

## License

MIT. See [LICENSE](LICENSE).
