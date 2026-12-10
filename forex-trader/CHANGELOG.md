# Changelog

Referenced from [[projects/forex/CLAUDE|CLAUDE.md]] (known bugs), [[projects/forex/docs/live_trading_log|live_trading_log.md]]
(v1.6.9 bug), and [[projects/forex/ha-addon/README|ha-addon/README.md]].

## v1.11.3 (2026-12-10)

### Fixed
- **The per-pair on/off options now work.** `gbpusd_enabled`, `eurusd_enabled`, `gbpjpy_enabled` and `usdcad_enabled` were exported by `run.sh` but never read, so switching a pair off changed nothing. A pair that is off is no longer scanned and gets no new orders. A trade already open on it is still monitored and closed by the normal TP, stop and time-stop logic. The startup e-mail lists only the pairs that are on. Prompted by the cost-inclusive backtest (vault ADR 0006), which recommends switching USD/CAD off.
- The `*_units` options are still not read (sizes come from `config.py`, ADR 0003). Unchanged here.

## v1.11.2 (2026-11-23)

### Fixed
- **A trade the broker has closed no longer blocks the bot for days when OANDA answers 404.** Trade 180 (USD/CAD) stopped out at the broker on 2026-08-19, after which every lookup of it returned `404 Not Found`. The monitor logged 3,275 `monitor_error`s over about 2.5 days before the trade was journaled, and with `max_concurrent_positions: 1` it would have skipped every signal in that time. P&L was unaffected because the broker stop worked.

  Now a 404 on the trade lookup, and only a 404, settles the trade: the monitor first confirms it isn't among the instrument's open trades, then takes the exit from the fill in the transaction history that closed it, journals the close and goes idle. If no closing fill can be found, it journals at the current stop as `CLOSED_UNVERIFIED` and sends an error e-mail so the figure can be checked. 401s, 5xx and connection errors are retried exactly as before; across the whole journal they never meant a closed trade.

## v1.11.1 (2026-11-04)

### Changed
- **Entertainment-only disclaimer.** The add-on store description now starts with "Entertainment purposes only, not financial advice.", and the repository README carries the full disclaimer. The repository is now MIT-licensed.
- Housekeeping only, no change to trading behaviour: unused imports removed (found by the new ruff lint), and the backtester's `compare_timeframes.py` syntax error fixed. The repository now has a test suite that runs on every pull request.

## v1.11.0 (2026-09-03)

### Fixed
- **Intermittent `401 Unauthorized` from OANDA no longer fails a scan.** `401` is now
  retried on its own short schedule (`_RETRY_AUTH_DELAYS = [1, 3]`), counted
  separately from the existing 5xx/transport budget so neither can exhaust the other.

  This bot shares one OANDA token with the pairs add-on (ADR-0001), and OANDA rejects
  one of two *concurrent* requests on the same token with 401 rather than 429. On
  2026-09-03, with both add-ons firing at :00, single instruments 401'd mid-scan
  (GBPJPY at 09:01, GBPUSD at 11:01) while the rest of the same scan succeeded on the
  same token. These failures were invisible because only the pairs add-on alerts on
  error — see tracker #0177. Full analysis in
  [[projects/forex/decisions/0005-shared-token-401-retry|ADR-0005]].

  Health tracking is preserved: a transient 401 that recovers does **not** increment
  `consecutive_failures`, while a persistent one does, so the watchdog still fires on
  a genuinely revoked token (which now raises after ~4s of retries).

## v1.10.0 (2026-07-31)

### Changed
- **Time-stop widened 24h → 48h** (`MAX_HOLD_HOURS` 24 → 48; backtester
  `MAX_HOLD_BARS` 96 → 192), and exposed as a new **`max_hold_hours`** add-on option
  so it can be retuned without a rebuild.

  TP1/TP2 scale off the setup's entry range (TP2 sits at ≈1× range) but the cap was a
  flat 24h, so wide-range setups could not physically reach their targets before the
  clock cut them. Live trade 125 (GBP/USD, 131.6-pip range) hit TP1 at 23h and was
  force-closed an hour later with TP2 still 47 pips away.

  Backtest — 4 pairs, 5 years, paired sample, `timestop_study.py`:

  | Policy | exp (pips) | vs 24h | paired t |
  |---|---|---|---|
  | flat 12h | 6.08 | −1.08 | −0.76 |
  | flat 24h (was) | 7.16 | — | — |
  | **flat 48h** | **8.38** | **+1.22** | **+2.01** |
  | flat 72h / no cap | 8.38 | +1.22 | +2.01 |

  48h, 72h and no-cap score identically on the filtered set — 48h captures the entire
  available gain, so keeping a hard cap costs nothing. ADR-0002's purpose (preventing
  the unlimited-hold artifact) is preserved.

  **Rejected in the same study:** uncapping or resetting the clock after TP1. Despite
  the trailed stop being in profit on 1521/1521 setups, it is mildly *negative*
  (−0.16 pips/trade) and the worst policy on wide setups — after TP1 the runner drifts
  back to `sl_after_tp1` more often than it reaches TP2. Range-scaled windows were also
  rejected as no better than a flat 48h with an extra fitted constant.

  ⚠️ Confidence is modest: t≈2.0 on a ~+1.2 pip effect, best-of-ten policies tested,
  cap binds on only 2–6% of trades, mid-candle simulation. A calibration tweak to
  revisit as the live record grows, not a validated edge. See
  `docs/research_timestop_tuning.md` and the ADR-0002 amendment.

## v1.9.3 (2026-07-31)

### Fixed
- **The TP1 leg was measured against the polled price, not the fill.** The daemon
  decides to take TP1 off `get_current_price()`, but the partial executes at the
  broker's bid/ask a moment later. `_handle_tp1` measured `leg1_pips` (and, as of
  v1.9.2, `tp1_price_actual`) against the trigger price, overstating the leg by
  the spread: USD/CAD on 2026-07-31 logged 30.5 pips — $10.87 implied — against
  **$10.48 actually realized**. New `_fill_price()` reads
  `orderFillTransaction.price` from the close response, the same place `_fill_pl()`
  already reads realized P&L, falling back to the polled price if absent.
  The `tp1_hit` event now logs both (`price` = fill, `trigger_price` = polled).

  Same class as the v1.9.2 fixes and the last remaining place a journal figure was
  derived from a price we did not trade at.

## v1.9.2 (2026-07-31)

### Fixed
- **Every trade's P&L was measured from the signal price, not the fill.**
  `_handle_pending` read the real `fill_price` off the OANDA trade, logged it,
  notified with it — and then never wrote it to `st['entry_price']`. Only the
  late-fill recovery path (`_reconcile_order_state`) did. So the price the
  journal, TP1 leg and close all measured against was the theoretical signal
  entry we never traded at, and every figure was wrong by the slippage.
  EUR/USD on 2026-07-30 filled 5.9 pips off signal and journaled **−22.4 pips
  against a true −16.5**.

- **A trade that hit TP1 and then exited was journaled at roughly half its real
  result.** Three compounding faults in `_handle_close`:
  1. Leg 2 was measured from `st['tp1']` instead of the entry, discarding
     everything the runner earned up to TP1 — a profitable runner could be
     logged as a loss.
  2. `close_price` came from OANDA's `averageClosePrice`, which is the
     size-weighted average of *every* closing fill **including the TP1
     partial** — not the runner's exit. New `_runner_close_price()` backs the
     runner's own fill out of it using the TP1 execution price (now persisted
     as `tp1_price_actual`). Broker-close path only; the TP2 and time-stop
     paths already pass a genuine leg-2 price and are left alone.
  3. Leg 1 was re-derived from the theoretical `tp1` level even though
     `_handle_tp1` had already measured and stored the true `leg1_pips` from
     the actual fill. It now reuses the stored value.

  Live case — USD/CAD trade 163 (2026-07-31): filled 1.39985, TP1 partial at
  1.4029 (+30.5 pips, $10.48 realized), runner taken by the trailed stop.
  Journaled **+11.6 pips**; the true size-weighted result is **+23.1**, and the
  recovered runner exit (1.40142) lands on the 1.4015 trailed stop, confirming
  the exit that `reason=CLOSED` alone did not identify.

- Sign handling for leg P&L consolidated into `_leg_pips()`. `scanner.pips()`
  returns an unsigned magnitude and each call site re-derived the sign by hand;
  the leg-1 branch had it inverted (`entry - tp1` for a long), which only ever
  looked correct because the magnitude was absolute.

### Impact on historical data
`trades_summary.csv` rows written before this release understate any trade that
reached TP1, and mis-measure every trade by its entry slippage. The t-statistic
feeding the ADR-0004 ~56-trade evidence gate should be recomputed from
re-derived figures, not the stored ones.

## v1.9.1 (2026-07-30)

### Fixed
- **A trade that opened and closed inside one scan gap vanished from the journal.**
  `_handle_pending` only consulted `get_open_trades`, so a limit order that filled
  and then hit its stop before the next M15 scan looked identical to "never filled"
  — it fell through to the TTL branch and was logged as *"price moved away"*, with
  the real P&L never recorded. This is the class of gap behind the 2026-07-16
  missing-trades reconciliation, and it happened live the same day this shipped:
  order 154 filled 10:46:00 and stopped out 10:49:47 (−$7.60), between two scans.

  A vanished order is now resolved from its actual OANDA `state` via the new
  `oanda_client.get_order()`:
  - `FILLED` + trade `CLOSED` → journaled retroactively through
    `monitor.settle_closed_trade()` (same size-weighted pip maths as any close),
    logged as `missed_fill_and_close`.
  - `FILLED` + trade still open → adopted as `filled`; the fill event was simply missed.
  - `CANCELLED` → `order_rejected_by_broker` (INSUFFICIENT_MARGIN is the observed case).
  - lookup failure → state untouched, TTL path still resolves it. Guessing here
    would risk inventing or losing a trade.

  v1.9.0 introduced the broker-cancel branch but assumed *every* vanished order was
  a rejection, which would have mislabelled this stop-out as a margin problem.

## v1.9.0 (2026-07-30)

Margin budgeting for the small account — see ADR
[[projects/forex/decisions/0003-margin-budget-small-account|0003]].

### Changed
- **`MAX_CONCURRENT_POSITIONS` 2 → 1** (new add-on option `max_concurrent_positions`,
  env `MAX_CONCURRENT_POSITIONS`). The 2-position cap was arithmetically unreachable
  on a $1,000 account with any GBP pair involved (2 × GBP @10k = $1,339 = 134% of the
  account) and had **never once been exercised** — 0 concurrent-position overlaps
  across 12 live trades. Its only observed effect was letting a second signal kill
  the first at fill time (txn 82, 2026-07-01).
- **GBP_USD and GBP_JPY default sizing 10,000 → 8,000 units.** OANDA charges **5%
  margin (20:1)** on GBP-based instruments but only 2% (50:1) on EUR_USD/USD_CAD —
  a 2.5× difference the old "~$330/position" estimate missed entirely. 10k GBP units
  cost **$669 (67% of $1,000)**; 8k costs $536. Peak concurrent demand (MR + pairs
  bot) drops from $1,627 (163%) to $823 (82%).

### Added
- **Margin pre-check before placing a limit order** (`oanda_client.check_margin`).
  OANDA only validates margin at *fill* time, so an unaffordable order previously sat
  pending and was then cancelled by the broker. Now the requirement is computed from
  the live per-instrument `marginRate` × notional and compared against
  `marginAvailable` with `MARGIN_SAFETY_FACTOR` (default 1.25) applied. Insufficient
  margin logs `signal_deferred_margin` and leaves the instrument idle to re-scan next
  bar — the signal is deferred, not lost.
- `oanda_client.get_margin_rate()` / `margin_required()` — live per-instrument rates,
  cached per process, with `config.MARGIN_RATES` fallbacks that assume the
  **expensive** 5% rate for unknown instruments so a failed lookup can never
  under-estimate a requirement. `check_margin` returns `ok=False` if either figure
  cannot be established.

### Fixed
- **Broker-cancelled orders were mis-reported as "price moved away".** A pending
  order that vanished without a fill fell through to the TTL branch and was logged as
  `order_cancelled / TTL expired`. That is exactly how the txn 82 margin rejection
  stayed invisible for a month. Now detected via `get_pending_orders` and logged as
  `order_rejected_by_broker` with a distinct notification.

## v1.8.1 (2026-07-16)

### Added
- **Dashboard "Locked P&L" on the TP1 leg.** When TP1 partial-closes 50% of a
  position, that half's profit is *realized* — it leaves OANDA's `unrealizedPL`
  (the "Open P&L" tile) and rolls into Balance, and a TP1 partial is not a
  `trade_close` so it never showed in the Recent-trades table either. Net effect:
  a hit TP1 looked like the locked-in profit had vanished.
  - `_handle_tp1` now reads the realized P/L straight from the partial-close fill
    (`orderFillTransaction.pl`) and persists it as `tp1_realized_pl` (plus
    `leg1_pips`) in state; both are also logged on the `tp1_hit` event.
  - The filled instrument card shows a **Locked P&L** field ($ and pips) once TP1
    is hit. Purely additive — capture is guarded so a missing `pl` field never
    breaks TP1 execution.

## v1.8.0 (2026-07-16)

### Added
- **OANDA connection-health watchdog + alerting.** On 2026-07-15 the practice API
  token was revoked mid-session; every OANDA call returned 401 for ~17h but the
  per-instrument handlers (`_handle_pending`, `monitor.check_and_act`) swallow
  exceptions to stay resilient, so **no alert was ever sent** — an open GBP/USD
  position went unmanaged until it was noticed by hand.
  - `oanda_client` now tracks connection health at the HTTP layer
    (`get_health()`: `consecutive_failures`, `last_status`, `last_success`,
    `seconds_since_success`) so it captures every failure regardless of which
    caller catches the exception.
  - The daemon calls `_check_connection_health()` every loop iteration. Once
    failures hit `CONN_FAILURE_ALERT_THRESHOLD` (default 3 — ~one failed monitor
    cycle) it sends a `[TRADER] ERROR in oanda_auth` (401/403) or
    `oanda_connection` email. `notifier.error`'s existing 1h per-context cooldown
    caps it at one email/hour while degraded; it self-clears on recovery.
  - New retained MQTT topic `forex_trader/connection` (`connection_ok`,
    `seconds_since_success`, …) so HA can drive a binary_sensor + a staleness
    automation that catches hangs the daemon can't self-report.
- No change to trading logic, entries/exits, or the 24h time-stop.

## v1.7.3 (2026-07-02)

### Fixed
- **`monitor.VERSION` sync.** v1.7.2 shipped the dashboard fix but left
  `monitor.VERSION="1.7.1"`, so the startup-log version-confirm signal read stale.
  Bumped to match the release. No functional change from v1.7.2.

## v1.7.2 (2026-07-02)

### Fixed
- **Dashboard "check the supervisor logs" ingress timeout.** The status dashboard
  ran on Flask's single-threaded dev server (`app.run()` with no `threaded=True`)
  and did a synchronous `oanda_client.get_account_summary()` on every render. When
  OANDA was slow/unreachable, that call blocks the one worker for up to ~95s (retry
  ladder `[5,15,30]` × 15s timeout), so the browser load *and* the 30s auto-refresh
  queued behind it and timed out at HA's ingress layer — the failed loads never even
  reached Werkzeug (no `GET /` in the access log). Fixes: (1) `threaded=True` so a
  hung fetch can't freeze the whole server; (2) a 20s account-summary cache that
  serves the last good value on failure instead of blanking/hanging the page.

## v1.7.1 (2026-07-01)

### Fixed
- **Pip double-count on trade close (dashboard/notifier/journal).** `logger.py`
  reported `total_pnl_pips = leg1 + leg2`, but each leg is only half the position,
  so the sum was ~2× the real per-position move — worst on SL-only exits where both
  legs move the same distance (Trade 5 shown as −86.4 vs real −43.2; Trade 6 −63.4
  vs real −31.7). Now size-weighted: `(leg1·units1 + leg2·units2) / units_total`,
  which reconciles with dollar/NAV. `monitor.py` passes the leg unit sizes; the
  backtester's `TradeResult.total_pnl` is weighted the same way for a consistent
  scale. **Note:** historical backtest pip figures in older docs used the old sum
  convention and read ~2× the corrected per-position values.

## v1.7.0 (2026-07-01)

### Removed
- **USD/JPY and EUR/JPY dropped from the MR bot.** USD/JPY's daily-pivot backtest
  (85% win / +164 pips) was an artifact of the backtester's unlimited holding time —
  winning trades held a median 2.4 days; under a realistic 1-day cap the edge
  collapsed to 40% win / +47 pips (shorts 81%→31%). On 4h pivots USD/JPY loses at
  every threshold. Both live trades (Trade 5, Trade 6) were shorts stopped out
  mid-swing. EUR/JPY shares the daily-pivot profile with only 4 signals in 3 years.
  Remaining instruments: GBPUSD, EURUSD, GBPJPY, USDCAD. See ADR
  [[projects/forex/decisions/0002-remove-usdjpy-eurjpy-holding-time-artifact|0002]].

### Added
- **Time-stop** (`MAX_HOLD_HOURS = 24`, `monitor.py`): a position still open 24h
  after fill is force-closed at market (reason `time_stop`). The robust intraday
  instruments close well within a day, so this is a guardrail that prevents the
  multi-day "wait for reversion" drift that flattered the removed pairs. Overridable
  via the `MAX_HOLD_HOURS` env var.
- **Backtester holding-time cap** (`MAX_HOLD_BARS = 96`, `trade_simulator.py`):
  mirrors the live time-stop so backtests can no longer manufacture edge by holding
  indefinitely. Open legs are marked-to-market at the cap bar's close; new `timeout`
  outcome label.

### Known / still open
- Dashboard/notifier **pip double-count** on SL-only exits (`leg2_pips = leg1_pips`
  summed in `logger.py`) is *not* fixed in this release — tracked separately. Treat
  dollar/NAV as ground truth for now.

## v1.6.11 (2026-06-19)

### Changed
- Switched to a prebuilt multi-arch image (`ghcr.io/bulldoguk/{arch}-addon-forex_trader`)
  published via GitHub Actions on push to `main`, instead of building locally
  on the HA box. Same motivation as the jeeves-agent conversion: avoids
  local-build edge cases during automatic HA backups and is a prerequisite
  for publishing the add-on for others to install.

## v1.6.10 (2026-06-11)

### Added
- **Max concurrent positions cap**: New signals are silently discarded when 2 or more
  instruments are already pending or filled. Prevents margin pressure on small accounts
  from the unlikely-but-possible multi-instrument simultaneous signal scenario.
  Configured via `MAX_CONCURRENT_POSITIONS = 2` in `config.py`.

## v1.6.9 (2026-06-11)

### Fixed
- **TP1/TP2 never triggered (critical)**: `monitor.py` was reading `trade['price']` from
  the Oanda trade object to determine current price. That field is the *fill price*, not
  the live market price — so the TP conditions were permanently stuck at entry and would
  never fire. Fixed by fetching live price via `get_current_price()` before each TP check.

## v1.6.8 (2026-05-13)

### Fixed
- **Trade history not showing**: Dashboard history section only scanned the last 120 lines
  of `trades.jsonl`, so completed trades older than ~30 hours of scan entries were silently
  excluded. Now scans the full log for `trade_close` events.
- **Open P&L stuck on mobile tile**: MQTT account data (`unrealizedPL`) was only published
  at startup and between scan cycles — never during active position monitoring. The monitoring
  loop now fetches a fresh account summary and publishes it every 60 seconds while a trade
  is open.

## v1.6.7 (2026-05-11)

### Fixed
- **Email storm (critical)**: `scanner.latest_signal()` was called in `_handle_idle()`
  without any exception protection. Any OANDA API error (timeout, 5xx) during a scan
  escaped to the outer daemon loop handler, which sent an error email and retried after
  60 seconds — creating an email every minute until the API recovered. Fixed by wrapping
  the scanner call in its own try/except that logs and skips the scan gracefully.
- **Error rate-limiting**: Added a 1-hour cooldown to `notifier.error()` so that even
  if an exception does reach the outer handler repeatedly, only the first email per
  context per hour is sent. Subsequent suppressions are logged to stdout.
- **OANDA_ENV ignored**: `OANDA_BASE_URL` was hardcoded to `api-fxpractice.oanda.com`
  even when the add-on option `oanda_env` was set to `live`. Config now reads the
  `OANDA_ENV` environment variable (exported by `run.sh`) to select the correct URL.
- **LOG_DIR ignored**: State and log files were written to `/app/logs/` inside the
  container instead of `/share/forex_trader/logs` (the persistent path set by `run.sh`),
  causing state loss on every container restart. Config now reads `LOG_DIR` from
  the environment.

---

## v1.6.6 (2026-05-08)

### Fixed
- Docker layer cache was not being busted on version bumps, causing HA to run
  stale Python files even after updating the add-on. Added `ARG ADDON_VERSION`
  to the Dockerfile immediately before `COPY trader/`, which forces Docker to
  rebuild all subsequent layers on every version change.

---

## v1.6.5 (2026-05-07)

### Fixed
- Added `VERSION` constant to `monitor.py` to ensure the file is always
  changed on a release, giving Docker a reliable signal to invalidate the
  cached `trader/` layer. Also logs `monitor.VERSION` at daemon startup for
  easier version verification in HA logs.

---

## v1.6.4 (2026-05-07)

### Fixed
- Re-applied the `_handle_close` / `instrument_key` fix from v1.5.4 after
  sync drift during the v1.6.0 MQTT work silently reverted `monitor.py` to
  the pre-fix version.

---

## v1.6.3 (2026-05-07)

### Changed
- Merged `mqtt_publisher` module into the root `trader.py` to eliminate the
  sync-drift risk that caused the v1.6.4 regression. Resolved outstanding
  file-sync inconsistencies between `trader/` and the add-on directory.

---

## v1.6.2 (2026-05-06)

### Fixed
- Corrected `panel_icon` in `config.yaml`: replaced `mdi:chart-candlestick`
  (not a valid MDI icon) with `mdi:chart-line` so the sidebar icon renders
  correctly in HA.

---

## v1.6.1 (2026-05-06)

### Fixed
- MQTT status topic was not published on daemon startup, leaving HA sensors
  in an unknown state until the first scan cycle completed.

---

## v1.6.0 (2026-05-06)

### Added
- MQTT publishing for Home Assistant sensors: account balance/NAV and
  per-instrument status are now pushed to the broker on startup and after
  every state change, enabling live HA dashboard cards and automations.

---

## v1.5.4 (2026-05-06)

### Fixed
- Broker-closed trades (SL hit, server-side TP) now log and notify correctly.
  `_handle_close` was missing the `instrument_key` argument when called from
  the broker-closed branch in `monitor.py`, causing a `TypeError` and repeated
  error alerts any time the broker closed a position externally.

---

## v1.5.3 (2026-05-03)

### Changed
- **GBP/USD** now filters signals by **Donchian trend direction**: only longs in uptrend, only shorts in downtrend (N=120 4H bars ≈ 1 month lookback)
  - 2-year backtest: win rate 57%→64%, expectancy +0.00204→+0.00301 pts/trade, max drawdown cut 84% (-0.027→-0.004)
  - Trend direction derived from 4H pivot source candles already fetched — no extra API calls

### Research (backtester only — no live changes)
- **Donchian channel breakout** tested as a standalone trend strategy on GBP/JPY, USD/JPY, EUR/USD, USD/CAD (daily bars, N=20/55, channel/ATR exits): almost all negative across 2yr window. 2025 was dominated by failed breakouts. Standalone trend-following rejected.
- **ADX filter on Donchian breakout** tested (ADX≥20, ADX≥25 at entry): no consistent improvement — ADX was already elevated at entry for many losing trades. Regime was the problem, not signal quality.
- **Donchian trend as mean-reversion filter** tested on all live pairs: positive on GBP/USD (deployed), neutral on USD/JPY, harmful on EUR/USD (cuts too many good signals), no effect on GBP/JPY (pair is weak regardless).

---

## v1.5.2 (2026-05-03)

### Added
- **USD/CAD** as a 6th live instrument using **4H pivot levels**
  - 2-year backtest: 28 filtered signals, 60.7% win rate, +0.00323 pts/trade expectancy, max DD -0.011
  - **Notch filter**: rejects 40–51 pip range (dead zone, 29% win unfiltered); keeps tight/medium (<40 pips) and very wide (>51 pips) which both carry positive edge
  - Added `notch_range_lo` / `notch_range_hi` filter support to `filters.py`

### Research (backtester only — no live changes)
- **USD/CHF** tested (2yr, 4H pivots): best bucket 38% win, +0.00104 avg. Weak edge across all range buckets — tighter-ranging safe-haven pair, strategy doesn't fit. Rejected.
- **USD/CAD weekly pivots** tested: 0% win rate across all 22 signals. Weekly extensions on CAD trend rather than revert. Not pursued.

---

## v1.5.1 (2026-05-03)

### Research (backtester only — no live changes)
- **AUD/JPY** tested (2yr, 4H pivots): near-zero expectancy (−0.030 pts/trade),
  unstable range-bucket pattern across periods. Not added to live scanner.
- **GBP/USD weekly pivots** tested (2yr, R2 entry): 16% win rate, −0.010 pts/trade.
  Weekly extensions are trend continuations, not mean-reversion setups. Not pursued.
- Added `weekly` granularity support to OANDA fetcher for future pair testing.
- Added `AUD/JPY` to OANDA instrument map (backtester only).

---

## v1.5.0 (2026-05-03)

### Added
- **EUR/JPY** as a 5th instrument using **4H pivot levels**
  - 1-year backtest: 50 filtered signals, 48% win rate, +0.107 pts/trade expectancy
  - 50-pip minimum range threshold calibrated from range-bucket analysis
  - Tokyo + London + NY session coverage (ECB/BoJ divergence driver)
  - `eurjpy_enabled` and `eurjpy_units` add-on configuration options

### Fixed
- `USDJPY_ENABLED` and `USDJPY_UNITS` were not exported in `run.sh`, meaning
  the HA UI toggle and units field had no effect (USDJPY always ran at default
  sizing). Now correctly wired.

---

## v1.4.0 (2026-05-02)

### Added
- **USD/JPY** as a 4th instrument using **daily pivot levels** (not 4H)
  - 3-year backtest: 20 filtered signals, 85% win rate, +164 pips/trade expectancy
  - Tokyo session coverage added (00:00–09:00 UTC) alongside London + NY
  - 50-pip minimum range threshold calibrated from range-bucket analysis
- `usdjpy_enabled` and `usdjpy_units` add-on configuration options

### Fixed
- Transient OANDA network errors (SSL drops, read timeouts, connection resets)
  are now silently retried with 5 → 15 → 30s back-off inside the API client.
  Previously these logged a full traceback and sent an email alert for what
  are routine practice-API blips.

---

## v1.3.0 (2026-04-29)

### Fixed
- OANDA 5xx responses (500, 502, 503, 504) are retried automatically with
  5 → 15 → 30s back-off before raising an error.

---

## v1.2.0

### Added
- **GBP/JPY** as a 3rd instrument (86-pip min range threshold, ~54% win rate)
- `gbpjpy_enabled` and `gbpjpy_units` add-on configuration options

### Removed
- Gold (XAU/USD) configuration options — negative expectancy confirmed across
  all range buckets; instrument remains disabled in code

---

## v1.1.0

### Changed
- **Wick-based entry detection** replaces two-candle close-based approach.
  A signal fires when an M15 candle wicks to R8/S0 and closes back inside
  in the same candle. Fixes a false-signal bug at 4H candle boundaries.
- Minimum range threshold recalibrated to **41 pips** (0.0041) from
  range-bucket analysis showing win rate flips positive above this level.

### Removed
- Gold (XAU/USD) disabled — backtesting shows negative expectancy across
  all range buckets with 4H pivot levels.

---

## v1.0.2

### Fixed
- Unbuffered stdout for reliable log streaming in HA add-on environment
- Clearer scan cycle log lines showing sleep target and instrument statuses

---

## v1.0.1

### Fixed
- `sys.path` priority bug: trader `config.py` was being shadowed by the
  backtester `config.py` when both directories were on the path.

---

## v1.0.0

Initial release. GBP/USD and EUR/USD with 4H pivot mean-reversion strategy,
session filter (London + NY), linear regression channel filter, and
Fibonacci confluence filter.
