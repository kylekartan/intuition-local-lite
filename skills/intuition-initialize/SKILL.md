---
name: intuition-initialize
description: Set up project memory infrastructure with workflow state tracking, memory files, and configuration templates.
model: haiku
tools: Read, Write, Glob, Grep, Bash, AskUserQuestion
allowed-tools: Read, Write, Glob, Grep, Bash
---

# Initialize - Project Memory Setup Protocol

Create `docs/project_notes/` structure, initialize memory files from templates, create workflow state file, set up project configuration files. Runs once per project.

## CRITICAL RULES

1. Check install location first — enforce global install.
2. Check if `docs/project_notes/` already exists before creating anything.
3. Use template files from `references/` for all initial content. Read template → Write to target.
4. Create `.project-memory-state.json` using v8.0 schema from `references/state_template.json`.
5. Auto-create all configuration files (CLAUDE.md, INTUITION.md, AGENTS.md, settings, profile) if they don't exist. Do NOT ask — just create.
6. NEVER overwrite existing files. Skip silently.
7. NEVER invoke other skills. Only set up infrastructure.
8. Report what was created at the end.

## PROTOCOL

```
0: Enforce global install
1: Detect existing setup
2: Create memory directory and files from templates
3: Create .project-memory-state.json (v8.0 schema)
4: Update CLAUDE.md with workflow protocols
4.5: Create INTUITION.md framework overview
5: Create configuration files (AGENTS.md, settings, user profile)
6: Report completion
```

## STEP 0: ENFORCE GLOBAL INSTALL

```bash
npm list @tgoodington/intuition --depth=0 2>&1      # local check
npm list -g @tgoodington/intuition --depth=0 2>&1   # global check
```

| Condition | Action |
|-----------|--------|
| Local AND global found | `npm uninstall @tgoodington/intuition` → notify "Removed local install." |
| Local only | Uninstall local, install global: `npm install -g @tgoodington/intuition` → notify "Moved to global." |
| Global only | Proceed (correct setup) |
| Neither found | WARN: "Install with: `npm install -g @tgoodington/intuition`" → STOP |

## STEP 1: DETECT EXISTING SETUP

If `docs/project_notes/` exists: AskUserQuestion — "Project memory already exists. What would you like to do?" Options: "Skip existing files, only create missing ones (Recommended)" / "Overwrite everything with fresh templates" / "Cancel"

If `docs/project_notes/` does NOT exist: proceed with full setup.

Also check if CLAUDE.md exists and has a "Project Workflow and Memory System" section.

## STEP 2: CREATE MEMORY FILES

Create directories: `docs/project_notes/trunk/` and `docs/project_notes/branches/`. Write `.gitkeep` to each.

| Template | Target |
|----------|--------|
| `references/bugs_template.md` | `docs/project_notes/bugs.md` |
| `references/decisions_template.md` | `docs/project_notes/decisions.md` |
| `references/key_facts_template.md` | `docs/project_notes/key_facts.md` |
| `references/issues_template.md` | `docs/project_notes/issues.md` |

Do NOT create workflow output files (prompt_brief.md, plan.md, etc.).

## STEP 3: CREATE STATE FILE

Read `references/state_template.json` → write to `docs/project_notes/.project-memory-state.json`.

Schema (v8.0):
```json
{
  "initialized": true, "version": "8.0", "active_context": "trunk",
  "trunk": {
    "status": "none",
    "workflow": {
      "prompt":      { "started": false, "completed": false, "started_at": null, "completed_at": null, "output_files": [] },
      "outline":     { "started": false, "completed": false, "completed_at": null, "approved": false },
      "design":      { "started": false, "completed": false, "completed_at": null, "items": [], "current_item": null },
      "engineering": { "started": false, "completed": false, "completed_at": null },
      "build":       { "started": false, "completed": false, "completed_at": null },
      "test":        { "started": false, "completed": false, "completed_at": null, "skipped": false },
      "detail":      { "started": false, "completed": false, "completed_at": null, "team_assignment": null, "specialists": [], "current_specialist": null, "execution_phase": 1 }
    }
  },
  "branches": {}, "last_handoff": null, "last_handoff_transition": null
}
```

**CRITICAL:** Handoff is the ONLY skill that updates this file after initialization.

## STEP 4: UPDATE CLAUDE.MD

Read `references/claude_template.md`. If CLAUDE.md doesn't exist → create with template content. If exists but no "Project Workflow and Memory System" section → append template. If already has section → skip.

## STEP 4.5: CREATE INTUITION.MD

Read `references/intuition_readme_template.md` → write to `INTUITION.md` at project root. Skip if already exists.

## STEP 5: CREATE CONFIGURATION FILES

All auto-create (no prompt). Skip if file exists.

- `AGENTS.md` → from `references/agents_template.md`
- `.claude/settings.local.json` → from `references/settings_template.json`
- `.claude/USER_PROFILE.json` → from `references/user_profile_template.json`

## STEP 6: REPORT

```
Project memory initialized!

Created: [list]
Skipped (already existed): [list]

Next step: Run /intuition-prompt to describe what you want to build,
or /intuition-start to check project status.
```

## EDGE CASES

- **Partial setup:** Check each file individually. Only create missing files.
- **CLAUDE.md has custom content:** Append workflow section. Do not replace.
- **Git-tracked project:** `docs/project_notes/` is safe to commit. `.claude/` is typically gitignored.

## REFERENCE FILES (in `references/` directory)

Memory templates: `bugs_template.md`, `decisions_template.md`, `key_facts_template.md`, `issues_template.md`
State template: `state_template.json`
Framework overview: `intuition_readme_template.md`
Config templates: `claude_template.md`, `agents_template.md`, `settings_template.json`, `user_profile_template.json`
