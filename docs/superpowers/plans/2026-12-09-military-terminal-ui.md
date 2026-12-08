# Implementation Plan: Military Terminal UI

**Spec:** `docs/superpowers/specs/2026-12-09-military-terminal-ui-design.md`  
**Target:** `42/media/lua/client/SimpleAdminMenu.lua`, `42/media/lua/shared/Translate/{CN,EN}/IG_UI.json`

## Tasks

1. **Palette & helpers** — Extend `COLOR`; add `addSegmentRow`, `registerTabCard`, chip LED draw helpers.
2. **Window chrome** — Stronger brass edges, tab bar, optional settings preview card in `prerender`.
3. **Player tab** — Status chips row; tools card; primary=Heal, secondary hierarchy for other actions.
4. **Items tab** — List row dividers + 4px selection bar; card around spawner controls.
5. **Vehicles tab** — `ISComboBox` picker; cards; primary=Spawn, `PrepVehicle` accent.
6. **World tab** — Taller waypoint list with shared list renderer; object `ISComboBox`; teleport card.
7. **More tab** — Fast-read segments; cheat section card.
8. **Settings tab** — Four segmented rows; danger zone around clear favorites; control preview labels.
9. **Floating button** — `SimpleAdminMenuButton:prerender` terminal frame + LED.
10. **Translations** — Keys for segment section headers, danger hint, control preview (CN + EN).
11. **Toggle labels** — Drop `· ON/OFF` suffix; armed green border only.

## In-game visual QA

1. Load a **Build 42** save with the mod enabled; confirm console shows `[SimpleAdminMenu v1.7.6]`.
2. Open via **管理** floating button — window shows brass left rail, six tabs, gunmetal background.
3. **Player:** chips show when auto-heal/build/auto-repair on; Heal is amber primary; toggles green when armed.
4. **Items:** search + combo; list has left amber bar on selection; spawn still works.
5. **Vehicles:** combo changes selection (no prev/next); spawn/repair/prep work.
6. **World:** waypoint list is tall with same list style; teleport XY + object combo place/remove.
7. **More:** fast-read segments cycle multipliers; cheat toggles still flip.
8. **Settings:** F7–F9, position, scale, read-speed segments update ModData; clear favorites still danger-red.
9. Reopen menu after restart — hotkey, segments, favorites persist.
10. Right-click ground menu unchanged (no brass overlay).

## Verification (agent)

- Diff limited to `42/` Lua + translations + `docs/superpowers/*`.
- No edits under root `media/` or `mod.info`.