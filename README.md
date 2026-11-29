# Zoreman

A [foreman](https://ddollar.github.io/foreman/) clone in Zig. Inspired by
[goreman](https://github.com/mattn/goreman).

Zoreman manages Procfile-based applications on POSIX systems (macOS and Linux).

## Installation

### Requirements

- Zig 0.17 or later

### From source

```sh
git clone https://github.com/aaronjheng/zoreman
cd zoreman
zig build -Doptimize=ReleaseSafe
```

The resulting binary lives at `zig-out/bin/zoreman`.

## Agent Skills

An [Agent Skill](https://agentskills.io) for coding agents is available in
[`skills/zoreman`](skills/zoreman/SKILL.md):

```sh
skills add aaronjheng/zoreman --skill zoreman --global
```

## Quick start

Create a `Procfile`:

```procfile
web: python3 -m http.server 9000
worker: ruby worker.rb
```

Run it:

```sh
zoreman start
```

Output:

```text
00:00:00     web | Starting web on port 5000
00:00:00  worker | Starting worker on port 5100
00:00:00     web | Serving HTTP on 0.0.0.0 port 9000 ...
```

Each child gets its own `PORT` environment variable (5000, 5100, 5200, ...).

## Commands

```text
zoreman check                       Validate the Procfile and exit
zoreman start [PROCESS...]          Start one or more processes (all if omitted)
zoreman run COMMAND [PROCESS...]    Talk to a running supervisor over RPC
zoreman export FORMAT LOCATION      Export the Procfile to another process manager
zoreman version                     Print the zoreman version
zoreman completion bash|zsh|fish   Print a shell completion script
zoreman help [TASK]                 Show help for zoreman or a subcommand
```

`run COMMAND` accepts:

```text
add PROCESS...      register & start processes from the current Procfile
start PROCESS...
stop PROCESS...
stop-all
restart PROCESS...
restart-all
list
status
```

`add` re-reads the Procfile from disk at the time of the call, so processes
you add to a running supervisor pick up the file as edited. Processes the
supervisor already knows keep their state: stopped ones are started with the
latest command from disk, running ones are left alone. `.env` files are only
loaded once at `zoreman start` time — added processes run with that
environment.

## Shell completion

zoreman can generate completion scripts for bash, zsh, and fish:

```sh
zoreman completion bash > ~/.local/share/bash-completion/completions/zoreman
zoreman completion zsh  > ~/.zfunc/_zoreman
zoreman completion fish > ~/.config/fish/completions/zoreman.fish
```

- **bash**: loaded on the next shell start (or `source <(zoreman completion bash)` once).
- **zsh**: put the file in a directory on your `fpath` (e.g. `~/.zfunc`) and make
  sure `fpath=(~/.zfunc $fpath)` plus `autoload -Uz compinit && compinit` run in
  `~/.zshrc` before anything else calls `compinit`.
- **fish**: picked up automatically on the next shell start.

Completions are dynamic: process names are read from the Procfile, honoring
`-f/--procfile` and `--basedir` typed earlier on the same line. With a Procfile
defining `web` and `worker`:

```sh
zoreman start <TAB>        # db web worker
zoreman start we<TAB>      # web worker
zoreman run stop we<TAB>   # web
zoreman run <TAB>          # add list restart restart-all start status stop stop-all
```

Names already typed on the line are not offered again. When the cursor sits in
a file-position slot (`-f`, `--env`, `--basedir` values, or the `export`
LOCATION), the shells fall back to filename completion.

## Files

### Procfile

Each line declares one process: `name: command`. Lines beginning with `#` are
comments. Empty lines and lines without `:` are skipped. Empty names are
skipped; an empty command is an error (zoreman is stricter than goreman here
to avoid spawning empty shells). Duplicate process names are an error.

```procfile
# Comments are ok
web: bundle exec rails server -p $PORT
worker: bundle exec rake jobs:work
```

### `.env`

Loaded from `<basedir>/.env` (default current directory) and merged into each
child's environment. Pass `--env` (or `-e`) with one or more comma-separated
paths to load different or additional files, e.g. `--env .env,.env.local`.
Files are loaded in order and the first definition of a variable wins, so
later files can only add new variables. Values from `.env` override the
inherited environment. A missing file is not an error; a malformed file is.

```env
DATABASE_URL=postgres://localhost/myapp
RAILS_ENV=development
```

## Options

| Flag | Default | Description |
|------|---------|-------------|
| `-f`, `--procfile PATH` | `Procfile` | Path to the Procfile |
| `-e`, `--env PATH` | `.env` | Env files to load, comma separated |
| `-p`, `--port PORT` | `8555` | Port the RPC server listens on |
| `-b`, `--baseport PORT` | `5000` | Base port for the auto-injected `PORT` env var |
| `--basedir DIR` | _none_ | Change to this directory before reading anything |
| `--set-ports BOOL` | `true` | Inject `PORT` into each child's env |
| `--exit-on-error BOOL` | `false` | Exit if any child exits with a non-zero status |
| `--exit-on-stop BOOL` | `true` | Exit when all children have stopped |
| `--logtime BOOL` | `true` | Prefix log lines with `HH:MM:SS` |
| `--rpc-server BOOL` | `true` | Start the RPC server when running `start` |

Boolean flags accept `true`/`false`, `yes`/`no`, `1`/`0`, `t`/`f`, `y`/`n`
(case-insensitive). Use `--flag=value`.

The RPC server listen address defaults to `0.0.0.0` and may be overridden via
`GOREMAN_RPC_ADDR`. The RPC port defaults to `--port` and may be overridden via
`GOREMAN_RPC_PORT`. The RPC client target defaults to `127.0.0.1:<port>` and may
be overridden via `GOREMAN_RPC_SERVER`.

## RPC examples

In one terminal:

```sh
zoreman start
```

In another:

```sh
zoreman run list           # web\nworker\n
zoreman run status         # *web\n*worker\n
zoreman run stop web       # gracefully stops web
zoreman run start web      # starts it again
zoreman run restart-all    # restarts every process
zoreman run add worker     # registers worker from the (edited) Procfile and starts it
```

The wire protocol is one-line JSON over TCP. It is **not** compatible with
Go's `net/rpc`; it is implementation-private.

## Export

```sh
zoreman export upstart /etc/init
```

Generates one `app-<name>.conf` per Procfile entry containing
`start on starting`, `stop on stopping`, `respawn`, `env PORT=...`, an absolute
`chdir`, and `exec <command>`. `<basedir>/.env` (next to the Procfile) is
inlined as `env KEY='value'` lines.
## License

Zoreman is licensed under the [BSD-3-Clause License](https://opensource.org/licenses/BSD-3-Clause).
See [LICENSE](LICENSE) for more details.
