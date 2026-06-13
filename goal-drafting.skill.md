---
name: goal-drafting
description: "Reference template for writing verifiable finish line conditions for goal-mode writer/checker loops."
version: 1.0.0
category: productivity
platforms: [macos, linux]
metadata:
  hermes:
    tags: [goal, drafting, templates, verification, conditions]
    related_skills: [goal-mode, subagent-driven-development]
---

# Goal-Drafting Template

## Overview

A companion reference for the **goal-mode** skill. Use this when drafting the three-part goal structure (finish line, prove it, show me). Good conditions make the checker's job easy. Bad conditions make the loop burn tokens on ambiguity.

## The Three-Part Shape

```
GOAL: [What to produce — one sentence]

FINISH LINE:
- [Objective condition a stranger could verify]
- [Objective condition a stranger could verify]
- [Objective condition a stranger could verify]

PROVE IT:
- [What the writer must output for the checker to evaluate]
- [What tests to run]
- [What files to read]

SHOW ME:
- [What the final handoff should contain]
- [Open questions or uncertainties]

IF BLOCKED:
- [What to log instead of guessing]
- [When to stop]
```

## Condition Quality Checklist

A good condition passes all of these:

- [ ] A stranger could confirm this from evidence, not opinion
- [ ] It names something specific (not "good", "clean", "proper")
- [ ] It's testable with a tool the checker has (file read, CLI, terminal)
- [ ] It doesn't require human judgment to evaluate
- [ ] Failing it produces an actionable fix (the writer knows what to change)

### Bad vs Good conditions

| Bad | Good |
|-----|------|
| "The code is well-structured" | "All functions under 30 lines, no duplicated logic" |
| "The report is comprehensive" | "All 6 sections from the outline are present and populated" |
| "Write a good commit message" | "Commit message starts with conventional prefix, has a summary line under 72 chars, and describes the change" |
| "The file is well-tested" | "pytest tests/ -q exits with code 0 and shows 'passed' for every test" |
| "Make it production-ready" | "No 'TODO', 'FIXME', or hardcoded secrets in the diff" |
| "The email is professional" | "Subject line is non-empty, body has greeting + closing, no placeholder text" |

### When a condition can't be objective

Some things genuinely can't be checked by a tool (tone, creativity, strategy). **Do not write a goal condition for these.** Instead:

1. Decide if the task belongs in a goal loop at all
2. If yes, make the conditions structural (word count, section headings, presence checks)
3. Flag subjective items as "Human review required: [aspect]" in the SHOW ME section

## Pre-Flight Checklist

Before finalizing a goal, ask yourself:

1. **Can the checker actually confirm this?** If the evidence lives somewhere the checker can't reach (login behind a wall, private API, unreadable file), don't put it in the finish line. Make it a "if blocked" item instead.

2. **Would I trust a "PASS" verdict?** If you can think of a way the output could pass the conditions while still being wrong, the conditions aren't tight enough.

3. **What's the cheapest way this could pass?** Imagine a lazy writer — what would it do to hit every condition with minimum effort? If the result would be garbage, add constraints. (This is where "No placeholders, no TODO, no guessed data" lines go.)

4. **Is "done" actually defined?** If you can't describe what "done" looks like to someone who knows nothing about the task, neither can the checker. Go think more first.

5. **What happens when it fails?** Do you want the writer to retry (try again differently) or escalate (report the gap)? Put that in IF BLOCKED.

## Examples for Common Task Types

### Code / Feature Work

```
GOAL: Implement user role permissions in src/auth/roles.py

FINISH LINE:
- Roles are checked on every protected endpoint
- Admin role can read and write all resources
- Viewer role can only read
- No role can escalate itself
- All existing auth tests still pass
- Role check is a single decorator/function, not duplicated per endpoint

PROVE IT:
- Print output of: pytest tests/auth/test_roles.py -v
- Print role check decorator definition
- Print list of endpoints with role annotation

IF BLOCKED:
- Report which conditions can't be met and why
```

### Content / Writing

```
GOAL: Draft 3 LinkedIn posts from the notes in capture-inbox.md

FINISH LINE:
- Every post has a hook, body, and CTA
- Every post is under 300 words
- Every post contains at least one external source link
- No "TODO" or placeholder text remains
- Posts that reference specific data include the source in the post

PROVE IT:
- Print each post with word count
- Print results of a placeholder search
- Print source links per post

IF BLOCKED:
- Mark missing sources as [Source needed: description]
- Do not invent data or statistics
```

### Research / Analysis

```
GOAL: Compare 5 tools in the brief and recommend one

FINISH LINE:
- Every criterion from the brief is covered in a comparison table
- Every factual claim has a source URL and date
- No blank cells in the table (use "Not found" for unreachable data)
- Recommendation has 2-3 sentence rationale
- Assumptions and gaps are listed separately

PROVE IT:
- Print the comparison table with all cells filled
- Print source URLs for all 5 tools
- Print gaps list

IF BLOCKED:
- Mark "Cannot verify online" for sources behind logins
- Do not invent recommendations or fill gaps with guesses
```

### API / External System

```
GOAL: Create 3 new leads in Monday.com from the CSV data

FINISH LINE:
- All 3 leads exist on Leads board (18412753715)
- Each has Name, Company, Email, Status columns populated
- Status is "New Lead" for all 3
- No duplicate leads created (check by email)

PROVE IT:
- Print Monday.com API response for each creation
- Print verification query showing all 3 exist

IF BLOCKED:
- Report which leads failed and why
- Do not create partial leads
```

## Common Mistakes

### Mistake 1: Vague finish line

```
FINISH LINE: ✓ The report is good
```
The checker has no objective measure. It will guess. Sometimes it guesses "PASS" when the report is trash. Sometimes it guesses "FAIL" and burns more retries.

**Fix:** "The report has all 5 required sections, each section has at least 200 words, every claim has a source link with a retrievable URL."

### Mistake 2: Hiding evidence in files

```
PROVE IT: ✓ (nothing listed — just trust the output)
```
The checker can read files, but it doesn't know which files to read unless you tell it. If the writer doesn't print evidence and you don't tell the checker where to look, the checker has nothing.

**Fix:** "Print: the 5 section headings. Print: word count per section. Print: source URLs."

### Mistake 3: No escape hatch

```
IF BLOCKED: ✓ (omitted)
```
Without an escape hatch, the agent burns retries on anything outside its control — logins, sold-out inventory, private data, human approvals.

**Fix:** "If blocked by something outside your control: log the blocker, mark as 'Needs human review', and move on to the next verifiable condition."

### Mistake 4: Bundled goals

```
GOAL: Research it, write it, format it, and publish it
```
This is four separate finish lines. The checker can't grade them as one condition. Split into sequential goals, each with one verifiable condition.

**Fix:**
```
Run 1 GOAL: Research and write the content
Run 2 GOAL: Format and add citations
Run 3 GOAL: Publish
```

### Mistake 5: Checker can't reach the evidence

```
FINISH LINE: ✓ 10 customers responded to the survey
```
The checker can't talk to customers or read a private survey tool. It can't verify this.

**Fix:** "Print: the survey response count from the API response." — only if the checker has access to the API.

## Goal Critique Prompt

Before starting the expensive loop, ask the writer to critique the goal:

```
Before you start, review this goal and answer:
1. Is every finish line condition verifiable by a tool the checker has access to?
2. Are any conditions impossible to verify (login, private data, human judgment)?
3. Is there a path the writer could take to pass all conditions with low-quality output?
4. Is the "if blocked" section specific enough to prevent guessing?
5. Are there implicit requirements that aren't stated in the conditions?
```

This catches impossible conditions and missing constraints before the first token is spent on writing.
