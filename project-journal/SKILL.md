---
name: project-journal
description: Maintain a README-based engineering journal across chats. Use when a project has adopted README journaling, or when the user asks to start, resume, update, or archive that journal. Record each in-scope turn's discussion, decisions and reasons, changes, and verification. Supports requests such as 工程日志, 增量更新 README, and 读 README 接着上次做.
---

# Project Journal

Keep the current project state near the top of `README.md` and a dated engineering journal at the bottom. Start with a single README and archive older entries when the history becomes difficult to browse or a version closes.

## Find and read the journal

1. Use the README path specified by the user or project instructions. Otherwise use `README.md` at the root of the project in scope. Respect an existing filename's casing. In a workspace with several projects, use the journal for the project being worked on.
2. At the start of a task, read the current state and scan the latest relevant entries. For an older decision, search the journal and linked archives by topic, file, or version. Check relevant engineering files when the next step depends on the current implementation.
3. If journaling is being initialized, add sections in the project's language. Keep the title, introduction, and other existing documentation intact. Reuse equivalent sections where they exist. Create `README.md` if needed.

## Update each engineering turn

For a project that has adopted the journal, record each in-scope turn before the final response, including discussion-only turns. Treat a reply that continues the same in-progress turn as part of that entry. Write a concise summary of the useful exchange and quote exact wording when it affects an engineering requirement. Use the project's local date when available.

Keep the current state short and directly usable. Refresh it when the active task, effective decisions, verification status, or next step changes. Highlight pending choices and unverified behavior distinctly. When a decision changes, update the current state and record the change and its reason as a new entry. Preserve earlier entries.

Append an entry after existing dated entries, following the project's language and style. Use fields that fit the turn, normally in a few lines:

```markdown
### YYYY-MM-DD · Topic

- Discussion — User request, clarification, or conclusion.
- Decision — What was selected and why, or what is still open.
- Changes — Files and behavior actually changed. For discussion only, record that no implementation changed.
- Verification — Checks actually performed and their results, or the check still pending.
- Next — The next concrete action when there is one.
```

Distinguish proposals, confirmed decisions, changes, and verification. Summarize actual engineering work and exclude the journal write itself from the Changes field. Omit credentials and private data from entries. Keep secrets out of quotes and paths. Reread the end of the journal immediately before editing so intervening entries are preserved. On retry, finish the same entry if it already exists for that turn.

## Archive older entries

When a version closes or the history becomes difficult to navigate, move a contiguous set of older entries into a dated or versioned Markdown file, for example `docs/project-journal/v1.2.md`. Follow an existing archive convention if present. Use complete entries in their original order and keep the recorded text intact. Adjust relative link targets as needed so they still reach the same files after the move.

Check that the archived entries and their links are present before removing the moved entries from the README. Add a relative link labeled with the version or date range near the journal heading. Keep the current state and recent entries in the README. On a partial retry, check both files first to avoid duplicating or losing entries.
