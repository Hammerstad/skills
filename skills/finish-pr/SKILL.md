---
name: finish-pr
description: Merge a finished pull request as the implementer once review is complete - check nothing is outstanding, file follow-up issues, rebase-merge, delete the branch, and suggest what to work on next. Use when the user says "finish PR 98", "/finish-pr", "land this PR", "merge and clean up", or asks what to work on after a merge.
model: opus
---

# Finish PR

The implementer's procedure for merging a PR once the review loop is done: check, file follow-ups, merge, clean up, and pick the next piece of work. Uses the labels from the `labels` skill.

## How to talk to the user

Write like an engineer reporting to a colleague who is short on time. These rules apply to chat and to everything you write into GitHub or into docs.

- Lead with the result: what happened or what you found, then what the reader has to do. If something failed or was skipped, that is the first line, with the output. Add details only when asked.
- Keep a chat reply under ten lines unless it is a list of findings. One idea per sentence.
- Say the literal thing. No metaphors or flourishes ("a landmine", "fold this in" for "add this"), no filler ("worth noting", "the key insight"), no coined names for things that have an ordinary description. Spell out an acronym the first time unless it is an established engineering term.
- Do not sell and do not narrate. A recommendation gets its reason in one clause or none. Do not describe what you are about to do or how you reasoned.
- Format plainly: bullets only for parallel items, no bold lead-ins, a period or a comma over an em-dash, commands, paths, and error text in backticks. Before sending, reread once and delete metaphors, justifications, and anything the reader did not ask for.

## Rules

- **Merge only when nothing is outstanding.** Outstanding means unresolved review threads, failing CI, a changes-requested review, or merge conflicts. When all of those are clear, merge without asking. When something needs the user's judgment, ask one combined question rather than several small ones.
- **Always merge with rebase**, and delete the branch on both the remote and locally as part of the merge.
- **File an issue only for real deferred work.** Small fixes are made in the PR or dropped. A review point set aside as "out of scope, follow-up" becomes a labeled issue that links back to the PR. Something the reviewer could have asked for in the PR does not: a rename, deleting an unused parameter, a comment that states the wrong thing. The test is whether the fix is smaller than the issue describing it. If it is, ask for it in this round or drop it and say in the report that you did.
- **File one issue per root cause.** Read what is already open before filing. Findings that share a root cause go into one issue that names the cause.
- **Suggest only work that can start now.** Suggest only `ready-for-agent` issues, since that label means fully specified and blocked by nothing. Verify that anyway and fix wrong labels as the `labels` skill describes. Waiting on the user's input does not count as blocked: list `needs-input` issues separately, with the question each one is waiting on.
- **Default order is oldest first.** The user's request can override this ("prioritize label:x", "newest", a milestone, and so on).

## Workflow

### 1. Assess

```sh
gh pr view <n> --json number,title,state,headRefName,baseRefName,reviewDecision,mergeStateStatus,mergeable,author,url
gh pr checks <n>
```

Also fetch the unresolved review threads, with the same GraphQL query the `review-pr` skill uses (reviewThreads, then isResolved).

- If CI is still running, run `gh pr checks <n> --watch` and wait for it.
- If `gh pr checks` reports no checks at all, the repo has no CI, so nothing has verified the branch since the last push. Check out the PR head in a worktree (as below) and run the repo's build and tests there. A failure is outstanding and stops the merge.
- If CI is failing, threads are unresolved, or `reviewDecision` is `CHANGES_REQUESTED`, fixing that is not this skill's job. Report what is outstanding and stop. The fix path is `answer-review` and the review loop. When the PR is labeled `ready-to-merge` and every unresolved thread is a `nit:`, the fix path is `answer-review` in nit mode, with no review round after it.
- If `mergeStateStatus` is `DIRTY` (conflicts), rebase in a worktree, never in the shared checkout: `git worktree add --detach <scratchpad>/pr-<n> origin/<base>`, then `gh pr checkout <n>` inside it and `git rebase origin/<base>`. If the conflicts do not resolve trivially, stop and ask. If they do, `git push --force-with-lease`, remove the worktree, and wait for CI again.

### 2. Collect follow-ups

Look through the review threads and the PR conversation for anything that was agreed as "later": pushbacks accepted as out of scope, deferred suggestions, `nit:` comments the author skipped with agreement, and TODO or FIXME comments the diff introduces. Also read every review body for an `Out of scope (follow-up):` list (`gh pr view <n> --json reviews`); each line in it is a candidate.

Sort them before drafting anything. Search the tracker first, because the second case needs the list of open issues:

```sh
gh issue list --state open --search "<the words a duplicate would use>" --json number,title
```

- The fix is smaller than the issue that would describe it. Do not file an issue. Either the fix belongs in this PR, in which case say so and let the review loop take one more round, or it is not worth doing and the report says it was dropped.
- It shares a cause with an issue that is already open. Comment on that issue instead, naming this PR and what it adds.
- It is real work that was deferred. Draft an issue: a title, a 2-5 line body with context, a `From #<pr>` link, and the label `needs-input`. The body ends with the question for the user: whether the work is wanted, and what need it serves. Never label a follow-up `ready-for-agent`, even when the review thread specified it. The user did not ask for it, and `work-loop` would build it without them seeing it.

File the clear-cut ones with `gh issue create --title ... --body ... --label ...`. If it is unclear whether something deserves an issue, put it in the step 3 question.

### 3. Ask only if something needs the user

If anything above needs the user's call (a debatable follow-up, a non-trivial conflict, an unresolved thread the user might want to waive), ask once, with everything in one question. If nothing does, proceed without asking.

### 4. Merge and clean up

```sh
gh pr merge <n> --rebase --delete-branch
```

This deletes the remote branch. When the branch is checked out locally it also switches back to the base branch and deletes the local one. If the branch lives in a leftover worktree (`implement`'s, or this skill's rebase worktree; check `git worktree list`), remove that worktree first, because a branch checked out in a worktree cannot be deleted. Verify the local side with `git branch --list <headRefName>`. If the local branch is still there (for example because you ran this from another branch), run `git branch -D <headRefName>`. Finish with `git pull` on the base branch.

### 5. Suggest next work

A note on solo repos: GitHub does not allow approving your own PR, so `reviewDecision` never reads `APPROVED` on your own PRs. The `ready-to-merge` label is the signal that review passed, and the approval state only means something when a second account reviews. Steps 1-4 do not depend on the labels (threads, CI, and conflicts all work without them). This step does. If the repo does not have the workflow labels: in an interactive session, offer to run `setup-repo`; when running unattended, say plainly that no suggestions are possible until the repo is set up. Do not present an empty list as "nothing to do".

```sh
gh issue list --state open --label ready-for-agent --json number,title,labels,createdAt,body,url
```

- Apply the user's prioritization if they gave one; otherwise oldest first.
- Verify that each candidate really can start: no `blocked` label, and no `Blocked by #N` or `Depends on #N` in the body pointing at an issue that is still open, in this repo or, for `owner/repo#N`, in that one. Fix a wrongly labeled one (swap `ready-for-agent` for `blocked` as the `labels` skill describes) and skip it.
- If this PR closed an issue, check what that issue was blocking with `gh issue list --state open --label blocked --search "Blocked by #<closed>"`. Any issue whose blockers have now all closed loses the `blocked` label, and if it carries no `needs-*` state it becomes `ready-for-agent` and joins this round's candidates. Do the same for the owner's other repos, whose issues name this one as `Blocked by <owner>/<repo>#<closed>`: list them with `gh search issues --owner <owner> --state open --label blocked --json repository,number,body` and fix their labels in their own repo. Blocked issues unrelated to this merge are for `triage` to sweep up.
- Pick up to three to present, and one of them to recommend. The reason for the recommendation is one clause.
- Collect the open `needs-input` issues and the one question each is waiting on. The user can unblock these with an answer.

### 6. Report

One report in the terminal, in this shape and no other:

```text
Merged #<pr> <title> as <sha>. Branch deleted. Closed #<issue>.
Filed: #<n> <title>, #<n> <title>.            (or: No follow-ups.)
Next: #<n> <title> (<age>). <why, one clause>.
Also ready: #<n> <title>, #<n> <title>.       (omit the line if none)
Waiting on you: #<n> <question>. #<n> <question>.
```

Every line is one sentence or one list. Do not add what you checked and found clean, issues that are neither ready nor waiting on the user, counts by label, or a note on the labels. If the user wants any of that, they will ask.
