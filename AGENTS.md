# AGENTS.md

Unity 6 (**6000.0.70f1**, URP, new Input System) arcade kart game — university exam project. Comments, tooltips, folder names, and layer names are Italian; keep that style in existing files.

## Verify changes

No tests, no CI, no asmdefs. The only check is a batch-mode compile:

```bash
~/Unity/Hub/Editor/6000.0.70f1/Editor/Unity -batchmode -quit -projectPath "$PWD" -logFile -
```

Unity can exit 0 even when compilation fails, so the real check is **no `error CS` lines** in the log. Close the GUI Editor first: Unity allows only one instance per project. `Library/` is local and gitignored; a fresh clone reimports everything (slow). Use exactly 6000.0.70f1 — opening with a newer editor (e.g. 6000.3.25f1, also installed) upgrades the project version; don't.

## Layout and flow

- `Assets/00.Project/` uses numbered folders: `00.Common` (shared), `01.Menu` (intro/menu scripts), `02.Gameplay` (the actual work). Subfolders follow `01.Scene` / `02.Script` / `03.Asset`.
- **The only enabled scene is `02.Gameplay/01.Scene/TestCAR/Test1.unity`** (`SampleScene.unity` is present but disabled). The whole game flow is inside it: `LevelManager` on `SistemaLivelli` toggles the `Livello1`/`Livello2` roots and `Menu_Inizio`/`Menu_Fine`; Esc returns to the menu. `01.Menu/01.Scene/MenuGUI.unity` is unused camera/light scaffolding, but the `01.Menu/02.Script` components are used by Test1.
- Student runtime code lives in `02.Gameplay/02.Script/`; editor-only code in `02.Gameplay/Editor/`. `00.Common/Prof/` is the professor's original toolkit, partly modified: `Docs/README.md` links files that don't exist where stated — trust the scripts and the scene.
- `.opencode/plans/` records recent KartController physics fixes (suspension, ramps, wall climb, seam bump); read it before retuning the kart.

## Gotchas

- **File/class name mismatches** (don't "fix"): `CarController1sos.cs` → `KartController`, `TorreKart.cs` → `KartCollectedStack`, `PickupOGG.cs` → `Pickup`, `triggersCAM.cs` → `CameraPhaseTrigger`, `FollowCamera.cs` → `PhasedFollowCamera`, `CameraChfissa.cs` → `SpriteBillboard` (global namespace). Scene references bind by script GUID + class name, so renaming a **class** breaks scenes; renaming a file (with its `.meta`) is safe. New MonoBehaviours still need matching file/class names to be addable in the Editor.
- **`Player` is ambiguous in Test1**: the built-in tag is on `Kart1.0` and its `sfera`/`Collisioni_MURI` children, so `FindWithTag("Player")` can return a non-kart. `LevelManager.kart` is private; use `LevelManager.Stack` for the player's stack, and for the kart use an explicit serialized reference or `FindObjectsByType<KartController>` + tag check (see `IntroAvvio`). The only custom tag is `Enemy`; clone an NPC kart, then retag **all** descendants to `Enemy` (editor helper `EnemySceneSetup.FixNpcTags`). Pickups collect via `GetComponentInParent<KartCollectedStack>()`.
- Layers: `ground` (6), `Vehicle` (7), `Muris` (8), `Oggeto` (9). The typos are wired into scenes — use them verbatim. Every KartController in Test1 uses `groundLayer` = `ground` only.
- `CarController1sos.cs` is ~2,300 lines with ~95 serialized fields. Never rename `[SerializeField]` fields: scene values bind by field name, and `KartControllerEditor` groups the Inspector by those exact names (new fields fall into "Altro" unless added there).
- Kart physics is deliberate: `Rigidbody.useGravity = false`, `interpolation = None`, `collisionDetectionMode = Discrete`, plus custom spherecast suspension. Don't "fix" these to Unity defaults.
- Boost is read directly from `Mouse.current.leftButton` in `KartInput`, not from `00.Common/InputSystem_Actions.inputactions`; Esc is read from `Keyboard.current` in `LevelManager`.
- `Test1.unity` is a 1.9 MB / 68k-line YAML scene. Don't hand-edit it; the existing scene-writing helper `Editor/EnemySceneSetup` (run via `-executeMethod`) saves it in place.
- Every new file/folder under `Assets/` needs its `.meta` committed alongside it.
