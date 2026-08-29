# Architecture

## Project structure

```
src/main/java/com/anarchyphantoms/phantomcontrol/
├── AnarchyPhantomsPlugin.java        # Plugin entrypoint, command handling, listener registration
├── PluginSettings.java               # Typed, reloadable view over config.yml
├── PhantomEndSpawner.java            # Actively spawns phantoms above players in The End (per-player EntityScheduler)
├── PhantomSpawnListener.java         # Restricts natural spawns to The End + valid surface blocks; reports spawns for debug
├── PhantomSpawnCauseTag.java         # Tags a spawned phantom's PDC with a human-readable spawn cause pre-spawn
├── PhantomBehaviorListener.java      # Keeps phantoms passive until they take player damage; reports aggro transitions
├── PhantomProvocationTracker.java    # Per-entity "provoked" state via PersistentDataContainer
├── PhantomSoundListener.java         # Suppresses ambient phantom sounds until provoked
├── PhantomDebugNotifier.java         # Single dispatcher for debug output (console + anarchyphantoms.debug players)
├── PhantomStatsTracker.java          # In-memory spawn/provocation counters, fed to Plan
├── PlanHook.java                     # Isolated Plan Player Analytics API access (optional soft-dependency)
├── AnarchyPhantomsDataExtension.java # Plan DataExtension: exposes PhantomStatsTracker's counters to Plan's web panel
├── PluginUpdater.java                # Backs /ap update and /ap rollback: fetches/stages CI-validated builds via GitHub Releases
├── BuildInfo.java                    # Baked-in version/commit info + repo URL, shown by /ap ver
└── GitHistory.java                   # Baked-in commit history, shown by /ap git / git info / git history

src/test/java/com/anarchyphantoms/phantomcontrol/  # MockBukkit/JUnit 5 behavioral suite — see Testing
```

## How the pieces fit together

**Spawning path** — vanilla has no natural End spawn cycle for phantoms at all, so `PhantomEndSpawner` is what actually causes any to appear: it runs a per-player `EntityScheduler` timer (Folia-safe, no global scheduler sweep) and attempts a spawn based on `spawn-chance`, `spawn-check-radius`, and `max-phantoms-per-player`. Every spawn — whether from `PhantomEndSpawner` or any other source — still passes through `PhantomSpawnListener`, which vetoes anything outside The End or not directly above an allowed surface block, and lets spawn eggs/commands/other plugins through untouched. `PhantomSpawnCauseTag` writes a human-readable cause into the phantom's persistent data at spawn time, before the entity fully exists, so later systems (debug logging, Plan stats) can attribute *why* a given phantom is there.

**Behavior path** — `PhantomProvocationTracker` holds the actual "is this specific phantom provoked" flag, backed by that phantom's own `PersistentDataContainer` (so it's per-entity, not per-server). `PhantomBehaviorListener` reads/writes that flag: it blocks a phantom from targeting a player until damaged by one, then flips it hostile, and reverts it after `provoked-duration-ticks` (or never, if set to `-1`). `PhantomSoundListener` reads the same flag to suppress ambient screech/flap/swoop sounds until provocation.

**Observability path** — `PhantomDebugNotifier` is the single dispatcher for debug output: both the spawn/veto reporting from `PhantomSpawnListener`/`PhantomEndSpawner` and the aggro-transition reporting from `PhantomBehaviorListener` funnel through it, so console and any player holding `anarchyphantoms.debug` see the same lines from one code path (see [[Debug Output](https://claude.ai/chat/Debug-Output)](Debug-Output)). `PhantomStatsTracker` keeps its own in-memory counters (spawns, provocations, active-nearby) fed by the same events, and `AnarchyPhantomsDataExtension` exposes those counters to Plan via `PlanHook`, which isolates the optional Plan API access so the plugin loads fine without Plan installed (see [[Plan Integration](https://claude.ai/chat/Plan-Integration)](Plan-Integration)).

**Config path** — `PluginSettings` is the single typed, reloadable view over `config.yml` that every other class reads from, including the `surface-check-depth` auto-clamp described in [[Configuration](https://claude.ai/chat/Configuration)](Configuration). `/ap reload` re-parses into a fresh `PluginSettings` instance without a restart.

**Self-update path** — `PluginUpdater` backs `/ap update` and `/ap rollback`: it fetches a jar from GitHub Releases (the rolling `latest` tag or a specific `git-<sha>` tag), verifies its SHA-256 against the digest CI published alongside it, and stages it into `plugins/update/` for the next restart. `BuildInfo` and `GitHistory` are baked in at build time and back `/ap ver`, `/ap git`, `/ap git info`, and `/ap git history` — see [[Commands and Permissions](https://claude.ai/chat/Commands-and-Permissions)](Commands-and-Permissions).

**Entry point** — `AnarchyPhantomsPlugin` wires all of the above together: it registers every listener, handles all `/ap` subcommands and their permission checks, and owns plugin lifecycle (enable/disable, config load/reload).