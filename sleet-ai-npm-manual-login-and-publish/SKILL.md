---
name: sleet-ai-npm-manual-login-and-publish
description: Log in to npm and publish a package by hand, with the user approving each step in their browser. Use when a package has to be published outside the release pipeline, when the npm token is missing or expired, or when the user asks to publish manually.
---

- Both commands wait on the user, so run them in tmux (see `sleet-ai-tmux`), never in a plain shell.
- The login is `bunx npm login --auth-type=web --scope <scope>`; the publish is `bun publish`. Run both from the package repo root, so the publish packs the right thing.
- Each command prints its own url, and each one has to be approved by the user in their browser: the login url first, then the publish url. Give them the url, wait for them, and never ask them to paste a token into the chat.
- npm polls the registry over HTTPS for the token, so the browser can be on any machine: there is no local callback to forward.
- Chain the two so the publish command starts by itself the moment the login is approved: start the login, then start a second tmux session that waits for the login process to exit and then runs `bun publish`. Starting is not finishing — the publish prints its own url and waits too, so hand the user that second url and wait for that approval as well.
- When the publish really finishes, tell the user it worked and give them the details: the package name and version, the file count, the packed size, the tag, the access, and the link to the package page on npm.
- A new package can take a few minutes to show up, so a 404 from `npm view` right after a successful publish is expected, not a failure.

============================
<br/>
copyright 2026 by sleet.near
