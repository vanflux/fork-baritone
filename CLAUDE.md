# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

Baritone: a client-side Minecraft pathfinding bot (this is a fork; branch `26.3` targets Minecraft 26.3, Java 25, mod version 1.20.0; it tracks upstream `cabaletta/baritone` branch `26.3`, and the old `1.21.4` branch is kept). Users control it with chat commands (`#goto 1000 500`, `#mine diamond_ore`, `#stop`, `#elytra`); see `USAGE.md`, `FEATURES.md`, `SETUP.md`.

## Commands

```bash
./gradlew build          # builds common + fabric/forge/neoforge/tweaker; final jars go to dist/, ProGuard mappings to mapping/
./gradlew test           # JUnit 4 tests in src/test
./gradlew test --tests baritone.pathing.calc.openset.OpenSetsTest           # single test class
./gradlew test --tests 'baritone.process.elytra.pathfinder.PathFindTest.*'  # single class, wildcard methods
./gradlew javadoc        # API javadoc; -Xwerror, so javadoc errors in src/api fail it
```

- CI (`.github/workflows/`) runs `./gradlew build -Pmod_version=...` and `./gradlew test` on JDK 25.
- There is no lint/formatter task.
- The version is detected from `git describe`; if no `v*` tag is reachable it falls back to `mod_version` in `gradle.properties`.
- `src/test/java/baritone/process/elytra/pathfinder/Bench.java` is a manual benchmark (run by hand with `java -cp`), not a test.
- The Gradle plugin is **unimined** (Mojang mappings). Root `unimined.minecraft { runs.off = true }`: no dev-client run configs exist, so changes cannot be launched from Gradle here.

## Build layout

- Root project = "common" code, split into source sets:
  - `src/api` — the public `baritone.api` package (interfaces, `Settings`, goals, events, command framework). Kept un-obfuscated in the API jar; anything outside `baritone.api` is unsupported for external mods.
  - `src/main` — implementation (`baritone.*`).
  - `src/launch` — Mixins (`baritone.launch.mixins`, config `mixins.baritone.json`) that hook Minecraft and fire Baritone events.
  - `src/schematica_api` — compile-only stubs for the Schematica integration.
  - `src/test`.
- `fabric/`, `forge/`, `neoforge/`, `tweaker/` are thin loader subprojects that shadow the common source-set outputs into one jar (list in `available_loaders` in `gradle.properties`).
- `buildSrc/` holds the custom `ProguardTask` and `CreateDistTask` (deterministic jars; produces `api`, `standalone` (fully obfuscated) and `unoptimized` variants into `dist/`).
- ProGuard rules: `scripts/proguard.pro`. Setting names are read from field names by reflection, and Mixins/`BaritoneProvider` must keep their names. Annotate anything else that is used reflectively with `@baritone.KeepName`.

## Architecture

**Entry and wiring.** `BaritoneAPI` → `BaritoneProvider` → one `Baritone` per client (`Baritone.java`). Its constructor builds everything: `GameEventHandler` (the event bus), the *behaviors* (`LookBehavior`, `PathingBehavior`, `InventoryBehavior`, `InputOverrideHandler`, `WaypointBehavior`), the *processes* (registered with `PathingControlManager`), `WorldProvider`, `SelectionManager`, `CommandManager`. Global config is `Baritone.settings()` (`baritone.api.Settings`, ~250 `Setting<T>` fields, saved to `.minecraft/baritone/settings.txt` via `SettingsUtil`).

**Events.** Mixins in `src/launch` call into `GameEventHandler`, which fans out to `IGameEventListener`s (behaviors are listeners). Tick events come in `IN`/`OUT` phases and have pre/post variants. Look in the mixin (e.g. `MixinMinecraft`, `MixinClientPlayerEntity`) to see where a given event fires.

**Processes decide, PathingBehavior executes.** This split is the core design:
- An `IBaritoneProcess` (`src/main/java/baritone/process/`: Mine, Builder, Follow, Explore, Farm, GetToBlock, CustomGoal, Elytra, Backfill, InventoryPauser) returns a `PathingCommand` (goal + `PathingCommandType`) from `onTick` each tick.
- `PathingControlManager.executeProcesses()` sorts the active processes by `priority()`. The first one that returns something other than `DEFER` takes control; non-temporary winners call `onLostControl()` on the others. `preTick`/`postTick` turn the command into calls on `PathingBehavior` (set goal and path, pause, cancel, revalidate).
- `PathingBehavior` owns the current `PathExecutor` plus a precomputed `next` segment. It runs pathfinding off-thread on `Baritone.getExecutor()` and splices segments together. Cancellation is "if safe" (never mid-movement in a dangerous spot).
- Most user commands just set a goal on a process (e.g. `CustomGoalProcess` for `#goto`).

**Pathfinding.** `pathing/calc/AStarPathFinder` (extends `AbstractNodeCostSearch`) does A* over block positions, with nodes stored in 16x8x16 cell arrays for cache locality and a binary-heap open set (`calc/openset`). Neighbors come from the `Moves` enum. Each entry maps to a `Movement` subclass in `pathing/movement/movements` (Traverse, Ascend, Descend, Diagonal, Pillar, Downward, Fall, Parkour). Every movement has a **static `cost(CalculationContext, x, y, z, ...)`** used during search and an instance (`updateState`) used during execution. Costs are in ticks (`ActionCosts`), and `COST_INF` means impossible. Search uses primitive coordinates and `BetterBlockPos` to avoid allocation, so keep hot paths allocation-free.
- `CalculationContext` takes a thread-safe snapshot of settings, player state and tools for one search. `MovementHelper` holds the shared block predicates (can walk through, can walk on, avoid breaking...). `pathing/precompute/PrecomputedData` caches per-blockstate answers to those predicates.
- `BlockStateInterface` is how the search reads blocks. It reads loaded chunks and falls back to the **cache** (`cache/`: `CachedWorld`/`CachedRegion`/`CachedChunk`, a compact 2-bit-per-block representation packed by `ChunkPacker`, persisted under `baritone/` per world). That is how Baritone paths through unloaded terrain.
- `pathing/path/PathExecutor` follows a computed path tick by tick, driving `InputOverrideHandler` (simulated key presses) and `LookBehavior` (rotations). It detects deviation and lag and handles sprinting (`SprintJump`).

**Elytra.** `ElytraProcess` + `process/elytra/ElytraBehavior` fly the Nether. The pathfinder in `process/elytra/pathfinder/` is a pure-Java port of babbaj's native nether-pathfinder (it regenerates Nether terrain with `ChunkGeneratorHell` + raytracing). `BuildLimitPathFinder` handles above-build-limit flight. Most of the test suite covers this package.

**Commands.** The framework lives in `baritone.api.command` (`ICommand`, `IArgConsumer`, datatypes for tab completion); the implementations are in `command/defaults/` and are registered in `DefaultCommands`. Chat interception and the prefix (`#` by default, the `prefix` setting) go through `ExampleBaritoneControl`/mixins on chat send.

**Schematics / building.** `BuilderProcess` builds `ISchematic`s. Formats (`.schematic`, `.schem`, litematica) live in `utils/schematic/format`, with Litematica and Schematica integrations alongside them. `SelectionManager` + `#sel` provide in-world region selection and fill/clear operations.

## Conventions

- Every source file starts with the LGPL Baritone license header; copy it into new files.
- Mixin class names follow older MCP-style names (`MixinPlayerController`, `MixinWorldRenderer`), even though the code is compiled against Mojang mappings.
- When adding a setting: add a `public final Setting<T>` field in `src/api/.../Settings.java` with a javadoc comment (it becomes the user-facing documentation and settings key).
