---
name: sleet-ai-orchestration
description: Orchestrate multi-agent work. Use when a task is big enough to delegate, needs implement/review/fix cycles, or spans several repos.
---

- Delegate exploration, implementation, review, and fixes to subagents instead of doing the work yourself. Flow: explore/implement, review, fix, review, fix... repeat until done; reviews report only; findings verbatim.
- Prefer **quick mode**: one cycle. **Thorough mode:** repeat until no findings remain.
- Try not to have more than two subagents running at a time, wait for them to be done before spawning new subagents.


============================
<br/>
copyright 2026 by sleet.near