# An AI tutor that remembers how I learn

A Claude project that tutors me through a third-year maths module (MATU9LB, Ordinary and Partial Differential Equations, University of Stirling). Chats in a Claude project share no memory, so the tutor keeps its own memory as files: a learning profile, a progress tracker and dated handovers. Every new chat reads them first and carries on from where the last one stopped.

**Result:** 100% on Class Test 1. The Class Test 2 result is due in December. This is one student and one module, so it isn't a controlled study.

This repo has the write-up, a reusable template, and real excerpts from the live project.

![The project's context: the claude/ folder the tutor maintains, and the learning profile](docs/img/tutor-files.png)

## The problem

A long tutoring chat drifts. It gets slower, forgets early instructions, and starts agreeing with me. A fresh chat fixes that but starts from zero: it re-explains things I already know, uses notation I haven't seen yet, and breaks the same rules I corrected yesterday.

I wanted fresh chats that behave like the same tutor.

## How it works

```
MATU9LB (Claude project)
├── Project instructions          # how to teach me, written at the start of term
├── MATU9LB (folder linked from my PC)
├── claude/                       # written and maintained by the tutor itself
│   ├── how-alex-learns.md        # learning profile, 8.1 kB, read first
│   ├── ct2-progress.md           # progress tracker, updated after each item
│   ├── ct2-scope-and-plan.md     # what Class Test 2 covers and the plan
│   ├── handover-2026-10-08.md    # where the last session stopped
│   ├── handover-2026-11-13.md
│   └── project-instructions-ct2.md
├── 3 lecture-note PDFs
└── 3 tutorial PDFs, plus a Markdown version of each
```

**Setup.** Claude, working in my browser through Claude in Chrome, gathered the lecture notes and tutorial sheets I had access to on Canvas and converted the tutorials to Markdown so they read cleanly.

**Session start.** Every new chat reads, in order:

1. `how-alex-learns.md`, the whole file, hard rules first
2. `ct2-progress.md`
3. the newest `handover-*.md`

Its first message is one line saying where we are, then one small step.

**Session end.** The tutor ticks off the progress file after each finished item and writes a dated handover with what's done, what's in progress, the exact next step, and anything it has prepared, such as a mock test with its answers.

## The learning profile

`how-alex-learns.md` is titled "How to tutor Alex (the method that got 100/100 on CT1)". The tutor keeps it, I correct it. It holds:

- **Hard rules.** Each one was added when a fresh chat broke it and I corrected it, so many are dated and quote what I said.
- **A fixed teaching loop:** core idea in 2 to 3 lines, one analogy that matches the maths, one tiny worked example, then one question of the same shape. Stop and wait.
- **An exam layout:** six numbered lines for every heat-equation question, written the way I will write them in the test.
- **Analogies that landed:** for example "paint jars": jar *n* holds sin(*nπx/l*), and the coefficient *Bₙ* is how many scoops.
- **A log of my recurring slips,** such as dropping a minus when combining terms, or writing u(x,0) on the line where u(x,t) belongs.
- **A speech-to-text note.** I dictate, so "cos" arrives as "close" and 48 as 40. The tutor corrects for that and doesn't mark it as a mistake.

Four of the thirteen hard rules, word for word from the live file:

> 1. FIRST MESSAGE of a new chat: one line saying where we are, then ONE tiny step. No re-derivation, no worked example dump, no recap of last session. (12 Nov 12:07: first message re-showed a 4-line derivation plus a new question; he said "you've went too fast, I don't think you really read how Alex learns".)

> 3. SHORT. Under about 8 lines of prose per message. One idea. He said "there's so much text on the screen, I'm losing focus" and "you've sort of said too much yap again".

> 11. NO REDOING whole questions. Redoing becomes memory, not learning. Fixing a single line inside an attempt is fine; for practice always give a FRESH question.

> 13. (13 Nov) Don't show a chart that differs from what he should draw. The chart tool joins points with straight lines; a 5-point chart then "draw it smooth on paper" read to him as the tutor being wrong. Use many points (21) or no chart.

All thirteen are in [examples/hard-rules.md](examples/hard-rules.md).

## Why it works (my reading)

- **The tutor's memory lives in files.** A new chat starts clean, and the files make it the same tutor.
- **Corrections compound.** A rule I state once gets written down with the date and my words, so I don't have to correct the same thing twice. Each rule means one less thing I have to correct by hand.
- **The tutor is held to exam conditions.** Wrong answers get marked like an exam: the first error, what it costs, and no silent fix.
- **The progress file stops me guessing.** I can see what's left and roughly how long it'll take.

## What I'd change

- Share the profile across modules. Each module has its own project, but most of the hard rules are about how I learn, so they carry over. [template/](template/) is the start of that.
- Track results per module, so the claim rests on more than one test.

## Use it yourself

[template/](template/) has a starter version: project instructions, an empty learning profile with the same sections, a progress tracker and a handover format. Create a Claude project, add your course materials, paste in the instructions, and let the tutor fill in the rest as you correct it.

## Licence

The template is MIT-licensed. The images and write-up are © Alex Parszewski.

## What's not here

The lecture notes and tutorial sheets belong to the University of Stirling, so they aren't in this repo. Everything in [examples/](examples/) was written by the tutor or by me.

## Also

- [How I work with AI](https://parszalex.github.io/ai-study-system/): model choices, cost and the other projects.
- Built by Alex Parszewski, Computing Science and Mathematics, University of Stirling, graduating 2028.
