---
name: rw-mod-maker
description: >-
  Create, edit, debug, or look up Rusted Warfare (铁锈战争) 1.15+ INI mods: unit `.ini`
  files, `.template` / `all-units.template` inheritance, `mod-info.txt`, LogicBoolean,
  `@memory`, `action`/`hiddenAction`, custom resources, decals, buff/armor systems, or
  multi-unit squads.
---

# RW Mod Maker (Rusted Warfare 1.15+)

## Workflow

1. **Inspect mod context** — Read `mod-info.txt`, relevant `all-units.template`, and shared templates in the target mod directory.
   - *Done when*: the inheritance chain, existing `@global`/`@memory`/tags/resources, and `ROOT:` asset paths are mapped.
2. **Design architecture & contracts** — Choose unit topology (standalone unit, template-inherited unit, or multi-unit controller+member system) and specify every `@memory`, custom resource, tag, `mutator` range, and `@define` override hook before authoring.
   - *Done when*: every message tag, memory variable/type, and resource has a single clear owner and symmetric lifecycle.
3. **Verify keys, LogicBoolean & constants** — Before writing unfamiliar keys, LogicBoolean functions, or built-in names, consult [`references/rw-1.15-ini-reference.md`](references/rw-1.15-ini-reference.md) and [`references/rw-1.15-constants.md`](references/rw-1.15-constants.md). Read the top `## 目录索引` first, then read only the needed `Lstart-Lend` range.
   - *Done when*: every section, key, LogicBoolean call, event, stat field, and built-in ID matches the 1.15 reference tables.
4. **Author INI & templates** — Write minimal, readable INI following the core 1.15 rules below. Keep defaults in a base constant template and express child variations through `@define` hooks or targeted section overrides.
   - *Done when*: all requested units, templates, and required asset paths are in place.
5. **Audit before delivery** — Run every item in the [Pre-Delivery Audit](#pre-delivery-audit) across all created and edited files.
   - *Done when*: every check passes with zero unresolved references, duplicate keys, or asymmetric state guards.

## Core RW 1.15 Rules & Gotchas

### File Structure & Inheritance
- `mod-info.txt` at the mod root declares `[mod]` (`title`, `minVersion:1.15`, `thumbnail`, `tags`, `description`).
- `all-units.template` in any directory automatically merges into every `.ini` in that directory and all subdirectories.
- `copyFrom:` imports templates (use `"""..."""` for multiline lists); `@copyFromSection:<section>` copies keys from another section/template; `@copyFrom_skipThisSection:true` suppresses copying a section during inheritance.
- Prefix mod-root-relative paths with `ROOT:` (e.g., `ROOT:templates/base.template`, `ROOT:assets/blank.png`) and built-in shared assets with `SHARED:`.

### Macros & Dynamic Expressions
- **Compile-time macros**: `@global K:V` applies across all sections; `@define K:V` is section-local and overrides `@global`. Reference macros with `${K}` and static INI keys with `${section.key}` (use `${int(...)}` when an integer key receives a computed float).
- **Safe `${section.key}` defaults**: Whenever a shared template references `${core.maxShield}`, `${movement.moveSpeed}`, `${attack.shootDamageMultiplier}`, etc., define baseline defaults in a constant template so child units omitting those keys always parse.
- **Runtime formatting & multiline**: `%{...}` evaluates LogicBoolean every frame inside UI strings (`text`, `description`, `debugMessage`); `"""..."""` joins multiline strings/expressions cleanly by stripping line breaks.

### Engine Limits & Syntax Discipline
- Set `strictLevel:1` in a shared base template so duplicate keys fail fast at load time.
- Respect hard section caps: max **31** `[turret_*]`, **20** `[leg_*]`, and **20** `[arm_*]` per unit.
- Partition `mutator` indices by layer (e.g., `100-199` armor matrix, `200+` global debuffs, `1-99` unit-specific) to prevent template collisions.
- Write `true`/`false` for booleans and quote string/tag arguments (`withTag='...'`, `includes='...'`, `type='number'`).
- Logic tick rate is **60 logic frames/sec** independent of rendering FPS; keep per-frame rates (`selfRegenRate`, `energyRegen`, `shieldRegen`) scaled accordingly.

### Triggers, Actions & Ordering
- **`autoTrigger` vs `autoTriggerOnEvent`**: Polled triggers use `autoTrigger:if ...` (set `autoTriggerCheckRate:every4Frames` and `autoTriggerCooldownTime:0.1s` in base templates for performance). Event triggers use `autoTriggerOnEvent:<event>` gated by `requireConditional:if ...`. Both skip queue, price, `buildSpeed`, and `isLocked`.
- **`alsoTriggerAction` vs `alsoQueueAction`**: `alsoTriggerAction` executes immediately in the same frame and supports looping via `alsoTriggerActionRepeat` + `index`. `alsoQueueAction` queues the action behind current state mutations and respects `buildSpeed` (use it for skill windups or post-mutation broadcasts).
- **Static vs dynamic resources**: Use `addResources` for fixed constants and `addResourcesWithLogic` / `setResourcesWithLogic` for expressions.

### State, `setUnitStats` & Cross-Unit Messaging
- **Dirty-check reactive syncs**: Guard continuous stat/resource sync actions with `if self.resource.X != target` (and use sentinel values like `-1` for reload states) so actions fire only on state transitions.
- **`setUnitStats` caveats**: `maxAttackRange` does **not** override turrets that set their own `maxRange`. Double-check exact `setUnitStats` property names (`shield` vs `maxShield`, `nanoFactorySpeed` vs `selfRegenRate`, `movespeed`) in [`references/rw-1.15-constants.md`](references/rw-1.15-constants.md).
- **Parent-child communication**: Units created by `spawnUnits` automatically get `customTarget1` pointing to their spawner. Exchange typed payloads via `sendMessageTo` + `sendMessageWithTags` + `sendMessageWithData`, read with `eventSource` and `eventData(name='...',type='...')`, or inspect remote variables via `<unitRef>.readUnitMemory('name',type='...')`.
- **Memory arrays**: Declare with `@memory name:unit[]` / `number[]`, index 0-based (or match your slot convention consistently), and compact removed slots with `shrinkArrays:<name>`.

## Pre-Delivery Audit

Verify every created or modified INI/template against all six checks before finishing:

1. **Keys & strictness**: All section names and keys exist in `rw-1.15-ini-reference.md`; no duplicate keys under `strictLevel:1`.
2. **Macro & key resolution**: Every `${...}` macro and `${section.key}` reference resolves across all inheriting units.
3. **Memory & resource declarations**: Every `memory.<x>` is declared with `@memory <x>:<type>` matching scalar/array usage; every custom resource has a `[resource_*]` or `[global_resource_*]` section.
4. **Symmetric state transitions**: Every `temporarilyAddTags` has a matching `temporarilyRemoveTags` (identical tag name, exact inverse guard) unless intentionally permanent; add/remove guards never share the same polarity.
5. **Exact constants**: Every `autoTriggerOnEvent`, `movementType`, `displayType`, waypoint type, `setUnitStats` key, `layer`, and built-in sound/image/unit ID matches `rw-1.15-constants.md`.
6. **Asset & unit links**: All `ROOT:` / relative images, sounds, templates, and `spawnUnits` / `convertTo` targets exist or are explicitly listed as required assets.

## References

- [`references/rw-1.15-ini-reference.md`](references/rw-1.15-ini-reference.md) — Complete RW 1.15 INI section key dictionary, `spawnUnits`/`spawnProjectiles` parameters, and `LogicBoolean` functions with line-range TOC. Reach for it whenever verifying key syntax, types, or LogicBoolean functions.
- [`references/rw-1.15-constants.md`](references/rw-1.15-constants.md) — Complete RW 1.15 enum tables (`movementType`, `displayType`, `autoTriggerOnEvent`, waypoints, `setUnitStats`, `layer`, `aiUse`, etc.), built-in sounds, `SHARED:` images, sprite `frame`/`frameIndex`/`stripIndex` maps, and vanilla unit IDs. Reach for it whenever choosing enum values or built-in assets/units.
