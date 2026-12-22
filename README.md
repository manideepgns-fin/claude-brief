# Brief

An output style for [Claude Code](https://code.claude.com). With Brief on, Claude replies in this order:

1. **Answer:** the result, in one or two sentences.
2. **Needs you:** the decisions only you can make, each with a recommendation and a deadline, soonest first.
3. **Status:** one short table.
4. **Details:** the path of a file that holds the evidence (commands, output, hashes, links).

Short questions get short answers: 2 to 5 plain lines, with no headings. A small table or diagram comes in only when there is something to compare or trace.

## Install

In Claude Code, run:

```
/plugin marketplace add manideepgns-fin/claude-brief
/plugin install brief@manideepgns-brief
```

Then turn it on: run `/config`, open **Output style** and pick **Brief**. You can also set it in `~/.claude/settings.json`:

```json
{ "outputStyle": "brief:Brief" }
```

Claude Code reads the style when a session starts, so restart open sessions.

## What a reply looks like

These are examples, not real output.

A report with decisions:

> **Answer.** The login bug is fixed. The session cookie expired one hour early because of a time-zone slip. All 212 tests pass.
>
> **Needs you.**
> 1. Merge PR #81 before Friday's release. I recommend merge.
> 2. Tell the 40 users who were logged out: an in-app note or an email. I recommend the in-app note.
>
> **Status.**
>
> | Item | State |
> |---|---|
> | Fix | Done and tested |
> | Old sessions | End on their own within 24 hours |
>
> **Details.** `/tmp/claude/2026-12-16-login-bug.md`

A quick question:

> **You:** is the staging deploy done?
>
> **Claude:** Yes. It finished at 14:02, and the health check passes. Nothing needs you.

## Why

Recent Claude models do thorough work and like to show all of it: many tables, commit hashes and a narration of each step. The decision you must make often sits at the bottom. An output style goes into the system prompt, so it shapes every reply from the start of a session.

Brief keeps the full proof, but in a file. The chat names the proof in one line.

## How it was tested

The replies were written by Claude Opus 5.5 (rounds 1 to 4) and Opus 5.6 (round 5), and graded blind by a separate Claude model. The grader saw only the reply and the raw findings. It counted the must-know items present, every wrong or invented fact, and how fast a reader finds what to decide.

| Round | What was compared | Result |
|---|---|---|
| 1 | Brief, the built-in Concise style, 4 community styles and no style. Same findings, 14 replies. | Brief ranked 1st and 2nd. The other styles gave 1,000 to 1,500 words, against about 600 for Brief. |
| 2 and 3 | Brief versions against each other, 70 replies on 3 kinds of reply | Each fix was kept only if it won the blind grade |
| 4 | Version 1.0.0 against the one before it, 40 replies on 4 kinds of reply: a big report, a greeting, a quick question and a coding-task report | Version 1.0.0: fewer wrong facts (9 against 15), the right length in 20 of 20 replies (against 13), readability 8.0 against 7.2 |
| 5 | Version 1.1.0 (this one) against 1.0.0, 50 replies on the same 4 kinds and a question that compares three options | About even overall: readability 7.9 against 7.6, wrong facts 7 against 8, must-know items 95% against 98%. On the comparison question, 1.1.0 is clearly better: readability 8.8 against 7.2, and all five top places |

The test inputs came from one person's real work, so they are not public. The test replies were written without tools, so the tests do not cover a session that is still at work.

## Turn it off

Run `/config` and pick the default output style. To remove the plugin:

```
/plugin uninstall brief@manideepgns-brief
```

## What it does not change

Brief sets `keep-coding-instructions: true`, so Claude Code keeps its own instructions for coding. Brief changes only how Claude writes to you. If you ask for detail, a hash, a path or a command, Claude gives it in full.

## License

MIT
