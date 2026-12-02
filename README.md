# j3

Portable Claude Code methodology kit. Drop `.claude/` into any project and Claude gets a structured, disciplined development process: spec → features → tasks → code → tests.

**Core rule:** no code without a task, no task without a feature, no feature without a spec.

## Requirements

- [Claude Code](https://claude.ai/code) CLI

## Quickstart

```bash
git clone https://github.com/pitosalas/j3.git
cp -r j3/.claude/ myproject/.claude/
```

Open your project in Claude Code and say: **"bootstrap this project"**

Claude scaffolds the folder structure, generates starter files, and blocks you from writing code until a spec and feature exist.

## What's in `.claude/`

| File | Purpose |
|---|---|
| `bootstrap.md` | Scaffold instructions — run once on a new project |
| `process.md` | Workflow rules: spec → feature → task → code → test |
| `style_guide.md` | Python coding standards, style rules, review checklist (v4.3) |
| `literate.md` | Generates literate-program Markdown walkthroughs of source files |
| `commands/` | Slash commands — see [Slash commands](#slash-commands) |
| `agents/` | Subagents by model tier: `explorer` (haiku), `reviewer` (sonnet), `architect` (fable); opus runs `reviewer` with the model overridden |
| `hooks/` | `block-secrets.sh` blocks writes to credential files; `post-edit-ruff.sh` runs ruff on each edited `.py`; `session-start-context.sh` surfaces `current.md` at session start |
| `settings.json` | Permissions, deny list, and hook wiring |
| `templates/` | Starter files: LICENSE, README, .gitignore, Makefile, ruff.toml, pre-commit hook, feature/task/issue templates |

## Project structure created by bootstrap

```
CLAUDE.md                  ← auto-loads process, style_guide every session
LICENSE
README.md
.gitignore
process/
  01-literate/             ← generated literate-program docs
  02-doc/
    spec.md                ← describe what your app does here
    current.md             ← session handoff: what's in progress
    history.md             ← completed work moved out of current.md
    notes.md               ← architecture decisions, research, gotchas
  03-features/
    notdone/               ← FNN-slug.md mini-specs
    done/
    deferred/
  04-tasks/
    notdone/               ← TFNN-slug.md task files (NN matches feature)
    done/
    deferred/
    chores.md              ← running log of simple fixes/refactors
  05-issues/
    open/                  ← bugs not yet converted to features
    closed/
    deferred/
```

## Workflow

1. Fill `process/02-doc/spec.md` — describe the app
2. Create feature file `process/03-features/notdone/F01-slug.md`
3. Create task file `process/04-tasks/notdone/TF01-slug.md` (NN matches feature)
4. Write code, write tests task by task
5. `/checkpoint` — review, commit, push
6. When all tasks done → move task file to `done/`, move feature file to `done/`

## Naming conventions

- Features: `FNN-slug.md` (e.g. `F01-add-auth.md`)
- Tasks: `TFNN-slug.md` where `NN` matches the feature (e.g. `TF01-add-auth.md`)

## Slash commands

| Command | What it does |
|---|---|
| `/bootstrap` | Scaffolds a new project from `.claude/bootstrap.md` and the templates |
| `/start` | Reads current status, open features, open tasks — orients Claude at session start |
| `/feature <desc>` | Creates a feature file and its matching task file, then stops for approval |
| `/close-feature <NN>` | Verifies tasks done and tests passing, then moves feature + task files to `done/` |
| `/checkpoint` | Runs tests, regenerates literate docs, commits, pushes |

## Propagating updates to child projects

Projects that copy `.claude/` from j3 will drift over time. When j3 changes, re-copy the whole kit rather than cherry-picking files:

```bash
mv myproject/.claude myproject/.claude.old
rsync -a --exclude settings.local.json j3/.claude/ myproject/.claude/
[ -f myproject/.claude.old/settings.local.json ] && \
  cp myproject/.claude.old/settings.local.json myproject/.claude/
```

Then re-apply that project's own `settings.json` permissions and `autoMode` block from `.claude.old/settings.json` — those are project-specific, not part of the kit — and delete `.claude.old`. j3's `settings.local.json` is never copied; it is machine-local.

Kit changes can also affect files bootstrap already generated (e.g. the Makefile rules in style guide v4.3). Check the project's `Makefile`, `CLAUDE.md`, and `README.md` against the current templates.

## License

MIT — see [LICENSE](LICENSE)
