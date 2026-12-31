# Upgrading

```bash
npm i -g @swfte/nexus@latest     # or: nexus update
```

Running sessions stay governed through the upgrade: an older collector is restarted safely, and
your agents keep working. If the refresh is refused (sudo, or a collector that isn't provably
yours), run `nexus collector refresh` as yourself.

After the refresh, Nexus probes your approver (the deputy or the dashboard). A deputy that an
upgrade left on the old build is restarted, and `nexus doctor` exits non-zero if the approval hold
is on and no approver answers.

**If every tool call is denied with "no approval arrived" or "no approver is live"**, recover from
your own terminal (not from inside the agent):

```bash
nexus deputy start                       # restart the deputy on this build
nexus doctor                             # shows which approver is not answering, and the fix
```

Or approve the held call in the Nexus dashboard (Risk / Approvals). Or, in your own editor, edit
`~/.nexus/config.json`: set `remote_control.approval_min_risk` to `"high"` so that only the
riskiest calls wait for an approver, or `remote_control.enabled` to `false` to turn remote control
off. A workspace that sets `require_approval: true` keeps the hold on whatever is set locally.

There is no command that lifts the hold. `nexus approvals release` only prints these steps.

When the deputy is not running, each refusal and the start of each session now say so.

## Upgrading to 0.7.0

Run `nexus drain` first if you captured content that has not been sent. Hive sharing is on unless an administrator turned it off, so ask
an administrator to mark repositories that must stay private (console: Hive, "What computers may share"). If you had replaced
`protected_paths` or `protected_read_paths` on purpose, use `unprotected_paths` now.

From this version, a check that fails or takes over 15 seconds stops the action (Claude Code 2.1.295 and later). Run `nexus unwrap`
before you remove Nexus. `"hook_on_failure": "continue"` in `~/.nexus/config.json` goes back to letting the action through.

## Upgrading to 0.4.5: auto mode with the deputy down

- **What changed in auto mode.** A stopped deputy no longer locks an auto-mode session out.
  Reads (`Read`, `Grep`, `Glob`, `LS`) and orchestration (`Agent`, `SendMessage`, `ToolSearch`,
  task bookkeeping) are not held. Every other gated call is decided by your deputy rules
  (`~/.nexus/deputy-rules.json`) even while the deputy is stopped: the hook applies them itself,
  and records each decision in the ledger with `decided_by: "deputy-rules-inproc"`.
- **Why that is safe.** The hook calls the deputy's own decision function on the same rules
  file, so it can allow only what the running deputy would. A malformed rules file, a
  destructive command or a tripped hourly breaker never auto-allow. A spawned agent's own tool
  calls pass through the same hook. The session's tools and shell writes into `~/.nexus`
  (the rules file included) are denied (a write through an interpreter is the known residual),
  and reading private keys, tokens, `.env` files and home credential stores is denied by policy.
- **What still escalates.** A call no rule settles goes to Claude Code's own permission flow:
  the normal prompt in default, acceptEdits and plan modes, and Claude Code's auto-mode decision
  in `auto` (`remote_control.hold_fallback: "native"`, the default). Set it to `"deny"` for the
  strict 0.4.2 behaviour. A hold your workspace mandates always uses the strict behaviour.
- **The deputy starts by default.** `nexus wrap` and every session start make sure one
  background deputy runs (the deputy is on by default and its built-in rules need no rules
  file), logging to
  `~/.nexus/state/deputy.log`. Opt out with `"deputy": {"autostart": false}` in
  `~/.nexus/config.json`; stop it with `nexus deputy stop`. `nexus deputy start` in a terminal
  takes over from it. `nexus doctor` reports which one runs.

0.4.4 (0.4.3 was tagged but never published) ships the deputy-down fix (a stopped deputy is named in every refusal, and `nexus update`
restarts a deputy that crashed). If `nexus doctor` says the deputy is down, run
`nexus deputy start` in its own terminal. `nexus doctor` and `nexus status` now start with a
one-line verdict on stderr (stdout is unchanged JSON); add `--json` to silence it.

## Upgrading to 0.4.4

0.4.4 (0.4.3 was tagged but never published) ships the deputy-down fix (a stopped deputy is named in every refusal, and `nexus update`
restarts a deputy that crashed). If `nexus doctor` says the deputy is down, run
`nexus deputy start` in its own terminal. `nexus doctor` and `nexus status` now start with a
one-line verdict on stderr (stdout is unchanged JSON); add `--json` to silence it.

## Upgrading from 0.4.0/0.4.1

0.4.2 fixes the approval-hold lockout. The hold now waits only when an approver is proven live.
Otherwise Claude Code shows its own permission prompt in default, acceptEdits and plan modes, and
the call is denied in every other mode and in Codex.

`nexus approvals release` now only prints the human recovery steps. To recover, approve from the
dashboard, restart the deputy, or edit `remote_control` in `~/.nexus/config.json` yourself;
`nexus doctor` shows the steps.
