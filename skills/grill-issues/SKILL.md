---
name: grill-issues
description: Work through the needs-grilling issues, and the needs-input issues waiting on the user, one at a time, oldest first - explain each in plain English, grill it or answer its question, and write the outcome back to the issue. Use when the user says "grill the backlog", "/grill-issues", "grill all needs-grilling issues", "go through the issues that need my input", "make them ready for agent", "walk through the needs-input issues", or asks to get the tracker's under-specified issues spec'd.
---

# Grill Issues

Take the open `needs-grilling` issues, and the `needs-input` issues whose question is for the user (see the `labels` skill), and work through them one at a time. A `needs-grilling` issue gets explained, grilled with `grill-with-docs`, and written back to GitHub as a complete spec. A `needs-input` issue gets its question checked against the code, explained, answered by the user, and written back the same way.

The user is a technical product manager. They own the product decisions and know the domain, and they have not read the code. Everything you put in front of them is in plain English.

## How to talk to the user

Write like an engineer reporting to a colleague who is short on time. These rules apply to chat and to everything you write into GitHub or into docs.

- Lead with the result: what happened or what you found, then what the reader has to do. If something failed or was skipped, that is the first line, with the output. Add details only when asked.
- Keep a chat reply under ten lines unless it is a list of findings. One idea per sentence.
- Say the literal thing. No metaphors or flourishes ("a landmine", "fold this in" for "add this"), no filler ("worth noting", "the key insight"), no coined names for things that have an ordinary description. Spell out an acronym the first time unless it is an established engineering term.
- Do not sell and do not narrate. A recommendation gets its reason in one clause or none. Do not describe what you are about to do or how you reasoned.
- Format plainly: bullets only for parallel items, no bold lead-ins, a period or a comma over an em-dash, commands, paths, and error text in backticks. Before sending, reread once and delete metaphors, justifications, and anything the reader did not ask for.

## Rules

- **Oldest first**, unless the invocation narrows it (`/grill-issues 42`, `label:bug`, "just the oldest three").
- **Explain before you ask.** Every issue opens with the brief described in step 2. The user should never have to work out what an issue is about from your first question.
- **No jargon in anything the user reads.** Describe behavior and consequences rather than classes, layers, or patterns. Name a file only when they need to open it. Explain a term the first time you need it, or find a plainer one.
- **Describe options by their outcomes.** "Slower to build, but the import cannot lose rows" is better than "use a transactional outbox". The user picks between outcomes, costs, and risks.
- **Look up facts yourself, and ask the user for decisions.** Read the code before asking anything. Never ask the user something the repo can answer.
- **A skipped issue stays as it was.** When the user says to skip an issue, move on without a comment, a label change, or a note on GitHub.

## Workflow

### 1. Build the list

```sh
gh issue list --state open --label needs-grilling --json number,title,createdAt,body,labels,url,comments
gh issue list --state open --label needs-input --json number,title,createdAt,body,labels,url,comments
```

Keep a `needs-input` issue only when its open question is for the user. Leave out the ones waiting on the reporter, on someone outside the project, or on a research or task ticket's sub-agent; say in the list that they were left out and on whom they wait. Merge the two lists and sort oldest first by `createdAt`. With an invocation that names a label (`/grill-issues needs-input`), take only that label. Show the list (number, title, age, one plain line each), then start on the first.

Issues labeled `epic` are epic issues created by `plan-epic` and are not grilled here; skip them without asking. An issue whose parent issue carries `epic` is a ticket in an epic: run the `plan-epic` skill's "Working a ticket" mode on it instead of steps 2 to 4, so that the epic issue's decision list and blocked labels stay correct. Check the parent with `gh api repos/{owner}/{repo}/issues/<n>/parent`.

Three kinds of issue leave the list instead of being grilled. Say which kind and why, and let the user confirm:

- **`blocked`**: the design depends on an open issue, so grilling it now means guessing at that outcome. Skip it until the blocker closes.
- **A bug with no known cause**: there is nothing to design yet. Relabel it `needs-diagnosis` and point at `diagnose`.
- **Already built, or clearly not wanted**: close it with a one-paragraph explanation and a pointer to what exists. If it is debatable, that decision belongs to `triage`.

If the repo has none of the workflow labels, offer `setup-repo` and stop.

### 2. Brief the issue

Read the issue and every comment, then read enough of the code to know what already exists in the area. Read `CONTEXT.md` and the ADRs first if the repo has them.

For a `needs-grilling` issue, present it in this shape. Each field is one or two sentences, and the whole brief fits in twelve lines:

```
**#42 — <title>**

**What it asks for:** one or two sentences, in the user's language.
**Why it exists:** who wanted it and what problem it solves. Say so if the issue never explains.
**What's already there:** what the product does today in this area.
**What's undecided:** the open questions, as questions. These become the grilling.
```

If the code contradicts the issue (the behavior it describes does not exist, or already works), say so here, before grilling something that is not true.

For a `needs-input` issue, check the question before presenting it. The code, a later comment, a merged PR, or a closed blocker may already answer it. Do every part that does not need the user: look up the facts, check the dependencies, narrow the question. If nothing is left to ask, write the answer back (step 4) and say so in one line, unless the issue is agent-filed (a `finish-pr` follow-up with a `From #<pr>` link, or any issue a skill filed): that one still goes to the user with the question of whether the work is wanted, since only the user moves it to `ready-for-agent`. Present every issue that goes to the user in this shape:

```
**#42 — <title>**

**What it is about:** one or two sentences, in the user's language.
**What's already there:** what the product does today in this area.
**The question:** what is waiting on the user, and why the work cannot go on without it.
```

Then ask with AskUserQuestion (numbered text if the harness does not have it): one card per question, each option with what it costs and what it gets, the recommended option first. Then go to step 4, or to step 3 when the answer opens design questions the issue does not settle.

### 3. Grill it

Run the `grill-with-docs` skill on the issue, with two adjustments for this audience:

- Options in the question cards are described by what they cost and what they get, never by the technique behind them.
- When a decision only makes sense with background, give the background in the question instead of assuming the user has it.

Anything the user cannot answer themselves (it needs the original reporter, or an answer from outside) stops being a grilling question. It goes to step 4 as a `needs-input` question instead of being guessed at.

### 4. Write it back

Everything this session produces goes on GitHub:

- **Rewrite the issue body** as the agreed spec: what should happen, the decisions made and why, and what is out of scope on purpose. Keep the original description below a `---` if it is worth keeping.
- **Close it** as not planned (`gh issue close <n> --reason "not planned"`) when the user's answer is that the work is not wanted, with a one-paragraph comment saying so.
- **Relabel** as the `labels` skill describes: `ready-for-agent` once the body meets that label's definition (everything needed to implement is in it, no owner decision is left open, and it depends on no open issue), otherwise `needs-input` with the specific question in a comment.
- **Split if it grew.** If grilling turned one issue into several pieces of work, hand it to `to-issues` and close or narrow the original.
- `grill-with-docs` already writes agreed terms into `CONTEXT.md` and hard-to-reverse trade-offs into ADRs. Check that it happened rather than assuming.

### 5. Next, or stop

Report in one or two lines: what #42 became, its new label, anything filed alongside it, and how many issues are left. Then start the next issue's brief without asking; the user interrupts when they want to stop.

When the list is empty: one line per issue that got specified or closed (number, title, label), one line per issue that was skipped (number, why), and one line per `needs-input` question now waiting on someone else. Nothing else.
