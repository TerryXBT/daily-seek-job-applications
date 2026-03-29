# daily-seek-job-applications

帮助应届生和早期求职者，用规则化 AI 工作流节省 SEEK 重复投递时间。

这是一个面向 AI Agent 的 SEEK 求职自动化工作流模板，适用于 Claude Code、基于 OpenAI 的 Agent，或其他具备浏览器自动化能力的工具。

当前版本的定位很明确：

- 先把 SEEK 做扎实
- 优先解决重复投递劳动
- 用清晰规则控制行为，而不是做黑箱式自动海投

## 3 分钟开始

如果你只是想快速上手，按这个顺序就够了：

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

## 你需要自己准备什么

- 姓名和联系方式
- 签证与工作权利说明
- 薪资预期
- SEEK 账户里的简历名称
- 目标职位关键词
- 跳过规则
- 本地日志路径
- 可选的 Notion 数据库信息

详细配置见：

- [README.md](README.md)
- [docs/configuration.md](docs/configuration.md)
- [skill/daily-seek-job-applications.md](skill/daily-seek-job-applications.md)

## 常见问题 FAQ

### 我可以直接把 GitHub 链接丢给 Agent 吗？

不建议。公开仓库更适合作为模板。真正执行时，应该用你自己的本地私有副本，因为只有那里才应该包含你的真实资料和配置。

### 没有 Notion 能不能用？

可以。Notion 是可选的，主要作用是同步记录。没有 Notion 也可以只用本地日志。

### 现在支持 LinkedIn 或其他平台吗？

目前不建议这样宣传。公开版现在是 SEEK-first。以后可以扩展，但当前说明、规则和模板都是按 SEEK 写的。

### 如果我有问题，可以联系你吗？

可以。

- Email: [tche1230@gmail.com](mailto:tche1230@gmail.com)
- X: [@Terry_XBT](https://x.com/Terry_XBT)

如果是私密问题、较长问题，建议发 email。  
如果是公开交流、轻量提问，建议发 X。

## 更多信息

- [README.md](README.md)
- [README.en.md](README.en.md)
- [docs/safety-and-limitations.md](docs/safety-and-limitations.md)

## License

MIT
