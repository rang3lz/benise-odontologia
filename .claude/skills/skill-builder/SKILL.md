---
name: skill-builder
description: Create, structure, and review Claude Code skills (SKILL.md files). Use when the user wants to build a new skill, write a SKILL.md, turn a repeated procedure or CLAUDE.md section into a slash command, split a skill into reference files, or diagnose a skill that isn't triggering or triggers too often.
---

# Skill Builder

Guides building a Claude Code skill: a `SKILL.md` (plus optional supporting files) under `.claude/skills/<skill-name>/` that Claude can invoke automatically or the user can run with `/<skill-name>`.

Full frontmatter field reference, patterns, and the pre-ship checklist are in [reference.md](reference.md) — read it before finalizing a skill.

## When to build one

Worth creating when the same instructions, checklist, or procedure keep getting pasted into chat, or a CLAUDE.md section has grown into a multi-step process rather than a fact. For a one-off task, don't build a skill.

## Workflow

1. **Confirm the job.** One skill = one job. If the request bundles unrelated tasks, split into multiple skills instead of branching one skill.

2. **Choose the name.** The directory name under `.claude/skills/` (project) or `~/.claude/skills/` (personal) becomes the `/command`. Rules: lowercase letters, numbers, hyphens only; max 64 chars; can't contain `claude` or `anthropic`. Prefer gerund or verb-first form (`writing-tests`, `deploy-staging`) over vague nouns (`helper`, `utils`, `tools`).

3. **Decide who invokes it and where it runs**, then set frontmatter accordingly:
   - Both user and Claude can trigger it (default) — most reference/knowledge skills.
   - Only the user should trigger it (side effects: deploys, sends, deletes) → `disable-model-invocation: true`.
   - Only Claude should trigger it (background knowledge, not a meaningful command on its own) → `user-invocable: false`.
   - Needs isolation from the current conversation (research, a scoped task) → `context: fork` (+ `agent:` to pick which subagent runs it).

4. **Write the description first.** This is the single highest-leverage sentence — it's what Claude matches against the user's request to decide whether to load the skill. Third person, states *what* the skill does and *when* to use it, includes concrete keywords a user would actually say. Max 1,024 chars. See [reference.md](reference.md#writing-the-description) for good/bad examples.

5. **Set the freedom level to match task fragility:**
   - High freedom (numbered heuristics, judgment calls) — tasks with many valid approaches.
   - Medium freedom (template/pseudocode with parameters) — a preferred pattern exists but some variation is fine.
   - Low freedom (one exact command, no deviation) — fragile, must-not-vary operations like migrations.

6. **Draft the SKILL.md body.** Keep it concise — once loaded it stays in context for the rest of the session, so every line is a recurring token cost. Assume Claude already knows general concepts; state only what's project- or task-specific. State what to do, not why. Keep the whole body under 500 lines; if it's approaching that, move detail out.

7. **Split into supporting files once the body grows.** Keep `SKILL.md` as the overview/table of contents; move deep detail into sibling files (`reference.md`, `examples.md`, domain-specific files) and link to them from `SKILL.md`. Keep links **one level deep** — a file linked from `SKILL.md` should not itself send Claude further down a reference chain. Give files over ~100 lines their own table of contents at the top.

8. **Add scripts instead of generated code for anything fragile or deterministic** (validation, migrations, parsing). State explicitly whether Claude should *execute* the script or *read it* as reference — these produce very different behavior.

9. **Validate against the checklist** in [reference.md](reference.md#pre-ship-checklist) before calling it done.

10. **Test in a fresh session.** Ask something that should trigger it automatically, and also invoke it directly with `/<skill-name>`. If it doesn't trigger, the fix is almost always the description, not more body content — see [reference.md](reference.md#troubleshooting-triggering).

## Output

Create the directory and files directly:

```
.claude/skills/<skill-name>/
├── SKILL.md
└── (reference.md, scripts/, etc. — only if the body needs them)
```

Report back the skill's name, its trigger description, and how to invoke it (the auto-trigger phrasing and/or `/<skill-name>`).
