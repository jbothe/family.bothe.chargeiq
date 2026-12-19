# ChargeIQ — Homey Pro EV charging app

Self-contained Homey Pro app (SDK v3, TypeScript, CommonJS output) that is the **OCPP 1.6J
Central System** for one **Wallbox Pulsar Max** (single-phase, 230 V, 6–32 A) and orchestrates
charging across three derived modes, plus a live power-flow dashboard widget. App id
`family.bothe.chargeiq`, compatibility `>=12.13.0` (the floor for `target_power`/`target_power_mode`),
platform `local`.

**Single-charger by design (for now).** The OCPP/control layers are per-identity and would run
several chargers, but the shared electrical limits (household grid cap, charger-circuit cap, solar
surplus) are enforced per-controller with no cross-charger coordination, so pairing is capped at one
device (`lib/pairing.ts` → `resolvePairList`, enforced in `drivers/charger/driver.ts`'s `list_devices`
pair handler). The app→widget→schedule glue also assumes `devices[0]`. See `docs/MULTI_DEVICE.md` for
the full gap analysis and what lifting the cap would require — don't add a second driver/device path
without reading it.

**Pairing waits for the charger.** Saving the OCPP URL restarts a Wallbox, so the user presses
Continue while it is still booting; `list_devices` answering at once gave Homey's "No devices found"
on every fresh install. It now awaits `waitForChargePoint()` (`lib/pairing.ts`, up to `PAIR_WAIT_MS`,
5 min, ended early by the pair session's `disconnect`), and the start view polls `getChargerStatus`
(`CentralSystem.connectedIdentities()`) to show "Waiting for your charger…" / "Charger connected".

## Commands
- `npm run build` — `tsc` → `.homeybuild/` (the run/publish output).
- `npm test` — `tsc && node --test .homeybuild/test/*.test.js` (node:test; no framework dep).
- `npm run lint` — `eslint --ext .js,.ts .`; must be 0 problems, not just 0 errors (fix warnings too,
  don't suppress).
- `homey app validate --level publish` — must pass (only the expected `homey:manager:api`
  review notice is allowed). Also run `--level debug` for quick checks.
- `homey app validate --level verified` — must pass; **this is the level CI runs** (see CI below).
  It checks strictly more than `publish` (it caught the missing `support`/`source` URLs and an
  untitled Flow card argument), and reports one error per run, so expect to re-run it after
  touching manifests.
- `homey app run` — run on the user's Homey (LAN). This is the only real integration env.
- Do **not** hand-edit `app.json` — it is generated from `.homeycompose/`. Edit compose files.
- Before **any** commit: build, test, and lint must all be clean, and `homey app validate --level
  verified` must pass. Run all four - a green `npm test` does not imply lint is clean or vice versa.

## CI (`.github/workflows/`)
Modelled on `family.bothe.dexcom`'s workflows - its CLAUDE.md has the history behind them.

**Every `athombv/*` step that compiles the app needs `actions/setup-node` + `npm ci` before it.**
Those actions run `npx tsc --showConfig`, and `tsconfig.json` extends `@tsconfig/node16` from
`node_modules`. Without an install the `extends` can't resolve, and the action fails with the
misleading "Tsconfig validation failed". Don't "simplify" those install steps away.
- `homey-app-validate.yml` - every push and PR: `npm ci`, `npm run lint`, `npm test`, then Athom's
  validate action at **`level: verified`** - the same gate as dexcom, and what the App Store
  requires.
- `homey-app-version.yml` - manual dispatch: bumps the Homey manifests and `.homeychangelog.json` (so
  the changelog is maintained through this workflow), runs `npm version` to keep `package.json` in
  step, and opens a `release/v<version>` PR. `main` isn't protected, so the PR is there for review,
  not as a required gate. A PR opened with `GITHUB_TOKEN` triggers no workflows, so it dispatches
  validation on the branch itself. **Needs "Allow GitHub Actions to create and approve pull
  requests"** (Settings → Actions → General), which is off.
- `homey-app-release.yml` - when a `release/v*` PR from this repo merges into the default branch:
  tags the merge commit `v<version>` (read from `.homeycompose/app.json`) and creates the GitHub
  release.
- `homey-app-publish.yml` - manual dispatch; needs a `HOMEY_PAT` repo secret, which doesn't exist yet.

## Architecture
The **App** (`app.ts`) owns the long-lived services and exposes them to the device via
`this.homey.app`:
- `lib/ocpp/CentralSystem.ts` — wraps the `ocpp-rpc` `RPCServer` (strictMode), one `ChargePoint`
  per OCPP identity. `ChargePoint.ts` holds inbound handlers + outbound command wrappers and
  survives reconnects (swap the underlying client via `attach`). `types.ts` has message shapes
  and the `parseMeterValues` → W/A/V/kWh helper. `ChargePoint` also owns the **liveness
  watchdog** — see the OCPP connectivity section below.
  `leanValidators.ts` **must be called before the `ocpp-rpc` require** in `CentralSystem.ts`
  (it is, on the line above it) and owns `OCPP_SUBPROTOCOL`, the one protocol the `RPCServer`
  advertises. `ocpp-rpc`'s `lib/standard-validators` eagerly builds Ajv validators for
  ocpp1.6 **and 2.0.1 and 2.1** at require time, from the top of its own `server.js`, with no
  option to narrow it (`strictModeValidators` only *adds*) — ~1.5MB of schema JSON parsed into
  retained object graphs for protocols this app can never negotiate. Seeding `require.cache`
  with a 1.6-only list is the only lever, since the offending require runs before any option
  could be passed. Measured on the compiled app (3 runs, ±0.5MB): **89.6 → 74.5MB RSS,
  13.93 → 11.87MB heap** — the largest single line item in this app's footprint, and Homey
  reports RSS. Full ocpp1.6 schema validation is untouched. Going further is not possible:
  with an empty list `RPCServer` throws `Missing strictMode validator for subprotocol
  'ocpp1.6'` at construction, so dropping Ajv would mean hand-rolling OCPP validation. It
  reaches into `ocpp-rpc`'s internal file layout, so it fails soft (ocpp-rpc just loads
  normally) and `test/lean-validators.test.ts` asserts it actually took effect — that test
  is what turns an ocpp-rpc upgrade moving those paths into a visible failure rather than a
  silently surrendered 15MB. **Don't "simplify" the ordering, the constant, or that test.**
- `lib/solar/SolarFeed.ts` — reads the user's SolarEdge app (`bothe.family.solaredge`) over the
  HomeyAPI: `measure_power` on inverter/meter/battery + `measure_battery` SoC. Emits a merged
  `SolarSample`; **house load is derived** (`pv + gridSigned − batterySigned`). Best-effort —
  the charger still works without it. See `memory/solaredge-feed-contract.md`.
  **Discovery is not one-shot.** A `RESCAN_INTERVAL_MS` (5 min) timer calls `checkAndRecover()`,
  which rebuilds the subscriptions when the feed looks dead — nothing useful discovered, or nothing
  received for `FEED_SILENT_MS` (30 min, deliberately generous since Homey only fires a capability
  listener on an actual *change*, so a healthy feed can legitimately be quiet). It's armed
  *before* the first discovery, so a discovery that fails outright (HomeyAPI not up, SolarEdge app
  still starting) is retried instead of being the only attempt — previously either of those left
  solar mode silently dead for the app's whole lifetime, since `discover()` ran once from `start()`
  and nothing ever re-looked. `discover()` rebuilds `present` from what it actually finds, but only
  *after* `getDevices()` succeeds, so a failed rescan doesn't blank known-good state.
  `checkAndRecover(now?)` is public purely so tests can drive it without waiting on real time.
  **The emit debounce (`SAMPLE_DEBOUNCE_MS`, 1s) is capped by `SAMPLE_MAX_WAIT_MS` (5s)** — reset on
  every update, but never held past the ceiling. Without it a feed updating faster than the window
  starves the emit forever: not late samples, *none*, and none of the safety nets catch it, since
  `lastUpdateAt` is stamped by the very updates doing the starving so `checkAndRecover()` sees a
  healthy feed, while `ChargeController` loses both hard caps after `solarStaleMs` (60s). The delay
  calc is the pure `debounceDelay()` so the ceiling is testable without a clock seam.
- Widget state is **pushed** to the widget via `this.homey.api.realtime('powerflow', …)` every
  10 s (`startWidgetBroadcast`). This is the widget's ongoing data channel. Immediate first paint
  on load goes through a **widget-scoped** pull endpoint (`widgets/power-flow/api.js`'s
  `getState`, declared in `widget.compose.json`'s own `api` block, calling `homey.app
  .getWidgetState()` — the same merged state the broadcast sends), not the app-level `api.ts`. See
  the Widget section below for the routing details.

`drivers/charger/` — an `evcharger`-class device. `device.ts` is a thin adapter: it implements
`ControllerHost` and forwards capability-listener/Flow calls to the controller.

`lib/control/ChargeController.ts` — the brain (one per charger). Binds to the `ChargePoint`,
mirrors OCPP state onto capabilities, and each tick resolves a **derived mode**. The 15s timer
(`TICK_MS`) is a backstop, not a fixed-schedule poll: every `tick()` (from any trigger) reschedules
it another 15s out via `scheduleNextTick()`, so it only actually fires if nothing else has ticked in
that window - "at least once every 15s", not "every 15s regardless". 15s (not 10s) is deliberately
offset from SolarEdge's ~10s report cadence so the backstop and solar-driven ticks don't routinely
land at nearly the same moment.

### Mode is a derived STATE, not user config
Priority **Manual > Scheduled > Solar > Idle**, recomputed every tick:
- **Manual** — a *manual latch* is set. Any hands-on action sets it: `evcharger_charging` toggle,
  `target_power` slider, picking `Manual` (`homey`) in `target_power_mode`, Homey Energy's own *Set
  target power* card, or Flow start/stop/set-current (`on`/amps → charge, `off` → off).
  Persisted in device store; cleared **only** when a schedule window *starts* (rising edge) or the
  charger is *unplugged→replugged* (OCPP `Available` → plugged edge, where `Available` lasted at least
  `IDLE_RECONCILE_DELAY_MS` - see the reconnect-blip bullet under Key invariants).
- **Scheduled** — no latch and inside a `Scheduler` window (schedule beats solar). A window's
  `currentA` is blank (= `maxAmps`), `0`, or 6–32A. **`0` is a pause, not the 6A minimum** —
  `scheduleOrMax()` returns it before `clampAmps()` can raise it — so a 0A window on its own is
  "don't charge during these hours", and with boost or `solarToCar` it is a floor of nothing.
- **Solar** — default outside schedules with no latch, when the `solarEnabled` device setting
  (default on) is true; follows excess via `SolarLoop`.
- **Idle** — no latch, not in a schedule window, and `solarEnabled` is false. Holds at 0A, same as
  a paused Solar session, but labelled honestly rather than as `solar` when nothing is actually
  being tracked. **`solarEnabled:false` only gates mode resolution** — `onSolarSample()`/`SolarLoop`
  keep running regardless, so `measure_solar_surplus`, the household cap, and the charger-circuit cap
  all stay live and re-enabling takes effect on the very next tick, not just the next solar sample.

The **household grid-import cap** is configured in amps, not watts, since main breakers/fuses are
amp-rated in practice: `maxHouseholdA` (per-phase main fuse rating, default 63A) and
`householdPhases` (the *household's own* supply phase count, default 1 - independent of the
charger's own `phases` setting, since a single-phase charger on a 3-phase household connection is
common). `refreshConfig()` derives the actual Watts ceiling used everywhere downstream
(`householdCapAmps()`, `getDiagnostics().limits.gridMaxW`, the `[decision:...]` log) as
`maxHouseholdA * voltage * householdPhases` into `ControllerConfig.maxHouseholdW` - only that
derived field is read internally; `maxHouseholdW` is no longer itself a settings id. Applies on top
in every mode.
The derived mode is published on Homey's `target_power_mode` (see *Homey Energy* below), with
Manual as Homey's `homey` id and the rest as `scheduled`/`solar`/`idle`. `getModeInfo()` →
`{mode, detail}` drives the widget's `Mode: X · detail` line.

The **charger-circuit cap** (`sharedCircuitA`/`sharedCircuitBufferA` in code and store, both default
0/disabled; labelled "Charger circuit rating/buffer" in the settings UI) is a second, independent
hard ceiling for the charger's own circuit/breaker when it's rated lower than the rest of the house
— whether dedicated to the charger alone (e.g. a standalone 32A breaker) or shared with other
equipment (e.g. a home battery inverter on the same breaker as the charger) — `sharedCircuitA + pv −
battery − buffer` (amps), reading live `pvW`/`batteryW` off the solar feed. Whether pv and battery
actually factor in is per-component config, not assumed: `sharedCircuitIncludeSolar`/
`sharedCircuitIncludeBattery` (both default **false**) opt each term in independently, since this
circuit doesn't necessarily involve solar or a battery at all. If **both** are off, the cap
collapses to a plain static `sharedCircuitA − buffer` with no dependency on the solar feed
whatsoever — no staleness gate either, so it works for a circuit with no solar/battery integration
at all (see `sharedCircuitCapAmps()`). It applies in every mode alongside the household cap. A
schedule window can opt in to **boosting** above its `currentA` up to this cap via
`ScheduleWindow.boostToCap` — `currentA` becomes a floor, not a fixed target, so solar (or the
battery simply not charging as hard as assumed) can push the current higher. Battery **discharge**
is deliberately excluded from the boost calc (`ChargeController.scheduledAmpsDetail`) even though it
legitimately raises the safety-cap ceiling — the home battery must never fund extra EV current
beyond the configured floor, only genuine spare circuit capacity may. This discharge-blocks-boost
rule itself only applies when `sharedCircuitIncludeBattery` is on — otherwise the battery isn't part
of this circuit and its state has no bearing on it.

**Excess solar to car** (`ScheduleWindow.solarToCar`) is the other per-window top-up: the window's
target becomes `max(floor, solar target)` (`scheduledTargetDetail()`, wrapping
`scheduledAmpsDetail()`). While such a window is active, `onSolarSample()` passes
`countBatteryCharge` to `SolarLoop`, which adds the battery's *charging* power back into
`availableW` — i.e. surplus becomes PV minus the house's own load, whatever the battery is doing
with it. Outside those windows solar stays **battery-first**: the battery soaks up PV and holds the
grid at zero, so the car only ever sees what the battery can't absorb. It works because SolarEdge's
battery yields: confirmed on hardware that a car drawing 1832W moved the battery from about +1010W to
−820W with the grid flat at 0W. Discharge is still subtracted in both modes, so the battery never
funds the car here. **Confirmed on hardware 2026-10-12:** a 06:00–11:00 window started the car at 6A
once PV beat the house by 1570W (most of it going into the battery), and paused it again under
cloud. The pause only comes after `minOnMs` (180s), and for the rest of that dwell the battery
covers the car (up to ~850W, roughly 40Wh across the morning). That's accepted: before a free
window, that battery energy costs nothing to replace. Intended use is a `0A` window before a
free-power window (e.g. 06:00–11:00):
that morning PV would have charged the battery, and the free window refills it at no cost anyway. A
stale feed resets the loop (the tick fail-safe covers these windows as well as Solar mode), which
drops the window back to its floor. `getModeInfo()` reports `boostActive` and `solarToCarActive`
for whichever of the two actually set the target: it's the higher one, so at most one is true,
and solar only counts when it *exceeds* the floor/boost result.

### Homey Energy (EV charger contract)
Follows https://apps.developer.homey.app/the-basics/devices/energy#ev-chargers-1. **Without the
driver's `energy: { evCharger: true }` block the device never appears in Energy at all**, whatever
its class - that was the original gap. `meterPowerImportedCapability` is `meter_power` (the OCPP
cumulative register); `meter_power.session` is non-cumulative and must never be that one.
- **Only Homey's own capability ids**, no app-level redefinitions. `evcharger_charging` used to be
  shadowed by a custom capability of the same id, which hides it from Energy's EV charger handling and
  its system Flow cards. Don't reintroduce a `.homeycompose/capabilities/` file named after a system
  capability.
- **`target_power` replaced `charge_current_limit`** (W, not A). It is still the *decided* current,
  published by the controller (`publishLimit()`, `amps × voltage × phases`), and like the old slider
  keeps its last positive value across a pause, which is also Homey's convention. Its options
  (`min` 0, `max`, `step` = one amp's watts, `excludeMax` = `minAmps`'s watts) come from
  `targetPowerOptions()` and are synced per device on init and every settings save - **before**
  `refreshConfig()`, which republishes the value at a new voltage/phases and would otherwise be
  rejected by the old range.
- **Dropping a custom capability means re-pairing, not a migration.** Homey can only remove a custom
  capability while its definition is still in the app. Confirmed on hardware: with
  `charge_current_limit`/`charge_mode`'s definitions deleted, `removeCapability('charge_mode')` failed
  `Invalid Capability` (404), and the stale `charge_current_limit` then failed *every*
  `addCapability`, so the device never got `target_power`/`target_power_mode`. As the only user, the
  owner re-paired instead, so `device.ts`'s `ensureCapabilities()` now only adds. Adding a capability
  in place is fine; removing or replacing one needs either the old definition kept in
  `.homeycompose/capabilities/` (out of every driver) for a removal pass, or a re-pair.
- **`target_power_mode` replaced `charge_mode`.** `homey` *is* the manual latch. Any other value
  picked means "hand control back to ChargeIQ", whichever it was - scheduled/solar/idle are derived,
  so the device re-publishes the real one a second after the listener (`republishMode()`), since
  Homey stores the picked value when the listener returns.
- One `registerMultipleCapabilityListener` covers `target_power`, `target_power_mode` and
  `evcharger_charging`, because Homey's *Set target power* card sets all three back to back.
  `resolveEnergyControl()` (pure, `lib/capabilities.ts`) turns a change into resume / charge at N A /
  off / nothing. Watts → amps is floored, as everywhere. **A lone `target_power` never starts a
  charge** (Homey's contract: kept while stopped until an explicit start; the card sends the charging
  flag or the mode alongside when it means to start). On its own it only adjusts or stops a charge
  ChargeIQ is already requesting - `isChargeRequested()`, the decided current, not
  `evcharger_charging`, which reads false whenever the car stops drawing even with a manual charge
  latched. Flagged in review on PR #7: the first version started the car from a lone slider move.
- **Custom Flow cards only where the system ones fall short.** `stop_charging`, `is_charging` and
  `mode_is` were removed as duplicates of the cards Homey generates from `evcharger_charging` (Stop
  charging, Is charging) and `target_power_mode` (mode is). The system *Is charging* reads the
  capability, which is the better signal anyway: the old card used `isCharging()` (a known
  `transactionId`), which is unreliable on this charger. Kept: `start_charging` and
  `set_current_limit` (take amps; the system cards don't, or take watts), `mode_changed` (has a
  `mode` token; the system trigger only has a dropdown), and `resume_automatic` (clearer than
  picking a non-Homey mode).

### OCPP connectivity (offline detection + reporting)
The app is the OCPP *server*, so "is the charger there?" is only ever inferred — nothing polls it.
Three layers, because each covers a failure the others miss:
- **`ChargePoint`'s liveness watchdog.** Every inbound message goes through the `handle()` wrapper
  in `attach()` (register a handler on `client` directly and it silently stops counting as contact)
  which stamps `lastSeenAt` and restarts a `livenessTimeoutMs` countdown — `max(90s, heartbeat × 3)`,
  0 to disable. On expiry it emits `stale` + `disconnect`, drops `this.client` **first**, and only
  then force-terminates the socket. Order matters: a *half-open* socket is exactly the case where the
  close handshake never returns, and `ocpp-rpc`'s own ping/pong is answered by the peer's ws layer,
  so a charge point that has stopped participating in OCPP entirely can still look connected
  indefinitely with no `close` event to learn from. `force: true` skips awaiting pending calls, which
  on a dead link never settle. The existing close listener self-guards on `this.client === client`,
  so a late (or never-arriving) close can't double-fire `disconnect`.
- **`ChargeController`'s link state.** Tri-state on purpose: `online` is `null` until either a bind
  or `STARTUP_GRACE_MS` (120s) resolves it — "we haven't heard yet" is not the claim "it's offline",
  and without the grace window every app restart would report a spurious offline→online round trip
  and fire the Flow trigger for it. `null → true` is therefore silent; `null → false` (grace expired,
  nothing there) and `true → false` both report. `lastSeenAt` is **persisted** (`ocppLastSeenAt`
  store key, written through at most every `LAST_SEEN_PERSIST_MS`, forced on the disconnect edge) so
  an outage spanning an app restart is still measurable — without it a 12-hour-dark charger reads as
  freshly gone. In `bind()`, `setOnline(true)` must run **before** `noteLastSeen()`, or the recovery
  measures the outage against the reconnect it just made and always reports ~0s.
- **Reporting.** `setUnavailable()` on the device, `charger_offline`/`charger_online` Flow triggers
  (+ a `charger_is_online` condition, for "every hour, if offline, notify me"), `online`/`lastSeenAt`
  /`offlineSince` in the widget state, and an `OFFLINE <age>` note on every `[decision:…]` line.

`nettedChargerW()` treats offline-while-last-known-`Charging` as **unknown** (`null`), a fourth
variant of the same don't-guess rule as the three below: the charge point keeps running whatever
profile it was last given, so the car may well still be drawing, and `lastPowerW` is now as old as
the outage. A non-`Charging` last status still nets as a confirmed `0` — conservative, and it keeps a
never-connected charger from disabling every cap permanently.

The widget's own `.stale` dimming is **not** this: it only fires when the *app's* 10s broadcast stops,
which a charger outage doesn't affect at all. That is what let a 12-hour-old `plugged_in` render as a
live `READY` chip. `PF.isOffline()` gates strictly on `online === false` so `null`/absent (grace
window, or an older state payload) never reads as an outage, and offline outranks any cached
`chargingState`; EV power renders `–` (unknown), not the last figure before the charger vanished.

### A resolved target is not an applied one
`[decision:…]` logs what the controller *decided*; two separate things can stop that reaching the
charger, and both now say so on the same line rather than reading like a successful apply:
- `OFFLINE …(not sent)` — no OCPP link (see the connectivity section above).
- `NOT SENT (<reason>)` — connected, but `ensureCharging()` isn't write-eligible. `writeBlockedBecause()`
  mirrors that eligibility test purely to report it. The reason that matters is **`Finishing`**: it is
  in `PLUGGED` but explicitly excluded from `ensureCharging()`'s `plugged`, and `onStatus()`'s
  Finishing branch clears `transactionId`, so `eligible` is false *for as long as the charger sits
  there*. Confirmed on real hardware: a charger restart mid-schedule ended its session with
  `PowerLoss`, the Wallbox parked in `Finishing`, and the app then spent 3m14s resolving 21A → 22A →
  23A — updating `desiredAmps` and the published limit each time — without attempting one write,
  while every log line still read `-> 23A`. Only a physical unplug/replug (`Finishing → Available →
  SuspendedEV`) cleared it, which is the documented Wallbox behaviour, not something the app can
  drive. So the app **reports** it (`needsReplug` → a device warning asking for the replug) rather
  than trying to force its way out. `Available`/"nothing plugged in" is logged the same way but
  deliberately raises **no** warning — that's an ordinary idle state, not something to nag about.
- `refreshWarning()` is the single owner of `setWarning`: a fault outranks the replug prompt, and
  neither can clobber the other. `onStatus()` previously wrote the banner directly on every status,
  which cleared anything set between reports.
- **Writes reconcile against what the charger *accepted*, not against the last decision.**
  `appliedAmps` is the limit the charger last accepted on this link and session; `ensureCharging()`
  writes whenever `writeEligible() && appliedAmps !== target`, every tick, until they match. This
  replaced an edge-triggered design (write when `desiredAmps` *changed* or eligibility was
  *regained*, sampled once per tick) that lost writes three ways, each leaving the charger on an old
  limit while every decision line and the widget chip read the new one: a write fired into a
  reconnect gap was silently dropped by `writeProfile()` and never re-issued; a charger that rejected
  twice was abandoned; and a disconnect/reconnect that fit **between two ticks** (the Wallbox's
  does - seconds, against ticks up to 15s apart, and the disconnect handler doesn't tick) never let
  the controller see eligibility drop at all. Confirmed twice on real hardware: first as a boost
  window resolving 32A across an app restart without one `SetChargingProfile`, then as the widget
  reading a confident `32A` while the car drew ~22A.
  - `forgetApplied()` resets it to unknown on anything that may have invalidated the charger's
    state: **every** `bind()` (fresh or same-ChargePoint - the charger may have rebooted), the
    disconnect edge, and every session change (start/stop, `Finishing`, idle reconciliation - a
    `TxProfile` belongs to the transaction it was sent for). `init()` restores `transactionId` from
    the store, which is why `writeEligible()` also requires a live link.
  - The first write after a reset is **urgent** (`resyncPending`), like a tightening cap: the
    charger is on whatever predates the gap. It's cleared on the *attempt*, not on acceptance, so a
    charger that keeps rejecting falls back to the throttled cadence instead of being hammered.
  - **A resync *pause* waits for real data** (`resyncHoldReason()`). Right after `bind()` the
    decision may rest on nothing: no status, no `MeterValues`, a `SolarLoop` that has never
    evaluated - and in Solar mode or a 0A `solarToCar` window that resolves to 0A. Confirmed on
    hardware 2026-10-17: an app restart sent that 0A urgently to a car charging at 5.8A, the
    Wallbox went `SuspendedEVSE`, and the 6A from the first real solar evaluation 6s later then sat
    behind `writeThrottleMs` - ~20s without charging. So a 0A resync (`appliedAmps` unknown) is
    held until a status has arrived since the bind (not `Available` with a transaction still on
    record - the reconnect blip), and, when the mode follows solar and the charger is plugged in or
    faulted, until one solar evaluation has run on this connection. Holding it keeps
    `resyncPending` set, so the first write based on real data is the urgent one. Never held: a
    positive target (a boost floor goes out at once), a pause forced by a hard cap
    (`pauseFromCap`), and anything after `RESYNC_HOLD_MAX_MS` (60s), so a genuine pause with no
    solar feed at all still lands. That deadline (`resyncSince`) runs from the start of the resync,
    not the latest bind: a link back within 60s of dropping continues it, so a flapping link can't
    hold a pause forever, while a longer outage starts a fresh one. It clears once a write goes out. The decision line shows it as `| charger limit unknown (pause
    held: <reason>)`. The first status after a reconnect ticks even when it repeats the old one,
    since that status is what the hold waits for.
  - One write at a time, keyed by epoch (`inFlightEpoch` vs `appliedEpoch`): a newer request while
    one is outstanding is queued (`rewriteUrgent` carries urgency across), **but a call from a
    superseded epoch never blocks** - a call hanging on a dead socket may not settle until the RPC
    times out, and the resync on the new link is exactly the write that matters. An acceptance from
    a superseded epoch is also never recorded as applied.
  - A **failed** write is never re-issued from its own completion. That was a promise loop with
    nothing to pace it (at `writeThrottleMs` 0 it pegged the CPU and starved every timer - caught by
    the test suite hanging). The next tick picks it up instead, so rejection is retried at most once
    per tick/throttle window. `test/controller.test.ts` pins it with a `{ timeout }` so a recurrence
    fails rather than hangs.
  - `charge_current_applied` ("Accepted Limit", Insights on) publishes `appliedAmps` (null when
    unknown), next to `target_power` (decided, in W) and `measure_current` (drawn) - graphing the
    three is the no-laptop post-mortem for any "stuck below target" report. The `[decision:…]` line
    ends `| charger still at 22A` / `| charger limit unknown` while they differ, and the widget chip
    shows `22A→32A` (see Widget).
  - **Accepted is still not offered.** `charge_current_offered` ("Offered Current", Insights on) is the
    charger's own `Current.Offered` measurand - what it is actually advertising to the car - parsed
    into `Readings.offered`, logged on a ≥0.5A move (`[charger] offering 6A to the car (accepted limit
    32A)`), and nulled on disconnect and at `init()`. Once applied matches the target, a decision line
    with offered below applied ends `| charger offering only 6A`. That is the one number that splits
    "stuck at 6A" between the two sides: offered low is the charger (its own max-current setting,
    load management, or a fault); offered at the limit while `measure_current` is low is the car.
    Hardware case that prompted it: a Wallbox in fault 114 charging at 5.8A against an accepted 32A,
    with no way to tell which side was holding it back short of restarting the app to catch the
    once-per-run unhandled-measurand log.

### `transactionId` has two sources, and the charge point's wins
`ChargePoint`'s `StartTransaction` handler allocates the id and answers the charger **whether or not
a controller is listening** — a device still initialising while the OCPP connection is already up
misses the `startTransaction` event entirely, and nothing persists the id. Confirmed on real
hardware: the app held 48 while the charger's live session was 49, so every `TxProfile` write went to
a transaction that didn't exist and came back `rejected`. `ChargePoint` therefore records what it
handed out (`getLastTransactionId()`, same late-binder rationale as `getLastStatus()`/
`getLastReadings()`), and `bind()` → `adoptTransactionId()` takes it over the stored value. A **null**
on the charge point's side is never adopted — that just means no `StartTransaction` this connection,
which is exactly the restart-onto-a-live-session case the stored id exists for. `onStopTransaction()`
logs any surviving mismatch, and a rejected `TxProfile` now retries once as `TxDefaultProfile`
(no id needed, and already confirmed obeyed on this hardware) instead of waiting for the target to
next move.

### Key invariants / gotchas
- **Amps are always floored** (never rounded up) when converting W→A, in `SolarLoop`, the
  household cap, and `clampAmps` — a target must never exceed available surplus/limit.
- **`SolarLoop`'s `settleMs` is what stabilises the solar loop, not `rampA`.** `availableW` =
  `chargerPowerW − gridSignedW − …` is only correct if both readings are simultaneous; they are not.
  Measured on real hardware 2026-08-14 (six manual step pairs, `test/solar-lag.js`): the SolarEdge
  grid reading lags the OCPP charger reading by **~14s** (up-steps tight at 13.4–14.6s; down-step
  figures are noisier only because the car drops within a single `MeterValues` sample, so the
  crossing quantises to ±10s). Against a stale grid figure the loop counts its own last increase a
  second time as fresh headroom and staircases — a *self-sustained* limit cycle at constant surplus,
  matching the reported 7A→20A→6A→18A with grid import on every up-swing. Simulated against a plant
  calibrated from that measurement, the stability boundary is **~17s of lag** — i.e. ~20% margin at
  the measured value, which is why this shows up intermittently rather than always, and why a
  slower cloud path (or a real ±2A weather wobble, amplified ~6× at 30s of lag) tips it over.
  `settleMs` (45s default, `solarSettleSec`) holds the target after any real move so the next
  decision reads a grid figure that already includes the last one; that makes the effective control
  period exceed the dead time, and holds flat across the whole 8–46s lag range tested.
  Consequences, all load-bearing:
  - **`rampA`'s default is 8, not 3, and lowering it is counterproductive.** Once `settleMs` holds
    the staircase back, `rampA` only bounds how far one spurious reading can move the target. Small
    `rampA` on top of `settleMs` just makes tracking sluggish (6A→20A sunrise: 220s at `rampA` 3 vs
    **70s** at 8 — both perfectly stable; even `rampA` 32 is stable across the range).
  - **Don't lower `writeThrottleMs` to "improve responsiveness".** It is acting as a stabilising
    filter: at the measured 14s lag, setting it to 0 makes the loop swing 5A where it was flat.
  - The lockout gates the **step, not the evaluation** — `availableW` is still computed and returned
    every sample, so `measure_solar_surplus` and the widget stay live at the feed's cadence.
  - It never delays **pausing** (that's `minOnMs`'s job) and never touches the hard caps, which are
    applied downstream in `tick()` and keep their urgent-write bypass.
  - `lastStepAt` is deliberately separate from `lastChangeAt` (which is stamped only on state
    transitions and is load-bearing for the `minOnMs`/`minOffMs` dwell windows), and a step that
    clamps onto the value already held does **not** re-arm it — nothing moved, so there is no effect
    to wait and observe.
  `test/solar-loop.test.ts` pins this with a lagged-feed harness: one test asserts the staircase
  *does* form at `settleMs: 0` (so the regression test can't silently stop testing anything) and
  another that it doesn't at 45s. Still unverified on hardware — see that section below.
- Homey fires `registerCapabilityListener` only for *external* (user/Flow) sets, not for the app's
  own `setCapabilityValue`. That's how manual actions are distinguished from the solar loop's own
  slider updates — rely on it; don't add manual-vs-auto flags.
- **`Device.onSettings()` fires *before* Homey persists the new values** — `this.getSetting(key)`
  during that call still returns the *old* settings, only the callback's `newSettings` argument has
  the fresh ones. `device.ts`'s `onSettings` caches `newSettings` into `pendingSettings` for the
  duration of the `refreshConfig()` call it triggers (`buildHost().getSetting` checks that cache
  first) — without this, any settings change (`sharedCircuitA` included) would silently apply one
  generation late, only taking effect on the *next* settings save or app restart.
- **After a Wallbox factory reset (2026-12-20, fw 6.1.20)** four things changed, all handled in
  `ChargeController`: (1) every profile at **stack level 1** was rejected although the charger reports
  `ChargeProfileMaxStackLevel=1`, while the same profile at **0** was accepted and obeyed at once, so
  `STACK_LEVEL` is now 0. A bare `Rejected` gives no reason, so it was found with a temporary probe
  that sent one-change variants of the profile (startSchedule, Relative, stack level, no
  numberPhases, connector 0, ChargePointMaxProfile) and logged which were accepted - removed after,
  worth rebuilding if a charger ever rejects every profile again; (2) `AuthEnabled` reset to `true`, which
  is the "locked" state (a plug-in waits for RFID/app), so `disableChargerAuth()` sends
  `AuthEnabled=false` once per link, but only after a profile was accepted, since with auth off the car
  draws at plug-in; (3) the first link after a **ChargeIQ** restart is a zombie that answers nothing and
  is replaced by the charger ~100s later, so per-run diagnostics (`dumpChargerConfig()`) only count as
  done on an answer; (4) a first rejection on each link sends `ClearChargingProfile` and retries once,
  for a charger whose one profile slot (`MaxChargingProfilesInstalled=1`) is taken by another id - not
  the cause this time (nothing was installed), kept as a cheap guard. `dumpChargerConfig()` logs the
  whole `GetConfiguration` once per run and on every boot, secrets masked (a Wallbox reports its PUK).
  The reset also re-enabled the UniFi AP bridge fault on the Wallbox's reboot (see memory).
- `SetChargingProfile` uses a **stable** `chargingProfileId`/`stackLevel` so each write replaces the
  last; writes are throttled (`writeThrottleMs`). `TxProfile` while a transaction is live, else
  `TxDefaultProfile`. `limit: 0` = pause (keep the session). **A hard cap (`householdCapAmps()` /
  `sharedCircuitCapAmps()`) getting tighter than it was on the previous tick jumps this throttle** -
  found via a real-hardware log where the charger-circuit cap tightened twice in ~20s as a home
  battery ramped its charge rate, but the flat 15s-per-write throttle left the charger running under
  the previous, now-too-high limit for several seconds each time (confirmed: 22.5A actually flowing
  ~9.5s after the true cap had already dropped to 16A). `tick()` tracks each cap's own value
  tick-over-tick (`lastHouseholdCapAmps`/`lastSharedCircuitCapAmps`) - regardless of which code path
  ends up applying it, including the schedule boost-to-cap in `scheduledAmpsDetail()`, which uses the
  same `sharedCircuitCapAmps()` internally - and `ensureCharging()` only treats the resulting write as
  urgent (bypass/preempt any pending throttled write) when that tightening also means less current
  than was previously requested (`target < this.desiredAmps`). Routine decreases with no cap
  involved - `SolarLoop` backing off on lower surplus, a schedule's own floor stepping down, a manual
  amps decrease - are deliberately **not** urgent and stay on the normal throttled cadence; only a
  hard safety ceiling actually shrinking justifies skipping it.
- **A charge point can be genuinely mid-session without ever granting a `transactionId`** - confirmed
  on real hardware: a Wallbox already `Charging` (e.g. across an app restart) rejects a redundant
  `RemoteStartTransaction` outright and never sends `StartTransaction`, so waiting for one can leave
  `transactionId` null forever. `ensureCharging()` therefore writes via `TxDefaultProfile` (no
  `transactionId`) whenever the charger's own reported status is plugged-in (not just `TxProfile` when
  a transaction id happens to be known), and only attempts `RemoteStartTransaction` while `Preparing`
  (genuinely awaiting one) - not once already `Charging`/`SuspendedEV`/`SuspendedEVSE`. Whether a
  write goes out at all is reconciled against the limit the charger last accepted - see "Writes
  reconcile" above. `isCharging()` (`transactionId != null`) is **not** a reliable "is power
  actually flowing" signal for this reason - `ChargeController.isDeliveringPower()` (`Charging`, or
  a suspended status with fresh metered draw - see the `SuspendedEV` bullet below) is used instead
  everywhere `chargerPowerW`/`lastPowerW` needs netting out (solar
  surplus calc, household cap) - otherwise the charger's own draw reads as 0 forever in exactly the
  same stuck-transactionId scenario, making household-cap headroom look far tighter than reality.
  **`lastPowerW` itself defaults to `null` ("no `MeterValues` yet this connection"), not `0`** - found
  via a real restart-onto-an-already-charging-session log: a fresh `ChargePoint` instance has no
  cached reading to replay on `bind()`, so for the few real seconds until the triggered-`MeterValues`
  round trip returns, `isDeliveringPower()` can be `true` with no reading yet at all. Netting that gap
  as `0` (confirmed-zero) rather than unknown makes the exact same "charger's draw reads as 0" mistake
  the paragraph above describes, just via a different path - `nettedChargerW()` returns `null` for
  this genuinely-unknown case, and both call sites treat `null` as "don't guess": `householdCapAmps()`
  returns `null` (cap unavailable, trust the configured ceiling - the existing convention for stale
  data) and `onSolarSample()` skips that sample's surplus evaluation entirely (leaving
  `solarTargetAmps`/`measure_solar_surplus` as they were) rather than crediting/debiting an unknown
  amount - both self-resolve within moments once a real reading lands. **The same "don't guess" gap
  exists one layer earlier too: `lastStatusValue === null`** (no `StatusNotification` received *at
  all* yet this connection, e.g. immediately after an app restart before OCPP has even reconnected -
  confirmed to lag SolarFeed's first sample by several more seconds on real hardware) **also isn't
  the same as confirmed-not-charging**, since `isDeliveringPower()` (`lastStatusValue === 'Charging'`)
  evaluates `false` for null exactly like it does for a genuine non-charging status. This one bit even
  though nothing could be written to a still-disconnected charger during that window: the wrongly-low
  `desiredAmps` it computes gets recorded regardless, and if it doesn't happen to change again once
  the connection *does* come up, `ensureCharging()`'s change-triggered write never fires to correct
  it - so a stale wrong pause from before `bind()` can end up being exactly what a newly-connected,
  already-charging session sees applied (it did, on 2026-10-17 - the bind resync sent it urgently;
  `resyncHoldReason()` under "Writes reconcile" now holds such a pause until real data backs it).
  `nettedChargerW()` treats `lastStatusValue == null` as
  unknown too, but **only when a `transactionId` is already known** (persisted from store at
  `init()` - the actual signal a session may be live) - without one, a null status is trusted as "no
  session, nothing to net out" (confirmed `0`), since a charger that's simply never connected
  otherwise leaves every solar/household calc permanently unavailable for no reason. **A third
  variant of the same gap: a single, *confirmed* `Available` report right after reconnect isn't
  reliable either** - this is the identical transient-`Available`-on-reconnect quirk described two
  bullets down (`onStatus()` already debounces it via `IDLE_RECONCILE_DELAY_MS` before trusting it to
  end a still-tracked transaction), just not previously applied to the power-netting side too.
  Confirmed on real hardware: a lone `Available` flipped back to `Charging` ~1.3s later, but in that
  window `nettedChargerW()` still trusted it as confirmed-`0`, driving a real (accepted)
  artificially-low `SetChargingProfile` write - and because *recovering* from a too-tight cap is a
  plain increase, not a cap tightening, it wasn't eligible for the urgent-write bypass either, so the
  wrong value sat in effect for a full `writeThrottleMs` (confirmed: correction landed exactly
  15.006s later) before self-correcting. `nettedChargerW()` now treats `lastStatusValue === 'Available'`
  as unknown too, but again only while `transactionId` is still on record (not yet reconciled away) -
  once `applyIdleReconciliation()` actually clears it (or there was never a transaction to begin
  with), a subsequent `Available` nets as a normal confirmed `0` rather than being stuck "unavailable"
  forever.
- **A Wallbox can report `SuspendedEV` - or `Faulted` - while delivering power** - confirmed on hardware after a
  replug: 7 kW / 31.6A for minutes with no `Charging` report at all. Trusting the status alone netted
  the car's own draw as 0, so the household cap counted it as house load (trimming 32A to 31A with the
  real house at ~300W) and the widget chip read `READY`. In `SuspendedEV`/`SuspendedEVSE`,
  `isDeliveringPower()` lets the meter decide, but only a reading taken *since the status changed*
  (`meteredSinceStatus`) and above `DELIVERING_MIN_W` (100W). The since-the-change rule is
  load-bearing: at a genuine `Charging → SuspendedEV` the last reading is still the full charging
  draw, and counting it would overstate the car's draw - the unsafe direction, letting the cap allow
  more than the house has. A flag rather than timestamps, because a status and a reading can land in
  the same millisecond. `onMeterValues()` also corrects `evcharger_charging_state` and
  `evcharger_charging` from it; the `started`/`paused` Flow events still follow the reported status.
  `Faulted` is in the same `METER_DECIDES` list: a Wallbox went `Charging → Faulted (OtherError)`,
  then started a transaction and charged at 1.4 kW for minutes without another status report. The
  fault banner and `alarm_generic` stay up regardless - delivering power doesn't clear a fault.
  `writeBlockedBecause()` names it as `Faulted (<detail>)`, not "nothing plugged in".
- **A fault's useful number is the vendor code, not the OCPP one.** Wallbox reports nearly
  everything as `errorCode: OtherError`; the code its own app shows (e.g. 114) rides in
  `vendorErrorCode`. `statusDetail()` folds `errorCode`, `vendorErrorCode` (+`vendorId`) and `info`
  into one string used by the `[charger] status` log, the `Charger fault: …` banner and the
  `charger_fault` Flow token. The status line is also logged when only that detail changes under an
  unchanged status (`prevStatusDetail`), since a charger can stay `Faulted` while its reason moves;
  the Flow trigger still fires only on entering `Faulted`.
- **The controller never issues `RemoteStopTransaction`.** Every "don't charge" decision (manual
  off, no schedule/solar target, stale solar feed, disconnected latch) resolves to `amps: 0` (pause)
  in `ChargeController.resolve()`/`tick()`, never a hard stop. The Wallbox holds `Finishing` until a
  physical unplug/replug once a transaction actually ends, which would strand charging until someone
  walks out to the car — not worth it for any in-app reason. `SolarLoop`'s `target: null` (never
  started) and `target: 0` (paused) are both treated identically as "hold at 0A" by the controller.
- **A Wallbox Pulsar Max can report a transient `Available` on OCPP reconnect** (e.g. after an app
  restart) even while a vehicle is still plugged in and actively charging, flipping back to the real
  status (`Charging`) within well under a second - confirmed on real hardware (~600ms gap). Treating
  a single `Available` as authoritative would wipe a still-live `transactionId`, permanently blocking
  `SetChargingProfile` (only sent while `transactionId != null`) - the app would then only be able to
  retry `RemoteStartTransaction`, which a charger already mid-session may just accept as a no-op
  without ever sending a fresh `StartTransaction`, leaving the current stuck forever. `onStatus()`
  debounces the transaction-reconciliation side of an `Available` report by `IDLE_RECONCILE_DELAY_MS`
  (5s), cancelling it if a plugged status supersedes it first. `prevPlugged` itself still flips
  immediately (the plug-in edge, `onVehicleConnected`), but what a *replug* clears - the manual latch
  and the sag banner - only counts one whose `Available` lasted at least that same 5s
  (`unpluggedAt`). That is measured from the first status ever seen too, not only from a known
  plugged state, because the blip is the first thing a charger reports after an app restart: before
  this, every restart while plugged in silently dropped a manual override (confirmed on hardware,
  `Available` → `SuspendedEV` 50ms apart, logged `manual cleared (fresh plug-in)`). Now it logs
  `[mode] manual kept (Available for 50ms - a reconnect blip, not a replug)`. The `vehicle
  connected`/`disconnected` Flow triggers are **not** gated the same way and still fire on the blip.
- **Homey Pro's underlying OS clock runs in UTC**, independent of the timezone configured in the
  Homey app/mobile UI. Any wall-clock comparison (schedule windows, displayed times) must go through
  `this.homey.clock.getTimezone()` (`ControllerHost.getTimezone()` → `Scheduler.setTimezone()` /
  `fmtTime()`), never `Date`'s own local getters (`getHours()`/`getDay()`/`toLocaleTimeString()`
  without an explicit `timeZone`) — those reflect UTC on-device, not the user's local time.
- Grid sign convention: **import positive / export negative**. Surplus = `chargerPower − gridSigned −
  margin − batteryDischargeW` (see next bullet for the last term).
- Battery sign convention: **charge positive / discharge negative** (matches `SolarEdge` battery
  device). The charger-circuit cap uses this directly (no grid-based proxy), which is *why* the
  schedule-boost feature can gate cleanly on `batteryW < 0` instead of guessing. **`SolarLoop` also
  subtracts battery discharge out of its surplus calc** (`max(0, -batteryW)`, confirmed as a real
  hardware incident: PV alone couldn't cover house load, the battery was discharging to fund an
  apparent export, and standalone Solar mode started charging off it) - the grid meter alone can't
  tell real PV export apart from the battery propping up that same export, so a discharging battery
  would otherwise get mistaken for solar surplus. This is a *continuous* subtraction (genuine export
  on top of a discharging battery still counts), unlike the schedule-boost's binary gate - solar mode
  has no independent floor to fall back on, so zeroing out the entire target over any discharge at
  all would be needlessly conservative there.
- **A quiet solar feed silently un-boosts a schedule window.** Both hard caps go unavailable once
  `solarFeedStale()` (60s, `solarStaleSec`) trips, and an unavailable charger-circuit cap collapses a
  `boostToCap` window back onto its `currentA` floor. `SolarFeed`'s own recovery only reacts after
  `FEED_SILENT_MS` (30 min), and `tick()`'s "Solar feed stale; failing safe" log only covers solar
  being the *active* mode - so inside a schedule window a dying feed was otherwise invisible.
  Confirmed in the field: the user's SolarEdge app wedged holding a **three-day-old** reading. It
  never stopped answering, so `getDevices()` kept returning plausible values, no capability listener
  ever fired, and the only symptom was a charger refusing to boost above its 12A floor. Three things
  now report it, all off one owner:
  `sharedCircuitCapUnavailableReason()` puts the cause (no rating configured / no sample yet / stale
  for how long) on the `[decision:...]` line; `refreshSolarFeedHealth()` logs the transition in both
  directions and drives a **device warning banner** via `refreshWarning()` (ranked below a fault and
  the replug prompt - both are about the charger itself); and `getDiagnostics().solarFeed` carries
  `{stale, ageMs}` through to the widget.
- **Reporting staleness and gating on it are two different thresholds.** `solarStaleMs` (60s) is a
  *control* gate - dropping the caps for a minute is a cheap, self-correcting fail-safe.
  `SOLAR_FEED_REPORT_MS` (5 min) is what the user is told, because a banner is a claim to a person
  and one that flaps every few minutes over ordinary gaps is noise they learn to ignore. The banner
  text carries **no age** on purpose (`fmtDuration`'s granularity would rewrite it every minute for
  the first hour); the age goes in the log and the widget instead - the same split the OCPP outage
  already uses. A feed that has **never** delivered a sample (`lastSolarSampleAt === 0`) is never
  reported at all: on a Homey with no solar app there is nothing wrong, and nagging about a feed the
  user never had is worse than saying nothing.
- Controller diagnostics log via the **app** logger (`this.homey.app.log`) for a short
  `[ChargeIQApp]` prefix; tags are `[charger]`, `[solar]`, `[decision:<trigger>]`, `[mode]`,
  `[config]` (the full resolved config, logged on every `refreshConfig()` - boot and every settings
  save - to make a settings change's actual effect confirmable rather than assumed), `[schedule]`
  (the same for the schedule, which lives in the device store rather than device settings, so
  `[config]` never shows it - logged at `init()` and on every save, one `describeWindow()` per window).
  `[decision:<trigger>]` is logged on **every** `tick()` call, unconditionally (not just on change) -
  one line covering what triggered it (`timer`, `init`, `bind`, `status:<OcppStatus>`, `solar`,
  `manual-toggle`, `manual-current`, `schedule-updated`), the resolved mode and *why*
  (`ChargeController.resolveDetailed`), then both hard caps' effect, then the final amps actually
  sent. This is deliberately more verbose than change-only logging so the log is a self-contained
  trail of every decision, not just the transitions. `tick()` itself is called far more often than
  the 15s backstop timer alone: every solar sample calls it directly, as does every OCPP
  `StatusNotification` that actually **changes** status (a repeat of the same status - e.g. the real
  charger echoing back what `bind()`'s cache replay + `requestFreshState()` already produced - is
  deliberately not treated as new information and does not re-tick).
  The two recurring-report logs are the deliberate exception to that verbosity, because they repeat
  for the lifetime of the app rather than per decision: `[charger] power=…` only logs on a >=100W
  move (`loggedPowerW`), and `[solar] …` is deduped on a rounded-to-50W fingerprint of its own
  fields plus `SolarLoop`'s state (`loggedSolar`). Both were briefly unthrottled under a `TEMP
  debugging` marker while the OCPP/solar paths were being confirmed on hardware; that's done, and
  the throttles are back. `SolarFeed`'s per-role `[solar] raw … update` lines existed only for that
  same exercise and are gone entirely - the merged `[solar]` line covers it.
- **Voltage sag is diagnosed, never acted on.** `lib/control/VoltageMonitor.ts` (pure, clock-free)
  is fed every `MeterValues` with both `Voltage` and `Current.Import`, stamped with `appliedAmps`.
  It exists because a Tesla cut itself from 31.6A to exactly 23.7A (75%) with "unexpected voltage
  drop" while the charger limit held at 32A - the car's own protection, which the app can't see or
  override, and which points at wiring the user needs numbers for. Two measurements, because each
  misses what the other catches: **sag against a no-load reference** (the last reading under
  `NO_LOAD_MAX_A`, which is what the car itself watches, but it includes the network and every
  other house load that moved meanwhile, and goes stale as grid voltage drifts through the day -
  past `REFERENCE_MAX_AGE_MS` it's logged as "too old to trust" and never counts toward the
  alarm), and **step impedance** (-ΔV/ΔI across a ≥`STEP_MIN_A` current change between
  consecutive readings, which mostly isolates the charger's own current path; readings are whole
  volts, so each estimate logs its ±1V/ΔI resolution and the session summary takes a median). A
  step *down* with the accepted limit unchanged and still above the earlier draw is logged as the
  car cutting its own draw. Logging is event-only (step, new session-high sag, alarm, a
  `[voltage] session:` summary on unplug); the running sag rides on the existing
  `[charger] power=` line. The banner (`refreshWarning()`, ranked below fault and replug, above
  the solar feed) latches after `SAG_ALARM_READINGS` consecutive fresh readings ≥ `SAG_ALARM_PCT`
  (5%, the usual installation voltage-drop design limit), carries the figures from the reading
  that tripped it, and clears only on a replug after an unplug lasting at least
  `IDLE_RECONCILE_DELAY_MS`, so the Wallbox's reconnect blip through `Available` doesn't wipe it
  before anyone has seen it. In-memory only: an app restart drops the alarm and the reference.
  **The reference also stops counting once the rest of the house has moved.** Each reading
  carries `otherLoadW` (grid import minus the charger, from the solar feed). Once that has shifted
  more than `OTHER_LOAD_MAX_SHIFT_W` (1.5kW, either direction) since the reference, the reading
  is still logged but no longer counts toward the alarm, just like a stale reference. This is
  needed because the banner tells the user to have the charger circuit checked. Confirmed on
  hardware: at 11:00 a home battery (3.3kW) and the house came on within three minutes of a 239V
  reference and latched a "6.7% sag" that was mostly theirs (step impedance put the car's own
  share near 8V of 16V). The grid figure lags the charger's by ~14s, so `onSolarSample()` pairs it
  with the charger's power from `SOLAR_FEED_LAG_MS` earlier (`chargerPowerAt()`, a 60s history).
  Paired with the power *now*, every charger ramp reads as the house moving the other way by the
  ramp's size, which would suppress exactly the alarms that matter. **But the lag isn't fixed**
  (8s after an unplug the grid had already dropped by the car's 7kW), so a charger power swing over
  500W anywhere from `SOLAR_FEED_LAG_MS + 6s` ago up to now makes `otherLoadW` unknown
  (`chargerPowerSwingW()`), and the confirmed-0 at a stop is recorded in the power history, since
  the charger sends nothing once it stops. Before this, a reference paired across an unplug read the
  house at -6.2kW, and the next session's genuine 5.9% sag was put down to the house "moving
  +9.1kW" and not counted. No solar feed (or a stale one) means `otherLoadW` is null, and unknown
  never blocks the alarm.
  **The charger's own voltage is not always a measurement.** Confirmed on hardware 2026-10-18,
  against the Tesla's meter: at 6A and 32A the Wallbox read within ~3% of the car (237 vs 231V, 225
  vs 218V), but while the car was cutting itself to 23.7A for voltage drop it reported **254-281V**
  against the car's 223V - always exactly `power / current`, so its `Power.Active.Import` was ~1kW
  high too. Current stayed right. A loaded reading more than `IMPLAUSIBLE_RISE_PCT` (3%) above the
  no-load reference is therefore dropped from sag, steps and the session stats (`[voltage] ignoring
  readings: …` once per run, a count in the session summary - which is kept even when every loaded
  reading was implausible, since then the count is the whole finding). Only checkable with a reference;
  without one such a reading still counts. Separately, **the reading `bind()` replays from the
  ChargePoint cache never reaches the voltage monitor or the charger-power history**
  (`onMeterValues(r, replayed)`): it can predate a disconnect or even an unplug, and stamped "now" it
  became one end of a bogus 3.92Ω step at the reconnect after a replug. The replay still fills the
  capabilities and `lastPowerW`, which is what it exists for - except `Current.Offered`, which an
  unplug also clears (`forgetOffered()`), since a previous session's figure otherwise read as the
  next one's "charger offering only 28A". The session summary gives **no impedance from fewer than
  `MIN_STEPS_FOR_MEDIAN` (3) steps** ("1 step - too few to trust"): the car cutting its current as it
  was unplugged read as 1.50Ω, and as the session's only step it became the "median". This charger
  sends no `MeterValues` while `Available`, so a no-load reference comes only from a 0A reading inside
  a session: a pause, or - sometimes, not always - one reading at plug-in before the car draws
  (239V at 0A, seen on one replug and not on the one before). A boost window with neither gets no
  sag figures and no plausibility check.
  Measured that day with the car's meter
  and the Wallbox's together: ~0.50Ω at the car (231V@6A -> 218V@32A), ~0.31-0.43Ω of it upstream
  of the Wallbox.
- **`parseMeterValues()` reports what it drops.** Anything outside the four measurands it maps
  (`Power.Active.Import`/`Current.Import`/`Voltage`/`Energy.Active.Import.Register`) lands in
  `Readings.unhandled` as `measurand -> "value unit @phase"` - captured *before* the numeric check,
  so a non-numeric unknown counts too - and `ChargeController.logUnhandledMeasurands()` logs each
  name **once per app run** (`loggedMeasurands`, not cleared on rebind - a reconnect doesn't change
  what the charger sends). Purely diagnostic; nothing reads it. It exists because OCPP 1.6 carries
  almost nothing about the *vehicle* - `SoC` (the one real EV datum, and only over ISO 15118, not
  plain PWM), `Temperature`, or a vendor measurand would otherwise be discarded in silence, so this
  makes what a real Wallbox actually sends discoverable from `homey app run` rather than assumed.
  **`Current.Offered` is requested on purpose** (`configureCharger()`, on every fresh bind as well as
  on boot, since an app restart doesn't reboot the charger - and from `refreshConfig()` when a save
  changes `meterSampleIntervalSec` while connected; before that, a changed interval only reached the
  charger at its next reconnect, confirmed on hardware). It was first left unparsed so this log
  would report it - which it did, but only once per run, too little to answer a live "why 6A?". It
  is now parsed and tracked; see "Accepted is still not offered" above. It was once dropped on the
  assumption that it always equals what the app last wrote - that's the assumption it exists to check.
- Settings pages must include `<script src="/homey.js" data-origin="settings">`; widgets get their
  runtime injected automatically (no include, and keep widget JS **inline/single-file**).

## Widget
`widgets/power-flow/public/index.html` is self-contained. Its presentation logic lives between the
`POWERFLOW-LOGIC-START/END` markers; `test/powerflow.test.ts` extracts and evaluates that exact
block, so keep it dependency-free (no imports). It renders live even when the charger is unplugged;
dims (`.stale`) after ~50 s (5 missed 10s broadcasts) without a realtime update and auto-recovers.

**`PF.isSolarStale()` is the solar-side mirror of `PF.isOffline()`**, and for the same reason: solar,
house, battery, grid and the battery SoC gauge all come from the solar feed, so once `solarStale` is
true they render `–` (and their tile capacity strips hide, and the bus reads `neutral`) rather than
painting a three-day-old reading as the live state of the house. Gated strictly on `=== true` so an
older state payload without the field never reads as stale. **EV power and its own capacity strip are
deliberately untouched** - they come from the charger's `MeterValues`, not the feed. `test/widget-preview.html`
has a `Solar feed stale 3d` preset next to `Charger offline 12h` for previewing it.

**The solar/battery meter peaks are widget settings, not device settings** (`widget.compose.json`'s
`settings`: `peakSolarW`, `peakBatteryChargeW`, `peakBatteryDischargeW`). They are display-only, so
they live with the dashboard; `onHomeyReady` reads `Homey.getSettings()` and `PF.withPeaks()` merges
them into the state's `limits` before `render()`. The controller's `limits` now carry only
`chargerMaxW`/`gridMaxW`. An absent setting leaves a peak already in `limits` alone, which is what
keeps `test/widget-preview.html`'s presets (no `Homey` stub) drawing their strips.

**The charging chip's amps are what the charger accepted, not what was decided** (`PF.chipAmps()`).
`limitA` (`getDiagnostics().limitA`, the amps behind `target_power`) is only the controller's decision; `appliedA`
(`charge_current_applied`) is what the charger took. When they differ the chip reads `22A→32A`, and an
unknown `appliedA` marks the target pending - both in the light text colour, while the pill stays green
because it *is* charging. A few seconds of this after any change is the write throttle; anything
lasting is the fault. A payload with no `appliedA` field at all renders as before.

**The chip's trailing badge says what is raising current above the window's floor**, and only while
it is: the boost chevrons (`PF.showBoost`, `boostActive`) or a sun (`PF.showSolarToCar`,
`solarToCarActive`), never both. Both use `--homey-color-orange`, so an orange badge always means
"above the floor" and its shape says why. The sun is `ICONS.sun`, the `solar-enough` mode icon
redrawn at the boost glyph's 2.4 stroke, since 1.8 reads too thin at chip size.
The `READY` chip has a counterpart: in a `solarToCar` window that is waiting for enough excess, it
reads `READY ☁` (`PF.showSolarWaiting`, `ICONS.cloud`, a sun behind a cloud). That keys off
`solarEnough === false`, which `getModeInfo()` only fills in Solar mode and in a `solarToCar`
window, so a plain window never shows it. The mode row keeps the clock: it is still a schedule. The
cloud takes the chip's own blue rather than orange, because it is part of the READY state, not
something raising the current.

**Immediate first paint on load pulls once via `widgets/power-flow/api.js`'s `getState`
endpoint** (declared in `widget.compose.json`'s own `api` block, not the app-level `api.ts`),
called with `Homey.api('GET', '/state', {}).then(onData)` in `onHomeyReady` before the realtime
subscription's first push can arrive - otherwise the widget sits on its empty initial `render({})`
for up to a full 10s broadcast-interval on every dashboard load. Modeled on
`family.bothe.dexcom`'s `glucose-dashboard` widget, which uses the same widget-scoped-`api.js` +
`widget.compose.json`-declared-`api` pattern. **Confirmed working on-device**: `homey app run`
shows `[widget-api] getState hit` on widget load. `test/widget-preview.html` cannot exercise this
transport (no `Homey` stub, so `onHomeyReady` never runs there) - it only covers the render path.

Almost every color/spacing/typography/border-radius value in the widget is a bare Homey CSS
variable or `.homey-*` class (`--homey-su-*`, `--homey-color-*`, `--homey-text-color*`,
`--homey-border-radius-*`, `--homey-icon-size-*`, `.homey-widget`, `.homey-text-*`) with **no
local fallback** - by design, to stay a good dashboard citizen (see
https://apps.developer.homey.app/the-basics/widgets/styling), but it means the widget renders
unstyled (default browser fonts/colors, square corners) anywhere those aren't injected, i.e.
outside the real Homey app. The handful of exceptions are genuinely bespoke tokens with no Homey
equivalent: `--flow`/`--bus-import/export/neutral-a/b` (decorative/status gradients, still
per-theme via their own `@media (prefers-color-scheme)` block), `--tile`/`--conn-static`/
`--meter-track` (derived via `color-mix()` off `--homey-text-color`/`--homey-background-color`,
not aliases of a single Homey var), and the battery gauge's 50%-tier color (`color-mix()` of
red/green - Homey has no yellow token) and its null/no-data gray.

For visual iteration without a real Homey device, `test/widget-preview.html` +
`test/homey-css/widgets/` (Homey's own real widget Style Library - see that folder's `README.md`)
are dev-only tooling (not part of `npm test`, never shipped - nothing in
`widget.compose.json`/`app.json` references `test/`). The preview page loads the real,
**unmodified** widget file in an iframe and links `homey.widgets.css` (the real manifest) into it
after load, so the shipped file is never touched or duplicated. Must be served over http(s) (e.g.
`python3 -m http.server` from the repo root) rather than opened via `file://`, since same-origin
iframe access is required to link the stylesheet and call the widget's own `render()` directly. It
has a Light/Dark toggle (no OS "Auto" - a real widget gets one pre-resolved theme's `--homey-*`
values injected server-side, same reasoning as the widget's own top-of-file comment, so there's no
media query to follow) and preset buttons that fill a JSON textarea rather than rendering
immediately, so a preset is a starting point to tweak before hitting "Apply state", not a one-shot
action. `_homey-variables.css` carries a `.homey-dark-mode` override block, and the toggle sets
that class on the iframe's `<html>` - a different mechanism from the pair/settings invert-filter
(same README, "Dark mode"). The harness's own CSS-completeness probe banner reports any missing
file live. Real on-device verification (exact fonts/colors, anything the fetched CSS doesn't
cover) still needs `homey app run`.

## Testing
Pure logic is unit-tested (`SolarLoop`, `Scheduler`, `VoltageMonitor`, controller mode/latch/cap resolution, solar
merge, widget presentation, `parseMeterValues()`). `test/sim-charger.ts` is an `ocpp-rpc` `RPCClient`
simulator used by `test/ocpp-integration.test.ts` to exercise the real CentralSystem end-to-end
without hardware. Controllers/CentralSystem are Homey-independent (host is an interface), so they run
in plain Node. Two other classes that wrap an external API are made testable the same way, via a
constructor-injected fake rather than mocking the module: `SolarFeed` takes an optional `apiOverride`
(`HomeyApiClient`) so `discover()`'s matching/subscription logic runs against a fake device set
instead of the real `HomeyAPI.createAppAPI()`; `ChargePoint`'s inbound OCPP handlers are exercised via
a `FakeRpcClient` (`test/charge-point.test.ts`) that captures whatever `attach()` registers via
`handle()`, so a test can dispatch a synthetic inbound call directly without a real WebSocket round
trip - complementary to, not a replacement for, the full `ocpp-integration.test.ts` coverage.
When adding behaviour, prefer a pure function + a node:test over needing the Homey runtime.

Keep unit test coverage high on everything in `lib/**` - new branches/methods there should land with a
test in the same commit, not as a follow-up. Check with `node --test --experimental-test-coverage
.homeybuild/test/*.test.js` after `npm test`. `app.ts`/`api.ts`/`drivers/**/device.ts`/`driver.ts` are
the deliberate exception - they're thin Homey-runtime adapters with no seam to fake the SDK, so low
coverage there is by design, not a gap. A handful of pure-logging lines (single-line OCPP event
handlers with no branching) and one third-party-library catch branch (`CentralSystem.stop()`'s
`server.close()`) are knowingly left uncovered - not worth a dedicated test or a DI seam added solely
to reach one log line.

### Memory: audited, and the result is "load-time, not leaks"
Done 2026-08-06 against the compiled output, so it doesn't need redoing from scratch. Three soak
runs, all flat:
- **60 OCPP connect/disconnect cycles** (real `CentralSystem` + `SimCharger` over a live socket):
  heap 10.40 → 11.22MB, `ChargePoint` listeners pinned at `stale:1 disconnect:1`, one retained
  `ChargePoint`. `attach()`'s client swap and `CentralSystem`'s `isNew` guard both hold.
- **200 `ChargeController` `init()`/`destroy()` cycles** against a live `ChargePoint`: listener
  counts never moved off baseline — `csTeardowns`/`cpTeardowns` do their job.
- **200,000 solar samples → ticks** (~23 simulated days): heapUsed **10.01 → 10.30MB**. The hot
  path retains nothing.

So the footprint is essentially all `require`-time: `socket.io-client` ~18MB RSS (the price of
`HomeyAPI.createAppAPI()`, which `SolarFeed` needs — there is no other cross-app device access in
SDK v3), `ws` ~10MB, Ajv + the ocpp1.6 schema ~11MB. **Bundling/tree-shaking is the wrong lever
and was rejected on measurement, not taste**: Homey ships `node_modules` and runs plain CommonJS,
and the cost is *data* allocated at load (parsed schemas, Ajv structures, socket.io's prototype
graph), not dead code a bundler could drop — tree-shaking a 1MB JSON schema that is `require`d,
not imported, does nothing. The one genuinely removable item was the unused OCPP 2.x validators;
see `leanValidators.ts` in Architecture.

`SolarFeed.discover()` passes `$cache: false, $updateCache: false` to `getDevices()`. homey-api's
`ManagerDevices` otherwise caches a `getAll` by pinning a full `Device` for **every** device on the
Homey and marking the cache complete, retained for the app's lifetime, for the sake of the three
SolarEdge devices actually wanted. It happens not to fire today — caching is gated on the *manager*
namespace being connected to socket.io, and `makeCapabilityInstance` only ever connects each
`Device`'s own namespace — so that flag pins current behaviour rather than fixing a live leak.
`$cache: false` is load-bearing in its own right though: a rescan served the cached map wouldn't
re-look at all, which is the entire point of `checkAndRecover()`.

## Not yet verified on hardware
The **solar settle lockout** (`settleMs`/`solarSettleSec`, see Key invariants) actually suppressing
the swing on the real system. The ~14s lag it is sized against *is* a hardware measurement, and the
loop's behaviour is pinned by unit tests, but the closed-loop result is so far simulation only —
against a plant model whose EV response, household noise and battery behaviour are all
approximations. Two specific gaps: the **home battery was pinned at 0W for the whole measurement
run**, so the SolarEdge battery controller — a second closed loop on the same grid meter, chasing
the same export, with its own lag — has never been in the picture at all (an attempt to model it was
too crude to conclude anything); and the measured lag comes from one 15-minute window, whereas the
cloud path plausibly varies more across a day and across seasons. Re-run `test/solar-lag.js` in
capture mode during a real solar session to confirm, and watch `battery=` on the `[solar]` lines
during any residual swings.

The **liveness watchdog** firing against a genuinely half-open link (the failure it exists for) —
`ChargePoint`'s unit tests drive it with a short `livenessTimeoutMs` and a fake client, which proves
the timer/teardown logic but not that a real wedged Wallbox link reaches it before `ocpp-rpc`'s own
ping timeout does. Whether the 12h outage that prompted this fired `disconnect` at all is unknown
(the old code logged nothing distinguishable); `[ocpp] offline (…)` now makes the next one legible
either way.

`SetChargingProfile` behaviour at exactly 6A (as opposed to 0A, confirmed below), and a live schedule
window actually *starting* a charge from cold (`Preparing` → accepted `RemoteStartTransaction` →
`StartTransaction`) — plausibly untestable on this charger at all, see below. Confirmed on-device:
the Wallbox **does** report `Voltage` at 0A (`power=0W current=0A voltage=240V` while paused in
`SuspendedEVSE`), so the sag half of the voltage diagnostics does get its no-load reference;
OCPP port bind (`:9000`), charger connect/bind, SolarFeed discovery, realtime widget, the widget's
`getState` pull endpoint (Widget section above - `homey app run` shows `[widget-api] getState hit`),
**`TxDefaultProfile` writes (no transaction id known) are genuinely obeyed** - a real Wallbox with no
known transaction id went `Charging` → `SuspendedEVSE` → `0A` within ~1.2s of a `limit: 0`
`TxDefaultProfile` write being accepted, so OCPP profile precedence was not the blocker it might have
been - and that a Wallbox already `Charging` rejects a redundant `RemoteStartTransaction` without ever
sending `StartTransaction` - *why* it never grants one for a session it's already running remains
unconfirmed (idTag mismatch? `AuthorizeRemoteTxRequests` config? firmware quirk?), but is no longer
load-bearing since `TxDefaultProfile` writes work regardless.

On a plain unplug→replug (no schedule/solar target active), the same Wallbox went straight
`Available` → `SuspendedEV`, never reporting `Preparing` at all - confirmed on real hardware. It
self-authorized and started a transaction on its own (`StartTransaction` idTag `NoAuthorization`)
without the app ever issuing `RemoteStartTransaction` (gated on `lastStatusValue === 'Preparing'`,
which never occurred). Harmless here since `TxDefaultProfile` already had it pinned to the desired
current before the transaction existed, but it means this charger may just never route through the
app's `RemoteStartTransaction` call in practice - the schedule-starts-a-charge-from-cold path above
may be unverifiable on this hardware in its current local-auth config, not merely untested.

**Whether a widget's WKWebView propagates Homey's resolved app theme (Settings > Appearance:
Light / Dark / System) as `prefers-color-scheme`, or instead leaves it tracking the raw OS/browser
state regardless of what Homey resolved to, is unconfirmed.** `widgets/power-flow/public/index.html`
asserts the latter (its top-of-file comment and the `--icon-blue` `@media` fallback comment near the
top of its `<style>` block) as the reason `--icon-blue` needs an `@media (prefers-color-scheme: dark)`
fallback rather than trusting the media query alone - but that assertion is this codebase's own,
not independently verified on a real device. `test/widget-preview.html`'s "OS only" theme button
exists to make this case previewable (clears the forced `.homey-dark-mode` override so only the
real OS/browser `prefers-color-scheme` drives that fallback), but it can only simulate the
disagreement, not confirm which way a real widget WKWebView actually behaves.

**The Homey Energy contract** (see that section above): **confirmed on hardware 2026-10-18** - after
a re-pair, the charger shows in Homey's Energy view. (Whether an *already-paired* device would have
picked up the system `evcharger_charging` in place was never tested: the owner re-paired instead.)
Still unconfirmed: that the 1s-deferred `republishMode()` wins over the value Homey stores from the
picker, and that a lone `target_power` change while not charging is kept without starting the car
(unit-tested only).

**Pairing's wait for a restarting charger** (see the top of this file) is unit-tested and previewed
(`test/pair-login-preview.html` has a `getChargerStatus` toggle). A real pairing on 2026-10-18
worked (charger connected 11s after the start view, `list_devices` answered 4s later), but that
charger already had the OCPP URL, so the long wait for a *restarting* charger is still unexercised.
Homey documents no timeout on a `list_devices` handler; if its pair UI gives up before the
5-minute wait does, the start view's status line still tells the user when to press Continue.
Also unconfirmed: that Homey reloads the widget after its settings are changed, which is the only
point `onHomeyReady` re-reads them.

## Conventions
- Match the surrounding style. `'use strict'` + `import` + `module.exports = class …` for
  App/Driver/Device (Homey template); plain `export`/classes in `lib/`.
- Commit per logical change; see Commands above for the pre-commit checklist (build/test/lint/validate).
- `.homeyignore` excludes `test/` and `docs/`. The dev-only preview harnesses were being shipped
  despite nothing in `app.json`/`widget.compose.json` referencing them (`test/homey-css` alone is
  ~1.7MB of Homey's own Style Library). `npm test` is unaffected — it runs `tsc` against the source
  tree, not the Homey CLI's build, so `.homeybuild/test/*.test.js` is still produced. That is also
  why ~260KB of *compiled* test JS still lands in `.homeybuild`: `tsconfig.json` has no `exclude`,
  and adding one would break `npm test`. Not worth a second tsconfig for 260KB of disk.
- User's global tooling prefs apply (`rg`/`fd`/`jq` etc.).
