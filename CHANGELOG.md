# Changelog

Field notes from real use are folded into each entry — most fixes below exist because
something broke on a real link.

## 0.4.5 — 2026-12-25

Chosen from a week of real usage (552 calls, 94% of them `bash_run`): three things that
actually cost time, and packaging.

- **Wall budget for MCP calls.** 13 calls a week were killed by the harness's 180 s tool
  ceiling, and a killed call loses the response — job id included. `bash_run` and `bash_wait`
  now cut themselves off inside a budget (default 160 s, `BASHD_MCP_BUDGET_S`) and return
  `running` + `timed_out` + the id first. A path cut by the deadline no longer counts as a
  wedged ControlMaster.
- **`bashd cp` / `bash_cp`** — copy a file or directory to or from a host over that host's
  configured paths, nested hops included: a tar stream through the same ssh argv every other
  call uses, so targets need nothing new but `tar`. The far side unpacks into a temp dir and
  renames, so a transfer that dies mid-stream never leaves a half-written destination; sizes
  are verified after. Verified on the fleet in both directions, including through a nested hop.
- **Targeted job kill.** `signal` on a job with `TERM`/`KILL`/`HUP` now signals the job's own
  processes (found through the job lock they inherit) instead of only sending Ctrl-C; the
  session and its environment survive. Limits are documented in the README. First field use,
  minutes after it was written: a session had been blocked for six hours by one CPU-spinning
  process in a job's pipeline; the targeted kill freed it and the queued commands ran.
- **Packaging:** `pyproject.toml`, CI (selftest on Python 3.8–3.13, package build and an
  install-from-wheel check) and a tag-triggered PyPI publish workflow using trusted publishing.
- `selftest` prints a traceback on failure with `BASHD_TEST_TRACE=1`.

## 0.4.4 — 2026-12-25

Tidy-up ahead of public announcement; no behavior changes beyond clearer errors.

- Docstring pointed at a placeholder repo URL; now the real one. Version-number chatter
  removed from user-facing help, error messages and MCP tool descriptions.
- Clear errors for bad input instead of a traceback or a silent oddity: a `paths` dict without
  `args` or `hop`, an unknown signal name, an ill-formed `--env` key.
- README restructured as a front page (what / why / how it works / usage); history moved here.
- New selftest for input validation (35/35).

## 0.4.3 — 2026-12-21

A usage review after three months found per-call latency on busy hosts had crept to 11–14 s.

- **No fork per job record.** Every submit forked `cat` + `dirname` once per record, so a host
  with ~2000 records paid 11–14 s per call and the fleet overview took minutes. Submit,
  overview and session listing now use shell builtins and fork only per *running* record
  (`true` on that host: 11 s → ~1.5 s).
- **Bounded fleet probe.** Whole-fleet `sessions` stacked per-path timeouts (6 paths × 15 s+)
  and hit the MCP call ceiling; it is now capped at 25 s per host across all paths.
- **Routine pruning.** `prune --keep-last N`, `--older-than S`, `--dry-run` — prune used to be
  all-or-nothing, so nobody ran it and records piled up.
- **`sessions --gc DAYS [--match GLOB] [--apply]`** reaps idle one-off sessions (shell at
  prompt, no job). Dry-run by default.
- **Soft file-size cap.** The 512 MB `ulimit -f` is now soft (`ulimit -S -f`). As a hard limit
  it bound every file a session process wrote, and a >512 MB model-cache write died with
  SIGXFSZ twice.
- **`BASHD_TRACE=1`** prints per-ssh-exec timing — the first tool for "why is this host slow".

## 0.4.2 — 2026-11-13

Three defects hit while onboarding a host over a two-hop chain.

- **Wedged ControlMaster self-heal.** Days-old mux masters blackholed every call while raw ssh
  to the same target worked. On exec timeout the master is now reset (named sockets) or swept
  (`%C`-templated ones); the attempt trail records `timeout(mux-reset|mux-sweep)`.
- **No blind submit.** A submit returning rc 0 with no result marker (output lost in transport)
  used to leave a zombie "running" record; it now refuses.
- **Vanished records fail fast.** A job dir gone target-side drained the whole wait timeout;
  `run` and `wait` now return `status: "vanished"` after 3 strikes.

## 0.4.1 — 2026-10-02

- **Submit-lock poisoning.** The per-session submit lock was held on fd 9 while forking the
  tmux server; the new server inherited the locked fd and held the lock for its lifetime, so
  every later submit to that session blocked for 50 s. The fd is now closed across that fork.
  Regression test replays the incident.

## 0.4.0 — 2026-09-29

- **`bashd term`** — a human terminal on any persistent session: live (raw passthrough) over
  good links, turn mode (local line editor) over bad ones, auto-selected and switchable at
  runtime with tilde escapes.
- **The wire transport** — one long-lived ssh channel running a target-side frame agent:
  gzip-tagged payloads, 10 Hz output push, reconnect-and-resume by byte cursor. Verified over a
  ~200 ms two-hop relay link including forced mid-stream channel death (0.9 s reconnect,
  byte-exact resume).
- **Fix:** `write` with `append_newline=false` always pressed Enter.

## 0.3.1 — 2026-09-28

Root-caused the "stuck running forever" class (16 records on one host) to three races around
typed submits.

- **One-line submits.** The exit-code capture used to be a separate typed line queued behind
  the command; queued tty input can be discarded (input-buffer overflow under concurrent
  submits, SIGINT flush). Command payload and cd/env now travel in the submit script over ssh
  stdin — the tty carries ~230 bytes per job.
- **Per-session submit lock** covering session creation, busy-clear and typing.
- **The orphan rule:** a codeless job with a free lock, quiet files and nothing executing in its
  session is finalized as `143` after a 15-minute grace.
- **Readable overview:** running jobs in full, finished jobs summarized.
- Concurrency-stress verified: 10 × 6 concurrent submits, zero lost or stuck jobs.

## 0.3.0 — 2026-09-27

- **Cost-aware routing with auto re-latch.** Per-path `cost`, sticky path, detached background
  probe that promotes a recovered cheap route without blocking any call. `bashd paths
  [--repath]`.
- **Mid-command failover.** `run` retries its idempotent submit across short outages; errors
  carry a per-path attempt trail; `run` / `wait` report `link_drops` / `link_recovered`.

## 0.2.1 — 2026-09-26

- Dead-session job records finalize as `143` everywhere (read, sessions, prune).
- `prune --stale SECONDS` for wedged executors.
- ControlMaster on the inner leg of nested-hop paths (warm hop call 9.8 s → 2.7 s).

## 0.2.0 — 2026-09-24

The persistent-session model: every command runs inside a named tmux session on the target, so
cwd, exports and venvs persist across calls and connections. Fleet-tested the same day over
real ssh, including transparent fallback to a second-choice relay path.
