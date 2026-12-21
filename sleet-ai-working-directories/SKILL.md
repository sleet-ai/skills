---
name: sleet-ai-working-directories
description: Choose or find the right working directory. Use when cloning repos, checking existing checkouts, or choosing where project work lives.
---

- `SLEET_AI_WORKING_DIRECTORY` is primary; clone relevant repos when needed; it should contain repositories only.
- Other `DEV_AI_*` dirs hold specialized projects; when user mentions a repo, check both for existing clones; don't clone duplicates; pull out-of-date clones freely.
- Sleet-js/sleet-rs repos sharing a name get `-ts`/`-rs` suffixes; check whether already cloned under either name.


============================
<br/>
copyright 2026 by sleet.near