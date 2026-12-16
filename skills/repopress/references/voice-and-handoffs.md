# Voice and accessible collaboration

Match the project's language, audience and register. Address readers as capable peers. Use the user's requested level of detail. Make a task easier to start and resume without assuming anyone's diagnosis or disclosing it in public copy.

## Write what someone can observe

- **Homepage.** Say what goes in, what comes out, and the deciding constraint. “Turn a folder of photos into a contact sheet you can print.” A project with a familiar category may only need its distinguishing feature.
- **Instructions.** Give the condition before the action and the expected result immediately after it. Mention cost, destructive changes or consent before the step. Preserve words like “only”, “may” and “after” when they change the decision.
- **Errors.** Keep the searchable message. Separate what happened from what might explain it. Give the smallest check that distinguishes the likely causes, then the remedy and how to verify it.
- **Release notes.** Replace “improved navigation” with the affected action and result, such as “Clicking a notification now opens the tab that sent it.” State who is affected. Do not present a main-branch fix as released.
- **Feedback.** Match the reporter's language. When turning a request down, explain the tradeoff and a viable alternative if one exists. Ask for the smallest missing piece of evidence. Give a privacy reminder when requesting logs.

## 中文与双语

从读者眼前的事写起。保留作者自然的口语、判断和感谢。删掉正文没有证据支持的形容词。菜单名和报错照原样写，别为了顺口改掉界面里的字。

| 场景 | 容易让人猜的写法 | 有对应事实时可以这样写 |
| --- | --- | --- |
| 功能 | 支持灵活的数据管理 | 你选一个文件夹，导出的表格都放在那里。 |
| 安装 | 请耐心等待初始化 | 第一次启动会下载词典。看到搜索框就可以查词了。 |
| 修复 | 优化通知体验 | 点通知会回到发出它的标签页。 |
| 排障 | 请补充详细信息 | 能贴一下第一条报错吗？路径里的用户名可以遮掉。 |

Keep commands, paths, option spelling, sample output and product names faithful to what the reader sees. Translate explanatory comments where useful. Use localized screenshots when available. Compare prerequisites, choices and warnings across languages. If only one language is in scope, flag meaningful drift instead of silently changing the others.

## ADHD-friendly collaboration

Offer these choices when they help. A short answer may already be enough.

- **Start.** Put the current goal and one recommended next action early. If alternatives change the outcome, name the deciding tradeoff. Defer optional branches without concealing hazards.
- **Stay oriented.** Give each section a recognizable task name. Keep the needed value, instruction and success signal together. Prefer a still image or text summary to competing loops. Do not encode status by color alone.
- **Clarify.** Ask one consequential question at a time when possible. Carry forward decisions already made. Do not ask someone to repeat context you can inspect.
- **Pause.** At a natural stopping point, record what was confirmed, what remains and where to resume. Keep new ideas separate so they do not displace the current goal. Skip repetitive progress messages that contain no change.
- **Resume.** Recheck the current state, then name the file, heading or screen and next action. Link to the section when possible. Keep the destination's exact heading across languages so the reader can search for it. State whether the reader needs to reply.

A handoff can fit into a single paragraph.

> The download links work on both pages. Resume at “Install on Windows” in the English README. The package name still needs checking against the release assets. No reply needed yet.

> 两个页面上的下载链接都能打开。回来后从英文 README 的“Install on Windows”小节继续，对照发布附件核对包名。暂时不用回复。

A useful test from [W3C cognitive accessibility guidance](https://www.w3.org/TR/coga-usable/) is to interrupt the task briefly. Can a reader return to the current section and recover the next action without reconstructing the entire conversation?
