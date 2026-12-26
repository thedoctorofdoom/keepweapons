# AGENTS.md — Keep Weapons for Project Brutality

## Project Overview

This is a **ZScript-based addon** for the [`PB_Staging`](https://github.com/pa1nki113r/Project_Brutality/tree/PB_Staging) branch of [Project Brutality](https://github.com/pa1nki113r/Project_Brutality), a total-conversion mod for classic Doom running on the **UZDoom/GZDoom** source ports. It is designed to coexist with **Monster Pack** (PB's companion monster addon).

The addon overrides PB's weapon upgrade system so that picking up an upgraded weapon **no longer removes** the base weapon from the player's inventory. Both base and upgraded versions remain available. Behavior is controlled at runtime via the `pbx_keep_all_weapons` CVar.

## File Structure

```
pbx_keep_all_weapons_addon/
├── AGENTS.md                              # This file
├── CVARINFO                               # CVar declaration (pbx_keep_all_weapons)
├── README.md                              # End-user documentation
└── zscript/
    └── Weapons/
        ├── BaseWeapon.zc                   # PB_WeaponBase class + subclasses (overrides PB upstream)
        └── BaseWeapon_Functions.zsc        # extend class PB_WeaponBase — utility functions (3-way merge: PB upstream + Monster Pack execution handlers + KeepWeapons CVar guards / PB_ExecuteGeneric fix)
```

## How It Works

Four code locations implement the keep-all-weapons behavior (the first three are CVar-gated toggles; the fourth is an unconditional Monster Pack compatibility fix):

1. **`BaseWeapon.zc` — `HandlePickup()` override (line ~88)**
   Reads `pbx_keep_all_weapons` from the owning player's CVars. When `true`:
   - Skips the `While(owner && self.amount > 0){ owner.DropInventory(self,1); }` loop that normally removes the base weapon on upgrade pickup.
   - Skips the `else if` branch that would consume a duplicate base-weapon pickup when the player already owns the upgrade.

2. **`BaseWeapon_Functions.zsc` — `PB_TakeIfUpgrade()` (line ~483)**
   Early-returns when `pbx_keep_all_weapons` is `true`, preventing individual weapon scripts from stripping old weapons during upgrade state sequences.

3. **`BaseWeapon_Functions.zsc` — `PB_SelectIfUpgrade()` (line ~499)**
   Early-returns when `pbx_keep_all_weapons` is `true`, preventing forced weapon-switch to the upgrade.

The first three sites use the same CVar-check pattern:

```zscript
if(invoker && invoker.owner && invoker.owner.player && Cvar.GetCVar("pbx_keep_all_weapons", invoker.owner.player).GetBool())
    return;
```

The `HandlePickup` variant reads via `owner` directly (not `invoker`) because it executes in the context of the existing inventory item, not an action function.

4. **`BaseWeapon_Functions.zsc` — `PB_ExecutionHandlerString()` `default:` case — `PB_ExecuteGeneric` deviation**
   Upstream's `default:` case reads:
   ```zscript
   default:
       return (monster.FindState("Execution") || monster.FindState("Death.Execution", true)) ? PB_ExecuteGeneric() : PB_ExecuteFast();
   ```
   KeepWeapons replaces this with an unconditional `return PB_ExecuteGeneric();`. This is **not** CVar-gated — Monster Pack's own `BaseWeapon_Executions.zsc` (which wins the VFS over PB's, since Monster Pack loads after PB) does not define the `Execution_Fast`-family state labels that `PB_ExecuteFast()` needs, so calling it would resolve to a missing state at runtime for any unhandled monster falling through to `default:`. This is a required Monster Pack compatibility fix, not a toggle, and must be preserved verbatim on every rebase.

## Class Hierarchy

```
DoomWeapon (engine)
└── PB_WeaponBase            — main weapon base (BaseWeapon.zc), extended by BaseWeapon_Functions.zsc
    ├── PB_Weapon             — empty subclass used as an inheritance anchor
    │   └── PB_DualWeapon     — dual-wield weapon base
    └── (individual PB weapons inherit from PB_Weapon or PB_WeaponBase)

CustomInventory (engine)
└── PB_UpgradeItem            — pickup for weapon upgrades

Ammo (engine)
└── PB_WeaponAmmo             — magazine/internal ammo tracking
```

## Conventions

### Naming

| Element          | Convention                                | Examples                                      |
|------------------|-------------------------------------------|-----------------------------------------------|
| Classes          | `PB_` prefix, PascalCase                  | `PB_WeaponBase`, `PB_DualWeapon`              |
| Functions        | `PB_` prefix, PascalCase                  | `PB_TakeIfUpgrade`, `PB_CheckReload`          |
| Properties       | PascalCase (declared via `property`)      | `UpgradedWeapon`, `WheelInfo`                 |
| Member variables | camelCase                                 | `barrelHeat`, `chamberEmpty`, `akimboMode`    |
| CVars (addon)    | `pbx_` prefix, snake_case                 | `pbx_keep_all_weapons`                        |
| CVars (PB)       | `pb_` prefix, snake_case                  | `pb_toggle_aim_hold`                          |
| File extensions  | `.zc` for class defs, `.zsc` for extends  | `BaseWeapon.zc`, `BaseWeapon_Functions.zsc`   |

### Code Style

- **Indentation**: Tabs (not spaces).
- **Braces**: Opening brace on the same line as the declaration for functions and control flow. Class-level braces on their own line.
- **State definitions**: Follow GZDoom actor-state syntax (`Label: SPRT FRAME duration { ... }`).
- **CVar access**: Always use `Cvar.GetCVar("name", player).GetBool()` (or `.GetFloat()`, `.GetInt()`). Never cache a CVar handle across tics unless using the `transient` qualifier.
- **`extend class`**: `BaseWeapon_Functions.zsc` uses `extend class PB_WeaponBase` to add methods without modifying the primary class file. Prefer this pattern for adding functionality.
- **Action functions**: Functions called from weapon states use the `action` qualifier (e.g., `action void PB_TakeIfUpgrade(...)`). Inside action functions, use `invoker` to reference the weapon instance and `self` to reference the owning actor.

### Upstream Compatibility

These files are **full overrides** of PB upstream files from the `PB_Staging` branch.

#### BaseWeapon.zc (two-way merge: PB upstream + KeepWeapons)

If PB updates `BaseWeapon.zc`, this addon must be rebased:

1. Download the upstream file via raw HTTP (e.g., `Invoke-WebRequest` or `curl`) — do **not** rely on web-rendered content, as angle-bracket type parameters like `class<Ammo>` get silently stripped as HTML tags. The correct raw path is `https://raw.githubusercontent.com/pa1nki113r/Project_Brutality/PB_Staging/zscript/Weapons/BaseWeapon.zc` (capital `Weapons`).
2. Re-apply the `HandlePickup()` CVar guard.
3. Preserve all other upstream changes verbatim — match upstream byte-for-byte except for the guard. The simplest reliable method is to overwrite with upstream and re-apply only the three guard lines (the `keepAllWeapons` bool, the `if(!keepAllWeapons){...}` wrap around the `DropInventory` loop, and the `!keepAllWeapons &&` prefix on the duplicate-pickup `else if`).

**Overlay-layer constants**: `BaseWeapon.zc` references named overlay constants (`PSP_LEDGEGRAB`, `PSP_QUICKMELEE`, `PSP_MELEEEQHANDLER`, `PSP_EQUIPMENTLAYER`, etc.) defined by `enum PB_OverlayLayers` inside `class PB_WeaponBase` in `BaseWeapon.zc` itself. `BaseWeapon_Functions.zsc` uses those constants, so both files must be rebased together. Note that upstream's own `BaseWeapon.zc` is internally inconsistent (e.g., it uses `PSP_FIRSPERSONLEGS` in only one spot and hardcoded `-1000` elsewhere) — do not "tidy" these; mirror upstream exactly to avoid divergence noise on future rebases.

#### BaseWeapon_Functions.zsc (three-way merge: PB upstream + Monster Pack + KeepWeapons)

**Upstream file split (Sept 2026)**: PB's Sept 22 2026 update split what used to be a single upstream `BaseWeapon_Functions.zsc` into three files: `BaseWeapon_Functions.zsc`, `BaseWeapon_Equipment.zsc`, and `BaseWeapon_Barrels.zsc`. KeepWeapons only overrides `BaseWeapon_Functions.zsc` — it does **not** override `BaseWeapon_Equipment.zsc` or `BaseWeapon_Barrels.zsc`. Those two are supplied by PB, and Monster Pack's pk3 doesn't ship them either, so there is no VFS conflict on them; leave them untouched on future rebases.

This file is a **three-way merge** of:
- **PB upstream** — the base code
- **Monster Pack** — adds ~1,200 lines of execution handler functions (27 `PB_Execution*()` handler functions and 31 `case` entries in `PB_ExecutionHandlerString()`) for custom monster melee executions
- **KeepWeapons** — adds the two CVar guards in `PB_TakeIfUpgrade()` and `PB_SelectIfUpgrade()`, plus the unconditional `PB_ExecuteGeneric` fix in `PB_ExecutionHandlerString()`'s `default:` case (see "How It Works" item 4)

**VFS conflict**: Both KeepWeapons and Monster Pack provide `zscript/Weapons/BaseWeapon_Functions.zsc`. GZDoom's VFS uses the last-loaded archive's version. Since KeepWeapons must load after Monster Pack, KeepWeapons' copy wins. If KeepWeapons' copy does not include Monster Pack's execution handlers, Monster Pack enemies will go invisible during melee executions (the monster dies into an invisible `TNT1` state but no correct execution puppet is spawned because `PB_ExecutionHandlerString` falls through to generic).

**Rebasing procedure** when PB or Monster Pack updates:

1. Start from Monster Pack's version of `BaseWeapon_Functions.zsc` (which already includes PB upstream + execution handlers). If only PB updated (no new Monster Pack release), start from the PB raw file at `https://raw.githubusercontent.com/pa1nki113r/Project_Brutality/PB_Staging/zscript/Weapons/BaseWeapon_Functions.zsc` (capital `Weapons`) and re-inject the Monster Pack content (see below).
2. Download via raw HTTP — do **not** rely on web-rendered content, as angle-bracket type parameters like `class<Ammo>` get silently stripped as HTML tags.
3. Re-apply the two CVar guards in `PB_TakeIfUpgrade()` and `PB_SelectIfUpgrade()`, and the unconditional `PB_ExecuteGeneric` fix in `PB_ExecutionHandlerString()`'s `default:` case (see "How It Works" item 4).
4. Preserve all Monster Pack execution handler code and all other upstream changes verbatim. The Monster Pack content lives in **two interleaved locations**, not one appended block: (a) the ~28 `PB_Execution*()` handler functions inserted between the end of `PB_ExecuteImp()` and `PB_ExecutionHandlerString()`, bounded by the `Monsters Pack Execution` / `The End` comments, and (b) the extra `case` entries inside `PB_ExecutionHandlerString()` (between the base `PB_Cacodemon` case and `default:`), bounded by the same comments. When rebasing onto a fresh PB pull, take the new upstream wholesale and inject only these two Monster Pack blocks, the two CVar guards, and the `PB_ExecuteGeneric` fix.

> **May 2026 rebase note**: PB_Staging refactored this file, adding `enum PB_OverlayLayers` and the `PB_ReadyFire`/`PB_SetZoom`/`PB_ClearDualWield`/`PB_SetupDualWield` functions near the top of `extend class PB_WeaponBase`. A stale KeepWeapons override that lacked these caused 37 compile errors (`Unknown identifier 'PSP_LEFTGUN'`, `PB_SetZoom: action function not found`, etc.). The fix was a full rebase onto the new upstream with the Monster Pack blocks and CVar guards re-injected.

> **Sept 22 2026 rebase note**: Both `BaseWeapon.zc` and `BaseWeapon_Functions.zsc` were rebased onto new PB_Staging upstream. This upstream update removed a legacy `*Selected` / `ADSMode` / `KeepLaserDeactivated` / `Reloading`(token) / `Spin` inventory-token system and deleted `PB_WeapTokenSwitch()`, and split the old single-file `BaseWeapon_Functions.zsc` into three files as described above. Monster Pack's execution-handler content (~28 `PB_Execution*()` handler functions plus matching `case` entries in `PB_ExecutionHandlerString()`) and the CVar guards were re-spliced onto the new upstream base, and the `PB_ExecuteGeneric` deviation (item 4 above) was newly introduced to keep melee executions from crashing under Monster Pack. Structurally verified clean: zero diffs vs. upstream outside the four intended KeepWeapons change sites, and zero references to the removed upstream tokens.

> **Nov 28 2026 rebase note**: Both files were rebased onto PB_Staging as of 2026-11-25 (`302a59a0`, merge of PR #1518). Since the Sept 22 copies, upstream replaced the Revenant-launcher overlay in `Melee_Equipment_Handler_Overlay` with the general equipment layer (`PSP_EQUIPMENTLAYER`, `handlessEquip`, zoom-scaled equipment overlay), tightened `PB_CheckReload`'s no-ammo check so it also requires an empty chamber and magazine, and added `monster.bFRIENDLY` to `actorCanBeExecuted()`. The Monster Pack blocks, both CVar guards, and the `PB_ExecuteGeneric` default were re-applied on that upstream. Stripping those injections reproduces the upstream files exactly.

> **Dec 26 2026 rebase note**: Both files were rebased onto PB_Staging as of 2026-12-25 (`41f451eb`, merge of PR #1524), from `302a59a0`. Only two upstream changes touched the overridden files: `BaseWeapon.zc` gained `A_WeaponOffset(0,32)` in the ledge-grab `FinishClimb` state (`b85f270f`), and `PB_RespectIfNeeded()` in `BaseWeapon_Functions.zsc` now reads the new `pb_respect_animations` CVar (`21524ddb`). That CVar is declared by PB itself, so this version needs a PB_Staging build from 2026-12-25 or later. The four KeepWeapons change sites and the Monster Pack blocks are unchanged.

## Development Guidelines

### Adding New Behavior

When adding new CVar-gated behavior:

1. Declare the CVar in `CVARINFO` using the `user` scope (per-player):
   ```
   user bool pbx_my_feature = false;
   ```
2. Use the `pbx_` prefix to distinguish addon CVars from PB's `pb_` CVars.
3. Guard the behavior with the standard null-safe CVar check pattern shown above.
4. Minimize divergence from upstream — touch only the lines necessary to implement the feature.

### Testing

- Load order matters: this addon must load **after** both Project Brutality and Monster Pack.
- Test with `pbx_keep_all_weapons` both `true` and `false` to verify the toggle works and that `false` preserves stock PB behavior.
- Test upgrade pickups, downgrade paths, dual-wield tokens, and ammo transfer.
- Test melee executions on Monster Pack enemies (e.g., Behemoth, Hell Duke, Marauder) to verify execution puppets spawn correctly and enemies do not vanish.

## Reference Documentation

These resources are authoritative for understanding and modifying ZScript/DECORATE code targeting GZDoom-family ports:

### ZScript & Engine

- **ZScript reference (primary)**: <https://github.com/zdoom-docs/stable>
- **UZDoom source (versioned engine context)**: <https://github.com/UZDoom/UZDoom/tree/4.14.3>

### DECORATE & Actor Reference

- **DECORATE format specifications**: <https://zdoom.org/w/index.php?title=DECORATE_format_specifications>
- **Action functions**: <https://zdoom.org/w/index.php?title=Action_functions>
- **Classes**: <https://zdoom.org/w/index.php?title=Classes>
- **Actor flags**: <https://zdoom.org/w/index.php?title=Actor_flags>
- **Actor properties**: <https://zdoom.org/w/index.php?title=Actor_properties>
- **Actor states**: <https://zdoom.org/w/index.php?title=Actor_states>
- **DECORATE expressions**: <https://zdoom.org/w/index.php?title=DECORATE_expressions>

### Upstream Mod

- **Project Brutality (PB_Staging branch)**: <https://github.com/pa1nki113r/Project_Brutality/tree/PB_Staging>
