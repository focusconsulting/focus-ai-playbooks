---
title: "Source"
description: "Get the real documents onto your machine before anything gets built on them."
tags:
  - intake + learning
weight: 2
---

# Source

An AI tool can fetch, read, and parse PDFs and websites from publicly available sources a lot faster than you can. That is why the phase exists. At this stage you want the material on disk, so that you spend less time finding the right information and more time consuming it. What you are working toward is knowing enough to ask the right people the appropriate questions without wasting their time.

What Source produces is tier zero: the primary evidence itself, with nothing the AI has written about it mixed in. [Break](break.md) later re-derives the work against tier zero alone, and it can only catch drift if the material it checks against has no analysis in it.

Tools like this need bounds, rules, and checklists. Here are the ones for fetching.

## Set up the folder before you open a session

Sources land in `human-sourced-docs/`. [Project Setup and Session Memory](project-setup-and-memory.md) covers the full structure, and the folder has to exist first, because Break later reads it and nothing else.

Start each project fresh. If something from earlier work is relevant, load it as a source so it has the same label as everything else.

## Tell the AI what to find and where to look

You do not collect the documents yourself. You say what exists and where to look, and it goes and gets them.

The instruction can be short. On a county childcare subsidy program, "find the public meeting records for this agency" is enough to start: the tool finds the agency site, finds the meeting archive, works through the sitemap, and pulls the meeting books into your folder with their agendas, minutes and attachments.

From the first session, check that the file is on your disk. A research note describing a document is not the same as having the document.

## Work down the priority order and stay on each level

Ask for material in this order, and finish each level before moving to the next:

1. **What people said in rooms.** Minutes, community records, workshop notes, public comment.
2. **What authorizes the work.** The statute, ordinance, regulation, or policy.
3. **What was contracted.** The solicitation, the vendor questions and answers, the proposals.
4. **Published analysis.** Reports, evaluations, audits.
5. **Comparable systems**, once you have read your own documents.
6. **General domain research**, last.

Sessions drift to level four, because reports are the easiest thing on the list to read. A report tells you what was decided. Minutes show what was argued about, and the arguments are where the constraints come from. If a session opens by handing you the published reports, send it back: *"What about the meeting minutes? The community records? Anything showing what was actually said?"* That question is what turns up the archive the reports never mention.

## Keep the tiers apart

Label every item as it arrives, by listing it under a tier heading in `CORPUS.md` rather than tagging the file. **Tier zero** is the thing itself: the form, the statute text, the transcript. **Tier one** is what a person made of it, including your own blueprints and last session's notes. **Tier two** is what the AI made of it. The [overview](/playbooks/ai-driven-research/) has the full definitions.

A tier one or tier two document can stand in for a source nobody ever got. If a brief summarizes a statute you do not have, the citation makes it look like someone read the statute.

Keep them apart from the first day, because [Break](break.md) loads tier zero alone. That sets aside your own deliverables as well as the AI's, because a session handed last month's blueprint has your conclusion to work backward from.

**Absent** is what you looked for and could not find. These go in `CORPUS.md` too, under their own heading. They are what you take to an interview: if nobody published it, someone knows it.

Not every tier zero source is a document. If the thing itself is a live system, capture what it does: a screen recording of the real flow, a network capture, an exported configuration. The capture is tier zero. A written description of the same screens is tier one. Recorded meetings count too. You cannot tell what is on a video channel from its homepage, so before building anything to collect them, screenshot the channel and have the tool triage which are meetings and which are training videos. That takes minutes. Building a downloader first can take an hour and return nothing.

When the tool hits a login wall, do not accept "a human will need to obtain this" as the end of it. Ask what capture would show the most from outside the wall, then go and take it.

## Run the paragraph test before any analysis

When the tier zero documents are in and read, ask for one paragraph.

A paragraph that passes sounds like what you would say to a colleague who just walked in. It has a who, a what, and a why. A paragraph that fails is accurate and useless: it names the program, lists what it does, and leaves you no clearer than before.

Failing, on a paratransit eligibility project:

> The transit authority is implementing a modernized eligibility determination process to improve the customer experience for riders with disabilities.

Passing:

> Riders with disabilities have to be certified before they can book paratransit, and today that means an in-person assessment with a six-week wait. The authority wants to cut the wait without letting through people who do not qualify. We are designing what replaces the in-person visit.

If it fails, keep reading the sources. Do not look at comparable systems, do not start analysis, do not build. Run the test first. Run it five hours in instead, after deep dives into three comparable systems, and it can still come back failing, with the five hours already spent.

## Approve the corpus before you leave the phase

Have the inventory written to `human-sourced-docs/CORPUS.md` rather than only shown in the chat. A later session cannot read a conversation, so without that file "the approved corpus" is not something anyone can load. It is also where the tiers get recorded.

> **Tier zero:** the forms, statutes, transcripts, guidance
> **Tier one:** the briefs, evaluations, and our own earlier deliverables
> **Tier two:** anything you wrote about them
> **Gaps:** what I could not find, and where I looked
>
> **Which of these should I load for Build? What did I miss?**

Answer both, then have it write the approved set back into `CORPUS.md` under a dated **Approved** heading, filenames listed. Everything after this reads that heading and nothing else, so a file you leave out now is invisible to [Build](build.md) and to [Break](break.md).

Next: [Build](build.md).

## Prompts

### Directed source collection

Use this at the start of a new project, once the folder exists.

```text
I'm researching [DOMAIN] for [PURPOSE]. Before any analysis, get the primary
material onto disk in human-sourced-docs/.

Work down this order, and finish each level before moving to the next:

1. What people said in rooms: minutes, community records, public comment
2. What authorizes the work: statute, ordinance, regulation, policy
3. What was contracted: solicitation, vendor Q&A, proposals
4. Published analysis: reports, evaluations, audits
5. Comparable systems, only after 1-4 are exhausted
6. General domain research, last

Rules:
- Download the actual files. A document you described but didn't download does
  not count as found.
- If something is behind a login, say so and tell me what capture would show
  the most from outside it. Don't skip it silently.
- Keep a list of what you looked for and couldn't find, and where you looked.

Write everything to human-sourced-docs/CORPUS.md as you go, under four headings:
Tier zero (the sources themselves), Tier one (anything a person wrote about
them), Tier two (anything you wrote), and Absent. Filenames under each. That file
is the record of what we have, so keep it current rather than writing it at the
end.

Start at level 1, and tell me when you think it's exhausted before moving on.
```

### Paragraph test

Run this when the tier zero documents are in and read, before any analysis.

```text
Using only the documents you've read so far, explain this project in one
paragraph, the way you'd explain it out loud to a colleague who just walked in.
It needs a who, a what, and a why. Don't name the program and list its
features. Tell me what the situation is and what is being built about it.

If you can't do this from what you've read, say so, and tell me which document
you'd need to read next.
```
