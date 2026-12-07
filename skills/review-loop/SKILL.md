---
name: review-loop
description: Take open pull requests through review to merge - alternate a fresh sub-agent reviewer and answer-review until each PR is ready-to-merge, then merge it with finish-pr. Use when the user says "run the review loop", "/review-loop 98", "review and merge the open PRs", "take PR 98 through review", or when work-loop has a PR to get merged.
---

# Review Loop

Take one or more open PRs from review to merge. Each round, a fresh sub-agent reviews with `review-pr` and this session answers with `answer-review`. When a PR reaches `ready-to-merge`, `finish-pr` merges it. Stop when every PR in the list is merged or stuck.

This skill does no work of its own. It runs `review-pr` (in a sub-agent), `answer-review`, and `finish-pr`, decides which runs next, notices when a review is deadlocked, and decides when a PR is done. `work-loop` runs it for each PR it opens.

## How to talk to the user

Write like an engineer reporting to a colleague who is short on time. These rules apply to chat and to everything you write into GitHub or into docs.

- Lead with the result: what happened or what you found, then what the reader has to do. If something failed or was skipped, that is the first line, with the output. Add details only when asked.
- Keep a chat reply under ten lines unless it is a list of findings. One idea per sentence.
- Say the literal thing. No metaphors or flourishes ("a landmine", "fold this in" for "add this"), no filler ("worth noting", "the key insight"), no coined names for things that have an ordinary description. Spell out an acronym the first time unless it is an established engineering term.
- Do not sell and do not narrate. A recommendation gets its reason in one clause or none. Do not describe what you are about to do or how you reasoned.
- Format plainly: bullets only for parallel items, no bold lead-ins, a period or a comma over an em-dash, commands, paths, and error text in backticks. Before sending, reread once and delete metaphors, justifications, and anything the reader did not ask for.

## Rules

- **Review always runs in a fresh sub-agent.** The reviewer must not see the context in which the code was written. A reviewer that saw the implementation already accepts the reasons given for it. A sub-agent that sees only the PR judges the diff by what it contains. Spawn a new one every round; never continue an earlier reviewer.
- **Everything else runs in this session.** `answer-review` and `finish-pr` run here, as the author would run them.
- **The reviewer runs on Opus.** Pass `model: opus` on the reviewer's Agent call. `answer-review` and `finish-pr` run on the session's model, since a skill's `model:` frontmatter is not applied. Sonnet costs less for those steps. If the session is not on Sonnet, say so once in the first status line and continue. When `work-loop` invoked this skill, skip the notice; `work-loop` already printed it.
- **One PR at a time, in sequence.** Every merge moves the base branch and `finish-pr` rebases onto it, so working PRs in parallel produces conflicts rather than saving time.
- **Decide from the PR's labels and threads.** Do not rely on the reviewer's account of what it did. After the reviewer returns and after every `answer-review` run, re-read the PR's labels and threads yourself. `ready-to-merge` is the only thing that lets `finish-pr` run. Never merge because a review "looked clean".
- **Do not touch code outside the skills.** This session edits, commits, and pushes only inside an `answer-review` or `finish-pr` run.
- **Owner decisions are the user's.** The `labels` skill defines them. No skill in the loop picks a limit, a default, a retention period, or any other owner decision the issue does not state.
- **There is no round limit.** A PR leaves the loop merged or stuck, never on a round count or a clock.
- **Do not pause between rounds or PRs.** Do not end a turn to announce the next step or to offer to continue. Put a status note in the same message as the next tool call. Stop only where the steps below say to. After an interruption, rebuild the list at step 0; the labels and threads on GitHub hold the state.

## Workflow

### 0. Build the list

Take the PR numbers from the argument (`98`, `#98 #101`, URLs). With no argument, take every open PR labeled `ready-for-review`, `review-feedback`, or `ready-to-merge`:

```sh
gh pr list --state open --json number,title,createdAt,labels,isDraft,headRefName,url
```

Skip drafts. Sort oldest first by `createdAt`. Print the list (number, title, label, one line each) and start. Each PR starts at the step its label calls for: `ready-for-review` or no state label at step 1, `review-feedback` at step 3, `ready-to-merge` at step 2. If the repo has none of the workflow labels, the loop cannot read a verdict: offer `setup-repo` and stop.

### 1. Review

Record the PR's head SHA (`gh pr view <P> --json headRefOid`). Spawn a sub-agent with fresh context, `model: opus`, and tools that can post to GitHub:

```
Invoke the /hammerstad-skills:review-pr skill on PR #<P> in <repo>.
You have no prior context on this PR by design.
<round 1>  Review the whole diff on its own merits.
<round 2+> This is a re-review. Last reviewed head: <sha>. Review only the
           commits since that SHA and the open threads, as review-pr describes.
Do not merge, do not implement fixes, do not touch the branch.
Report back: the label you left on the PR, the number of findings you posted,
which of them are nits, and one line per finding.
```

Use the round 2+ text only when this session spawned the previous reviewer on this PR and recorded its head SHA. Otherwise (the first round in this session, or after an interruption) use the round 1 text.

### 2. Read the verdict

Re-read the PR yourself: `gh pr view <P> --json labels,reviewDecision,mergeStateStatus` plus the unresolved-thread query from `review-pr`'s `reference/github-api.md`.

| State | Next |
|---|---|
| `ready-to-merge`, no unresolved threads | Step 4 |
| `ready-to-merge`, only `nit:` threads unresolved | Step 3 once in nit mode, then step 4 without another review |
| `review-feedback`, or non-nit threads unresolved | Step 3, then back to step 1 |
| Still `ready-for-review` (the reviewer failed, stalled on a prompt, or did not change the label) | Step 1 once more with a new reviewer; if the label is still unchanged, the PR is stuck |

### 3. Answer

Invoke `answer-review` on the PR in this session, only after the reviewer has finished, because it commits and pushes and the two must never overlap. Log the threads fixed (with SHAs) and the threads pushed back on (with the reason).

In nit mode the PR is already approved: `answer-review` fixes or pushes back on each nit, resolves those threads itself, and leaves the label at `ready-to-merge`.

The reviewer and `answer-review` each work in their own worktree, so the shared checkout's state does not matter between rounds.

A deadlock is a round with no new commits in which `answer-review` pushes back on the same threads with the same reasons as the round before. Then ask the user one question about the disputed points and wait for the answer, even in an unattended run. Apply the answer in the next `answer-review` run and continue the same PR.

An open thread about an owner decision the diff makes is handled the same way, without waiting for a second round: ask the user, wait, and apply the answer.

### 4. Finish

Invoke `finish-pr` for the PR in this session: it merges and files the follow-ups, including the review bodies' out-of-scope findings. If it stops on something outstanding, that contradicts step 2's re-read. Trust `finish-pr`, log the discrepancy, and mark the PR stuck. A PR is also stuck when CI fails for reasons outside the PR. Leave its labels and threads in a state that matches reality and go to the next PR.

Then take the next PR in the list, at the step its label calls for (step 0).

### 5. Report

When `work-loop` invoked this skill, return all three items below to it and stop; `work-loop` reports. Otherwise, one terminal summary for the whole run:

- Per PR: number, merge status (merged as `<sha>`, or stuck and why), and how many review rounds it took.
- Follow-up issues `finish-pr` filed, each with the question it asks the user.
- Owner decisions the user answered during the run.

Do not suggest next work; `finish-pr`'s suggestions are for `work-loop`.
