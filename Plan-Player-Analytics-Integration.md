<html><head></head><body><h1>Plan Player Analytics Integration</h1>
<p>If <a href="https://github.com/plan-player-analytics/Plan">Plan Player Analytics</a> is installed on the same server, AnarchyPhantoms automatically reports activity stats to it via Plan's DataExtension API — no configuration needed. Plan is a <strong>soft-dependency only</strong>: AnarchyPhantoms works identically with or without it installed.</p>
<h2>Per-player stats (Plan's player page)</h2>

Stat | Description
-- | --
Phantoms Spawned Nearby | Lifetime count of phantoms actively spawned near this player by the End-spawner
Phantoms Provoked | How many phantoms this player has provoked (first hit only)
Phantoms Active Nearby | Phantoms currently within spawn-check radius, as of the last check cycle
Has Provoked a Phantom | Yes/No


<h2>Persistence</h2>
<p>These are <strong>in-memory counters</strong> (<code>PhantomStatsTracker</code>), so they reset on server restart — they're meant to reflect ongoing activity, not a permanent historical log.</p>
<h2>Implementation</h2>
<ul>
<li><code>PlanHook.java</code> — isolated Plan API access, so the plugin loads fine even if Plan's classes aren't present.</li>
<li><code>AnarchyPhantomsDataExtension.java</code> — the actual Plan <code>DataExtension</code>, exposing <code>PhantomStatsTracker</code>'s counters to Plan's web panel.</li>
</ul>
<p>See <a href="https://claude.ai/chat/Architecture">Architecture</a> for how these fit into the rest of the plugin.</p></body></html># Plan Player Analytics Integration

If [[Plan Player Analytics](https://github.com/plan-player-analytics/Plan)](https://github.com/plan-player-analytics/Plan) is installed on the same server, AnarchyPhantoms automatically reports activity stats to it via Plan's DataExtension API — no configuration needed. Plan is a **soft-dependency only**: AnarchyPhantoms works identically with or without it installed.

## Per-player stats (Plan's player page)

| Stat | Description |
|---|---|
| Phantoms Spawned Nearby | Lifetime count of phantoms actively spawned near this player by the End-spawner |
| Phantoms Provoked | How many phantoms this player has provoked (first hit only) |
| Phantoms Active Nearby | Phantoms currently within spawn-check radius, as of the last check cycle |
| Has Provoked a Phantom | Yes/No |

## Server-wide stats (Plan's server overview page)

| Stat | Description |
|---|---|
| Total Phantoms Spawned | Server-wide lifetime count of End-spawner spawns |
| Total Provocations | Server-wide lifetime count of provocations |
| End-Spawner Success Rate | Share of spawn attempts that resulted in a live phantom (vs. vetoed by the surface/dimension checks) |

## Persistence

These are **in-memory counters** (`PhantomStatsTracker`), so they reset on server restart — they're meant to reflect ongoing activity, not a permanent historical log.

## Implementation

- `PlanHook.java` — isolated Plan API access, so the plugin loads fine even if Plan's classes aren't present.
- `AnarchyPhantomsDataExtension.java` — the actual Plan `DataExtension`, exposing `PhantomStatsTracker`'s counters to Plan's web panel.

See [[Architecture](https://claude.ai/chat/Architecture)](Architecture) for how these fit into the rest of the plugin.