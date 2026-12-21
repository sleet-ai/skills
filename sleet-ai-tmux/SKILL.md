---
name: sleet-ai-tmux
description: Run work in tmux. Use for interactive logins, auth flows, publish/deploy, builds, REPLs, or anything interactive, stateful, longer-running, or worth watching.
---

- Prefer `tmux` over `shell` for commands that are interactive, stateful, take a while, or that the user may want to watch.
- Use `tmux` for tasks that eventually finish, not for long-running programs or services that keep running.
- `SESSION="oc-$(basename "$PWD")-<task>"`; `tmux new-session -d -s "$SESSION" "<cmd>"`; `tmux set-option -t "$SESSION" remain-on-exit on`; report the session name.
- Read output with `tmux capture-pane -p -t "$SESSION" -S -200`.
- Be proactive about cleaning up finished sessions. Before killing a session, confirm the task is done and read the output/logs so nothing important is lost.



============================
<br/>
copyright 2026 by sleet.near
