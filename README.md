# Project Journal · 工程日志

一个面向 Codex 的工程日志技能。用项目自己的 `README.md` 保留当前状态和逐轮记录，换个聊天也能接续工作，回头还能查到设计决定的原因。

## 工作方式

1. 开始任务时，先读 README 顶部的当前状态和近期相关条目。追查旧决定时，按主题、文件或版本搜索历史。
2. 每轮工程沟通结束前，在 README 底部追加一条简短记录。按需写下沟通结论、选择及理由、实际改动、验证情况和下一步。单纯讨论也可以记录。
3. 状态变化时更新顶部摘要。版本结束或旧记录变长时，把成段的历史移到按版本或日期命名的 Markdown，并在 README 留链接。

## 在 Codex 使用

把仓库中的 [`project-journal/`](project-journal/) 目录复制到目标工程的 `.agents/skills/`，使 `SKILL.md` 位于 `.agents/skills/project-journal/SKILL.md`。然后在目标工程中输入：

> $project-journal 为这个工程建立 README 日志，从本轮开始记录。

以后也可以输入：

> $project-journal 先读项目 README，接着上次做。

如果希望工程内的后续聊天沿用这个流程，可在目标工程的 `AGENTS.md` 写入下面这条规则：

> 本工程使用 `project-journal`。开始任务先读项目 README 的当前状态和近期相关记录，每轮工程沟通结束前追加一次日志，包括只讨论的轮次。

## English

Start each project task by reading the current state and recent relevant entries in its README. Append a short entry for each engineering turn, including discussion-only turns. Keep decisions, reasons, changes, and verification easy to find. Archive older entries by version or date range when the log grows.

Copy the [`project-journal/`](project-journal/) directory into your project's `.agents/skills/` and ask Codex to initialize or resume the journal using `$project-journal`.
