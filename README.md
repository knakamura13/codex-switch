# codex-switch

Multi-account runtime switching for Codex.

codex-switch keeps several ChatGPT Codex accounts on one machine and runs Codex through a small
local proxy. When the current account reaches a usage limit, a managed session can hot-load another
account with usable quota so the next turn continues without editing `auth.json` or restarting the
TUI.

![codex-switch usage overview](docs/assets/usage-overview.svg)

![codex-switch runtime auto-switch warning](docs/assets/runtime-auto-switch.svg)

## Quick start

This fork is not published to crates.io. Install it from GitHub:

```sh
cargo install --git https://github.com/knakamura13/codex-switch --locked
```

Or install from a clone, which also works for local edits:

```sh
git clone https://github.com/knakamura13/codex-switch
cd codex-switch
cargo install --path . --locked
```

Upstream releases on crates.io (`cargo install codex-switch`) do not include the credit guard.

Add accounts, inspect their quota, and start a managed Codex session:

```sh
codex-switch login personal
codex-switch login work
codex-switch usage --all
codex-switch run -- resume
```

Use `codex-switch run` anywhere you would normally start an interactive Codex session. Arguments
for Codex must appear after `--`; for example, `codex-switch run -- resume --last` starts
`codex resume --last` with runtime account switching enabled.

## Two-account setup

Use this walkthrough for one personal and one work ChatGPT account.

1. Log in to each account once. Device authorization prints a URL and a code. Open the URL in the
   Chrome profile for that account:

   ```sh
   codex-switch login work --device-auth
   codex-switch login personal --device-auth
   ```

   Logins do not change `~/.codex/auth.json`, so a Codex session that is already running keeps working.

2. Confirm both accounts report quota, and that extra usage credits are blocked:

   ```sh
   codex-switch usage --all
   codex-switch credits status
   ```

3. Quit the ChatGPT desktop app before you run `switch`. `switch` refuses while unmanaged Codex
   processes run. Whether the desktop app counts as one is not verified.

4. Start Codex through codex-switch instead of `codex`:

   ```sh
   codex-switch run
   ```

Then:

- At 95% on the active account, the next turn is refused and the TUI shows an error. A usable
  replacement is switched in by a background check if one exists. Otherwise, wait for the window to reset.
- At 100%, a running turn is interrupted. Send the request again after the switch.
- To use credits for one stretch of work, run `codex-switch credits allow`. Run
  `codex-switch credits block` when you finish. The setting applies to every running session until
  you block it.

## T3 Code

T3 Code starts its own `codex app-server` and reads `~/.codex/auth.json`, so it bypasses
`codex-switch run`. To route T3 turns through the credit guard and auto-switch:

1. Install codex-switch from this checkout, as in the quick start.
2. Set T3 Code's Codex `binaryPath` to `scripts/codex-switch-for-t3` in this repository. The
   script answers T3's `--version` and `app-server --help` probes with the real `codex`, and sends
   `app-server` to `codex-switch app-server`.
3. Restart T3 Code so it starts a new app-server.

`codex-switch app-server` serves the JSON-RPC protocol on stdin and stdout. It runs the same proxy,
guard, and switching as `codex-switch run`. It exits when T3 closes stdin.

## Highlights

- Store and manage multiple Codex accounts locally.
- Login with browser OAuth or device authorization.
- Import and export Codex-compatible `auth.json` files.
- Switch accounts safely or exclude selected accounts from automatic use.
- Run Codex with quota-aware, in-session switching for ChatGPT OAuth accounts.
- Report returned usage windows, credits, reset credits, and overall pool forecasts.
- Diagnose installation, auth, process, permission, and runtime-log problems locally.
- Keep credentials local under `~/.codex-switch` with private Unix file permissions.

## Common commands

| Task | Command |
| --- | --- |
| Add an account | `codex-switch login <name>` |
| List accounts | `codex-switch list` |
| Check all usage | `codex-switch usage --all` |
| Start managed Codex | `codex-switch run -- [CODEX_ARGS]...` |
| Switch explicitly | `codex-switch switch <name-or-id>` |
| Run a one-shot quota check | `codex-switch auto-switch` |
| Diagnose the installation | `codex-switch doctor` |

Run `codex-switch --help` to list every command, or
`codex-switch <command> --help` for the authoritative options for one command.

## How runtime switching works

`run` starts `codex app-server`, launches the remote Codex TUI through a local WebSocket proxy, and
monitors usage signals. Usage-limit errors and hard-limit notifications trigger recovery attempts;
best-effort checks also run in the background. A usable replacement is applied to the running
app-server after active turns finish, without restarting the TUI or automatically replaying work.
The fork's hard-limit trigger is the exception: it interrupts running turns first. See
[Extra usage credits](#extra-usage-credits).

Runtime switching requires ChatGPT OAuth accounts. API key accounts can still be stored and used
for explicit switches, but they are not usage-checkable and cannot be hot-loaded into a managed
session. See [Runtime auto-switching](docs/runtime.md) for triggers, limitations, and diagnostics.

### Extra usage credits

This fork keeps extra usage credits unused by default. Under `run`:

- At 95% or more on the 5-hour or weekly window, or while usage is unknown, new turns are refused with an error in the TUI
  until a replacement account takes over or the window resets.
- At 100% on either window, running turns are interrupted before the switch to a replacement.
- `codex-switch credits allow` lifts both rules for every running session. `codex-switch credits block`
  restores them. `codex-switch credits status` prints the current setting.

The override is a flag file at `~/.codex-switch/allow-credits`, read on each request. It stays
on until you block it. The balance is not reported while credits are present, so overage size is
not measured. At startup, after each account switch, and every 60 seconds, the guard fetches the active account's usage.
While that usage is unknown, turns are refused. A failed fetch retries every 15 seconds.

## Documentation

- [Account management](docs/accounts.md): login, import, export, switch, enable/disable, storage,
  and credential safety.
- [Runtime auto-switching](docs/runtime.md): one-shot and managed switching, triggers, and runtime
  behavior.
- [Usage reporting](docs/usage.md): usage windows, pool forecasts, earned resets, and JSON output.
- [Maintenance and diagnostics](docs/maintenance.md): doctor, runtime logs, and updates.
- [Development and releases](docs/development.md): local validation and the release workflow.

## Storage and security

Stored accounts, including their credentials, live in `~/.codex-switch/accounts.json`. Switching
writes Codex auth data to `$CODEX_HOME/auth.json` when `CODEX_HOME` is set, or `~/.codex/auth.json`
otherwise. Do not print, share, or commit these files. See
[Account management](docs/accounts.md#storage-and-security) for details.

## License

[MIT](LICENSE)
