# Military Terminal UI — SimpleAdminMenu_cn (Build 42)

## Goal

Reskin the Build 42 admin menu (`42/media/lua/client/SimpleAdminMenu.lua`) into a **military terminal** aesthetic: gunmetal panels, amber/brass accents, green/amber/red status LEDs. Same features, same six tabs, same `ISCollapsableWindow` shell and vanilla combos/lists — no full custom HUD.

## Visual language

| Element | Treatment |
|---------|-------------|
| Panel | Dark gunmetal `#17181a` (~0.09 RGB), subtle card panels one step lighter |
| Borders | Amber/brass double accent on window edge; single brass on cards and inputs |
| Primary action | 1–2 per page: solid amber fill, dark text |
| Secondary | Dark fill + amber outline |
| Armed / ON toggle | Transparent/dark + green border (`statusOk`) |
| Danger | Red border/fill — delete vehicle, clear favorites, destructive kills only |
| Status | Compact **chips** with green LED dot instead of long “Active: A · B · C” strings |
| Tabs | Brass underline on active tab; idle tabs recessed gunmetal |

## Controls

- **Segmented groups** replace prev/next steppers for: hotkey (F7–F9), floating button position, UI scale, fast-read multiplier (Settings + More tab).
- **Combo boxes** replace vehicle/object prev/next (no `<` / `>` affordance).
- **Lists**: item catalog and waypoints share terminal list chrome — row dividers, 4px amber left bar when selected, brass outer border.
- **Floating opener**: compact terminal chip — brass frame, green LED, label `管理` (CN) / `ADMIN` (EN).

## Scope boundaries

- Do **not** change Build 41 root `media/` or root `mod.info`.
- Do **not** add/remove menu features or tabs.
- Context menu: no heavy restyle.

## Reference mocks

Player tab (status cards + tool hierarchy), Settings (segmented rows + control preview), Buttons/chips sheet — stored under `sam-ui-mocks/` in repo workspace.

## Success criteria

- Visible terminal look on all six tabs.
- All actions remain reachable; settings persist via ModData.
- In-game visual QA checklist documented in implementation plan.