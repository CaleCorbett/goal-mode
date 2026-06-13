---
name: goal-mode
description: "Writer/checker verification loop with activation gates — only runs when the task needs verification and supports it."
version: 1.0.0
category: productivity
platforms: [macos, linux]
metadata:
  hermes:
    tags: [goal, verification, writer-checker, loop, cron, automation]
    related_skills: [goal-drafting, subagent-driven-development]
---

# Goal Mode — Writer/Checker Verification Loop

## Overview

Run a task with a separate writer and checker. The writer produces output. The checker verifies it against explicit conditions. If the checker fails, the writer iterates. If blocked, it reports honestly.

**Core principle:** The model that produces the output should not be the same instance that decides it's done.

## ⚠️ ACTIVATION GATE — Do NOT enter the loop unless ALL of these pass

Before entering the loop, check every criterion. If ANY fails, execute once and deliver normally — no loop.

| # | Criterion | Pass if... | Skip if... |
|---|-----------|-----------|------------|
| 1 | **Persistent side effect** | Output writes to code, Notion, API, file, DB, or triggers an action | Output is an answer, summary, or info displayed to the user only |
| 2 | **Objectively verifiable** | "Done" can be checked with a test, tool call, or file read | "Done" is a feeling (quality, tone, "good enough") |
| 3 | **Error cost > token cost** | Undetected failure would be expensive (bad code shipped, wrong data written, wrong API called) | Being wrong costs nothing (opinion, draft, exploration) |
| 4 | **Worth the overhead** | Task would take 5+ minutes without a loop | Task is a one-shot that finishes in a single response |

**Concrete skip list (never enter the loop for these):**
- Answering questions about a codebase, concept, or document
- Summarizing content
- Writing exploratory drafts or brainstorming
- Morning briefings, signal pulses, any informational cron delivery
- Any task where the deliverable is text displayed to the user AND nothing else
- Any task you estimate will take less than 2 response turns

## How the Loop Works

```
[Draft Goal] → [Spool Writer] → [Collect Output] → [Check Output]
                                                        ↓
                                              ┌───────────────────┐
                                              │  Verdict?          │
                                              ├─────────┬─────────┤
                                              │  PASS   │  FAIL   │
                                              └────┬────┴────┬────┘
                                                   ↓         ↓
                                            [Report Done]  [Retry < 3?]
                                                               ↓
                                                     ┌────┐    ┌────┐
                                                     │YES │    │ NO │
                                                     └─┬──┘    └─┬──┘
                                                       ↓         ↓
                                               [Writer fix]  [Report Gap]
```

### Step 1: Draft the Goal (three-part format)

Use the **goal-drafting** skill for the template. The goal must contain:

```
GOAL: [What to produce]

FINISH LINE: [Verifiable conditions that prove it's done]
- Condition 1
- Condition 2

PROVE IT: [Evidence the checker must see — printed output, test results, file reads]
- Evidence 1

SHOW ME: [What to report back]
- Summary

IF BLOCKED: [What to do when stuck]
- Report gap honestly. Do not guess.
```

### Step 2: Spawn the Writer Subagent

Use `delegate_task` with the full goal + all necessary context:

```python
delegate_task(
    goal="[The GOAL from above]",
    context="""[Full context: file paths, conventions, constraints, the FINISH LINE conditions]""",
    toolsets=['terminal', 'file']  # or whatever the task needs
)
```

**Important:** Put the finish line conditions in the WRITER's context too — the writer needs to know what "done" means. Don't hide the finish line from the writer.

### Step 3: Collect the Output

Wait for the writer to finish. Extract:
- What was produced (files, test results, API calls made)
- Evidence the writer claims supports the finish line conditions
- Any blocked items the writer flagged

### Step 4: Spawn the Checker Subagent

Use `delegate_task` with only the finish line conditions + ability to inspect:

```python
delegate_task(
    goal="""Verify these conditions against the output:
    {paste finish line conditions here}
    
    Return a JSON verdict:
    {
      "verdict": "PASS" | "FAIL" | "BLOCKED",
      "evidence": ["specific verified evidence items"],
      "failures": ["specific condition not met"],
      "confidence": 0.0-1.0,
      "feedback": "what the writer should fix"
    }
    
    If confidence < 0.7, verdict must not be PASS.
    If blocked by something outside your reach, verdict is BLOCKED, not FAIL.
    """,
    context="""[Paths to inspect, tests to run, files to read.
    The checker can use read_file, terminal, search_files to verify.]""",
    toolsets=['terminal', 'file']
)
```

**Key design rules:**
1. **Writer and checker must be separate `delegate_task` calls** — different model instances, different contexts. They cannot share a context or collude on what "done" means.
2. **Use different model families** for writer and checker when possible (research shows ~25% score inflation when same model evaluates itself).
3. **The checker must use structured output** (JSON schema) — this alone reduced false positives from 5% to 0.3% in production at Uber.
4. **The checker must have tool access** — reading files, running tests, searching. This is our advantage over the Claude Code / Codex pattern where the checker can only read conversation text.

### Step 5: Evaluate the Verdict

| Verdict | Action |
|---------|--------|
| **PASS** | Deliver the result to the user with evidence. Done. |
| **FAIL** | If retries < 3: pass the checker's `feedback` to a new writer subagent and loop. If retries >= 3: report the gap to the user — "Exceeded max retries. Checker found: {failures}. Output so far: {summary}" |
| **BLOCKED** | Report the gap to the user — "Blocked on: {reason}. Cannot verify: {conditions}. Output: {summary}" |

**Retry rules:**
- Hard max of **3 retries** per goal. Never exceed this.
- Each retry passes the previous checker's feedback to the new writer.
- After retry 3, always report the gap. Do not loop again.
- If the checker's confidence is < 0.7 and verdict is PASS, treat as FAIL anyway.

### Step 6: Report Back

Always report:
1. What was produced
2. What was verified (with evidence)
3. What was blocked or unverified
4. Retries consumed / total allowed

## Cron Integration Pattern

### When to apply verification to cron jobs

Only cron jobs with **persistent side effects** qualify:
- Writing to Notion, Airtable, Monday.com, or any external system
- Triggering API calls or webhooks
- Committing or pushing code
- Creating/modifying files that downstream processes depend on

**Never apply to informational cron jobs:**
- Morning briefings
- Signal pulses
- Status checks
- Digest emails (unless they trigger downstream actions)

### How to add verification to a cron job

**Option A: Verification is part of the cron prompt** (simplest)

Include the finish line conditions in the cron prompt itself. The job runs one agent session that includes the verification as a step. The prompt says "Produce X, then verify Y. If verification fails, fix and re-check. Max 3 attempts."

```yaml
prompt: |
  GOAL: Write the ops radar digest to Notion.
  
  FINISH LINE:
  - All 5 signal categories are covered
  - Every section has at least 3 items or explicitly says "No new signals"
  - The Notion page was actually created (verify by checking its URL)
  
  PROVE IT:
  - Print the 5 section headings
  - Print "No new signals" for empty sections
  - Print the Notion page URL and verify it exists
  
  IF BLOCKED:
  - Report the gap. Do not write empty sections or invent signals.
  
  MAX RETRIES: 3 (if verification fails, fix and retry)
```

**Option B: Separate verification job via `context_from`** (cleaner separation)

Create two cron jobs:
1. **Main job** — does the work, reports output
2. **Verification job** — reads main job's output via `context_from`, runs checker, only delivers to user if checker passes

This keeps writer and checker in completely separate sessions.

```bash
# Create main job
hermes cron create "0 8 * * 1-5" \
  --prompt "Produce the ops radar digest..." \
  --name "ops-radar-writer"

# Get job_id from output, then:
hermes cron create "0 8 * * 1-5" \
  --context_from <writer_job_id> \
  --prompt "Verify the output above meets: [conditions]. Only deliver to user if PASS." \
  --name "ops-radar-checker"
```

### Cron safeguard rules

| Rule | Why |
|------|-----|
| Verification timeout < main job timeout | Don't let verification block the whole pipeline |
| Max 3 retries, hard stop | Prevent infinite loops that burn tokens overnight |
| Escalation path for blocked items | If checker is blocked, deliver to user flagged as "unverified" |
| Skip verification for informational jobs | Morning briefs, pulses, status checks — no side effects, no loop |

## When to Use Goal Mode vs Normal Execution

### Use goal mode when:
- Writing code that will be deployed
- Writing to a live system (Notion DB, API, Monday.com board)
- Creating reports that others will act on
- The cost of undetected failure is high
- You can write objective finish line conditions

### Use normal execution when:
- Answering questions
- Summarizing content
- Drafting ideas
- Exploring a topic
- The output is info for the user's eyes only
- "Done" is a subjective judgment (tone, quality, creativity)
- The task is trivially short (<2 turns)

## Known Failure Modes (Built-in Mitigations)

| Failure | Mitigation |
|---------|-----------|
| Checker false positive (misses errors) | Different model families for writer vs checker |
| Checker false negative (rejects good work) | Structured JSON output + specific feedback, not feelings |
| Checker verbosity bias (prefers longer output) | Include length constraints in finish line conditions |
| Loop instability (endless retries) | Hard cap of 3 retries, then escalate |
| Blocked item (requires human judgment) | Must report "Cannot verify" — not allowed to guess |
| Checker fails to read evidence | Checker has full tool access (files, terminal, search) — not limited to conversation text |

## Examples

### Code change with verification

```
GOAL: Fix the login bug in src/auth.py — users with expired tokens get a 500 error instead of a 401 redirect.

FINISH LINE:
- Expired token returns HTTP 401, not 500
- Valid token still returns HTTP 200
- Exception handling covers malformed tokens (no crash)
- All existing auth tests still pass

PROVE IT:
- Print: pytest tests/test_auth.py -v output showing all tests passing
- Print: curl response codes for expired/valid/malformed tokens

SHOW ME:
- Diff of changed files
- Test output

IF BLOCKED:
- Report what you can't reproduce
```

### Notion write with verification

```
GOAL: Create a new Notion page in the "Weekly Signals" database with this week's findings.

FINISH LINE:
- Page exists in the correct database
- All 5 required properties are populated
- Content has no "TODO" or placeholder text
- Page URL is captured and returned

PROVE IT:
- Print the Notion page URL
- Print verification of each property
- Print: "No placeholders found" or list them

IF BLOCKED:
- Report what couldn't be written
```

## Remember

```
Activation gate first — skip if info-only
Separate writer and checker (different delegate_task calls)
Structured output from checker (JSON schema)
Max 3 retries, then escalate
Blocked is valid output — don't guess
Different model families for writer vs checker
Check the evidence, don't take the writer's word
```
