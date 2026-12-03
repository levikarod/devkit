# devkit

Disposable development environments on Proxmox, with Docker and Claude Code inside. And a **lead** for each project: a Claude session you message from your phone, which remembers the project's decisions and sends the code work to those environments.

## Quick start

```bash
python3 ~/devkit/devkit.py setup    # once per machine; repeat until it says everything is in place
devkit template build               # once per server: the base every environment starts from (about 3 minutes)

cd <project>                        # a project with a .devkit.toml
devkit setup                        # lets Claude sessions in this project use devkit
devkit template build               # optional: a template with this project prepared, for 15-second creates

devkit create fix-orders            # an environment on branch fix-orders
devkit code fix-orders              # open it in VS Code
devkit claude fix-orders            # or work in it with Claude Code
devkit task fix-orders "<brief>"    # or hand a task to a Claude worker inside
devkit destroy fix-orders           # refuses if work inside would be lost

# optional: a lead for the project, reached from claude.ai/code or the Claude app
devkit space new acme               # the project's notes and decisions, in a git repo
devkit space sync acme              # after listing the project's repos in ~/spaces/acme/space.toml
devkit lead serve acme              # answer two prompts once; it then runs as a service
```

Or tell Claude: **"set up devkit for ~/some-repo"**. The `setting-up-devkit` skill writes the project's `.devkit.toml`, asks you to type one `devkit setup` line, and verifies the result.

- Before the first run you need a Proxmox API token and a Claude token: see [Before you start](#before-you-start).
- How templates are built, and the one step that needs root: [TEMPLATE.md](TEMPLATE.md).
- Running a project from your phone: [Lead and spaces](#lead-and-spaces).
- What is planned: [ROADMAP.md](ROADMAP.md).

## Usage

Run from inside a project that has a `.devkit.toml` (or pass `-C <project folder>`).

```bash
devkit create fix-orders            # branch fix-orders; cut from the base branch if it is new
devkit create review feature/x      # environment "review" on an existing branch
devkit create scraper --memory 8192 --cores 4   # a bigger one, for this environment only
devkit list                         # name, branch, address, state, memory, uptime
devkit list --json                  # name, branch and state for scripts
devkit ssh fix-orders               # shell in the project folder
devkit ssh fix-orders -- make test  # run one command and return
devkit claude fix-orders            # Claude Code in the project folder
devkit claude fix-orders -- -p "summarise the last commit"
devkit task fix-orders "<brief>"    # hand a task to a Claude worker inside; prints its report
devkit task fix-orders --continue "<follow-up>"   # same worker session
devkit task fix-orders --detach "<brief>"         # return at once
devkit task fix-orders --model opus "<brief>"    # this worker on another model
devkit report fix-orders --wait     # collect a detached or interrupted worker
devkit report fix-orders --json     # state and report for scripts: none, running, finished, failed, timeout, stopped
devkit ship fix-orders -m "fix: ..." # commit everything inside and push its branch
devkit code fix-orders              # open the environment in VS Code over Remote-SSH
devkit check fix-orders             # compare tool servers here and inside
devkit stop fix-orders              # free its memory, keep its files
devkit start fix-orders             # bring it back; containers inside are not restarted
devkit destroy fix-orders           # refuses if work inside would be lost; asks first
devkit destroy --all                # every environment that has nothing to lose
devkit template build               # in a project: its template; elsewhere or with --base: the base
devkit template list                # templates on the server, and which one this project uses
devkit template clean               # remove containers left by failed builds
```

Names are lowercase letters, digits and dashes, at most 30 characters.

### What `create` does

1. Refuses if the environment cap is reached or another create is running.
2. Clones the project's template, or the base when the project has none, starts it, waits for SSH. Applies the size from `--memory` and `--cores`, else from `[environment]` when one is set. The environment's memory also has to be free on the server, at create and at `start`.
3. Fetches the branch from the remote inside the environment.
4. Pushes the app's settings file, rewritten as the project config says.
5. Pushes the Claude token and tool server keys to a separate protected file.
6. Registers the project's tool servers for Claude and marks the workspace trusted.
7. Pushes the project's note for Claude as `CLAUDE.local.md`.
8. Mirrors this machine's Claude setup: plugins, skills, settings and global instructions. Stored logins are never copied.
9. Compares tool servers: every one that connects on this machine should connect inside. Differences are printed. `--no-check` skips this.

If a step fails, the half-made environment is removed.

### Working inside

- No containers are started for you. Start what the task needs, with `--no-deps`:
  `docker compose up -d --no-deps --no-build <service>`
- The project's `CLAUDE.local.md` says which services are shared and which must never be started.
- Only branches pushed to the remote reach an environment.
- `git push` works from `devkit ssh` and `devkit claude` sessions, through SSH agent forwarding.
- `destroy` refuses when the checkout has uncommitted files or unpushed commits, and when the environment is stopped and cannot be checked. `--force` overrides; `-y` only skips the question.
- Remote control and cross-session messaging do not work inside: both need a full claude.ai login, and environments log in with a long-lived token that can only make model requests.
- The user inside has `sudo`.

### Workers

- `devkit task` starts a separate Claude session inside the environment and returns its final message.
- The worker runs detached: if the connection drops it keeps going, and `devkit report <name> --wait` collects it.
- One worker at a time per environment. `--continue` sends a follow-up to the same session, also after `stop` and `start`.
- A worker is stopped after one hour; change it with `[worker] timeout_seconds` in the server config.
- Workers run on the model named in `[worker] claude_args` (`"--model", "sonnet"`), or on the mirrored Claude setting when none is named. `devkit task <name> --model <model>` overrides it for one task; a `--continue` without `--model` goes back to the default.
- Workers cannot ask permission questions. They run with `--permission-mode auto`; change it with `[worker] claude_args` in the server config.
- A Claude session on this machine coordinates workers through the `delegating-to-devkit-workers` skill.

### Tool servers inside

- Nothing lists plugins or tool servers. Add a plugin on this machine and the next environment has it.
- Servers that need a browser login show "needs login" inside. Give them a key through `[[tool_servers]]`, or leave them out.
- A server can depend on a running container (one that reads a token from the backend, for example). It fails the check until that container is started; run `devkit check <name>` again afterwards.
- "Connected" means the server started, not that every tool in it works.

## Lead and spaces

Message one Claude session about a project, from your phone or a browser, and get a draft pull request back.

- The **lead** is that session. It runs on your machine, comes back after a restart, and you reach it from claude.ai/code or the Claude app.
- The **space** is its memory: a private git repo of Markdown notes plus `space.toml`. Decisions you make are written there, so the lead still knows them next month.
- The lead never edits code itself. It creates environments and briefs workers, with the commands above.

### A request, start to finish

1. You write "fix the order totals bug" in the lead's chat.
2. The lead reads the decisions in the space that bear on it, creates an environment, and briefs a worker. The brief carries those decisions word for word: workers never see the space.
3. The worker makes the change inside the environment. The lead checks what is actually there before it tells you anything.
4. The lead asks you before it ships. Or, if you gave it a standing yes, it ships the branch, opens a draft pull request and sends you the link.
5. It adds a line to the journal: what ran where, the outcome, the pull request.

### Set one up

```bash
uv tool install --python 3.12 "basic-memory[semantic]"   # once per machine: the lead's search over its notes
devkit space new acme               # ~/spaces/acme from the skeleton, as a git repo
$EDITOR ~/spaces/acme/space.toml    # repos = [{ name = "app", url = "git@github.com:owner/app.git" }]
devkit space sync acme              # clones each repo into ~/repos
devkit lead serve acme              # answer two prompts once; it then runs as a service
```

- The machine needs the full claude.ai login: run `claude auth login` first. The setup token environments use cannot open Remote Control.
- Each repo needs its `.devkit.toml` committed, and its settings file (`[settings] source`) copied into `~/repos/<repo>` by hand. Until then the lead cannot create environments for it.
- `lead serve` asks two things, once: trust this folder, and enable Remote Control. Answer `y` to both. When the session link appears, devkit stops that run and installs the service.
- Open the chat and say hello. While the space's `CLAUDE.md` is blank, the lead interviews you about the project and fills it in.

The rest of the commands:

```bash
devkit space new acme --from <git url>   # an existing space repo, for example on a new machine
devkit space list                   # spaces, and whether a lead runs for each
devkit lead serve acme              # on an installed lead: restart it (do this after `space sync` adds a repo)
devkit lead status [acme]           # state and last log lines
devkit lead stop acme               # stop it and keep it from starting again
devkit host create | ssh | status   # a container for the lead, only when this machine is not always on
```

### What needs your yes

- The lead may run the same devkit commands a project session may: `create`, `list`, `task`, `report` and the rest of that list. Everything else asks, and the question shows up in the app.
- `destroy` and `ship` ask every time, by default.
- **A standing yes, per space.** Add a "Shipping and cleanup" section to the space's `CLAUDE.md` saying what the lead may do without asking, for example: ship verified changes as draft pull requests, and destroy an environment once its pull request is merged. Then allow those commands in the space's `.claude/settings.json`:

  ```json
  "allow": ["Bash(devkit -C ~/repos/app ship:*)", "Bash(devkit -C ~/repos/app destroy:*)",
            "Bash(gh pr create --draft:*)", "Bash(gh pr view:*)"],
  "deny":  ["Bash(devkit*destroy*--force*)", "Bash(devkit*destroy*--all*)",
            "Bash(gh pr merge:*)", "Bash(gh pr ready:*)"]
  ```

- Whatever that section says, the lead's rules hold: every environment on its own new branch, pull requests as drafts, no merging, no `--force`, and only environments it created.
- The lead checks for merged pull requests when you message it. Nothing runs on a schedule yet.

### Reaching it, and what it can reach

- **No open port.** The lead only makes outbound connections to Anthropic. You reach it through claude.ai with your account, so protect that account with two-factor login.
- **Local only, if you prefer:** SSH into the machine and run `claude` in the space folder. Same notes, no Remote Control.
- **Tool servers.** The lead has your claude.ai connectors and Basic Memory. It does not have the tool servers that belong to a repo (a database, a browser): those are inside environments, so that work goes to a worker.
- **GitHub.** The lead uses the machine's `gh` login to read issues and open pull requests. Workers cannot push; `devkit ship` pushes for them.
- **Workers never see a space.** Everything a space adds lives in the space folder. `keeping-the-brain` is not linked into `~/.claude/skills` and is left out of the mirror, so environments get no Basic Memory server, no brain skill and no space files.

### What a space holds

- `CLAUDE.md`: it imports `~/devkit/lead/RULES.md` (the lead's rules, updated with devkit), then has sections for the project.
- `space.toml`: the name, the repos, the areas.
- `decisions/`, `journal/`, `inbox/`, `product/`, `areas/`: the notes. The `keeping-the-brain` skill says how each is written.
- Written by `space new`: `.mcp.json` (Basic Memory, limited to this space), `.claude/settings.json` (the devkit rules, the same rules for `devkit -C ~/repos/<repo>`, the repos as readable folders), and links to the two skills in `.claude/skills`.
- With `--from`, devkit never overwrites the space's own files. It adds what is missing and merges the settings.

### Where it runs

- **On the machine that already runs devkit, when that machine is always on.** One machine driving devkit means one create lock, and the lead shares its config, keys and limits.
- **Only when that machine sleeps** (a laptop): make `devkit-host` with `devkit host create`, and move any automation that creates environments there too. The host has no `env-` prefix, so the environment cap and `destroy --all` never see it. Its size is 2048 MB and 2 cores, or `[host] memory_mb` and `cores` in the server config, or `--memory` and `--cores`.
- **What `host create` copies:** devkit itself (to `~/devkit`), the server config with its paths pointing at the host's own files, the environment SSH key and shared host key, and from the secrets file only the Proxmox and Claude token lines. It installs Basic Memory, runs `devkit setup`, then prints what is left for you.
- **GitHub from the host:** it makes its own key, `~/.ssh/github_ed25519`, and its config names it as `[ssh] github_key`. Add the public key to GitHub (an account SSH key, or a deploy key per repo). Environments borrow it through agent forwarding; it is never copied into one.

### How `lead serve` keeps it running

- The server is `claude remote-control --spawn same-dir --permission-mode default`, run in the space folder.
- `same-dir`, so every chat writes to the same notes. The default pre-created session is kept: the next start brings your open chats back.
- Where the user's systemd manager can linger (already on, or `sudo` without a password): a user unit `devkit-lead@<space>.service` with `Restart=always`.
- Otherwise, with no root: an `@reboot` crontab entry running the server in a restart loop, with its PATH set inline, logging to `~/.cache/devkit/lead-<space>.log`. devkit never asks for root.
- The server runs inside `script`, which gives it a terminal under systemd and cron. It restarts after any exit, because server mode also exits after about 10 minutes offline and the exit code of that is not documented. `lead stop` stops it either way.

### Basic Memory

- It needs Python 3.12 or newer; `--python 3.12` makes uv download one for it, since Debian 12 ships 3.11. `host create` installs it the same way.
- Checked against version 1.0: `basic-memory project add <name> <path>` registers the folder, and `basic-memory mcp --project <name>` limits the server to it.
- Semantic search is on by default in 1.0; `BASIC_MEMORY_SEMANTIC_SEARCH_ENABLED=true` in the space settings turns it on for older versions.
- Basic Memory adds a `permalink` to the frontmatter of every note it indexes. The skeleton's notes already have theirs, so a new space stays clean. Notes written later get one on the next index; commit it with the note.

## Setup

### Before you start

- **A Proxmox server** and a pool for devkit's containers. As root on the server:

  ```bash
  pvesh create /pools --poolid devkit
  pveum user add devkit@pve
  pveum user token add devkit@pve devkit            # prints the token; keep it
  G='--users devkit@pve --tokens devkit@pve!devkit'
  pveum acl modify /pool/devkit            $G --roles PVEVMAdmin
  pveum acl modify /storage/local-lvm      $G --roles PVEDatastoreUser
  pveum acl modify /storage/local          $G --roles PVEDatastoreAdmin
  pveum acl modify /sdn/zones/localnetwork $G --roles PVESDNUser
  pveum acl modify /nodes/<node>           $G --roles PVEAuditor
  ```

  The token can only touch containers in that pool. Put it in your secrets file as `PVEAPIToken=devkit@pve!devkit=<secret>`.
- **A Claude token** for sessions inside environments: run `claude setup-token` and put the result in the same file as `CLAUDE_CODE_OAUTH_TOKEN=...`.
- **An SSH key that can reach your git host**, on this machine. It is lent to environments through agent forwarding and never copied.

### Install

```bash
python3 ~/devkit/devkit.py setup      # first time, anywhere: installs the machine parts
cd <project> && devkit setup           # in each project that has a .devkit.toml
```

Run it yourself, in a terminal. It installs what it can and tells you what is left; run it again until it says everything is in place. It is safe to repeat.

| It checks | And, when missing |
|---|---|
| the `devkit` command on your PATH | links it |
| the devkit skills in `~/.claude/skills` (not `keeping-the-brain`, which only spaces link) | links them |
| Claude Code permission to run devkit, per project | adds allow rules to the project's `.claude/settings.json`; review and commit that file |
| the server config | writes a blank one for you to fill in |
| the SSH keys, the secrets file, the Claude token | says which is missing |
| Proxmox access and a template | says what is wrong, or that `devkit template build` is next |

- The permission rules cover `create`, `list`, `check`, `task`, `report`, `ssh`, `claude`, `code`, `stop` and `start`. `destroy` and `ship` are left out on purpose, so Claude Code still reviews them.
- Permissions are per project, next to the `.devkit.toml` that makes them meaningful: sessions working in that project may create environments, sessions elsewhere may not. Outside a project, setup skips this step and says so.
- Machine-wide devkit rules left by an earlier version are removed from `~/.claude/settings.json`, with a backup.
- Without those rules, Claude Code's auto mode refuses devkit commands from Claude sessions and subagents.
- A Claude session cannot run `setup` for you: changing its own permissions is refused. That is the point of the step being yours.
- Python 3.11 or newer. No dependencies.

### Server config: `~/.config/devkit/config.toml`

`devkit setup` writes a blank one. `[proxmox]`, `[ssh]`, `[secrets]` and `[limits] max_environments` are required; everything else is optional.

```toml
[proxmox]
host = "proxmox.example.lan"
node = "pve"
pool = "devkit"

[ssh]
user = "dev"                        # the user inside environments; created by the template build
key = "~/.ssh/devkit_ed25519"       # reaches environments; made by setup if missing
github_key = "~/.ssh/id_ed25519"    # lent to environments through agent forwarding
authorize = "~/.ssh/authorized_keys" # optional: these public keys may log into environments
host_key = "~/.config/devkit/host_ed25519"  # optional: one SSH identity for every environment, so a reused
                                    # address never trips "host identification has changed"; made if missing

[secrets]
file = "~/my-project/.env"          # where secret values are looked up
proxmox_token_key = "PVEAPIToken"
claude_token_key = "CLAUDE_CODE_OAUTH_TOKEN"

[limits]
max_environments = 3                # running ones; stopped environments do not count
min_free_memory_mb = 2048           # optional: create and start refuse below this

[template]                          # optional; these are the defaults
os_template = "local:vztmpl/debian-12-standard_12.12-1_amd64.tar.zst"   # Debian or Ubuntu; downloaded if missing.
                                    # Proxmox offers only the newest point release: update the name if the download fails
storage = "local-lvm"
bridge = "vmbr0"
interface = "eth0"
disk_gb = 20
cores = 4
memory_mb = 3072
swap_mb = 512
node_major = 22
prepare = []                        # extra commands run as the user while the base is built

[environment]                       # optional; without it environments have the template's size
memory_mb = 3072
cores = 4

[variables]
shared_host = "192.168.1.10"        # usable as {shared_host} in any .devkit.toml

[claude]
mirror = true                       # default; false keeps this machine's Claude setup out
remote_control = false              # default; only useful once an environment has a full claude.ai login

[worker]
claude_args = ["--permission-mode", "auto"]   # default flags for `devkit task` workers; add "--model", "sonnet" for a default model
timeout_seconds = 3600                         # a worker is stopped after this long

[host]                              # optional; size of devkit-host, made by `devkit host create`
memory_mb = 2048
cores = 2

[network]                           # optional; without it environments use DHCP
address = "192.168.1.{vmid}/24"     # container 104 gets 192.168.1.104
gateway = "192.168.1.1"
```

- With `[network]`, keep that address range out of the router's DHCP pool.
- `[template] prepare` is for things your own Claude setup needs in every environment. Example: a Playwright plugin configured for its bundled browser needs
  `npx -y @playwright/mcp@latest --version >/dev/null && node "$(ls -d ~/.npm/_npx/*/node_modules/playwright-core | head -1)/cli.js" install chromium`.

### Project config: `<repo>/.devkit.toml`

Ask Claude to use the `setting-up-devkit` skill, or write it by hand:

```toml
name = "app"                        # optional; defaults to the folder name, names the project's template
repo = "git@github.com:owner/app.git"
base_branch = "development"
workdir = "/home/dev/app"           # where the repo lives inside an environment

note = """
Text for the Claude session inside: shared services, how to run tests, what never to start.
"""

[settings]
source = ".env"                     # on this machine
target = ".env"                     # inside workdir
drop = ["TOOLING_ONLY_TOKEN"]       # never pushed

[settings.force]                    # set to exactly this, added if missing
MYSQL_HOST = "{shared_host}"
EMAIL_SEND_ENABLED = "false"

[settings.replace]                  # plain-text replace inside every other value
"@mongodb:" = "@{shared_host}:"

[template]                          # optional: what `devkit template build` prepares for this project
prepare = [
    "docker compose build -q app",
    "docker compose pull -q redis",
]

[environment]                       # optional: overrides the server's size for this project
memory_mb = 4096

[[tool_servers]]                    # only services that take a key in a header
name = "posthog"
url = "https://mcp.posthog.com/mcp"
header = "Authorization: Bearer {secret}"
secret_key = "POSTHOG_ENV_API_KEY"  # looked up in the secrets file
```

- A project needs no template of its own: without one, `create` starts from the base and clones the repo. A project template saves that clone and keeps Docker images ready.
- `prepare` commands run as the environment's user in the project folder, with the settings file present but every value blank, and that file is removed before the template is frozen.
- devkit always strips its own secrets from the pushed file: the Proxmox token, the Claude token and every tool server key.
- A tool server whose key is missing is skipped with a message.
- A `replace` rule that matches nothing prints a warning.

## Tests

```bash
cd ~/devkit && PYTHONPATH=. python3 -m unittest tests.test_devkit
```
