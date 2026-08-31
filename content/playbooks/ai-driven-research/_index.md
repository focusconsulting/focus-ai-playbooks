---
title: "AI Driven Research"
description: "A research workflow for domains you are not an expert in. The AI gathers the primary sources, you build one artifact from them, and a clean session checks it again to see what you should pay attention to or ignore."
bookCollapseSection: true
tags:
  - intake + learning
related_playbooks:
  - research-assistant
  - secondary-ai-review
  - knowledge-digest
  - automated-journaling
---

# AI Driven Research

AI reads faster than you do. You still have to check whether what it just told you is in the source, or whether it drifted at some point and is now describing a system that doesn't exist.

This playbook is one way of working, applied to any job where you have to understand a domain you are not an expert in: a benefits program, a set of statutes, an agency's intake process. The AI does the fetching and parsing, because it gets through PDFs and public websites faster than you can. You decide what counts as a primary source. From those sources, as you think through the content available and direct the build of one artifact, you'll be able to read and quickly orient around the topic area. As the session lengthens you'll find it of benefit to then use a second session, a session that built something tends to confirm its own work, and it sounds the same whether it is right or wrong.

Every project starts from the same kit of skills and commands. At the end of a session you write down what was done, what worked, and what went wrong into a file that the next session reads before it starts. When that file shows a task has repeated often enough that it works well enough or you've noticed edits are being applied infrequently, it might be time to write it down as a skill instead of remembering it.

This workflow has four pages:

1. **[Project Setup and Session Memory](project-setup-and-memory.md)** — Make the folder, put the rules in a file, and write a session file at the end of each session.
2. **[Source](source.md)** — Have the AI find, fetch, and parse the primary material, the statutes, forms, transcripts, and published records, into a local folder. You sort what came back and list what is missing.
3. **[Build](build.md)** — Turn the sources into one artifact: a map, a spec, or a prototype, whichever one you can put in front of an expert fastest. It has two jobs: to show that you understand the domain, and to produce the questions worth asking an expert. Leave the gaps in and mark them.
4. **[Break](break.md)** — Start a clean session, load the primary sources only, and derive the artifact again from scratch. Sort the differences into five groups: held, shifted, new, rivals, and the questions the differences raise. List them and leave them unresolved. Deciding what a difference means is your call.

## When to Use

- You're getting up to speed on a domain you don't know, on a deadline.
- The material is public but scattered: statutes, agency guidance, forms, meeting records, published reports.
- The output goes to a client, a buyer, or a subject-matter expert, and you don't want to waste their time on something wrong.
- The work will run across several sessions and you don't want to re-read the same documents each time.

## When Not to Use

- If you already know the answer and just need it written down, use [AI Driven Writing](../ai-driven-writing.md).
- The question is settled and you want a summary of a single document. Use [Knowledge Digest](../knowledge-digest.md).
- You're thinking out loud and not yet committed to a direction. Use [Rubber Duck with Memory](../rubber-duck-with-memory.md).
- There's no primary material to work from. Without sources the Break pass has nothing to check against.

## The Workflow at a Glance

```mermaid
flowchart TD
    K[Project setup] --> S[Source: fetch the published material]
    S --> T0[Tier zero: the sources themselves]
    T0 --> BR[Blueprint Research: structure it, surface the gaps]
    BR -.->|a gap a document could close| S
    BR -->|questions worth going to ask| FW[Fieldwork: recordings and notes]
    FW --> T0
    T0 --> QR[Qualitative Research Repository: atoms to citable corpus]
    T0 --> B[Build: one artifact]
    QR --> B
    B -.->|when it has to stay navigable| LB[Living Blueprint]
    B -->|human reviews the gaps| BK[Break: re-derive from tier zero alone]
    T0 --> BK
    BK -->|Held / Shifted / New / Rivals / Questions| D[Human decides]
    D -->|what holds, and what is still open| LB
    LB -->|what it still cannot answer| FW
    BK -.->|a disagreement sends you back| S

    K --> J[Session memory: capture, summarize, resume]
    J -->|a task has repeated unchanged| N[Write it down as a skill]
    N -.->|goes back into the kit| K
```

Source loops into Blueprint Research. You can only lay out a service, its
touchpoints and what sits behind them once you have read the published record,
and what that exercise produces is a list of what you still do not know. Some of
those gaps close with a document you did not fetch, which sends you back. The
rest are questions worth going to ask someone, which is what fieldwork is for.

What comes back from the field is tier zero as well. Qualitative Research
Repository takes it from recordings through to a corpus you can cite, and Build
works from that and from the documents together.

The right-hand side is a loop rather than an ending. Break hands you what held,
what shifted and what is still open; you decide what to do with that; and the
living blueprint is where the decision lands. It holds what you now believe and
what it cannot answer yet, and those unanswered cells are the next round of
fieldwork. That is what makes it living rather than a deliverable: it is the
thing that persists between rounds, and it will not let you build it in the first
place without a grounded source layer underneath.

Notice where Break reads from. It goes to tier zero, not to whatever was made
from it, so on an interview project it re-derives from the transcripts and sets
the curated corpus aside.

## Evidence Tiers

**Tier zero** is the primary document: the statute, the form, the transcript, the thing the agency or the buyer published.

**Tier one** is what a person made of it, whether that person works here or not. Published analysis, a news article, a commissioned evaluation, and your own blueprints, specs and session notes.

**Tier two** is what the AI made of it.

The tier says where something came from. What you may use it for is a second property, its role. There are four. **Citable** may be cited in a deliverable as evidence. **Verification** is not cited; it is what citations get checked against. **Working** is an intermediate file, audit trail only, never cited. **Lead** may start a hypothesis and is never evidence, however grounded it looks. A published evaluation is tier one and citable. Your own earlier blueprints, specs and session notes are tier one and citable too. Anything the AI wrote is tier two, and tier two is only ever a lead.

A Break pass reads tier zero only. It leaves out tier one and tier two, including your own earlier work, so the second pass never reads the mistake the first pass made.

## Tooling

Run this in [Claude Code](../../tools-and-utilities/claude-code.md). It needs a project folder it can **read and write**, the skills installed, and session files saved to disk. Several of these skills create the folder structure themselves rather than asking you to set it up first. Claude Code is documented on this site as an engineering tool. None of this playbook involves writing code.

The skills are packaged as `.skill` archives. Each one extracts to a directory, so it goes into `skills/` unpacked rather than dropped in as a file.

- **Source-Build-Break** — the phases above. Each ends at a checkpoint that waits for you. Break is two checks: re-derive the artifact when you are not sure the picture is right, audit the claims when it is about to go to someone. Includes the annotation tags for marking what you could not verify.
- **Qualitative Research Repository** — for when the primary material is interviews rather than published documents. Six stages, the speaker-attribution discipline, and eight scripts. Five run against atom files before anything is promoted into the corpus; three run later, after a migration, before a deliverable ships, and before a rebuild. The scripts ship as working skeletons rather than finished tools; four have a parsing function or a stub loop you have to write for your own data.
- **Interview-to-Evidence** — the same transcript-to-corpus slice in five stages: pull the observations, clean them, check the voice and tags, load them, then synthesize. It ships no scripts, so every gate is a manual checkpoint.
- **Blueprint Research** — takes what Source gathered and lays the service out: journey phases, frontstage actions, touchpoints, backstage processes, supporting systems, and the infrastructure under them. It goes into detail on the parts that are hardest and least understood and leaves the obvious parts thin, so the hard parts get proved out before the easy ones get documented. The output is the research questions, so it tells you what is worth going to observe rather than documenting a finished process.
- **Living Blueprint** — for when the artifact has to stay navigable rather than be read once. The blueprint becomes a built thing, a lane-by-time grid you click into, where each cell is a vantage point you interrogate the corpus from and shows the evidence for what it claims. It runs a gate before it will build anything, and refuses without a grounded source layer under it: Source-Build-Break output, a Blueprint Research pass, or a real corpus. It ships the pattern as a reference rather than a copy of any project's artifact.
- **Project Activation Kit** — the setup sequence, plus a guard that blocks stakeholder-facing deliverables until the folder is actually a project: standing instructions, a debrief, a backlog, a session log. It stops the deliverable, not the work, because the urge to produce reliably beats the urge to set up.
- **Session Memory Loop** — the six commands behind the loop in the diagram: `/resume`, `/introspect`, `/capture`, `/plan`, `/inspect`, `/summarize`. You have to remember to type them.
- **Reflect** — for a session that ran in several directions. It splits the session into threads, labels each one, and confirms the structure with you before it writes anything. It reads the session transcript.

Two more are built on the same discipline and sit outside this workflow. **Adversarial Review Teams** runs a blinded panel over a draft, where each reviewer sees only its own assigned inputs; the clean-room separation is the whole mechanism, and showing them your framing collapses it back into one sympathetic pass. **Product Direction Stress-Test** pressure-tests a direction before it hardens, including the case where the framing gap turns out to be the finding.

## Related Playbooks

[Research Assistant](../research-assistant.md) — Targeted research for a specific, time-bound purpose. Use it when the question has a date on it and a short briefing is enough.

[Secondary AI Review](../secondary-ai-review.md) — The same cold-session principle applied to writing rather than research. Run it on the artifact once Break has checked the facts.

[Knowledge Digest](../knowledge-digest.md) — For understanding a single settled body of material, such as one report or one manual.

[Automated Journaling](../automated-journaling.md) — The same session logging, run outside a single project folder.
