# An AI tutor that remembers how I learn

This is a Claude project that tutors me through MATU9LB, the third-year Ordinary and Partial Differential Equations module at the University of Stirling. Chats in a Claude project share no memory, so the tutor keeps its memory in files: a learning profile, a progress tracker and dated handovers. Every new chat reads them first and picks up where the last one stopped.

I got 100% on Class Test 1. The Class Test 2 result is due in December. That's one student on one module, so it isn't a controlled study and doesn't prove much on its own. The tutor was already running before that test: the oldest handover in the project is dated 8 October, the day before it. The `ct2-*` files came later, for the second test.

The repo has the write-up, a template you can copy, and real excerpts from the live project.

![The project's context: the claude/ folder the tutor maintains, and the learning profile](docs/img/tutor-files.png)

## The problem

Long tutoring chats drift. They get slower, forget early instructions and start agreeing with me. A fresh chat fixes that but starts from zero. It re-explains things I already know and uses notation I haven't seen yet. It also breaks the rules I corrected the day before.

I wanted fresh chats that act like the same tutor.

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

To set it up, Claude worked in my browser through Claude in Chrome. It pulled the lecture notes and tutorial sheets I had access to on Canvas, and converted the tutorials to Markdown so they read cleanly.

Every new chat reads these, in order:

1. `how-alex-learns.md`, the whole file, hard rules first
2. `ct2-progress.md`
3. the newest `handover-*.md`

Its first message is one line on where we are, then one small step.

The tutor ticks off the progress file after each finished item. At the end of a session it writes a dated handover: what's done, what's in progress, the exact next step, and anything it has prepared, like a mock test with answers.

## The learning profile

`how-alex-learns.md` is the learning profile. The tutor writes it and I correct it. It has:

- the hard rules. Each one went in after a fresh chat broke it and I corrected it, so a lot of them are dated and quote what I said
- a fixed teaching loop: core idea in 2 to 3 lines, one analogy that fits the maths, one tiny worked example, one question of the same shape, then stop and wait
- six numbered lines for every heat-equation question, laid out the way I'll write them in the test
- analogies that landed, e.g. "paint jars": jar *n* holds sin(*nπx/l*), and the coefficient *Bₙ* is how many scoops
- a log of slips I keep making, like dropping a minus when combining terms, or writing u(x,0) on the line where u(x,t) belongs
- a note that I dictate. "cos" turns up as "close" and 48 as 40, and the tutor fixes that itself instead of marking it wrong

Four of the thirteen hard rules, word for word from the live file:

> 1. FIRST MESSAGE of a new chat: one line saying where we are, then ONE tiny step. No re-derivation, no worked example dump, no recap of last session. (12 Nov 12:07: first message re-showed a 4-line derivation plus a new question; he said "you've went too fast, I don't think you really read how Alex learns".)

> 3. SHORT. Under about 8 lines of prose per message. One idea. He said "there's so much text on the screen, I'm losing focus" and "you've sort of said too much yap again".

> 11. NO REDOING whole questions. Redoing becomes memory, not learning. Fixing a single line inside an attempt is fine; for practice always give a FRESH question.

> 13. (13 Nov) Don't show a chart that differs from what he should draw. The chart tool joins points with straight lines; a 5-point chart then "draw it smooth on paper" read to him as the tutor being wrong. Use many points (21) or no chart.

All thirteen are in [examples/hard-rules.md](examples/hard-rules.md).

## Why I think it works

A new chat starts clean, and the files turn it back into the same tutor. The bigger win is that I only have to correct something once. It gets written down with the date and my words, and every chat after that reads it.

It also marks wrong answers like an exam would: the first error, what it costs, and no quiet fix. And with the progress file I can see what's left and roughly how long it'll take, so I'm not guessing.

## What I'd change

- Share the profile across modules. Each module has its own project, but most of the hard rules are about how I learn, so they'd carry over. [template/](template/) is the start of that.
- Track results per module, so this rests on more than one test.

## Use it yourself

[template/](template/) has a starter version: project instructions, an empty learning profile with the same sections, a progress tracker and a handover format. Make a Claude project, add your course materials, paste in the instructions, and let the tutor fill in the rest as you correct it.

## What's not here

The lecture notes and tutorial sheets belong to the University of Stirling, so they aren't in this repo. Everything in [examples/](examples/) was written by the tutor or by me.

## Licence

The template is MIT-licensed. The images and write-up are © Alex Parszewski.

## Also

- [How I work with AI](https://parszalex.github.io/ai-study-system/): model choices and cost, plus my other projects.
- Alex Parszewski, Computing Science and Mathematics, University of Stirling, graduating 2028.
