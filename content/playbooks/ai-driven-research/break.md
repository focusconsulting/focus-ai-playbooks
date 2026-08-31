---
title: "Break"
description: "Two ways to find out whether what you built holds up, and when to use each."
tags:
  - intake + learning
weight: 4
---

# Break

Session logs show how quickly an AI tool drifts. The session that built an artifact is the worst placed to check it, because it tends to confirm its own work. Break is the cold-eye pass. A second session, with no earlier work loaded, checks the artifact against the sources.

There are two ways to run it. Which one you need depends on what is worrying you.

**Not sure the picture is right?** If you built the artifact in one session and that session took a wrong turn early, everything after it followed. Re-derive.

**About to send it to a client, a buyer, or an expert?** The reasoning can be sound and a fact inside it still wrong: a number copied down badly, a quote put in the wrong mouth. Audit the claims.

A re-derivation will not spot a number that was copied down wrong. An audit will not spot that the artifact is about the wrong system altogether.

If you need both, re-derive first. Audit first and every number can come back correct in a document that describes the wrong thing.

Break runs even if Build was rejected or never finished. It proceeds from the approved sources either way.

## Set up the clean pass

Open a new session. Load only the primary sources you approved at the [Source](source.md) checkpoint.

State what you are leaving out, so it is on the record:

- The artifact, and everything else [Build](build.md) produced, including the gap list and the assumptions
- All accumulated context from the Build conversation
- Stored knowledge of any kind: memory files, notes apps, prior projects, prior conversations
- Framing documents such as a solicitation or statement of work, unless you approved them into the corpus at Source

**Two of those load before you type anything, so you have to turn them off rather than decline to open them.** Auto memory is on by default and carries your corrections and project context into every session: switch it off for this one with `/memory`, or set `autoMemoryEnabled: false` in the project's settings. `CLAUDE.md` is read at startup too, and it holds every hard rule the earlier work produced. Run Break somewhere that does not load it, or exclude it in settings for the duration.

Framing documents are worth being deliberate about. A solicitation is [tier zero](/playbooks/ai-driven-research/) and you can cite it, but it also tells a session what the answer is supposed to be. It belongs in the clean pass when you put it in the corpus on purpose, not because it was lying in the folder.

Say what you are doing:

> I am setting aside everything built earlier and working only from the source documents. I will compare what comes out against the earlier version myself. Do not ask me what the earlier version said.

## Break the frame before the details

A wrong picture is more dangerous than a wrong detail, because every later check adds confidence to it instead of testing it.

So test the frame of each load-bearing conclusion first.

**Generate rivals.** For each load-bearing conclusion, write two or three rival explanations that would also fit the sources, and hunt evidence for each before sharpening the leader. Ask what you would expect to find if the opposite were true, then go looking in the corpus. The job of this step is to try to disprove the leading explanation, so "the leading hypothesis holds" is not a result. If you could not disprove it, name the rivals you could not rule out either.

**Cross-reference the corpus against itself.** Anything you catalogued as a reference, comparator, benchmark, or "for later" item gets checked against the actual situation. Ask it directly: *is any of these actually the real answer, the incumbent, the operative system, the true cause?* The real answer is often already in your corpus, filed under the wrong label.

**Treat every anomaly as a signal of ignorance.** If a known fact contradicts a load-bearing claim, the claim is unconfirmed. Flag it and stop building on it. Do not invent an explanation and then treat the explanation as a finding.

This pass adds no new research.

## Compare the two passes

Produce the same type of artifact Build produced. If Build made a journey map, make a journey map: same format, different starting conditions. Then set the two side by side and sort the differences:

- **Held.** Findings that appeared in both passes without prompting. These are your strongest, because they came out of the source material rather than out of the accumulated reasoning of the Build conversation.
- **Shifted.** Different when derived clean. Record what Build said, what the clean pass said, and what the difference reveals about where Build drifted. Do not minimise small differences: a small shift in framing can signal a large difference in understanding.
- **New.** What the clean pass found that Build missed. Often the most valuable of them, because Build's accumulated assumptions are what created the blind spot. For each one, note what assumption obscured it.
- **Rivals.** What you considered, what ruled each in or out, and anything you could not rule out. A rival you could not rule out means the conclusion is still a hypothesis rather than a finding.
- **Discrepancy questions.** The questions the differences generate. These are what you take to a stakeholder.

A good discrepancy question names what is uncertain, identifies who would know, says what evidence would settle it, and is specific enough to ask in a meeting without a ten-minute preamble.

Present the whole comparison. Do not reconcile the two versions. Where they differ, the first pass was working from an assumption rather than from evidence.

Lead with the questions and put the evidence under them. Someone should be able to read the discrepancy questions without reading the full comparison.

> **Held / Shifted / New / Rivals**, with the evidence for each
>
> **Questions to bring to stakeholders**
>
> **What do you want to do with this?**

## What a Break that did not work looks like

Learn to spot these in your own output:

- A single confident conclusion with no rivals named.
- A pass that confirms or sharpens the leading hypothesis instead of trying to disprove it.
- An anomaly explained away with a plausible story rather than flagged as not yet known.
- A fact marked confirmed that was never re-read.
- The same claim treated as an open question in one place and a settled asset in another.

Any of these means the frame was never tested, which is the most important step and the easiest one to skip.

## Audit the claims against the file they came from

Not a proofread. Every number, name, date and attribution checked against the document it came from.

Run one verification agent per deliverable, in parallel, each producing a table:

| Claim | Source | Status |
|---|---|---|
| the assertion, quoted | the file and the page | VERIFIED / UNVERIFIED / SUSPECT / STALE |

Two rules, and the second is the one people skip.

**If you cannot point to a page in a file on disk, the claim is unverified.** A research summary is not a source. An AI-written file citing another AI-written file is not a source. The document is the source.

**Verification means re-reading the claim, not finding a page.** If you mark a fact confirmed, you have re-read the source and the claim actually holds. This applies to negative facts as much as positive ones, so "X was discontinued" and "this system was retired" both get re-read. A wrong VERIFIED is more dangerous than an open gap, because it removes the thread that would have unravelled the error.

Fix everything marked SUSPECT before it moves anywhere.

These errors do not look like errors. They read correctly, in fluent sentences, inside arguments that hold together, and they are visible only by going back to the document and comparing.

The shapes repeat. The tool is not guessing wildly. It carries something forward slightly wrong, and every pass after that treats the wrong version as settled.

- **An attribution is invented.** A quote, a case, or a policy that no source contains, written in the same register as the ones that do.
- **A number changes on the way through.** A figure that was right in the source and wrong by the time it reached the deliverable.
- **A comparison flips.** A decline reported as an improvement. The number is plausible, the direction is wrong, and the sentence still parses.
- **A part is mistaken for the whole.** A running total read as a single line, or one contract read as an entire budget.
- **A dead source keeps being cited.** Something withdrawn, superseded, or already flagged for removal, still doing work in the argument.

None of these is the model inventing from nothing. Each one starts as a small slip against a real source and survives because nothing downstream goes back to the source to check. That is what the audit is for, and it is why it reads tier zero rather than the analysis built on top of it.

## Make the corrections travel

Look at the dead URL again. It had been found, documented with fix instructions, and left in the deliverable anyway. Writing a correction down is not the same as applying it.

The pattern runs like this. A session finds three errors, writes all three into the session file with explicit fix instructions, and applies none of them to the deliverable. The same session produces an introspection naming "documentation is not enforcement" as the cause, and writes a hard rule to prevent it. Even that does not go back and apply the three. Two sessions later a verification pass finds all three still there, unchanged.

The mechanism is structural. Session summaries capture what was *found*, not what was *fixed*. The backlog tracks new work, not pending corrections to existing files. So an identified error stays in a log, named and assigned, while the file it describes stays wrong.

Every session file gets two sections:

- **Corrections Applied.** What was fixed, and what source confirmed the fix.
- **Corrections Pending.** What needs fixing, and why it was not fixed this session.

Pending carries forward to the backlog. Before you close, ask whether you fixed what you found or only wrote it down.

Fixing the project instructions does not fix what already leaked. If a wrong fact reached a memory file, a session log, or a research document before you caught it, it is still sitting there. A dead reference gets taken out of `CLAUDE.md` and written up as dead, and the memory file goes on listing it as a reference site two sessions later. After any correction, ask where else it went, and check the memory files.

## Prompts

### Cold-eye re-derivation

Run this in a **new session**, with auto memory off and `CLAUDE.md` out of the way, loading only the files listed under **Approved** in `CORPUS.md`.

```text
I'm setting aside everything built on this project earlier. Work only from the
source documents in human-sourced-docs/. Don't ask me what the earlier
conclusion was, and if you find artifacts, notes, or session logs in the folder,
don't read them. Add no new research: work only from what's already here.

Start with the frame, not the details.

1. For each load-bearing conclusion in this domain, give me two or three rival
   explanations that would also fit these sources. Look for evidence supporting
   each one before you sharpen whichever is leading. Your job is to try to
   disprove the leading explanation, not to confirm it, so don't report back
   that it held. If you couldn't disprove it, tell me which rivals you couldn't
   rule out either.
2. Go through anything filed as a reference, comparator, or benchmark and check
   it against the actual situation. Ask directly: is any of these the real
   answer, the incumbent, the operative system, the true cause? Things get
   filed under the wrong label.
3. Where a known fact contradicts a claim, flag it and stop. Don't explain it
   away.

Then derive [SAME ARTIFACT TYPE AS BUILD: journey map / blueprint / prototype]
again from scratch, and give it to me as its own version. Don't compare it to
anything, and don't ask what the earlier one looked like.
```

### Compare the two passes

Run this once the clean pass has produced its own version. Give it both.

```text
Here are two derivations of the same material: the one built earlier, and the
one you just produced from the sources alone. Sort every difference into five
groups.

- Held: findings that appear in both without prompting. Say why each one held.
- Shifted: different when derived clean. For each, give me what the first pass
  said, what this pass said, and what the difference suggests about where the
  first pass drifted. Include small differences in framing.
- New: what the clean pass found that the first one missed. For each, say what
  assumption in the first pass would have hidden it.
- Rivals: explanations you considered and what ruled each in or out. Name any
  you could not rule out.
- Discrepancy questions: the questions these differences raise. Each one names
  what is uncertain, who would know, and what evidence would settle it, and is
  specific enough to ask in a meeting without a preamble.

Do not reconcile the two versions and do not tell me which is right. Put the
discrepancy questions at the top, then the evidence underneath.
```

### Claims audit

Run this per deliverable, with the source files on disk.

```text
Audit every factual claim in [DELIVERABLE] against the source documents in
human-sourced-docs/. Not a proofread. Check the facts.

For every number, name, date, and attribution, produce a row:

  Claim (quoted) | Source file and page | VERIFIED / UNVERIFIED / SUSPECT / STALE

Rules:
- If you can't point to a page in a file on disk, it's UNVERIFIED. Don't reason
  about whether it's plausible.
- VERIFIED means you re-read the claim in the source and it holds. It does not
  mean you found a page the claim is about.
- Negative claims get the same treatment. "X was discontinued" needs re-reading
  as much as "X does Y".
- A research summary is not a source. A document I wrote citing another document
  I wrote is not a source.

List everything SUSPECT at the top, with what the source actually says.
```
