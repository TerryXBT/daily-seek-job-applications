# Community Post Drafts

## Short English Version

I turned my SEEK job application workflow into a reusable AI skill.

It is built for tools like Claude Code, OpenAI-based agents, and similar browser workflows. The system handles the repetitive parts of job applications with explicit rules:

- search SEEK roles by track
- filter jobs with a clear decision tree
- route the right resume
- inject cover letters
- answer standard employer questions
- log results locally
- sync outcomes to Notion

The key idea is simple:

If a role passes the filter tree, apply.
If it needs too much manual effort, send it to review first.

The scope is intentionally narrow. It only auto-submits SEEK internal Quick Apply flows. External ATS roles are routed to review instead of being forced through.

I am open sourcing it as a workflow template for people interested in job search automation, agent design, and structured personal ops.

## Short Chinese Version

我把自己在 SEEK 上投简历的流程整理成了一个可复用的 AI Skill。

它不是单纯的“自动点击脚本”，而是一套比较完整的规则化 workflow：

- 自动搜索目标岗位
- 按规则过滤职位
- 自动选择简历
- 自动写入 cover letter
- 回答标准 employer questions
- 本地记录日志
- 同步到 Notion

核心逻辑很简单：

能通过过滤规则的，就直接投。
工作量过大的，进入 Review First。

当前范围也故意收得比较窄，只处理 SEEK 内部 Quick Apply。外部 ATS 不强行自动化，而是分流到人工处理队列。

我把它开源成一个 workflow template，适合对求职自动化、AI agent、个人流程系统感兴趣的人参考和改造。

## Post Structure Tips

Use this order if you want better engagement:

1. Start with the pain point: too much repetitive manual application work.
2. Explain the design: rules, not blind black-box automation.
3. Show the workflow: search, filter, apply, log, sync.
4. State the boundary: Quick Apply only, external ATS goes to review.
5. End with the repo link and invitation to fork or adapt it.
