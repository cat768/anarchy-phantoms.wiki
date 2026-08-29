# Testing

```bash
mvn test
```

A [[MockBukkit](https://docs.mockbukkit.org/)](https://docs.mockbukkit.org) + JUnit 5 behavioral suite (34 tests across 6 classes, `src/test/java/`) fires real Bukkit events through the plugin's actual registered listeners and asserts on the resulting entity/event state, rather than just checking that the plugin boots.

## Coverage

- **Spawn gating** (`PhantomSpawnListenerTest`) — overworld spawns vetoed, End spawns allowed only above a valid surface, void/no-surface spawns vetoed, spawn eggs/commands left ungoverned, non-phantom entities ignored.
- **Passive-until-attacked behavior** (`PhantomBehaviorListenerTest`) — unprovoked phantoms can't target players, provoked ones can, non-player damage doesn't provoke, provocation is per-entity.
- **Silent-until-provoked sounds** (`PhantomSoundListenerTest`) — silent on spawn, un-silenced on provocation.
- **Provocation state** (`PhantomProvocationTrackerTest`) — the PDC-backed provoked/provoked-at-tick flag in isolation.
- **Config edge cases** (`PluginSettingsTest`) — `surface-check-depth` and `spawn-chance` clamping, unknown-material handling, debug runtime-override precedence.
- **Active End spawning** (`PhantomEndSpawnerTest`) — spawns occur/don't occur per `spawn-chance` and `end-spawning.enabled`, the per-player cap is respected, spawning stops once a player leaves The End.

## CI integration

This suite is wired into CI as the `unit-test` job and gates the rest of the pipeline — it must pass before any compile/boot-matrix work is attempted, and it's the only job that runs on pull requests. See [[CI Pipeline](https://claude.ai/chat/CI-Pipeline)](CI-Pipeline).