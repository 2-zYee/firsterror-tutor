# FirstError Tutor

**Your first error shouldn't be your last lesson.**

An AI tutor for absolute-beginner Python students — the ones who quit when the screen fills with red text they can't read.

Built for **ForgeHacks December 2026** (AI + Education track).

## The problem

Every beginner Python course loses students at the same moment: the first traceback. Error messages are written for experienced programmers, not for someone in week two. A missing colon produces `SyntaxError: expected ':'`, and a new student reads it as "I'm not cut out for this."

## What it does

1. **Paste-your-error analyzer** — Paste Python code and/or a traceback. An in-browser classifier scores 14 common beginner error types (missing colon/bracket/quote, indentation, NameError, TypeError str+int, ValueError from `int()`, IndexError, KeyError, ZeroDivisionError, AttributeError, ModuleNotFoundError, `=` vs `==`, and more), reports its confidence, points at the exact line, and explains *what happened* and *why* in zero-basics plain English with a minimal fixed example. Six one-click samples make it demoable in seconds.
2. **Adaptive micro-quizzes** — After each explanation, a 3-question quiz on that concept. A knowledge-tracing model keeps a per-concept mastery score, adapts difficulty, and recommends what to learn next.
3. **Boundary Lab** — Eight interactive drills on condition edge cases (e.g. `0 < w <= 1` → Light, `1 < w <= 5` → Heavy, else Invalid) — the single most common beginner exam trap — with instant feedback.
4. **Study-plan generator** — Pick an exam date and rate your confidence per topic; get a day-by-day plan prioritized by weakest mastery and lowest confidence.

## How the AI works

- **Error classification**: pattern + keyword scoring over traceback text and source code, entirely client-side — no API keys, no network calls, works offline in a classroom.
- **Knowledge tracing**: a lightweight Bayesian-style mastery update per concept drives quiz difficulty and next-topic recommendation.
- **Adaptive planning**: the study plan ranks topics by mastery gap and self-reported confidence.

## Run it

Open `index.html` in any browser. That's it — one self-contained file.

Live demo: https://2-zyee.github.io/firsterror-tutor/

## Built with

HTML/CSS/JavaScript, no dependencies. Developed with AI assistance (Muse) during ForgeHacks December 2026; the project itself is an original build for this hackathon.

## License

MIT
