# 自绘药丸 UI 完整重构 Implementation Plan

> **For agentic workers:** Implement task-by-task on the live mods path. Steps use checkbox syntax.

**Goal:** Rebuild Build 42 SimpleAdminMenu UI so all six tabs match the approved military-terminal pill mocks (player-tab-pills-v3 + buttons-chips + settings-demo), using custom-drawn capsule buttons while keeping stock ISButton hit targets.

**Architecture:** Keep `ISCollapsableWindow`. Mark themed buttons with `_samPill` metadata; make their `backgroundColor.a = 0` so stock fill is invisible; draw capsule faces in `SimpleAdminMenu:prerender` (and floating button prerender) via shared `drawPill` / `drawLedChip` helpers. Player tab becomes left status / right tools dual cards. Segments, lists, danger boxes reuse the same chrome.

**Tech Stack:** Project Zomboid B42 Lua client UI (`ISButton`, `ISLabel`, `ISTextEntryBox`, `ISScrollingListBox`, `ISComboBox`, `ISTickBox`), local files only under `C:\Users\ZhuanZ1\Zomboid\mods\SimpleAdminMenu_cn`.

## Global Constraints

- Edit ONLY `C:\Users\ZhuanZ1\Zomboid\mods\SimpleAdminMenu_cn` (game load path). Desktop repo is not the work copy.
- Do NOT use CloudAgent / open GitHub PRs / add Cursor or Co-authored-by commit trailers.
- Build 41 root `media/` unchanged.
- No feature adds/removes; same actions and tabs.
- Capsule corners approximated with overlapping rects (no true antialiased roundRect in stock API).
- Chinese/EN strings: shorten labels if needed for pill width; update both `CN/IG_UI.json` and `EN/IG_UI.json`.
- After edits, leave files ready for user to fully restart PZ and QA.

## File map

- Modify: `42/media/lua/client/SimpleAdminMenu.lua` (main)
- Modify if labels need shortening: `42/media/lua/shared/Translate/CN/IG_UI.json`, `.../EN/IG_UI.json`
- Create: `docs/superpowers/plans/2026-12-09-pill-ui-full-refactor-plan.md` (this plan)
- References (on box, copy if needed): `/workspace/sam-ui-mocks/player-tab-pills-v3.jpg`, `buttons-chips.png`, `settings-demo.png`

---

### Task 1: Pill draw primitives + button skin hook

**Files:**
- Modify: `42/media/lua/client/SimpleAdminMenu.lua` (COLOR + helpers near top; styleButton/addBtn; prerender)

**Interfaces:**
- Produces: `drawCapsule(x,y,w,h, fill, border, aFill, aBorder)`, `drawLed(x,y,r, color)`, `drawPillFace(btn)`, `applyPillHit(btn, kind)`, kinds: `primary|secondary|danger|armed|armedOff|segment|segmentOn|tab|tabActive|chip`

- [ ] **Step 1:** Add COLOR keys if missing: `ledOn`, `ledOff`, `pillText`, `pillTextOn` (reuse statusOk/statusOff where possible).
- [ ] **Step 2:** Implement `drawCapsule` using center `drawRect` + left/right vertical strips narrower to fake round ends (or stacked inset rects). Border via `drawRectBorder` on outer box is OK if ends look soft enough.
- [ ] **Step 3:** Change `styleByKind` / `addBtn` so themed buttons set `_samPill = kind`, zero out fill alpha (`backgroundColor.a = 0`, keep border alpha 0), store kind for redraw. Keep mouse overlay disabled or transparent.
- [ ] **Step 4:** In `SimpleAdminMenu:prerender`, after cards/rails, iterate visible children (or a `self.pillButtons` registry filled in `addBtn`) and call `drawPillFace` for each visible pill: primary=brass fill+dark text; secondary=gunmetal+brass border; danger=dark red fill+red border; armed=green border+LED+optional ON; armedOff=gray; segment/segmentOn match settings mock; tab uses underline already.
- [ ] **Step 5:** Registry: `self.pillButtons = {}` in `new`; `addBtn`/`addToggleBtn` insert entries `{btn=..., kind=...}`. Skip drawing if `btn:getIsVisible() == false`.
- [ ] **Step 6:** Smoke: open file, ensure `function SimpleAdminMenu:prerender` still calls parent first; no syntax error (`luac` if available, else balanced `end` count).

---

### Task 2: Player tab dual-column layout (match mock)

**Files:**
- Modify: `createChildren` player section in `SimpleAdminMenu.lua` (~2284–2357)
- Possibly shorten CN/EN strings for mode pills

**Interfaces:**
- Consumes: pill kinds from Task 1
- Produces: `self.chipArea`, left/right `registerTabCard`, LED status labels

- [ ] **Step 1:** Compute `leftW = floor((width - pad*2 - colGap)/2)`, `rightX = pad + leftW + colGap`.
- [ ] **Step 2:** Left card「状态」: section header; chip row always drawable (include idle chips for modes OR show active chips + empty muted); stats with LED-colored values (health green when 100, infect red if yes).
- [ ] **Step 3:** Right card「工具」: primary `治疗玩家` at right card width (not full window); secondary pair; auto-heal as `armed`/`armedOff` pill; carry row; danger pair; teleport secondary; four short mode toggles in one row (narrow `bwMode`).
- [ ] **Step 4:** Expand `buildStatusChips` / `drawStatusChips` to draw LED dots left of each pill label (match buttons-chips mock).
- [ ] **Step 5:** Verify createChildren y positions fit without clipping at large scale; adjust window height only if already scaled path exists.

---

### Task 3: Settings + More segments as pills; danger + preview

**Files:**
- Modify: settings/more sections in `createChildren`; `refreshSegmentGroups`

- [ ] **Step 1:** Segment buttons already exist — ensure they use pill kinds `segment`/`segmentOn` and are redrawn by Task 1 registry.
- [ ] **Step 2:** Danger card keeps red border; clear-favorites uses `danger` pill.
- [ ] **Step 3:** Preview column uses primary/secondary/armed sample pills + sample chips with LEDs.
- [ ] **Step 4:** More tab skill/cheat toggles use armed pills; fast-read segment row shared helper.

---

### Task 4: Items / Vehicles / World chrome pass

**Files:**
- Modify: items/vehicles/world blocks in `createChildren`; list draw helpers

- [ ] **Step 1:** Items: theme search/combo with card chrome; spawn = primary pill; favorites secondary; list keep left hard select bar.
- [ ] **Step 2:** Vehicles: combo pick (no &lt; &gt;); 一键整备 primary; repair/fuel/keys secondary; delete danger pill.
- [ ] **Step 3:** World: waypoint list same row style; world tools secondary grid; kill/fire not default full-bleed danger unless already danger actions.
- [ ] **Step 4:** Floating「管理」button: capsule draw in `SimpleAdminMenuButton:prerender`.

---

### Task 5: Translation tweaks + install verify

**Files:**
- CN/EN `IG_UI.json` as needed for short mode labels
- Confirm files on mods path

- [ ] **Step 1:** If mode labels overflow, shorten (e.g. keep 无敌/隐身/幽灵/穿墙).
- [ ] **Step 2:** Grep mods lua for `Military terminal` and `drawCapsule` / `_samPill`.
- [ ] **Step 3:** Do NOT push/commit unless user asks; if committing later from Desktop sync, user handles git.
- [ ] **Step 4:** Report to parent: files changed, how to QA (restart game, F9, check all 6 tabs).

## QA checklist (user)

1. Fully quit Project Zomboid, relaunch, enable 简易管理员菜单.
2. Open menu: player tab looks dual-column with capsule buttons.
3. Toggle god/invis — armed pills + status chips update.
4. Settings segments clickable; preview matches style.
5. Items/Vehicles/World still work; console.txt no new `[SimpleAdminMenu` errors.

## Spec coverage

- Dual column player: Task 2
- Self-drawn pills: Task 1
- All pages same skin: Tasks 3–4
- Match mocks: Tasks 2–4 visual targets
- Local mods only: Global Constraints
