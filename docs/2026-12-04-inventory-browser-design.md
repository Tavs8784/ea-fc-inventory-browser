# FC Inventory Browser — Design

- **Date:** 2026-12-04
- **Status:** Approved by owner, 2026-12-04
- **Project:** Unity `6000.3.6f1`, URP `17.3.0`, uGUI `2.0.0`, Input System `1.18.0`, Test Framework `1.6.0` (from `ProjectSettings/ProjectVersion.txt` and `Packages/manifest.json`)

Items marked **[call]** are decisions made by the author of this document, not by the project owner. Check them during review.

---

## 1. Intent

This project is the take-home part of the EA Sports FC *Technical Interface Designer* test. The task is a dynamic inventory browser in Unity, built in 4 hours at most, then shown in a 35–40 minute live session.

The reviewers grade, in this order:

1. System architecture
2. State management
3. UX ergonomics: navigation and responsiveness
4. Visual polish (last; placeholder art is accepted)

So the build must show a clean, data-driven, event-driven UI system that is easy to explain in a short walkthrough.

## 2. Goals, non-goals, anti-goals

**Goals**

- The UI fills itself from external data: a ScriptableObject catalogue and a JSON save file.
- The player can sort and filter the players they own.
- All UI updates come from events. No view polls state, and no view changes data directly.
- The UI works fully with the keyboard.
- The layout scales across aspect ratios.
- The Animator, together with C#, controls screen and component states.
- New players can be added at runtime, and the inventory is saved.
- After the logic works: a custom "selected" UI shader.

**Non-goals**

- Final art, sound, or a full visual style.
- Mouse-first or touch-first design. Mouse can work through uGUI, but keyboard is the target.
- Trading, selling, squads, or any game rule beyond owning and browsing. (Selling is a likely future iteration. The `instanceId` per owned copy prepares for it.)
- Real player names, club badges, or other licensed content. The repo is public.
- Network or server data.

**Anti-goals** (failure even if it technically works)

- Views that hold their own copy of the list, or that sort and filter on their own.
- Keyboard focus that is lost or jumps after a sort, a filter, or a new player.
- A layout that stretches cards or breaks on 4:3 or 21:9.
- Code that cannot be explained in the 35–40 minute session.

## 3. Constraints

- 4 hours of build time at most.
- No new packages. All packages needed are already in `Packages/manifest.json`.
- Unity's built-in JSON support (`com.unity.modules.jsonserialize`) for the save file. **[call]**
- Placeholder art. Portraits come from a sprite atlas (`com.unity.2d.sprite` is installed).
- Fictional player names.

## 4. Approaches considered

| Decision | Options considered | Chosen | Why |
|---|---|---|---|
| UI framework | uGUI + Animator; UI Toolkit; hybrid | **uGUI + Animator** | The brief names the Animator. The Animator drives uGUI `RectTransform` and `CanvasGroup` directly; it does not drive UI Toolkit. |
| Where sort, filter and selection live | A: inside the inventory system; B: in a separate browser state layer | **B: `BrowserState`** | The inventory owns data only. UI state is kept apart. Two screens can show different views of the same data. |
| Data source | JSON only; ScriptableObjects only; JSON + SO config; SO catalogue + JSON ownership | **SO catalogue + JSON ownership** | Definitions (what a player is) live in the SO with direct sprite links. Ownership (what you have) lives in JSON, changes at runtime, and is the save file. |
| When the detail panel opens | Follows the selection; opens on Enter | **Opens on Enter** | The grid slides when the panel opens. If the panel opened on the first arrow press, the grid would move under the user while they navigate. |
| Sort and filter UI | Cascade menu; dropdowns; two toggles | **Two toggles** (owner decision, 2026-12-05) | One sort toggle (rating high→low / low→high) and one filter toggle (rating ≥ 50 on/off). Smallest UI that still shows event-driven sort and filter. Removes the dropdown layer from the Esc back stack. |
| Canvas Scaler match | Match Width; Match Height | **Match Height** | Match Width keeps the canvas 1920 units wide, so the column count never changes. Match Height lets wider screens show more columns. |
| Slide animation | Animator on anchors; Animator on anchored position; code tween; Timeline | **Animator on anchors** | Anchors are fractions, so the clips stay correct at every width. Position values would break with Match Height. Covers the brief's Animator requirement. A code tween skips the Animator; Timeline is too much for two states. |
| Selection shader | Change a shared material; one material copy per card; per-card value in vertex colour; one highlight object | **Overlay per card, vertex colour** (owner decision) | Only the selected card's overlay is active, so at most one extra draw. The rarity colour rides in vertex colour, so all overlays share one material. |

## 5. Architecture

```
 PlayerDatabase (SO)          owned.json (persistentDataPath)
 BrowserConfig (SO)                 ▲  load / save
        │                           │  IOwnedStore
        ▼                           │
 ┌──────────────────────────────────┴──┐
 │ InventorySystem   (plain C#)        │  owns the list of owned players
 └──────────────┬──────────────────────┘
                │ ItemsAdded / ItemsRemoved / ItemsLoaded
                ▼
 ┌─────────────────────────────────────┐
 │ BrowserState      (plain C#)        │  query (sort direction + filter on/off),
 │                                     │  visible list, selected instanceId
 └──────────────┬──────────────────────┘
                │ ViewChanged / SelectionChanged / QueryChanged
                ▼
 Views (MonoBehaviours): HeaderView, SortToggleView, FilterToggleView,
 GridView + CardView, DetailPanelView, EmptyStateView
                │
                │ commands: SetSortDescending / SetRatingFilter / Select
                └────────────────────────► BrowserState

 ScreenState (plain C#): panel open or closed (Esc closes it),
 drives the BrowserLayout Animator through BrowserLayoutView.

 Bootstrap (one MonoBehaviour): creates every object above and wires them.
```

### 5.1 Rules

- Data flows one way. Views send commands. Views change only when an event arrives.
- `InventorySystem`, `BrowserState` and `ScreenState` are plain C# classes, not MonoBehaviours. EditMode tests can run them without a scene.
- `Bootstrap` is the only place that creates objects and connects them.
- Every view subscribes in `OnEnable` and unsubscribes in `OnDisable`.
- `BrowserState` does not know about layout or columns. `InventorySystem` does not know about sort, filter or selection.

### 5.2 Components

| Component | Kind | Responsibility |
|---|---|---|
| `PlayerDatabase` | ScriptableObject | All player definitions. Lookup by `playerId`. |
| `BrowserConfig` | ScriptableObject | Rarity list (name, order, colour), rating filter threshold (50), starter squad (`TextAsset`), card spacing. Card size comes from the card prefab itself. |
| `IOwnedStore` / `JsonOwnedStore` | Interface + class | Load and save `owned.json`. Replaceable by a server store later. |
| `InventorySystem` | Plain C# | Holds owned players. `Add(batch)`, `Remove(batch)`. Saves after each change. Emits events. |
| `BrowserState` | Plain C# | Applies the query, keeps selection by `instanceId`, tracks "new" items, emits events. |
| `ScreenState` | Plain C# | Panel open or closed; Enter opens, Esc closes. Raises `PanelOpenChanged`; `BrowserLayoutView` turns it into the Animator bool `IsMenuSlided`. |
| `GridView` / `CardView` | MonoBehaviour | Pooled cards. Computes columns. Sets explicit keyboard navigation. Scrolls the selected card into view. |
| `DetailPanelView` | MonoBehaviour | Shows the selected player's details. |
| `img_Select` (in the card prefab) | Image | Selection overlay per card; only the selected card's overlay is active. Uses the selection shader. Toggled by `CardView`. |
| `HeaderView` | MonoBehaviour | Title and count, for example "My Players (24 of 60)". |
| `SortToggleView`, `FilterToggleView` | MonoBehaviour | One uGUI `Toggle` each, in `Filter_Sort`. Send commands. Show the current query (label and on/off state). |
| `EmptyStateView` | MonoBehaviour | "No players match" with a "Show all" button (turns the filter off) when the visible list is empty. |
| `Bootstrap` | MonoBehaviour | Composition root, on an empty `GameManager` GameObject. Creates and connects objects only; no UI logic, no singleton. |

### 5.3 Events and commands

**`InventorySystem` events:** `ItemsLoaded(list)`, `ItemsAdded(batch)`, `ItemsRemoved(batch)`.

**`BrowserState` commands:** `SetSortDescending(bool)`, `SetRatingFilter(bool)`, `Select(instanceId)`.

**`BrowserState` events:** `ViewChanged(visibleList)`, `SelectionChanged(ownedPlayer or none)`, `QueryChanged(query)`.

Event mechanism: plain C# events. **[call]** They are type-safe and easy to trace in a code walkthrough.

### 5.4 Assemblies

Owner decision: the code is split into assembly definitions (`.asmdef`). Names are a **[call]**.

| Assembly | Contains | References |
|---|---|---|
| `FC.Inventory.Core` | Data types, `PlayerDatabase`, `BrowserConfig`, `IOwnedStore`, `JsonOwnedStore`, `InventorySystem`, `BrowserState`, `ScreenState` | Unity engine only. No uGUI, no Input System. |
| `FC.Inventory.UI` | All views, `Bootstrap` | `FC.Inventory.Core`, uGUI, Input System |
| `FC.Inventory.Tests.EditMode` | EditMode tests | `FC.Inventory.Core`, Test Framework. Editor platform only. |

Why:

- EditMode tests need the code they test in its own assembly. UNVERIFIED — that test assemblies cannot reference `Assembly-CSharp`; confirm against the Unity Test Framework docs at build start.
- `Core` does not reference `UI`. So any Core code that reaches for a view fails to compile. The build enforces the one-way data flow.
- A change in a UI script does not recompile `Core`.

## 6. Data

### 6.1 Player definition (in `PlayerDatabase`)

| Field | Type | Notes |
|---|---|---|
| `playerId` | string | Stable, unique |
| `displayName` | string | Fictional |
| `rating` | int | 30–99 (sample data 30–97, so the ≥ 50 filter visibly hides about a quarter of the cards) |
| `rarity` | Rarity | From `BrowserConfig` |
| `position` | enum | Shown in the panel only. Not filtered. |
| `nation`, `club` | string | Shown in the panel only. Fictional. |
| `stats` | PAC, SHO, PAS, DRI, DEF, PHY | Shown in the panel |
| `portrait` | Sprite | From a sprite atlas |

Rarity values: Common, Rare, Epic, Legendary. **[call]** The list lives in `BrowserConfig`, so names and colours can change without code.

### 6.2 Owned player (in `owned.json`)

```json
{
  "version": 1,
  "players": [
    { "instanceId": "a1b2c3", "playerId": "p_017", "acquiredAt": "2026-12-04T10:00:00Z", "isNew": false }
  ]
}
```

- `instanceId` is unique per owned entry. Selection follows `instanceId`.
- Duplicates are allowed: two entries can share a `playerId`. Owner decision: each copy has its own `instanceId`, so a future iteration can track what happens to one copy (for example, when the player sells it) without touching the other.

### 6.3 Load and save

- Save file: `Application.persistentDataPath/owned.json`.
- First run, or no save file: load the starter squad `TextAsset` from `BrowserConfig`. **[call]**
- Save after every add or remove.
- Validation on load:
  - An entry whose `playerId` is not in `PlayerDatabase` is skipped, with a warning in the log.
  - A duplicate `instanceId` gets a new ID, with a warning.
  - A file that cannot be read or parsed: log an error and fall back to the starter squad. Do not overwrite the broken file until the next successful save. **[call]**
- A debug key resets the save to the starter squad.

## 7. Behaviour

### 7.1 Sort

Owner decision: sorting is by rating only, with one toggle for the direction.

| Toggle | Order | Tie-break |
|---|---|---|
| On (default) | Rating high to low | Name A to Z, then `instanceId` |
| Off | Rating low to high | Name A to Z, then `instanceId` |

The tie-break always ends on `instanceId`, so the order is stable and the same on every run.

### 7.2 Filter

- Owner decision: one toggle, "Rating 50+". On shows only players with rating ≥ 50; off shows all. Default: off.
- The threshold (50) lives in `BrowserConfig`, so it can change without code.
- The header shows the count of visible players out of all owned players.

### 7.3 Selection

- Selection is stored as `instanceId`.
- After a sort, the same player stays selected.
- After a filter removes the selected player, the selection moves to the item at the nearest index in the new list.
- When the visible list is empty: no selection, show "No players match" and a "Show all" action (turns the filter off) that takes focus.
- On first load: select the first visible player.

### 7.4 Runtime add and remove

- `InventorySystem.Add` takes a batch. One batch sends one event, and the grid rebuilds once.
- New entries have `isNew = true`. The card shows a "new" badge until the player selects that card. Clearing the flag goes through `InventorySystem` and is saved. **[call]**
- Adding players does not change the selection or the scroll position.
- Debug key "open pack" adds 1–5 random definitions from `PlayerDatabase`, then saves.

## 8. Layout and screen states

```
Closed:   [        ┌── grid ──┐        ]
Open:     [ ┌── grid ──┐   ┌─ panel ─┐ ]
```

- Canvas: Screen Space - Camera (as built in `Scene_Main`). Canvas Scaler: Scale With Screen Size, reference 1920×1080, **Match = Height** (owner decision). The canvas height stays 1080 units; the width grows on wider screens, so the grid gets more columns.
- Main Camera: Post Processing off. The Screen Space - Camera canvas is drawn before URP post-processing, so bloom and colour grading would otherwise change the UI colours.
- Card art: 8 card sprites in `Assets/Players`, packed into `Atlas_PlayerCards` (Sprite Atlas V2). Confirmed in the Frame Debugger: cards draw from the 2048×2048 atlas texture.
- Scene objects (owner's layout): `Header`, `Filter_Sort`, `Player_Panel` with children `Player_List` (grid) and `Sliding_Panel` (detail panel). `Player_Panel` has the `BrowserLayout` role.
- Panel closed: the grid is centred.
- Enter on a card: the panel slides in from the right and the grid slides left, at the same time.
- Esc: the panel slides out to the right and the grid slides back to the centre.
- One Animator on `Player_Panel` (`Controller_Slide`, states `SLIDE_OFF_SCREEN` / `SLIDE_ON_SCREEN`) moves both the grid and the panel. It uses one bool, `IsMenuSlided` (owner's name for `PanelOpen`), not triggers, so a fast Esc during the opening animation reverses cleanly.
- The clips animate **anchors (x only)**, not positions. Anchors are fractions of the parent, so the same clips are correct at every aspect ratio with Match Height. Values (from the owner's layout):

  | Object | Closed (anchor min x → max x) | Open |
  |---|---|---|
  | `Player_List` | 0.3 → 0.7 (centred) | 0.06 → 0.46 (owner's values) |
  | `Sliding_Panel` | 1.0 → 1.277 (just off the right edge) | 0.723 → 1.0 |

- `Sliding_Panel` has a `CanvasGroup`. The clips also animate its alpha. When closed, `interactable` and `blocksRaycasts` are off, so keyboard focus cannot enter the hidden panel.
- Transitions: Exit Time off, about 0.25 s, interruptible. **[call]**
- Clips address children by name. Renaming `Player_List` or `Sliding_Panel` breaks them.
- The grid does not reflow when the panel opens or closes. `Player_List` keeps the same width in both states (only its position changes). The column count comes from the width of `Player_List`, which grows on wider screens.
- The grid container is not a child of a Layout Group. A Layout Group would override the positions the Animator sets. Cards inside the grid may use a layout.
- Narrow screens: with anchor fractions, 4:3 still fits two columns of cards. The overlay rule (panel lays over the grid, grid does not move) is kept only as a fallback if the aspect-ratio pass shows that one column does not fit. **[call]**
- Header: title and count. Bar below (`Filter_Sort`): two toggles, sort direction and "Rating 50+".

## 9. Input and navigation

- Input System UI input module.
- Grid cells use explicit navigation links set by `GridView` from the column count. Automatic navigation is not used, because it breaks with pooled cards.
- Arrow keys move the selection. The grid scrolls to keep the selected card in view.
- Focus sync **[call]**: the EventSystem's selected object is the keyboard focus. `CardView.OnSelect` sends `Select(instanceId)` to `BrowserState`. When `BrowserState` changes the selection itself (filter fallback, first load), `GridView` sets the EventSystem selection to match. `BrowserState` does not emit `SelectionChanged` when the selection did not change, so the two sides cannot loop.
- Up from the top row moves focus to the toggle bar. Left/Right moves between the two toggles. Enter flips the focused toggle. Down from the bar returns focus to the last selected card.
- Enter on a card opens the panel. Focus stays on the card.
- Arrows while the panel is open still browse. The panel content updates on each move.
- Esc: if the panel is open, close it. Otherwise, no action.
- Debug keys: open pack, reset save. Key choice is left to the builder.

## 10. Animation

- `BrowserLayout` Animator: panel and grid slide (section 8).
- Cards: selection shown by the `img_Select` overlay (section 11); the `Selectable` transition is None.
- "New" badge (`Txt_New`): optional short pulse Animator.

## 11. Selection shader (after the logic works)

- Owner decision: each card has its own overlay (`img_Select`). `CardView` activates it only on the selected card, so at most one overlay draws. The rarity colour goes in `Image.color`; the shader reads it as vertex colour, so every overlay shares one material.
- The shader starts from the source of Unity's default UI shader, so it keeps stencil masking and rect clipping. Without them, the highlight draws outside the scroll area.
- Ideas: a pulsing outline glow, a light sweep, a colour from the rarity in `BrowserConfig`.
- UNVERIFIED — whether Shader Graph can target uGUI in this Unity version. `ShaderGraphSettings.asset` exists, but `com.unity.shadergraph` is not listed in `manifest.json`. Check before this step. Fallback: a hand-written shader.

## 12. Tests (EditMode, Test Framework 1.6.0)

- `BrowserState`: both sort directions and the tie-break; filter on/off and the threshold boundary (49 hidden, 50 shown); selection kept after sort; selection fallback after filter; empty state; add batch keeps selection.
- `InventorySystem`: add and remove batches emit one event each; duplicate `instanceId` handling.
- `JsonOwnedStore`: valid file; unknown `playerId` skipped; broken file falls back to the starter squad.

## 13. Stretch, in order

1. Selection shader (planned, after the logic).
2. Collection-book screen: a second `BrowserState` on `PlayerDatabase`, same views.
3. A video in the detail panel (`com.unity.modules.video` is installed).

## 14. Suggested time budget (4 hours)

| Block | Time |
|---|---|
| Data: SOs, sample data, JSON store with validation | 0:40 |
| Assembly definitions, `InventorySystem`, `BrowserState`, `ScreenState` + tests | 1:00 |
| Grid, cards, pooling, explicit navigation, scroll-to-selected | 0:50 |
| Header, two toggles, detail panel, empty state | 0:20 |
| Layout Animator, card transitions, aspect-ratio checks | 0:30 |
| Selection shader | 0:20 |
| Buffer | 0:20 |

## 15. Interview walkthrough (35–40 minutes)

1. The architecture diagram and the one-way data flow (5 min).
2. Live demo: keyboard browse, sort, filter, Enter/Esc panel, open pack at runtime (10 min).
3. Aspect ratios: 16:9, 21:9, 4:3 (3 min).
4. Code: `BrowserState` and the tests (10 min).
5. The shader and how it listens to selection (5 min).
6. Questions.

## 16. Open questions

No open decisions. Facts to check at build start:

1. Resolved — TextMeshPro ships inside `com.unity.ugui` 2.0.0. Add its runtime assembly to `FC.Inventory.UI` references.
2. UNVERIFIED — that test assemblies cannot reference `Assembly-CSharp` (section 5.4).
3. UNVERIFIED — whether Shader Graph can target uGUI in this Unity version (section 11).

## 17. Left to the builder

- Folder layout under `Assets/`.
- Exact debug keys.
- Card size and the timing curves of the animations.
- Sample data generation: by hand, or with a small editor menu item that fills `PlayerDatabase`.
