---
name: deps-merge
description: Merge a batch of Dependabot and Renovate PRs safely, cheapest and safest first. Use when the user asks to merge, triage or batch-process dependency, Dependabot or Renovate PRs.
metadata:
  harness: [claude, codex, opencode]
---

# Dependency Merge

Merge open Dependabot and Renovate PRs safely: what is fast and likely green
first, what is slow or risky last. Never edit, rebase, push, or force-push a
bot branch yourself — always let the updater re-resolve lockfiles cleanly. Keep
it simple: follow the workflow below rather than building extra tooling around
it.

If the repo has its own dependency docs (such as `AGENTS.md`,
`docs/dependabot-prs.md`, or workflow comments), its rules, failure tables, and
timings override the defaults here.

## Discover and order the PRs

List open PRs with their author, branch, and changed files:

```bash
gh pr list --state open --limit 50 \
    --json number,title,author,headRefName,files
```

Classify dependency PRs without hardcoding one project's bot name:

- **Dependabot:** author `app/dependabot` (or branch `dependabot/...`).
- **Renovate:** branch `renovate/...` or a Renovate bot/GitHub App author
  (confirm from the PR body or repo workflows).
- If the user named one updater (for example "merge Renovate PRs"), filter to
  that updater; otherwise process both.

Sort PRs without hardcoding the repo's layout:

1. If workflows gate jobs by changed files (`paths:` filters or a selection
   script), map each PR's changed files to the jobs it triggers, estimate
   duration from recent runs (`gh run list`), and sort cheapest first.
2. Otherwise every PR costs the same CI: order by risk, dev-tooling and CI or
   workflow bumps first, application/runtime dependency bumps last.
3. When uncertain, fall back to the risk ladder in 2, and say so in the report
   rather than presenting a guess as a measurement.

When both updaters have open PRs, finish one updater's batch before refreshing
the other so you do not trigger unnecessary rebases mid-run.

## Wait limits

Before waiting, set a deadline the wait mechanism can enforce. Use the repo's
documented timings; otherwise allow 10 minutes for a rebase or Renovate refresh
run, 15 minutes for PR CI, and 30 minutes for a post-merge deploy. If no
supported mechanism can enforce a deadline, report what is pending instead of
starting an open-ended watch.

Use a bounded event wait, not a polling loop. Don't reset the deadline on watch
events or across turns. At expiry, check the state once; if still pending, take
only the retry specified below or report the timeout and hold the PR. If a
deploy is still pending at expiry, stop the batch and report the merge as done
but the deploy as unverified.

## Merge readiness and post-merge checks

Before merging any PR:

1. Read its current head SHA, mergeability
   (`gh pr view <n> --json mergeable,mergeStateStatus`), required checks, and
   base comparison
   (`gh api repos/<owner>/<repo>/compare/<base>...<head-sha>`).
2. Require `MERGEABLE` / `CLEAN` and passing checks on that exact head SHA.
   Never reuse a green run from before a head change.
3. Merge with
   `gh pr merge <n> --squash --delete-branch --match-head-commit <head-sha>`.
   On a 5xx, check `gh pr view <n> --json state` first — it usually applied —
   then retry once after ~60s if still ready.
4. If push-to-base workflows include deploy jobs, watch the merge commit's own
   run on the base branch (`gh run list --branch <base> --commit <merge-sha>`)
   under the deploy deadline. PR checks say nothing about deployability.

## Dependabot cycle (strictly one PR at a time)

Each `@dependabot rebase` comment can trigger a full CI run, so never act on
two Dependabot PRs in the same turn.

1. If `behind_by == 0`, `MERGEABLE` / `CLEAN`, and all required checks pass on
   the current head SHA, skip the rebase and merge. If current but checks are
   pending or `UNSTABLE`, wait under the CI deadline. Route failures through
   **Reading failures**.
2. If behind its base, `DIRTY`, or needing a rebase under **Reading failures**,
   record its head SHA and check run IDs, then comment `@dependabot rebase` on
   this PR only.
3. Wait for the rebase under its deadline. A reaction, reply, or head movement
   after the comment counts as acknowledgment. If Dependabot says the PR is
   already up to date and the head is unchanged, recheck step 1 and merge if
   ready, wait for pending checks, or report the blocker. If the branch moved
   but the PR head didn't, nudge GitHub with
   `gh api -X PATCH repos/<owner>/<repo>/pulls/<n> -f 'base=<base>'` and allow
   one more rebase window for fresh CI; if it doesn't start, hold and report.
4. If ignored (no reaction, reply, or head change by the deadline), re-comment
   once with a new rebase deadline. Never spam: queued rebases force-push
   mid-run and restart CI. If it still won't stick, post from a browser already
   signed in to GitHub (never enter credentials), or ask the user to comment
   and move on to the next PR.
5. After the head changes, wait under a fresh CI deadline for new check run IDs
   on the rebased SHA, then merge.

## Renovate cycle

Check `.github/workflows/` and repo docs to see whether Renovate runs as a
workflow-dispatched job or as a hosted app.

1. **Merge disjoint green PRs first:** If a Renovate PR is `MERGEABLE` /
   `CLEAN` with passing checks on its current head SHA, you can merge it when
   `behind_by == 0` — or when `behind_by > 0` and no commit merged since its
   base touched overlapping manifests or lockfiles (for example, an unrelated
   CI/docs change or a constraint-only bump that left lockfiles untouched).
   **Never** merge two PRs that both modify the same lockfile without a fresh
   Renovate rebase in between: even a conflict-free text merge can leave a
   lockfile inconsistent.
2. **Refresh remaining PRs and pull the next batch:**
    - **Workflow-dispatched Renovate:** After merging the ready PRs in the
      current wave, dispatch the Renovate workflow **once** on the default
      branch in live mode (using only its documented live flag; do not run
      lockfile-maintenance mode unless asked or after direct updates finish).
      Do not comment `@dependabot rebase` or expect a PR checkbox alone to run
      it. Watch the workflow run under the refresh deadline; if it fails,
      inspect its log (such as a solver conflict or auth error) and report the
      blocker instead of retrying in a loop. One live run rebases behind-base
      Renovate PRs and opens new PRs up to the repo's concurrency limit.
    - **Hosted Renovate:** Wait for its automatic rebase after a merge, or
      check its rebase checkbox in the PR body if needed, under the refresh
      deadline.
3. Wait under a fresh CI deadline for new check run IDs on each updated head
   SHA, verify merge readiness again, and repeat until no mergeable direct PRs
   remain (or stop if the user asked for only the current batch).
4. If the repo uses a separate lockfile-maintenance pass after direct updates,
   report when direct updates are clear and ask before running it unless the
   user requested the full sweep.

## Reading failures

- Lockfile-looking failures (out of sync, lockfile conflicts, audit failures on
  a stale lock) → refresh via the updater (`@dependabot rebase` for Dependabot;
  live Renovate refresh for Renovate).
- Failures caused by the bump (compile, analyze, tests) → fix the code in a
  separate PR if the fix is small (never push to the bot branch), otherwise
  hold the PR and report.
- Failures unrelated to the diff (auth, timing, infra) → rerun failed jobs once
  (`gh run rerun <id> --failed`); if they persist, hold and report.
- An audit failure that survives a fresh refresh may be an upstream pin with no
  fixed release available: hold and report; do not fight it.
- A required SDK, runtime, or repository variable that is too old is a human
  decision: never edit workflow files or repository variables. Hold the PR and
  report what is needed.

## Local cleanup

After the batch, if any PR merged, run `git fetch --all --prune` in the
repository's local checkout to remove stale remote-tracking refs for branches
deleted on GitHub. Don't pull, switch branches, or delete local branches as
part of this cleanup. Report any fetch failure or if there was no local
checkout to prune.

## Report

At the end, report: merged PRs, held PRs with reasons, whether more queued
updates remain behind a concurrency limit, local cleanup, follow-ups (such as a
lockfile-maintenance pass), and anything that needs a human decision. For a
timeout, report the pending stage and how long you waited.
