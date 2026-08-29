<html><head></head><body><h1>Commands and Permissions</h1>
<p>All subcommands work under either <code>/anarchyphantoms</code> or its shorter alias <code>/ap</code>. <strong>The entire command is operator-only</strong> — every subcommand, including <code>help</code> and <code>ver</code>, requires <code>anarchyphantoms.admin</code>. Non-admins can't run or see any of it; Bukkit rejects the command before it even reaches the plugin (via <code>permission</code> on the command in <code>plugin.yml</code>), and the same check is repeated in code as a backstop.</p>
<h2>Subcommands</h2>

Command | Description | Permission | Default
-- | -- | -- | --
/ap or /ap help | Lists available subcommands, and tells the sender whether they currently hold anarchyphantoms.debug. | anarchyphantoms.admin | op
/ap ver (alias version) | Shows the running build's version/commit info, plus a clickable link to the GitHub repo. | anarchyphantoms.admin | op
/ap git | Shows the current build's commit, with its full commit message. | anarchyphantoms.admin | op
/ap git info <hash> | Shows full detail for a specific baked-in commit. | anarchyphantoms.admin | op
/ap git history [page] | Lists baked-in commit history, newest first, 8 per page. | anarchyphantoms.admin | op
/ap reload | Reloads config.yml without a server restart. A live /ap debug runtime override, if set, is not cleared by this. | anarchyphantoms.admin | op
/ap debug <on\|off> | Toggles debug logging at runtime, overriding debug.enabled in config.yml until the next restart or another /ap debug call. No argument reports the current state. See Debug Output. | anarchyphantoms.admin | op
/ap update | Fetches the latest CI-validated build (the latest GitHub release), verifies its SHA-256 checksum, and stages it into plugins/update/. Applied on the next server restart, not live. | anarchyphantoms.admin | op
/ap rollback <hash> | Fetches the CI-validated build for a specific commit (the git-<hash> GitHub release), verifies its SHA-256 checksum, and stages it the same way. Fails cleanly if that hash never passed CI or the checksum can't be verified. | anarchyphantoms.admin | op


<p>This split lets debug-spam visibility be granted per-player without also handing out reload/toggle/update access, and vice versa.</p></body></html># Commands and Permissions

All subcommands work under either `/anarchyphantoms` or its shorter alias `/ap`. **The entire command is operator-only** — every subcommand, including `help` and `ver`, requires `anarchyphantoms.admin`. Non-admins can't run or see any of it; Bukkit rejects the command before it even reaches the plugin (via `permission` on the command in `plugin.yml`), and the same check is repeated in code as a backstop.

## Subcommands

| Command | Description | Permission | Default |
|---|---|---|---|
| `/ap` or `/ap help` | Lists available subcommands, and tells the sender whether they currently hold `anarchyphantoms.debug`. | `anarchyphantoms.admin` | op |
| `/ap ver` (alias `version`) | Shows the running build's version/commit info, plus a clickable link to the GitHub repo. | `anarchyphantoms.admin` | op |
| `/ap git` | Shows the current build's commit, with its full commit message. | `anarchyphantoms.admin` | op |
| `/ap git info <hash>` | Shows full detail for a specific baked-in commit. | `anarchyphantoms.admin` | op |
| `/ap git history [page]` | Lists baked-in commit history, newest first, 8 per page. | `anarchyphantoms.admin` | op |
| `/ap reload` | Reloads `config.yml` without a server restart. A live `/ap debug` runtime override, if set, is **not** cleared by this. | `anarchyphantoms.admin` | op |
| `/ap debug <on\|off>` | Toggles debug logging at runtime, overriding `debug.enabled` in `config.yml` until the next restart or another `/ap debug` call. No argument reports the current state. See [[Debug Output](https://claude.ai/chat/Debug-Output)](Debug-Output). | `anarchyphantoms.admin` | op |
| `/ap update` | Fetches the latest CI-validated build (the `latest` GitHub release), verifies its SHA-256 checksum, and stages it into `plugins/update/`. Applied on the **next server restart**, not live. | `anarchyphantoms.admin` | op |
| `/ap rollback <hash>` | Fetches the CI-validated build for a specific commit (the `git-<hash>` GitHub release), verifies its SHA-256 checksum, and stages it the same way. Fails cleanly if that hash never passed CI or the checksum can't be verified. | `anarchyphantoms.admin` | op |

## `/ap update` and `/ap rollback` integrity checks

Both commands do two independent checks before staging anything:

1. **A release must exist for the requested tag** — CI only publishes a `git-<sha>` release after every smoke-test matrix leg passes, so an invalid or never-tested hash simply 404s.
2. **The downloaded jar's SHA-256 must match** the `.sha256` digest CI published in that same release — the actual integrity check on the bytes, protecting against a corrupted download, a truncated transfer, or a swapped/edited release asset.

A release with a jar but no matching digest asset, or a digest that doesn't match, is rejected the same way as a 404: nothing is staged, and the reason is reported to the admin.

## Permission nodes

| Node | Controls | Default |
|---|---|---|
| `anarchyphantoms.admin` | Every `/ap` subcommand | op |
| `anarchyphantoms.debug` | Whether a player sees debug lines in chat while debug mode is on. Independent from `admin` — it does **not** grant access to any `/ap` subcommand, and `admin` does not imply it. | op |

This split lets debug-spam visibility be granted per-player without also handing out reload/toggle/update access, and vice versa.