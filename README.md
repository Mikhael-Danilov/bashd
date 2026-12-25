# bashd — disconnect-proof local & remote bash for agents

One file. Python stdlib only. Two faces: an **MCP stdio server** and a **CLI** over the same
core.

Give an agent a shell on any host and the usual tools break in the same ways: the command dies
with the connection, a timeout kills the work instead of handing it back, `cd` and `export`
evaporate between calls, and one flaky link turns every call into a coin flip. bashd is built
for the opposite assumption — **the network is the least reliable part of the system**:

- **Nothing is lost on disconnect.** All state and all execution live on the *target* host,
  never in the tool process and never anchored to a connection. Drop the link mid-command,
  mid-wait, even mid-start: every call reconnects and resumes by byte cursor.
- **The environment persists by design.** Every command runs inside a named tmux session on
  the target. `cd`, `export`, a venv activation survive across calls, across connections and
  across agent restarts.
- **Timeouts detach, they never kill.** A sync `run` that hits its timeout returns the job id;
  the command keeps running. Output is captured to files with a real exit code, so you can
  read it later by cursor.
- **Retries are safe.** Job ids are client-generated, so re-issuing a start whose connection
  died en route is a no-op, never a double-run.
- **A human can join the same sessions.** `bashd term HOST` attaches an ordinary terminal to
  any session — including the one the agent has been building.

It ships as a single script and an MCP server, so it plugs into any agent harness that speaks
MCP (Claude Code, ZCode, and friends) or can be driven as a plain CLI.

```bash
bashd run web 'make test' --timeout 600     # sync; a timeout detaches and returns the id
bashd run web 'source ~/venv/bin/activate'  # persists in session 'main' for every later call
bashd term web                              # attach your own terminal to that same session
```

## How it works

```
agent ── MCP / CLI ──▶ bashd ──ssh──▶ target host
                                   ├─ tmux -L bashd   persistent sessions (env, cwd survive)
                                   ├─ ~/.bashd/jobs/<id>/  run, out, err, code, lock
                                   └─ ~/.bashd/tmux/<name>.log   session log
```

The connection is a cache. A command is submitted as one short typed line into its session,
with the payload written to the job's files over ssh stdin — the tty never carries the
command itself, so queued input can't be corrupted by concurrent submits. Submits to one
session serialize on a target-side lock, and a job holds its own lock while it runs: that lock
is what lets reads, the fleet overview and prune tell *executing*, *queued* and *dead orphan*
jobs apart. A record whose session died, or whose submit was lost, is finalized as exit `143`
instead of lingering as "running" forever.

Transport is the system `ssh` only (no paramiko): ControlMaster reuse on both legs of a nested
hop, `ServerAlive` keepalives, and cost-ordered multi-path fallback. Host aliases resolve
through your normal ssh config.

## Install

Requirements: `python3` ≥ 3.8 locally; `ssh`; and on **every target** a POSIX shell, `tmux`,
`flock` (util-linux), `base64`, `wc`, `tail`. Nothing is installed on targets — sessions and
job records are created over plain ssh one-liners. Key-based auth only (BatchMode); password
prompts are never attempted.

```bash
install -m755 bashd ~/bin/bashd
mkdir -p ~/.bashd && cp hosts.json.example ~/.bashd/hosts.json   # then edit
bashd selftest                                                    # end-to-end checks, local substrate
```

Or from PyPI once a release is published: `uvx bashd --version`, or `pipx install bashd` to keep
it. CI builds the package and runs the selftest from the installed script on every push
(`.github/workflows/ci.yml`); pushing a `v*` tag publishes it (`.github/workflows/publish.yml`).

The host named `local` always exists and needs no entry.

## Config: `~/.bashd/hosts.json`

```json
{
  "hosts": {
    "web": {
      "ssh": "deploy@203.0.113.10",
      "paths": ["direct", "-J jump@203.0.113.7"],
      "connect": {"timeout_s": 5, "keepalive_s": 15},
      "defaults": {"timeout_s": 300},
      "notes": "prod; never restart nginx outside the maintenance window"
    }
  }
}
```

| Key | Meaning |
|---|---|
| `ssh` | `user@host` **or an alias from `~/.ssh/config`** — keys, ProxyJump and the rest come from OpenSSH itself |
| `paths` | Connection routes, tried cheapest-first; see below |
| `connect` | `timeout_s` (default 8), `keepalive_s` (15), `keepalive_max` (3), `strict_host_keys` (`accept-new`), `control_master` (true) |
| `defaults` | Per-host defaults for calls: `timeout_s`, `ulimit_mb` |
| `notes` | Free text, returned in `run` / `start` / `sessions` responses — fleet gotchas as first-class metadata |

**Paths.** Each call tries the last-good path first (it is *sticky* until it fails), then the
rest cheapest-first. A detached background probe keeps testing cheaper paths (backoff 30 s →
15 min) and re-latches one when it recovers, without blocking any call. Forms — a dict form may
carry **`cost`** (lower = preferred; the default is the position in the list, so order is the
preference order):

- `"direct"` — plain connection to `ssh`;
- ssh args, as a string or list — `"-o HostName=203.0.113.99"` overrides the destination,
  `"-J jump@host"` relays through a jump host;
- `{"args": ["-J", "jump@host"], "cost": 1}` — the args form with an explicit cost;
- `{"hop": "root@relay.example", "hop_args": "-i /root/.ssh/id_ed25519_relay", "cost": 5}` —
  a **nested ssh hop**: ssh to `hop`, then onward to `ssh` (or `"target"`) using the hop's own
  keys. The reliable shape for flaky relays where `-J` forwarding stalls at banner exchange,
  and for keys that live on the relay rather than locally.

`BASHD_HOME` (default `~/.bashd`) holds the config, the sticky-path state and the ControlMaster
sockets — the control plane. The job substrate is always `~/.bashd/` *on each target host*,
including `local`.

## CLI

All output is JSON. Exit codes: `0` ok, `10` still running (detach/timeout), `2` unreachable,
`3` not found, `1` other error.

```bash
# jobs
bashd run web 'make test' --timeout 600        # sync; timeout detaches, returns id
bashd run web 'make test' --session projectA   # isolation: separate env per session name
bashd run web 'make' --cwd ~/app --env DEBUG=1 # cwd/env are applied in the session and STAY
bashd start web 'backup.sh' --id backup-0417   # async; idempotent
bashd wait web:backup-0417 --until regex --pattern '^DONE$' --timeout 3600
bashd read web:backup-0417 --cursor-out 4096   # resumable read from a byte offset
bashd signal web:backup-0417                   # Ctrl-C into the session (code lands as 130)
bashd signal web:backup-0417 --sig KILL         # targeted: the job's own processes die, session lives

# files, over the same paths (nested hops included)
bashd cp build.tar web:/tmp/                   # upload; an existing destination dir receives it by name
bashd cp web:/var/log/nginx/error.log ./       # download
bashd cp ./deploy web:/opt/app                 # directories work too; sizes are verified after

# interactive sessions
bashd start web --mode tty --name ops          # bare interactive session
bashd write web:tty:ops 'sudo journalctl -u nginx -n 50'
bashd read web:tty:ops --screen                # live pane
bashd term web --session ops                   # attach your terminal to it

# fleet
bashd sessions                                 # every host in parallel: running jobs in full,
                                               #   finished summarized, sessions listed
bashd sessions web                             # one host
bashd paths web                                # route table: costs, sticky path, probe backoff
bashd paths web --repath                       # probe cheaper paths now
bashd hosts                                    # the registry

# housekeeping
bashd prune web --keep-last 200                # keep the 200 most recent finished records
bashd prune web --older-than 604800            #   or: only records older than 7 days
bashd prune web --keep-last 200 --dry-run      # report what would go, remove nothing
bashd prune web --stale 3600                   # also reap codeless jobs quiet for 1 h
bashd sessions web --gc 7                      # sessions idle > 7 days (shell at prompt, no job)
bashd sessions web --gc 7 --apply              #   ... and kill them

BASHD_TRACE=1 bashd run web 'true'             # per-ssh-exec timing on stderr: which stage is slow
```

**Session semantics.** `--cwd` and `--env` persist — that is the feature. Commands in one
session queue and run one at a time; parallel work belongs in different sessions. Don't run
a bare `exit`: it kills the session, which auto-recreates on next use with a fresh environment
(its unfinished job records are finalized as `143`). `run`, `read` and `wait` are idempotent
and replayable by cursor — safe to retry after any failure.

**Long waits from an agent harness.** Run the CLI as a background task
(`bashd wait ID --timeout 3600`) and let the harness's task-finished notification be your event
push; through MCP, use `bash_wait` with a modest timeout.

## MCP server

```json
{ "mcpServers": { "bashd": { "command": "/home/you/bin/bashd", "args": ["mcp"] } } }
```

Hand-rolled stdio JSON-RPC (line-delimited), no SDK dependency. Tools, same semantics as the
CLI:

| Tool | Does |
|---|---|
| `bash_run` | Run a command synchronously in a session; timeout detaches and returns the id |
| `bash_start` | Submit without waiting; `mode=tty` with no `cmd` creates a bare interactive session |
| `bash_read` | Output since byte cursors, plus status and exit code; `screen=true` for a tty's live pane |
| `bash_wait` | Block until `exit` / `regex` / `idle`; tolerates link drops mid-wait |
| `bash_write` | Type into a tty session (prompts, REPLs); `append_newline=false` types without Enter |
| `bash_signal` | Job: `INT` = Ctrl-C; `TERM`/`KILL`/`HUP` = targeted at the job's processes. Tty: `INT` = Ctrl-C, anything else kills the session |
| `bash_cp` | Copy a file or directory to or from a host over its configured paths (`host:path` on one side) |
| `bash_sessions` | Fleet overview; `gc_days` / `gc_apply` reap idle sessions |
| `bash_prune` | Remove finished job records and dead-session logs; `keep_last`, `older_than_s`, `dry_run` |
| `bash_hosts` | Registry plus route state; `repath=true` probes cheaper paths now |

**Calls never outlive their budget.** A harness tool ceiling kills the call and the response
with it — job id included — leaving work running somewhere on the target. So `bash_run` and
`bash_wait` keep a wall budget of their own (160 s by default; `BASHD_MCP_BUDGET_S` overrides,
`0` disables): submit and every poll are cut to fit it, and the call returns *before* the
ceiling with `status: "running"`, `timed_out: true` and the id to resume by. Set it a little
under your harness's ceiling if that is lower. A cold link plus a nested hop can take tens of
seconds to connect, so still prefer `bash_start` + `bash_wait` for genuinely long jobs.

## `bashd term`: a terminal over a bad link

```bash
bashd term HOST [--session main] [--mode auto|live|turn] [--no-wire] [--scrollback 4096]
```

Attaches your terminal to a persistent session — the same substrate the agents use, so you can
join `main` and see the environment every `bashd run` built. It is a turn-based terminal that
behaves like an ordinary one over a good connection:

- **live mode** — raw byte passthrough both ways: pushed output deltas make echo latency ≈ one
  round trip; every keystroke, arrow key, Ctrl-C and full-screen app (vim, htop) works as over
  ssh, and resizing your terminal resizes the remote pane. Chosen automatically when the
  measured RTT is healthy (< 0.7 s on the wire, < 0.25 s on per-call ssh, always for `local`).
- **turn mode** — a local line editor (history, Ctrl-A/E/U/K/W, arrows, Home/End), so only
  **Enter** and **Ctrl-C** ever cross the network, one small frame each. Built for very slow or
  unstable links, where per-keystroke round trips and remote echo are torture. Output still
  streams as it is produced. Chosen automatically when RTT is high, or after two link drops
  within two minutes (auto-degrade, never auto-upgrade).
- **Escapes:** `~.` detach (the session lives on), `~l` / `~t` switch input mode, `~i` link
  stats, `~~` a literal tilde. In turn mode type them as a line + Enter; in live mode they are
  the first keys after a fresh line, ssh-style.

**The wire transport** behind it is built for extremely slow and unstable networks: one
long-lived `ssh -C` channel running a tiny target-side agent, instead of one ssh exec per
operation. Frames are single text lines; payloads are base64, gzip-tagged when that is smaller.
The agent pushes output deltas at 10 Hz (a POSIX-sh flavor without push covers targets that
lack bash). If the channel dies it is re-spawned over the next configured path and output
resumes from the last delivered cursor — nothing is lost or duplicated, because the session and
its log live in target-side tmux the whole time. Input queued locally while the link was down
flushes on reconnect; input that was *sent but not acked* when the link died is reported and
dropped, never replayed — a replayed Enter could execute a line twice. `--no-wire` forces the
classic one-ssh-exec-per-operation transport: same UX, higher latency, no long-lived channel.

A human typing into a session *while an agent submits a job into it* interleaves on the pty
like two typists — use a separate `--session` for interactive work if that matters.

## Requirements & limits

- **Session-lifetime file-size cap.** Sessions start with a *soft* `ulimit -f` of 512 MB
  (`ulimit_mb` per host) so a runaway command can't fill the target's disk unwatched. It binds
  every file a session process writes, not just captured output — raise it inside the session
  (`ulimit -f unlimited`) when a job legitimately writes big files.
- **One command at a time per session.** Extras queue in the shell in order. Several clients may
  submit concurrently — they serialize on the target-side lock.
- **Sessions survive any disconnect, not a target reboot.** Job records persist and are
  finalized as `143` on read, on `sessions` and at prune. A submit whose typed line was lost is
  healed by the same rule after a 15-minute grace (lock free, files quiet, nothing executing in
  its session).
- **Stopping a job.** `INT` is Ctrl-C into the session: the line aborts and the code lands as
  `130`. `TERM`/`KILL`/`HUP` are *targeted*: the job's own processes get the signal, the session
  and its environment stay alive, and the rest of the line is interrupted. Two limits: a next
  step that starts instantly may still run (the interrupt lands milliseconds later), and a job
  whose shell ignores SIGINT (`trap '' INT`) shrugs the interrupt off — kill its session then.
  Needs Linux `/proc` on the target; elsewhere these signals fall back to Ctrl-C.
- **Linux-ish targets.** `stat -c %Y`, `flock`, `tar` and a slash-free `$HOME` are relied on.
  `term` needs a POSIX terminal on the client. `cp` moves file content, permissions and symlinks
  — not ownership — and cannot copy between two remote hosts in one call.
- **Nothing is sandboxed.** bashd runs exactly what it is told, as the ssh user, with that
  user's privileges — the same trust level as handing out ssh. Point it at hosts you are willing
  to let an agent shell into.

## Status

v0.4.5 · selftest 38/38 · MIT (see `LICENSE`). In daily use across a small fleet since
September 2026 over links ranging from LAN to multi-hop relays of several hundred milliseconds.
History and field notes: [`CHANGELOG.md`](CHANGELOG.md). Design rationale and the tool survey
that motivated it: [`docs/RESEARCH.md`](docs/RESEARCH.md).
