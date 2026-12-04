# Status Icons Toggle by Expand

Goal: turn single icons of the status row in the bottom-left HUD corner (actor_status.script "indicators") on or off
in MCM. Only the icon is hidden; the game mechanics behind it are untouched. Shipped readmes: `src/README_EN.txt`,
`src/README_RU.txt` (cp1251).

## Files
- `src/gamedata/scripts/zzz_status_icons_toggle.script`: all logic (log tag `[StatusIconsToggle]`). `KNOWN_ICONS` =
  list of { indicator key, MCM option id }, the single source of the icon list.
- `src/gamedata/scripts/status_icons_toggle_mcm.script`: MCM menu (id `status_icons_toggle`, single page), builds
  the icon checkboxes and reads defaults through the runtime module.
- `src/gamedata/configs/text/{eng,rus}/ui_st_status_icons_toggle_mcm.xml`: MCM strings (rus = Windows-1251).

## Version
In `mod.json`, both readme titles + history, script header, both MCM text files (comment line).

## How it works (keep)
- Who draws the row: `actor_status.script` (base GAMMA: "345- HUD Icons Time - bvcx" overrides vanilla).
  `UIIndicators:Update` runs every frame, does a full pass once per second or when forced (`update_hud()`, GUI
  show/hide): `Clear()` (over `size_table(indicators)` slots) -> `main_hud_shown()` -> gathers entries sorted by
  `index`, shows an entry when `execute_func(unpack(t.functor))` returns 1..4 (state) or any value (booster).
- Hiding = store `entry.functor` in the weak-key table `parked[entry]`, then set it to nil. The entry stays
  in the table, so the slot count (`InitControls` creates `size_table(indicators)` slots) never changes.
- Why not wrap `UIIndicators.Update`: Sloptimizer's radiation patch installs 5 s after load only if `class.Update` is
  exactly G_FLAT's msv function, and a wrapper outside msv would let msv write the mSv number over another icon.
  Why not remove entries: msv/Sloptimizer do `actor_status.indicators["Radiation"].typ` (crash on nil entry).
- Other mods re-create entries (`add_indicator`, G.A.M.M.A. UI `alticons` writes them directly, FDDA re-adds Gasmask
  on every MCM change) or set a new functor (Radiation FX Overhaul in `prepare_indictors_list`). So `sync()` runs right
  before every full HUD pass: we set `actor_status.main_hud_shown` (shadows the `_g` global inside actor_status's
  module env only) to a hook that syncs and returns the real `main_hud_shown()`. Since 1.0.1: when another mod set
  that name first (G_FLAT's Status Icons Always Shown, base GAMMA: `return true`), the hook wraps it (`prev_hud_shown`)
  and returns its result. actor_status calls it only on a full pass (<=1/s + forced), so the cost = one `sync()` per
  pass. Not re-installed if a mod overwrites it later (a mod that wrapped our hook would recurse). Fallback when the
  hook is never called (actor_status version that localized it or doesn't call it, or the name holds a non-function):
  `actor_on_update` syncs once per second if the hook hasn't run for 2.5 s.
- `sync()` parks each entry's own functor and keeps any new functor supplied while it's hidden. When settings change,
  restore entries that are now visible, including detached entries still held by another mod. A provider's current
  functor takes precedence. The weak keys allow discarded entries to be collected.
- FDDA Redone gas mask: msv picks slot 2 for the mSv number when `actor_status_gasmask.get_gasmask_status(true) ~= 0`;
  while Gasmask is hidden our wrapper returns 0 for `visual = true`, so the number stays on the radiation icon.
- `on_game_load` reads settings and installs the HUD hook before the first HUD update. `actor_on_first_update`
  retries initialization as needed and keeps the immediate and next-frame refresh for fallback compatibility.
- No save data; settings are MCM (global). Safe to add/remove mid-game.

## Known icon keys (GAMMA 0.9.5 + Expand's build)
States: Gasmask (FDDA Redone index 0), Radiation 1, Hunger 2, Thirst 3, Sleep 4, Overweight 5, Artefact 16
(Artefacts Reinvention), Bleed 17 (Actor Damage Balancer). Boosters: HpRestore, BleedingRestore, RadiationRestore,
MaxWeight, PowerRestore, RadiationProtection, TelepaticProtection, ChemicalBurnProtection, FireWoundImmunity (gunshot
protection; G.A.M.M.A. UI / Minimalist HUD), Campfire (Radiation Overhaul cozy_campfire, disabled in both profiles).
Unknown keys follow "Icons from other mods". `dev2` (0.9.6) adds no new indicator keys (checked 2026-11-14).

## Profiles
- `v31.1 - radiation rework`: HUD Icons Time, G_FLAT msv, Sloptimizer, FDDA Redone, G.A.M.M.A. UI - Expand enabled.
  "449- Dynamic Aspect Ratio Tweaks" (patches `InitControls`) disabled in both profiles.
- `G.A.M.M.A` (base 0.9.5): same icon mods, Sloptimizer disabled.

## Open items
- 1.0.0 (2026-11-17) = 0.1.0 code, first public release; repo `expand0501/status-icons-toggle` is public.
  In-game test list (not confirmed in this file yet): each checkbox hides/shows its icon at once (MCM apply), icons move up; mSv number
  hides with the radiation icon and stays on the radiation icon with the gas mask icon hidden; FDDA MCM change
  (re-adds Gasmask) keeps it hidden; level change / save load keep the settings; master switch off restores all;
  Sloptimizer status line still says the radiation patch is active; no `[StatusIconsToggle]` errors in the log.
- 1.0.1 (2026-11-26, confirmed in game by Expand, released): the HUD hook wraps an existing `actor_status.main_hud_shown`.
  Reason (**verified** 2026-11-26): in 1.0.0 the hook was never installed in GAMMA ("G_FLAT's Status Icons Always Shown",
  base 0.9.5 + dev2, sets the name first), so the mod always ran on the 1 s fallback and a re-created hidden icon
  (e.g. Radiation after an MCM apply, Radiation FX Overhaul) could show for ~1-2 s.
- 1.0.2 local build: early HUD filtering, independent records for reused indicator tables, and shared MCM/runtime
  defaults. In-game checks pending. The `hook` scenario now checks first HUD activation and `recreate` checks reuse.
- Automatic in-game suite: `tests.md` (`run.ps1 -Suite sit`, runner expects 1.0.2). 2026-11-26, installed 1.0.0, profile
  `Claude Test`, run `20261126-203938`: 10 PASS / 3 FAIL, 0 Lua errors; FAILs = the hook finding (fixed in 1.0.1) + 2 runner
  bugs, fixed. Next: full run on 1.0.2.
- Discord description: `docs\discord_en.md`, `docs\discord_ru.md`.
- Possible next step: per-icon "show only from colour X" (e.g. hunger only when orange/red).
