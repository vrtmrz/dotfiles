# dotfiles

Public, version-controlled personal configuration.

## Managed files

- `codex/AGENTS.md`: core global guidance for Codex across repositories.
- `codex/guidance/`: detailed guidance read when its task conditions apply.
- `codex/agents/`: reusable GPT-6 Luna agent definitions.
- `codex/skills/`: reusable, user-scoped Codex skills which are safe to publish.

## AI-assisted maintenance

I use OpenAI Codex to help maintain my projects and choose the main model and
reasoning effort for each session. This repository publishes the shared
guidance and GPT-6 Luna subagent definitions used in that workflow. I make the
final design decisions. The main agent develops design proposals, analyses
options and trade-offs, and coordinates implementation and integration within
the agreed design. Luna agents carry out bounded investigations and implementation tasks.

| Agent | Purpose | Reasoning effort | Access |
|---|---|---|---|
| `luna_explorer` | Investigation, diagnosis, and evidence for design decisions | `max` | Read-only |
| `luna_worker` | Defined implementation work and focused validation | `max` | Workspace-write |
| `luna_lookup` | Direct factual retrieval from named sources | `medium` | Read-only |
| `luna_worker_light` | Exact mechanical changes in named files | `medium` | Workspace-write |

The standard Luna agents use `max`. The lighter agents use `medium` when the
source or file scope, expected result, and verification method are already
clear. Work requiring diagnosis, compatibility judgement, or design analysis
goes to a standard agent or the main agent. Small tasks may stay with the main
agent when delegation would add unnecessary coordination.

The shared guidance limits searches to relevant sources and makes additional
investigation depend on a specific unresolved question. Agents report decisive
evidence and remaining uncertainty, and project-specific validation requirements
still apply.

## Installation

Clone the repository, then run:

```sh
./install.sh
```

For Antigravity CLI (`agy`), run:

```sh
./install4agy.sh
```

By default, `./install.sh` (`--target codex`) copies the TOML files under `codex/agents/` into
`${CODEX_HOME:-$HOME/.codex}/agents/` as regular files with mode `600`. It links
each plain directory under `codex/skills/` into `$HOME/.agents/skills/`, and installs
skills containing target directives or placeholders as rendered copies. It also links
or installs `codex/AGENTS.md` to `${CODEX_HOME:-$HOME/.codex}/AGENTS.md`. If
`${CODEX_HOME:-$HOME/.codex}/AGENTS.private.md` exists and is non-empty, the
installer instead generates `AGENTS.md` from the public guidance followed by
that private supplement. When a non-empty `AGENTS.device.md` also exists in the
active Codex home, it is appended after the private guidance. Its owning private
configuration manages device selection and generates that supplement.
The installer also copies `codex/guidance/*.md` into
`${CODEX_HOME:-$HOME/.codex}/guidance/public/` with mode `600`.

`./install4agy.sh` (`--target agy`) uses the same shared sources while filtering
out Codex-only files (`<!-- @targets: codex -->`), Codex-only blocks (`<!-- @only: codex -->`),
`.toml` agent definitions, and `agents/openai.yaml` metadata in rendered skills.
It expands placeholders for the configuration, guidance, and skills paths and
writes core guidance into `${AGY_CONFIG_HOME:-$HOME/.gemini/config}`, skills into
`${AGY_SKILLS_HOME:-$HOME/.gemini/skills}`, and public detail files into
`~/dev/agy-guidance/public/`. The generated core refers to `~/dev/agy-guidance/`
for files read on demand.

Run the appropriate installer again
after changing core or detailed guidance, an agent definition, or a skill. Start
a new session to load updated global guidance and agent definitions.

This generated composition keeps intentionally public defaults separate from
private, machine-local preferences. If a different file or skill path already
exists at a destination, the installer preserves it as a timestamped backup.
Identical installed agent files are retained, and agent files with other names
are left in place. Keep private custom agents under distinct names so that each
installed definition has one source of truth.

Edit the source files in this repository, then rerun the installer. The installed
agent and guidance copies are not the source of truth. See [CONTRIBUTING.md](CONTRIBUTING.md)
for installer validation.

## Conditional guidance

The core `AGENTS.md` contains the reading conditions for each detailed file.
The files are ordinary Markdown: Codex reads them when the instructions call
for them, rather than importing their contents automatically at startup.

| File under `codex/guidance/` | Read before |
|---|---|
| `labnotes.md` | Substantive multi-step work and maintaining its canonical LabNote |
| `writing.md` | Documentation, comments, product text, or publication text |
| `git-workflow.md` | Branch naming, commit/PR/issue preparation, or remote Git operations |
| `delegation.md` | Assigning subagents or coordinating agents and command waits |
| `handovers.md` | Worktree creation, handovers, cleanup, or repeated operational inspections |

Core approval, scope, preservation, language, and validation rules remain
active throughout the task. Code identifiers follow existing module and API
conventions; British English prose rules do not require renaming them.
Task handovers and required attachments belong in a durable external location
accessible from every worktree. Creating a worktree alone does not require a
new handover.

LabNotes preserve purposes, decisions, progress, and validation in an external Markdown record. Their PROGRESS section identifies the recorded session, device, environment, repository, portable working location, and revision, together with the preservation state and resume source. Detailed evidence is linked separately. The [labnote skill](codex/skills/labnote/SKILL.md) provides a template and a Python helper for listing progress, marking a stable task identifier, and appending comments. At an agreed session end or handover, the chosen preservation route can be a readable Notion article, a Git snapshot with necessary attachments, both, or local continuation. Ordinary updates do not publish notes. Read the template when creating a note; its instructions are not copied into every task record. Local locations, naming policies, and private archive destinations belong in private guidance.

Personal detail files use `guidance/private/` in the Codex configuration or
`~/dev/agy-guidance/local/` for Antigravity CLI. The public installer leaves
those directories and unrelated files untouched. A missing
required detail file is reported before the dependent work proceeds; authorised
independent work can continue.

## Security

Only intentionally public configuration belongs in this repository. Keep `AGENTS.private.md` outside the repository, and do not commit credentials, authentication files, shell history, logs, session data, private repository details, or machine-specific secrets.
