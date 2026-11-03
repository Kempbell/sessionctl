# How it works

`sessions` knows nothing a Claude Code session does not leave lying around. It reads a few pieces of per-session metadata that Claude Code writes, plus the process table (`/proc` on Linux; `sysctl`, `libproc` and `ps` on macOS), and it launches `claude` with ordinary command-line flags. None of these pieces is a documented interface, so this page lists every one it depends on. If a Claude Code update breaks discovery or relaunch, start here.

Below, `<config>` is a profile's `config_dir` (the account's `CLAUDE_CONFIG_DIR`) and `<uid>` is your numeric user id.

## What it reads

### Per-pid state files: `<config>/sessions/<pid>.json`

Claude Code writes one JSON file per running session process. The tool uses these fields: `sessionId`, `name`, `cwd`, `kind` (`interactive` or `bg`), `status`, `jobId`, `parkedJobId` and `procStart`.

A state file can outlive its process, and pids get reused, so a file only counts when its `procStart` equals the start time of the process now holding that pid. Otherwise it is ignored as stale. On Linux `procStart` is field 22 of `/proc/<pid>/stat` (clock ticks). On macOS it is a date string such as `Tue Nov  3 14:58:56 2026`, which matches `ps -o lstart= -p <pid>` run with `TZ=UTC` and `LC_ALL=C`; whitespace is collapsed on both sides before comparing.

### The socket directory: `/run/user/<uid>/cc-socks/<pid>.sock` (macOS: `/tmp/cc-socks/<pid>.sock`)

Each session process creates a socket named after its pid. The tool uses only the names (as candidate pids) and their modification times. A socket counts as owned by the live process only if it was modified after that process started (with one second of slack); an older one is left over from an earlier process with the same pid. Sockets are never opened, and never deleted.

### `/proc/<pid>`

For each candidate pid (from the socket names and the state file names):

- `/proc/<pid>/environ`: only `CLAUDE_CONFIG_DIR` is kept, to decide which profile the process belongs to. A process of another profile is skipped right there. For a process without a valid state file, `CLAUDE_CODE_SESSION_KIND` is kept as well. No other variable is extracted.
- `/proc/<pid>/cmdline`: whether it is `claude` (the program name is `claude`, or its path contains `/claude/versions/`), its `--resume`/`-r`, `--session-id`, `--fork-session` and `--name`/`-n` values, and its `--model` and `--permission-mode` for `register --pid`.
- `/proc/<pid>/stat` and the `btime` line of `/proc/stat`: when the process started.
- `/proc/<pid>/cwd`: the working directory, when the state file has none.
- `/proc/<pid>/fd/0`: the tty of an interactive session, printed by `attach`.

On macOS, which has no `/proc`, the same facts come from:

- `sysctl` `KERN_PROCARGS2`: the argv and environment of a process, readable for your own processes only. The environment is filtered to the same two variables.
- `libproc` `proc_pidinfo(PROC_PIDVNODEPATHINFO)`: the working directory.
- `ps -o lstart=` (in UTC) and `ps -o tty=`: start time and tty. `ps -axo pid=` lists every pid for `doctor` and `init`.
- `kill(pid, 0)`: whether a pid exists. Signal 0 checks existence and delivers nothing.

`doctor` and `init` also read the command line of every process: `doctor` to find warm spares, `init` to find `claude` processes, whose `CLAUDE_CONFIG_DIR` it then reads as above.

A live session comes from its state file when one is valid. Otherwise it is built from the command line, but only when the process is `claude`, is not a warm spare, and owns its socket.

Warm spares: the Claude Code daemon keeps idle processes ready for the next bg session. Their command line holds `--bg-spare` without `--bg-pty-host`. They are not sessions; the table skips them and `doctor` counts them. A spare that has been claimed has a valid state file and is a real session.

Parked sessions: an interactive session whose conversation moved to a bg job keeps its old process. Its state file's `parkedJobId` names the live job. The table counts the job, not the parked process, and `doctor` lists the parked one.

### Job folders: `<config>/jobs/<first 8 of the session id>/state.json`

The launch record of a bg job. Used by `register --pid` and `register --session-id` to fill in `cwd`, `name`, whether it is bg (`template` is `bg`), and the `--model` and `--permission-mode` among its `respawnFlags`. The file only counts when its `sessionId` matches.

### Transcripts: existence only

`<config>/projects/<cwd with every non-alphanumeric character replaced by "-">/<session id>.jsonl`

`claude --resume <id>` finds a transcript only under the project folder of the directory it runs in. Before a relaunch the tool checks that this file exists. If it does not, it searches `<config>/projects/*/` for the file name to say where the transcript went (for example, under a worktree's project folder), and refuses that relaunch. `doctor` runs the same check for every entry. Transcript files are never opened.

### `init`: candidate config dirs and shell rc files

`sessions init` looks for Claude Code config dirs in its own `CLAUDE_CONFIG_DIR`, `~/.claude`, `~/.claude-*`, the `CLAUDE_CONFIG_DIR` of every running `claude` process (from `/proc/<pid>/environ`, as above; a process without it means `~/.claude`) and each `--config-dir`. A directory counts when it holds at least one of `settings.json`, `.credentials.json`, `projects`, `sessions`, `statsig` or `todos`. Only their existence is checked; none of them is opened.

To find each one's launcher it reads `$ZDOTDIR/.zshenv`, `.zshrc` and `.zprofile`, then `~/.zshenv`, `~/.zshrc`, `~/.zprofile`, `~/.bashrc`, `~/.bash_profile`, `~/.profile` and `~/.bash_aliases`. From a line that sets `CLAUDE_CONFIG_DIR=<value>` it keeps only that value and the name of the function or alias that holds the line, found by looking at most 40 lines up. Nothing else in those files is kept, read out or printed, since rc files can hold secrets. It also checks whether your shell rc already sources `launchers.sh`.

## How a registry entry is matched to a live session

First by `last_session_id`, then by name: the entry's `name` and `name_flag` against the live session's name, compared as lowercase letters and digits only. More than one match shows as `LIVE <pid> (+N dup)`. When nothing matches, the entry is `MISSING`, or `STALE-SOCKET` when a socket for its `last_pid` remains but is not owned by a live process.

## What it launches

The environment for everything launched directly: the calling process's environment minus the variables a Claude session sets for itself (`CLAUDECODE`, `CLAUDE_PID`, `CLAUDE_JOB_DIR`, `CLAUDE_EFFORT`, `CLAUDE_BG_*`, `CLAUDE_BRIDGE_*`, `CLAUDE_CODE_SESSION_*`, `CLAUDE_CODE_CHILD_SESSION`, `CLAUDE_CODE_BRIDGE_*`, `CLAUDE_CODE_MESSAGING_*`, `CLAUDE_CODE_ENTRYPOINT`, `CLAUDE_CODE_EXECPATH`, `CLAUDE_CODE_SSE_PORT`), plus the profile's `secrets_mount` sourced (5 second bound, FIFO only), plus `CLAUDE_CONFIG_DIR`. Without that cleanup, a launch from inside a session would carry that session's own variables into the new one. The `claude` binary is the one on that environment's `PATH`, else `~/.local/bin/claude`.

| command | what runs |
|---|---|
| `up`, bg entry | `claude --bg --resume <id>` in the entry's `cwd`, directly. No other flag: a bg session keeps its own saved launch options, and any extra flag makes claude start a copy under a new id. |
| `up`, interactive entry | a terminal tab (`[terminal] command`) running `cd <cwd> && <launcher> --resume <id> --name <name_flag or name> [--permission-mode PM] [--model M]` |
| `new --mode bg` | `claude --bg --name <Name> [--permission-mode PM] [--model M] "<charter text>"` in `--cwd`, directly. The first 8-hex-digit token in its output is taken as the job id; the tool then polls for up to 20 seconds for a new live session with that job id, session id prefix or name, and registers it. |
| `new --mode interactive` | a terminal tab running `cd <cwd> && <launcher> --name <Name> [...] "$(cat <charters>/<Name>.md)"` |
| `attach` | a terminal tab running `<launcher> attach <job id or first 8 of the session id>` |
| `send` | `claude -p <relay prompt> --model haiku --name relay-<sender> --permission-mode dontAsk --permission-prompts none --tools SendMessage,ListAgents --allowedTools SendMessage ListAgents --strict-mcp-config --no-session-persistence --output-format text --max-budget-usd <budget>` in `~`, directly, with stdin from `/dev/null`. It gets SIGTERM after `--timeout` seconds and SIGKILL 15 seconds later, as `timeout --kill-after=15` would give; the tool does that itself because macOS has no `timeout`. |
| `send --host <h>` | `ssh -o BatchMode=yes -o ConnectTimeout=10 <ssh> '<sessions> [--profile P] send <Name> - --from <sender>@<hostname> --budget B --timeout T [--summary S] [--dry-run]'` with the text on stdin, bounded to `--timeout` plus 90 seconds |
| `send` over ssh on macOS | nothing directly: the request goes to the relay agent's queue (below), and `send` waits up to `--timeout` plus 60 seconds for its result |
| `relay-inbox` (macOS, started by launchd) | the `send` relay above, once per queued request, oldest first |
| `relay-agent` (macOS) | `launchctl bootout gui/<uid>/com.kempbell.sessionctl.relay`, then `launchctl bootstrap gui/<uid> <plist>`; with `--remove`, the bootout only |

A charter is passed as the positional prompt. A charter that starts with `-` gets a leading newline so it is not parsed as an option, and one over 100,000 bytes is refused.

`up` refuses an entry that is already live (that would start a copy), an entry whose `config_dir` is not the profile's, and an entry whose transcript is not where `--resume` will look.

## What it writes

- The profile's registry file: written to a `.tmp` file next to it and renamed into place, mode 0600.
- Charter copies in the profile's charters dir, mode 0600.
- The registry's directory and the charters dir, mode 0700, only if they do not exist yet.
- `init`: the config file and, when some account has no launcher, `launchers.sh` next to it, each written atomically with mode 0600, in a directory created with mode 0700 if it does not exist. With `--force` the old config is renamed to `config.toml.<YYYYmmdd-HHMMSS>.bak` first, and an existing `launchers.sh` with other content is kept the same way. It also appends at most one line to your shell rc, the one that sources `launchers.sh`, and only after you say yes or with `--yes`.

- macOS, a `send` that arrives over ssh: its request as `<config dir>/relay-results/<id>.queued`, renamed into `relay-queue/<id>.json` (both dirs 0700, files 0600). It deletes the `.out` result once it has read it.
- macOS, `relay-inbox`: moves each request out of the queue to `relay-results/<id>.req`, deletes it once delivered, writes `relay-results/<id>.out` (0600), and deletes `.out` files older than a day that nobody collected. It appends one line per request to `relay-agent.log` next to the config: time, request id, exit code and the relay's result line, never the message.
- macOS, `relay-agent`: `~/Library/LaunchAgents/com.kempbell.sessionctl.relay.plist`, which runs this Python and this checkout's `bin/sessions relay-inbox` whenever `relay-queue/` is not empty, with `SESSIONS_CONFIG` and a `PATH` set. `--remove` deletes it.

Nothing else. It never writes into a Claude Code config dir or the socket directory.

## What it never does

- Read a transcript or any session contents. Transcripts are checked for existence only.
- Read any environment variable of another process beyond `CLAUDE_CONFIG_DIR` and `CLAUDE_CODE_SESSION_KIND`.
- Kill or signal a process. The one exception is the relay that `send` itself starts, which it ends if it overruns `--timeout`. (macOS checks whether a pid exists with signal 0, which delivers nothing.)
- Delete sockets, state files, job folders or transcripts. `doctor` only reports.
- Relaunch a session that is already live.
- Print a secret. Values from `secrets_mount` stay in the launch environment.
- Mix profiles. Each listing and each launch is limited to one profile's config dir.
- Write into a Claude Code config dir. `init` refuses a `SESSIONS_CONFIG` inside one, and it copies nothing from your shell rc but a launcher's name.
