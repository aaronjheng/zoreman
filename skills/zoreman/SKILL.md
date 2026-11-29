---
name: zoreman
description: >-
  Runs Procfile-based applications with `zoreman`, the foreman/goreman clone in Zig from
  aaronjheng/zoreman: validates a Procfile with `zoreman check`, starts every entry with
  `zoreman start` (one `/bin/sh -c` child per line, auto-assigned `PORT` 5000/5100/…, `.env`
  merged into the children, prefixed log lines), drives the running supervisor from another shell
  with `zoreman run add|list|status|start|stop|restart|stop-all|restart-all` over its TCP RPC port,
  and exports the Procfile with `zoreman export upstart`. Use when the user asks to write or
  validate a Procfile, run several development processes together (web, worker, …), give each one
  a port, load `.env` into them, see which are running, add or restart one without touching the
  others, stop everything, set up shell completion for process names, or troubleshoot
  `ConnectFailed`, `InvalidServerAddress`, `UnknownProc`, `no proc specified`, `unknown proc`, `empty command in Procfile`, `duplicate proc name`, `no valid entry`,
  `Could not parse Option`, or a supervisor that will not exit. Not for foreman, goreman,
  overmind, hivemind or nf themselves, not for systemd, supervisord, pm2, Docker Compose or
  production process management, and not for Go's `net/rpc` (zoreman's wire format is private).
license: BSD-3-Clause
metadata:
  version: "1"
  repository: https://github.com/aaronjheng/zoreman
---

# Zoreman

`zoreman` is a [foreman](https://ddollar.github.io/foreman/) clone in Zig for macOS and Linux,
modelled on [goreman](https://github.com/mattn/goreman). One supervisor runs in the foreground,
turns each `Procfile` line into a `/bin/sh -c` child in its own process group, pipes the
children's stdout and stderr into prefixed log lines, and listens on a TCP port so that
`zoreman run` can control it from another shell. There is no daemon mode, no config file, no
`web=5` concurrency, no `--no-color`/`--json`/`--prefix` flags, no pidfile and no confirmation
prompt. It does the foreman thing and exits.

## Check which binary you have

```bash
command -v zoreman
zoreman version        # 1.0.0
```

- `version` is a subcommand; there is no `-v`/`--version`. `completion bash|zsh|fish` prints a
  completion script (hidden from the usage); it completes process names from the Procfile.
- `-h`, `--help`, `help`, `usage` and a bare `zoreman` print the usage to **stderr** and exit
  `0`. `zoreman help start` is not per-command help: it prints an `error(cova)` line plus the
  root usage, also exit `0`.
- Only `check`, `start` and `export` read the Procfile. `run` talks to a port, so it works from
  any directory once `-p` (or `GOREMAN_RPC_PORT`) points at the supervisor.

Coming from foreman or goreman, the differences that bite first:

- `-p` is the **RPC** port (goreman's meaning, default `8555`), not the base port as in
  foreman. The base port is `-b/--baseport`.
- Options must precede the subcommand; `foreman start -p 3000`-style tails are rejected.
- `run` is goreman's RPC client, not foreman's one-off `foreman run COMMAND`; `zoreman run
  rails console` answers `zoreman: unknown command`.
- No `-c/--concurrency`, `--formation`, `--timeout` (SIGKILL is fixed at 10 s), `--no-color`,
  `.foreman`/`.goreman` config file or `export systemd/launchd/runit/supervisor`; only
  `export upstart`.
- Stricter Procfile: `name:` with an empty command is an error instead of an empty shell.

## Install

Zig 0.17 or later:

```bash
git clone https://github.com/aaronjheng/zoreman && cd zoreman
zig build -Doptimize=ReleaseSafe
# binary: zig-out/bin/zoreman
```

## Flags go before the subcommand

Every option lives on the root command. This is the most common mistake:

```bash
zoreman -p 9555 run list     # correct
zoreman run list -p 9555     # error(cova): Could not parse Option '-p'.  + usage, exits 0, does nothing
```

A misplaced flag is easy to miss: zoreman prints the subcommand's usage and exits `0`. Boolean
options need `=`: `--logtime=false` works, `--logtime false` is
`Unrecognized Argument 'false'`, and a bare `--exit-on-error` means `true`. `-p 9555`, `-p=9555`
and `-p9555` are all accepted. When in doubt write `--flag=value`.

## Core workflow

```bash
# 1. Procfile: one `name: command` per line; commands run through /bin/sh -c
printf 'web: python3 -m http.server $PORT\nworker: ruby worker.rb\n' > Procfile
printf 'DATABASE_URL=postgres://localhost/myapp\n' > .env

zoreman check                   # valid procfile detected (web, worker)

zoreman start                   # foreground; blocks until every child has exited
# info(zoreman): Starting web on port 5000     (stderr)
# 13:06:37   web | ...                         (stdout, ANSI-colored, UTC clock)

# 2. From another shell, against the RPC port (default 8555):
zoreman run status              # *web\n*worker   (* = running, space = stopped)
zoreman run restart worker      # SIGINT, wait for exit, respawn on the same port
zoreman run stop web            # SIGINT to the process group, SIGKILL after 10 s
zoreman run start web           # respawn a stopped process
zoreman run add newproc        # register + start a process added to the Procfile after start
zoreman run stop-all            # the supervisor exits once everything has stopped
```

`start` blocks for as long as any child runs. From an agent step, run it in the background with
its output redirected to **two separate files**, give it a port of its own, and drive it with
`run`:

```bash
nohup zoreman -p 9555 start > /tmp/zoreman.out 2> /tmp/zoreman.err &
zoreman -p 9555 run status
```

Do not merge the two streams into one file with `2>&1`: the stdout and stderr writers do not
share a file offset and overwrite each other's lines (a pipe such as `2>&1 | cat` is fine).

## Route by task

| The user wants to… | Read |
|---|---|
| write or fix a Procfile, load `.env`, control `PORT` | [references/procfile.md](references/procfile.md) |
| use a subcommand, flag or `GOREMAN_*` variable, shell completion | [references/commands.md](references/commands.md) |
| export upstart files | [references/commands.md](references/commands.md#zoreman-export-format-location) |
| parse log output, strip ANSI, talk to the RPC port directly | [references/output.md](references/output.md) |
| understand an error message or exit code | [references/output.md](references/output.md#errors) |

## Behavior that matters before you promise something

- **The managed set is the processes named on `start`.** `zoreman start web` ignores `worker`:
  `run list` shows `web` only and `run start worker` fails with `UnknownProc`. `PORT` follows
  the position in that started list — `zoreman start worker` alone gets `PORT=5000`, not `5100`.
  `run add NAME` extends the set from the Procfile **as it is on disk now**: a new name is
  registered (next `PORT`, `5100`, `5200`, …) and started; a stopped one is refreshed with the
  edited command and started; a running one is left alone (`add` again after it stops). `.env` is
  not re-read.
- **After `run stop` or `stop-all` the supervisor lingers up to 10 s.** The RPC port is released
  and `info(zoreman): Supervisor stopped` is printed at once, but the process only exits once
  its SIGKILL timers have fired. Do not wait for the PID; the Ctrl-C path exits immediately.
- **Children get the whole environment**: the supervisor's environment, then `.env` on top, then
  `PORT`. Secrets in `.env` are visible to every child and to anything that prints the
  environment.
- **Stop is SIGINT to the process group, SIGKILL after 10 s.** SIGINT, SIGTERM or SIGHUP sent to
  the supervisor stop all children the same way but **without** the SIGKILL escalation: a child
  that ignores SIGINT keeps the supervisor alive forever, and a second Ctrl-C changes nothing.
  Fall back to `kill -KILL` on the supervisor and then on the child; `run stop` is the safer path.
- **Exit codes are not recorded.** A child that exits simply loses its `*` in `run status`; its
  last output is in the supervisor's stdout. With `--exit-on-error=true` (default `false`) the
  first non-zero exit that the supervisor did not ask for stops every child and makes `start`
  exit `1`.
- **The supervisor exits by itself when the last child stops** (`--exit-on-stop=true`, the
  default). Pass `--exit-on-stop=false` to keep it alive so that `run start` can bring a process
  back.
- **One RPC port per supervisor.** A second `zoreman start` on the same port keeps running but
  is unreachable through `run`: on Linux it logs `error(zoreman): rpc listen 0.0.0.0:<port>: …`;
  on macOS the bind silently succeeds and the first supervisor receives every connection. Give
  each supervisor its own `-p`.
- **Logs are colored and on UTC time.** Lines look like `\e[32m13:06:37   web | \e[m…`: the
  clock is UTC, not local time; the name is right-aligned to the longest name; colors cycle
  green, cyan, magenta, yellow, blue, red by position. `--logtime=false` drops the clock only.
  Strip ANSI before parsing: `perl -pe 's/\e\[[0-9;]*m//g'`.
- **`.env` is looked up in the working directory**, not next to `-f PATH`; paths are resolved
  after `--basedir` changes directory. `export` is the exception: it inlines the `.env` next to
  the Procfile.
- **`run` has no connect timeout.** Against an unreachable `GOREMAN_RPC_SERVER` it blocks until
  the OS gives up (tens of seconds). Wrap it in `timeout` when the target is not loopback.

## Safety rules

- No dry run and no confirmation. `stop`, `stop-all`, `restart` and `restart-all` interrupt
  running work; say what will be interrupted before running them.
- The RPC server listens on `0.0.0.0` by default and has **no authentication**: anyone who can
  reach the port can stop or start the processes. Prefer `GOREMAN_RPC_ADDR=127.0.0.1`, or
  `--rpc-server=false` when remote control is not needed.
- `export upstart DIR` creates `DIR` if needed and overwrites `DIR/app-<name>.conf` without
  asking. Check for existing files first.
- A malformed `.env` makes `start` exit `1` before anything is spawned. A missing file is fine.
- `zoreman check` and `zoreman export` never start anything; use `check` freely.

## Troubleshooting first moves

| Symptom | First move |
|---|---|
| `error(cova): Could not parse Option '-p'` followed by a usage block, exit `0` | a flag after the subcommand; move it before: `zoreman -p 9555 run list` |
| `error(cova): Unrecognized Argument 'false'` | `--flag false`; write `--flag=false` |
| `zoreman: ConnectFailed` | no supervisor on that port, `--rpc-server=false`, or the wrong `-p`/`GOREMAN_RPC_PORT`/`GOREMAN_RPC_SERVER` |
| `zoreman: InvalidServerAddress` | `GOREMAN_RPC_SERVER` is not `host:port` |
| `zoreman: error.UnknownProc` then `zoreman: RpcError` | the name is not in the started set (`run add` for processes added to the Procfile since); `run list` shows what is |
| `zoreman: no proc specified` | `run add` needs at least one name |
| `zoreman: error.PortOutOfRange` after `run add` | the new process's port would exceed 65535; lower `-b` |
| `zoreman: unknown proc: X` | `start X` with a name that is not in the Procfile; `zoreman check` lists the names |
| `zoreman: unknown command` | `run` only accepts add/start/stop/stop-all/restart/restart-all/list/status |
| `zoreman: open Procfile: file not found` | wrong directory or `-f`; paths are relative to `--basedir`/cwd |
| `zoreman: empty command in Procfile`, `duplicate proc name`, `no valid entry` | fix the Procfile; `zoreman check` is the fast test |
| `zoreman: parse X.env: error.InvalidValue` | malformed `.env` line; debug builds add a DebugAllocator leak report after it, ignore that |
| `zoreman: chdir X failed` | `--basedir` does not exist |
| `zoreman: unknown export format: X` | only `upstart` exists |
| `run list` returns the wrong processes | another supervisor owns the port; stop it or pick a new `-p` |
| `run` hangs | unreachable `GOREMAN_RPC_SERVER`; interrupt it and use loopback |
| `start` will not exit after Ctrl-C | a child ignores SIGINT; `kill -KILL` the supervisor, then the child |
| the supervisor is still alive after `stop-all` | normal for up to 10 s (SIGKILL timers); the RPC port is already free |
| `start` exits at once with `info(zoreman): Supervisor stopped` | every child finished normally, or `--exit-on-error` tripped on a non-zero exit |
| a child reports `Address already in use` on `PORT=5000` | macOS AirPlay Receiver (ControlCenter) listens on 5000; move the base port: `zoreman -b 6000 start` |
| log lines look truncated or interleaved in the log file | stdout and stderr were merged into one file; use two files |
