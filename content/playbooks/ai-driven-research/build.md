---
title: "Build"
description: "Make one thing an expert can look at with you, and flag what you don't know."
tags:
  - intake + learning
weight: 3
---

# Build

Build distills the sources into one artifact you can look at: a quick journey map, a blueprint, a prototype. It exists so you can understand what you are looking at, fast.

It should show you what questions seem settled, what issues come up repeatedly, and what directions are worth exploring further. Those open directions resolve either by searching again or by asking someone who knows the domain, and turning up with them is what keeps you from wasting that person's time.

## Talk it through before you ask for anything

Before requesting any analysis, just talk. Everything you are curious about, worried about, already know, or think is missing. Do not organize it. Do not filter it.

The unfiltered version of what you know and what you are unsure about is more useful than a well-formed question. Claude can turn a ramble into a plan. It can't turn a polished question into something you understand.

Speech-to-text helps here. You talk a ramble out, you do not type one.

## Say what you are building, in one sentence

> Based on what the sources show, the most useful thing to build is X, because Y. Does that track?

Then wait for an answer before anything gets made. Once the artifact exists, changing the choice means building it again.

## Build from tier zero, and mark where it runs out

Build from the sources. Where they do not support a claim, do not make it. Mark every place the work stops:

- `RESEARCH QUESTION:` what we do not know yet
- `ASSUMPTION:` what needs confirming in the field, and what evidence would settle it
- `OPEN QUESTION:` what is blocking a decision
- `DEPENDENCY:` what you need from someone else
- `ABSENT:` what should be public and is not, and why that gap matters

Each flag becomes a next step you can name, a person to ask, a search to run, or something to go and observe, instead of a line saying more research is needed.

## Push for depth when you are getting a description

There is a version of the output that is correct but useless. It names the system, lists the technology, and says what it does. It does not tell you what a person using it goes through, what decisions were made, or what you should build differently as a result.

The signs you need to push:

- You are reading framework names instead of screen flows.
- You could say what the system is, but not what it is like to use.
- The output would make sense in a pitch deck and not in a design conversation.

The push: *"go deeper. What does the user actually see and do? Walk me through it step by step."* Asking for a [Source](source.md) run on the system itself does the same job. On one system that sent it back to look, and it came back with a 52-page provider guide it had not found the first time, screenshots of every screen included.

## While it runs

**One thing at a time.** Research three systems in parallel and the facts pile up while the understanding does not. If you are reading output and bookmarking things to come back to, slow it down.

**"Why don't we know this?"** When you catch yourself asking why something obvious is still missing, that is a signal rather than a complaint. It sounds like *"how do we not know what this vendor makes?"* or *"why has nobody read the FAQ yet?"* Those mean basic things are unanswered after hours of work. Do not accept that it was not in the sources. Ask whether ten minutes of searching would answer it, and if it would, spend the ten minutes.

## Keep guesses out

**Don't let one fact carry two levels of certainty.** If a fact needs field or stakeholder confirmation, it cannot also appear as a confident, load-bearing asset somewhere else in the same artifact. A fact may not be a flagged unknown on one page and a settled premise on another. Where your sources, or your own notes, disagree about how sure you are, the lower-confidence reading wins.

**Quarantine what is behind the wall.** Any conclusion that depends on information you can only get from fieldwork, an interview, or the client goes into the artifact as a flagged hypothesis, never as a stated conclusion. If you cannot resolve it from public primary sources, it does not get to anchor a narrative.

**A benchmark is what a user experiences in the system.** Before citing a comparable, someone has to have looked at what it does: the screens, the flow, what a user goes through.

**If it is cited, the file is on disk.** When a document is referenced in the artifact, the file itself has to be in your folder. If it is public, download it now. If it is internal to the client, mark it `[NOT OBTAINED — request from client]` and do not cite it as evidence. Run a sweep at the end of the phase and download everything that got referenced along the way.

What that prevents: the assistant reads a web page *about* a document, takes enough metadata off it to write confidently, and the finding gets cited through everything downstream. Nothing in the writing looks wrong, because it reads like someone who had read the thing. This is how a fabricated quote ends up attributed to a real organization, formatted convincingly enough that nobody goes back to check it.

**Anything the AI wrote about the sources is [tier two](/playbooks/ai-driven-research/).** It is not evidence. Use it to decide what to read next, then cite the source itself.

## Shape the synthesis rather than flattening it

Do not take back one flat account. Ask for it separated:

- **Convergent.** What several sources independently support.
- **Divergent.** Where sources disagree. Name both readings and do not resolve them.
- **Confidence.** For each load-bearing finding, how sure you are and on what basis. A finding resting on one undated source does not get the same footing as one resting on three current ones.

The divergent pile is the one people flatten, and it is the one [Break](break.md) will go looking for. It shows up there as the shifted findings, and as the explanations you considered and could not rule out.

## Stop and hand it over

Close the phase with the artifact and a straight account of what it does not cover:

> **The artifact.**
>
> **Gaps I hit:** what I could not verify or had to assume
> **Assumptions I made:** where judgment stood in for evidence
>
> **Does this hold up? What should I fix before we break it?**

Then [Break](break.md).

## Prompts

### Frame the build before it starts

Run this once the corpus is approved and before any artifact is made.

```text
Working only from the files listed under Approved in human-sourced-docs/CORPUS.md,
tell me what the
single most useful artifact to build is (a journey map, a blueprint, or a
clickable prototype), and why that one rather than the others.

One sentence for the recommendation, then your reasoning. Don't start building.

Then tell me three things from the sources:
- which questions look settled
- which issues come up repeatedly across documents
- which directions would need a further search or an expert to resolve
```

### Shape the synthesis

Run this on the artifact once it exists, before you hand it over.

```text
Go back over what you just built and separate the findings three ways instead of
giving me one flat account:

- Convergent: what several sources independently support.
- Divergent: where sources disagree. Give me both readings and do not resolve
  them.
- Confidence: for each load-bearing finding, how sure you are and on what basis.
  Say when something rests on a single undated source.

Keep the divergent list even where it looks like a small difference in framing.
That list is what the next pass goes looking for.
```

### Build with the stopping points marked

Run this after you've approved the artifact choice.

```text
Build [ARTIFACT] from the approved sources only.

Where the sources don't support something, do not fill the gap. Mark it inline
with one of:

  RESEARCH QUESTION:  what we don't know yet
  ASSUMPTION:         what needs confirming in the field
  OPEN QUESTION:      what's blocking a decision
  DEPENDENCY:         what's needed from someone else
  ABSENT:             what should be public and isn't

Rules:
- Every claim traces to a source file. If you can't point at one, flag it.
- Don't cite a comparable system unless you have looked at what it actually
  does: the screens and the flow. A technology name is not product research.
- Organize this around what a person does, in the order they do it, not around
  engineering concerns.

When you're done, list every flag you raised as a separate section, grouped by
type, so I can turn them into questions for specific people.
```
