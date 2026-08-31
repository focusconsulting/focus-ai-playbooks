---
title: "Project Setup and Session Memory"
description: "Make the folder, then set up the loop that carries a project across sessions."
tags:
  - intake + learning
weight: 1
---

# Project Setup and Session Memory

Claude reads your file system directly. Open a session inside a folder and it sees what is there, without you uploading anything.

It also does not remember between conversations. Every session starts blank, so anything the next one needs has to be sitting in a file.

The log records what you asked for, how the tool responded, and where the work stopped. The next session reads it. Read enough of them together and you also see which tasks you keep doing the same way. Those are the ones worth turning into a skill.

## Make the folder before you open a session

```
project-name/
  human-sourced-docs/
  research/
  deliverables/
  .sessions/
```

Sources land in `human-sourced-docs/`. The other three start empty. Make all four before the first session. [Break](break.md) later opens a fresh session that reads `human-sourced-docs/` and nothing else, so that one has to exist first and hold only sources.

Keep the folder on your own machine. Skills and commands stored there work in Claude Code and in a co-working session both, because they live in files rather than in one tool's memory.

## Put the rules in a file

`CLAUDE.md` is a file in your project folder, and it is where the rules live. Before you say anything, the session has already read it.

A chat correction lasts until the context window moves on. So when you have said the same thing twice, move it into the file. Say "add this to the project instructions as a hard rule" and it will write the file or update it.

Fixing the rule does not fix what already leaked. A dead URL gets taken out of `CLAUDE.md` and written up as dead, and the memory file goes on listing it as a reference site two sessions later. After any correction, ask where else it went.

## Write down what happened, not what got made

At the end of a session, capture the things the output does not show:

- Where did you redirect, and why?
- Which document answered the question you were chasing somewhere else?
- What correction should outlast today?
- What should the next session read first?

That goes in `.sessions/`. A future version of you, or someone picking this up after a break, can read it and see what went wrong and what corrected it.

Run `/summarize` before you close the session and it writes the file for you.

## Why not just use Claude's own memory

Claude Code already carries some things between sessions. Auto memory is on by default: Claude writes notes to itself about your preferences, the corrections you give it, and project context it cannot read off the code. `CLAUDE.md` is the half you write yourself.

The session log is a third thing. Auto memory is Claude deciding what is worth keeping, and it skips anything it can work out from the files. Your log is an account of what happened: where you redirected, which document answered the question, what correction should outlast today. Claude has no reason to save any of that.

Auto memory is also machine-local. The docs are explicit that it is not shared across machines or cloud environments. `.sessions/` sits in the project folder and goes wherever the folder goes, including to whoever picks the work up next.

A running summary has already thrown away what you are looking for. You see a repeated task by reading a stack of logs that each describe the same sequence of work.

## Run the loop

Six commands come with the session memory loop. A seventh, `/reflect`, is a separate skill worth having beside them.

**`/resume`** reads the last session log and the backlog and tells you where you left off. Run it first. Without it, the first twenty minutes go to re-orienting: the same documents, the same questions answered the session before.

**`/plan`** writes a plan and waits for you to approve it. Reviewing a plan is a conversation. Reviewing something built wrong is a correction, and that costs more.

**`/capture`** parks an idea that surfaces mid-session without derailing you. You read the log at the end.

**`/introspect`** is for when something went wrong. It traces what happened, finds the cause, and gives you a fix you can move into `CLAUDE.md`.

**`/summarize`** writes the session file so you do not have to.

**`/inspect`** lists what is installed and loaded, so you can check it against what the docs say. Run it when a session tells you something is not available and you think it is.

**`/reflect`** is for a session that ran in several directions. `/summarize` writes down one line of work, so anything that branched off gets left out. `/reflect` pulls the threads apart, says which one you started on and which branched off it, and asks what to do with each: drop it, pick it up later, or give it its own folder. Those meanderings are what dilute a session's ability to stay on the thing you opened it for.

All seven wait for you to remember them, which is a real weakness in a long session. If you want that closed, the place to do it is a `Stop` hook. It runs after every turn and receives the transcript path, so a script can check how far the session has run and, past a point you choose, hand Claude a note asking whether to continue, capture, or summarize. Claude Code has no context-percentage trigger of its own, so the threshold has to be one you set. Optional, and not part of the kit.

## Watch for the apex of a repetition

You cobble small tasks together like lego bricks. Fix the acronyms in a transcript, separate the speakers, then check the edits did not change the meaning. You already knew how to do each of those, and together they are one job.

Repeat that piece of work enough times and you hit the apex of a repetition: the point where you are doing it the same way every time and could write the instructions down. That is when a skill is worth building. A skill is a templatized way of putting those lego pieces together.

These tools need bounds, rules and checklists, and getting them right takes an inordinate amount of time before you reach a working status quo. Then the model updates and the method you settled on starts to stall. Building a skill is one way to counter that drift. It is what you have instead of working the method out again.

The session logs are how you spot the repetition. Reading back across conversations shows you all the work you have done and how you did it. So make the tool journal, and use the journal to improve the work.

## What to expect

This is about adapting your workflow to what these tools actually do. They are fast, thorough, and predictably wrong in specific ways. A session will produce volume before narrative. It will describe systems instead of walking you through them. It will state numbers it cannot verify. It will organize deliverables around engineering instead of users.

None of that is surprising once you have seen it.

Next: [Source](source.md).

## Prompts

### Hard rule from a repeated correction

Run this the second time you correct the same thing.

```text
I've now corrected this twice in this session: [THE CORRECTION].

Add it to CLAUDE.md as a hard rule, written as a gate rather than an
observation. Something you check against before acting, not advice. Then tell
me where else this wrong assumption might already have propagated: session
logs, memory files, deliverables, research notes. List the files to check.
```

### End-of-session capture

Run this before you close, if you aren't using /summarize.

```text
Write a session file for .sessions/ covering what actually happened, not what
got produced:

- Where did I redirect you, and why?
- Which document answered a question we were chasing somewhere else?
- What correction from today should outlast today?
- What should the next session read first to get moving fastest?

Then two sections:
- Corrections Applied: what was fixed, and what source confirmed the fix
- Corrections Pending: what still needs fixing, and why it wasn't done today

Before you finish, check: did I actually apply every correction identified
today, or did I only write them down?
```
