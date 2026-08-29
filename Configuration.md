# Configuration

Config lives at `plugins/AnarchyPhantoms/config.yml`, generated with defaults on first run. After editing, apply changes with `/ap reload` — no restart needed (see [[Commands and Permissions](https://claude.ai/chat/Commands-and-Permissions)](Commands-and-Permissions)).

## Default `config.yml`

```yaml
phantoms:
  # If true, phantoms can never spawn in the overworld (NORMAL environment).
  block-overworld-spawns: true

  # If true, phantoms can only spawn in The End (THE_END environment).
  only-spawn-in-end: true

  # Blocks a phantom is allowed to spawn directly above.
  # Uses Bukkit Material names.
  allowed-surface-blocks:
    - END_STONE
    - CHORUS_PLANT
    - CHORUS_FLOWER

  # How far below the spawn location to look for a valid surface block.
  # Automatically clamped at load time to be no shallower than end-spawning's
  # max height-above-ground (30), so a stale/misconfigured value can't
  # silently veto every actively-spawned End phantom.
  surface-check-depth: 35

  # Phantoms will not target or attack players until a player damages them first.
  passive-until-attacked: true

  # Ambient "screech" sound is suppressed until the phantom has been attacked.
  silence-screech-until-attacked: true

  # How long (in ticks) a phantom stays "provoked" (hostile + vocal) after being
  # attacked, and after which it reverts to passive/silent if left alone.
  # Set to -1 to make provocation permanent for that phantom's lifetime.
  provoked-duration-ticks: 6000

  # Active End spawning. Vanilla has NO natural phantom spawn cycle in The
  # End at all, so without this section nothing ever attempts to spawn a
  # phantom there naturally for the rules above to even apply to.
  end-spawning:
    # Master switch for actively spawning phantoms in The End.
    enabled: true

    # Chance, per player, per check interval (every 10 seconds), that a
    # spawn attempt is made. 0.15 ≈ a spawn attempt on average every ~67s
    # per eligible player.
    spawn-chance: 0.15

    # Radius (in blocks) used both to count existing nearby phantoms and
    # as the general "near this player" range.
    spawn-check-radius: 32.0

    # Per-player cap: stop spawning more phantoms near a player once this
    # many are already within spawn-check-radius of them.
    max-phantoms-per-player: 4

# Console/log-only debug logging of spawn eligibility checks (never sent to
# players in chat). Can also be flipped at runtime — see /ap debug in
# Commands and Permissions.
debug:
  enabled: false
```

## Notes on specific fields

- **`surface-check-depth`** is auto-clamped at load time so it can never be set shallower than `end-spawning`'s internal max height-above-ground (30 blocks). This exists so a misconfigured value can't silently veto every actively-spawned End phantom.
- **`provoked-duration-ticks: -1`** makes provocation permanent for that phantom's lifetime instead of timing out.
- **`end-spawning`** is what actually causes phantoms to appear in The End at all — vanilla has no natural End spawn cycle, so disabling this section (or setting `enabled: false`) means nothing ever triggers the passive/silent behavior in the first place.
- Handled by `PluginSettings.java`, which provides a typed, reloadable view over this file — see [[Architecture](https://claude.ai/chat/Architecture)](Architecture).