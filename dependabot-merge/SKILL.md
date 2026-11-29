---
name: dependabot-merge
description: Merge a batch of Dependabot PRs safely, one at a time, cheapest and safest first. Use when the user asks to merge, triage or batch-process Dependabot PRs.
metadata:
  harness: [claude, codex, opencode]
---

# Dependabot Merge

Merge all open Dependabot PRs, strictly one at a time. Each
`@dependabot rebase` comment can trigger a full CI run, so never act on two PRs
in the same turn. Merge what is fast and likely green first, and what is
slow or risky last: each merge can put the remaining PRs behind their
base, so bank the safe ones before hitting the one most likely to break.
Keep it simple: follow the loop below rather than building
tooling around it.

If the repo has its own Dependabot doc (often `docs/dependabot-prs.md`),
its failure tables and timings override the defaults here.

## Order the PRs

List the open PRs with their changed files:

```bash
gh pr list --state open --author app/dependabot --limit 50 \
    --json number,title,files
```

Sort them without hardcoding the repo's layout:

1. If the check workflows have no `paths:` filters, every PR costs the
   same CI: order by risk, not speed. Dev-tooling and `github_actions`
   bumps first, application dependency bumps last.
2. If they do have `paths:` filters, map each PR's changed files to the
   jobs they trigger, estimate those jobs' duration from recent runs
   (`gh run list`), and sort cheapest first.
3. When uncertain, fall back to the risk ladder in 1, and say so in the
   report rather than presenting a guess as a measurement.

## Wait limits

Before waiting, set a deadline the wait mechanism can enforce. Use the
repo's documented timings; otherwise allow 10 minutes for a rebase,
15 minutes for PR CI, and 30 minutes for a post-merge deploy. If no
supported mechanism can enforce a deadline, report what's pending
instead of starting an open-ended watch.

Use a bounded event wait, not a polling loop. Don't reset the deadline
on watch events or across turns. At expiry, check the state once; if
still pending, take only the retry specified below or report the timeout
and hold the PR. If a deploy is still pending at expiry, stop the batch
and report the merge as done but the deploy as unverified.

## Each cycle

1. Check the current head SHA, required checks, and mergeability. Compare
   the head to its base with
   `gh api repos/<owner>/<repo>/compare/<base>...<head-sha>` and check
   `gh pr view <n> --json mergeable,mergeStateStatus`. If `behind_by == 0`,
   the PR is `MERGEABLE` / `CLEAN`, and all required checks pass on that
   SHA, skip the rebase and merge (step 6). If the PR is current but
   checks are pending or `UNSTABLE`, wait under the CI deadline. Route
   failures through **Reading failures**.
2. If the PR is behind its base, `DIRTY`, or needs a rebase under
   **Reading failures**, record its head and check run IDs, then comment
   `@dependabot rebase` on this PR only. Never rebase, push or force-push
   a Dependabot branch yourself: the comment makes Dependabot
   re-resolve lockfiles instead of git-merging them.
3. Wait for the rebase to land under its own deadline. A reaction,
   reply, or branch movement after the comment counts as acknowledgment.
   If Dependabot says the PR is already up to date and the head is
   unchanged, don't wait for replacement checks or re-comment:
   recheck step 1 and merge if ready, otherwise wait for pending checks or
   report the blocker. If the branch moved but the PR head didn't, nudge
   GitHub with `gh api -X PATCH repos/<owner>/<repo>/pulls/<n> -f 'base=<base>'`.
   Allow one more rebase-length window after the nudge for fresh CI to
   start. If it doesn't, hold and report the PR.
4. If the comment is ignored (no reaction, no reply, branch unmoved by the
   deadline), re-comment exactly once with a new rebase deadline.
   Never spam: queued rebases force-push mid-run and restart CI.
5. If the rebase changed the head, use a separate CI deadline and require
   new check run IDs for the rebased SHA. Verify all of step 1's merge
   conditions again. Never reuse a green run from before the head changed.
6. Merge with `gh pr merge <n> --squash --delete-branch --match-head-commit <head-sha>`
   using the verified SHA. On a 5xx, first check `gh pr view <n> --json state`
   — it usually applied — then retry once after ~60s if still ready.
7. If push-to-base workflows include deploy jobs, watch the merge
   commit's own run on the base branch
   (`gh run list --branch <base> --commit <merge-sha>`) under the deploy
   deadline. PR checks say nothing about deployability.
8. Move to the next PR and repeat.

## Reading failures

- Lockfile-looking failures (lockfile out of sync, lockfile conflicts,
  audit failures on a stale lock) → `@dependabot rebase` again.
- Failures caused by the bump (compile, analyze, tests) → fix the code
  in a separate PR if the fix is small (never push the fix to the
  Dependabot branch), otherwise hold the PR and report.
- Failures unrelated to the diff (auth, timing, infra) → rerun the
  failed jobs once (`gh run rerun <id> --failed`); if they persist,
  hold and report.
- An audit failure that survives a fresh rebase may be an upstream pin
  with no fixed release available: hold and report; do not fight it.
- A required SDK or repository variable that is too old is a human
  decision: never edit workflow files or repository variables. Hold the
  PR and report what is needed.

## When a rebase comment won't stick

After the one re-comment, post the comment from the web UI if your harness
has a browser already signed in to GitHub (never enter credentials).
Otherwise ask the user to comment from their browser, and carry on with
the next PR meanwhile.

## Local cleanup

After the batch, if any PR merged, run `git fetch --all --prune` in the
repository's local checkout to remove stale remote-tracking refs for
branches deleted on GitHub. Don't pull, switch branches, or delete local
branches as part of this cleanup. Report any fetch failure or if there
was no local checkout to prune.

## Report

At the end, report: merged PRs, held PRs with reasons, local cleanup,
follow-ups, and anything that needs a human decision. For a timeout,
report the pending stage and how long you waited.
