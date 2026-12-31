# Configuration

Nexus resolves configuration from three layers. Later layers win, subject to the trust rules below.

1. **Built-in defaults** — safe, restrictive, and usable with no configuration at all.
2. **Machine-wide config** — `~/.nexus/config.json`. This is where an organisation's settings land,
   whether placed by an administrator, a managed-device profile, or your own provisioning.
3. **Repository config** — a `.nexus` file, found by walking up from the working directory.

Both files are JSON objects. Unknown keys are ignored; a malformed file is treated as absent rather
than being allowed to break a session.

---

## The repository trust boundary

A `.nexus` file ships inside a repository, so it is attacker-influenced input. It may **tighten**,
never loosen.

**Ignored outright when set by a repository:**

- The privacy tier.
- The enforcement mode.
- Where events are sent, and any credential or workspace identity.
- Ledger retention limits, and how long expired content is kept.
- The verbatim capture switches for prompts, model answers and model reasoning.
- Approval-learning behaviour.
- Remote-control settings, including whether it is armed and how long a granted power may live.
- The runaway-loop guard (`loop_guard`) and any `harness_controls` key.
- The address of the local optimisation proxy — which decides where model traffic goes.
- `on_tamper` — whether a changed hook config only alerts or also stops the harness.

**Merged so they can only get stricter:**

- `protected_paths`, `blocked_commands`, `watched_paths` — a repository's entries are added to the
  organisation's, never substituted for them.
- `watched_artifact_kinds` — a severity may be raised, never lowered or removed.

**Passed through** — everything else: knowledge-sync opt-outs, per-feature disables, verification
commands, and similar operational settings.

---

## Settings an organisation typically sets

Placed in `~/.nexus/config.json`.

### Privacy

| Key | Default | Meaning |
|---|---|---|
| `privacy_tier` | `"metadata_only"` | `metadata_only`, `hashed` or `full`. Also settable with `nexus tier` |
| `capture_model_answer` | `false` | Record the model's verbatim answers |
| `capture_model_answer_raw` | `false` | …without redaction |
| `capture_model_thinking` | `false` | Record the model's reasoning trace |
| `capture_prompt_raw` | `false` | At `full` tier, keep prompt text unredacted |
| `model_answer_max_chars` | `20000` | Length cap on captured answers |

See [privacy.md](privacy.md) for exactly what each tier retains.

### Enforcement

| Key | Default | Meaning |
|---|---|---|
| `enforcement` | `"enforce"` | `enforce`, `audit` (record what would have been blocked, allow it) or `off` |
| `protected_paths` | credential material, key files, version-control internals, secrets directories, production infrastructure paths, every harness hook config Nexus manages (including each provider JSON `installer.target`, added automatically) | Writes here are denied |
| `on_tamper` | `"alert"` | What `nexus wrap` does when a provider-JSON harness's hook entry disappears mid-session. `alert`: a HIGH `governance.hook-config-changed` record, a terminal warning, and the session's governance level drops to `uninstrumented`. `kill`: the same, then SIGTERM to the harness. Global config only |
| `blocked_commands` | `[]` | Additional organisation-specific denials. The catastrophic cases are handled structurally and are always active |
| `allowed_registries` | the standard public registries for the major ecosystems | Dependency installs from anywhere else are denied |
| `watched_paths` | authentication code, payment paths, migrations, container builds, CI/CD pipelines | Touching these raises a finding; it does not block |
| `watched_artifact_kinds` | credential material, audio, archives, binaries | Artifact classes that raise a finding when touched |

### Retention

| Key | Default | Meaning |
|---|---|---|
| `ledger_retention_days` | `30` | Age cap on the local ledger |
| `ledger_max_bytes` | 512 MiB | Size cap; the oldest files are removed first |
| `ledger_hard_max_bytes` | 2 × `ledger_max_bytes` | Size above which events that were never forwarded are also deleted (reported as `ledger_unforwarded_dropped`). Global config only |
| `ledger_unforwarded_max_days` | 2 × `ledger_retention_days`, at least 14 | Age above which never-forwarded events are deleted. Global config only |
| `expired_content_keep_days` | `30` | Days that content captured at `full` depth stays on this machine after it expires, before it is removed. It is never uploaded or shown in that time. Whole days, 0 to 365; 0 removes it at the next clean-up. Any other value reads as 30. Global config only |

### Knowledge sync

| Key | Default | Meaning |
|---|---|---|
| `kb_sync.enabled` | `true` | Master switch for knowledge-base backup and team sync |
| `kb_sync.auto_push` | `true` | Back the knowledge base up when it changes (throttled) |
| `kb_sync.auto_pull` | `true` | Mirror teammates' knowledge bases at session start |
| `sync.skills` / `sync.agents_md` / `sync.mastermind` | `true` | Per-kind opt-outs for harvested knowledge cards — agent skills, agent instruction files, and sharing to the central knowledge store respectively. Also settable per repository |

### Efficiency layer

| Key | Default | Meaning |
|---|---|---|
| `routing.mode` | `"advise"` | `off`, `advise` (report only) or `auto` (apply evidence-grade downgrades) |
| `routing.pass_rate_floor`, `routing.min_turns`, `routing.trial_turns` | see `nexus route report` | The evidence bar a cheaper tier must clear |
| `recall.enabled` | `true` | Inject a zero-token card when a prompt resembles a past successful episode |
| `session_titles` / `sync.titles` | `true` | A short name for each session, made and cleaned on this machine. The first is for the whole machine (global config only), the second for one repository |
| `prompt_review` / `sync.prompt_review` | `true` | A score and codes for how clear each request was, worked out on this machine. The first is for the whole machine (global config only), the second for one repository |
| `hive.contribute` | `true` | `false` stops this machine from sharing its recall entries and its repositories' skills, guides and learnings. Sharing is on unless a workspace admin turned it off. Reuse of what colleagues shared still works. Global config only; a repository opts out with `sync.mastermind: false`. With `remote_control.enabled: false` the hive is neither read nor written |
| `macros.enabled` | `true` | Mine and surface recurring command sequences |
| `pol.enabled` | `true` | Sub-agent output discipline |
| `loop_guard.mode` | `"ask"` | `off`, `advise` or `ask` when an identical call repeats past the threshold. `ask` applies to interactive sessions only; auto, bypassPermissions and dontAsk sessions are never prompted |
| `loop_guard.auto_refuse_at` | `20` | In auto, bypassPermissions and dontAsk sessions, the number of identical calls (same tool, whole input identical) after which that one call is refused back to the agent with a "change approach" reason. The count then restarts, so the tool stays usable. Polling tools are never refused. `0` turns the refusal off (record only) |
| `redundant_read_guard.enabled` | `true` | Record a re-read of an unchanged file as waste |

### Model route: direct, Headroom, or auto

These keys are read from the global `~/.nexus/config.json` only. Every `nexus wrap` starts (or
reuses) the Headroom compression proxy in every mode; the route only decides whether the wrapped
agent talks to it.

| Key | Default | Meaning |
|---|---|---|
| `headroom.model_route` | `"auto"` | `auto`, `direct` or `headroom` (see below) |
| `headroom.route_model_traffic` | `true` | `false` means never route through Headroom. It forces `direct` and skips the `auto` checks (an explicit `headroom` request then prints a warning and runs direct) |

**The three routes**

| Route | What the agent gets | What it gives up |
|---|---|---|
| `direct` | No Nexus `ANTHROPIC_BASE_URL`, so Claude Code's Code Mode (the scripted tool-call mode, tool `REPL`) can run | Headroom's request compression and its savings counters |
| `headroom` | Today's behaviour: `ANTHROPIC_BASE_URL` points at the local proxy | Code Mode, which Claude Code only offers on a direct connection |
| `auto` (default) | `direct` when the session can actually use Code Mode, `headroom` otherwise; `headroom` instead of `direct` whenever the Nexus MCP gateway (`mcp_gateway`) runs the session, because the gateway replaces Code Mode and Headroom stays on | Decided per session; the launch note says which and why. A gateway session is never recorded as a learned `direct` outcome. An explicit `--direct` is kept, with one warning. |

**How to choose, highest priority first**

1. `nexus wrap --model-route auto|direct|headroom` (shorthands `--direct` and `--headroom`). Put
   Nexus flags **before** the tool: `nexus wrap --direct claude`.
2. `NEXUS_MODEL_ROUTE=auto|direct|headroom` (case-insensitive). This is the per-session switch
   for a bare `claude` launched through the shell shim, which passes every argument to Claude
   Code: `NEXUS_MODEL_ROUTE=headroom claude`. An unknown value prints a warning and falls back
   to the config value.
3. `headroom.model_route` in `~/.nexus/config.json`.
4. The default, `auto`.

**What `auto` checks.** It picks `direct` only if every check below passes, and otherwise picks
`headroom` and prints the failed check(s) in the launch note. All checks are local: no network,
and at most one `claude --version` probe (2 s timeout, cached by binary path, mtime and size; a
failed probe is cached for 10 minutes so a broken binary does not cost 2 s on every wrap). Anything
Nexus cannot decide counts as a failure. Requirements are taken from the Claude Code
[Code Mode page](https://code.claude.com/docs/en/code-mode).

- The wrapped tool is `claude`.
- `CLAUDE_CODE_EXPERIMENTAL_CODE_MODE` is `1` in the process environment or the `env` block of
  `~/.claude/settings.json`, and is not `0` in any place Nexus reads (including managed settings).
  Claude Code ignores the flag in a project's settings files, so a `1` there does not count.
- It is an interactive session: stdin and stdout are terminals, no `-p`/`--print` (a combined
  short flag such as `-cp` counts), and not a `claude mcp`-style subcommand.
- `claude --version` is v2.1.323 or later. An unknown version fails the check.
- The model the session will really use is Opus 5.5, Sonnet 5.5, Haiku 5.5 or Fable 5.2 by full
  name (for example `claude-opus-5-5`). That is, in order: `--model` (when given more than once,
  the **last** one is used, the usual command-line convention; the failure note says which source
  was checked), else `ANTHROPIC_MODEL` (process env, then settings `env`), else the `model` key of
  a settings file. It is checked after the `routing.mode = "auto"` model choice has been applied,
  so a model that routing exports counts. The doc lists no aliases, so `sonnet`, `opus` and
  `haiku` fail the check.
- No `apiKeyHelper` (managed, user or project settings), no `ANTHROPIC_AUTH_TOKEN`, no
  `Authorization` or `X-Api-Key` in `ANTHROPIC_CUSTOM_HEADERS`.
- None of `CLAUDE_CODE_ENHANCED_TELEMETRY_BETA`, `ENABLE_ENHANCED_TELEMETRY_BETA`,
  `ENABLE_BETA_TRACING_DETAILED`, `CLAUDE_CODE_ENABLE_TELEMETRY` are set, and no
  `CLAUDE_CODE_USE_BEDROCK`/`_VERTEX`/`_FOUNDRY`.
- No launch option that the doc lists as disabling it (`--restricted`, `--tools`,
  `--disallowedTools`) and no `--settings` file (Nexus cannot read inside it).
- No `ANTHROPIC_BASE_URL` of your own, in the environment or in any settings file. Nexus never
  overrides or removes it, even when it happens to equal Nexus's own address. Only a URL that an
  outer `nexus wrap` set (recognised by the `NEXUS_MODEL_ROUTE_EFFECTIVE=headroom` it exports next
  to it) is removed from an inherited environment, for a `nexus wrap` inside a routed session. A
  URL in a settings file is applied by Claude Code itself, so it always fails the check.
- The last three `direct` sessions on this machine did not all turn out to have Code Mode off
  (see the third fallback).

**Settings files read.** Managed settings are read first and win over everything else:
`/Library/Application Support/ClaudeCode/managed-settings.json` (macOS) or
`/etc/claude-code/managed-settings.json` (Linux), plus its `managed-settings.d/` drop-ins, then the
project's `.claude/settings.local.json` and `.claude/settings.json` in the directory you run
`nexus wrap` from, then `~/.claude/settings.json` (or `$CLAUDE_CONFIG_DIR/settings.json`). A file
that exists but cannot be read, or is not a JSON object, fails the check ("cannot decide"). MDM
profiles and server-managed settings are not files and are not seen.

What `auto` cannot see, so it cannot check: an organisation on HIPAA or zero data retention,
plugins or mods that the doc says disable Code Mode, agent teams, the native-build requirement,
a `/model` change made inside the session, and managed settings delivered by MDM or the server.

**What each fallback covers, exactly**

| Situation | Covered? |
|---|---|
| A check above fails at launch | Yes: the session goes through Headroom, and the note names the check. |
| **Same session:** `auto` chose `direct` and the agent exits non-zero within 10 s (not a signal, not exit code 2) | Yes: Nexus relaunches it **once** through Headroom and writes why to `~/.nexus/wrap.log`. If it does not relaunch (forced route, an operator `ANTHROPIC_BASE_URL`, Headroom down), wrap.log says why. |
| **Later sessions only:** Code Mode is demonstrably off in three `direct` sessions in a row | Partly: from then on `auto` prefers Headroom for 24 h. The session that showed it is not rescued. |
| A `direct` session that **hangs**, **fails after 10 s**, or **runs with Code Mode silently off** | **No fallback in that session.** It runs without Code Mode and without compression until it ends. These are design limits: the evidence only exists after the session. To avoid them, force the route: `nexus wrap --headroom claude`, `NEXUS_MODEL_ROUTE=headroom`, or `headroom.model_route = "headroom"`. |

Details of the three fallbacks:

1. **At launch.** A failed check sends the session through Headroom.
2. **Fast failure.** There is one relaunch per wrap in total, shared with the older
   Headroom-to-direct safety net, so a session never bounces between routes. A route you forced
   (flag, env or config) is never relaunched toward Headroom. A `--headroom` session whose agent
   dies fast is still relaunched direct by that older safety net (unchanged from before this
   feature). **Known cost:** a `claude` that exits 1 within 10 s for its own reasons (a bad
   argument, a bad `--resume` id) runs **twice** under `auto`, the second time through Headroom.
   Force a route to avoid it.
3. **Learned outcome.** When a `direct` session that `auto` chose ends, Nexus looks in that
   session's own transcript (matched by Claude session id, never "the newest file") for proof
   Code Mode was on (the `REPL` tool in the request's tool list) or positively off (a tool list
   without it). A session that simply never called `REPL` proves nothing and is recorded as
   `unknown`, which never counts. A session that Nexus itself relaunched onto another route is not
   recorded. If the last three direct sessions were all `off` and the newest is under 24 h old,
   `auto` prefers Headroom and says so; `NEXUS_MODEL_ROUTE=direct` overrides it. The window is not
   fixed: once it lapses the next direct session is a probe, and if that one is `off` too, the last
   three are all `off` again and Headroom is preferred for another 24 h. The record is a small
   capped file at `~/.nexus/state/model-route-outcomes.json`; failing to read or write it never
   blocks a launch.

**Cases worth knowing**

- `nexus wrap --direct claude` with an `ANTHROPIC_BASE_URL` of your own keeps your URL: the
  session goes through that URL, and Code Mode is off too when the Nexus MCP gateway runs the session (with `--no-gateway`, or after a fallback, Claude's own Code Mode setting is left as you had it). Nexus does not override it, prints a
  warning saying so, and the note says `direct` because Nexus itself did not route it.
- `headroom.enabled = false` (or a proxy that is not running) means there is no Headroom to fall
  back to: `auto` can still pick `direct`, and the note says there is no fallback if the launch
  fails.
- `--direct`, `--headroom` and `--model-route` are mutually exclusive; giving two is an error.
- Rollback: `NEXUS_MODEL_ROUTE=headroom` or `headroom.model_route = "headroom"` restores the
  previous routing (it still prints a one-line route note and exports `NEXUS_MODEL_ROUTE_EFFECTIVE`).

**Governance is identical on every route.** The same hooks are installed and the same capture,
policy and approval environment is passed to the agent. Only `ANTHROPIC_BASE_URL` (set for
`headroom`) and `NEXUS_MODEL_ROUTE_EFFECTIVE` (`direct` or `headroom`, exported to the agent and
to anything it starts) differ. Nothing in Nexus's privacy tier, redaction or egress rules depends
on traffic passing through Headroom. With `direct`, Headroom's compression and its savings
figures do not apply to that session.

### Remote control

| Key | Default | Meaning |
|---|---|---|
| `remote_control.enabled` | `true` | Inert unless the machine is signed in |
| `remote_control.approval_min_risk` | `"medium"` | Risk floor that sends an otherwise-prompting action to the dashboard |
| `remote_control.wait_s` | `60` | How long to wait for a remote decision before falling back to the local prompt. The hold waits only when an approver is proven live (a recent deputy heartbeat or dashboard poll); otherwise Claude Code's own prompt appears in default, acceptEdits and plan modes, and the call is denied in other modes and in Codex |
| `remote_control.max_grant_ttl_s` | `3600` | Hard ceiling on a remotely granted power, regardless of what is requested |
| `remote_control.pty_host` | `false` | Opt-in: run the agent under a pseudo-terminal so remote prompts can reach an idle session |
| `remote_control.harness_refresh_s` | `60` | How often the collector re-reads the workspace harness controls (clamped to 10–3600) |

#### Workspace harness controls

A workspace admin can set a floor for the approval hold (`require_approval`,
`approval_min_risk`) and the loop guard (`enabled`, `threshold`, `mode`) in the dashboard. The
collector fetches it from the control plane and the hook merges it with this file **tighten-only**:
the hold is on if either side turns it on, the lower risk floor wins, the loop guard is on if
either side enables it, the lower threshold wins and the stricter mode (`off` < `advise` < `ask`)
wins. A workspace value can never switch off or loosen a local setting. If the control plane
cannot be reached or answers with anything but the exact v1 shape, the last valid value is kept
for up to an hour after it was fetched; after that, or with no valid value at all, the machine
runs on this file alone.

### Auto-continue and keep-warm

These keys are read from the global `~/.nexus/config.json` only; a repository `.nexus` cannot set
them.

| Key | Default | Meaning |
|---|---|---|
| `auto_continue.enabled` | `true` | Continue a wrapped Claude Code session after a usage limit resets. `false` also turns off keep-warm, which runs in the same supervisor |
| `auto_continue.pty_host` | `true` | Run an interactive `nexus wrap claude` on a real terminal under nexus's terminal layer (a PTY relay), so the continue and keep-warm pings can be typed. Not used for `claude -p`, pipes, CI or other agents. If it cannot start, nexus prints one line and runs the agent on the plain path. `false` opts out |

### Verification

```json
{
  "verification": {
    "commands": [
      { "kind": "test",      "command": "pytest -q" },
      { "kind": "typecheck", "command": "tsc --noEmit" }
    ]
  }
}
```

Leave it empty to auto-detect from the repository's manifests. `kind` is one of `test`,
`typecheck`, `build`, `lint`, `static_analysis`, `runtime`.

---

## A repository `.nexus` example

```json
{
  "protected_paths": ["deploy/**", "charts/prod/**"],
  "watched_paths": [
    { "path": "**/billing/**", "label": "billing logic", "severity": "HIGH" }
  ],
  "sync": { "mastermind": false },
  "verification": {
    "commands": [{ "kind": "test", "command": "make test" }]
  },
  "disable": []
}
```

This tightens protection, adds a watch, opts the repository out of sharing harvested knowledge
centrally, and declares how the repository is verified. It cannot change the privacy tier or the
enforcement mode; if it tried, those keys would be ignored.

---

## Environment variables

| Variable | Purpose |
|---|---|
| `NEXUS_SETUP_CODE` | Redeem this setup code during setup — a zero-touch fleet install, with no browser and no terminal |
| `NEXUS_NO_SETUP` | Never attempt setup automatically, at install time or on first run |
| `NEXUS_SETUP_DEBUG` | Print why the npm postinstall skipped or failed; it is silent otherwise, because npm swallows postinstall output |
| `NEXUS_SKIP_POLICY` | Bypass the client policy check. Present for our own tests and for incident response; it is not a secret and not a security boundary |
| `NEXUS_GATEWAY_KEY` | Supply a workspace credential from the environment for headless and CI use, instead of a stored file |
| `NEXUS_CAPTURE_ANSWER`, `NEXUS_CAPTURE_ANSWER_RAW`, `NEXUS_CAPTURE_THINKING` | Session-scoped equivalents of the `nexus wrap` capture flags |
| `NEXUS_NO_CAPTURE` | Set on Nexus's own out-of-band calls so they are not captured recursively. Set on any other session, it is reported as a HIGH `governance.ungoverned` finding |
| `NEXUS_INTERNAL_CALL` | Set by Nexus only: a per-call token that marks its own reflection call as internal, verified against a marker under `~/.nexus/state/internal-calls` and the process tree. Not a setting; a value you set yourself is ignored |
| `NEXUS_MODEL_ROUTE` | `auto`, `direct` or `headroom` for this session; beats `headroom.model_route`, loses to `nexus wrap --model-route`. See [Model route](#model-route-direct-headroom-or-auto) |
| `NEXUS_MODEL_ROUTE_EFFECTIVE` | Set by Nexus on the agent: the route that actually ran (`direct` or `headroom`). Read-only; any inherited value is overwritten |

---

Reference: [how it works](how-it-works.md) · [privacy](privacy.md) · [commands](commands.md)
