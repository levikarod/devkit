# Lead and spaces: build brief for phase 1

This is the brief for building devkit's next layer. Read it with README.md and ROADMAP.md. It is written for a Claude Code session working in this repo.

## Goal

A persistent Claude Code session, the **lead**, that you chat with from claude.ai/code or the Claude app. It knows one project's business (not only its code), records decisions, and hands work to devkit environments. Phase 1 is done when:

1. The lead has an always-on home: the machine that already runs devkit, or a host made with `devkit host create`.
2. `devkit space new acme` makes a space from the skeleton (or `--from` an existing space repo).
3. `devkit lead serve acme` runs the lead as a service.
4. From a phone, you open the lead's chat, it reads the space, and it creates and briefs an environment with the commands that exist today.

## Names

| Name | Meaning |
|---|---|
| environment | a disposable container, as today (`env-*`) |
| worker | the Claude session inside an environment, as today |
| devkit host | one persistent container that runs devkit, the lead and later the board |
| lead | the Claude Code session in Remote Control server mode, started in a space |
| space | one folder (a private git repo) per project: the brain plus `space.toml` |
| brain | the Markdown inside a space: CLAUDE.md, areas, decisions, product, journal, inbox |

Keep every existing command and flag unchanged. New commands sit beside them.

## Rules that hold everywhere

- Nothing project-specific in this repo. Examples use placeholder names (`acme`), never a real project.
- Single Python file, standard library only, Python 3.11 or newer, as today. New template files live in folders (`space/`, `lead/`), not in Python strings, when they are longer than a few lines.
- State is read from Proxmox and from the filesystem. No new state file.
- Workers never see a space. Nothing a space adds may reach an environment through `_mirror_claude` (which copies `plugins`, `skills`, `settings.json` and `CLAUDE.md` from `~/.claude`). So everything a space needs is registered at project scope inside the space folder, never in `~/.claude`.
- `destroy` and `ship` keep asking. The lead gets the same permission rules a project gets from `devkit setup`, nothing more.
- Tests in `tests/test_devkit.py`, unittest, no network: pure functions for every new rule (names, paths, rendered files), as the existing tests do.

## Where the lead runs

devkit already runs on one machine: the one holding `~/.config/devkit/config.toml`, and often a project's own automation too (for example a cron-driven autofix pipeline that creates environments). That machine drives every environment.

- **Run the lead on that same machine when it is always on.** Two machines driving devkit race each other: the create lock is a file on the machine running devkit, so a create from each at once both pass it, and Proxmox refuses two clones from one template at the same time. One driver avoids that entirely, and the lead then shares devkit's config, keys and limits for free.
- **Only if that machine sleeps or shuts down** (a laptop) does the lead need its own host, and then any automation that drives devkit should move there too, so there is still one driver. `devkit host create` below is for that case.
- **The lead shares the environment cap with any other automation.** It never touches environments it did not create, and treats "limit reached" as "wait".

## What to build

### 1. `devkit host create | ssh | status` (only when the current devkit machine is not always on)

- `host create [--memory MB] [--cores N]` clones the base template into a container named `devkit-host` in the same pool. The name has no `env-` prefix, so the environment cap and `destroy --all` never count or touch it. Refuse if it exists.
- Same steps as `create` where they apply: start, wait for SSH, static address from `[network]`, shared host key, authorized keys. Do not fetch a branch, push app settings or a project note.
- Then install on the host, as the environment user:
  - devkit: clone this repo to `~/devkit`, run `python3 ~/devkit/devkit.py setup`.
  - the server config, copied from this machine with `[ssh] github_key` pointing at a key on the host (see Open questions).
  - the secrets file, copied with the Proxmox and Claude token lines only. Print which keys were copied, never the values.
  - uv and Basic Memory: `uv tool install "basic-memory[semantic]"`.
- Finish by printing what is left for the person, in order: `devkit host ssh`, `claude auth login` (full claude.ai login, which Remote Control needs; the setup-token used in environments cannot open Remote Control), then `devkit space new` and `devkit lead serve`.
- `host ssh` opens a shell on it. `host status` prints address, state, memory, uptime and which leads are running.
- Default size: 2048 MB, 2 cores, overridable as above and by a `[host]` table in the server config.

### 2. `devkit space new <name> [--dir PATH]`

Runs on the host (or anywhere for testing). Default folder `~/spaces/<name>`.

- Copy the skeleton from `space/` in this repo, replacing `{name}`.
- `git init`, first commit.
- Register Basic Memory for this folder only: `basic-memory project add <name> <path>`, then write `.mcp.json` with a `basic-memory` server running `basic-memory mcp --project <name>`.
- Write `.claude/settings.json` with: the devkit permission rules (`permission_rules()`), `additionalDirectories` for the repos in `space.toml`, and `env.BASIC_MEMORY_SEMANTIC_SEARCH_ENABLED = "true"`.
- Link `.claude/skills/keeping-the-brain` to `~/devkit/skills/keeping-the-brain`, and the same for `delegating-to-devkit-workers`. Project scope, so they are never mirrored.
- Refuse if the folder exists and is not empty.
- `space new <name> --from <git url>` clones an existing space repo instead of copying the skeleton, then does the same registration steps (Basic Memory, settings, skill links). It never overwrites the space's own CLAUDE.md, space.toml or notes; it only adds the generated files that are missing. This is how a space drafted elsewhere, or moved to a new host, gets set up.
- `space sync <name>` clones or fetches each repo listed in `space.toml` into `~/repos/<repo>` and rewrites `additionalDirectories`. `space list` lists spaces and whether a lead is running for each.

The skeleton, `space/`:

```
space/
├── CLAUDE.md          imports @~/devkit/lead/RULES.md, then blank sections for the project
├── space.toml
├── areas/README.md    one folder per area, each with its own CLAUDE.md
├── decisions/README.md
├── product/README.md
├── journal/README.md
└── inbox/README.md
```

`space.toml`:

```toml
name = "{name}"
repos = []            # [{ name = "app", url = "git@github.com:owner/app.git" }]
areas = []            # ["engineering", "gtm"]
```

CLAUDE.md sections, blank in the skeleton: what the project is, who it serves, principles, what always needs a yes, repos and how to work on them, areas. When CLAUDE.md is still blank, RULES.md tells the lead to interview the person and fill it before anything else.

### 3. `lead/RULES.md`

The lead's operating rules, generic, imported by every space's CLAUDE.md so they update with devkit. Keep it short. It says:

- You are the lead for the project this space describes. Read CLAUDE.md, then `decisions/` relevant to the request, before planning.
- Code changes happen only through environments: `devkit -C ~/repos/<repo> create`, `task`, `report`, following the delegating-to-devkit-workers skill. Never edit code in `~/repos` directly.
- Briefs paste in the decisions that apply. Workers never read the space.
- When the person decides something, write a decision note (keeping-the-brain skill) and commit it. Never change an existing decision without them; supersede it with a new note that links the old one.
- At the end of a piece of work, add a journal line: what ran where, the outcome, the PR.
- What always needs a yes: anything in CLAUDE.md's list, plus `destroy`, `ship`, and anything that sends, publishes, charges or migrates.

### 4. `skills/keeping-the-brain/SKILL.md`

How to write to a space: note types (decision, journal, inbox, area note), their frontmatter, the Basic Memory observation and relation lines (`- [decision] …`, `- [why] …`, `- affects [[…]]`), file naming (`decisions/YYYY-MM-DD-slug.md`, `journal/YYYY-MM-DD.md`), when to commit, and that the files are the truth (Basic Memory is the index). Example decision:

```markdown
---
title: Public API before the mobile app
type: decision
tags: [engineering]
---
- [decision] Ship the public API before starting the mobile app
- [why] Partners asked for it, and the app can be built on it
- [rules_out] Mobile work this quarter
- affects [[Public API]]
```

### 5. `devkit lead serve | status | stop <space>`

Runs on the host.

- `lead serve <space>` first runs `claude remote-control --spawn same-dir` in the space folder in the foreground, so the person answers the one-time prompts (workspace trust, "Enable Remote Control?"). Once the server is up, stop it and install a user systemd unit `devkit-lead@<space>.service` that runs the same command in the space folder, with `Restart=on-failure`, and enable lingering so it survives logout. Lingering needs root. Where there is none (a dev box without sudo is common), start the server from a `@reboot` crontab entry wrapped in a small restart loop instead, with its PATH set inline. Detect which is available; do not ask for root. Print the session URL from the first run.
- `same-dir`, not `worktree`: every chat must write to the same brain, not to separate worktrees.
- Keep the default pre-created session (no `--no-create-session-in-dir`): with that flag, stopping the server archives its sessions, so a restart would lose your open chats. Without it, the next start brings them back.
- `lead status` shows each unit's state and its last log lines. `lead stop` stops and disables it.

### 6. Docs

- README: a short "Lead and spaces" section with the four commands above.
- ROADMAP: a "Version 0.3: lead and spaces" section listing what shipped, and moving the board, stream-json worker logs, inbox intake and routines to "0.3, still open".

## Not in this phase

The board, stream-json worker logs, `list --json` extra fields, inbox intake from webhooks, scheduled routines, a full login inside environments, `prune`. Leave the seams for them; do not build them.

## Open questions to settle while building

Check each against the real tools before relying on it, and write the answer in the code or README:

1. **GitHub access from the host.** Environments borrow the laptop's key through agent forwarding, which an unattended host does not have. Options: a dedicated SSH key on the host added to GitHub, or the roadmap's per-repo token. Pick the simplest that keeps the key off environments.
2. **Permission mode for lead sessions.** Whether `claude remote-control` takes a permission mode, or whether `permissions.defaultMode` in the space's settings applies to its sessions, and how permission prompts reach the phone.
3. **Remote Control as a service.** Whether `claude remote-control` runs headless under systemd after the first interactive run, and how it reports a lost connection (the docs say server mode exits after about 10 minutes offline, so `Restart=on-failure` matters).
4. **Basic Memory flags.** The exact `basic-memory` commands for adding a project at a path and limiting the MCP server to one project, on the installed version.

## Verify before calling it done

- Unit tests pass: `PYTHONPATH=. python3 -m unittest tests.test_devkit`.
- On the real server: create the host, log in, make a test space `acme`, serve its lead, open the chat from a phone, ask it to create an environment for a repo in `space.toml`, then destroy that environment yourself.
- `devkit create` from the host still works for an ordinary project, and the new environment has no Basic Memory server, no `keeping-the-brain` skill and no space files.
