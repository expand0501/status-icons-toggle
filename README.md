# Status Icons Toggle

A mod for **S.T.A.L.K.E.R. Anomaly G.A.M.M.A.** by Expand.

**[Download the latest version](https://github.com/expand0501/status-icons-toggle/releases/latest)** · [Русский](#русский)

Turn single icons of the status row in the bottom-left corner of the HUD on or off in MCM: radiation, hunger,
thirst, sleepiness, overweight, bleeding, artefact nearby, gas mask, and the effect icons of medicine and drugs.
Only the icon is hidden; hunger, thirst, effects etc. keep working as before.

## Features

- One checkbox per icon: 8 condition icons and 10 effect (booster) icons.
- One switch for all icons added by other mods.
- A hidden icon frees its place, the other icons move up.
- Changes apply at once, no reload needed. Master switch turns the whole filter off.
- Works with G.A.M.M.A. UI / Minimalist HUD icons, the FDDA Redone gas mask icon, G_FLAT's Msv Above Radiation Icon
  (the mSv number hides together with the radiation icon), Sloptimizer 9000 and Radiation FX Overhaul.
- Replaces no game or GAMMA files. No save data: safe to install or remove in the middle of a playthrough.

## Installation (Mod Organizer 2)

1. Install the zip from [Releases](https://github.com/expand0501/status-icons-toggle/releases) as a new mod.
2. In game: MCM > Status Icons Toggle.

Needs `actor_status.script` (vanilla Anomaly, or "345- HUD Icons Time - bvcx" in GAMMA).
The manual is in [`src/README_EN.txt`](src/README_EN.txt) (also inside the zip).
Changes per version: [`CHANGELOG.md`](CHANGELOG.md).

## Bug reports

Open an [issue](https://github.com/expand0501/status-icons-toggle/issues) with `Anomaly\appdata\logs\xray_*.log`
(the lines with `[StatusIconsToggle]` matter most; turn on "Debug log" in the mod's MCM page first) and describe
what you saw.

## License

[CC BY-NC-SA 4.0](LICENSE): you may share and change this mod, including in modpacks, if you credit Expand,
do not use it commercially and keep the same license.

---

## Русский

Мод для **S.T.A.L.K.E.R. Anomaly G.A.M.M.A.**, автор Expand.

**[Скачать последнюю версию](https://github.com/expand0501/status-icons-toggle/releases/latest)**

Позволяет в MCM включать и выключать отдельные значки ряда состояний в левом нижнем углу HUD: радиация, голод,
жажда, сонливость, перегруз, кровотечение, артефакт рядом, противогаз, а также значки эффектов медицины и препаратов.
Скрывается только значок: голод, жажда, эффекты и т.д. работают как прежде.

### Возможности

- По флажку на каждый значок: 8 значков состояний и 10 значков эффектов.
- Один переключатель для всех значков из других модов.
- Скрытый значок освобождает место, остальные сдвигаются.
- Изменения применяются сразу, перезагрузка не нужна. Главный выключатель отключает весь фильтр.
- Работает со значками G.A.M.M.A. UI / Minimalist HUD, значком противогаза FDDA Redone, G_FLAT's Msv Above Radiation
  Icon (число мЗв скрывается вместе со значком радиации), Sloptimizer 9000 и Radiation FX Overhaul.
- Не заменяет файлы игры и GAMMA. Ничего не пишет в сохранение: можно ставить и удалять посреди прохождения.

### Установка (Mod Organizer 2)

1. Установите zip из [Releases](https://github.com/expand0501/status-icons-toggle/releases) как новый мод.
2. В игре: MCM > Status Icons Toggle.

Нужен `actor_status.script` (ванильный Anomaly или "345- HUD Icons Time - bvcx" в GAMMA).
Описание — в [`src/README_RU.txt`](src/README_RU.txt) (он же лежит в архиве).

### Сообщить об ошибке

Создайте [issue](https://github.com/expand0501/status-icons-toggle/issues), приложите
`Anomaly\appdata\logs\xray_*.log` (важны строки с `[StatusIconsToggle]`; перед этим включите «Отладочный лог» на
странице мода в MCM) и опишите, что произошло.

### Лицензия

[CC BY-NC-SA 4.0](LICENSE): мод можно распространять и изменять, в том числе включать в сборки, если указать
автора (Expand), не использовать его в коммерческих целях и сохранить ту же лицензию.
