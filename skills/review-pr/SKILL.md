---
name: review-pr
description: Review a GitHub pull request with inline comments posted on the PR itself. Use when the user says "review PR 98", "/review-pr 98", "review this pull request", or pastes a PR URL for review. Comments inline on exact file/lines, puts PR-wide findings in the review body, resolves addressed comment chains, approves when clean.
---

# Review PR

Review a pull request and deliver the findings on GitHub itself, inline on the exact file and line. Do not deliver them as a chat summary or as a summary comment on the PR.

## How to talk to the user

Write like an engineer reporting to a colleague who is short on time. These rules apply to chat and to everything you write into GitHub or into docs.

- Lead with the result: what happened or what you found, then what the reader has to do. If something failed or was skipped, that is the first line, with the output. Add details only when asked.
- Keep a chat reply under ten lines unless it is a list of findings. One idea per sentence.
- Say the literal thing. No metaphors or flourishes ("a landmine", "fold this in" for "add this"), no filler ("worth noting", "the key insight"), no coined names for things that have an ordinary description. Spell out an acronym the first time unless it is an established engineering term.
- Do not sell and do not narrate. A recommendation gets its reason in one clause or none. Do not describe what you are about to do or how you reasoned.
- Format plainly: bullets only for parallel items, no bold lead-ins, a period or a comma over an em-dash, commands, paths, and error text in backticks. Before sending, reread once and delete metaphors, justifications, and anything the reader did not ask for.

## Rules

- **Put findings inline.** Every finding that maps to a changed file and line becomes an inline review comment there. Findings that have no diff line to attach to (stale comments in untouched files, a rename that makes docs elsewhere wrong, a missing migration, and so on) go in the review body. If there are none, the body stays empty.
- **No praise and no filler.** Comment only where there is a real improvement to make. A good file gets nothing. A good PR gets zero comments; do not invent findings. This rule applies to what you report after step 3. It does not limit what you collect in step 2: collect everything, then filter.
- **Full scope.** Correctness, edge cases, security, design, tests, and also style, naming, and consistency with the codebase's idioms when they are real improvements. Prefix small or taste-level findings with `nit:` so that the author can prioritize.
- **Stay in the PR's scope.** In scope: what the linked issue asks for (or the PR description, when no issue is linked), and any defect or regression the diff introduces, including behavior that worked on the base branch and no longer does. Out of scope: bugs that already exist on the base branch, and extending the change to cases the issue does not name. An out-of-scope finding is not an inline comment and does not count for the verdict. If it is real work, list it in the review body under `Out of scope (follow-up):`, one line each, and `finish-pr` files it as an issue. If its fix is smaller than an issue, leave it out.
- **Ask for the small fix rather than deferring it.** An in-scope finding whose fix is smaller than the issue that would describe it belongs in this PR. Say that on the thread instead of writing "worth a follow-up": a rename, an unused parameter, a comment that states the wrong thing. Defer only what genuinely does not fit the PR. `finish-pr` drops the rest rather than filing it, so a small fix you defer as a reminder is lost.
- **Check that every owner decision in the diff was the user's.** The `labels` skill defines owner decisions: limits, defaults, retention, deletion, access, new user-visible behavior. For each one the diff contains (a constant, a default value, a cap, a cleanup job, a new setting), find where the issue, an ADR, `CONTEXT.md`, or the existing code states it. If none does, post a finding that names the value and asks the user to decide it. Do not suggest a value.
- **Do not ask for new policy.** A finding may say that a limit, a cap, or a cleanup is missing, but as a question for the user ("Nothing limits how much one session stores. Is that intended?"), not as a change to make. The author does not add policy because a reviewer asked for it.
- **One review submission.** All inline comments and the body go out as a single review, so that the author gets one notification. Do not post a separate summary comment.
- **Verdict. Nits do not block.** When every new finding is a `nit:` and every open thread that still applies is a `nit:` thread, the PR is approved: submit as `APPROVE` with the nits as inline comments. The author fixes them once, without another review round. Any other finding means `COMMENT`. Never `REQUEST_CHANGES`. GitHub refuses an approval from the PR's author with HTTP 422, so compare `gh api user --jq .login` with the PR's `author.login` first. When they match, a round with no findings submits no review unless it has an out-of-scope list (then a `COMMENT` with only the body), a round with only nits submits as `COMMENT`, and the `ready-to-merge` label is the verdict.
- **Resolve threads that are done.** For each existing unresolved review thread whose concern is now addressed or no longer applies, post a short reply saying why (for example "Addressed in `a1b2c3d`.") and then resolve it, regardless of who opened it. Threads that still have merit stay open and count as findings for the verdict; a `nit:` thread counts as a nit.

## Workflow

### 1. Gather

Take the PR number from the argument (`98`, `#98`, or a URL), and the last reviewed head if one is given (`since <sha>`, or "Last reviewed head: <sha>" from `review-loop`).

```sh
gh pr view <n> --json number,title,body,state,headRefOid,baseRefName,files,author
gh pr diff <n>
```

Fetch the existing review threads before anything else (see `reference/github-api.md` for the GraphQL query). Their state decides what kind of round this is. Note which are unresolved, their path and line, what they asked for, and who replied last.

A previous review by you does not mean this pass is done. Every invocation is a review round. Without a last reviewed head, review the whole diff.

With a last reviewed head, this is a re-review round, and its scope is narrower. Verify the open threads (step 4) and review the commits since that head: `git diff <sha>..FETCH_HEAD` after the fetch in step 2. Read the surrounding code as step 2 describes, but post a new finding on code unchanged since `<sha>` only when the new commits made it wrong (a caller of a changed function, a doc the change made stale). If `<sha>` cannot be fetched or is not an ancestor of the head (the branch was rebased), use `git range-diff` against the base to find the new changes, and review the whole diff if that fails.

### 2. Investigate

Judge the diff in context rather than in isolation. Leave the working tree alone and read files at the PR's state with git plumbing instead of checking out:

```sh
git fetch origin pull/<n>/head          # updates FETCH_HEAD only
git show FETCH_HEAD:<path>              # any file exactly as the PR has it
```

For every non-trivial hunk: read the surrounding function or module at PR state, check the callers of changed signatures, check whether tests cover the changed behavior, and check whether comments, docs, or names elsewhere became stale because of this change (those become body findings). Do not run builds or tests when the repo has CI; the checks do that. When `gh pr checks` reports no checks at all, check out the PR head in a scratchpad worktree (`git worktree add --detach <scratchpad>/review-<n> FETCH_HEAD`), run the repo's build and tests there, and report a failure as a finding. Remove the worktree afterwards.

When the PR touches authentication, input handling, secrets, storage, or CI config, run the `review-security` checklist. When it touches hot paths, data access, or new I/O, run `review-performance`. Their findings go into this review's comments.

Collect everything at this step; filtering is step 3's job. Write down every candidate as you meet it, including the ones you would normally hold back: too small, probably intentional, not sure it is wrong. A candidate you did not write down is lost, while a weak one costs a single line in the next step. Do not decide what is worth reporting while you are still reading.

### 3. Decide the findings

Now filter. Keep a candidate only if you can say concretely what to improve and why it matters, based on the code in front of you. Drop it if you cannot defend it, if it is speculation about code the PR does not show, or if an existing open thread already raised it (handle that through the thread instead). Report every candidate you keep. There is no minimum severity and no limit on the number of comments; `nit:` exists so that small but real findings have somewhere to go. Place each finding:

- an exact `path` plus a line or line range on the right-hand side of the diff, as an inline comment, or
- the review body, if it has no diff line to live on.

A finding outside the PR's scope (see Rules) goes under `Out of scope (follow-up):` in the body, or is left out.

When the fix is a small in-place replacement, include a ```suggestion``` block so that the author can apply it with one click.

### 4. Handle existing threads

For each unresolved thread: if the PR's current state answers the concern (fixed, no longer relevant, or you verified it was not a problem), reply with one line of reasoning and then resolve it. Otherwise leave it open.

An author's reply saying "Fixed in `<sha>`" is a claim, and you need to check it: read that commit and the file at the PR head, and confirm that the fix addresses the finding. If it does, reply to confirm and resolve. If it does not, reply in the thread saying what is still missing and leave it open. That open thread counts as a finding for the verdict, so do not also post a duplicate new comment.

### 5. Submit

Build one review payload: `event` (`APPROVE` if clean or nits only, per Verdict, otherwise `COMMENT`), `body` (PR-wide findings and the out-of-scope list only, or empty), and `comments` (all inline findings). Submit it, then post the thread replies and resolutions. A round with no findings reviewed from the author's account skips the submission, unless the out-of-scope list is not empty (see Verdict). Exact API calls: `reference/github-api.md`.

Then change the PR's state label as the `labels` skill describes. With findings: `gh pr edit <n> --add-label review-feedback --remove-label ready-for-review`. Approved, clean, or nits only: `--add-label ready-to-merge --remove-label ready-for-review`, and also remove `review-feedback` if present. "Findings" means findings from this round that are not nits: new comments posted now, or threads left open because they still apply. Out-of-scope items in the body are not findings. Comments from an earlier round whose threads you just resolved are done and do not count, so do not change the label to `review-feedback` because of them. If the repo does not have these labels, still do the full review, skip the label change, and note "workflow labels not set up in this repo (see `setup-repo`)" in the terminal report.

### 6. Report

Tell the user in the terminal, briefly: how many inline comments and how many of them are nits, how many body findings, how many out-of-scope items, how many threads resolved and left open, and the verdict. Link the review. This is a status line and should not repeat the review.
