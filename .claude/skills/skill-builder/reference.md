# Skill Builder — Reference

## Contents

- [Frontmatter field reference](#frontmatter-field-reference)
- [Name and description constraints](#name-and-description-constraints)
- [Writing the description](#writing-the-description)
- [String substitutions](#string-substitutions)
- [Progressive disclosure patterns](#progressive-disclosure-patterns)
- [Anti-patterns](#anti-patterns)
- [Pre-ship checklist](#pre-ship-checklist)
- [Troubleshooting triggering](#troubleshooting-triggering)

## Frontmatter field reference

All fields are optional; only `description` is recommended, since it's what Claude matches against a request.

| Field | Purpose |
|---|---|
| `name` | Display name in skill listings. Defaults to the directory name. Does **not** change what you type after `/`, except for a plugin-root `SKILL.md`. |
| `description` | What the skill does and when to use it. Put the key use case first — combined with `when_to_use`, truncated at 1,536 chars in the listing. |
| `when_to_use` | Extra trigger phrases/example requests, appended to `description` in the listing. |
| `argument-hint` | Autocomplete hint for expected args, e.g. `[issue-number]`. |
| `arguments` | Named positional args for `$name` substitution (space-separated string or YAML list). |
| `disable-model-invocation` | `true` = only the user can invoke it (`/name`); Claude never triggers it automatically. Use for anything with side effects (deploy, send, delete). |
| `user-invocable` | `false` = hidden from the `/` menu; only Claude can invoke it. Use for background knowledge that isn't a meaningful user command. |
| `allowed-tools` | Tools pre-approved without a permission prompt for the turn that invokes this skill. Clears on the next message. |
| `disallowed-tools` | Tools removed from the available pool while the skill is active. Clears on the next message. |
| `model` | Model override while this skill is active (reverts next turn). |
| `effort` | Effort override (`low`/`medium`/`high`/`xhigh`/`max`) while active. |
| `context` | `fork` = run in an isolated subagent; the skill body becomes that subagent's task prompt, with no access to the current conversation. |
| `agent` | Which subagent type executes it when `context: fork` is set (built-in `Explore`, `Plan`, `general-purpose`, or a custom `.claude/agents/` agent). Defaults to `general-purpose`. |
| `hooks` | Hooks scoped to this skill's lifecycle. |
| `paths` | Glob patterns — skill auto-loads only when working with matching files. |
| `shell` | `bash` (default) or `powershell`, for inline `` !`command` `` injection blocks. |

Invocation matrix:

| Frontmatter | User can invoke | Claude can invoke |
|---|---|---|
| (default) | Yes | Yes |
| `disable-model-invocation: true` | Yes | No |
| `user-invocable: false` | No | Yes |

## Name and description constraints

- **`name`**: max 64 chars; lowercase letters, numbers, hyphens only; no XML tags; cannot contain `anthropic` or `claude`.
- **`description`**: non-empty; max 1,024 chars; no XML tags.

Naming style — prefer gerund form (`processing-pdfs`, `analyzing-spreadsheets`) or verb-first (`process-pdfs`). Avoid vague or generic names (`helper`, `utils`, `data`, `files`) and inconsistent patterns across a skill collection.

## Writing the description

Always third person — it's injected into the system prompt, so point-of-view inconsistency hurts discovery.

- Good: `Extract text and tables from PDF files, fill forms, merge documents. Use when working with PDF files or when the user mentions PDFs, forms, or document extraction.`
- Avoid: `I can help you process PDFs.`
- Avoid: `You can use this to process PDFs.`

Include the concrete nouns and trigger phrases a user would actually type. Vague descriptions (`Helps with documents`, `Processes data`, `Does stuff with files`) give Claude nothing to match against and the skill won't trigger reliably.

## String substitutions

Available inside a skill body (and in `allowed-tools` Bash rules for the `${CLAUDE_*}` ones):

| Variable | Expands to |
|---|---|
| `$ARGUMENTS` | Full argument string as typed. |
| `$ARGUMENTS[N]` / `$N` | Argument at 0-based index N. |
| `$name` | Named argument from the `arguments:` frontmatter list. |
| `${CLAUDE_SESSION_ID}` | Current session ID. |
| `${CLAUDE_EFFORT}` | Active effort level. |
| `${CLAUDE_SKILL_DIR}` | Directory containing this skill's `SKILL.md` — use for bundled scripts regardless of install location. |
| `${CLAUDE_PROJECT_DIR}` | Project root. |

An unmatched indexed placeholder (e.g. `$2` with only one arg passed) is left in the text unchanged; an unmatched named placeholder expands to empty. Escape a literal `$` before a digit/name with a backslash: `\$1.00`.

`` !`command` `` (at line start or after whitespace) and fenced ` ```! ` blocks run shell commands *before* Claude sees the skill, splicing their output into the prompt — this is preprocessing, not something Claude executes.

## Progressive disclosure patterns

**Pattern 1 — high-level guide with references.** `SKILL.md` covers the common case inline; deep material (`FORMS.md`, `REFERENCE.md`, `EXAMPLES.md`) is linked and loaded only when needed.

**Pattern 2 — domain-specific organization.** For multi-domain skills, split reference files by domain (`reference/finance.md`, `reference/sales.md`) so an unrelated domain never loads into context.

**Pattern 3 — conditional details.** Show the basic path inline; link out for the uncommon/advanced path (e.g. "For tracked changes, see REDLINING.md").

Rules that apply to all three:
- Keep references **one level deep** from `SKILL.md`. A file linked from `SKILL.md` should contain the answer directly, not another link further down — Claude may only partially read chained files (e.g. `head -100`), losing information.
- Give any reference file over ~100 lines its own table of contents at the top, so a partial read still shows the full scope.
- Name files descriptively (`form_validation_rules.md`, not `doc2.md`).

## Anti-patterns

- **Vague/generic names** or reserved words (`anthropic-helper`, `claude-tools`).
- **First/second-person descriptions** ("I can help you...", "You can use this...").
- **Windows-style backslash paths** in any reference or script path — always use forward slashes, even on Windows.
- **Too many options offered** instead of one sensible default plus an escape hatch ("You can use pypdf, or pdfplumber, or PyMuPDF, or...").
- **Time-sensitive statements** ("before August 2025, use the old API") — state the current method plainly; put anything legacy in a collapsible "old patterns" section instead of a date-conditional instruction.
- **Voodoo constants** in bundled scripts — every magic number needs a one-line justification comment.
- **Deferring errors to Claude** in scripts instead of handling them explicitly (missing file, bad permissions, etc.).
- **Deeply nested file references** — see the one-level-deep rule above.
- **Inconsistent terminology** within one skill (mixing "API endpoint"/"URL"/"route" for the same thing).
- **Unqualified MCP tool names** — when a skill calls an MCP tool, use `ServerName:tool_name`, not the bare tool name, or Claude may fail to locate it when multiple MCP servers are active.

## Pre-ship checklist

**Core**
- [ ] Description is specific, third person, includes concrete trigger keywords
- [ ] Description states both what the skill does and when to use it
- [ ] `SKILL.md` body is under 500 lines
- [ ] Detail beyond the common case lives in separate files, linked one level deep
- [ ] No time-sensitive/date-conditional instructions
- [ ] Consistent terminology throughout
- [ ] Examples (if any) are concrete, not abstract
- [ ] Freedom level (high/medium/low) matches how fragile the task actually is

**Scripts (if the skill bundles any)**
- [ ] Scripts handle their own errors rather than deferring to Claude
- [ ] No unexplained magic numbers
- [ ] Required packages are named explicitly, not assumed installed
- [ ] All paths use forward slashes
- [ ] Skill body says clearly whether to *execute* or *read* each script

**Testing**
- [ ] Tried in a fresh session with a prompt that should auto-trigger it
- [ ] Tried invoking it directly with `/<skill-name>`
- [ ] Tried a prompt that should *not* trigger it, to check for over-triggering

## Troubleshooting triggering

**Not triggering when it should:**
1. Sharpen the description — add the exact nouns/phrases a user would say.
2. Check the frontmatter YAML actually parses; malformed YAML silently drops the description (skill still runs via `/name`, but Claude has nothing to match against). Run with `--debug` to see parse errors.
3. Check whether the skill listing is being truncated — with many skills installed, Claude Code shortens descriptions to fit a context budget, dropping keywords from low-usage skills first. `/doctor` shows the listing's cost.

**Triggering too often / on the wrong requests:**
1. Narrow the description — remove broad terms that also match unrelated requests.
2. If it should only ever be user-initiated, set `disable-model-invocation: true` rather than trying to word the description narrowly enough to never misfire.
