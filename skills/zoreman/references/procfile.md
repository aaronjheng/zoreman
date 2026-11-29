# Procfile, .env and ports

What zoreman accepts in a `Procfile`, how `.env` is merged into the children, and how `PORT` is
assigned. `zoreman check` is the quick test for everything on this page except `.env`.

## Procfile grammar

```procfile
# Comments are ok
web: bundle exec rails server -p $PORT
worker: bundle exec rake jobs:work
```

Parsing follows goreman, with two tightenings:

- Lines are trimmed; blank lines are skipped; lines whose first character is `#` are skipped.
- The line is split at the **first** `:`. Name and command are trimmed. Lines without `:` are
  skipped, and so are lines with an empty name (`: command`).
- An empty command (`web:`) is an error: `zoreman: empty command in Procfile`. goreman would
  spawn an empty shell; zoreman refuses.
- Duplicate names are an error: `zoreman: duplicate proc name`.
- A file with no entries at all is an error: `zoreman: no valid entry`.
- The path is case-sensitive: the default is exactly `Procfile` in the current directory.

```procfile
web: python3 -m http.server $PORT     # ok
 worker :  ruby worker.rb             # ok: trimmed, name is "worker"
: no-name                              # skipped silently
no-colon                              # skipped silently
web:                                   # error: empty command in Procfile
web: a
web: b                                 # error: duplicate proc name
```

### Commands

- Each command runs as `/bin/sh -c COMMAND` in its own process group, with stdout and stderr
  piped to the supervisor. Shell syntax works: `$PORT`, `&&`, `|`, `>`, background `&`.
- The command's working directory is the supervisor's (`--basedir` if given), **not** the
  Procfile's directory. Use `--basedir` when the Procfile lives elsewhere.
- Environment variables from `.env` are exported before the shell runs, so `$DATABASE_URL` in a
  command expands. The Procfile itself is not templated: `$PORT` is expanded by `/bin/sh`, not by
  zoreman.
- There is no concurrency: `web=5: cmd` is a process literally named `web=5`. There is no
  per-process environment block, no `NUM` scaling and no per-process `cwd` option.
- Names may contain anything but `:` (including spaces or `=`), but `start` and `run` take names
  as separate shell words, so a name with a space can only be started as part of "all".

## .env

`start` loads env files into every child's environment, on top of the supervisor's own
environment.

- Files come from `--env` (default `.env`), resolved relative to the **current directory** after
  `--basedir` — not relative to the Procfile. With `-f deploy/Procfile`, `.env` is still read
  from where you run zoreman.
- Several files are comma separated: `--env .env,.env.local`. Entries are trimmed and empty
  entries dropped; `--env ""` loads nothing.
- Files are loaded in order and **the first definition of a variable wins**: later files can only
  add new variables. To let a local file override, put it first: `--env .env.local,.env`.
- Values from the files override the inherited environment. `PORT` is the exception when
  `--set-ports` is on: the assigned port always wins.
- A missing file is not an error. A malformed line stops `start` with
  `zoreman: parse PATH: error.InvalidValue` (or `error.InvalidKey`) before anything is spawned.
  Debug builds append a `DebugAllocator` leak report after that message; it is harmless.
- The files are read once, at `start`. `run restart` and `run add` respawn with that captured
  environment; edit `.env` and the change only applies after a fresh `start`.
- `check` and `export` do not load these files (`export` has its own rule, see below).

### Syntax

The dotenv parser accepts:

| Form | Result |
|---|---|
| `KEY=value` | `value`; whitespace around `=` and around the value is trimmed |
| `KEY=` / `KEY=   # note` | empty value |
| `# comment`, `KEY=value # comment` | comment ignored; `#` starts a comment only at line start or after whitespace (`x#y` is literal) |
| `export KEY=value` | optional `export ` prefix |
| `KEY="a b"`, escapes `\"`, `\\`, `\$`, `\n`, `\ ` inside double quotes | quotes stripped, escapes applied |
| `KEY='a $B'` | single quotes are fully literal: no escapes, no substitution |
| `KEY=$A`, `KEY=${A}b` | substitution from earlier lines **in the loaded files only** |
| keys | must start with a letter and contain letters, digits, `_`, `.` |

Rejected with `error.InvalidValue`: an unquoted value with an inner space (`KEY=a b`), text after
a closing quote that is not a whitespace-separated comment (`KEY="x" tail`), an unknown escape
(`\t`), `\'` inside single quotes, and `export KEY` without `=`. A key starting with `_` or a
digit is `error.InvalidKey`.

Substitution does not see the inherited environment: `HOME=${HOME}` yields an empty `HOME`
unless an earlier line in the loaded files defined it, and a variable defined **later** in the
same file is empty at the point of use. Missing variables expand to the empty string.

## PORT assignment

With `--set-ports` on (the default) each managed process receives:

```text
PORT = baseport + 100 × index
```

- `index` is the position in the **started** list: Procfile order for `zoreman start`, the
  command-line order for `zoreman start worker web`.
- `baseport` is `-b`, default `5000`.

| Invocation | web | worker |
|---|---|---|
| `zoreman start` | `5000` | `5100` |
| `zoreman -b 3000 start` | `3000` | `3100` |
| `zoreman start worker` | — | `5000` |
| `zoreman start worker web` | `5100` | `5000` |
| `zoreman --set-ports=false start` | not set | not set |

- `PORT` is exported into the child's environment and overrides any `PORT` from the inherited
  environment or `.env`. With `--set-ports=false` nothing is injected and a `PORT` from `.env`
  is left alone; the startup line becomes `info(zoreman): Starting web`.
- `run restart` respawns on the same `PORT`; ports are fixed for the lifetime of the supervisor.
- A process registered later with `run add` gets the next slot: `baseport + 100 × count`, after
  every process already registered (so `web` then `add worker` gives `worker` `5100`).
- The highest port must fit in `u16`: with `n` managed processes, `baseport + 100 × (n − 1)` must
  be `≤ 65535`, otherwise `zoreman: port out of range (baseport + offset > 65535)`, exit `1`
  (`zoreman: error.PortOutOfRange` when it happens on `run add`).
- `export upstart` assigns the same numbers over all Procfile entries.
- Port 5000 is taken on macOS by the AirPlay Receiver (`ControlCenter`), so a web process on the
  default base port fails with `Address already in use`. Pick another base port on a Mac:
  `zoreman -b 6000 start`.

## Export's .env

`export` ignores `--env` and reads exactly one file: `.env` **next to the Procfile**
(`<Procfile dir>/.env`). It uses a plain `KEY=VALUE` reader, not the dotenv parser:

- An optional `export ` prefix is stripped; lines without `=` are skipped; key and value are
  trimmed.
- Quotes are **not** interpreted: `FOO="bar"` becomes `env FOO='"bar"'` in the upstart file.
- Single quotes inside a value are escaped as `\'`; everything else is written verbatim.
- A missing file simply produces no `env` lines.

## Recipes

```bash
zoreman check                                   # names, or the first parse error
zoreman -f deploy/Procfile --basedir . start    # Procfile elsewhere, run from here
zoreman --env .env.local,.env start             # local overrides win (first file wins)
zoreman -b 3000 -p 9555 start                   # ports 3000/3100, RPC on 9555
env: env                                        # a Procfile line that prints the child env
zoreman -p 9555 run restart web                 # same PORT, env captured at start time
zoreman -p 9555 run add worker                  # new Procfile line → registered (next PORT) and started
zoreman completion zsh > ~/.zfunc/_zoreman     # process names on TAB
```
