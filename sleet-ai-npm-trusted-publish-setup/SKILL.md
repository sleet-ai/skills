---
name: sleet-ai-npm-trusted-publish-setup
description: Configure, inspect, or revoke npm OIDC Trusted Publishing for CI/CD (GitLab CI/CD, GitHub Actions, CircleCI) via the `npm trust` CLI (with browser 2FA approval) or by giving the user exact browser setup details. Use when setting up trusted publishing for an npm package, checking or replacing existing trusted publisher configs, or bulk-configuring packages in a suite.
---

## Prerequisites

- The package must **already exist on npm** (`npm view <pkg> version`). If it has not been published yet, publish the initial version first using `sleet-ai-npm-manual-login-and-publish`.
- Requires `npm >= 11.15.0` (`npm --version`; or use `bunx npm@latest`) and an npm account with 2FA enabled (logged in via web auth, not a 2FA-bypass token).
- Inspect each repo's `package.json` (`name`, `repository.url`) and CI file (`.gitlab-ci.yml` or `.github/workflows/<file>.yml`) first to collect the exact values: package name, provider, project/repo path, CI filename (basename only, never a path), and optional environment name.

## CLI flow (preferred — single or bulk)

- Every `npm trust` command (including `list` and `revoke`) triggers interactive browser 2FA (`https://www.npmjs.com/auth/cli/...`), so run them in `tmux` (see `sleet-ai-tmux`), never in a plain shell. Do not pipe stdout or wrap commands in `$(...)` when 2FA may be prompted — npm requires both `stdin` and `stdout` to be a TTY (`isTTY`) or it immediately fails with `EOTP`.
- Validate flags locally without 2FA first using `--dry-run`:
  - GitLab: `npm trust gitlab <pkg> --project <group/project> --file .gitlab-ci.yml [--env <env>] --allow-publish --dry-run -y`
  - GitHub: `npm trust github <pkg> --repo <owner/repo> --file <workflow.yml> [--env <env>] --allow-publish --dry-run -y`
  - CircleCI: `npm trust circleci <pkg> --org-id <uuid> --project-id <uuid> --pipeline-definition-id <uuid> --vcs-origin <provider/owner/repo> --allow-publish --dry-run -y`
- Drop `--dry-run` and run in `tmux`. Capture the `https://www.npmjs.com/auth/cli/...` URL from the tmux pane, hand it to the user, and wait for their browser approval. Never ask the user to paste a token into chat.
- **Bulk setup:** Loop over all packages in a single tmux script with `-y` and `sleep 2` between calls (to avoid rate limits). Tell the user to check **"Skip 2FA for 5 minutes"** on the first npm browser approval page so all remaining `npm trust` commands finish automatically without extra approvals.
- **Inspect / replace:** npm allows only **one** trusted publisher config per package. Check existing configs with `npm trust list <pkg> --json`. To replace an existing or expired config, revoke it first (`npm trust revoke <pkg> --id=<trust-id>`), then create the new one.

## Browser setup (fallback & token lockdown)

When the user prefers the browser, CLI auth is unavailable, or token publishing needs to be locked down, give them the exact link and copy-pasteable fields:

- **Settings URL:** `https://www.npmjs.com/package/<pkg>/access` (Package Settings -> Trusted Publisher)
- **GitLab CI/CD fields:** Provider `GitLab CI/CD`, Namespace (`<group>` or `<group/subgroup>`), Project name (`<repo>`), Top-level CI file (`.gitlab-ci.yml`), Environment (if used), Allowed actions (`npm publish`).
- **GitHub Actions fields:** Provider `GitHub Actions`, Organization or user (`<owner>`), Repository (`<repo>`), Workflow filename (`<workflow.yml>`), Environment (if used), Allowed actions (`npm publish`).
- **Lock down tokens (optional, browser-only):** Under Package Settings -> Publishing access, select **"Require two-factor authentication and disallow tokens"** once OIDC publishing is confirmed working.

## Validate immediately (autonomous publish)

- **48-hour expiration:** A newly created trusted publisher config expires **48 hours (2 days)** after creation if it has not completed a first successful CI publish. If it expires, revoke and recreate it.
- **Publish autonomously once configured:** Do not stop after creating a new trusted publisher config. Immediately trigger a fresh CI release publish yourself (without waiting to be asked) so the config completes its first OIDC publish within the 48-hour window and becomes permanently validated:
  - **GitLab CI (`glab`):** If the release job pushes version bumps/tags with `CI_JOB_TOKEN`, ensure `ci_push_repository_for_job_token_allowed` is `true` on the project (`glab api -X PUT projects/<encoded-path> -F ci_push_repository_for_job_token_allowed=true`). Trigger a pipeline on the default branch (`glab api -X POST projects/<encoded-path>/pipeline -f ref=main`), play any manual `release` job (`glab api -X POST projects/<encoded-path>/jobs/<job-id>/play`), and wait until it succeeds.
  - **GitHub Actions (`gh`):** Trigger the release workflow (`gh workflow run <workflow.yml> --repo <owner/repo>`) and wait for the run to succeed.
  - Confirm the new version appears on npm (`npm view <pkg> version` or `https://registry.npmjs.org/<encoded-pkg>/<version>`). If you lack permission to trigger CI, say so plainly and link the user directly to the pipeline page.

## CI requirements

- The CI job needs `npm >= 11.5.1` (with no `NPM_TOKEN` / `NODE_AUTH_TOKEN` set), plus OIDC tokens:
  - GitLab: `id_tokens: { NPM_ID_TOKEN: { aud: "npm:registry.npmjs.org" }, SIGSTORE_ID_TOKEN: { aud: sigstore } }` (must run on gitlab.com shared runners).
  - GitHub: `permissions: { id-token: write }`.

============================
<br/>
copyright 2026 by sleet.near
