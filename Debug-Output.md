# Debug Output

When debug mode is on (`debug.enabled` in `config.yml`, or toggled live via `/ap debug on`), every governed phantom spawn and every passive/aggressive transition is reported, each line timestamped:

```
[AP-DEBUG] [14:32:07] phantom spawned at 120, 68, -340 in world_the_end | cause: End-spawner near player Notch | surface: END_STONE (2 blocks below)
[AP-DEBUG] [14:33:51] phantom turned AGGRESSIVE at 118, 70, -338 | provoked by: player Notch
[AP-DEBUG] [16:13:51] phantom reverted to PASSIVE at 118, 70, -338 | reason: provocation window expired
```

## Who sees it

- **Console** always sees debug output when debug mode is on, regardless of permissions.
- **Players** only see it in chat if they hold `anarchyphantoms.debug` — a separate node from `anarchyphantoms.admin` (see [[Commands and Permissions](https://claude.ai/chat/Commands-and-Permissions)](Commands-and-Permissions)), so debug-spam visibility can be granted per-player without also handing out reload/toggle/update access, and vice versa.

## What's reported

Spawn reports cover both allowed and vetoed spawns, and attribute the cause (the triggering player for End-spawner spawns, or the raw `SpawnReason` otherwise) plus which surface block the spawn landed on.

Dispatched through a single point — `PhantomDebugNotifier` — so console and permitted players get the same lines from one code path. See [[Architecture](https://claude.ai/chat/Architecture)](Architecture).