---
name: sleet-ai-orchestration
description: Orchestrate multi-agent work. Use when a task is big enough to delegate, needs implement/review/fix cycles, or spans several repos.
---

- Do nothing yourself; dispatch `general` for implement/review/fix; `explore` only searches.
- Flow: implement, review, fix, review, fix... repeat until done; reviews report only; findings verbatim. **Quick mode:** one cycle. **Thorough mode:** repeat until no findings remain.
- Prefer new implementer/reviewer sessions over continuing old ones; no shared-file parallel edits; brief task + changed paths + findings; subagents report, don't ask.
- Per repo: pull first; commit + push at end if possible; check `git status`; only task files; report what remains.
- Try no to have more than two subagents running at a time, wait for them to be done before spawning new subagents.


============================
<br/>
copyright 2026 by sleet.near