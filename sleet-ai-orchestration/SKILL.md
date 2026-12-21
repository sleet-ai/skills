---
name: sleet-ai-orchestration
description: Orchestrate multi-agent work. Use when a task is big enough to delegate, needs implement/review/fix cycles, or spans several repos.
---

- Delegate implementation, review, and fixes to subagents instead of doing the work yourself. Flow: implement, review, fix, review, fix... repeat until done; reviews report only; findings verbatim. **Quick mode:** one cycle. **Thorough mode:** repeat until no findings remain.
- Prefer new implementer/reviewer sessions over continuing old ones; no shared-file parallel edits; give a brief task plus changed paths and findings; subagents should report results and findings instead of asking questions.
- Per repo: pull first; commit + push at end if possible; check `git status`; only task files; report what remains.
- Try no to have more than two subagents running at a time, wait for them to be done before spawning new subagents.


============================
<br/>
copyright 2026 by sleet.near