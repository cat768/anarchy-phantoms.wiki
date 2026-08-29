# CI Pipeline

CI runs in two stages.

## Stage 1 — unit tests (gates everything else)

A `unit-test` job runs first: it runs the MockBukkit/JUnit behavioral suite (see [[Testing](https://claude.ai/chat/Testing)](Testing)) via `mvn -B test`, publishes results as a GitHub Checks summary, and must pass before the compile/boot pipeline is even attempted.

`unit-test` is also the **only** job that runs on pull requests — the boot-matrix and publish steps stay push-to-`main`/`workflow_dispatch`-only, so a PR gets fast behavioral feedback (~1 minute) without spinning up real servers or attempting to cut a release from an unmerged head.

## Stage 2 — boot matrix

Once `unit-test` passes, `.github/workflows/build.yml` builds the jar once, then dynamically discovers every currently-STABLE Paper **and** Folia version (from PaperMC's Fill API) at or above `MIN_MC_VERSION` (currently `1.21.9`) and boots the same jar against every one of them in parallel.

Paper 1.21.9 itself is separately pinned into the matrix even though it never had a STABLE Fill build (it's ALPHA-only, superseded same cycle by 1.21.10), since it's the plugin's actual production target.

## Publishing

- Publishing (to both the rolling `latest` release and a permanent `git-<sha>` release) only happens if `unit-test` **and every** smoke-test matrix leg pass.
- `.github/workflows/latest-drift-check.yml` is a safety net that fires after each `build.yml` run: it compares commit timestamps between `main` and whatever the `latest` tag currently points to, and re-dispatches `build.yml` if `latest` ever falls behind (e.g. a publish step silently no-op'd). It never republishes directly itself — it just re-triggers the real pipeline.
- Matrix generation and server boot logic live in `.github/workflows/scripts/generate-matrix.sh` and `.github/workflows/scripts/smoke-test.sh`.

## Why this matters for `/ap update` and `/ap rollback`

Every release published this way is only published after it passes CI smoke tests booting a real server, so anything fetched via `/ap update` or `/ap rollback` is known to enable cleanly — and CI also publishes the SHA-256 digest each of those commands verifies before staging a jar. See [[Commands and Permissions](https://claude.ai/chat/Commands-and-Permissions)](Commands-and-Permissions).