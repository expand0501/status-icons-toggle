# Status Icons Toggle: in-game tests

Runner `tools\autotest\mod\gamedata\scripts\zzz_claude_autotest_sit.script` (`run.ps1 -Suite sit`, flag `-claudesit=`, log
`claude_autotest_sit.log`). Tests the installed zip unchanged: the mod's locals (`enabled`, `show_other`, `show`, `parked`,
`marked`, `any_parked`, `installed`, `last_hook_call`, `gasmask_original`, `DEFAULTS`, `KNOWN_ICONS`, `on_option_change`, ...) are read
through upvalues of `sync`, `on_game_start`, `get_known_icons`, the gas mask wrapper. Expected results come from the runner's own copy
of the rules (`KNOWN`, `DEFAULTS`, `exp_hidden`). Written 2026-11-26 for 1.0.0, updated for 1.0.1 (`EXPECT_VERSION`); results below.

## How the HUD is measured
Every entry of `actor_status.indicators` gets a fake functor `{ "zzz_claude_autotest_sit", "fake_value", key }` (state: value 1..4,
booster: 30). `actor_status.update_hud()` = one forced full pass. Proof per check:
- functors: hidden key -> `functor == nil` and `parked[key]` is the fake; shown key -> the fake again (same table);
- order: the keys `fake_value` was asked for by `actor_status.script` (G_FLAT's msv call filtered out) = visible keys sorted by `index`;
- `HUD.index` = number of visible keys; slot widgets 1..n shown, the rest hidden (icons move up); background colour of each state
  slot = `HUD.clr_list[value]` (proves which entry is in which slot); the row (`HUD.dialog`) hidden when nothing is shown.

## Scenarios (all in one launch, save `claude_test`)
| Scenario | Setup (MCM in memory) | Proof |
|---|---|---|
| `basics` | defaults | loaded, internals readable, `installed`, DEFAULTS = runner copy, settings applied, icon list = runner copy (18, first booster 9), MCM menu (21 checkboxes in order, defaults, booster header), eng strings resolve, rus ids + cp1251, version in script header, `UIIndicators.Update` not wrapped by the mod, gas mask wrapper installed (FDDA), environment line (present / missing / other keys, slots, who holds `main_hud_shown`) |
| `hook` | Hunger hidden | `actor_status.main_hud_shown` is the mod's hook and is called by a pass; 1.0.1+: wraps G_FLAT's function (`hook_wraps`) and returns its result; else the fallback line is logged; with G_FLAT's Status Icons Always Shown `main_hud_shown()` stays true |
| `hide_each` | defaults | every present known icon hidden alone, then shown (`hide_<key>`, `show_<key>`) |
| `groups` | defaults | all states hidden, all boosters, every second, everything + "other" (row hidden), all back |
| `other` | defaults | entry under an unknown key follows `show_other`; known options don't touch it; an entry removed while hidden keeps its record and gets its functor back when the same table returns |
| `master_off` | Hunger, Radiation, HpRestore hidden at load | real functors parked at load; master off returns the same tables, `any_hidden` / `any_parked` false; on / off again with fakes |
| `recreate` | defaults, then Hunger hidden | `add_indicator` with a new table: forced pass at once must not show it; hidden by the sync within 1.6 s; never shown by a natural pass meanwhile; parked = new functor. New functor set on the parked entry (Radiation FX Overhaul style): hidden again within 1.6 s, shown again = newest functor |
| `fdda` | Gasmask hidden | real MCM apply (`on_option_change` to every mod): FDDA re-adds Gasmask; not shown at menu close (parked, or wrapper returns 0); parked within 1.6 s; shown again: wrapper = FDDA's result |
| `gasmask_msv` | defaults; only Gasmask + Radiation visible; msv requirement 0 and FDDA original stubbed to "visible" (in memory) | mask shown: mSv number on slot 2 (radiation icon); mask hidden: radiation icon on slot 1 with the number, slot 2 empty |
| `hud_recreate` | Hunger, HpRestore, Radiation hidden | `deactivate_hud()` + `activate_hud()`: new window, slots = entries; Radiation FX Overhaul's new Radiation functor (set on every `prepare_indictors_list()`) parked again within 1.6 s; hidden stay hidden, all shown after |
| `option_live` | debug on | MCM apply hides / shows at once; debug lines `settings:`, `hidden Hunger`, `restored Hunger`; none with debug off |
| `no_mcm` | every value missing | defaults, nothing hidden, same after `on_option_change` |
| `saveload` | Hunger, Thirst hidden | still hidden after save `claude_autotest` + load and 2.5 s later |

Every scenario ends with `no_mod_errors` (no `[StatusIconsToggle]` line with "rror" / "not found").

## Runner limits (verified in run 20261126-164032)
- `actor_status` makes `size_table(indicators)` slots when the HUD is built; other mods add entries later (15 slots, 17 entries in
  `Claude Test`). More passing icons than slots crash actor_status (`actor_status.script:430`, slot nil): base GAMMA's limit, not this
  mod's. The runner gives a passing value to at most `#HUD.slot` entries (`limit_fakes`; the icon under test always passes).
- The mod keeps `printf` in a module local: the runner replaces that upvalue to capture its lines.
- Radiation FX Overhaul replaces G_FLAT's `eval_geiger_requirement` (msv): `gasmask_msv` stubs it in memory.

## Results
| Date | Build | Profile / save | Run | PASS / FAIL / UNCLEAR | Notes |
|---|---|---|---|---|---|
| 2026-11-26 | installed 1.0.0 | `Claude Test` / `claude_test` | `20261126-164032` (all 13) | 3 / 10 / 0 | mostly runner bugs (slot limit, colour sign, luabind `==`, printf capture), fixed |
| 2026-11-26 | installed 1.0.0 | `Claude Test` / `claude_test` | `20261126-203938` (all 13) | 10 / 3 / 0 | `hook` + `recreate` (`forced_pass_after_readd`) = expected; `recreate` `readd_parked_new` and `hud_recreate` = runner bugs (compared a field the mod nils by design; RFO's Radiation functor after the re-create), fixed after the run, not rerun yet |
0 Lua errors of the mod in both runs. Automatic runs only, not tested by Expand.

## Expected FAILs on 1.0.0 (confirmed in run 20261126-203938; fixed in 1.0.1)
On 1.0.1 every check should PASS (`hook_installed`, `hook_wraps`, `forced_pass_after_readd`, `readd_never_shown`,
`radiation_hidden_in_time` included). `version` FAILs if the installed build is still 1.0.0.
- **verified** (code + logs 2026-11-17, both profiles): "G_FLAT's Status Icons Always Shown" (base GAMMA 0.9.5 and `dev2`, enabled
  in `Claude Test` and `G.A.M.M.A`) sets `actor_status.main_hud_shown` at load, so `install()` finds the name taken and the HUD
  hook is never installed: `[StatusIconsToggle] HUD hook not installed - using 1 s fallback sync` in every recent log. The mod
  always runs on the 1 s fallback in GAMMA.
- So `hook_installed` and `forced_pass_after_readd` FAIL (**verified** in the run: the re-created hidden Hunger was drawn by a forced
  pass, re-parked by the fallback 302 ms later), and `readd_never_shown` may FAIL now and then (a natural
  pass can come before the fallback sync): a re-created hidden icon can show for up to ~1-2 s. Gasmask is not affected (the
  wrapper returns 0 while hidden). Radiation is: Radiation FX Overhaul sets a new functor on it on every `prepare_indictors_list()`
  (each `add_indicator`, e.g. FDDA on every MCM apply, and each HUD build), so a hidden radiation icon can show until the next
  fallback sync while the dose is above zero (**inference** from code; `hud_recreate` measures the re-park time). Fix in 1.0.1
  (Expand's decision 2026-11-26): wrap the existing `actor_status.main_hud_shown` (keep G_FLAT's result) instead of skipping.

## Not automated (for Expand)
- Looks: icon textures, spacing, the mSv number's position on screen.
- Real level change (needs `-Isolated` travel); covered in logic by `saveload` (every load = new script engine and new entries).
- Profile `G.A.M.M.A` (base 0.9.5): run `basics`, `hide_each`, `fdda`, `gasmask_msv` there once before a release.
