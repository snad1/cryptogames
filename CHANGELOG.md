# Changelog

## CLI v1.27.1 - a bet CryptoGames keeps refusing stops the lane with the reason (2026-12-11)

A bet CryptoGames answers but refuses used to be retried with a growing pause, forever. The lane looked like it was running but placed nothing, and nothing said why.

- After 5 refusals in a row the lane stops. Its status, and the reason on the dashboard lane card, reads like "CryptoGames refused the bet (0.00010000 USDT): <CryptoGames's message>". The service exits 0, so its unit does not restart it into the same refusal.
- A refusal is an error in an HTTP 200 reply or an HTTP 400/422, other than insufficient balance. Timeouts, 429s and other errors are retried as before.
- A bet that lands resets the count.
- The log line for a refused bet names the amount and currency.
- **Rollback:** revert this commit.

## CLI v1.27.0 - session box: pre-bet loss cap, phases, loss restart, balance goal (2026-12-10)

WolfBet's session box (WolfBet CLI v2.38.0) now runs on Crypto.Games too. Everything is off by default, and with it off a session bets exactly as before. None of this changes the odds. It only chooses how a loss arrives.

| Setting | What it does |
|---|---|
| `hard_cap` | Checks the next bet before it is placed. A bet that would take the session loss past `max_loss`, or the balance below `stop_on_balance`, is not placed. The session ends with "Loss cap" or "Balance floor". |
| `restart_after_loss` | Starts a new session after a session ends at its loss cap. Needs `recurring`, `hard_cap`, `max_loss` and `stop_on_balance`, and a balance still above the floor. |
| `balance_goal` | Stops the bot when the balance reaches this amount. It never restarts. |
| `hybrid_recover_at`, `hybrid_recover_strategy`, `hybrid_recover_bet` | At this session loss, bets with another strategy (1-7) from its own first bet (a multiple of `base_bet`) until the session is back to break-even. |
| `hybrid_press_at`, `hybrid_press_floor`, `hybrid_press_strategy`, `hybrid_press_bet` | At this session profit, bets with another strategy until profit falls to the floor or the session cashes out at `max_profit`. |

- Setting a phase threshold switches the pre-bet cap on too. Rule-Based (8) cannot be a phase strategy. CryptoRider (6) switches over/under by the phase strategy, not the configured one.
- A phase switch logs `PHASE session N: base (...) -> recover (...)`. The session row reads "Hybrid: <strategy>" when phases are on.
- `config-set` warns, naming the setting, when the rules cannot work. Examples: a cap without `max_loss`, a restart without a floor, a first bet larger than the cap, thresholds out of order. The bot then refuses to start with the same message. The service exits 0, so its unit does not retry and then start betting by itself once the config is fixed.
- The Config page gains a "Strategy switching" section. "Stop at balance goal" and "Never bet past a stop" are under Stops, and "New session after a capped loss" is under Restarts. Every key is per lane and applies on the next start.
- The checks per bet are in-memory arithmetic only.
- Needs casino-shared 0.21.0 (`shared.core.session_box`). An older install says to run `cgctl update` instead of showing a traceback.
- **Rollback:** revert this commit. Saved session box keys are then ignored.

**Tests**: `tests/test_session_box.py` (new):
- the cap stops before the bet that would pass `max_loss`, allows an exact fit and keeps the floor;
- without the cap the bet is placed;
- a capped loss restarts only with every guard, and the loop opens a new session;
- the balance goal stops for good;
- phases pick the strategy and first bet, and the loop bets the recovery strategy and returns to base;
- config-set saves, switches off, refuses bad values and warns;
- a round trip and a lane override work;
- the start-up refusal uses the right exit code;
- the Config page shows the new section.

`tests/test_lane_registry.py`: an install without `session_box` gets the update message.

## CLI v1.26.0 - strategy, custom rules and game on the Config page (2026-12-10)

- The dashboard Config page now sets **Strategy**, **Losses before multiplying** (Delay Martingale) and **Custom rules** (the rules builder, as on WolfBet). The engine already ran them; only `--config-set` and the page lacked them.
- **Dice direction** (over or under) is on the page, per lane.
- Rule-Based is strategy 8. Rules are checked when saved: a bad rule, an unknown strategy or a threshold under 1 is refused and nothing is saved. `custom_rules_text=off` clears the rules.
- **Rollback:** revert this commit. Saved values stay in the config file and the old version still reads them.

**Tests**: `tests/test_config_page_keys.py` (new): schema places and labels; Rule-Based with a rule saves and loads; rules off; the threshold; refusals save nothing; the dice direction saves on Base and on a lane.

## CLI v1.25.1 - dashboard reads start faster (2026-12-09)

- requests, rich now load on first use, not at start. A read the dashboard makes (`--lane-ids`, `--status --json`, `--config-show --json`) never loads them, so it costs about 33 ms of CPU locally instead of 77 ms. Output and exit codes are unchanged.
- The console and the HTTP session are built on first use, once, and then replace their stand-in, so a bet pays nothing extra. The session still takes the saved proxy when it is built.
- Needs casino-shared 0.20.0 (`shared.core.lazy`); an older install says to run `cgctl update` instead of a traceback.
- **Rollback:** revert this commit.

**Tests**: `tests/test_lazy_imports.py` (new): the dashboard reads and a JSON error load none of requests or rich; the console and the HTTP session become the real objects on first use.

## install.sh - a stopped TG bot stays stopped (2026-12-09)

- The TG watchdog that `install.sh` installs restarted `cryptogames-tg` every 2 minutes whenever its heartbeat was stale, and a stopped or disabled TG bot never writes one, so it kept starting a TG bot the owner had stopped. The watchdog now acts only while `cryptogames-tg` is running: a stuck TG bot is still restarted, a stopped one is left alone.
- Applies to new installs. This bot's watchdog is not installed on the live host, so nothing changes there.
- **Rollback:** revert this commit.

**Tests**: a stopped TG bot gets no restart; a running one with no heartbeat is restarted.

## CLI v1.25.0 - lane 1 takes its own values (2026-12-08)

- Lane 1 takes its own values, like every other lane: `--config-set lane1.KEY=VALUE` sets one, `lane1.KEY=default` drops it. Lane 1 runs Base, then its preset, then its own values. Base itself is unchanged.
- `--config-schema` reports `lanes.override_lanes.min` 1, so the dashboard shows a Lane 1 tab.
- Adding a lane as a copy of lane 1 copies lane 1's own values too.
- Needs casino-shared 0.19.0 (it reads lane 1's values). No live lane has lane 1 values today, so nothing changes until one is set.
- **Rollback:** revert this commit and casino-shared 0.19.0. Lane 1 values saved in the meantime are then ignored again.

**Tests**: lane 1's own value beats its preset, shows in config-show, is copied by lane add and drops back to the preset on `default`; `lane0` is refused; schema min 1.

## cgctl 1.10 / TG v1.13.0 - the old web is removed (2026-12-07)

- `web/` is deleted: the FastAPI app, its `install.sh`, its requirements and its templates. The casino dashboard serves its pages.
- `cgctl web remove` stops, disables and deletes a leftover `cryptogames-web` unit, and keeps `~/cryptogames-web` (its database and `.env`) for you to delete by hand. Every other `cgctl web ...` only prints where the dashboard is.
- `status-all` lists the old web only while its unit file still exists. `cgctl update` no longer copies or restarts any web files.
- TG `/web` sends a one-use dashboard sign-in link that expires in 5 minutes, signed by `shared.tg.dashboard_link`. It needs `CRYPTOGAMES_DASHBOARD_URL` and `CRYPTOGAMES_TG_DASHBOARD_SECRET` (the dashboard's `tg_login_secret`, 32+ bytes); without them, or with a weak secret, it replies "The web dashboard isn't set up yet." and logs what is missing. The old-web JWT link, `CRYPTOGAMES_WEB_URL` and `CRYPTOGAMES_WEB_SECRET_KEY` are gone, and so is `python-jose`.
- Needs casino-shared 0.17.0; the TG bot refuses to start on an older one and says to run `cgctl update`.
- **Rollback:** revert this commit and run `cgctl update`.

**Tests**:
- `tests/test_ctl_web_remove.py` (new): `web remove` with and without a leftover unit, the dashboard pointer, `status-all` and no web step in `update`;
- `tests/test_tg_web_link.py` (new): the link with a good secret, "isn't set up yet" without the URL, without the secret or with a weak one;
- `tests/test_security_hotfix.py` drops the old-web credential, authz and secret-rendering tests; the conftest drops the old-web env;
- the version pins are updated.

`CGCTL_VERSION` `1.9` -> `1.10`, `tg.VERSION` `1.12.0` -> `1.13.0`.

## CLI v1.24.0, cgctl 1.9 - presets, readable config, lanes that stay stopped, a lane that never sits idle on a locked database (2026-12-07)

Mirrors WolfBet v2.65.1 to v2.69.0 and wolfctl 3.29. Needs casino-shared 0.16.0; with an older one the bot stops at start with `casino-shared 0.16.0 or newer is needed: run cgctl update`.

**Database.**
- A new session waits for the database when another lane holds it locked (0.5 s up to 5 s, about 2 min in all) and shows `Waiting for the database (another lane is writing)...`. Locked too long, or another database error, still raises.
- An error the betting loop does not handle stops the lane with `STOPPED: internal error: <reason>` in status and `last_error`, and logs the traceback. A crash in any other thread is logged too.
- Only lane 1 runs the hourly bet purge, in batches of 5,000 rows with no `VACUUM` (casino-shared `purge_live_bets`). The startup purge no longer VACUUMs.
- Every connection sets `journal_size_limit` (64 MB), so the WAL file is cut back after each checkpoint that resets it.

**Lanes keep their own stop and pause.**
- `cgctl stop K` (lanes 2+) marks the lane stopped in the registry and disables its unit. A later `cgctl start`, `restart`, update or reboot leaves it down. `cgctl start K` and `restart K` clear the mark and enable the unit.
- `cgctl start 1` and `restart 1` touch lane 1 only.
- A remote pause (`SIGUSR1`) writes `~/.cryptogames_autobot.paused` (lane K: `.laneK.paused`, mode 0600) and resume (`SIGUSR2`) removes it. A daemon reads it once at start, so a restart no longer resumes betting. It is never read or written per bet. `cgctl resume K` on a lane that is not running clears its pause and says so. `cgctl lane remove K` deletes it.
- `cgctl reset` stops every running lane before it archives the database, not only when lane 1 runs.
- New `--lane-ids autostart` and `--lane-stopped K on|off`, used by cgctl.

**Readable config.** `--config-schema` gives each key a plain `title` and a section `group` (Strategy, Game, Bet size, Stops, Restarts, Pacing, Milestones, Account and connection, System), in the order the dashboard's Config page shows them, from one `_CONFIG_LAYOUT` table. Help for the `N:X` fields, `db_write_mode`, `rule` and `strategy_key` says what they do and how to turn them off. No `choice_labels`: config-set takes no strategy or game key here.

**Presets.**
- The config gets a `presets` block: `{name: {key: value}}` (names a-z, 0-9, `_`, `-`, up to 32; at most 50). A preset holds lane settings only; a plain proxy URL is never kept.
- A lane, lane 1 included, may run from a preset: Base, then the preset, then its own overrides, then the bet split. A lane whose preset is gone runs from Base.
- `--config-set`: `preset.NAME.KEY=VALUE`, `preset.NAME.KEY=default`, `preset.NAME=delete` (refused while a lane uses it) and `laneK.preset=NAME|default`. Lanes on an edited preset reload; restart keys wait for each lane's restart.
- `--config-show --json` adds `presets` and `lane_presets`; `--config-set --dry-run --json` adds `presets` rows and lists every lane a preset change moves; `--config-schema` lists `lanes.presets.name_pattern`.
- Base is loaded on its own by `--config-show`, `--config-set` and the wizard, so a lane 1 preset is never written into Base. `--config-show` therefore shows the saved base bet, not lane 1's share under the bet split.
- The wizard's presets use the same block. On first use the old presets file is imported once (lane settings only, a name already in the config wins) and renamed `.imported`.

**Not ported, and why.** Seed rotation (v2.66.0): CryptoGames places one bet per request with no server-held auto-bet and no nonce cap. The Martingale growth check (v2.69.0): this bot raises the bet on the exact amount and rounds only when sending, so a 1-unit base at 1.26 still grows (1, 1, 2, 2, 3, ... units). Limbo payout scale (v2.70.0): no Limbo here.

**Tests**: `tests/test_db_lock_recovery.py`, `tests/test_lane_isolation.py`, `tests/test_config_layout.py`, `tests/test_presets.py`; ctl lane tests for stop, start, bot start, lane remove, resume and reset. The config contract copies (with their SHA-256) gain `title`, `group` and the preset fields; the `config_show` snapshot has the new help. Version pins updated.

`VERSION` `1.23.0` -> `1.24.0`; cgctl `1.8` -> `1.9`.

## CLI v1.23.0, cgctl 1.8 - a refused key stays down (2026-12-02)

- When CryptoGames does not know the API key at start (HTTP 404 `API key not found`), cryptogames says `Login refused: CryptoGames does not know this API key. Rotate it (cgctl key rotate default) and start again.` and exits 78. The units list 78 in `RestartPreventExitStatus`, so the lane stays down instead of restarting every 10 s; start it again after rotating the key. Any other failure (an unknown coin, a server error, the network) still exits 1 and is retried.
- `install.sh` writes the line into `cryptogames.service` and the lane template, `cgctl` writes it into the lane template, and `cgctl update` adds it once to units installed before.
- `cgctl benchmark --yes` no longer passes `--yes` to the bot, which refused it; the benchmark places no bets, so there is nothing to confirm.

## CLI v1.22.0 - vault keys as JSON (2026-12-02)

The dashboard's Keys page reads and writes cryptogames' vault through the same documents as WolfBet's. Without `--json` the key commands print exactly what they printed before (snapshots taken before the change still match).

- `--key-list --json` prints `{"v":1,"keys":[...]}`: each row has `id`, `label`, `kind`, `last4`, `owner_user_id`, `created_at`, `rotated_at` and `used_by_lanes`. No secret is ever printed or logged.
- `--key-put ID --json` and `--key-rotate ID --json` (secret on stdin) print `{"v":1,"key":{...},"note":...}`; `--key-delete ID --json` prints `{"v":1,"deleted":"ID"}`.
- `--key-owner USER` with `--key-put` records the dashboard user who owns the key; anywhere else it exits 2. A rotate now keeps the owner (it was dropped before).
- Errors come as `{"v":1,"error":{"code","message"}}`: `invalid_argument`, `key_exists`, `key_unknown`, `key_in_use` and `invalid_secret` exit 2; `vault_unavailable` exits 1.

### Tests
- `tests/test_cli_json_keys.py`: Rich snapshots of each key command, each document, the owner kept on rotate, every error code and exit, no secret in the output or the log, the CLI flags.

## CLI v1.21.0 - reads and config as JSON (2026-11-28)

The dashboard reads cryptogames through the same versioned documents as WolfBet. Without `--json` every output is unchanged: snapshots of each command, taken before the change, still match byte for byte.

- `--json` now works with `--status`, `--config-show`, `--analytics`, `--last-bets N`, `--session-bets ID`, `--config-schema` and `--config-set --dry-run`, as well as `--stats` and `--lanes-status`. Each prints one `{"v":1,...}` line on stdout; Rich output goes to stderr. Schemas `cryptogames-cli-{status,config-show,analytics,last-bets,session-bets,config-schema,config-dry-run}-v1` in the dashboard contracts, copied from WolfBet's; the bet rows are WolfBet's (no `bet_value`, which CryptoGames never sets).
- `--config-show --json` masks the API key (set or not, and its ends) and drops the user and password from the proxy and events URL. `--status --json` gives `state: null` for a lane that never ran.
- Errors come as `{"v":1,"error":{"code","message"}}`: `state_unreadable` and `no_config` exit 1; `no_database`, `session_not_found` and `invalid_window` exit 0. A read with no database creates none.
- `--config-schema` prints every key `--config-set` accepts: type, choices, clamp bounds, whether off is allowed, aliases, default, whether it reloads live, whether a lane can override it, and the lanes limits. The clamps in config-set read their bounds from the same table.
- `--config-set ... --dry-run` validates like the real set and writes and signals nothing; with `--json` it prints the diff (base keys, lane overrides, live or restart, warnings). `--dry-run` works with `--config-set` only.
- `--config-set` validates every pair before it writes anything. Before, lane pairs were saved even when a later base pair was refused; now a refused pair leaves the file and the running lanes untouched. Messages and exit codes are unchanged.
- `--analytics` on a host with no database now says "No database found: run a session first." instead of creating an empty one.

### Tests
- `tests/test_cli_json_documents.py`: Rich snapshots of each read, each document valid against its schema with no secret in it, the seeded values, every error code and exit, fixture copies equal to the dashboard contracts.
- `tests/test_config_schema_dry_run.py`: snapshots of the real config-set (success and each refusal), schema keys and flags against the config-set tables, choices, clamps and minimums, dry run writes nothing, the same error on the dry run and the real set, a refused pair after lane pairs writes nothing, the CLI by subprocess.

## CLI v1.20.0 - dashboard events (2026-11-28)

cryptogames can stream what it does to the dashboard's Redis, using the shared event publisher (`casino-shared[events]`). Off by default; with it off, `redis` is never imported and no thread starts.

- `--config-set events_enabled=on events_url=redis://host:6379/0` (or env `CRYPTOGAMES_EVENTS_URL`, which only fills a config without a URL) turns it on. `redis://`, `rediss://` and `unix://` are accepted; anything else exits 2 without echoing the URL and leaves the config file as it was. Both keys apply to all lanes and reload live on SIGHUP (the publisher restarts).
- Streams `cryptogames:bets`, `cryptogames:state` and `cryptogames:lifecycle`, schema `cryptogames-events-v1` in the dashboard contracts. A bet event carries the stored bet row (`session_id`, `amount`, `multiplier`, `rule`, `result_value`, `state`, `profit`, `balance_after`; not `bet_value`, which CryptoGames never sets) plus `session_profit`, `total_bets`, `current_streak` and `api_ms`.
- The state event is the state file, sent every 2 s; the state file gains an `events` block (enabled, running, sent, dropped, overflow, connected, last error). Lifecycle events: `start`, `session_open`, `pause`, `resume`, `reload` (proxy and events URL masked), `cycle`, `session_close`, `error`, `stop`.
- The bet path only reserves a queue slot and appends; Redis down, slow or missing never slows a bet or changes a DB row, and lost events show as seq gaps and in `dropped`.
- `--status` shows an Events row; `--events-check` pings the Redis once with a 1 s timeout and prints the URL without credentials.

### Tests
- `tests/test_dashboard_events.py`: bet event against the stored row, Redis failing, async writer, state and lifecycle events, config keys, status row, events check, contract fixtures (schema and byte copies of the dashboard's).
- `tests/test_dashboard_bench_guard.py` (always run): 100k emits under 100 ms with a stuck sender, no garbage left by queued bets, events off never imports `redis`.
- `tests/bench_bet_path.py` (`-m bench` only): bet-path cost with the publisher off, on with a fast, refusing or 1 s Redis.

## TG v1.12.0 - CLI lanes from Telegram (2026-11-26)

- `/lanes` lists every CLI lane with its state, key (label and last 4), session and profit, with one-lane buttons: pause, resume, restart now or at session end, stop, start, remove now or at session end, plus **Key** and **Proxy** on lanes 2+. `/laneadd NAME [from K]` and `/lanerename K NAME` ask first; `/sessions [lane]` pages recent sessions and opens one.
- Owner only (`TG_OWNER_ID`); every change runs this bot's own ctl (argv, no shell, with a timeout) and answers with the ctl's own line. The picker shows saved entries by label and last 4 and never a secret. No dashboard link yet: this bot has no dashboard deployment.
- The commands come from casino-shared 0.13.0 (`shared.tg.lanes`), shared with WolfBet; with an older casino-shared the TG bot stops at start and says to run the ctl's `update`.

## CLI v1.19.0 / cgctl v1.7 - lanes and sessions as JSON (2026-11-26)

- `cgctl lanes --json` (`--lanes-status --json`) prints one document, `{"v":1,"lanes":[{"lane","alive","paused","state"}]}`: each registry lane's state file (`null` for a lane that never ran), the shape WolfBet prints. Telegram's lane commands read it.
- `cgctl stats --json [--lane K] [--since/--until] [--before ID]` prints `{"v":1,"sessions":[...]}`, newest first (20, or 50 for a date window), each with id, lane, times, bets, wins, losses, wagered, profit, currency, balances, strategy, multiplier and base bet. `--before ID` keeps only sessions older than #ID, so a caller can page back.
- Errors come as `{"v":1,"error":{"code","message"}}`: `no_database` (no database file is created) and `invalid_window`.
- `--json` works with `--stats` and `--lanes-status` only, and `--before` with `--stats --json` only; anything else exits 2. Without `--json` every output is unchanged.

## CLI v1.18.0 - every session records its key (2026-11-26)

- Each session row records the vault key its lane bet with (`sessions.key_ref`): the lane's own `key_ref`, else `default`. It is written once at session start, never per bet. Rows from before read NULL and count as the main key.
- Schema: `sessions.key_ref TEXT`, added by an idempotent `ALTER` at start; a second start changes nothing.
- The lane state file carries `key_ref` (the vault id, never the secret), so Telegram can name each lane's key.

## CLI v1.17.0 / cgctl v1.6 - every lane visible and started with the bot, rolling restart (2026-11-26)

- `cgctl lanes` lists a registry lane that never ran (no state file yet) as `NOT RUNNING`, so a lane that should bet but doesn't is still seen; a broken state file still reads `unreadable`.
- `cgctl start 1` and `restart 1` also start the enabled lanes that are not running; running lanes are left alone, and `stop 1` touches no other lane.
- `cgctl restart --rolling` asks every running lane to restart on its saved config at its own session end; a stopped lane is named with `start it with: cgctl start K`, and with the bot down it says to start it (exit 1). No unit restarts now.
- `cgctl update` output is unchanged.

## cgctl v1.5 - removed lanes leave nothing behind (2026-11-26)

- `cgctl lane remove K` deletes lane K's state, pid, run and session-end files once its unit stops. Its history stays in the database, and a remove the bot refuses keeps them.
- `lane remove K --after-session` on a stopped lane removes it now (`Lane K is not running, so it is removed now.`): a stopped lane never reaches its session end.
- `restart K --at-boundary` on a stopped lane answers `Lane K is stopped; start it with: cgctl start K` (exit 1). `--cancel-boundary` still works on it.
- `cgctl reset` moves the database's `-wal` and `-shm` with it to the archive name, so the new database never reads the old log, and drops every session-end request.

## CLI v1.16.0 / cgctl v1.4 - restart class, session-end restart, rolling update (2026-11-26)

Ports stake 1.19.0's restart class, session-end restart and rolling update (the same code as goated 1.17.0 and shuffle 1.16.0). casino-shared already holds the drain helpers, so no shared change.

### What a change costs
- Every setting has one class in `_SETTINGS`: live (a running lane re-reads it on SIGHUP), lane (the lane picks it up when it restarts: currency, game, rule, multiplier, strategy, strategy_key, win_mult, loss_mult, delay_martin_threshold, profit_increment_scope, key_ref, proxy_ref) or service (`api_key`: shared, every lane restarts). The live-reload and per-lane lists are derived from it and unchanged; no setting changes how it applies.
- `cgctl config-set` names what needs a restart: `Restart every lane to apply: multiplier (cgctl restart).`, `Restart lane 2 to apply: loss_mult (cgctl restart 2).`; live changes print no restart line.
- A running lane records the saved changes it still waits on; `cgctl lanes` shows `Lane 2 waits for a restart: multiplier 2.0 -> 3.0 (cgctl restart 2)` until it restarts. The API key is never listed.

### Session-end restart and removal
- `cgctl restart K --at-boundary` re-executes lane K in place when its session ends (`--cancel-boundary` forgets it); `cgctl lane remove K --after-session` removes it then. With recurring off the restart is dropped and the lane stops as usual. The request (`~/.cryptogames_autobot.drain`, `.laneK` for lanes 2+, 0600; `CRYPTOGAMES_DRAIN_PATH`) is read once per session close, never per bet.
- New bot flag: `--lane-drain K restart|remove|cancel`.

### Rolling update
- `cgctl update` asks each running lane to restart on the new code at its own session end; the lanes table's Code column goes `old` -> `waiting for session end` -> `new`. `cgctl update --critical` restarts every lane now, as before.

### Not ported
- A saved `events_url` beating the env (no events feed), the per-session `config_snapshot` (no column, no consumer) and the rollout in a JSON config view (no JSON config view).

### Tests
- `tests/test_lane_restarts.py` (the table and derived lists pinned, notes per class, pending changes recorded with the key hidden, waiting line and Code column, drain request / cancel / refusals, `_session_boundary` restart, removal, dropped final restart and another lane's request, the loop restarting at the session end and stopping as before with recurring off).
- `tests/test_cgctl_lanes.py` (boundary verbs, rolling and critical update, a stopped bot asks no lane, bad arguments exit 2); e5, e7 and portability pins updated.

## CLI v1.15.0 / TG v1.11.0 / cgctl v1.3 - API key vault, per-lane account (2026-11-26)

Ports shuffle 1.15.0's key vault and per-lane account (the same code as goated 1.16.0). Needs casino-shared 0.11.0; with an older one the CLI prints `casino-shared 0.11.0 or newer is needed: run cgctl update` and exits 1.

### Key vault
- The API key lives in the host vault (`~/.casino-vault/cryptogames/`, 0600, encrypted) as `default`. On lane 1's start a key in the config file is moved there once it reads back equal; `api_key` leaves the config and one copy stays at `~/.cryptogames_autobot.json.pre-vault` (0600).
- `CRYPTOGAMES_API_KEY` from the environment is moved into the vault the same way. Once the vault holds the key it wins, and each lane 1 start says `CRYPTOGAMES_API_KEY is still set: the vault holds the key now, remove it from ~/cryptogames-bot/.env`. An env key is never written to the config file, even when the vault can't be used.
- `cgctl key list | add ID [--label L] [--kind key|proxy|telegram] | rotate ID | delete ID`: the secret is read through a hidden prompt and reaches the bot on stdin only, never in argv or a log. `list` shows id, kind, label, last 4 and the lanes using each entry; a key in use can't be deleted; the Telegram token is only `telegram`.
- `--config-set` refuses `api_key` with or without a `laneK.` prefix.

### Per-lane account
- A lane may bet from its own key (`laneK.key_ref=ID`), currency (`laneK.currency=`) and proxy (`laneK.proxy=` or a vault proxy with `laneK.proxy_ref=ID`). A proxy with a password is refused as a plain value: it goes in the vault.
- A key or vault proxy that isn't in the vault is refused (`Invalid lane3 override: no key named nobody in the vault`), nothing is saved; a lane whose key is gone exits at start instead of betting from another account. A lane on its own key never falls back to the env key.
- A config-set that changes a running lane's key, currency or vault proxy restarts only that lane: `Lane 3 restarted: its key, currency or proxy changed.`
- Splits (budget share, risky-config check, `basebet_pct`) count only the enabled lanes on the same key and currency.

### Telegram
- The Telegram bot reads its token from the vault (`cgctl key add telegram --kind telegram`), then `CRYPTOGAMES_TG_TOKEN`.

### Tests
- `tests/test_lane_accounts.py` (migration and backup, broken vault, lanes 2+ never write the vault, own key / currency / proxy, account split, missing key or proxy, vault proxy never written, refusals without echo, restart of the changed lane only, key verbs, Telegram token, env key moved and never written, vault beats env, own key ignores env, a lane key masked in logs).
- `tests/test_cgctl_lanes.py` (`key add` and `rotate` send the secret on stdin only, bad `key` arguments exit 2).
- `tests/conftest.py` points the vault at each test's tmp dir; e5, e5_lanes, e7, e9, portability and registry tests updated.

## CLI v1.14.0 / cgctl v1.2 - named lanes, one lane at a time, pause / resume / reload (2026-11-25)

Ports WolfBet's lane registry and one-lane verbs (WolfBet v2.48.0 to v2.49.0, wolfctl 3.22 to 3.24), the same code as goated 1.15.0, shuffle 1.14.0 and stake 1.17.0, plus wolfctl's `pause`, `resume` and `reload`. Needs casino-shared 0.10.0; with an older one the CLI prints `casino-shared 0.10.0 or newer is needed: run cgctl update` and exits 1. Every lane still shares one account.

### Lanes
- Lanes have an id and a name: `lanes: {split, max, next_id, items: {"<id>": {name, enabled, overrides}}}`. A config with `lanes.count` reads as lanes 1..count, as before; the first lane write keeps one copy at `~/.cryptogames_autobot.json.pre-registry` (0600).
- `cgctl lane add NAME [--from K]` adds one lane (copying lane K's overrides) and starts only it. Ids are never reused.
- `cgctl lane remove K` stops and disables only that lane: `Lane K stopped. Other lanes keep betting.` Lane 1 holds the base config and can't be removed.
- `cgctl lane rename K NAME` (or `--config-set laneK.name=NAME`): the running lane reloads and logs `[L3 friend-A]`, with the API key still masked. The lanes table gains a Name column once a lane has its own name.
- `cgctl start|stop|restart K` acts on one lane alone; plain `start|stop|restart` still act on every lane.
- `cgctl lanes N` starts or stops only the difference and never restarts `cryptogames`. With the `bet`/`both` split the running lanes reload their base bet share; `budget`/`both` print `Budget shares update when each lane restarts: cgctl restart K.`
- The owner limit `lanes.max` (default 10, up to 99): `cgctl lanes --max N` or `--config-set lanes_max=N`. Lane ids go up to 99, for `--lane` and the `--stats --lane` filter too.
- New bot flags: `--lane-ids [enabled|all]`, `--lane-add NAME [--lane-from K]`, `--lane-remove K`.

### Pause, resume, reload
- `cgctl pause|resume|reload [K|all]` sends USR1, USR2 or HUP to lane K, or to every lane with a pid file (the default). The daemon already handled these signals; there was no command to send them.
- Only a pid whose `/proc/PID/cmdline` runs `cryptogames.py` is signalled: a stale pid or another process is skipped with a reason, `No running lane matched.` exits 1, and a bad K exits 2 with the usage line.

### Tests
- `tests/test_lane_registry.py` (old shape read, `lanes=N` round trip, one-time backup, rename reloads one lane, add/remove, refusals write nothing, limit, ids above 10, `--lane-ids`, Name column, run reset, reload takes the count, an older casino-shared, the masked key on a named lane).
- `tests/test_cgctl_lanes.py` (add starts only the new unit, remove disables only its lane, rename, one-lane stop/start/restart, unknown lanes reach no unit, bad arguments exit 2, `--max`).
- `tests/test_cgctl_signals.py` (each verb reaches only the named lane, the default and `all` reach every running lane, stale, foreign and garbage pids are skipped, bad K exits 2).
- `tests/test_wolfbet_sync_e5_lanes.py`, `tests/test_wolfbet_sync_e7.py` and `tests/test_portability_v1.py` updated for the registry shape, ids up to 99 and the one-lane delta.

## cgctl v1.1 + installer v1.1 - wolfctl 3.12 operations (2026-11-23)

Mirrors wolfctl 3.12 and WolfBet's installer at CLI v2.37.2, as goatedctl 1.1 does. cgctl's `tg` commands (token in `~/cryptogames-bot/.env`, `cgctl tg env`) and `web` are unchanged. `cryptogames.py` is unchanged; every new command calls a flag it already has.

### Lanes
- `cgctl lanes [N] [--split none|budget|bet|both]` shows or sets the lane count. Lanes 2..N run as `cryptogames-lane@K` and are enabled for boot; lanes above N are stopped and disabled. With the bot stopped, the kept lanes are only boot-enabled, so nothing starts while lane 1 is down.
- `start`, `stop`, `restart`, `start-all`, `stop-all` and `update` act on every lane; `status` adds the per-lane table when there is more than one; `monitor K` attaches to lane K.
- The `cryptogames-lane@.service` template is written by the installer, and by `cgctl` when it is missing. Like the CLI unit it loads `EnvironmentFile=-~/cryptogames-bot/.env`, so every lane gets the API key.

### Statistics
- `cgctl reset [--yes]` moves `~/.cryptogames_autobot.db` to `~/.cryptogames_autobot-<timestamp>.db` (never deletes it), removes the live-state files and the run files (`~/.cryptogames_run*.json`) so the next start begins at session 1, and leaves the config alone. A running bot and its lanes are stopped, not restarted.
- `cgctl archives` lists the archived DBs with session counts, date spans and sizes.
- `cgctl run-reset [--yes]` starts a new run total for the run-wide profit increment and restarts the lanes that were running.

### Health and upkeep
- `cgctl doctor [--fix] [--yes]` checks the unit file, whether the CLI unit is enabled for boot (`[WARN]` with `systemctl --user enable cryptogames`), the venv, the `casino-shared` import, config mode 0600, DB fragmentation and `integrity_check`, the journal, disk space, daemon priority and cgctl drift. On virtualized hosts the CPU governor advice is `[SKIP]`. `--fix` applies only safe fixes (enable the unit, chmod 600 the config, bet-row cleanup, VACUUM, journal vacuum); privileged ones are printed, never run.
- `cgctl update` installs the requirements once (an unguarded second `pip install` after the self-update is gone), pulls with `--autostash` and lists what it stashed, keeps the pinned requirements install (stops before any restart if it fails), installs the ctl with `install -m 0755`, warns `cgctl was stale: X -> Y` when the repo copy is newer, migrates `Restart=always` to `on-failure` and adds `Nice=-5` + IO priority to the CLI unit, and restarts the web admin, the Telegram bot and the CLI with its lanes only when they were running.
- `cgctl refresh` reinstalls cgctl from the repo copy in the current folder and prints the version change (no pull, no pip, no restart). `CGCTL_VERSION=1.1` is the value it and `update` compare.
- New pass-throughs: `version`, `config-show`, `config-set`, `cleanup [DAYS]`, `benchmark [N] [--lanes M] [--yes]`, `diagnose`, `last-bets [N]`, `preset NAME`.

### Installer
- The dead `../shared` copy is gone (casino-shared comes from the pinned requirements).
- The CLI unit runs at `Nice=-5` with best-effort IO priority; the lane template is written next to it.
- `systemctl --user enable cryptogames` after `daemon-reload`, for boot only (no `--now`): a reboot brings the bot back, and a bot stopped by hand stays stopped.
- cgctl is installed with `install -m 0755`. Banner text uses plain ASCII dashes.

N/A: `pipeline` (cryptogames has no `pipeline_depth`).

**Tests**: `tests/test_wolfbet_sync_e7.py` (58, the ctl run under bash against a temp HOME with stubbed systemctl and python). **459 total passing.**

## CLI v1.13.0 - exit reason, session export and offline backtest (2026-11-23)

Mirrors WolfBet CLI v2.20.0 (export), v2.21.0 (backtest) and v2.37.1 (exit reason), as goated CLI v1.13.0 does. Dice only.

### Why the bot stopped
- The exit summary has a `Stop reason` row: the final status, or `-` when there is none.
- The daemon logs `DAEMON EXIT  session=N  bets=B  profit=+P  reason=...` after the session is saved and before the last state write, so the saved `status` and the log agree and a stop is never a silent clean exit.

### Export
- `--export PATH [--export-session-id ID]` writes one session (default: the latest). A `.json` path gives `{"session": ..., "bets": [...]}`; anything else gives CSV with the session as `# key: value` lines over the bets table. Files are mode 0600.
- `E` in the TUI exports the current session (default `~/cryptogames-session-<id>.csv`).
- `cgctl export PATH [SID]`.

### Backtest
- `--backtest --simulate N --seed S` rolls virtual dice from the bot's own math: win chance `99 / multiplier` percent, roll 0-100, `under` (UnderOver true) wins below the chance and `over` above 100 minus it, a win pays bet x (multiplier - 1). Results have the API reply's shape (`Roll`, `Profit`, `Balance`), and the same seed gives the same result.
- `--backtest --replay-session ID` replays a stored session's rolls and win / loss sequence with the current strategy's bet sizes and payout.
- Config comes from `--preset NAME`, else the saved config, else the bot defaults (Martingale, 2x, under). The run is in memory on a 1.0 sandbox balance: no API call, no coin-settings lookup, no DB write, no run file.
- The live loop's stats update and next-bet code moved into `_record_bet_outcome` and `_next_bet_after`; the live loop and the backtest both call them, with the same CryptoRider switch, rules and milestone hooks after each bet. Stop conditions use the same `should_stop`.
- `cgctl backtest [args]`.

N/A or not ported: the coin's live `HouseEdge` in the backtest (it needs the network; the wizard's 99 / multiplier formula is used); WolfBet's Rich-panel session summary (the existing summary table carries the stop reason instead); recurring restarts inside a backtest (a stop ends it); WolfBet's later `--json` export report and multi-session backtest.

**Tests**: `tests/test_wolfbet_sync_e6.py` (25). **401 total passing.**

`VERSION` `1.12.2` -> `1.13.0`.

## CLI v1.12.2 - the base bet you set is the base bet it bets (2026-11-23)

Mirrors WolfBet CLI v2.37.2. A base saved while the bot ran never reached it, a restart re-inflated a new base by every bump earned on the old one, and `--config-show` could not show what the daemon was betting.

### A saved base reaches the running daemon
- `base_bet` is live over SIGHUP, so `--config-set basebet=...` and the wizard's save apply at once and no longer list it under "need a full restart".
- A base change drops the run's bumps, records the new base and re-anchors the next milestone one step above the run's current profit, so the next bump needs fresh profit. The current bet resets to the new base.
- A change is judged against this lane's configured base, not the live bumped one, so an unrelated reload (`--config-set maxloss=5`) keeps the bumps. WolfBet compares against the live base, which drops the bumps on any reload after a bump; that differs here on purpose.
- A per-lane `base_bet` override counts as that lane's configured base, so a reload on an override lane is not read as a base change.

### Bumps belong to the base they were earned on
- The run file stores `base`. On start, bumps earned on another base are dropped with a `RUN base changed` warning and the milestone re-anchors above run profit; on the same base they apply as before.
- A run file written before this version keeps its bumps once and adopts the current base.

### The screen shows the live value
- `--config-show` marks the `base_bet` row `0.00005805  (live 0.00006534, +729 bumps)` when a running daemon bets a different base.
- `cgctl start` on an active unit says `CLI bot was already running - nothing restarted.` with the `cgctl restart` hint.

N/A: WolfBet's auto-bet restart after a base change (no server-side auto-bet here). Known interaction, unchanged: with `basebet_pct > 0` the base is recomputed from the balance, so a hand-set base is transient there. No schema change; the Telegram bot is unchanged (it already keys bumps to their base).

`VERSION` `1.12.1` -> `1.12.2`.

## Security hotfixes: web, Telegram and limits (2026-11-15)

### Web admin
- `CRYPTOGAMES_WEB_SECRET_KEY` and `CRYPTOGAMES_WEB_ADMIN_PASS` must be non-default (32+ bytes, 12+ chars); the app exits before binding.
- The installer generates the secret, prompts for or generates the password, writes `.env` with `printf` at 0600, refuses a weak existing `.env`, and always binds uvicorn to `127.0.0.1`.
- Login lockout and single-use Telegram links are wired through the shared auth router.
- Every `/api/users/{user_id}/...` route uses `require_user_access`.
- `web/bot_db.py` exports the bound `_connect_ro(user_id)`, so the live session socket resolves.
- The admin user page renders this service's secret keys as `hidden`.

### Telegram
- `/update` answers only to `TG_OWNER_ID`, with no fallback id and a startup warning when it is missing; the launcher is an argv list for `systemd-run` with validated paths and a 0600 log under the data dir.
- `/set` and `/tweak` reject `nan` and `inf` for every numeric parameter, and the CLI config-set path uses the same check.

### Updates
- `cgctl update` installs the pinned requirements and stops when the install fails.

### Log redaction
- The Telegram log handler uses `RedactingFormatter`, every engine registers its key, and technical error text is redacted before it reaches journald. `install.sh` now writes `.env` 0600.

**Version**: see the module constants; `casino-shared` pinned to the dashboard branch.

## CLI v1.12.0 — Run-wide profit increment (2026-11-15)

Mirrors WolfBet CLI v2.37.0 (`profit_increment_scope` / `piscope`, `0b7e71a`). Until now the increment only measured the current session and the milestone reset at every recurring or streak-reset cycle, so a large `profit_threshold` was never reached with many short cycles.

- **Scope** — `profit_increment_scope` (`piscope`, `pscope`) is `session` (default, unchanged) or `run`: profit = the sum of this lane's sessions since the run started (from the stats DB) + the current session, and the milestone is kept across cycles and restarts. Set with the wizard (asked after the increment prompts), `--config-set piscope=run` (validated, exit 2 on a bad value, applies on next start) and `--config-show`.
- **Run file** — per lane `~/.cryptogames_run.json` / `.laneK.json` (`CRYPTOGAMES_RUN_PATH`): `{first_session, started_at, bumps}`. On start `base_bet = configured base + bumps × profit_increment`, next milestone `(bumps + 1) × threshold`; the bump stacks on the lane's split base. A run file past the DB's last session (stats reset) starts a new run. Written on a bump only, never per bet.
- **Off values** — `pi` / `pt` = `none` / `off` / `0` / `0.0` (or ≤ 0) mean fully off: no bumps, no run; the run file is removed at start and on SIGHUP reload. Re-enabling starts a fresh run.
- **Display** — `--status` shows `Run Profit` (since #N, bumps, next milestone) in run scope; the monitor and dashboard progress row show `RunMs` measured on the run total.
- **`--run-reset [--lane K]`** — deletes the run file(s); the next start begins a new run total. ctl `run-reset` / `reset` is Epic 7.
- N/A: the auto-UUID restart on a bump (crypto.games has no server auto-bet; the bumped base applies to the next bet).
- Tests: `tests/test_wolfbet_sync_e10.py` (37). `test_portability_v1.py` pins 1.12.0.

`VERSION` `1.11.0` → `1.12.0`.

## TG v1.10.0 — Run-wide profit increment (2026-11-15)

Mirrors WolfBet TG v1.21.0 (`58d6e4d`), the Telegram counterpart of CLI v2.37.0.

- **Scope** — `/set piscope session|run` (validated), `/tweak piscope` (saved, applies on next start), `/config` and `/status` show it. `pi` / `pt` now treat `0` / `0.0` / `none` as off.
- **One run per user, across slots** — `<user dir>/run.json` is the single source of the run: `bumps`, the first session and the total. A second slot joins the run instead of starting one, and picks up a sibling's bumps and profit on the periodic save (never on the bet path).
- **`_run_base_origin`** — bumps are `origin + bumps × increment`, where the origin is the configured base. It rides the engine snapshot and the recurring config, so a resumed or restarted session never applies the bumps twice. With `basebet_pct` the base keeps coming from the balance and the bumps are not added.
- **`/runreset`** — refuses while a session runs or a recurring restart is pending (a live engine holds the raised base bet); otherwise it removes the run file so the next `/bet` starts a new run.
- N/A: the auto-UUID restart on a bump.
- Tests: `tests/test_wolfbet_sync_e10.py`, TG half.

`VERSION` `1.9.0` → `1.10.0`.

## CLI v1.11.0 — Lane split minimum bet (2026-11-15)

Completes WolfBet CLI v2.36.0 (`lane_split`, `6174b96`) with the cryptogames adapt from backlog Epic 9. The rest of v2.36.0 shipped in 1.10.0. TG unchanged.

- **Minimum bet** — crypto.games has no fixed minimum; it is per coin. At bot start the CLI now reads `MinimumBet` once from `GET /v1/settings/{coin}`. In `bet` / `both`, a split `base_bet` or `basebet_pct` bet below that minimum stays full, with a warning in the log. Before, the divided bet was sent and the API could refuse it. Same on SIGHUP reload; an untouched full bet is still saved as is. A lane's own `base_bet` override is never divided. If the settings call fails, the minimum stays 0 (logged) and only the round-to-0 rule applies. Uses `lane_config(..., min_bet)` and `split_base_bet` from casino-shared 0.3.0.
- **No default change** — cryptogames 1.10.0 already shipped `lane_split=none` as the default, so lanes never had the always-on v2.35.0 budget guard here. The budget stop applies only with `lane_split=budget` or `both`, as before.
- N/A: nothing new.
- Tests: `tests/test_wolfbet_sync_e9.py` (14). `test_portability_v1.py` pins 1.11.0.

`VERSION` `1.10.0` → `1.11.0`.

## CLI v1.10.0 — Parallel lanes (2026-11-14)

Mirrors WolfBet CLI v2.35.0 (parallel lanes) and v2.36.0 (`lane_split`; where the two differ the v2.36.0 code wins). All lane logic comes from `shared.core.lanes`; cryptogames keeps only the state glue. TG unchanged.

- **Lane identity** — `--lane K` (1–10, default 1) runs before every command. Lane K > 1 uses `…_live.laneK.json` / `….laneK.pid` and prefixes log lines `[LK]` (the API key is still masked); `--status`, `--monitor`, `--stop` and `--diagnose` with `--lane K` act on that lane. A bad value exits 2. Lane 1 keeps today's paths, unit and config writes.
- **`--lanes-status`** (new) — one row per lane state file (state, session, uptime, run time, profit, equity, bps) plus totals. No Pace column: crypto.games has no rate-limit quota headers, so there is no soft pacing.
- **DB** — each session row records its `lane`.
- **Money split (`lanes.split`)** — `none` (default: every lane bets the full base bet, no budget guard), `budget` (each lane may risk balance ÷ lanes, fixed at its start from `GET /v1/balance`), `bet` (base bet and `basebet_pct` ÷ lanes), `both`. With a budget, a lane stops for good with `Lane budget exceeded …` when its next bet is larger than its equity (share + its own result across cycles); this stop never triggers a recurring or streak-reset restart. The streak-reset chain-depth warning uses the share only in `budget` / `both`. The state file writes `lane`, `lanes_count`, `lane_split`, `lane_share`, `lane_equity`.
- **Per-lane overrides** — `lanes.overrides[K]` load over the base config, and SIGHUP reload merges them. `--config-set lanes=N`, `lane_split=MODE`, `laneK.key=value` and `laneK.key=default` (removes the override); values go through the normal `_apply_mutation` checks. Can't differ per lane: `api_key`, `currency` (coin), `proxy`, `purge_days`, `db_write_mode` (aliases such as `purgedays` / `dbmode` resolve first). `save_config` keeps the `lanes` block, writes the full bet for an untouched split bet, and a lane ≥ 2 never writes the base config. A base `--config-set` SIGHUPs every running lane; `--config-show` prints the lane count, split mode and overrides.
- **Start stagger** — lane K waits (K − 1) × 2 s before its first bet.
- **`--benchmark N --lanes M`** — the read-only `GET /v1/balance/{coin}/{key}` probe at 1..M concurrent clients (each its own `requests.Session` with the live proxy; key masked): req/s, scaling, p50, ok, 429s, then the recommended lane count.
- **ClientSeed (L7)** — crypto.games takes `ClientSeed` in every `placebet` body, and the server seed is server-managed (the reply carries `NextServerSeedHash`; the client never sets it). The seed is per request, not an account-wide pair, so **each lane rotates its own ClientSeed** after each bet, as one bot does. No code change.
- Deviation: monitor `S` / systemd stop uses the lane's unit (`cryptogames-lane@K` for K > 1) so systemd does not respawn a stopped lane. `--preset` runs ignore lane overrides (as WolfBet).
- N/A: soft pacing and the `/auto/start` lock (no quota headers, no server auto-bet).
- Tests: `tests/test_wolfbet_sync_e5_lanes.py` (57); `test_portability_v1.py` pins 1.10.0.

`VERSION` `1.9.0` → `1.10.0`.

## CLI v1.9.0 — Observability and tooling (2026-11-14)

Mirrors WolfBet CLI v2.17.0 and v2.30.3–v2.30.5 (metrics), v2.18.0 (wizard Step 5b + preset keys), v2.19.0 (`T` tweak), v2.22.1 / v2.32.1 (risky config + chain depth), v2.25.0 (`--config-show` / `--config-set` / `--version`), v2.26.0 (proxy, `purge_days`, `--cleanup`), v2.26.1 (`--benchmark` / `--diagnose`), v2.27.0 (async bet writer) and v2.28.1 (monitor footer, systemd-aware stop). TG unchanged.

- **Metrics** — API last / avg / peak / p50 / p99 and on-target % (with a bet delay), rolling cycle p50 / p99 / mean, recent BPS (1000 / cycle mean), theoretical max BPS and efficiency. Two new rows on the dashboard and `--monitor`; `--status` adds API, Cycle, Efficiency and DB writer rows. The state file gains the WolfBet metric keys plus `purge_days`, `proxy` (masked) and the writer stats.
- **`--benchmark [N]`** — N (default 20, 3–200) read-only `GET /v1/balance/{coin}/{key}` through the live session (proxy included); min / p50 / mean / p99 / max, theoretical BPS and the `casino-shared` verdict. **`--diagnose`** — top blocker (network, CLI overhead, bet delay) and advice from the running daemon's state file.
- **Retention** — `purge_days` (1–30, default 3); startup purge and an hourly retention thread; `--cleanup [DAYS]` purges bet rows of old sessions and keeps the session rows.
- **Proxy** — `proxy` (http / https / socks5) on one `requests.Session` that every API call now uses; set at load, `--config-set`, tweak and SIGHUP; credentials masked everywhere.
- **Async bet writer** — `db_write_mode` `async` (default; batches of 32 / 0.1 s, a full queue writes synchronously, drained before the session is saved on every exit) or `sync`.
- **Live editing** — wizard Step 5b (recurring, streak reset, `basebet_pct`, streak delays, milestones); `T` hotkey tweak with WolfBet's aliases (`_apply_mutation`); `--config-set KEY=VALUE …` saves, prints old → new and clamp warnings, refuses `api_key`, never writes a `CRYPTOGAMES_API_KEY` env key to disk, and SIGHUPs a running daemon; `--config-show`; `--version`; `--help` examples. `_check_risky_config` (incl. the streak-reset chain-depth warning) shows in the wizard confirm step and logs at start. Strategy keys match WolfBet (2 / 3 / 7 / 8), so no remap.
- **Monitor** — footer hint line and `Keys:` banner; `S` stops through `systemctl --user stop cryptogames` when the daemon runs in that unit, else SIGTERM.
- **Fix: API key leaks.** crypto.games puts the key in the URL path, and a failed request quoted it in the log, `last_error` (state file, `--status`, dashboard) and connect errors. A redacting log formatter (tracebacks too) and `_redact` on errors now mask it.
- **Fix: dead `--status` "Rate Limit" row** (always `?/?`) removed.
- N/A: pipelining (`pipeline_depth`), the rate-limit / `/auto/start` quota rows (no quota headers, no server auto-bet), auto-bet UUID clearing, `bet_value` derivation (crypto.games takes `Payout` + `UnderOver`). Parallel lanes and `--benchmark --lanes` are.
- Tests: `tests/test_wolfbet_sync_e5.py` (102). `tests/conftest.py` now patches `_http_session` and fails any unpatched live request; `test_portability_v1.py` pins 1.9.0.

`VERSION` `1.8.0` → `1.9.0`.

## CLI v1.8.0 — Stats windows, analytics, durations, lane filter (2026-11-14)

Mirrors WolfBet CLI v2.23.0 / v2.31.0 (`--analytics`, date-windowed), v2.30.9 (windowed totals), v2.33.0 (time-of-day window), v2.33.1 (wins / losses per session), v2.34.0 (time span, bet time, run time) and the stats / analytics part of v2.35.0 (lanes). TG unchanged.

- **Fix: time-of-day window** — `--since "2026-11-13 14:00"` matched the whole day (`' ' < 'T'`). The window now comes from `shared.core.stats.stats_date_window`: the space becomes `T`, a bare `--until` date runs to `23:59:59.999999`, and a bad bound prints `Invalid --since/--until "…"` and no rows. The local `_stats_date_window` is gone.
- **`--stats` totals** — `Sessions: N (first → last)`, `Time Span … Bet Time …` (pauses between cycles count in the span, not in bet time), `Wins/Session` and `Losses/Session` (max / avg). All follow the window.
- **`--analytics [--since --until]`** (new, also `cgctl analytics`) — Overall panel (time range / span / bet time, sessions in profit / loss, win rate, wagered, P/L, best / worst session), By game (dice only, so one row), By strategy, Top 5 best / worst sessions. Reads only the `sessions` table.
- **`--lane K`** on `--stats` / `--analytics` filters `sessions.lane` (rows from before lanes count as lane 1); session headers show `[LK]` when K > 1; analytics shows "By lane" when the window holds more than one lane. `core.database.migrate_db` adds `sessions.lane` to existing DBs (`ensure_sessions_lane`; the TG bot runs it too). Until lanes run (E5) every new row is lane 1.
- **Run time** — dashboard and `--monitor` headers show `Run …` from `run_uptime_sec` (whole run, across cycles; absent for old state files); `--status` adds `Running for`.
- N/A: none.
- Tests: `tests/test_wolfbet_sync_e4.py`. `test_portability_v1.py` now calls the shared window helper and pins 1.8.0.

`VERSION` `1.7.0` → `1.8.0`.

## CLI v1.7.0 — Session cycles, streak reset, live reload (2026-11-14)

Mirrors WolfBet CLI v2.16.0, v2.25.3, v2.28.2–v2.28.4, v2.30.1, v2.30.6, v2.30.7, v2.32.0 and v2.32.1 (terminal part). TG unchanged. Dice only; the `ClientSeed` rotation after each bet and CryptoRider (strategy 6) are unchanged and carry across cycles.

- **Recurring and streak-reset cycles.** On a stop that `should_restart` allows (recurring on and profit ≥ 0, or a streak reset), the CLI closes the `sessions` row, pauses `recurring_delay` (default 60 s) or `streak_reset_delay` (default 600 s), then opens a new row with fresh counters. The pause ends early on `q` / SIGTERM, and then no new row opens. The bumped `base_bet` is kept; `next_profit_milestone` re-arms from `profit_threshold`. Monitor and dashboard show `◐ PAUSED x/y`.
- **Streak reset** — `streak_reset_losses` N stops on the first win after N+ losses, only while profit ≥ 0, and restarts even with `recurring` off.
- **Streak delays and sizing** — `streak_delay_loss` / `streak_delay_win` / `streak_delay_bets` ("N:sec") sleep before the next bet; `streakbet_loss` ("N:mult") scales the next bet on an N+ loss streak; `basebet_pct` re-sizes `base_bet` from the balance every 10 bets; `milestone_bets/wins/losses/profit` log and set the status.
- **Uptime** — `uptime_sec` and the closed row's `ended_at` freeze at the bet end during a pause; new `run_uptime_sec` spans cycles; state file gains `pause_remaining_sec`, `pause_total_sec`, `recurring`, `recurring_delay_sec`, `streak_reset_*`, `next_profit_milestone`.
- **Persistence + SIGHUP** — all new keys are in `_CONFIG_KEYS` and presets ("N:X" strings on disk, null when off). `recurring_delay` and `streak_reset_delay` clamp to 0..86400 on load and reload, with a message. `SIGHUP` reloads live-safe keys (stops, delays, streak keys, milestones, `bet_delay`, `basebet_pct`, profit increment, rules text) and logs the skipped ones; SIGUSR1/SIGUSR2 pause/resume unchanged.
- **Fix: CFG row.** `Ms` read `last_profit_milestone`, which was never set; it now shows progress inside the current bump window from `next_profit_milestone`. `Rec on(Xs)` now appears (the state file writes `recurring`), plus a new `SR nL→Ss` segment.
- **Fix: insufficient-balance match.** The HTTP-200 error-body and generic exception paths of `api_place_bet` stopped on any message containing "balance"; they now match "insufficient" only. Insufficient balance stays terminal: no recurring or streak-reset restart.
- N/A: server auto-bet UUID clearing, `--pipeline`, the mid-chain auto guard (no server auto-bet on crypto.games). No wizard step for the new keys yet (WolfBet Step 5b, E5); set them in the config file + SIGHUP, or presets. Chain-depth warning lands in E5.
- Tests: `tests/test_wolfbet_sync_e3.py` (25); `test_portability_v1.py` version pin updated.

`VERSION` `1.6.1` → `1.7.0`.

## TG v1.9.0 — Streak reset, delay caps, analytics window (2026-11-14)

Mirrors WolfBet TG 1.20.0: v2.30.6 (delay cap), v2.32.0 (streak reset), v2.32.1 (insufficient balance terminal), v2.33.0 (time-of-day window). CLI unchanged. Dice only; the `ClientSeed` rotation after each bet is unchanged.

- **Streak reset** — `/set srloss N` (alias `streakreset`, `off` to disable) stops the session on the first win after N+ consecutive losses, only while profit ≥ 0. The bot then starts a new session (new `sessions` row) after `/set srdelay S` (alias `streakresetdelay`, default 600 s, 5–86400), **even when `recurring` is off**. Live `/set srloss|srdelay` carries into the next cycle; the bumped `base_bet` is kept and `next_profit_milestone` re-arms from `profit_threshold`. Uses `shared.core.session_rules` (`record_outcome`, `streak_reset_triggered`, `STREAK_RESET_REASON`).
- **Delay caps** — `/set recdelay` and `/set srdelay` clamp to 5..86400 and tell you when they clamp. A saved `recurring_delay` above 24 h is capped at the restart.
- **`/tweak`** gains `srloss` (live on the running engine) and `srdelay` / `recdelay` (saved; apply at the next stop).
- **`/config`, `/status`, stop message** show `Streak reset … / SR nL→Ss` when set; `/help` lists the keys; web settings page lists `streak_reset_losses` / `streak_reset_delay`; both keys are in `CONFIG_KEYS` (presets) and the `/resume` snapshot.
- **`/analytics`** builds its window with `shared.core.stats.stats_date_window`: `/analytics 2026-11-13 14:00` now starts at 14:00 instead of matching the whole day (`' ' < 'T'`). A time token after a date joins it, since Telegram splits on spaces. Bad bounds print the usage.
- **Fix: insufficient-balance match.** The HTTP-200 error-body path and the generic exception path of `_api_place_bet` stopped the session on any message containing "balance" (`"insufficient" or "balance"`), the same bug as goated and shuffle. They now match "insufficient" only. Insufficient balance stays terminal: no recurring or streak-reset restart. (The CLI has the same match; fixed in its E3 story.)
- N/A for TG: none of the v2.32.0–v2.33.0 TG items depend on WolfBet-only API features.
- Tests: `tests/test_wolfbet_sync_e2.py` (27); fake gains `api_error_balance`. `test_portability_v1.py` version pin and the `/analytics` source check updated for the shared helper.

`tg/__init__.py` `1.8.1` → `1.9.0`.

## CLI v1.6.1 / TG v1.8.1 — casino-shared over HTTPS (2026-11-13)

Mirrors wolfbet v2.16.11 (casino-shared dependency installs over HTTPS). No bot behaviour change.

- **`requirements.txt`, `web/requirements.txt`: `casino-shared` via `git+https://github.com/snad1/casino-shared.git` instead of `git+ssh://`.** The repo is public, so pip fetches it anonymously; fresh servers no longer need a GitHub SSH key to run `install.sh`.
- **`cgctl update`** reinstalls casino-shared from the same HTTPS URL (it used `git+ssh` too).
- **Pinned to casino-shared `v0.2.0`** (`@v0.2.0`): the WolfBet sync helpers (`shared.core` session rules, stats, diagnostics, net, lanes and `sessions.lane`). `cgctl update` still reinstalls the latest `main`, as `wolfctl` does.

`VERSION` `1.6.0` → `1.6.1`. `tg/__init__.py` `1.8.0` → `1.8.1`.

## CLI v1.6.0 / TG v1.8.0 — Date-range stats + analytics (2026-08-15)

Mirrors wolfbet v2.30.9/v2.31.0: date-window evaluation of existing history, everywhere stats are shown.

### CLI — `--stats --since DATE [--until DATE]`

- **`--since` / `--until`** (standalone parser args, work alongside the `--stats` group member): bare dates (`YYYY-MM-DD`) or full ISO timestamps; a bare `--until` is extended to end-of-day (`T23:59:59`) so the day is inclusive. ISO strings compare correctly lexically in SQLite.
- New `_stats_date_window(since, until)` helper builds the parameterized `WHERE started_at >= ? AND started_at <= ?` clause shared by the session-list and totals queries.
- `cmd_stats(since, until)` threads the window into both queries; the listing limit rises to **50** when a window is active (20 default). Headers show the window and the totals block reads `Range Totals` vs `All-Time Totals`.
- `cgctl stats` now passes args through (`cgctl stats --since 2026-08-14` works).

### TG — `/analytics [SINCE] [UNTIL]`

- `/analytics 2026-08-14` → windowed lifetime + by-game + by-strategy + top-5 blocks; header shows the window (`Range analytics` vs `Lifetime analytics`).
- `/analytics 2026-08-01 2026-08-15` → explicit window; bare UNTIL date = inclusive end of day.
- `>2 args` → friendly usage hint (never a traceback).
- `/help` documents the date form.
- Same window semantics as the CLI (parameterized, all five queries share the `{where}` clause).

**Tests**: `tests/test_portability_v1.py` grows to 29 — `_stats_date_window` unit checks (empty / since-only / bare-until end-of-day), functional `cmd_stats(since=…)` against a seeded temp DB (window filters sessions, `Range Totals` header; no-filter `All-Time` regression), argparse source shape (`--since` standalone, dispatch threading), TG source shape (`context.args` parsed, `{where}` in all 5 queries, Range header), `/help` mention, version assertions.

`VERSION` `1.5.0` → `1.6.0`. `tg/__init__.py` `1.7.0` → `1.8.0`. `cgctl` gained `"$@"` passthrough on `stats`.

## CLI v1.5.0 / TG v1.7.0 — WolfBet hardening subset ported (2026-07-19)

Ports the portable subset of the wolfbet v2.27-v2.30 hardening wave. No behaviour change to the bet loop.

- **SQLite PRAGMAs** — `synchronous=NORMAL`, `busy_timeout=5000`, `cache_size=-32000`, `temp_store=MEMORY` on top of the existing `journal_mode=WAL`, on both CLI (`_db_conn`) and TG (`BettingEngine._get_conn`) connection paths. Kills 30–40 ms per-commit fsync on typical VPS SSD. WAL-safe.
- **systemd `Restart=on-failure`** — replaces `Restart=always` in `install.sh` for both the daemon and TG units. Prevents "stopped by user" being reversed by systemd.
- **Uptime pause bookkeeping** — new `session_bet_ended_at` + `session_pause_started_at` fields on `BettingEngine`. `pause()` freezes both, `resume()` clears. `get_status()` uses the frozen bet-end as the uptime ceiling. `_db_save_session(final=True)` writes the frozen `ended_at` so DB session runtime no longer includes pause time. New `uptime_sec` + `pause_remaining_sec` keys on the status dict.
- **Row 6 monitor config-progress row** — the old `" P/L —"` sparkline placeholder is replaced by a compact `CFG` summary showing profit-milestone %, active stop conditions (`MaxP`/`MaxL`/`MaxB`/`MaxW`) with `current/target (pct%)` progress, `MinBal` proximity, and `Rec on(Xs)` when recurring. Green <80%, yellow ≥80%, bold-red ≥95% visual alarm. Fallback `" CFG  ─  no goals set"` when nothing is armed.
- **TG `/diagnose`** — new bottleneck analysis command (top blocker among Network / CLI overhead / User delay + advice).
- **TG `/analytics`** — new lifetime aggregates command (per-game + per-strategy + top-5 best/worst).
- **First test suite** — `tests/test_portability_v1.py` (21 tests) locks all of the above.

`VERSION` `1.4.0` → `1.5.0`. `tg/__init__.py` `1.6.10` → `1.7.0`. `cgctl` unchanged.

## v1.6.10 — `/status` speed block trimmed (2026-06-17)

### Changed

- **Removed `Overhead` line** from the `/status` speed block — rarely actionable at a glance, adds noise.
- **`API stable` and `Efficiency` now render only when `bet_delay > 0`.** With no delay set, the theoretical-max reference is meaningless and median-vs-target has no target — both lines were pure clutter. When the user does set a delay, both lines render as before.

## v1.6.9 — Session-ended notification: green ✅ on profit, red 🛑 on loss (2026-06-17)

### Changed

- **`Session #X ended` notification now leads with `✅`** when the session ended with `profit >= 0`, keeping `🛑` for `profit < 0`. Previously every stop-notification opened with `🛑` regardless of outcome — a `max_profit` hit still triggered a red-icon push. Leading emoji is now driven by the sign of `s["profit"]`; every other line is unchanged.

## v1.6.8 — Fix: `/status` rendering as plain text — `bet_delay` opened an unclosed italic entity (2026-06-17)

### Fixed

- **`/status` rendered as PLAIN TEXT** (literal `*Session #X*`, `*Balance*`, `` `…` `` visible) because the v1.6.7 fallback was firing every invocation. Root cause: the literal token `bet_delay` on the "API stable" line sat OUTSIDE any code span — Markdown V1 read the `_` as the start of an italic entity, never found the closing `_`, and rejected the message. Renamed to `bet delay` (space, not underscore) — same meaning, no Markdown bomb. The v1.6.7 fallback remains in place as the safety net.

## v1.6.7 — Fix: `/status` silently failing on Markdown parse error (2026-06-17)

### Fixed

- **`/status` returns nothing in Telegram** when a rule description or engine status string contains an unbalanced Markdown character. `format_status` wraps user/external strings inside Markdown V1 code spans (`` `…` ``); a stray backtick splits the entity and Telegram silently rejects the message. Fixed at the render boundary — `_safe_code(s)` escapes backticks in the two leaky fields (rule descriptions, trailing engine status). Added `safe_reply_markdown(...)` wrapper for `/status` and `/monitor`; enhanced `_safe_send` and the monitor-refresh `edit_text` paths to retry as plain text on parse-error `BadRequest`. The user always sees the message; technical detail is logged server-side only.

## v1.6.6 — Fix: SQLite cross-thread error in _get_conn (defensive) (2026-06-17)

### Fixed

- **`DB flush_bets failed: SQLite objects created in a thread can only be used in that same thread.`** — `_get_conn` now opens directly with `sqlite3.connect(..., check_same_thread=False)` instead of via shared `db_connect`, so a stale pip-installed casino-shared can't reintroduce the bug.

## v1.6.5 — API stable: median + on-target % (2026-06-17)

### Added

- **`API stable: Xms median / Y% on-target`** — median = typical API time (unbiased by spikes); on-target % = bets where API ≤ bet_delay. Explains the Efficiency ceiling.

## v1.6.4 — Efficiency % indicator (2026-06-17)

### Added

- **`Efficiency: X%`** on the dashboard — bot's actual recent bps as a % of the theoretical max (= 1 / max(bet_delay, api_avg)). Single number that answers "is the bot at peak?".

## v1.6.3 — API peak time on the dashboard (2026-06-17)

### Added

- **`API: X last / Y avg / Z peak`** — third field tracks the slowest single API response observed this session.

## v1.6.2 — Cycle metric: full per-bet time (bps reciprocal) (2026-06-17)

### Added

- **`Cycle: Xms/bet`** on the dashboard — exp-smoothed time between consecutive bet starts. This is the bps reciprocal (`Cycle × bps ≈ 1000`), shown inline as `(1000/385 = 2.60 bps)`. Complements `Overhead` (post-API processing only) — `Cycle` is the honest end-to-end number.

## v1.6.1 — Per-cycle overhead diagnostic + get_status() cache (2026-06-17)

### Added

- **`Overhead: Xms/bet`** on the dashboard — exp-smoothed time per bet OUTSIDE of `bet_delay` and the API call. Healthy = ~5–15ms; 50ms+ = investigate.
- **`get_status()` cache (250ms TTL)** — eliminates the brief per-second bucket dip at milestones.

## v1.6.0 — Sliding-window BPS + non-blocking SQLite writes (2026-06-17)

### Added

- **`Now` bps (sliding 60s window)** alongside the existing cumulative `Avg` — dashboard now shows both.

### Changed

- **DB writes no longer block the event loop.** `_flush_bets`, `_db_save_session`, and `cleanup_live_bets` now run via `asyncio.to_thread`. Inline batch-size flush trigger removed. Shared `db_connect` now opens with `check_same_thread=False`.

Result: multiple concurrent sessions scale closer to single-session throughput.

## v1.5.0 — Auto-revive: systemd retry-forever + external stall watchdog (2026-06-17)

### Added

- **`Restart=always` + `StartLimitIntervalSec=0`** on both CLI and TG bot services.
- **External stall watchdog timer** — `cryptogames-tg-watchdog.timer` fires every 2 min; if `/tmp/cryptogames-tg.heartbeat` is older than 180s, restarts `cryptogames-tg`.
- **Heartbeat task** — `_heartbeat_loop()` writes the heartbeat file every 30s from `post_init`.

If the bot crashes, systemd brings it back in 10s. If it stalls, the watchdog brings it back within ~3 min. No more SSH-and-restart.

## v1.4.8 — /update cd's into repo dir before running ctl (2026-06-11)

### Fixed

- **/update failed with "No cryptogames.py in current directory"** — `systemd-run` spawns bash with cwd=/. Now `cd /root/cryptogames && cgctl update` is the bash command. Override via `BOT_REPO_DIR` env var if your layout is different.

## v1.4.7 — /update reports real errors + writes update log (2026-06-10)

### Fixed

- **/update silently failed when systemd-run errored** — Previous `subprocess.Popen` with `stderr=DEVNULL` swallowed failures. Now uses `subprocess.run --no-block` synchronously, captures stdout/stderr, surfaces real errors to Telegram. Update output goes to `/tmp/cgctl-update.log` so you can review what happened: `cat /tmp/cgctl-update.log`.

## v1.4.6 — /update Telegram command for self-update (2026-06-10)

### Added

- **`/update` Telegram command (owner-only)** — Pull latest code from git, copy files, reinstall `casino-shared`, restart the bot. Equivalent to running `cgctl update` over SSH, but triggered from Telegram. Owner gate via `TG_OWNER_ID` env var (defaults to your user ID if unset). Implementation spawns `cgctl update` via `systemd-run --user --collect` so the update survives the bot getting killed by the restart.

## v1.4.5 — Remove 5-session concurrency limit (2026-05-12)

### Changed

- **Unlimited concurrent sessions per user** — `MAX_SESSIONS = 5` cap removed from `/bet` and from the recurring-restart path. Users can now run as many concurrent sessions as they want (limited only by the casino's own API rate limits, which are shared across sessions).

## v1.4.4 — bet_delay is a minimum-interval, not a sleep-before (2026-05-11)

### Changed

- **`bet_delay` semantics** — Previously: `sleep(bet_delay)` before each bet, so cycle = `bet_delay + api_time`. Now: minimum interval since the previous bet *started*, so cycle = `max(bet_delay, api_time)`. With delay=1s and api=50ms, you get a clean 1 bet/sec; with api=1500ms there's no extra sleep so the bot keeps up. More predictable pace.

## v1.4.3 — Visible 429 logging + status updates (2026-05-11)

### Fixed

- **429s were happening silently** — `_set_error` only logged when a `technical` argument was passed, but the 429 handler called it with only the friendly message. Result: bot retried 429s invisibly while the dashboard kept showing "Placing bet #N..." with no logs explaining what was happening.
  - Every 429 now logs immediately: `HTTP 429 on bet #N (Retry-After=X, body=…)`.
  - During the 429 backoff wait, `self.status` updates to e.g. `Rate limited (429 #3) — waiting 4s (total 7s)` so the dashboard reflects what the bot is doing.
  - Each backoff sleep logs `429 #N — waiting Xs (cumulative Ys/1800s)` for full visibility.
  - Connection timeouts also now log explicitly with the exception type and streak count.

## v1.4.2 — Rate-limit storms no longer kill sessions (2026-05-11)

### Fixed

- **Session killed by sustained 429 storm** — Long-running session (40h, 139k bets, +18 USDT) ended with "Too many consecutive errors: Rate limit reached — cooling down" because 429 responses were counted toward the same `consecutive_errors` bucket as real failures. With max backoff 30s and a 10-error threshold, the session died after ~3 minutes of rate-limiting — too tight for CryptoGames' actual rate-limit windows.
  - 429 responses tracked in a separate `_consecutive_429` counter; session only gives up after **cumulative rate-limit wait exceeds 30 minutes**.
  - **Probing backoff schedule** (since CryptoGames doesn't return rate-limit headers): 1s, 2s, 4s, 8s, 16s, 30s, 30s, 30s, … (cap at 30s). The short early intervals discover when the window clears even if it's only a few seconds; the 30s cap keeps wait bounded if the window is longer.
  - Honors `Retry-After` header if present (overrides the schedule).
  - Real errors (timeouts, bad responses) still kill the session at 10 consecutive — unchanged.

## v1.4.1 — Fix _safe_send infinite recursion (2026-05-02)

### Fixed

- **`_safe_send` infinite recursion** — The function was calling itself instead of `app.bot.send_message`, causing `RecursionError: maximum recursion depth exceeded` on every Telegram notification (stops, milestones, errors). Fixed to call `app.bot.send_message` directly.

## v1.4.0 — Recurring honors live config across all running sessions (2026-04-28)

### Fixed

- **Recurring only applied to sessions started AFTER `/set recurring on`** — Previously, `recurring_state` was registered at `/bet` time only if `config.get("recurring")` was true at that moment. If a user started a session, then later toggled recurring on and started another session, only the second one would auto-restart on stop — the first had no recurring entry. Now `recurring_state` is registered for every session unconditionally (per-slot snapshot of game/strategy preserved). At stop time the engine re-reads the user's saved config to decide whether to actually fire the restart, so toggling `/set recurring on/off` applies instantly to **every** running session regardless of game type.
- **Recurring lost across bot restart** — `load_resume_state` now also registers `recurring_state` for each resumed session so a stop after a bot update still triggers the configured restart.
- **Notification throttle now driven by live config** — The "is this a recurring session" check used for stop-message rate-limiting now reads the live `recurring` flag instead of the snapshot, matching the new behavior.

Per-session game/strategy isolation is preserved: each session's snapshot keeps its own game/strategy/rule etc., so a session restart stays the same game even with multiple games running concurrently.

## v1.3.0 — Streak Delay Bets (2026-04-21)

### Added

- **`streakdelay_bets`** — Delay every N total bets by X seconds, regardless of win/loss outcome. Format `N:seconds` (e.g. `/set streakdelay_bets 100:0.5` pauses 0.5s every 100 bets). Useful for throttling overall bet rate independent of streaks. Live-tweakable via `/tweak sdbets 100:0.5`. When multiple streak delays apply on the same bet (e.g. loss streak + bet count), the longest delay wins

## v1.2.2 — Recurring Notification Throttle (2026-04-21)

- **Telegram flood ban on fast recurring sessions** — Stop and start notifications are now rate-limited to at most one of each per 30 seconds per user during recurring cycles. Losses, errors, insufficient balance, and manual stops are always sent immediately regardless of throttle

## v1.2.1 — Recurring Restart Reliability & Task Safety (2026-04-21)

### Fixed

- **Fire-and-forget task exceptions now logged** — Added `_log_task_exception` done-callback to all `create_task` calls so unhandled exceptions are surfaced in logs instead of being silently swallowed
- **`_notify_stop` formatting errors caught** — Wrapped `format_stop` call in try/except; falls back to plain stop message so the bot never crashes on a bad status snapshot
- **`ensure_future` replaced with `create_task`** — All callback factories (`_make_on_stop`, `_make_on_milestone`, `_make_on_error`) now use `asyncio.create_task` with done-callbacks for proper error visibility
- **Recurring restart retries on engine-start failure** — When `engine.start()` returns false, the session is re-queued after the configured delay instead of being silently dropped
- **Monitor loop stays alive during restart gap** — `_monitor_loop` now continues iterating while a recurring restart timer is pending, showing "Recurring restart pending…" instead of prematurely exiting
- **Inline keyboard preserved during restart gap** — `refresh_status` callback keeps Refresh/Stop buttons visible with a pending message while waiting for the next recurring restart

## v1.2.0 — Adaptive Base Bet & Full Config Visibility (2026-04-14)

### Added

- **`basebet_pct`** — Set base bet as a fraction of current balance (e.g. `/set basebet_pct 0.001` = 0.1%). Recomputes on session start and at every profit-increment milestone, so base bet auto-shrinks during drawdowns and grows during profit. Live-tweakable via `/tweak bbpct 0.001`
- **`streakbet_loss`** — Reduce (or scale) bet after N consecutive losses. Format `N:multiplier` (e.g. `/set streakbet_loss 10:0.5` halves bet every 10 losses). Damping floor for Martingale-style strategies. Live-tweakable via `/tweak sbloss 10:0.5`

### Changed

- **Full config in every surface** — Session-start message, `/status`, and stop summary now display every active setting: streak delays, streak bet, basebet pct, profit bump + next milestone, milestone cadence, stops, rule, win/loss multipliers. Single `format_full_config` helper in formatter; no more drift between surfaces

## v1.1.4 — Insufficient Balance Stop (2026-04-13)

### Fixed

- **Insufficient balance now always stops session** — Added pre-bet balance guard (`current_bet > current_balance`) and broadened non-200 HTTP response detection. Previously, deep Martingale streaks could drive `current_bet` above balance without the session stopping

## v1.1.3 — Streak Delay & Recurring Bet Fixes (2026-04-09)

### Added

- **Streak delay** — Delay next bet after N consecutive wins/losses. Configure with `/set streakdelay_loss 5:1.0` (every 5 losses → 1s delay) and `/set streakdelay_win 10:0.5`. Works with all strategies including auto-bet. Live tweak with `/tweak sdloss 5:1.0` / `/tweak sdwin off`
- **Streak delay in /config** — Displays streak delay settings in configuration output

### Fixed

- **Recurring bet preserves profit increment** — When a session stops and recurring restarts, the current (profit-incremented) base_bet is now carried forward instead of resetting to the original config value. Useful for short recurring sessions to bypass server-side throttling while maintaining bet progression

## v1.1.2 — Bug Fixes (2026-04-07)

### Fixed

- **Live bet cleanup** — ISO timestamp `T` separator caused comparison failure with SQLite's `datetime()`. Bets older than purge_days now correctly deleted during running sessions
- **Telegram timeout on session start** — Session start confirmation wrapped in try/except. Session continues even if Telegram times out
- **Milestone bets=0** — Setting `milestonebets` to 0 now properly disables (was defaulting to 100)
- **Help text** — Added missing cleanup, delsession, purgedays commands

---

## v1.1.1 — Safety, Cleanup, Charts (2026-04-03)

### Added

- **Live bet cleanup** — Bets older than N days auto-deleted every hour during running sessions. `/set purgedays 1` (default 1, range 1-30)
- **Chart snapshots** — Profit/balance saved every 100 bets. Web charts survive bet cleanup
- **Profit increment = 0** — Creates new sessions at profit threshold without increasing base bet

### Fixed

- **CK audit** — 65 scientific notation violations fixed across all services
- **`/tweak basebet` safety** — No longer kills strategy recovery during loss streak (applies on next win)

---

## v1.1.0 — Async Engine, /tweak, Proxy (2026-04-02)

### Added

- **Async engine** — TG betting engine converted from blocking threads to async I/O. Multiple sessions run truly concurrent instead of competing for Python's GIL
- **`/tweak` command** — Live-edit running sessions without stopping: delay, stop conditions (maxwins, maxbets, maxprofit, maxloss, minbalance), milestones, basebet, multiplier, loss/win mult
- **Per-session proxy** — Route each session through a different IP: `/set proxy http://user:pass@ip:port` or `socks5://...`
- **Production-safe errors** — `_set_error()` method ensures raw API errors never leak to users in production

### Changed

- HTTP client: `requests.Session` → `httpx.AsyncClient`
- Threading: `threading.Thread` → `asyncio.create_task`
- Sleep: `time.sleep` → `asyncio.sleep`
- Callbacks: `run_coroutine_threadsafe` → `asyncio.ensure_future`
- Suppressed httpx/httpcore polling log noise

---

## v1.0.8 — Recurring Bets & Zero-Balance Start (2026-03-29)

### Added

- **Recurring bet feature** — Sessions auto-restart after configurable delay when stopped by conditions (profit target, max bets, etc). Configure with `/set recurring on|off` and `/set recurringdelay <seconds>`. Cancel with `/stop recurring`

### Fixed

- **Zero-balance TG start** — TG engine now allows zero-balance sessions when base bet is 0 (previously blocked with "No balance found")

---

## v1.0.7 — Fix BPM Calculation (2026-03-29)

### Fixed

- **BPM calculation** — `bets_per_minute` was set to raw count of bets in the current calendar minute instead of the actual rate; now correctly derived as `bets_per_second * 60`

---

## v1.0.6 — Insufficient Balance Fix (2026-03-29)

### Fixed

- **Insufficient balance detection** — CLI and TG now properly detect "insufficient balance" in API error responses and stop the session immediately
- **TG error notification** — Added `on_error` callback; sends `⚠️ Insufficient balance` message to user via Telegram before stopping

---

## v1.0.5 — Shared Library as pip Package (2026-03-29)

### Infrastructure

- **casino-shared pip package** — `shared/` library now installable via `pip install casino-shared` from GitHub, eliminating manual file copying on servers
- **requirements.txt** — Added `casino-shared @ git+ssh://git@github.com/snad1/casino-shared.git` to both bot and web requirements
- **install.sh** — Added `shared/` copy step as fallback for offline/non-pip installs
- **cgctl update** — Now syncs `shared/` library alongside core/tg during updates

---

## v1.0.4 — DRY Shared Library Extraction (2026-03-29)

### Infrastructure

- **Shared library extraction** — Extracted ~6,600 lines of duplicated code into `shared/` library used across all 6 casino bots
  - `web/websocket.py`, `web/database.py`, `web/auth.py`, `web/services.py`, `web/bot_db.py`, `web/routes/auth_routes.py` — thin shims delegating to shared modules
  - `tg/database.py` — thin shim binding `DATA_DIR` to shared persistence
  - `core/strategy.py` — keeps local STRATEGIES dict, delegates rule engine to shared
  - `core/database.py` — keeps local `init_db`, delegates utilities to shared
- Zero downstream import changes — all existing imports continue working

### Security

- **Shell injection fix** — Replaced `create_subprocess_shell` with `shutil.copy2` in update flow
- **Deprecated datetime fix** — Replaced `datetime.utcnow()` with `datetime.now(timezone.utc)`
- **Narrowed exception handling** — Replaced broad `except Exception` with specific types
- **Removed unused imports** — Cleaned up unused `import os` from shims

### Testing

- **114-test suite** added covering all shared modules

---

## v1.0.3 — Security Hardening (2026-03-29)

### TG Bot v1.0.3

#### Security

- **ENV-controlled error messages** — Error handlers now log full details server-side and show user-friendly messages in production. Controlled via `APP_ENV` environment variable
- **`cgctl` self-update safety** — Script wrapped in `{ }` block to prevent parse errors when `cmd_update` replaces the file mid-run

---

## v1.0.2 — Stats, Status, Rule Editor & Web Fixes (2026-03-26)

### CLI Bot v1.0.2

#### Added

- **Enhanced `cmd_stats()`** — Full per-session details: speed (BPS/BPM peak/low), balance extremes, average P/L, uptime; plus an all-time totals section across all sessions
- **Enhanced `cmd_status()`** — Full 30-metric display including stop conditions, active rules, speed ranges, and win/loss streaks
- **`_compute_streak_distribution()`** — Per-session bet analysis for win/loss streak frequency; used in stats and session detail views
- **`_edit_one_rule()` interactive rule editor** — Edit existing rules in-place via the setup wizard; wired into the main configuration flow

### TG Bot v1.0.2

#### TG Bot Added

- **`tg/strategy.py` re-export module** — Thin re-export so Telegram bot imports strategy helpers from the shared core without path hacks

### Web Admin v1.0.2

#### Web Admin Added

- **`web/static/app.css`** — Main stylesheet for the web admin UI (was missing, causing unstyled pages)
- **`web/static/app.js`** — Main frontend JS for the web admin UI (was missing, causing non-functional pages)
- **`web/static/chart.js`** — Chart helper used by the balance chart view (was missing)
- **`web/.env.testing`** — Test environment config for running web tests against the testing database

---

## v1.0.1 — Data Retention & Cleanup (2026-03-24)

### TG Bot v1.0.1

#### Added

- **Automatic bet cleanup** — Old bet records (3+ days) from ended sessions are automatically purged when a new session starts. Session statistics (profit, bets, streaks, balance extremes, speed) are preserved — only raw bet rows are deleted. Disk space is reclaimed via VACUUM.
- **`/cleanup [days]`** — Manually purge bet records older than N days (default 3). Session stats remain intact. Usage: `/cleanup` or `/cleanup 1`.
- **`/delsession <id>`** — Delete a specific session and all its bets by session ID. Blocks deletion of currently running sessions. Shows bet count and profit before confirming.
- **`bets_purged` flag** — Sessions table gains a `bets_purged` column to track which sessions have already been cleaned, avoiding redundant queries on subsequent cleanups.

## v1.0.0 — Initial Release (2026-03-21)

### Full Stack

- **CLI bot** (`cryptogames.py`) — Interactive wizard, Pure ANSI TUI dashboard, daemon mode, monitor mode, presets.
- **Telegram bot** (`tg/`) — 27 commands, per-user isolation, multi-session (up to 5 concurrent), inline keyboards, auto-command registration.
- **Web dashboard** (`web/`) — FastAPI admin panel with JWT auth, per-user session views, CSV export, WebSocket live updates, audit log.
- **Shared core** (`core/`) — Single source of truth for strategies, database schema, and bet computation.
- **Server installer** (`install.sh`) — Systemd services, venv, `cgctl` management CLI.

### Features

- **8 strategies** — Flat, Martingale, Anti-Martingale, D'Alembert, Paroli, CryptoRider, Delay Martingale, Rule-Based.
- **21 rule actions** — Bet amount, win chance, payout multiplier, switch, stop, reset.
- **15 currencies** — BTC, ETH, USDT, XRP, BNB, SOL, USDC, DOGE, SHIB, LTC, BCH, PEPE, ETC, POL, PLAY.
- **Dice game** — Over/Under prediction with customizable payout multipliers.
- **Smart stop conditions** — Max profit, max loss, max bets, max wins, min balance.
- **Named presets** — Save & load strategy configs by name.
- **Performance tracking** — BPS, BPM, peak/low speed, peak/low balance, best win, worst loss.
- **Multi-session support** — Up to 5 concurrent sessions per Telegram user.
- **Zero-downtime updates** — `cgctl update` with session auto-resume.
- **Benchmark command** — `/benchmark` to test API response speed.
- **Base bet validation** — Validated against `MinBet` from API before session starts.
- **Fatal error handling** — Session stops cleanly on API errors with friendly notifications.

### Post-Release Fixes

- Fix TG balance fetch: use `/v1/BalanceAll` endpoint, send numeric bet fields.
- Fix TG currencies list to match actual crypto.games supported coins.
- Validate currency against supported coins list in `/set` command.
- Update currencies to match current crypto.games supported coins.
- Validate base bet against coin `MinBet` from API before starting session.
- Stop session on fatal API errors and show friendly stop notifications.
- Add web dashboard installer and requirements.
- Add change password page for admin users.
- Fix change password: look up admin by DB id, not username.
- Add `/benchmark` command and API timing to status display.
- Fix accessibility: add label associations and placeholders to change password form.
