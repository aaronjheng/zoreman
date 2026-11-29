# Commands

Every option belongs to the root command and must come **before** the subcommand:

```text
zoreman [OPTIONS] SUBCOMMAND [ARGS]
```

A flag placed after the subcommand is rejected with `error(cova): Could not parse Option '-x'`,
followed by that subcommand's usage, and the process exits `0` without doing anything. Move the
flag: `zoreman -p 9555 run list`, never `zoreman run list -p 9555`.

```text
zoreman check                       Validate the Procfile and exit
zoreman start [PROCESS...]          Start one or more processes (all if omitted)
zoreman run COMMAND [PROCESS...]    Talk to a running supervisor over RPC
zoreman export FORMAT LOCATION      Export the Procfile to another process manager
zoreman version                     Print the zoreman version
zoreman completion bash|zsh|fish   Print a completion script (hidden from the usage)
zoreman help | usage | --help       Usage on stderr, exit 0
```

## zoreman check

Reads the Procfile (`-f`, default `./Procfile`), parses it and prints the names, sorted:

```text
$ zoreman check
valid procfile detected (web, worker)
```

Exit `0` when valid. Exit `1` with one of:

| Message | Cause |
|---|---|
| `zoreman: open PATH: file not found` | the file does not exist |
| `zoreman: PATH: error.ReadFailed` | the path is a directory or cannot be read |
| `zoreman: empty command in Procfile` | a line `name:` with nothing after the colon |
| `zoreman: duplicate proc name` | the same name twice |
| `zoreman: no valid entry` | no usable line (only comments and blank lines) |

`check` never reads `.env` and never starts anything. See [procfile.md](procfile.md) for the
grammar.

## zoreman start [PROCESS...]

Runs in the foreground and blocks until every managed child has exited. Steps, in order:

1. `--basedir DIR`: change directory. Failure → `zoreman: chdir DIR failed`, exit `1`.
2. Parse the Procfile. Errors as for `check`.
3. With `PROCESS...`, every name must exist in the Procfile, or
   `zoreman: unknown proc: NAME`, exit `1`, nothing spawned. Only those processes are managed,
   in the order given on the command line.
4. Load the env files (`--env`, default `.env`) relative to the current directory. A missing file
   is skipped; a malformed line → `zoreman: parse PATH: error.InvalidValue` (or
   `error.InvalidKey`), exit `1`, nothing spawned.
5. Assign ports. `baseport + 100 × (count − 1) > 65535` →
   `zoreman: port out of range (baseport + offset > 65535)`, exit `1`.
6. Install handlers for SIGINT, SIGTERM and SIGHUP.
7. Bind the RPC server (unless `--rpc-server=false`) on `GOREMAN_RPC_ADDR` (default
   `0.0.0.0`) and `--port` (default `8555`). A bind failure is only logged
   (`error(zoreman): rpc listen 0.0.0.0:PORT: …`) and `start` carries on without RPC.
8. Spawn every managed process at once: `/bin/sh -c COMMAND`, own process group, stdout and
   stderr piped. Each spawn logs `info(zoreman): Starting NAME on port N` (or
   `Starting NAME` with `--set-ports=false`). A spawn failure is logged as
   `error(zoreman): spawn NAME failed: …`; the other processes still run.
9. Wait. The loop ends when `--exit-on-stop` (default) sees every child stopped, when a signal
   arrives, or when `--exit-on-error` trips. Remaining children get SIGINT, the supervisor waits
   for them, prints `info(zoreman): Supervisor stopped` and exits.

Exit codes: `0` normally, including after SIGINT/SIGTERM/SIGHUP; `1` for the setup errors above
and when `--exit-on-error=true` was tripped by a child's non-zero exit.

Signals: SIGINT, SIGTERM and SIGHUP all mean "stop everything": the supervisor sends SIGINT to
each child's process group and waits. There is **no SIGKILL escalation** on this path, so a child
that ignores SIGINT keeps the supervisor alive indefinitely, and a second signal changes nothing.
`run stop` is the path with the 10-second SIGKILL fallback.

A child that exits on its own is simply removed: no exit code is logged anywhere, and with the
default `--exit-on-error=false` the others keep running. Children stopped by the supervisor
(`stop`, `stop-all`, `restart`, shutdown) never trip `--exit-on-error`, whatever status they exit
with.

`.env` is read once, at step 4. `run restart` and `run add` spawn with the environment captured
at `start` time; editing `.env` requires stopping and starting the supervisor.

## zoreman run COMMAND [PROCESS...]

Sends one command to a running supervisor over TCP. `run` does not read the Procfile, so it works
from any directory. The target is `GOREMAN_RPC_SERVER` or `127.0.0.1:<port>`, where `<port>` is
`-p` or `GOREMAN_RPC_PORT` or `8555`.

| COMMAND | Effect | Notes |
|---|---|---|
| `list` | prints managed names, one per line | only the processes the supervisor knows |
| `status` | prints `*NAME` per running, ` NAME` per stopped process | `*` means spawned, not "ready" |
| `add NAME...` | re-reads the Procfile and registers + starts each name | see below |
| `start NAME...` | respawns stopped processes | already-running names are no-ops |
| `stop NAME...` | SIGINT to each process group | stopped names are no-ops; SIGKILL after 10 s if still alive |
| `stop-all` | `stop` on every process | with `--exit-on-stop` the supervisor then exits |
| `restart NAME...` | `stop`, wait for the exit, respawn on the same `PORT` | a stopped process is just started |
| `restart-all` | `restart` each process in started order | sequential; the whole set is interrupted |

- Names are processed in order. The first unknown name aborts the command: earlier names were
  already acted on, later ones are not. The client prints `zoreman: error.UnknownProc` and
  `zoreman: RpcError`, exit `1`.
- `start`, `stop` and `restart` without any name do nothing and exit `0`; `add` without a name
  is `zoreman: no proc specified` + `zoreman: RpcError`, exit `1`.
- `run` without a command → `zoreman: run requires a command`, exit `1`. An unknown command →
  `zoreman: unknown command`, exit `1` (checked by the client, nothing is sent).
- The client has no connect timeout; an unreachable `GOREMAN_RPC_SERVER` blocks until the OS
  gives up. Use `timeout` or stick to loopback.
- Wire format: see [output.md](output.md#rpc-wire-protocol).

### run add

`add` closes the gap between `start` and a Procfile edited later. The supervisor re-reads the
Procfile it was started from (`-f`, resolved at `start` time) and, per name:

| Name is… | What happens |
|---|---|
| not in the Procfile on disk | `error.UnknownProc`; nothing changes (all names are checked first) |
| new to the supervisor | registered after the existing processes — `PORT = baseport + 100 × count`, the next color — and started |
| registered but stopped | its command is replaced with the one on disk, then started |
| registered and running | left alone, command unchanged; `add` again once it has stopped to pick up the edit |

- All names are validated before any state changes; a duplicate name in the list is idempotent.
- `.env` is **not** re-read: added processes run with the environment captured at `start`.
- The new process's port must still fit in `u16`, otherwise `zoreman: error.PortOutOfRange` +
  `zoreman: RpcError`, exit `1`, and nothing is added.
- `run add` is also the way to start a process that `start` was not given: `zoreman start web`
  followed by `zoreman run add worker` works even though `run start worker` would not.

## zoreman export FORMAT LOCATION

`FORMAT` must be `upstart`; anything else → `zoreman: unknown export format: X`, exit `1`.
Missing arguments → `zoreman: export requires a format` / `export requires a location`, exit `1`.

Writes one file per Procfile entry, in Procfile order, into `LOCATION`, creating the directory
(and its parents) if needed and overwriting existing files without asking. Nothing is printed on
success, exit `0`. `LOCATION` being a file → `zoreman: export upstart: error.NotDir`; a
read-only target → `error.ReadOnlyFileSystem`.

Files are named `app-NAME.conf` and look like this (for `web: bundle exec rails server -p $PORT`
with `DATABASE_URL=postgres://localhost/myapp` in the `.env` next to the Procfile):

```upstart
start on starting app-web
stop on stopping app-web
respawn

env PORT=5000
env DATABASE_URL='postgres://localhost/myapp'

setuid app

chdir /home/me/app

exec bundle exec rails server -p $PORT
```

- `PORT` is `baseport + 100 × index` over **all** Procfile entries, matching what `start` with
  no `PROCESS...` would assign.
- `chdir` is the absolute directory of the Procfile; `setuid app` is hard-coded.
- The `.env` is read from the Procfile's directory with a simple parser, **not** the dotenv one:
  `KEY=VALUE` per line, an optional `export ` prefix is stripped, lines without `=` are skipped,
  key and value are trimmed, and quotes are kept literally (`FOO="bar"` becomes
  `env FOO='"bar"'`). `--env` is ignored here. A missing `.env` produces no `env` lines.
- The Procfile is parsed first, so `check`-style errors apply.

## zoreman version

Prints the build version (`1.0.0`) to stdout, exit `0`. The version can be overridden at build
time with `zig build -Dversion=X.Y.Z`.

## zoreman completion SHELL

Hidden from the usage. Prints a bash, zsh or fish completion script to stdout, exit `0`:

```sh
zoreman completion bash > ~/.local/share/bash-completion/completions/zoreman
zoreman completion zsh  > ~/.zfunc/_zoreman
zoreman completion fish > ~/.config/fish/completions/zoreman.fish
```

Missing shell → `zoreman: completion requires a shell (bash, fish, or zsh)`; unknown shell →
`zoreman: unknown shell: X (expected bash, fish, or zsh)`; both exit `1`.

The scripts call `zoreman __complete WORDS...`, which prints one candidate per line (errors
are swallowed, exit `0`). Candidates are the subcommands, the `run` verbs, and process names read
from the Procfile that `-f`/`--basedir` earlier on the same line point at; names already typed
are not repeated. With no Procfile, no names are offered.

## zoreman help, usage, --help, -h

All print the root usage to **stderr** and exit `0`, as does a bare `zoreman`. There is no
per-command help: `zoreman help start` prints `error(cova): Command 'help' does not expect any
arguments, but 'start' was passed.` followed by the root usage, exit `0`.

Every argument error — unknown option, option after the subcommand, too many values, bad
boolean, non-numeric `-p` — is reported by cova as `error(cova): …` plus a usage block on
stderr, and also exits `0`. Do not rely on the exit code to detect a mistyped command; check
stderr.

## Options

| Flag | Default | Description |
|---|---|---|
| `-f`, `--procfile PATH` | `Procfile` | Procfile path, relative to the current directory (after `--basedir`) |
| `-e`, `--env PATH[,PATH…]` | `.env` | Env files, comma separated, loaded in order. Spaces around entries are trimmed and empty entries dropped; `--env ""` loads nothing |
| `-p`, `--port PORT` | `8555` | RPC server port for `start`, client port for `run`. `u16` |
| `-b`, `--baseport PORT` | `5000` | First `PORT`. `u16` |
| `--basedir DIR` | _none_ | Change to this directory before reading anything |
| `--set-ports BOOL` | `true` | Inject `PORT` into each child's environment |
| `--exit-on-error BOOL` | `false` | Stop everything and exit `1` when a child exits non-zero on its own |
| `--exit-on-stop BOOL` | `true` | Exit once every child has stopped |
| `--logtime BOOL` | `true` | Prefix log lines with `HH:MM:SS` (UTC) |
| `--rpc-server BOOL` | `true` | Start the RPC server when running `start` |
| `-h`, `--help`, `-u`, `--usage` | | Print usage, exit `0` |

Boolean options take `true`/`false`, `yes`/`no`, `1`/`0`, `t`/`f`, `y`/`n` in any case, joined
with `=`: `--set-ports=false`, `--exit-on-error=YES`. A bare `--flag` means `true`; a bare
`false` after a space is an `Unrecognized Argument`. Any other value → `error(cova): Could not
parse Option '--flag: name'` plus usage, exit `0`.

## Environment variables

Precedence is built-in defaults → environment → command line: an explicit flag always wins over
a variable.

| Variable | Effect |
|---|---|
| `GOREMAN_RPC_PORT` | RPC port when `-p` is absent (server and client). Non-numeric values are ignored |
| `GOREMAN_RPC_ADDR` | Listen address for the RPC server (default `0.0.0.0`; use `127.0.0.1` to stay local) |
| `GOREMAN_RPC_SERVER` | Client target for `run`, `host:port` (default `127.0.0.1:<port>`) |
| `PORT` | Set in each child when `--set-ports` is on, overriding any `PORT` from the environment or `.env` |

The names keep the `GOREMAN_` prefix for compatibility; zoreman does not read goreman's config
file.
