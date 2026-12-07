---
name: labels
description: Internal reference for the GitHub labels that drive the skill workflow. The other skills load it whenever they apply or trust a label; invoke it directly only to ask what a label means or what state an issue or PR is in.
---

# Labels

One set of labels shared by all repos, designed around the skill pipeline. Each label names the next thing that should happen to the issue or PR, and the skills both read the labels and update them.

## Issue states: exactly one per open issue

| Label | Meaning | Next action |
|---|---|---|
| `needs-grilling` | Captured, but not specified well enough to build; the scope or design is still open | `/grill-with-docs` (or `/grill-me`) it into a spec |
| `needs-diagnosis` | A bug whose root cause is unknown, so there is no point specifying a fix yet | `/diagnose` to find the cause, then re-label |
| `needs-input` | A specific, named question is waiting on a human, either the maintainer or the reporter | They answer, then re-label (the `triage` sweep brings these back up) |
| `ready-for-agent` | Fully specified and blocked by nothing; an agent can start now | Implement |

`ready-for-agent` means exactly this: everything needed to implement is in the issue or its linked docs, and the issue depends on no open issue. If either stops being true, remove the label at once.

## Owner decisions

An owner decision is a choice about what the product does, as opposed to how the code does it. Only the user makes these. They include:

- numbers that set behavior: limits, caps, quotas, timeouts, sizes, rates, retention periods, and their default values,
- deleting, expiring, or pruning anything the user or their users stored,
- who may see or do what,
- new user-visible behavior, settings, or pages,
- new services, dependencies, or infrastructure the product has to run.

A decision counts as made only when the issue, a linked ADR, `CONTEXT.md`, or the existing code states it. Choosing a "sensible default" is making the decision. An issue that refers to something that does not exist yet ("the organization's retention period" when no such setting exists) leaves an owner decision open.

An issue with an open owner decision is not `ready-for-agent`. It is `needs-input`, with the decision written as a question.

## Blocked: added alongside a state

`blocked` sits alongside a state label (for example `blocked` plus `needs-grilling`) when the issue depends on another open issue. The body must name the dependency: `Blocked by #N`, or `Blocked by owner/repo#N` for an issue in another repo. Remove `blocked` when #N closes. Check a blocker in another repo with `gh issue view N --repo owner/repo`, since a search of this repo does not see it.

- `blocked` and `ready-for-agent` never appear together, by definition.
- `needs-input` does not count as blocked. Waiting for a human's answer is the normal flow.
- An issue that is fully specified and waits only on its dependency carries `blocked` alone, with no state label. When the blocker closes, `blocked` comes off and it becomes `ready-for-agent`. An issue that is blocked and also under-specified carries `blocked` plus the fitting `needs-*` state.

## Epic: added alongside a state

`epic` marks an epic issue created by `plan-epic`: it states the goal of a large piece of work and has one sub-issue (ticket) per open decision. It sits alongside the epic issue's state label (`epic` plus `needs-grilling`). Its sub-issues carry ordinary state labels: `needs-grilling` for a decision the user makes in conversation, `needs-input` for a research or task ticket waiting on a sub-agent or a person, `blocked` when another ticket has to close first.

- `grill-issues` skips issues labeled `epic` and hands issues whose parent is an `epic` to `plan-epic`.
- The epic issue closes after `plan-epic` has split it into build issues with `to-issues`.

## Categories (optional)

GitHub's built-in `bug` and `enhancement` may be added for filtering. They are not states, and the workflow does not read them.

## PR states: exactly one per open PR

| Label | Meaning | Next action |
|---|---|---|
| `ready-for-review` | The author considers it complete | `/review-pr` |
| `review-feedback` | The review left unresolved findings that are not nits | `/answer-review` |
| `ready-to-merge` | The review came back clean, approved, or with nits only | `/answer-review` for open `nit:` threads, then `/finish-pr` |

The loop (`/review-loop` runs it): open PR → `ready-for-review` → review finds issues → `review-feedback` → author responds → `ready-for-review` → … → clean or nit-only review → `ready-to-merge` → author fixes the nits → merged.

## Who changes which label

- **Creating an issue**: apply the state that matches how far along it is (`needs-grilling` for ideas, `needs-diagnosis` for unexplained bugs, `ready-for-agent` only when it meets the definition above). Add `blocked` plus `Blocked by #N` when a dependency is known.
- **Creating an epic** (`plan-epic`): the epic issue gets `epic` plus `needs-grilling`; each ticket gets the state for its type as described above.
- **After grilling**: the spec is decided, so `ready-for-agent` (or `needs-input` if a question came up).
- **After diagnosis**: the cause is known, so `ready-for-agent` if the fix is now clear and specified, otherwise `needs-grilling` for a design discussion.
- **Opening a PR**: `ready-for-review`.
- **`review-pr`**: findings mean `review-feedback`; approval, or nits only, means `ready-to-merge`.
- **`answer-review`**: after responding, `ready-for-review`. On a `ready-to-merge` PR with only nits open, it resolves the nits and leaves `ready-to-merge`.
- **`finish-pr`**: merges `ready-to-merge` PRs and labels any follow-up issues it files `needs-input`, asking the user whether the work is wanted. Only the user moves an agent-filed issue to `ready-for-agent`.

Change labels with:

```sh
gh issue edit <n> --add-label ready-for-agent --remove-label needs-grilling
gh pr edit <n> --add-label review-feedback --remove-label ready-for-review
```

## Setting up a repo

Run the `setup-repo` skill. It owns the creation procedure: label creation that is safe to repeat, plus optional branch protection that matches these labels.

## When the labels are missing

Skills still do what they can and say what they skipped. `review-pr` and `answer-review` do their job, skip the label changes, and say so in their report. `implement` and `finish-pr`, whose behavior depends on the labels, stop at the affected step and offer to run `setup-repo` when the user is present.

## Consistency rules

When any skill touches an issue or PR and sees a combination that should not exist (two states, `blocked` plus `ready-for-agent`, or a `ready-for-agent` issue whose body says `Blocked by #N` with #N still open), fix it to the correct state and mention the correction in its report.
