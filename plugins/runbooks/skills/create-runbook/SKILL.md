---
name: create-runbook
description: Creates an operational runbook from a standard template with sections for prerequisites, procedure, verification, and troubleshooting, researching the codebase to fill in project-specific procedures. Use when asked to create a runbook, write operational docs, document a deployment process, or create step-by-step procedures for ops tasks.
---

# Create Runbook

## User Input

The input describes what the runbook covers (e.g., "deploying the API to production", "rotating database credentials", "diagnosing high memory usage").

If no input was given, ask the user what operational procedure they want to document.

## Workflow

### Step 1: Determine the runbook directory

Use `docs/ops/` if it exists, else `docs/runbooks/`. If neither exists, ask the user where runbooks should live, defaulting to `docs/ops/`.

### Step 2: Scaffold the runbook

Name it in imperative kebab-case (`rotate-db-credentials`). The init script sits in `scripts/` beside this file; resolve it against this skill's own directory:

```bash
INIT_RUNBOOK="<this skill's directory>/scripts/init-runbook.sh"
bash "$INIT_RUNBOOK" <runbook-name> <target-directory>
```

It prints JSON with `RUNBOOK_FILE` and `RUNBOOK_DIR`. Edit `RUNBOOK_FILE`.

### Step 3: Fill it in from the codebase

Replace every template placeholder with what the project actually does. Every command in Procedure and Verify must be one the reader can run as written — real commands, real paths, expected output — and Troubleshooting should hold failure modes you found evidence of, not generic ones.

Keep the Runbook Maintenance section exactly as the template has it: it tells humans and agents to suggest updates when they use the runbook.

### Step 4: Update the runbook index (if one exists)

If the runbook directory has an index file (`README.md`, `INDEX.md`, `AGENTS.md` or `CLAUDE.md`), add an entry following its existing format.

### Step 5: Register the runbook in the project's agent instructions

Runbooks only get used if agents know they exist, so list each one in the project's root agent-instructions file: `AGENTS.md`, which Codex and OpenCode read, or `CLAUDE.md`, which Claude Code reads. When one of them imports the other (a `CLAUDE.md` holding `@AGENTS.md`), edit the file that holds the content. When both exist with separate content, register in both. When neither exists, create `AGENTS.md`. Never edit user-global instruction files.

Look for an existing `## Operational Runbooks` section and add a row in its format. If there is none, append:

```markdown
## Operational Runbooks

Runbooks live in `<runbook-dir>/`. Consult these before ad-hoc debugging — they have tested commands and troubleshooting steps.

| Runbook | When to use |
|---|---|
| `<runbook-dir>/<runbook-name>.md` | <the symptoms or situations that should send someone to this runbook> |
```

"When to use" names the symptoms that should trigger the runbook ("API errors, slow responses, auth failures"), not a restatement of its title.

### Step 6: Present for review

Show the user the completed runbook and point out anything you had to assume.
