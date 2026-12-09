---
name: review-loop
description: Review-amend loop on the FINAL deliverable of a task (a document, plan, implementation/diff, whatever the work produced) using the built-in advisor() tool. Review, amend, re-review until the advisor approves or the round budget (default 5, or the number given) runs out; escalate to the user if medium-or-higher concerns remain. Use only when the user asks for /review-loop (/review-loop:review-loop as a plugin) or explicitly asks for an advisor review loop on a result.
argument-hint: "[rounds] [task or command to run first]"
---

# review-loop

Arguments: `$ARGUMENTS`

## 0. Parse arguments

- If the **first token** of the arguments is a positive integer, it is `MAX_ROUNDS`. Strip it off.
- If the first token is an integer but not positive (e.g. `0`, `-2`), tell the user it is invalid and stop.
- Otherwise `MAX_ROUNDS = 5`.
- Whatever remains is `TASK` (may be empty).
- Reviewer: the built-in **`advisor()`** tool (no parameters; it sees the whole conversation and uses the session's configured advisor model). If `advisor()` is not available in this session, stop and tell the user.

## 1. Get the deliverable

The review target is always the **final output of the work**, never the review-loop prompt text itself.

- **`TASK` non-empty** (wrapper mode): do the task / run the command to completion first, exactly as you would without this skill. If `TASK` starts with `/name`, invoke it via the Skill tool; if that command is not model-invocable, tell the user to run it themselves and then run `/review-loop:review-loop [N]` (or `/review-loop [N]` if installed as a user skill). Only once it has produced its final output, continue to step 2.
- **`TASK` empty** (after-the-fact mode): the target is the most recent deliverable already produced in this conversation (by the previous command, skill, or task).

Make it durable and concrete before any review:

| Kind | What to pin down |
|---|---|
| Files written/edited | the absolute paths (plus `git diff` of them if in a repo) |
| Implementation in a repo | the repo path, the diff (uncommitted or range), and the test/build result |
| Plan / doc / answer that exists only in chat | write it verbatim to `<scratchpad>/review-loop/deliverable.md` (scratchpad = the session temp dir, or the system temp dir if none); that file is now the source of truth |
| Artifact / Claude Doc | its local source file or URL |

If you cannot identify the deliverable or the original requirements unambiguously, ask the user (AskUserQuestion) before spending any round.

## 2. Round loop

`round = 1`. Repeat while `round <= MAX_ROUNDS`:

### 2a. Review (one round = one `advisor()` call)

Only an `advisor()` call preceded by a `review-loop round k/N` request counts as a round; advisor calls made while running TASK or while stuck mid-amend do not.

**Required first step of every round, including round 1:** `advisor()` cannot open files — it sees only the transcript. Immediately before each call, Read the current deliverable in full (or show the full diff plus the touched sections), even if it was shown earlier. If it is too large to show whole, the request must state which parts were shown and which were not.

`advisor()` takes no arguments. Right after showing the content, put the review request into the conversation as a short message:

```
review-loop round <k>/<MAX_ROUNDS>.
Deliverable: <paths>, content shown just above [parts not shown: …].
Requirements: <the user's original request, quoted>.
[Round 2+: changes since last round — C1 FIXED: …; C2 DISPUTED: <evidence>]
Advisor: review the deliverable (not this prompt) against the requirements and for correctness.
Reply exactly in this format:
VERDICT: APPROVE | REVISE
CONCERNS:
- id: C1 | severity: critical|high|medium|low | location: … | issue: … | fix: …
(CONCERNS: none)
For round 2+, first mark each previous concern RESOLVED or STILL OPEN.
APPROVE only if no concern is medium or higher.
```

Do not add your own assessment of the work's quality to this message. Then call `advisor()`.

Never guess or write the verdict yourself. If the advisor's reply is not in the format, extract the verdict and concerns from it faithfully; if severities are missing or unclear, treat unclear concerns as `medium`. With no explicit verdict, derive it: any medium+ (or unclear-severity) concern → REVISE; APPROVE only if the reply raises no open objection.

Severity scale (include it in the request if helpful):
- critical: wrong/unsafe in a way that breaks the goal or causes harm/data loss
- high: a requirement is not met, or a real bug/incorrect claim
- medium: a meaningful gap or risk the user would want fixed before relying on it
- low: nit, polish, optional improvement

### 2b. Decide

Apply the rule yourself from the advisor's severities. **You may not downgrade a severity yourself**; disagreement goes back to the advisor as DISPUTED (with evidence) in the next round.

Normalize first: APPROVE with any medium+ concern counts as REVISE.

- **APPROVE** → stop → step 3 (outcome: APPROVED).
- **REVISE and `round < MAX_ROUNDS`** → amend (2c), `round += 1`, continue.
- **REVISE and `round == MAX_ROUNDS`** (budget exhausted):
  - all open concerns are **low** → finish (outcome: DONE WITH LOW CONCERNS).
  - any open concern is **medium or higher** → **ESCALATE** (outcome: ESCALATED). Do not amend further, do not declare the work done.

### 2c. Amend

- Fix every critical/high/medium concern on the actual deliverable (edit the files / plan file / artifact). Fix low ones when cheap and safe.
- If you believe a concern is wrong, mark it DISPUTED with evidence for the next round instead of ignoring it.
- For implementations, re-run the relevant tests/build after amending; the result goes into the next round's request.
- Keep a change log per round (concern id → what changed).

## 3. Final report (to the user, in the user's language)

- Outcome: **APPROVED** / **DONE WITH LOW CONCERNS** / **ESCALATED**
- Rounds used: `k / MAX_ROUNDS` (reviewer: built-in advisor)
- Per round: verdict + concern counts by severity
- What was amended (short, by concern)
- Remaining low concerns (if any)
- Where the final deliverable is (paths / link); for a chat-only plan, show the final version

**On ESCALATED**, lead with it. List every open medium+ concern with severity, location, the advisor's issue and suggested fix, and any DISPUTED reasoning. Then ask the user how to proceed (AskUserQuestion), e.g.: run N more rounds / accept as is / decide per concern / stop. Do not commit, publish, ship, or otherwise act on the deliverable as if it passed until the user answers.
