# AI Improvement Inbox: An Engine That Proposes, Humans Approve

> Continuous improvement across 30+ repositories without letting AI change code on its own: an engine reads each project and writes proposals into a single inbox per repository; nothing becomes code until a human approves it, and every decision stays on record.
> **Source code is private.** This repository documents the process; a walkthrough with sanitized demo data is available on request.

![Claude Code](https://img.shields.io/badge/Claude_Code-skills_%26_commands-D97757)
![Markdown](https://img.shields.io/badge/Markdown-single_inbox-000000?logo=markdown&logoColor=white)
![launchd](https://img.shields.io/badge/launchd-scheduled_runs-000000?logo=apple&logoColor=white)

**Stack:** a Claude Code skill (the engine), one Markdown inbox per repository (`docs/melhorias/caixa.md`), a decision command, scheduled runs, and the security-scan and QA skills feeding the same inbox.

**Status:** in use since September 2026 in my own products and client projects.

## The problem

Agents notice things while they work: a missing test, a slow query, a dependency with a known issue, a rule that keeps being broken. Left alone, those notes die in chat history. Let the agent act on them, and you get unreviewed changes outside the task's scope. I wanted the ideas captured, and the decisions kept with a human.

## How it works

- **One inbox per repository.** Every idea, from any session, goes to the same file with a status header: proposed, approved, done, rejected or postponed.
- **The engine proposes, it never executes.** A scheduled or on-demand run reads the project against its rules (architecture, security, tests, performance) and writes proposals with the reason and the expected effect.
- **Humans decide.** A decision command walks through open proposals; each one is approved, rejected or postponed by the owner. Approved items become normal tasks with scope, review and the deployment log.
- **Other tools feed the same inbox.** Confirmed findings from security scans and out-of-scope findings from QA become proposals instead of silent fixes.
- **Lessons move up.** A lesson that applies to every project is proposed to the shared kit, so the next project starts with it.

## Technical decisions and trade-offs

**A file, not a ticket system.** The inbox lives next to the code, is versioned with it, and any agent can read and append to it without credentials.
*Trade-off:* no dashboards or assignment; reporting is done by reading the status headers.

**Rejections are kept.** A rejected proposal stays in the inbox with its reason, so the engine does not suggest the same thing again next week.
*Trade-off:* the files grow, and old items need occasional pruning.

## Results

Counts from the status headers on December 3, 2026 (the numbers keep moving, so they are rounded down):

- **30+ repositories** with an inbox.
- **700+ proposals** in total, **170+ done**, **110+ rejected** with a reason, the rest approved, postponed or waiting.
- Example from my Instagram publishing automation: the engine proposed restricting the format of the post ID in the queue, covering the real publishing path with a test, and adding tests to the comment watcher, which had none; all three were approved and done. Proposals to parallelize a wait loop and to reuse an FTP connection were rejected.

## Limits, stated honestly

- Many proposals are still waiting for a decision; the bottleneck is the human, by design.
- The quality of proposals depends on the rules each project declares; projects without rules get generic suggestions.
- Some counts include backup copies of a few repositories, which is why the figures above are rounded down.

## My role

I designed the engine and the inbox format, wrote the skill and the decision command, and decide on the proposals.

---
Built by **Victor Sestrem** · [LinkedIn](https://www.linkedin.com/in/victor-sestrem/) · victor-sestrem@hotmail.com
