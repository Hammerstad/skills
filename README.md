# hammerstad-skills

Personal collection of AI/LLM **skills** for software development. Several are
borrowed from [Matt Pocock](https://github.com/mattpocock/skills) and adapted;
the rest are built around one workflow.

## The workflow

The skills form a pipeline around GitHub issues and PRs, driven by the labels
defined in [skills/labels](skills/labels/SKILL.md):

```
idea/bug
  → create-issue / triage             (capture and route onto the board)
  → grill-with-docs / diagnose        (settle the design / find the cause)
  → to-issues                         (thin end-to-end slices, labeled)
  → implement                         (ready-for-agent issue → PR)
  → review-pr ⇄ answer-review         (ready-for-review ⇄ review-feedback)
  → finish-pr                         (ready-to-merge → merged, next work suggested)
```

`review-security` and `review-performance` are focused reviews that `review-pr`
runs when a PR touches their areas. [plan-epic](skills/plan-epic/SKILL.md) is for work too big for
one grill session: it writes the idea down as an epic issue labeled `epic` with
one sub-issue per open decision, resolves those one session at a time, and hands
the finished epic to `to-issues`. `grill-me` is a quick grill that only the user
can invoke; `domain-modeling` keeps `CONTEXT.md` and the ADRs up to date during
grill sessions.

Three skills run the pipeline over many issues or PRs instead of one at a
time. [grill-issues](skills/grill-issues/SKILL.md) works through every
`needs-grilling` issue, and every `needs-input` issue waiting on the user,
explaining each one in plain English before grilling it or asking its question.
[review-loop](skills/review-loop/SKILL.md) takes open PRs from review to merge:
`review-pr` in a fresh Opus sub-agent and `answer-review` in the same session,
round after round, then `finish-pr`. [work-loop](skills/work-loop/SKILL.md)
works through the `ready-for-agent` issues unattended: `implement`, then
`review-loop`, then `triage`, and repeat. Both loops cost less in a Sonnet
session; on another model they say so once and continue.

**These skills are a system.** They reference each other (`finish-pr` reuses
`review-pr`'s queries, `implement` trusts what the `labels` mean, the focused
reviews deliver through `review-pr`). Install them as a set. Picking individual
skills leaves references pointing at skills that are not there.

## Installing

Built for Claude: the CLI, the desktop app, and the VS Code extension. The
skills assume Claude Code capabilities (AskUserQuestion option cards, Artifacts)
rather than a lowest-common-denominator harness.

```sh
claude plugin marketplace add Hammerstad/skills
claude plugin install hammerstad-skills@hammerstad-skills
```

For local development, add the marketplace from disk instead:

```sh
claude plugin marketplace add <path-to-this-repo>
```

## Per-repo setup

The workflow skills expect the labels to exist in the target repo. Run the
[setup-repo](skills/setup-repo/SKILL.md) skill once per repo (labels, plus
optional branch protection that matches the workflow). On repos without the
labels, the skills still do what they can and say what they skipped: reviews
still work, while `implement` and `finish-pr` offer to run setup instead of
guessing.

## Global preferences

[global-CLAUDE.md](global-CLAUDE.md) holds the preferences that apply to every
project: commit message rules, the worktree rule for branch work, and the
writing rules from STYLE.md in short form. On each machine `~/.claude/CLAUDE.md`
is one line importing it, so `git pull` updates every machine.

The [global-preferences](skills/global-preferences/SKILL.md) skill does both
sides of that: wiring up a machine, and adding a new preference to the shared
file. It pulls the repo before it reads the file, and it keeps
employer-specific content out, since this repo is public.

## Writing style

The skills, and Claude's replies while running them, are written in plain
English. The rules are in [STYLE.md](STYLE.md). Every skill that talks to the
user carries the same "How to talk to the user" block near the top, copied from
STYLE.md word for word, because a link to the file is not followed while a
skill runs.

## Adding a skill

1. Create `skills/<skill-name>/SKILL.md` with `name` and `description`
   frontmatter.
2. The `description` carries the triggers. It is the only part an agent sees
   before deciding to load the skill. Add `disable-model-invocation: true` for
   skills that should only run when explicitly invoked.
3. Copy the "How to talk to the user" block from STYLE.md, unchanged, and follow
   the rest of STYLE.md for the skill's own text. Give every report the skill
   asks for a fixed shape and a size.
4. Keep `SKILL.md` short; push long material into files next to it
   (`reference/`, formats, scripts) and link them.
