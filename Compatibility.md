# Compatibility

- `pom.xml` compiles against `paper-api` version `1.21.11-R0.1-SNAPSHOT`.
- `plugin.yml` declares `api-version: '1.21'` — Paper's `api-version` field is only ever major.minor granularity, and Paper treats this as "compatible with any 1.21.x server." That's what lets a jar built against 1.21.9 load and run unmodified on newer 1.21.x releases as well, without needing a rebuild for every patch version.
- **Folia support**: `folia-supported: true` is set in `plugin.yml`. The plugin uses standard Bukkit event listeners, per-entity persistent data, and per-player `EntityScheduler` tasks (no global schedulers, no cross-region state), so it runs correctly under Folia's regionized threading model as well as on standard Paper.
- Starting in 2026, Mojang moved to year.drop versioning (e.g. `26.1`, `26.2`, ...) instead of `1.x`, and Paper follows the same scheme for Java Edition builds going forward (1.21.11 was the last `1.x`-style release; see [[Paper's project setup docs](https://docs.papermc.io/paper/dev/project-setup/)](https://docs.papermc.io/paper/dev/project-setup/)). Bedrock version numbers (e.g. `26.40`) are a **separate** numbering track and don't correspond 1:1 with Java/Paper releases — don't match them up when picking a Paper API version.

## Moving the target Minecraft version forward

1. Bump `paper-api` in `pom.xml` to the desired `X.Y.Z-R0.1-SNAPSHOT` (pre-26.1) or `YY.D.build.N-stable` (26.1+) from the [[PaperMC repository](https://repo.papermc.io/repository/maven-public/io/papermc/paper/paper-api/)](https://repo.papermc.io/repository/maven-public/io/papermc/paper/paper-api/) or [[Fill](https://fill.papermc.io/)](https://fill.papermc.io/).
2. Bump `api-version` in `plugin.yml` to match the new major.minor.
3. Bump `MIN_MC_VERSION` in `.github/workflows/build.yml` if you're intentionally dropping support for older versions — the smoke-test matrix is discovered dynamically, so you generally don't need to hand-list versions.
4. Run `mvn clean package` and smoke-test spawning/combat/sound behavior in The End.

See [[CI Pipeline](https://claude.ai/chat/CI-Pipeline)](CI-Pipeline) for how the version matrix is generated automatically.