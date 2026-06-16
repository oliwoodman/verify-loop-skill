# Verify Loop

A Claude skill that runs a **supervised, self-verifying loop** on a coding task — instead of you hand-prompting every step.

Works in **Claude Code** and **Claude on the web** (claude.ai).

> Everyone's saying "stop prompting, start writing loops." They're right — but the loop is the easy part. A loop with nothing checking its work is just the agent confidently agreeing with itself twenty times in a row. This skill is the loop done properly: the part that actually matters is **verification**.

---

## What's a skill?

A skill is a small set of instructions you hand to Claude — a job description for one specific task. You install it once, trigger it with a phrase, and Claude knows how to handle that job from then on.

This skill teaches Claude how to run a verification loop: you give it a goal, and it works one task at a time, checking each change for real before moving to the next.

---

## What it does

You give it a goal. It then:

- **Pins down "done"** — turns your request into a concrete, checkable outcome, and finds the strongest way to verify it.
- **Works one task per lap** — smallest next step from a progress checklist it keeps on disk (`GOAL.md` + `PROGRESS.md`), so its memory survives a fresh context and the git history stays clean.
- **Verifies for real** — after each change it actually runs the thing (starts the app and drives the flow, or runs the tests), with the check done by a **separate perspective** so the agent isn't grading its own homework. This is the step that 2–3×'s the quality.
- **Commits on green** — one task, one commit, only when it's observed working.
- **Stops itself** — max iterations, a no-progress detector, and green-commits-only. The same error three times means stop and get a human.

It runs **supervised by default**: it does a task, verifies, commits, then checks in — so you can't accidentally let it grind the wrong direction for an hour. When you trust the goal and the verification is solid, you can tell it to run unattended with an iteration cap.

---

## The one rule

Nothing is "done" until it's been verified — *observed* working, not assumed from a diff that compiles. A loop is only as good as the thing that can tell it "no."

---

## Install it (no terminal needed)

Easiest way — let Claude install it. Open a new chat in Claude Code or at claude.ai and paste:

```
Please install this Claude skill for me. The SKILL.md file lives in this GitHub repo:
https://github.com/oliwoodman/verify-loop-skill

Grab it and drop it into my .claude/skills/verify-loop/ folder (or ~/.claude/skills/ so it
works on every project). Then tell me how to start a loop — I'll give you a goal to run it on.
```

Prefer to do it by hand? Drop [`SKILL.md`](./SKILL.md) into `.claude/skills/verify-loop/` in your project (or `~/.claude/skills/verify-loop/` to use it everywhere).

---

## How to use it

Once installed, kick off a loop with a goal:

```
verify loop: get the signup flow working end to end
```

It'll pin down what "done" means, work the first task, verify it, commit, and check in before the next one. To run it unattended once you trust it:

```
verify loop, run unattended, max 20 iterations: <goal>
```

---

## Where it comes from

Built on the loop-engineering ideas of [Boris Cherny](https://officechai.com/ai/i-now-just-write-loops-to-prompt-claude-code-claude-code-creator-boris-cherny/) (head of Claude Code) and [Peter Steinberger](https://x.com/steipete/status/2063697162748260627), and the Ralph-loop pattern. This is a packaging of the part they say actually matters: verification.

---

## License

MIT — use it, fork it, change it.
