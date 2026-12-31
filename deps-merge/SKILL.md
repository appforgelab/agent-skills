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

Query each updater separately so unrelated PRs cannot crowd them out, and
include provenance fields:

```bash
gh pr list --state open --author app/dependabot --limit 100 \
    --json number,title,author,headRefName,isCrossRepository,files
gh pr list --state open --search "head:renovate/" --limit 100 \
    --json number,title,author,headRefName,isCrossRepository,files
```

If the repo uses a custom Renovate branch prefix, search that prefix or filter
by the repo's verified Renovate app author (`--author app/<login>`). If any
query returns the full `--limit` count, paginate (for example via
`gh api --paginate`) or explicitly report incomplete coverage before declaring
the batch clear.

Verify updater provenance before treating any PR as eligible for unattended
merging — treat branch names and PR bodies as discovery hints only:

- Require `isCrossRepository == false` (same-repository branch, never a fork)
  and `author.is_bot == true`.
- **Dependabot:** `author.login` must be `app/dependabot`.
- **Renovate:** `author.login` must be `app/renovate` or the repository's
  configured Renovate GitHub App (verify the app identity from the repo's
  workflows/config or prior merged updater PRs, never from PR text alone).
- Skip, hold, and report any matching PR whose author or branch provenance
  cannot be verified.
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

When CI has a scarce resource that serializes runs — self-hosted runners bound
to devices or hardware, a shared test environment, one deploy target — group
the PRs by dependency resolution graph (the lockfile, or set of lockfiles, a
bump re-resolves) as well as by cost. Each merge in a group forces a rebase of
the PRs behind it in that group, so let only the next PR of each group reach
the resource: cancel the runs of the others while their jobs on it are still
queued, and list the cancellations in the report.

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
   Never reuse a green run from before a head change. A PR is **safe to merge
   without rebasing** when `behind_by == 0`, or when `behind_by > 0` and no
   commit merged since its base touched any manifest, lockfile, or local path
   dependency in the same dependency resolution graph (for example, an
   unrelated CI/docs commit or an isolated ecosystem). Whenever a merged change
   could affect the same dependency resolution — including a constraint-only
   manifest bump alongside another PR sharing that lockfile or workspace — or
   independence is uncertain, rebase/refresh first.
3. Merge with
   `gh pr merge <n> --squash --delete-branch --match-head-commit <head-sha>`.
   Read the head SHA from the API in the same command that merges
   (`head=$(gh pr view <n> --json headRefOid --jq .headRefOid)`); never type a
   SHA from earlier output or from memory. On a 5xx, check
   `gh pr view <n> --json state` first — it usually applied — then retry once
   after ~60s if still ready.
4. If push-to-base workflows include deploy jobs, watch the merge commit's own
   run on the base branch (`gh run list --branch <base> --commit <merge-sha>`)
   under the deploy deadline. PR checks say nothing about deployability.

## Dependabot cycle (strictly one PR at a time)

Process the entire batch sequentially, not one PR per turn. Each
`@dependabot rebase` can trigger a full CI run, so finish the current PR
before starting another. After a wait, resume the same PR and batch without
asking the user to continue.

1. If `MERGEABLE` / `CLEAN`, passing required checks on the current head SHA,
   and safe to merge without rebasing (above), skip `@dependabot rebase` and
   merge. If safe from base changes but checks are pending or `UNSTABLE`, wait
   under the CI deadline. Route failures through **Reading failures**.
2. If behind a commit that could affect the same dependency resolution (or
   independence is uncertain), `DIRTY`, or needing a rebase under **Reading
   failures**, record its head SHA and check run IDs. Before commenting, look
   for an active updater job (`gh run list --workflow "Dependabot Updates"`)
   and wait until `mergeable` is no longer `UNKNOWN`; GitHub recomputes it for
   open PRs right after a merge. After a merge, Dependabot rebases the PRs that
   now conflict on its own, and a comment posted while an updater job is
   running may be dropped without any reaction. Let the job finish, re-read the
   head, and comment `@dependabot rebase` on this PR only if the head is still
   the one you recorded.
3. Wait for the rebase under its deadline. A reaction, reply, or head movement
   after the comment counts as acknowledgment, and normally arrives within a
   minute, together with a new Dependabot Updates run. If neither appears
   within two minutes, the comment was dropped: go to step 4 at once rather
   than waiting out the deadline. If Dependabot says the PR is
   already up to date and the head is unchanged, recheck step 1 and merge if
   ready, wait for pending checks, or report the blocker. If the branch moved
   but the PR head didn't, nudge GitHub with
   `gh api -X PATCH repos/<owner>/<repo>/pulls/<n> -f 'base=<base>'` and allow
   one more rebase window for fresh CI; if it doesn't start, hold and report.
4. If ignored (no reaction, reply, or head change by the deadline) or the
   comment was dropped, re-comment once with a new rebase deadline. Never
   spam: queued rebases force-push mid-run and restart CI. If it still won't
   stick, post from a browser already signed in to GitHub (never enter
   credentials), or ask the user to comment and move on to the next PR.
5. After the head changes, wait under a fresh CI deadline for new check run IDs
   on the rebased SHA, then recheck merge readiness before merging.

After **any** merge, verify the applicable post-merge checks. After that, or
when a PR is held for a PR-specific blocker, immediately select the next
eligible PR and repeat. Re-list open PRs to catch newly unblocked updates;
skip held PRs unless their blocker has cleared. Stop only when the requested
batch is exhausted, a batch-wide safety rule applies, or the user asks to stop.

## Renovate cycle

Check `.github/workflows/` and repo docs to see whether Renovate runs as a
workflow-dispatched job or as a hosted app.

1. **Merge safe green PRs first:** If a Renovate PR is `MERGEABLE` / `CLEAN`,
   passing checks on its current head SHA, and safe to merge without rebasing
   (above), merge it before refreshing.
2. **Refresh remaining PRs and pull the next batch:** Record current open
   Renovate PR numbers, head SHAs, and check run IDs before refreshing.
    - **Workflow-dispatched Renovate:** After merging the ready PRs in the
      current wave, dispatch the Renovate workflow **once** on the default
      branch in live mode (using only its documented live flag; do not run
      lockfile-maintenance mode unless asked or after direct updates finish).
      Do not comment `@dependabot rebase` or expect a PR checkbox alone to run
      it. Watch the workflow run under the refresh deadline; if it fails,
      inspect its log (such as a solver conflict or auth error) and report the
      blocker instead of retrying in a loop. One live run refreshes eligible
      Renovate PRs and opens new PRs up to the repo's concurrency limit.
    - **Hosted Renovate:** Wait for its automatic rebase after a merge, or
      check its rebase checkbox in the PR body if needed, under the refresh
      deadline.
3. **Re-check state and guard against stalls:** After the refresh completes,
   re-list open Renovate PRs and compare head SHAs, `behind_by`, and check
   states against step 2.
    - For any PR whose head moved, wait under a fresh CI deadline for new check
      run IDs on the updated SHA.
    - For any unchanged PR with pending checks, wait under the CI deadline.
    - If a PR that needed a refresh did not move after a green run (for example
      Renovate's `rebaseWhen` policy skips non-conflicting behind-base PRs), do
      not keep redispatching: either merge it if it is `MERGEABLE` / `CLEAN`
      and safe under step 1, or hold and report it as unchanged/blocked.
    - Repeat only while a cycle makes progress (merges a PR, moves a head, or
      opens a new PR), or stop if the user asked for only the current batch.
4. If the repo uses a separate lockfile-maintenance pass after direct updates,
   report when direct updates are clear and ask before running it unless the
   user requested the full sweep.

## Reading failures

Compare each failing step with the last green run of the same job. Errors
also present in passing runs are noise. For cancellations, check the
annotations: a job timeout is not a manual cancellation.

- Lockfile-looking failures (out of sync, lockfile conflicts, audit failures on
  a stale lock) → refresh via the updater (`@dependabot rebase` for Dependabot;
  live Renovate refresh for Renovate).
- Failures caused by the bump (compile, analyze, tests) → fix the code in a
  separate PR if the fix is small (never push to the bot branch), otherwise
  hold the PR and report.
- Transient PR CI failures unrelated to the diff (including runner issues
  and timeouts) → automatically rerun only failed jobs
  (`gh run rerun <id> --failed`) after the run finishes. First verify the head
  is unchanged and no retry is already queued or running. Respect intentional
  cancellations. Watch each new attempt under its own CI deadline.
- Reassess each attempt: a retry can fail for a different reason. Retry
  transient failures without asking for permission or imposing a fixed
  count. If the same failure repeats without progress, investigate and retry
  only when there's reason to expect a different result. Otherwise hold that
  PR, report the blocker and continue the batch.
- Never cancel a job already running on a shared self-hosted runner or device:
  cancellation skips its cleanup and can leave state behind that fails the next
  job. To free capacity, cancel a run only while its jobs on that resource are
  still queued.
- For state left behind by a previous run, apply the same retry guidance and
  offer a separate PR that makes the job start from a clean state instead of
  relying on its end-of-run cleanup.
- A deploy job that fails within seconds with no runner assigned → read the
  check-run annotations
  (`gh api repos/<owner>/<repo>/check-runs/<job-id>/annotations`): the cause is
  usually account-level, such as billing or a spending limit. That needs the
  user: rerun once after they fix it, and until then hold the PRs whose merge
  would start a deploy, unless the bump cannot reach what is deployed (a
  dev-only dependency), and say so.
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

At the end, report: merged PRs, held PRs with reasons, any runs you cancelled
and at what stage, whether more queued updates remain behind a concurrency
limit, local cleanup, follow-ups (such as a lockfile-maintenance pass), and
anything that needs a human decision. For a timeout, report the pending stage
and how long you waited.
