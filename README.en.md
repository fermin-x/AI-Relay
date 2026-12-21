<div align="center">
  <img src="docs/images/relay.svg" width="76" height="76" alt="">
  <h1>AI-Relay</h1>
  <p><strong>Switch AI assistants. Pick up where you left off.</strong></p>
  <p>Local-first task handoffs for Codex, Cursor, Kiro, TRAE and other AI assistants.</p>
  <p>
    <a href="https://github.com/fermin-x/AI-Relay/archive/refs/heads/main.zip"><strong>Download ZIP</strong></a> ·
    <a href="./projects/writing-demo/PROJECT.md">Sample handoff</a> ·
    <a href="./templates/">Templates</a> ·
    <a href="./README.md">简体中文</a>
  </p>
</div>

You drafted a guide in Codex. Now you want Cursor to check the sources and Kiro or TRAE to finish the last section. **Which draft is current? What did you already verify? Where should the next assistant start?**

AI-Relay keeps those answers in a `PROJECT.md` file for each task. Open the same folder in another tool and let it read the record alongside the actual work. The local dashboard runs in a browser without a build step, server or API key.

[![The Chinese dashboard shows four demo tasks, a writing task with two of four steps complete, the next action and handoff controls.](docs/images/dashboard.png)](docs/images/dashboard.png)

## Try a handoff in two fresh chats

The dashboard, templates and sample files are in Simplified Chinese. You can give instructions in English. Keep the section headings in Chinese so the dashboard can read the records.

1. [Download the ZIP](https://github.com/fermin-x/AI-Relay/archive/refs/heads/main.zip), extract it and open `项目总览.html` in Chrome or Edge. Choose **演示** (Demos) and select **writing-demo**. Its [first draft](projects/writing-demo/drafts/guide-v1.md) has two unfinished sections.
2. Select **连接任务库** (Connect folder) and choose the folder containing `AGENTS.md` and `projects/`. The dashboard remembers this folder and reloads the records from disk when it has permission. If prompted, select **重新连接** (Reconnect). If you see only the built-in preview, select your original folder again.
3. Open the same extracted folder in two file-capable assistants, one at a time. Two independent conversations in one tool also work.

**Assistant A · Finish one section and hand off**

```text
Read AGENTS.md and take over writing-demo. Keep guide-v1.md intact.
In drafts/guide-v2.md, complete only the section about switching tools.
Hand off writing-demo. Record the latest draft path and the remaining
unfinished section in PROJECT.md. Keep the original Chinese headings.
```

Wait for A to finish saving. Select **刷新** (Refresh) and check that the second draft is listed in the task record. Open a fresh conversation without pasting the old chat.

**Assistant B · Resume from the saved record**

```text
Read AGENTS.md and take over writing-demo. Identify the latest draft
and the unfinished section. Check the actual file, finish the section
about verifying a handoff and save drafts/guide-v3.md. Hand off the
task and record any checks still pending. Keep the Chinese headings.
```

**Check the result.** Open `projects/writing-demo/drafts/`. You should have three drafts. The third should retain the switching instructions from A and add the verification steps from B.

## Explore the examples

| Task | What carries forward | Example |
| --- | --- | --- |
| Coding | Scope, coding conventions, checks and untested cases | [Filter a release list](projects/coding-demo/PROJECT.md) |
| Git maintenance | Branches, local changes, risks and operations awaiting approval | [Pre-release review](projects/git-demo/PROJECT.md) |
| Video production | Shot numbers, timecodes, assets and next edits | [30-second storyboard](projects/video-demo/drafts/shots-v1.md) |
| Research | Sources, decisions and versioned deliverables | [AI concept atlas](projects/ai-atlas/PROJECT.md) |
| Writing | Latest draft, citations, open edits and acceptance criteria | [Handoff guide](projects/writing-demo/PROJECT.md) |

## Start your own task

Select **新建任务** (New task), enter a name and choose a [task type](templates/). The page generates a type and timestamp ID such as `coding-20261218143025123`. Click **工作文件位置** to enter a working path, or leave it blank to use the task folder. Click **保存任务** (Save task) or press Ctrl + Enter. If prompted, select the root folder containing `AGENTS.md` and `projects/`.

For coding tasks, select from [13 technology guides and 8 shared rules](standards/README.md). Click **识别技术栈** to pick a local source folder and suggest relevant rules. Review the selection and add your own requirements. The dashboard saves the text in `PROJECT.md` so the next assistant can check each affected module.

You can also give your assistant a prompt in the root folder and specify your own ID.

```text
Read AGENTS.md. Create coding task order-filter for the orders service.
Add a status filter without changing the API. Include an empty-state test.
Record the scope, constraints, acceptance criteria and plan. Leave unknowns
open and wait before editing code. Keep the template headings in Chinese.
```

Use `交接 order-filter` to save a handoff and `接手 order-filter` to resume in a fresh session. If the assistant does not load project rules automatically, ask it to read [AGENTS.md](AGENTS.md) first. Your working files can stay in a separate folder if the assistant has access to both locations.

## What gets saved

Each task lives in `projects/<id>/`. The current record is `PROJECT.md`. Use `SOURCES.md` for references, `DECISIONS.md` for decisions, `drafts/` for work in progress and `deliverables/` for finished files.

- **Chat history** stays with each assistant. If a tool cannot access your folder, use **无文件权限版** (Copy for a tool without file access). Review the text before sharing it.
- **One writer per task.** The connected dashboard checks for changes and backs up the previous task record in `history/` before updating it. Version your actual work separately.
- **Keep your copy private.** Exclude credentials, customer data, drafts and personal task history from public commits.

If a handoff fails, [open an issue](https://github.com/fermin-x/AI-Relay/issues) with your tools, browser, steps and expected outcome. Redact private details first.
