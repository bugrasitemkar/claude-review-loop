# review-loop

**Don't stop at the first draft.** review-loop makes Claude Code put its final deliverable (a document, a plan, a diff) in front of its built-in advisor, fix what the advisor finds, and ask again. The loop ends when the advisor approves or the round budget runs out.

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
![Claude Code plugin](https://img.shields.io/badge/Claude%20Code-plugin-orange)

```
 task ──▶ final deliverable ──▶ advisor() review ──▶ APPROVE ──▶ done
                 ▲                     │
                 └──── amend ◀──── REVISE (round < N)
                                       │
                         round == N ───┴──▶ only low concerns? done : ESCALATE to you
```

## How it works

- **One reviewer, one rule.** Each round is one call to Claude Code's built-in `advisor()` tool. It sees the whole conversation and answers `APPROVE` or `REVISE`, with concerns rated `critical`, `high`, `medium` or `low`. Any concern of medium or higher means `REVISE`.
- **It reviews the work itself.** The target is the final output: files and their diff, a plan written to a file, an artifact. Before every round Claude shows the current deliverable in full, because the advisor cannot open files.
- **Claude can't overrule the reviewer.** Claude may not lower a severity. If it thinks a concern is wrong, it marks it `DISPUTED`, gives evidence and lets the advisor decide in the next round.
- **There are three outcomes:**
  - **APPROVED**: the advisor approved.
  - **DONE WITH LOW CONCERNS**: the rounds ran out and only low concerns are open.
  - **ESCALATED**: the rounds ran out and medium-or-higher concerns are still open. Claude stops, lists them and asks you how to go on. It does not commit, publish or ship in the meantime.

## Requirements

- **Claude Code**, with the built-in **`advisor()` tool** available in the session. If it isn't, the skill stops and tells you.

## Install

Inside Claude Code:

```
/plugin marketplace add bugrasitemkar/claude-review-loop
/plugin install review-loop@claude-review-loop
```

From a local clone instead:

```
/plugin marketplace add /path/to/claude-review-loop
/plugin install review-loop@claude-review-loop
```

Or load it for a single session without installing:

```bash
claude --plugin-dir /path/to/claude-review-loop
```

## Usage

```
/review-loop:review-loop [rounds] [task or command to run first]
```

- `rounds` is optional; the default is **5**.
- **Wrapper mode:** give a task (or a `/command`). Claude finishes it first, then loops on what it produced.

  ```
  /review-loop:review-loop 3 write a migration plan for moving the jobs table to Postgres
  ```

- **After-the-fact mode:** give no task. Claude loops on the most recent deliverable in the conversation.

  ```
  /review-loop:review-loop
  /review-loop:review-loop 2
  ```

The skill runs only when you ask for it, by the command or by asking for an advisor review loop. Claude doesn't start it on its own.

At the end Claude reports the outcome, the rounds used, each round's verdict and concern counts, what changed, any low concerns still open, and where the final deliverable is.

## License

[MIT](LICENSE)
