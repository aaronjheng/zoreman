# Output, RPC protocol and errors

What an agent or script actually receives from zoreman, and how to read it without guessing.

## stdout: prefixed log lines

Every line a child writes to stdout **or stderr** is re-emitted on the supervisor's stdout as one
prefixed line:

```text
\e[32m13:06:37   web | Serving HTTP on 0.0.0.0 port 5000 ...\e[m\n
│     │        │     │ └─ the child's line, verbatim
│     │        │     └─ " | "
│     │        └─ process name, right-aligned to the longest started name
│     └─ HH:MM:SS in UTC (omitted with --logtime=false)
└─ ANSI color of this process
```

- Colors cycle by the process's position in the started list:

  | index | code | color |
  |---|---|---|
  | 0 | `\e[32m` | green |
  | 1 | `\e[36m` | cyan |
  | 2 | `\e[35m` | magenta |
  | 3 | `\e[33m` | yellow |
  | 4 | `\e[34m` | blue |
  | 5 | `\e[31m` | red |

- The clock is **UTC**, computed from the epoch, with no date. Do not read it as local time.
- Color is always emitted, even when piped; `NO_COLOR`, `TERM=dumb` and `CLICOLOR` have no
  effect. `--logtime=false` only drops the clock.
- Lines are split on `\n`. A child line longer than 4096 bytes is emitted as several prefixed
  chunks; a final line without a trailing newline is emitted when the child exits.
- Lines from concurrent children never interleave within one line; the order between children is
  whatever the reader threads observed.
- The prefix width is the longest name among the **started** processes, so it changes with
  `start web` versus `start web worker`.

Strip and parse:

```bash
perl -pe 's/\e\[[0-9;]*m//g'            # ANSI off
sed -E 's/^[0-9:]{8} +([^ ]+) \| (.*)$/\1\t\2/'   # name<TAB>line (with --logtime)
```

## stderr: supervisor messages

| Line | Meaning |
|---|---|
| `info(zoreman): Starting NAME on port N` | child spawned (also on `run start`/`restart`); without `on port` when `--set-ports=false` |
| `info(zoreman): Supervisor stopped` | the supervisor is exiting |
| `error(zoreman): rpc listen HOST:PORT: …` | RPC port taken; `start` continues without RPC (Linux) |
| `error(zoreman): spawn NAME failed: …` | one child could not be spawned; the others run |
| `error(zoreman): kill NAME (PID): …` | a signal could not be delivered |
| `error(cova): …` + usage block | argument error; the process exits `0` having done nothing |
| `zoreman: …` | fatal message listed under [Errors](#errors), exit `1` |
| `error(DebugAllocator): memory address … leaked:` + stack | debug build only, after a dotenv parse failure; harmless |

`--help`, `usage`, `help` and a bare `zoreman` print the usage to stderr, exit `0`.

Never redirect stdout and stderr of `start` into the **same** file with `2>&1`: the two writers
do not share a file offset and overwrite each other's lines (`info(zoreman): Start` losing its
head to a child's line). Use two files (`>out.log 2>err.log`) or a pipe (`2>&1 | cat`).

## Exit codes

| Code | When |
|---|---|
| `0` | success, including after SIGINT/SIGTERM/SIGHUP; `--help`, `usage`, `version`; **and every `error(cova)` argument error** |
| `1` | Procfile, `.env` or `--basedir` errors; `unknown proc`; unknown `run` command; `run` transport failure; `--exit-on-error` tripped; export errors |

Check stderr, not just the exit code: a mistyped command prints its usage and exits `0`.

The supervisor process does not always exit when it says `Supervisor stopped`: after `run stop`
or `stop-all` it first waits for the 10-second SIGKILL timers it armed, so `pgrep` still lists it
for up to 10 s. The RPC port is released immediately and a new supervisor can bind it; the
Ctrl-C/SIGTERM path has no timers and exits at once.

## RPC wire protocol

One JSON object per line over TCP, one request per connection; the server replies with one line
and closes. It is **not** Go `net/rpc`.

```text
request:  {"cmd":"list","args":[]}\n
response: {"ok":true,"out":"web\nworker\n","err":""}\n
```

| `cmd` | `args` | `out` on success |
|---|---|---|
| `list` | — | one name per line |
| `status` | — | `*NAME` or ` NAME` per line |
| `start` / `stop` / `restart` | names | empty |
| `add` | names | empty; re-reads the Procfile, registers new names, starts stopped ones |
| `stop-all` / `restart-all` | — | empty |

`ok` is `false` with `err` set to `UnknownProc` (first unknown name; earlier names were already
processed), `PortOutOfRange` (`add` would overflow `u16`; nothing changes), `no proc specified`
(`add` without names), `unknown command`, or `bad request` for a line that is not valid JSON.
There is no authentication and no TLS; the default listen address is `0.0.0.0`.

```bash
printf '{"cmd":"status","args":[]}\n' | nc -w 2 127.0.0.1 8555
# {"ok":true,"out":"*web\n worker\n","err":""}
```

The `zoreman run` client wraps the same calls: it prints `out` verbatim, then on `ok:false`
prints `zoreman: <err>` followed by `zoreman: RpcError` and exits `1`. Connection refused is
`zoreman: ConnectFailed`; a `GOREMAN_RPC_SERVER` without `host:port` is
`zoreman: InvalidServerAddress`; a closed or garbled reply is `zoreman: RpcError`. There is no
connect timeout.

## Errors

| Message (stderr) | Cause | Fix |
|---|---|---|
| `error(cova): Could not parse Option '-p'.` + usage, exit `0` | a flag after the subcommand | `zoreman -p 9555 run list` |
| `error(cova): Could not parse Option '-p: port'.` | `-p` not a `u16` | check the value |
| `error(cova): Could not parse Option '--flag: name'.` | bad boolean value | `--flag=true` or `false` |
| `error(cova): Unrecognized Argument 'X'` | extra positional or `--flag false` | `--flag=false`, remove the argument |
| `error(cova): Too many Values provided` | more arguments than the subcommand takes | |
| `zoreman: open PATH: file not found` | Procfile missing | `cd` or `-f` |
| `zoreman: PATH: error.ReadFailed` | path is a directory | point at the file |
| `zoreman: empty command in Procfile` | `name:` with no command | add the command |
| `zoreman: duplicate proc name` | same name twice | rename |
| `zoreman: no valid entry` | no usable lines | add a `name: command` line |
| `zoreman: unknown proc: NAME` | `start NAME` not in the Procfile | `zoreman check` |
| `zoreman: parse PATH: error.InvalidValue` / `error.InvalidKey` | malformed `.env` | see [procfile.md](procfile.md#syntax) |
| `zoreman: chdir DIR failed` | `--basedir` missing | create it or drop the flag |
| `zoreman: port out of range (baseport + offset > 65535)` | too many processes for the base port | lower `-b` |
| `zoreman: unknown command` | `run` with an unknown verb | see the `run` table |
| `zoreman: run requires a command` | `zoreman run` alone | |
| `zoreman: ConnectFailed` | nothing listening | start the supervisor, check `-p`, `--rpc-server` |
| `zoreman: InvalidServerAddress` | `GOREMAN_RPC_SERVER` malformed | `host:port` |
| `zoreman: error.UnknownProc` + `zoreman: RpcError` | name not in the started set | `run list`; `run add NAME` for a line added to the Procfile since |
| `zoreman: no proc specified` + `zoreman: RpcError` | `run add` without a name | |
| `zoreman: error.PortOutOfRange` + `zoreman: RpcError` | `run add` would push a port past 65535 | lower `-b` (restart the supervisor) |
| `zoreman: completion requires a shell (bash, fish, or zsh)` | `zoreman completion` alone | pass the shell |
| `zoreman: unknown shell: X (expected bash, fish, or zsh)` | unsupported shell | bash, zsh or fish |
| `zoreman: export requires a format` / `… a location` | missing arguments | |
| `zoreman: unknown export format: X` | only `upstart` | |
| `zoreman: export upstart: error.NotDir` | `LOCATION` is a file | pass a directory |

## Recipes

```bash
# wait until every started process is spawned (not "ready"): poll until no line starts with ' '
until [ -z "$(zoreman -p 9555 run status | grep -v '^\*')" ]; do sleep 0.2; done

# which processes are up
zoreman -p 9555 run status | grep '^\*' | cut -c2-

# last 50 lines of one process, without color or clock
perl -pe 's/\e\[[0-9;]*m//g' zoreman.out | grep -E '^\S+ +web \| ' | tail -50 | cut -d'|' -f2-
```
