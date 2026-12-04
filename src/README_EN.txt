Status Icons Toggle 1.0.2 by Expand
For S.T.A.L.K.E.R. Anomaly / G.A.M.M.A.

WHAT IT DOES
Lets you turn single icons of the status row in the bottom-left corner of the HUD
on or off: radiation, hunger, thirst, sleepiness, overweight, bleeding, artefact
nearby, gas mask, and the effect (booster) icons of medicine and drugs.
A hidden icon frees its place, the other icons move up. Only the icon is hidden:
hunger, thirst, effects etc. keep working as before.

SETTINGS (MCM -> Status Icons Toggle)
- Enable icon filter: master switch (off = all icons shown as usual).
- One checkbox per icon: condition icons and effect icons.
- Icons from other mods: one switch for every icon not in the list.
- Debug log.
Changes apply at once, no reload needed. Works without MCM too (then nothing is hidden).

COMPATIBILITY
- Needs actor_status.script (vanilla Anomaly or "345- HUD Icons Time - bvcx" in GAMMA).
- Works with G.A.M.M.A. UI / Minimalist HUD icons, FDDA Redone gas mask icon,
  G_FLAT's Msv Above Radiation Icon (the mSv number hides together with the radiation
  icon), Sloptimizer 9000 and Radiation FX Overhaul.
- Replaces no game or GAMMA files.
- Safe to install or remove in the middle of a playthrough (no save data).

VERSION HISTORY
1.0.2 - Applies hidden icon settings from the first HUD update after loading a
        save. Icons can be shown again when another mod reuses their entries.
1.0.1 - a hidden icon no longer shows for a second when another mod re-creates it
        (e.g. the radiation icon after an MCM change). Works together with
        G_FLAT's Status Icons Always Shown instead of falling back to a 1 s check.
1.0.0 - first public release (no code changes).
0.1.0 - first version.
