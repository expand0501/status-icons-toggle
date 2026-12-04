# Changelog - Status Icons Toggle by Expand

- 1.0.2: apply the filter before the first status HUD update after loading a save. Restore the correct display
  function when another mod reuses an indicator table. MCM and standalone mode now share checkbox defaults.
- 1.0.1: fix: a hidden icon could show for about 1-2 s after another mod re-created it or set a new functor on it
  (Radiation FX Overhaul's radiation icon after every MCM apply or HUD rebuild). G_FLAT's Status Icons Always Shown
  (base GAMMA) sets `actor_status.main_hud_shown` first, so the HUD hook was never installed and the mod ran on its
  1 s fallback. The hook now wraps that function and keeps its result.
- 1.0.0: first public release. No code changes.
- 0.1.0: first version. MCM checkbox for every status icon of the bottom-left HUD row (8 condition icons, 10 effect
  icons), one switch for icons of other mods, master switch, debug log. Hidden icons free their place; changes apply
  at once.
