---
name: h255-host
description: Host or move one service onto the owner's H255 homelab (Docker VM 102, a `<name>.home.arpa` HTTPS domain through Caddy, daily DB backup to the NAS outside its 23:00-08:00 JST quiet hours). Use when the user says "host / move / deploy this service to the H255", "VM 102", "put X on a home.arpa domain", "stop serving from the 5090", "搬上 H255", "喺 H255 host", or asks where a new always-on service should run. Not for VM 101 GPU or Windows work details, and not for rebooting the H255 host.
---

# Host a service on the H255

The owner runs a small homelab (one mini PC, called the H255, running Proxmox). Two services already moved onto it by the same recipe. This skill is that recipe, so nobody re-derives it. Facts such as addresses, ports in use and sizes go stale, so they are **not** copied here: read them from the fact homes below.

## Fact homes (read before anything else)

| What | Where |
|---|---|
| Addresses, logins, machine map | `my-infrastructure` repo, `CLAUDE.md` section 1 |
| Placement rule, measured limits, plan table | `my-infrastructure` repo, `HOSTING.md` |
| Current state, locked decisions, traps | `my-infrastructure` repo, `TRACKER.md` (section 4 decisions, section 5 traps; search it, it is large) |
| Caddy table of domains | `my-infrastructure` repo, `setup/tls-caddy.html` |
| Reference code A (web + DB, 2026-12-12) | repo `my-gameplay-tracker`: `scripts/h255.sh`, `deploy/h255/`, `src/lib/write-guard.ts`, `docs/specs/2026-12-11-h255-hosting.md` |
| Reference code B (web + DB, 2026-12-09) | repo `natural-japanese`: `deploy/h255/` including `backup/` |

On the owner's Windows PC the infra repo is `D:\git\10-my-infrastructure`. On any other machine, find the `10-my-infrastructure` checkout under the git folder. Never paste an address, login or port into a public file: the skills repo is public, and so is anything you copy from here.

## Rules that hold for every step

- **No live change on the H255 before the owner says yes** (Step 2). Read-only measuring is fine.
- **Never reboot the host or restart VM 101 alone.** A host power-off takes the whole home's internet down (the router lives on it).
- **Do not run `rm -rf`, heredocs or `node -e` in commands**; write helper scripts to files. Use absolute paths, not `cd X && ...`.
- **Stop only the processes you started or identified by port.**
- **One commit per concern** in the service's repo, following that repo's own commit and push rule.
- **Never port-forward.** The apps usually have no login; LAN only (optionally Tailscale, owner's choice).
- **NAS quiet hours: nothing reads or writes the NAS between 23:00 and 08:00 JST** (owner rule 2026-12-12: the disks are loud at night). Schedules go between 08:00 and 23:00, every NAS script skips by itself inside the window, and an agent session waits until 08:00 before a manual backup, restore drill or copy.

## Step 1: Classify the service and pick modules

| Shape | Example | Home | Modules |
|---|---|---|---|
| Web + DB | natural-japanese, my-gameplay-tracker | VM 102 `docker` | web, db |
| Web, no DB | a read-only page | VM 102 | web |
| Background worker, no web | telegram-media-bot crawlers | VM 102 | secrets, jobs (health = a log line or heartbeat file, no Caddy) |
| Needs Windows or the 780M GPU | Baidu Netdisk client, AMF watermark | VM 101 | Out of this skill except placement. Must tolerate VM 101 being off. Never restart VM 101 alone. |
| Linux service without Docker | Caddy | its own unprivileged LXC | Never Docker inside an LXC. |

Modules (a service takes the ones that apply):

| Module | Means |
|---|---|
| `web` | Domain, Caddy block, Host/Origin write guard |
| `db` | Move the data, single master, **scheduled NAS backup (mandatory)**, restore drill |
| `secrets` | `.env` file kept outside git and image |
| `jobs` | Cron-like work becomes a systemd timer on the VM |

**Hard requirement:** every service with a `db` module gets a scheduled backup to the NAS (systemd timer on VM 102, daily, between 08:00 and 23:00 JST). The move is **not done** until Step 6 passes. If the owner wants to skip it, that is a decision to record, not a silent omission.

A mixed service (a bot with a web dashboard and Baidu client jobs) is split per component: one plan row each (Step 2).

## Step 2: Measure, plan, then wait for the owner's yes

Measure (read-only):

| What | Command (run through the SSH login from the machine map) |
|---|---|
| Guest list, host RAM, disk pools | the command in `HOSTING.md` section 1 |
| Ports already in use on VM 102 | `docker ps --format '{{.Names}} {{.Ports}}'` |
| RAM in use (VM 102 has a small fixed RAM; every service counts) | `docker stats --no-stream` and `free -m` |
| Disk free | `df -h /` |

Then send the owner **one message** containing:

1. The `HOSTING.md` section 3 plan table, one row per component: what it does, needs Windows?, needs GPU?, disk, 24/7 or scheduled, proposed home, why.
2. One batch of decisions, each with a default, so the owner can answer "rest default":

| # | Decision | Default |
|---|---|---|
| 1 | Domain name | `<name>.home.arpa` |
| 2 | Host port | next free port above the highest one in use |
| 3 | Is the H255 the single source of truth, and does the old machine stop serving? | yes, yes |
| 4 | LAN only, or also Tailscale? | LAN only |
| 5 | Backup time (`db` services; the backup itself is mandatory) | daily between 08:00 and 23:00 JST (never in the NAS quiet hours), 10 minutes apart from other projects' backups (natural-japanese 22:30 JST, gameplay 22:40 JST) |

3. An **unknown-unknowns table**: what the agent adds by its own judgement / why / what it costs (minutes, files, RAM). Example row: "restore drill, proves the backup can be read back, 10 minutes". Additions the owner did not ask for are labelled, so he can cut them.

After the yes, write `docs/specs/<date>-h255-hosting.md` in the service's repo: Goal, a Decisions table with **who decided each row** (owner, with the quote and date, or agent assumption), Verification, Fallback, Risks. Reference A is the model.

## Step 3: Build in the service's repo

| File | Must have |
|---|---|
| `deploy/h255/Dockerfile` | Runs as non-root uid 1000 (matches the VM user, so bind-mounted files stay editable); pinned package-manager version; frozen lockfile; a build-time check that native modules load (A: `check-sqlite.cjs`) |
| `deploy/h255/compose.yaml` | `name: <project>`; one service; `ports: "<hostport>:<containerport>"`; bind mount `/srv/<project>/data:/data`; `restart: unless-stopped`; `env_file:` if `secrets` |
| `.dockerignore` | Never ship `.env*`, local DB files, `reference/` |
| `scripts/h255.sh` | Modelled on A. Commands: `init`, `deploy`, `status`, and for `db`: `pull-db`, `run-node`, `install-backup` |

`h255.sh` rules:

- `init` creates `/srv/<project>/...` with the right owners; safe to repeat.
- `deploy` = `git archive HEAD | ssh ... docker build -` (no `git push` needed). It refuses a dirty tracked tree (it ships HEAD only), refuses if the data dir or DB is missing (an empty DB created by the first write would look like the master), then `docker compose up -d`, then a health-check loop on a real page, and only after the health check passes:
  - `docker image prune -f`
  - `docker builder prune -f --max-used-space 2gb` (owner rule for every VM 102 project: no build cache pile-up)
  - print `docker system df`
- `status` prints container state, the last 20 log lines, and the **age of `last-ok`** (see Step 6).

Per module:

- `web`: the app's Host/Origin allow-list (the write guard) must include the new domain. Caddy passes the original Host header. Add tests: the new domain passes; the raw `<VM address>:<hostport>` and a forged Host get 403 (see A: `src/lib/write-guard.ts`).
- `secrets`: `scp` the `.env` to `/srv/<project>/.env`, `chmod 600`, owner uid 1000, referenced by `env_file:`. Never in git, the image or the archive.
- Tests, lint and typecheck pass before the first deploy.

## Step 4: Cut over (`db`)

Same order every time, one evidence line each:

| Time | What | Evidence line |
|---|---|---|
| T+0 | Find the old server's process by its port; stop only that PID (and its child) | the PID and port, then the port is free |
| T+1 | Check no pending journal (`*.db-wal` or `-journal`) next to the DB | `ls` output |
| T+2 | `h255.sh init`, `scp` the DB, `sha256sum` on both sides must match, owner uid 1000 | both hashes |
| T+3 | `h255.sh deploy`, health 200 | the health line |
| T+4 | Row count per table, old copy vs VM copy, must match (read-only script) | both counts |

**Single master from now on.** The service repo's `CLAUDE.md` says: data changes run on the VM (`h255.sh run-node <file.cjs>`); the local DB is a snapshot refreshed by `pull-db`. Keep the old DB file untouched for 7 days as the rollback (agent addition, owner approved 2026-12-12).

## Step 5: Domain (`web`)

On the Caddy container (CT 201; reach it through the Proxmox host, see the machine map):

1. Back up `/etc/caddy/Caddyfile` to `Caddyfile.bak-<YYYYMMDD>`.
2. Append one block, with a comment saying what it is, which project, LAN only, and the date:

```
<name>.home.arpa {
    tls internal
    reverse_proxy <VM 102 address>:<hostport>
}
```

3. `caddy validate`, then reload.

No DNS change is needed: the OpenWRT wildcard already sends every `*.home.arpa` name to Caddy. Devices that never installed the Caddy root CA show a certificate warning; that is a device fact, not a failed deploy (see `TRACKER.md`).

## Step 6: Scheduled NAS backup (`db`, mandatory)

Reference: A `deploy/h255/backup/gameplay-backup.{sh,service,timer}`; B `deploy/h255/backup/nj-backup.*`.

| Requirement | Detail |
|---|---|
| Schedule | A systemd `.timer` on VM 102, `<project>-backup.timer`, daily between 08:00 and 23:00 JST; the time was chosen in Step 2 and must not overlap another project's backup (they share the NAS mount credentials). The VM clock is UTC: gameplay `OnCalendar=*-*-* 13:40:00 UTC` = 22:40 JST. |
| Quiet-hours guard | The script's first step skips (exit 0, NAS untouched, `last-ok` unchanged) when the Tokyo hour is 23-07: `Persistent=true` fires a missed run when the VM boots, possibly at night. Copy A's `in_quiet_hours` (with its `NOW_HOUR_JST` test override) and test hours 07, 08, 22, 23. |
| Consistent copy | The database's own backup API (SQLite online backup, in A `backup-db.cjs`), never `cp` of a live file |
| Copy to the NAS share | Copy to a `.part` name, rename, then `sha256sum` the NAS file against the VM file; mismatch = delete the NAS file and fail |
| `last-ok` | Write `/srv/<project>/backups/last-ok` **only after** the sha256 match |
| Retention (what gameplay's script does) | NAS: newest **30** daily copies; VM: newest **7** copies (`KEEP_NAS=30`, `KEEP_LOCAL=7`, pruned only after a verified copy). Read the script of the project you copy from and state its numbers; do not invent others. |
| Freshness | `last-ok` older than **26 h** = backup failing. `h255.sh status` must print the age of `last-ok` and say FAILING past 26 h. (A's `status` currently prints the `last-ok` timestamp only; a new service should print the age too.) |
| First run | Start the service once by hand and show the NAS file, the matching sha256 and the updated `last-ok` |
| Restore drill (agent addition, owner approved 2026-12-12) | Copy the NAS file back into a temp folder, open it read-only, row count per table equals the live DB |
| Alert gap | The Telegram watchdog `nj-backup-watch.sh` hardcodes "natural-japanese" and is not generic. Until a generic one exists, say in the report: no alert, the detector is `last-ok` age only. |

Install with `h255.sh install-backup` (A): service, timer and script on the VM, `systemctl enable --now <project>-backup.timer`.

Safety trap in the backup script: the data directory is writable by the container, so a root script on the host must not follow paths inside it (a symlink could point anywhere). Read the file through the container into a root-owned staging file, and run local pruning inside the container (A does both).

## Step 7: Verify end to end

All of these, with evidence. "It works" without what was run does not count.

| Check | Pass looks like |
|---|---|
| `curl` the https domain | 200, and TLS verify code 0 (on a machine that trusts the Caddy CA) |
| A real write in the owner's Chrome (claude-in-chrome MCP), then undone | row count before / after / after undo, owner's data unchanged |
| Negative: write straight to `<VM address>:<hostport>`, and write with a forged Host | both 403 |
| `docker images` | no `<none>` images |
| `docker system df` | Build Cache reclaimable about 2 GB or less |
| `docker stats --no-stream` | RAM after, written into the report (VM 102 shares its RAM) |
| **Scheduled NAS backup** | `systemctl list-timers <project>-backup.timer` shows the next run (timer enabled); the first manual run produced a NAS file with a matching sha256 and an updated `last-ok`; `h255.sh status` shows its age |
| Old machine | server stopped; any launcher or bookmark now opens the new URL |

## Step 8: Docs in the same piece of work

Owner rule: docs follow decisions; text that is no longer true is deleted.

| Where | What |
|---|---|
| Service repo `CLAUDE.md` and `AGENTS.md` | "Where it runs", commands, traps, and **the backup schedule written out** (for example gameplay: 13:40 UTC = 22:40 JST daily, skipped 23:00-08:00 JST, NAS keeps 30, VM keeps 7, `last-ok` over 26 h = failing) |
| Service repo `deploy/h255/README.md` | Runbook: first-time setup, deploy, restore from the NAS |
| `my-infrastructure` repo | `CLAUDE.md` section 1 VM 102 row; `HOSTING.md` VM 102 row; `TRACKER.md` (Caddy row and a row for the new name); `setup/tls-caddy.html` table row. Commit and push that repo to `main` (its own rule). |
| Owner's vault | Daily log, and todo lines for open gaps (for example the missing alert) |

## Step 9: Report to the owner

1. Line 1: the clickable URL (full `https://<name>.home.arpa/...`).
2. Evidence lines from Step 7, each with what was run.
3. **Backup schedule stated explicitly** (time in UTC and JST, retention, where `last-ok` lives, how to see its age), plus the alert gap.
4. What was the owner's request, and what were the agent's additions (so he can cut them).
5. Open gaps.
6. The rollback below.

## Rollback

1. Restore `Caddyfile.bak-<date>` on the Caddy container and reload.
2. `docker compose -p <project> down` on VM 102.
3. If writes happened on the H255, run `pull-db` first, then restart the old server on that copy. Otherwise restart the old server on the untouched old DB.
4. Disable the timer: `systemctl disable --now <project>-backup.timer`.

## Traps already paid for

| Trap | Fix |
|---|---|
| Git Bash with `MSYS_NO_PATHCONV=1` passes `/d/git/...` unconverted to `git.exe` | Take the repo root with `pwd -W` (gameplay commit 07ee46a); Linux paths in `ssh` commands also need `MSYS_NO_PATHCONV=1` |
| An app that dumps JSON next to its DB overwrites committed files when the DB copy sits inside the repo | Copy the DB to a temp folder when testing |
| A dev server on another port, or the raw VM address, gets 403 | By design (write guard); not a bug |
| `.sh` files with CRLF break on the VM | Keep them LF: check `.gitattributes` and count CR bytes in the archive (zero) |
| Stopping the wrong process | Stop only the PID found by its port, or one you started |
| RAM | Every service on VM 102 shares one small fixed RAM; check `free -m` before adding another |
| Two backups mounting the NAS at the same path | Use a project-specific mount point (A: `/mnt/nas-backup-gameplay`) |
| Deploy that prunes before the health check | Prune only after a 200, so a broken deploy keeps its evidence |
