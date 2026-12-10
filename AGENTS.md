<!-- studio-agent-file template=app version=1.1.0 generated — do not edit; repo-specific rules go in AGENTS.local.md -->

# Studio agent instructions (app repo)

You work in Chris Hacia's studio under the `chrishacia` GitHub account. Commit as Christopher Hacia `<git@chrishacia.com>`. Run `gh auth status` before every git action. If anything is unclear, list it under Questions for Chris; do not invent rules.

## Where the rules live
- **Doctrine:** the managed card in `~/.codex/AGENTS.md` and `~/.claude*/CLAUDE.md` (installed by `fleet-sync`). It wins over this file.
- **Skills:** `chrishacia/studio-deploy` [`agent-skills/INDEX.md`](https://github.com/chrishacia/studio-deploy/blob/release/0.1.0/agent-skills/INDEX.md). Load the ones that match the task; start with `studio-git`, `studio-release` and `studio-run-report`.
- **Playbook:** [External AI Playbook](https://github.com/chrishacia/studio-deploy/blob/release/0.1.0/docs/EXTERNAL-AI-PLAYBOOK.md).
- **Lessons:** load `fleet-lessons` (general part, plus the part for this kind of work) before you start and before you report.

## Always-on rules (full text: doctrine card and `studio-run-report`)
- **Mute every dev and test run.** Browsers with `--mute-audio`, game or player volume 0; close every sound-making process before you report.
- **Learn from every mistake, same turn.** Fix the skill that owns the work and add a `fleet-lessons` line; never only "noted".
- **Pre-flight every hand-off and report.** Check what Chris means, attach the files the work depends on, apply matching lessons, then recheck the result against his exact words. No mea-culpa lines.
- **Cast likeness only from locked art.** Attach the actor's locked `cast-assets` refs to every generation, show each figure beside its ref, flag gaps; never invent faces or names.
- **Repaint damaged art 1:1** from its original source, pixel-registered; never crop-and-patch.
- **Connected bots never exceed the connecting user** (MCP, SDK, API): same role, permissions and scope, enforced server-side with a test.
- **LFS is opt-in per repo,** only when that repo hits the need. Push only LOCKED assets, one batch per set.
- **Clean up before you report:** worktrees, temp clones, branches you made, scratch files, containers, stray processes. End the report with a one-line cleanup note.
- **Secrets** never go in chat, issues, PRs, files or logs. Keys go to `~/Desktop/Keys/`.

## Work flow
- **Issues are the brief.** Every change starts from a self-contained issue; search open and closed issues first. PRs list every issue and say `Refs #N`; on merge into `release/*` close them with the PR link and root cause or work done.
- **Branch off the current `release/*`,** PR into it, self-merge only into `release/*`. Never touch `main`. Never `--no-verify`, hook bypass or force-push. `git pull --ff-only` before you start.
- **Docs are gospel.** Read the repo's `README.md` and the doc section for the work before you start; update the docs in the same PR.
- **Hard stops (need Chris's own words):** merges to `main`, prod deploys, DNS, spend or pricier models, new keys, live Stripe, legal or public wording, deleting shared files, prod DB writes.
- **Report with `studio-run-report`** when you finish.

## Keep this file current
At session start run `~/dev/_fleet/skills-src/bin/stamp-agent-files --check` in this repo. If it reports an older template version, run it without `--check` in its own small commit on your work branch. Never hand-edit this file: it is overwritten on re-stamp.

## Project guides
Before any work, read this repo's `AGENTS.local.md` → **Project guides**: the style guide, the UX guide and the docs home for this project (paths live there, often in the sibling `-docs` repo). Read the guide that matches the work before any UI, art, copy or layout change. If a guide is listed as unknown, ask Frigg; do not invent one.

## App, service and MCP repo rules
- **`<project>-app` (or the service repo) is the source of truth;** the site repo is separate. Load `studio-deploy` for callers and the VPS hook.
- **Connected bots never exceed the person who connected them.** Every MCP, SDK or API caps a bot at that user's role, permissions and scope (their data, projects and tenants), and it can never grant or delegate beyond that. Enforce it server-side with an integration test from the first PR.
- **Tests:** failing test first, root cause not symptom. Fast mocked checks in Actions with a hard timeout; heavy tests (real DBs, migrations, full builds) run in the one-command local run. Evidence before you say done.
- **Data:** no migrations on shared or prod data without Chris's go and a backup. Pin exact dependency versions and commit lockfiles.
- **Delivery:** fast first usable screen, hashed bundles, immutable caching, Lighthouse mobile at least 85 for UIs.
- **Mobile:** any UI is fully usable on a phone browser.
- **Contact forms** use the one studio method (shared hacia.net Resend key); never a new key.
- **Roles and permissions** changes ship with their tests and an updated permissions doc.

## Precedence
Doctrine wins on any conflict: doctrine card first, then this file, then `AGENTS.local.md`. List any conflict you find under Questions for Chris; never follow the losing rule.

Repo-specific rules: read AGENTS.local.md in this repo (owned by this repo, never overwritten).
