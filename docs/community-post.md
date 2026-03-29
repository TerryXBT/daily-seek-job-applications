# Community Post Drafts

## Positioning Reminder

Lead with this idea:

- this helps early-career job seekers save time on repetitive application work
- this is SEEK-first today
- this is a transparent workflow template, not a blind black-box bot

## Xiaohongshu / Chinese Community Version

我把自己在 SEEK 上投简历的流程，整理成了一个可以复用的 AI 工作流模板。

它更适合这样理解：

不是“自动海投脚本”，而是一个帮助应届生和早期求职者减少重复劳动的工具。

它现在主要做的事情包括：

- 自动搜索 SEEK 上的目标岗位
- 按规则过滤职位
- 自动选择对应简历
- 自动写入 cover letter
- 回答常见 employer questions
- 本地记录投递日志
- 同步结果到 Notion

核心逻辑很简单：

符合规则的就投。
工作量太大、风险太高或不确定的，就进 Review First。

我现在把它开源出来，定位也比较克制：

- 目前先只讲 SEEK
- 外部 ATS 不强行自动化
- 重点是把流程做成透明、可修改、可复用的模板

如果你也在研究求职自动化、AI Agent 或个人工作流，这个项目应该能给你一些参考。

## X / Short English Version

I turned my SEEK job application workflow into a reusable AI skill.

It is built for tools like Claude Code, OpenAI-based agents, and similar browser workflows, and it is aimed at reducing repetitive application work for early-career job seekers.

The system handles the repetitive parts of job applications with explicit rules:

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

## LinkedIn Version

I open sourced a SEEK-first AI workflow template for job applications.

The goal is not to build a black-box mass-application bot. The goal is to reduce repetitive application work for early-career job seekers in a way that is structured, inspectable, and easy to adapt.

The workflow covers:

- role search
- rule-based filtering
- resume routing
- cover letter insertion
- standard employer-question handling
- local logging
- optional Notion sync

The current public version is intentionally narrow and practical:

- SEEK first
- Quick Apply focused
- external ATS routed to review instead of forced automation

I think this is the more useful framing for AI agents in career workflows: not replacing judgment, but taking repetitive execution work off the critical path.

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
