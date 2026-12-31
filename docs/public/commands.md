# Command reference

Every command is `nexus <command>`. Run `nexus <command> --help` for the exact flags of any command;
this page is the map.

Commands marked **Core** are available on every install. Commands marked **Intelligence** require a
workspace entitled for them; without one they print an explanatory message and exit non-zero without
side effects.

---

## Session

| Command | Tier | Description |
|---|---|---|
| `nexus wrap <agent> [args…]` | Core | Install hooks, ensure the collector, apply policy, and launch the agent |
| `nexus unwrap` | Core | Remove the hooks Nexus installed |
| `nexus shell install` | Core | Make the bare `claude` command a governed session (PATH shim + shell config) |
| `nexus shell status` | Core | Show what is shimmed, and whether it is live in the current shell |
| `nexus shell uninstall` | Core | Remove the shims and the shell-config block |
| `nexus shell strict [on\|off]` | Core | Whether a session Nexus cannot govern is refused (default `off`) |

`nexus shell` flags:

| Flag | Effect |
|---|---|
| `--shell zsh\|bash\|fish` | Which shell's config to edit (default: detected from `$SHELL`) |
| `--tools claude,…` | Which agents to shim (default: `claude`) |
| `--print` | Print the `PATH` line and exit, editing nothing — for managed dotfiles and Dockerfiles |
| `--no-rc` | Write the shims but leave shell config alone |

The shim resolves the real agent binary on every run, so upgrades that move it are picked up
without reinstalling. A session started through the shim sets `NEXUS_SHIM_ACTIVE`, which keeps
nested agent calls (`claude -p` from inside a wrapped session) from booting a second governed
session.

**It fails open, by design.** If Nexus is missing, broken or mid-upgrade, the agent still launches.
If Nexus runs but *refuses* — no credential, revoked key, expired login — the agent launches
unwrapped and says so, rather than leaving the developer unable to work. That session is **not**
captured or governed. Deployments where an ungoverned session is the thing that must not happen
should turn it off:

```bash
nexus shell strict on     # no account, no agent
```

`nexus wrap claude` is always strict either way — an explicit `nexus` invocation is a request for
Nexus, and answering it by silently running unwrapped would answer a different question.
`shell.strict` is global-config only: a cloned repo cannot decide whether this machine's sessions
may run ungoverned.

`nexus wrap` flags:

| Flag | Effect |
|---|---|
| `--local` | Run without a workspace account: capture and enforcement only, no egress of captured data |
| `--capture-answer` | Record the model's verbatim answers for this session (redacted) |
| `--capture-answer-raw` | As above, without redaction — for an authorised investigation only |
| `--capture-thinking` | Record the model's reasoning trace for this session (redacted) |

The three capture flags are announced in the session boot report, so elevated capture is never
silent.

## Docs

| Command | Tier | Description |
|---|---|---|
| `nexus docs sync` | Core | Collect the docs committed at HEAD (`docs/**`, ADRs, PRDs, READMEs, CHANGELOG) into `./.nexus-docs-bundle.json` with commit provenance. Local only, no network; import it at `/v3/docs/import`. `--out PATH`, `--open`, `--roots GLOB…`, `--include-agent-docs` (CLAUDE.md and AGENTS.md are excluded by default) |

## Account

| Command | Tier | Description |
|---|---|---|
| `nexus setup` | Core | Connect this machine and install the Claude Code hooks. Idempotent: a no-op once connected |
| `nexus login` | Core | Browser sign-in linking this machine to your workspace. `--no-browser` prints the URL instead of opening it |
| `nexus connect <code>` | Core | Redeem a setup code issued from the workspace dashboard |
| `nexus whoami` | Core | Show the current identity (never prints the credential) |
| `nexus logout` | Core | Remove the stored credential |

`nexus setup` is what the **first interactive `nexus` command** runs. That is the primary route,
not a fallback: `npm install` on its own installs the binary and does nothing else — it will not
sign you in, will not open a browser, and will not write to your agent's settings, because
installing a tool is not the same as asking it to start.

The npm postinstall runs setup in exactly one case: `NEXUS_SETUP_CODE` present in the install
environment. That is the zero-touch fleet route, and an operator setting that variable *is* the
request. So two routes rather than three: the code from the environment (no browser, no terminal),
or an interactive browser sign-in on first use. With neither, setup defers — reported, never fatal.

`--quiet` suppresses output unless something fails; `--max-wait` caps the approval wait.

For headless and CI use, a credential can be supplied through the environment instead of a stored
file; see [configuration.md](configuration.md).

## Operations

| Command | Tier | Description |
|---|---|---|
| `nexus status [--json]` | Core | Collector health, ledger footprint, forwarding state. Prints a verdict to stderr (`HEALTHY` or `NEEDS ATTENTION` with a fix per problem); `--json` drops the verdict; stdout is always the JSON |
| `nexus doctor [--json]` | Core | Environment diagnostics: agent settings, hooks, collector, ledger, helpers, background workers. Prints a verdict to stderr; `--json` drops the verdict; stdout is always the JSON |
| `nexus update [--channel npm\|pip]` | Core | Upgrade to the latest release through whichever channel installed this copy. Keeps working while a client policy blocks everything else |
| `nexus collector refresh [--quiet]` | Core | Restart a running collector that is older than this build, only when it is provably yours. Run by the npm postinstall and `nexus update`; `--quiet` prints only when something was restarted or refused |
| `nexus tail [-n N]` | Core | Watch captured events as they land |
| `nexus drain` | Core | Re-ship events left unforwarded by an outage, from a persisted watermark |
| `nexus prune [--days N]` | Core | Apply ledger retention (age and size caps) and remove expired content |
| `nexus collector [--port] [--gateway]` | Core | Run the local collector in the foreground (normally started automatically) |
| `nexus rtk [status\|install]` | Core | Status of, or install, the bundled tool-output filter binary |
| `nexus hook <event>` | Core | Internal hook dispatcher. Not intended to be run by hand |

## Privacy and policy controls

| Command | Tier | Description |
|---|---|---|
| `nexus tier [metadata_only\|hashed\|full]` | Core | Show or set the capture privacy tier. Writes machine-wide config; a repository cannot set this |
| `nexus asks [on\|off]` | Core | Whether advisory findings interrupt the session with a confirmation |
| `nexus approvals [list\|on\|off\|forget\|clear]` | Core | Inspect, disable or forget learned permission rules |
| `nexus approvals release` | Core | Prints the human recovery steps for a stuck approval hold and changes nothing; it takes no flags and there is no command that lifts the hold. Recover by approving from the dashboard, restarting the deputy, or editing `remote_control` in `~/.nexus/config.json` yourself |
| `nexus remote [status\|on\|off]` | Core | Remote-control state for this host |
| `nexus grants [list\|revoke\|clear]` | Core | List or revoke time-boxed powers granted to a session |

## Cost

| Command | Tier | Description |
|---|---|---|
| `nexus savings [--days N] [--json]` | Core | What was saved over a window, by mechanism, labelled measured or estimated |
| `nexus compress <file> [--engine]` | Intelligence | Measure compression on a given input |
| `nexus route [report\|learn\|mode] [--days N]` | Intelligence | Model routing: report the recommendation, refold outcome history into rules, or set the mode |
| `nexus recall [list\|learn\|match] [--days N]` | Intelligence | The context-recall index: inspect it, rebuild it, or test what a prompt would match |
| `nexus hive [--why]` | Core | Hive memory: whether the workspace shares, what this machine shared and reused, and why the last ten entries were not shared |
| `nexus hive list` / `show <id>` / `check` | Core | Hive library: the workspace's skills, guides, learnings and package lists; the text of one; what this machine would share and what it holds back, with the reason. Only `show` uses the network |
| `nexus macros [list\|mine] [--days N]` | Intelligence | Mined command macros for this repository |

## Zero-token automation

| Command | Tier | Description |
|---|---|---|
| `nexus scripts [list\|run <name>]` | Core | List or run a codified repeating task — no agent turn, no tokens |
| `nexus codify <name> "<command>"` | Core | Capture a repeating command as a reusable script |

## Knowledge

| Command | Tier | Description |
|---|---|---|
| `nexus memory [--path\|--edit]` | Core | The durable shared knowledge file |
| `nexus diary [list\|add\|show]` | Core | The dated work log |
| `nexus kb [status\|log] [--limit N]` | Core | Knowledge-base version history — what changed and when |
| `nexus sync [push\|pull]` | Core | Two-way team sync of the shared knowledge base |
| `nexus team [list\|show <user>]` | Core | Browse teammates' synced knowledge bases |
| `nexus knowledge [harvest\|share\|export]` | Intelligence | Harvest a repository's knowledge into redacted, shareable cards |

## Audit and analysis

| Command | Tier | Description |
|---|---|---|
| `nexus audit [session] [--json]` | Core | Without a session: the sessions recorded on this computer. With one: its prompts, changes, stops, findings and reasons |
| `nexus integrity <session> [--json]` | Intelligence | Objective and drift report for a session |
| `nexus trace [--session] [--correlate]` | Intelligence | Long-horizon episodes and outcome correlation |
| `nexus experience [--session] [--json]` | Intelligence | Scored experiences: efficiency, quality, risk |
| `nexus curriculum [--json]` | Intelligence | Measured-gap analysis: where the agent should improve |
| `nexus explain` | Intelligence | Run the behind-the-scenes rationale reflection for a turn |
| `nexus whys [mine\|review\|list]` | Intelligence | Reverse-engineer missing rationales and confirm the candidates |
| `nexus model [build\|enrich\|show\|list\|security\|review]` | Intelligence | The reverse-engineered codebase model: how, why, and security invariants per module |
| `nexus repo-intel [--cwd] [--out]` | Intelligence | Analyse a repository: call sequences, data schema, security posture |
| `nexus metrics [--days N] [--json]` | Intelligence | Workspace telemetry summary |
| `nexus rollup [--out] [--days N]` | Intelligence | Fold the ledger into the dashboard feed |

## Connect other tools

| Command | Tier | Description |
|---|---|---|
| `nexus mcp [--list-tools]` | Core | Serve the local record to an AI tool over MCP (stdio), read-only. See [connect](connect.md) |

## Evidence and feedback

| Command | Tier | Description |
|---|---|---|
| `nexus verify [--kind] [--if-changed]` | Core | Run the repository's verification suite and record the grounded result |
| `nexus feedback <session> --good\|--bad [--note]` | Core | Record a human judgement of a run |
| `nexus import-transcript <file>` | Core | Backfill sessions that ran before Nexus was installed. `--dry-run` shows what would be captured |

`nexus import-transcript` is an explicit act of persistence and therefore captures at the `full`
privacy tier — prompt text, model answers and model reasoning, each redacted. Use `--no-responses`
and `--no-thinking` to exclude the latter two, `--raw` to skip redaction (authorised imports only),
and `--dry-run` to see what would be captured before anything is written. See
[privacy.md](privacy.md).

---

Reference: [how it works](how-it-works.md) · [privacy](privacy.md) · [configuration](configuration.md)
