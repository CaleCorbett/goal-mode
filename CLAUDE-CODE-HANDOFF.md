# Goal Mode — Claude Code Conversion Handoff

This repo contains two skills for AI agents that implement a writer/checker verification loop. Below are all known approaches for loading these into Claude Code. Pick whichever fits your setup.

## The Two Skills

### 1. goal-mode (the engine)
Writer/checker verification loop with activation gates. The writer produces output, a separate checker verifies against explicit conditions, and the loop iterates (max 3 retries) or escalates. Activation gates prevent the loop from running on info-only tasks (answers, summaries, briefs).

**Key design:**
- Writer and checker are separate model instances (different model families preferred — research shows ~25% score inflation when same model evaluates itself)
- Checker returns structured JSON verdict (reduces false positives from 5% → 0.3% in production)
- Checker has tool access (can read files, run tests, search) — not limited to conversation text
- Hard max 3 retries, then escalate with flagged gaps
- Confidence < 0.7 = automatic fail even if verdict is PASS

### 2. goal-drafting (the template)
Reference template for writing verifiable finish line conditions. Three-part shape (finish line, prove it, show me), bad vs good condition examples, pre-flight checklist, task-specific examples for code/content/research/API work.

---

## Option A: CLAUDE.md (simplest, single file)

Add to your project's `CLAUDE.md`. Claude reads this at session start. Best for a single project that needs the pattern.

```markdown
# Goal Mode — Writer/Checker Verification

When a task needs verification, use this pattern:

1. **Activation gate** — only enter the loop if:
   - Output writes to a persistent system (code, API, Notion, file, DB)
   - "Done" is objectively verifiable (test passes, section exists, URL validates)
   - Undetected failure would be expensive
   - Task takes 5+ minutes without a loop
   - Skip if: answering questions, summarizing, drafting, info-only tasks

2. **Draft the goal** using this shape:
   ```
   GOAL: [what to produce]
   FINISH LINE:
   - [verifiable condition]
   - [verifiable condition]
   PROVE IT:
   - [evidence to print or test to run]
   SHOW ME:
   - [final handoff]
   IF BLOCKED:
   - [what to do when stuck — do not guess]
   ```

3. **Run writer** — produce the output
4. **Run checker** — verify against finish line. Use a separate model if possible.
5. **Evaluate** — PASS → deliver. FAIL < 3 retries → fix and re-check. FAIL ≥ 3 → deliver with gap note. BLOCKED → deliver with gap note.

Full reference: https://github.com/CaleCorbett/goal-mode
```

---

## Option B: `.claude/rules/` directory

Claude Code reads `.claude/rules/` as individual rule files. Create two files:

### `.claude/rules/goal-mode.md`

See `goal-mode.skill.md` in this repo — convert the frontmatter to a rule header:

```markdown
---
description: "Writer/checker verification loop with activation gates. Only runs when the task needs verification and supports it."
---

# Goal Mode — Writer/Checker Verification Loop

[Full content from goal-mode.skill.md — the activation gate table, the loop flow diagram, step-by-step process, cron integration pattern, examples, and failure mode mitigations]
```

### `.claude/rules/goal-drafting.md`

```
---
description: "Reference template for writing verifiable finish line conditions for writer/checker loops."
---

# Goal-Drafting Template

[Full content from goal-drafting.skill.md — the three-part shape, condition quality checklist, bad vs good examples, pre-flight checklist, task-specific examples, common mistakes, goal critique prompt]
```

---

## Option C: MemStack Format

This repo's skills were originally authored for Hermes Agent. MemStack uses a similar format with YAML frontmatter. Place in `skills/<category>/<slug>/SKILL.md`:

### skills/productivity/goal-mode/SKILL.md

```yaml
---
name: goal-mode
description: "Use when the user says 'use goal mode' or asks for verified output with a writer/checker loop. Do NOT use for info-only tasks like answering questions or summarizing."
version: 1.0.0
---
```

[Then the full markdown body from goal-mode.skill.md]

### skills/productivity/goal-drafting/SKILL.md

```yaml
---
name: goal-drafting
description: "Use when drafting conditions for a goal-mode loop. Provides the three-part template and condition quality checklist."
version: 1.0.0
---
```

[Then the full markdown body from goal-drafting.skill.md]

After adding, run `reindex_skills` to rebuild the vector index.

---

## Option D: Superpowers Plugin Format

Superpowers uses `~/.superpowers/skills/<category>/<slug>/SKILL.md` with similar YAML frontmatter:

```yaml
---
name: goal-mode
description: "Writer/checker verification loop with activation gates — only runs when the task needs verification and supports it."
version: 1.0.0
category: productivity
---
```

Place in `~/.superpowers/skills/productivity/goal-mode/SKILL.md`.

---

## Option E: `/goal` Built-in (Claude Code only)

Claude Code has a built-in `/goal` command. You don't need a skill file — just type `/goal` and paste a well-formed goal. This is the feature from the article this repo is based on.

The difference: Claude Code's built-in `/goal` checker can only read conversation text (no tool access). Our Hermes implementation gives the checker file/terminal/search access, which is more powerful but tied to Hermes.

To use the built-in `/goal`:
```
/goal Produce a verified report from these notes without placeholders

FINISH LINE:
- All sections present
- No placeholder text
- Every claim has a source link

PROVE IT:
- Print section headings
- Print placeholder search results
- Print source URLs for each claim
```

---

## Option F: MCP Server (most portable)

Create an MCP server that provides these as tools. Claude Code (and any MCP-compatible client) can use them directly.

### goal-mode-server.py

```python
# MCP server that exposes two tools:
# 1. run_goal_mode(goal, context, conditions) — writer + checker loop
# 2. draft_goal(template_type, task_description) — draft conditions
```

This is the most work but works with any MCP-compatible client (Claude Code, Cursor, VS Code Copilot, etc.).

---

## Installation Comparison

| Approach | Effort | Portability | Power |
|----------|--------|-------------|-------|
| CLAUDE.md | Minimal (edit one file) | Single project only | Medium — instructions only |
| `.claude/rules/` | Low (create 2 files) | Single project only | Medium — auto-loaded |
| MemStack | Medium (re-index) | Any project with MCP | High — semantic search |
| Superpowers | Medium (copy files) | Any Hermes setup | High — category system |
| `/goal` built-in | Trivial (type it) | Claude Code only | Low — checker reads text only |
| MCP server | High (build + run) | Any MCP client | Maximum — full tool access |

---

## Research Context

This pattern is production-proven at:
- **Spotify** — hourly playlist moderation (writer + evaluator)
- **Uber** — 15-min notification pipeline (JSON schema reduced false positives from 5% to 0.3%)
- **Datadog** — daily monitor comments (different model families reduced errors 60%)
- **Stripe** — per-PR code review (checker with confidence thresholds, max 5 retries)
- **LangGraph** — canonical "reflect" node pattern
- **Anthropic docs** — tool-use evaluation loop recommended pattern
- **Stanford CRFM** — LLM evaluators show up to 25% score inflation for same-model outputs (use different model families)
