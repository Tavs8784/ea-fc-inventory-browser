# FC Inventory Browser Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build a keyboard-driven, event-driven Unity uGUI inventory browser for owned FC player items, loaded from a ScriptableObject catalogue and a JSON save file.

**Architecture:** Plain C# core (`InventorySystem` → `BrowserState`, plus `ScreenState`) in the `FC.Inventory.Core` assembly emits C# events. uGUI views in `FC.Inventory.UI` listen and send commands back. One `Bootstrap` MonoBehaviour, on an empty `GameManager` GameObject, only wires everything; it holds no UI logic. The existing Animator on `Player_Panel` drives the panel/grid slide from one bool.

**Tech Stack:** Unity `6000.3.6f1`, URP `17.3.0`, uGUI `2.0.0`, Input System `1.18.0`, Test Framework `1.6.0` (NUnit), `JsonUtility`.

**Spec:** `docs/2026-12-04-inventory-browser-design.md`

## Global Constraints

- No new packages. Only packages already in `Packages/manifest.json`.
- Assemblies: `FC.Inventory.Core` (Unity engine only, no uGUI, no Input System), `FC.Inventory.UI` (Core, uGUI, Input System), `FC.Inventory.Tests.EditMode` (Core, Test Framework, Editor platform only).
- Namespaces match assemblies: `FC.Inventory.Core`, `FC.Inventory.UI`, `FC.Inventory.Tests`.
- Folder layout follows the owner's root-level folders: scripts in `Assets/Scripts/{Core,UI,Tests/EditMode,Editor}`, data in `Assets/Data`, prefabs in `Assets/Prefabs`, shaders in `Assets/Shaders`; existing `Assets/Animations`, `Assets/Animators`, `Assets/Players`, `Assets/Textures/Atlas`. Scene: existing `Assets/Scenes/Scene_Main.unity`. Move assets only inside the Unity Editor (keeps `.meta` GUIDs).
- `GameManager`: empty root GameObject in `Scene_Main` with the `Bootstrap` component only. No singleton, no `DontDestroyOnLoad`, no `GameManager.Instance`.
- Event mechanism: plain C# `event Action<...>`. Views subscribe in `OnEnable`, unsubscribe in `OnDisable`.
- Fictional player names, nations and clubs only. No real players, clubs or badges.
- Rarity list, lowest to highest: Common, Rare, Epic, Legendary (ids `common`, `rare`, `epic`, `legendary`).
- Filter: one toggle, rating ≥ 50 (`BrowserConfig.ratingFilterThreshold = 50`, inclusive), default off. Rating range 30–99; sample data 30–97.
- Sort: rating only. One toggle: on (default) = rating high→low, off = rating low→high. Tie-break in both directions: name A→Z (`StringComparer.OrdinalIgnoreCase`), then `instanceId` (ordinal).
- `Filter_Sort` holds two uGUI `Toggle`s with TMP labels: `Tgl_SortRating` (label "Rating ↓" / "Rating ↑") and `Tgl_Filter50` (label "Rating 50+"). Names are a call; keep them stable once built.
- Save file: `Path.Combine(Application.persistentDataPath, "owned.json")`, format version `1`.
- Canvas: Screen Space - Camera. Canvas Scaler: Scale With Screen Size, reference 1920×1080, Match Width Or Height = `1` (height).
- Scene object names (already in `Scene_Main`): `Header`, `Filter_Sort`, `Player_Panel` › `Player_List`, `Sliding_Panel`. Do not rename them; the Animator clips address them by name. Card mock-up: `Player_List` › `p_Player` › `img_PlayerCard`, `Txt_Name`, `Txt_Rank` (rating), `Txt_Rarity`.
- Slide anchors (x min → max), from the owner's clips: `Player_List` closed 0.3→0.7, open 0.06→0.46; `Sliding_Panel` closed 1.0→1.277, open 0.723→1.0.
- Panel Animator: `Assets/Animators/Controller_Slide.controller`, states `SLIDE_OFF_SCREEN` (closed, default) and `SLIDE_ON_SCREEN` (open), bool parameter `IsMenuSlided` (the owner's name; the spec calls it `PanelOpen`). No triggers.
- Main Camera: Post Processing off. The Screen Space - Camera canvas is drawn before URP post-processing, so bloom and colour grading would change the UI (seen in the Frame Debugger: `DrawTransparentObjects` › `Canvas.RenderSubBatch`, then `Bloom`).
- Card art: 8 sprites `Assets/Players/Tex_Ui_Player_*.png` (504×694, Single), packed by `Assets/Textures/Atlas/Atlas_PlayerCards.spriteatlasv2` (packs the `Assets/Players` folder). Sprite Atlas Mode = V2 - Enabled. Confirmed in the Frame Debugger: the card draws from a 2048×2048 DXT5 atlas texture.
- TextMeshPro ships inside `com.unity.ugui` 2.0.0 (`Library/PackageCache/com.unity.ugui@b9d1dd437cb9/Runtime/TMP/TextMeshProUGUI.cs`). Use `TMP_Text`.
- Commit steps run only after the owner has said commits are OK for this run (owner's global rule). Every commit step stages with `git add Assets ProjectSettings docs` before `git commit`.
- Addition to the spec: `InventorySystem` also raises `ItemUpdated(InventoryItem)` when the "new" flag clears, so a card can drop its badge without a full rebuild.

## Review Focus

1. **The filter turns on while the selected player is below 50 and the panel is open:** the selection moves to the nearest visible player, so the panel never shows a hidden player. Pinned in Task 4 (`Filter_RemovingSelected_FallsBackToNearestIndex`).
2. **Open pack while a filter hides the new players:** count goes up, visible list and selection do not change, focus does not move. Pinned in Task 4 (`Add_FilteredOutItems_KeepsVisibleAndSelection`).
3. **A rating exactly at the threshold:** 50 shows, 49 hides. Pinned in Task 4 (`Filter_ThresholdIsInclusive`).
4. **`Remove` / `MarkSeen` with an unknown `instanceId`:** no-op, no event, no save. Pinned in Task 3 (`Remove_UnknownId_NoEvent`, `MarkSeen_UnknownId_NoEvent`).
5. **Save fails (bad path, no permission):** log an error, keep the in-memory inventory, do not throw. Pinned in Task 2 (`Save_UnwritablePath_LogsErrorAndDoesNotThrow`).

---

### Task 0: Pre-flight checks (no code)

Facts the spec marks UNVERIFIED. Results decide small details in later tasks. Record each result as a short note at the bottom of this plan.

- [ ] **Step 1:** TextMeshPro is confirmed inside `com.unity.ugui` 2.0.0 (Global Constraints). Find the exact runtime assembly name that contains `TMPro` in `Library/PackageCache/com.unity.ugui@b9d1dd437cb9/` (its `.asmdef`), and add it to the `FC.Inventory.UI` references.
- [ ] **Step 2:** Confirm in the official Unity Test Framework 1.6 docs that test assemblies cannot reference `Assembly-CSharp`. Record the doc URL.
- [ ] **Step 3:** Check whether Shader Graph is resolved in `Packages/packages-lock.json` and whether it offers a Canvas/UI target in this version. Result decides Task 10: Shader Graph or hand-written shader.
- [ ] **Step 4:** Confirm that uGUI `Toggle` in `com.unity.ugui` 2.0.0 has `SetIsOnWithoutNotify(bool)` and an `onValueChanged` event (read `Toggle.cs` in `Library/PackageCache/com.unity.ugui@b9d1dd437cb9`). Task 7 Step 3 uses both.
- [ ] **Step 5:** The scene's `InputSystemUIInputModule` currently uses the package's `DefaultInputActions` asset, not `Assets/InputSystem_Actions.inputactions`. Check both for a `UI` map with `Navigate`, `Submit`, `Cancel`, record the exact names, and choose one asset for the module and for `ShortcutsInput` (Task 7 Step 5).
- [ ] **Step 6:** Find the Unity editor binary for `6000.3.6f1` (Unity Hub install path). Export it as `UNITY` for the test command:

```bash
export UNITY="<path from Step 6>/Unity.app/Contents/MacOS/Unity"
```

**Test command used by every task** (Editor must be closed; else use Window › General › Test Runner › EditMode › Run All):

```bash
"$UNITY" -batchmode -nographics -projectPath /Users/tavi/Staff/MyRepos/EA/EA -runTests -testPlatform EditMode -testResults /Users/tavi/Staff/MyRepos/EA/EA/Temp/editmode-results.xml -logFile -
```

Expected on pass: exit code `0`, results file shows `result="Passed"`.

---

### Task 1: Assemblies and data types

**Files:**
- Create: `Assets/Scripts/Core/FC.Inventory.Core.asmdef`
- Create: `Assets/Scripts/UI/FC.Inventory.UI.asmdef`
- Create: `Assets/Scripts/Tests/EditMode/FC.Inventory.Tests.EditMode.asmdef`
- Create: `Assets/Scripts/Core/Data/PlayerDefinition.cs` (with `Position`, `PlayerStats`)
- Create: `Assets/Scripts/Core/Data/RarityDefinition.cs`
- Create: `Assets/Scripts/Core/Data/IPlayerCatalog.cs`
- Create: `Assets/Scripts/Core/Data/PlayerDatabase.cs`
- Create: `Assets/Scripts/Core/Data/BrowserConfig.cs`
- Test: `Assets/Scripts/Tests/EditMode/TestDoubles.cs`, `Assets/Scripts/Tests/EditMode/DataTests.cs`

**Interfaces:**
- Produces:
  - `enum Position { GK, CB, LB, RB, CDM, CM, CAM, LW, RW, ST }`
  - `[Serializable] struct PlayerStats { public int pac, sho, pas, dri, def, phy; }`
  - `[Serializable] class PlayerDefinition { public string playerId; public string displayName; public int rating; public string rarityId; public Position position; public string nation; public string club; public PlayerStats stats; public Sprite portrait; }`
  - `[Serializable] class RarityDefinition { public string id; public string displayName; public Color color; }`
  - `interface IPlayerCatalog { IReadOnlyList<PlayerDefinition> All { get; } bool TryGet(string playerId, out PlayerDefinition definition); }`
  - `class PlayerDatabase : ScriptableObject, IPlayerCatalog` — serialized `List<PlayerDefinition> players`; lookup dictionary built on first use and rebuilt in `OnValidate`.
  - `class BrowserConfig : ScriptableObject` — serialized `List<RarityDefinition> rarities` (lowest→highest), `int ratingFilterThreshold = 50`, `TextAsset starterSquad`, `float cardSpacing = 40`; method `bool TryGetRarity(string rarityId, out RarityDefinition rarity)` (used for display colour; unknown id → false, the view falls back to white).
  - Test helpers in `TestDoubles.cs`: `static PlayerDefinition Def(string id, string name, int rating, string rarityId)`, `class FakeCatalog : IPlayerCatalog` (ctor `params PlayerDefinition[]`).

- [ ] **Step 1: Create the three `.asmdef` files** with the names and references in Global Constraints. Tests asmdef: `"includePlatforms": ["Editor"]`, `"defineConstraints": ["UNITY_INCLUDE_TESTS"]`, references `FC.Inventory.Core`, `UnityEngine.TestRunner`, `UnityEditor.TestRunner`, `"overrideReferences": true`, `"precompiledReferences": ["nunit.framework.dll"]`.

- [ ] **Step 2: Write the failing tests** (`DataTests.cs`)

```csharp
[Test] public void PlayerDatabase_TryGet_FindsById() {
    var db = ScriptableObject.CreateInstance<PlayerDatabase>();
    db.players = new List<PlayerDefinition> { TestDoubles.Def("p1", "Ana", 80, "rare") };
    Assert.IsTrue(db.TryGet("p1", out var d));
    Assert.AreEqual("Ana", d.displayName);
    Assert.IsFalse(db.TryGet("nope", out _));
}
[Test] public void BrowserConfig_TryGetRarity_FindsById_UnknownIsFalse() {
    var c = ScriptableObject.CreateInstance<BrowserConfig>();
    c.rarities = new List<RarityDefinition> { new() { id = "common" }, new() { id = "rare", displayName = "Rare" } };
    Assert.IsTrue(c.TryGetRarity("rare", out var r));
    Assert.AreEqual("Rare", r.displayName);
    Assert.IsFalse(c.TryGetRarity("mythic", out _));
}
```

- [ ] **Step 3: Run the test command.** Expected: FAIL (compile errors: types not defined).
- [ ] **Step 4: Implement the types** listed in Interfaces. Add `[CreateAssetMenu(menuName = "FC Inventory/Player Database")]` and `[CreateAssetMenu(menuName = "FC Inventory/Browser Config")]`.
- [ ] **Step 5: Run the test command.** Expected: PASS.
- [ ] **Step 6: Commit**

```bash
git add Assets
git commit -m "feat: add assemblies and player data types"
```

---

### Task 2: JSON owned store

**Files:**
- Create: `Assets/Scripts/Core/Save/OwnedSaveData.cs`
- Create: `Assets/Scripts/Core/Save/IOwnedStore.cs`
- Create: `Assets/Scripts/Core/Save/JsonOwnedStore.cs`
- Test: `Assets/Scripts/Tests/EditMode/JsonOwnedStoreTests.cs`; add `MemoryStore` to `TestDoubles.cs`

**Interfaces:**
- Produces:
  - `[Serializable] class OwnedPlayerRecord { public string instanceId; public string playerId; public string acquiredAt; /* ISO 8601 UTC */ public bool isNew; }`
  - `[Serializable] class OwnedSaveData { public int version = 1; public List<OwnedPlayerRecord> players = new(); }`
  - `interface IOwnedStore { OwnedSaveData Load(); void Save(OwnedSaveData data); OwnedSaveData LoadStarter(); }`
  - `class JsonOwnedStore : IOwnedStore` — ctor `(string savePath, string starterJson)`.
  - Test helper: `class MemoryStore : IOwnedStore` — public `OwnedSaveData Data`, `int SaveCount`; `Load` returns a deep copy of `Data`, `Save` stores a copy and increments `SaveCount`.

Behaviour: `Load()` — file missing → `LoadStarter()`. File unreadable or JSON invalid or `players == null` → `Debug.LogError`, return `LoadStarter()`, do **not** touch the file. `LoadStarter()` — parse `starterJson`; if that fails, log error and return empty `OwnedSaveData`. `Save()` — write to `savePath + ".tmp"`, then replace `savePath`; on any IO exception log error, do not throw.

- [ ] **Step 1: Write the failing tests** (setup: temp folder under `Application.temporaryCachePath`, deleted in `[TearDown]`; `path` = `owned.json` in it; `starter` = JSON with 2 records; `data3` = `OwnedSaveData` with records `i1`, `i2` (`isNew = true`), `i3`; `store = new JsonOwnedStore(path, starter)`)

```csharp
[Test] public void Load_MissingFile_ReturnsStarter()            { /* starter has 2 players */ Assert.AreEqual(2, store.Load().players.Count); }
[Test] public void SaveThenLoad_RoundTrips()                     { store.Save(data3); var r = store.Load(); Assert.AreEqual(3, r.players.Count); Assert.AreEqual("i2", r.players[1].instanceId); Assert.IsTrue(r.players[1].isNew); }
[Test] public void Load_BrokenJson_ReturnsStarterAndKeepsFile()  { File.WriteAllText(path, "{oops"); LogAssert.Expect(LogType.Error, new Regex("owned")); Assert.AreEqual(2, store.Load().players.Count); Assert.AreEqual("{oops", File.ReadAllText(path)); }
[Test] public void LoadStarter_BrokenStarter_ReturnsEmpty()      { var s = new JsonOwnedStore(path, "nope"); LogAssert.Expect(LogType.Error, new Regex("starter")); Assert.AreEqual(0, s.LoadStarter().players.Count); }
[Test] public void Save_UnwritablePath_LogsErrorAndDoesNotThrow(){ var s = new JsonOwnedStore("/nonexistent-dir/x/owned.json", starter); LogAssert.Expect(LogType.Error, new Regex("save")); Assert.DoesNotThrow(() => s.Save(data3)); }
```

- [ ] **Step 2: Run the test command.** Expected: FAIL (types not defined).
- [ ] **Step 3: Implement** the types in Interfaces with the Behaviour above. Error messages contain the words `owned` (load), `starter` (starter parse) and `save` (write) so the tests can match them.
- [ ] **Step 4: Run the test command.** Expected: PASS.
- [ ] **Step 5: Commit** — `git commit -m "feat: add JSON owned store with validation"`

---

### Task 3: InventorySystem

**Files:**
- Create: `Assets/Scripts/Core/Inventory/InventoryItem.cs`
- Create: `Assets/Scripts/Core/Inventory/InventorySystem.cs`
- Test: `Assets/Scripts/Tests/EditMode/InventorySystemTests.cs`

**Interfaces:**
- Consumes: `IPlayerCatalog`, `IOwnedStore`, `OwnedSaveData`, `OwnedPlayerRecord` (Tasks 1–2).
- Produces:
  - `class InventoryItem { public string InstanceId { get; } public PlayerDefinition Definition { get; } public DateTime AcquiredAt { get; } public bool IsNew { get; internal set; } }` — ctor `(string instanceId, PlayerDefinition definition, DateTime acquiredAt, bool isNew)`.
  - `class InventorySystem` — ctor `(IPlayerCatalog catalog, IOwnedStore store, Func<string> newInstanceId, Func<DateTime> utcNow)`.
  - `IReadOnlyList<InventoryItem> Items { get; }`
  - `void Load()` → raises `ItemsLoaded(Items)`.
  - `IReadOnlyList<InventoryItem> Add(IReadOnlyList<PlayerDefinition> definitions)` → new items with fresh `instanceId`, `IsNew = true`; one save; raises `ItemsAdded(batch)` once. Empty input: no save, no event.
  - `void Remove(IReadOnlyCollection<string> instanceIds)` → removes known ids; one save; raises `ItemsRemoved(removed)` once. No known ids: no save, no event.
  - `void MarkSeen(string instanceId)` → if found and `IsNew`, set false, save, raise `ItemUpdated(item)`. Else no-op.
  - `void ResetToStarter()` → replace items from `store.LoadStarter()`, save, raise `ItemsLoaded`.
  - Events: `event Action<IReadOnlyList<InventoryItem>> ItemsLoaded, ItemsAdded, ItemsRemoved; event Action<InventoryItem> ItemUpdated;`

Load rules: record with `playerId` not in catalog → `Debug.LogWarning` (contains the `playerId`), skip. Record with `instanceId` already seen, or empty → `Debug.LogWarning`, assign `newInstanceId()`, and save once at the end of `Load`. `acquiredAt` that does not parse → `utcNow()`.

- [ ] **Step 1: Write the failing tests**

```csharp
[Test] public void Load_ResolvesRecordsAgainstCatalog()       { inv.Load(); Assert.AreEqual(2, inv.Items.Count); Assert.AreEqual("Ana", inv.Items[0].Definition.displayName); }
[Test] public void Load_UnknownPlayerId_SkippedWithWarning()  { store.Data.players.Add(Rec("i9", "ghost")); LogAssert.Expect(LogType.Warning, new Regex("ghost")); inv.Load(); Assert.IsFalse(inv.Items.Any(i => i.InstanceId == "i9")); }
[Test] public void Load_DuplicateInstanceId_GetsNewIdAndSaves(){ store.Data.players.Add(Rec("i1", "p2")); LogAssert.Expect(LogType.Warning, new Regex("i1")); inv.Load(); Assert.AreEqual(3, inv.Items.Select(i => i.InstanceId).Distinct().Count()); Assert.AreEqual(1, store.SaveCount); }
[Test] public void Add_Batch_OneEventOneSave_ItemsAreNew()    { inv.Load(); int ev = 0; inv.ItemsAdded += _ => ev++; var added = inv.Add(new[] { p1, p1, p2 }); Assert.AreEqual(1, ev); Assert.AreEqual(1, store.SaveCount); Assert.AreEqual(3, added.Count); Assert.IsTrue(added.All(i => i.IsNew)); Assert.AreEqual(3, added.Select(i => i.InstanceId).Distinct().Count()); }
[Test] public void Add_Empty_NoEventNoSave()                  { inv.Load(); int ev = 0; inv.ItemsAdded += _ => ev++; inv.Add(Array.Empty<PlayerDefinition>()); Assert.AreEqual(0, ev); Assert.AreEqual(0, store.SaveCount); }
[Test] public void Remove_Batch_OneEvent()                    { inv.Load(); int ev = 0; inv.ItemsRemoved += _ => ev++; inv.Remove(new[] { "i1", "i2" }); Assert.AreEqual(1, ev); Assert.AreEqual(0, inv.Items.Count); }
[Test] public void Remove_UnknownId_NoEvent()                 { inv.Load(); int ev = 0; inv.ItemsRemoved += _ => ev++; inv.Remove(new[] { "zzz" }); Assert.AreEqual(0, ev); Assert.AreEqual(0, store.SaveCount); }
[Test] public void MarkSeen_ClearsNewSavesAndRaises()         { inv.Load(); var it = inv.Add(new[] { p1 })[0]; int ev = 0; inv.ItemUpdated += _ => ev++; inv.MarkSeen(it.InstanceId); Assert.IsFalse(it.IsNew); Assert.AreEqual(1, ev); Assert.AreEqual(2, store.SaveCount); }
[Test] public void MarkSeen_UnknownId_NoEvent()               { inv.Load(); int ev = 0; inv.ItemUpdated += _ => ev++; inv.MarkSeen("zzz"); Assert.AreEqual(0, ev); }
[Test] public void ResetToStarter_ReplacesItemsAndRaisesLoaded() { inv.Load(); inv.Add(new[] { p1 }); int ev = 0; inv.ItemsLoaded += _ => ev++; inv.ResetToStarter(); Assert.AreEqual(1, ev); Assert.AreEqual(starterCount, inv.Items.Count); }
```

Setup: `FakeCatalog(p1 "Ana", p2 "Bo")`, `MemoryStore` with records `i1→p1`, `i2→p2`, ids from a counter (`"n1"`, `"n2"`, …), fixed clock.

- [ ] **Step 2: Run the test command.** Expected: FAIL.
- [ ] **Step 3: Implement** `InventoryItem` and `InventorySystem` per Interfaces and Load rules. Save converts items back to `OwnedSaveData` (ISO 8601 `"o"` format for `acquiredAt`).
- [ ] **Step 4: Run the test command.** Expected: PASS.
- [ ] **Step 5: Commit** — `git commit -m "feat: add InventorySystem with batch events"`

---

### Task 4: BrowserState

**Files:**
- Create: `Assets/Scripts/Core/Browser/BrowserQuery.cs`, `BrowserState.cs`
- Test: `Assets/Scripts/Tests/EditMode/BrowserStateTests.cs`

**Interfaces:**
- Consumes: `InventorySystem` and its events, `InventoryItem` (Task 3).
- Produces:
  - `readonly struct BrowserQuery : IEquatable<BrowserQuery> { public bool SortDescending { get; } public bool RatingFilterOn { get; } public static BrowserQuery Default /* SortDescending true, RatingFilterOn false */; public BrowserQuery WithSortDescending(bool value); public BrowserQuery WithRatingFilter(bool value); }` — value equality so "unchanged" can be detected.
  - `class BrowserState : IDisposable` — ctor `(InventorySystem inventory, int ratingFilterThreshold)`; subscribes to all four inventory events; `Dispose()` unsubscribes.
  - State: `BrowserQuery Query`, `IReadOnlyList<InventoryItem> Visible`, `InventoryItem Selected` (null = none), `int TotalCount`.
  - Commands: `SetSortDescending(bool descending)`, `SetRatingFilter(bool on)`, `Select(string instanceId)`.
  - Events: `event Action<IReadOnlyList<InventoryItem>> ViewChanged; event Action<InventoryItem> SelectionChanged; event Action<BrowserQuery> QueryChanged;`

Rules (from spec §7):
- Every command and every inventory event recomputes `Visible` once and raises `ViewChanged` once. Query commands also raise `QueryChanged`. A command that does not change the query raises nothing.
- Filter: when `RatingFilterOn`, keep items with `rating >= ratingFilterThreshold`; when off, keep all.
- Sort: by `rating` (descending or ascending per `SortDescending`), then the tie-break in Global Constraints (same in both directions).
- Selection after recompute: keep `Selected` if its `InstanceId` is still visible; else pick `Visible[min(oldIndex, Visible.Count - 1)]` where `oldIndex` is the old item's index in the previous `Visible`; empty → null. On `ItemsLoaded` with nothing selected → `Visible[0]`.
- Raise `SelectionChanged` only when the selected `InstanceId` changes (null counts as a value).
- `Select(id)`: ignore ids not in `Visible`. If the item `IsNew`, call `inventory.MarkSeen(id)`.
- `ItemUpdated`: no recompute; raise `ViewChanged` only if the item is visible (so the card can drop its badge).

- [ ] **Step 1: Write the failing tests** (setup: inventory with `MemoryStore` + `FakeCatalog`, threshold `50`; base items: Ana 85, Bo 85, Cy 70, Dee 50, Eli 49)

```csharp
[Test] public void Default_SortsRatingDesc_TieByName()             { CollectionAssert.AreEqual(new[] { "Ana", "Bo", "Cy", "Dee", "Eli" }, Names()); }
[Test] public void SortAscending_RatingLowToHigh_TieByName()        { bs.SetSortDescending(false); CollectionAssert.AreEqual(new[] { "Eli", "Dee", "Cy", "Ana", "Bo" }, Names()); }
[Test] public void Sort_FinalTieBreak_IsInstanceId()               { /* two copies of Ana */ inv.Add(new[] { ana }); var copies = bs.Visible.Where(i => i.Definition.displayName == "Ana").ToList(); Assert.Less(string.CompareOrdinal(copies[0].InstanceId, copies[1].InstanceId), 0); }
[Test] public void Filter_On_HidesBelowThreshold()                  { bs.SetRatingFilter(true); Assert.IsTrue(bs.Visible.All(i => i.Definition.rating >= 50)); Assert.AreEqual(total, bs.TotalCount); }
[Test] public void Filter_ThresholdIsInclusive()                    { bs.SetRatingFilter(true); Assert.IsTrue(Names().Contains("Dee")); Assert.IsFalse(Names().Contains("Eli")); }
[Test] public void Filter_Off_ShowsAll()                            { bs.SetRatingFilter(true); bs.SetRatingFilter(false); Assert.AreEqual(total, bs.Visible.Count); }
[Test] public void Sort_KeepsSelectedInstance()                    { bs.Select(idOf("Cy")); bs.SetSortDescending(false); Assert.AreEqual(idOf("Cy"), bs.Selected.InstanceId); }
[Test] public void Filter_RemovingSelected_FallsBackToNearestIndex(){ bs.Select(idOf("Eli")); var idx = bs.Visible.ToList().FindIndex(i => i.InstanceId == idOf("Eli")); bs.SetRatingFilter(true); Assert.AreEqual(bs.Visible[Math.Min(idx, bs.Visible.Count - 1)], bs.Selected); }
[Test] public void Filter_Empty_SelectsNone()                      { /* inventory with only Eli 49 */ bsLowOnly.SetRatingFilter(true); Assert.AreEqual(0, bsLowOnly.Visible.Count); Assert.IsNull(bsLowOnly.Selected); }
[Test] public void Load_SelectsFirstVisible()                      { Assert.AreEqual(bs.Visible[0], bs.Selected); }
[Test] public void Select_SameId_NoSelectionChanged()              { int ev = 0; bs.SelectionChanged += _ => ev++; bs.Select(bs.Selected.InstanceId); Assert.AreEqual(0, ev); }
[Test] public void Select_NewItem_MarksSeen()                      { var it = inv.Add(new[] { p1 })[0]; bs.Select(it.InstanceId); Assert.IsFalse(it.IsNew); }
[Test] public void Add_Batch_KeepsSelection_OneViewChanged()       { var sel = bs.Selected; int ev = 0; bs.ViewChanged += _ => ev++; inv.Add(new[] { p1, p2 }); Assert.AreEqual(1, ev); Assert.AreEqual(sel, bs.Selected); }
[Test] public void Add_FilteredOutItems_KeepsVisibleAndSelection() { bs.SetRatingFilter(true); var vis = bs.Visible.ToList(); var sel = bs.Selected; inv.Add(new[] { lowDef /* rating 40 */ }); CollectionAssert.AreEqual(vis, bs.Visible); Assert.AreEqual(sel, bs.Selected); Assert.AreEqual(total + 1, bs.TotalCount); }
[Test] public void Remove_Selected_FallsBackToNearest()            { var idx = 1; bs.Select(visibleAt(idx)); inv.Remove(new[] { visibleAt(idx) }); Assert.AreEqual(bs.Visible[Math.Min(idx, bs.Visible.Count - 1)], bs.Selected); }
[Test] public void SetSort_Unchanged_RaisesNothing()               { int ev = 0; bs.QueryChanged += _ => ev++; bs.ViewChanged += _ => ev++; bs.SetSortDescending(true); bs.SetRatingFilter(false); Assert.AreEqual(0, ev); }
[Test] public void Dispose_Unsubscribes()                          { bs.Dispose(); int ev = 0; bs.ViewChanged += _ => ev++; inv.Add(new[] { p1 }); Assert.AreEqual(0, ev); }
```

- [ ] **Step 2: Run the test command.** Expected: FAIL.
- [ ] **Step 3: Implement** `BrowserQuery`, `BrowserState` per Interfaces and Rules. One `Comparison<InventoryItem>` (rating, then tie-break), negated rating term for descending; `List.Sort` on a filtered copy.
- [ ] **Step 4: Run the test command.** Expected: PASS.
- [ ] **Step 5: Commit** — `git commit -m "feat: add BrowserState with sort, filter and selection rules"`

---

### Task 5: ScreenState, grid math, pack opener

**Files:**
- Create: `Assets/Scripts/Core/Screen/ScreenState.cs`
- Create: `Assets/Scripts/Core/Layout/GridMath.cs`
- Create: `Assets/Scripts/Core/Inventory/PackOpener.cs`
- Test: `Assets/Scripts/Tests/EditMode/ScreenStateTests.cs`, `GridMathTests.cs`, `PackOpenerTests.cs`

**Interfaces:**
- Produces:
  - `class ScreenState` — ctor `()`; `bool IsPanelOpen`; `void OpenPanel()`; `bool HandleCancel()` (returns true if consumed); `event Action<bool> PanelOpenChanged`.
  - `enum NavDirection { Up, Down, Left, Right }`
  - `static class GridMath` — `int Columns(float availableWidth, float cardWidth, float spacing)` (≥ 1); `int Neighbor(int index, int count, int columns, NavDirection dir)` (returns `-1` when there is no neighbour; Up from row 0 returns `-1`; Down into a short last row goes to the last item).
  - `static class PackOpener` — `IReadOnlyList<PlayerDefinition> Draw(IReadOnlyList<PlayerDefinition> pool, System.Random rng, int minCount = 1, int maxCount = 5)`; draws with replacement; empty pool → empty list.

`HandleCancel`: panel open → close it, raise `PanelOpenChanged(false)`, return true. Else false. `OpenPanel` when open: no event.

- [ ] **Step 1: Write the failing tests**

```csharp
[Test] public void HandleCancel_PanelOpen_ClosesAndRaises()               { s.OpenPanel(); bool? open = null; s.PanelOpenChanged += v => open = v; Assert.IsTrue(s.HandleCancel()); Assert.IsFalse(s.IsPanelOpen); Assert.AreEqual(false, open); }
[Test] public void HandleCancel_NothingOpen_NotConsumed()                  { Assert.IsFalse(s.HandleCancel()); }
[Test] public void OpenPanel_Twice_OneEvent()                              { int ev = 0; s.PanelOpenChanged += _ => ev++; s.OpenPanel(); s.OpenPanel(); Assert.AreEqual(1, ev); }
[Test] public void Columns_FitsWidth_AtLeastOne()                          { Assert.AreEqual(4, GridMath.Columns(1000, 200, 40)); Assert.AreEqual(1, GridMath.Columns(50, 200, 40)); }
[Test] public void Neighbor_Moves_AndEdges()                               { Assert.AreEqual(5, GridMath.Neighbor(1, 10, 4, NavDirection.Down)); Assert.AreEqual(-1, GridMath.Neighbor(2, 10, 4, NavDirection.Up)); Assert.AreEqual(-1, GridMath.Neighbor(4, 10, 4, NavDirection.Left)); Assert.AreEqual(9, GridMath.Neighbor(7, 10, 4, NavDirection.Down)); }
[Test] public void Draw_CountInRange_DeterministicWithSeed()               { var a = PackOpener.Draw(pool, new System.Random(7)); var b = PackOpener.Draw(pool, new System.Random(7)); Assert.That(a.Count, Is.InRange(1, 5)); CollectionAssert.AreEqual(a, b); }
[Test] public void Draw_EmptyPool_ReturnsEmpty()                           { Assert.AreEqual(0, PackOpener.Draw(new List<PlayerDefinition>(), new System.Random(1)).Count); }
```

`Columns(1000, 200, 40)`: `floor((1000 + 40) / (200 + 40)) = 4`. Left from the first item of a row returns `-1` (no wrap).

- [ ] **Step 2: Run the test command.** Expected: FAIL.
- [ ] **Step 3: Implement** the three types per Interfaces.
- [ ] **Step 4: Run the test command.** Expected: PASS.
- [ ] **Step 5: Commit** — `git commit -m "feat: add ScreenState, grid math and pack opener"`

---

### Task 6: Sample data and assets

**Files:**
- Create: `Assets/Scripts/Editor/PlayerDatabaseGenerator.cs` (no asmdef; Unity puts it in the default editor assembly, which sees the auto-referenced `FC.Inventory.Core`)
- Use (existing): `Assets/Players/Tex_Ui_Player_*.png` (8 card sprites) and `Assets/Textures/Atlas/Atlas_PlayerCards.spriteatlasv2`. No new art.
- Create (generated): `Assets/Data/PlayerDatabase.asset`, `Assets/Data/BrowserConfig.asset`, `Assets/Data/StarterSquad.json`

**Interfaces:**
- Consumes: `PlayerDatabase`, `BrowserConfig`, `OwnedSaveData` (Tasks 1–2).
- Produces: menu item `FC Inventory/Generate Sample Data` → 100 definitions, seed `12345`, ids `p_001`…`p_100`; fictional names from two in-file name lists; ratings 30–97; rarity from rating: `<50 common`, `50–69 rare`, `70–84 epic`, `≥85 legendary`; stats around the rating ±10, clamped 1–99; portraits round-robin from the 8 sprites in `Assets/Players` (loaded with `AssetDatabase.FindAssets("t:Sprite", new[] { "Assets/Players" })`, sorted by path). Starter squad: 24 records (`s_001`…`s_024`), including 2 duplicate `playerId`s and at least 6 players rated below 50 (so the filter visibly hides cards), `isNew = false`. Config: the four rarities with colours (common `#8C8C8C`, rare `#3A7BD5`, epic `#8E44AD`, legendary `#F1C40F`), `ratingFilterThreshold = 50`, `starterSquad` set.

- [ ] **Step 1: Implement the generator** per Interfaces. It overwrites existing generated assets after an `EditorUtility.DisplayDialog` confirm.
- [ ] **Step 2: Run the menu item** in the Editor. Expected: the three assets exist; `PlayerDatabase` shows 100 entries in the Inspector; `StarterSquad.json` has 24 records.
- [ ] **Step 3: Run the test command.** Expected: PASS (no regressions).
- [ ] **Step 4: Commit** — `git commit -m "feat: add sample data generator"`

---

### Task 7: Bootstrap, grid, cards, header, toggles, detail panel

Manual verification (spec has no PlayMode tests). Each step lists what to check in Play mode.

**Files:**
- Create: `Assets/Scripts/UI/Bootstrap.cs`
- Create: `Assets/Scripts/UI/Grid/CardView.cs`, `GridView.cs`
- Create: `Assets/Scripts/UI/Bar/SortToggleView.cs`, `FilterToggleView.cs`
- Create: `Assets/Scripts/UI/HeaderView.cs`, `DetailPanelView.cs`, `EmptyStateView.cs`
- Create: `Assets/Scripts/UI/Input/ShortcutsInput.cs`
- Modify (existing, owner-made): `Assets/Prefabs/p_Player.prefab` — root `p_Player` (200×384.6) with a `Selectable` (owner-added), children `img_PlayerCard`, `img_Select` (inactive selection overlay, gets the shader in Task 9), `Txt_Name` (auto-size 25–36.9), `Txt_Rank`, `Txt_Rarity`, `Txt_New` (inactive "NEW" label). Add: `CardView` on the root. Set the `Selectable` Transition to None (the overlay shows selection).
- Modify: `Assets/Scenes/Scene_Main.unity` (add `GameManager` with `Bootstrap`, Canvas Scaler, `Filter_Sort` toggles, `ScrollRect` in `Player_List`, Main Camera post-processing off)

**Interfaces:**
- Consumes: everything in Core (Tasks 1–5), generated assets (Task 6).
- Produces (used by Tasks 8–10):
  - `Bootstrap` (on the `GameManager` GameObject; serialized: `PlayerDatabase`, `BrowserConfig`, all views). Composition root only: it creates and connects objects and contains no sort, filter, selection, navigation or display code. `Awake`: builds `JsonOwnedStore(Path.Combine(Application.persistentDataPath, "owned.json"), config.starterSquad.text)`, `InventorySystem(db, store, () => Guid.NewGuid().ToString("N"), () => DateTime.UtcNow)`, `BrowserState(inventory, config.ratingFilterThreshold)`, `ScreenState()`; calls each view's `Init(...)`; then `inventory.Load()`. `OnDestroy`: `browser.Dispose()`. Public read-only properties `Inventory`, `Browser`, `ScreenState`, `Config`, `Database` (not `Screen`, which would hide `UnityEngine.Screen`).
  - `CardView : MonoBehaviour, ISelectHandler, ISubmitHandler` — `void Bind(InventoryItem item, RarityDefinition rarity)`; `string InstanceId`; `Selectable Selectable`; `event Action<CardView> Selected, Submitted`. Serialized refs to the prefab children: `Image portrait` (`img_PlayerCard`), `TMP_Text nameText` (`Txt_Name`), `TMP_Text ratingText` (`Txt_Rank`), `TMP_Text rarityText` (`Txt_Rarity`), `GameObject newBadge` (`Txt_New`) active when `item.IsNew`, `GameObject selectOverlay` (`img_Select`). `void SetSelected(bool selected)` toggles `selectOverlay` and sets its `Image.color` to the rarity colour (the Task 9 shader reads it as vertex colour, so all overlays share one material). `rarityText.color` = rarity colour. Card size comes from the prefab root's `RectTransform.rect.size` (one source of truth, not a config value). Raycast Target off on all children (keyboard-first; mouse is a non-goal).
  - `GridView` — `void Init(BrowserState browser, ScreenState screen, BrowserConfig config, Selectable barEntry)`; `event Action LayoutChanged`. On `SelectionChanged` it calls `SetSelected(false)` on the old card and `SetSelected(true)` on the new one.
  - `SortToggleView` — `void Init(BrowserState browser)`; serialized `Toggle toggle`, `TMP_Text label`. `toggle.onValueChanged` → `browser.SetSortDescending(isOn)`. `QueryChanged` → `toggle.SetIsOnWithoutNotify(q.SortDescending)` and label "Rating ↓" (on) / "Rating ↑" (off).
  - `FilterToggleView` — `void Init(BrowserState browser, int threshold)`; serialized `Toggle toggle`, `TMP_Text label`. `toggle.onValueChanged` → `browser.SetRatingFilter(isOn)`. `QueryChanged` → `toggle.SetIsOnWithoutNotify(q.RatingFilterOn)`; label `$"Rating {threshold}+"`.

Step details:

- [ ] **Step 1: Scene setup** on the existing hierarchy. Add an empty root GameObject `GameManager` for `Bootstrap`. Turn off Post Processing on the Main Camera. Set Canvas Scaler Match to `1` (height). Keep the existing EventSystem (`InputSystemUIInputModule`); point it at the actions from Task 0 Step 5. In `Filter_Sort`: two uGUI `Toggle`s, `Tgl_SortRating` and `Tgl_Filter50`, each with a TMP label (replace the placeholder "MY PLAYERS" text). In `Player_List`: add a `ScrollRect` with a `RectMask2D` viewport and a content object for the cards. Add a `CanvasGroup` to `Sliding_Panel`. `Player_List` and `Sliding_Panel` stay anchor-placed children of `Player_Panel`, **not** under a Layout Group. Check: Play mode shows the layout, no console errors.
- [ ] **Step 2: Bootstrap + GridView + CardView.** `GridView` listens to `ViewChanged`, reuses pooled `CardView`s (never `Destroy` during browse), `Columns = GridMath.Columns(scrollViewportWidth, cardPrefabWidth, config.cardSpacing)` (the `ScrollRect` viewport inside `Player_List`; its width does not change when the panel opens) recomputed on `OnRectTransformDimensionsChange` (raise `LayoutChanged`). Sets explicit `Navigation` on every card from `GridMath.Neighbor`; Up from row 0 → `barEntry`. Card `Selected` → `browser.Select(id)`. `SelectionChanged` from the browser → if EventSystem's current object is a different card, `SetSelectedGameObject` to the matching card and scroll it into view. Card `Submitted` → `screen.OpenPanel()`. Check: 24 starter cards in rating order; arrows move between cards; the view scrolls to keep the selected card visible.
- [ ] **Step 3: SortToggleView + FilterToggleView.** Per Interfaces. Explicit navigation: `Tgl_SortRating` Right → `Tgl_Filter50`, Left back; Down from either → the selected card (set by `GridView`). `barEntry` for `GridView` = `Tgl_SortRating`. Check: Enter on the sort toggle flips the order and the label arrow; Enter on the filter toggle hides cards below 50 and the header count drops; the selected player stays selected after a sort.
- [ ] **Step 4: HeaderView, DetailPanelView, EmptyStateView.** Header text `"MY PLAYERS ({Visible.Count} of {TotalCount})"` on `ViewChanged`. Detail panel shows name, rating, rarity (colour), position, nation, club, six stats, portrait on `SelectionChanged`; hides content on null. Empty state shows `"No players match"` and a "Show all" button (`browser.SetRatingFilter(false)`) when `Visible.Count == 0`, and takes focus. Check: remove players until only ratings below 50 remain (or point the starter squad at low players), turn the filter on → empty state with focus on the button; Enter shows all again.
- [ ] **Step 5: ShortcutsInput.** Subscribes to the UI `Cancel` action → `screen.HandleCancel()`. Code-created `InputAction`s: `<Keyboard>/p` → `inventory.Add(PackOpener.Draw(database.All, rng))`; `<Keyboard>/f9` → `inventory.ResetToStarter()`. Enable in `OnEnable`, disable and dispose in `OnDisable`. Check: P adds players with a "new" badge, focus does not move, header count rises; restart Play mode → the added players are still there; F9 → back to 24.
- [ ] **Step 6: Run the test command.** Expected: PASS.
- [ ] **Step 7: Commit** — `git commit -m "feat: add uGUI browser views and bootstrap"`

---

### Task 8: Panel slide, card transitions, aspect ratios

**Files:**
- Create: `Assets/Scripts/UI/BrowserLayoutView.cs`
- Modify (existing): `Assets/Animators/Controller_Slide.controller`, `Assets/Animations/Animation_Slide_OnScreen.anim`, `Assets/Animations/Animation_Slide_OffScreen.anim`
- Create (optional): `Assets/Animators/NewBadge.controller` + `Assets/Animations/Animation_NewBadge_Pulse.anim` (on `Txt_New`)
- Modify: `Assets/Prefabs/p_Player.prefab`, `Assets/Scenes/Scene_Main.unity`

**Interfaces:**
- Consumes: `ScreenState.PanelOpenChanged` (Task 5).
- Produces: `BrowserLayoutView` (on `Player_Panel`) — `void Init(ScreenState screen)`; sets Animator bool `IsMenuSlided` (cache `Animator.StringToHash("IsMenuSlided")`); sets `Sliding_Panel`'s `CanvasGroup.interactable` / `blocksRaycasts` to the open state.

- [ ] **Step 1: Finish the owner's slide Animator** on `Player_Panel` (`Controller_Slide`). Check and fix: (a) `SLIDE_OFF_SCREEN` is the layer default state; (b) `SLIDE_OFF_SCREEN → SLIDE_ON_SCREEN` has condition `IsMenuSlided == true`, and the reverse has `IsMenuSlided == false`; (c) both transitions: Has Exit Time off, Interruption Source = Next State; (d) `Sliding_Panel` curves animate `anchorMin.x` / `anchorMax.x` (values in Global Constraints), not `m_AnchoredPosition`, so the panel hides at every width with Match Height; (e) add a `CanvasGroup` to `Sliding_Panel` and animate `alpha` (0 closed, 1 open); (f) set the scene pose of `Player_List` and `Sliding_Panel` to the closed values, anchored position 0, then remove the `m_AnchoredPosition` curves. Animator Update Mode stays Unscaled Time. Check: Enter opens (both move together), Esc closes, Esc pressed mid-animation reverses smoothly; Tab/arrows cannot reach panel content when closed. Add a serialized `BrowserLayoutView` field to `Bootstrap` and call `Init(screenState)` with the other views.
- [ ] **Step 2: Card states.** Selection is shown by `img_Select` (Task 7). Optional: an Animator on `Txt_New` loops a short scale pulse while it is active. Check: the overlay follows the arrow keys; `Txt_New` shows on new cards and hides after the card is selected.
- [ ] **Step 3: Aspect-ratio pass.** In the Game view test 1920×1080, 2560×1080 (21:9), 1024×768 (4:3), 1280×800 (16:10). Check each: no stretched cards, the grid fits in both panel states, column count grows with width (21:9 > 16:9 > 4:3), 4:3 still shows at least 2 columns (if not, stop and report: the overlay fallback in spec §8 is needed), keyboard path still reaches the bar and back.
- [ ] **Step 4: Escape check.** Panel open, press Esc: the panel closes and focus stays on the same card. Press Esc again: nothing happens. Toggle the filter while the panel is open: the panel shows the new selection, never a hidden player.
- [ ] **Step 5: Run the test command.** Expected: PASS.
- [ ] **Step 6: Commit** — `git commit -m "feat: add panel slide animator, card transitions and aspect-ratio layout"`

---

### Task 9: Selection highlight shader

**Files:**
- Create: `Assets/Shaders/UISelectionGlow.shader` (or `.shadergraph`, per Task 0 Step 3)
- Create: `Assets/Shaders/UISelectionGlow.mat`
- Modify: `Assets/Prefabs/p_Player.prefab` (`img_Select` uses `UISelectionGlow.mat`)

**Interfaces:**
- Consumes: `CardView.SetSelected(bool)` and the rarity colour it writes to `img_Select`'s `Image.color` (Task 7).
- Produces: `UISelectionGlow.mat` — one shared material on every card's `img_Select`. Owner decision: one overlay per card, only the selected card's overlay is active, so at most one extra draw.

- [ ] **Step 1: Shader.** Start from the source of Unity's built-in UI default shader for this version (keep the stencil properties and `UNITY_UI_CLIP_RECT` / `_ClipRect` clipping). Add: animated outline glow (`_GlowWidth`, `_PulseSpeed`) and a diagonal light sweep (`_SweepSpeed`); glow colour = vertex colour (`Image.color`), so no per-card material copies. Check: the material renders on an `Image`.
- [ ] **Step 2: Apply to the prefab.** Assign `UISelectionGlow.mat` to `img_Select`. Match `img_Select`'s rect to the drawn card art (the portrait uses Preserve Aspect, so its visible area is about 157.4×216.7, not the full 157.4×235.9 rect). Check: the glow follows arrow keys, takes the rarity colour, and looks right after scroll and after the panel slide.
- [ ] **Step 3: Clipping check.** Scroll so the selected card is half outside the viewport. Expected: the glow is clipped at the scroll area edge.
- [ ] **Step 4: Run the test command.** Expected: PASS.
- [ ] **Step 5: Commit** — `git commit -m "feat: add selection glow shader"`

---

### Task 10: Final verification

- [ ] **Step 1: Run the test command.** Expected: exit code 0, all EditMode tests pass. Record the count.
- [ ] **Step 2: Full keyboard walkthrough** in one Play session, no mouse: browse, flip the sort toggle both ways, filter toggle on and off, empty state + "Show all", Enter/Esc panel, filter toggle while the panel is open, P open pack while filtered, restart (save kept), F9 reset.
- [ ] **Step 3: Aspect-ratio walkthrough:** the four resolutions from Task 8 Step 3.
- [ ] **Step 4: Console:** no errors or warnings in a clean run (warnings from deliberately broken test data excluded).
- [ ] **Step 5: Spec checklist:** walk spec §2 Goals and Anti-goals; mark each as met or not, with a note.
- [ ] **Step 6: Commit** — `git commit -m "chore: final verification pass"` (only if files changed).

---

## Task 0 results

_(filled in during Task 0)_
