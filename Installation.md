<html><head></head><body><h1>Installation</h1>
<h2>Requirements</h2>

  |  
-- | --
Server software | Paper or Folia
Minecraft version | 1.21.9+ (compiled against paper-api 1.21.11; api-version: '1.21' keeps it working across the whole 1.21.x line — see Compatibility)
Java | 21+


<blockquote>
<p>Spigot/Bukkit (non-Paper) are <strong>not officially supported</strong> — the plugin is built against the Paper API and ships with <code>folia-supported: true</code>, so it's tested only on Paper/Folia.</p>
</blockquote>
<h2>Installing a release</h2>
<ol>
<li>
<p>Download a jar from <a href="https://github.com/cat768/anarchy-phantoms/releases">Releases</a>:</p>
<ul>
<li><strong><code>anarchy-phantoms-latest.jar</code></strong> (tag <code>latest</code>) — always the most recent build off <code>main</code>, overwritten on every push. Good for staying current.</li>
<li><strong><code>anarchy-phantoms-git-&lt;sha&gt;.jar</code></strong> — an immutable, permanent release for one specific commit. Good for pinning a version.</li>
</ul>
<p>Every release is only published after it passes CI smoke tests booting a real server (see <a href="https://claude.ai/chat/CI-Pipeline">CI Pipeline</a>), so anything in Releases is known to enable cleanly.</p>
</li>
<li>
<p>Drop it into your server's <code>plugins/</code> folder.</p>
</li>
<li>
<p>Start/restart the server. A default <code>config.yml</code> will be generated under <code>plugins/AnarchyPhantoms/</code>.</p>
</li>
<li>
<p>Adjust <code>config.yml</code> to taste (see <a href="https://claude.ai/chat/Configuration">Configuration</a>), then run <code>/anarchyphantoms reload</code> (or <code>/ap reload</code>) to apply changes without a restart.</p>
</li>
</ol>
<h2>Building from source</h2>
<pre><code class="language-bash">git clone https://github.com/cat768/anarchy-phantoms.git
cd anarchy-phantoms
mvn clean package
</code></pre>
<p>The built jar will be in <code>target/anarchy-phantoms-&lt;version&gt;.jar</code>.</p>
<h2>Keeping it updated in-place</h2>
<p>Once installed, the plugin can update itself without you re-downloading anything manually — see <code>/ap update</code> and <code>/ap rollback</code> in <a href="https://claude.ai/chat/Commands-and-Permissions">Commands and Permissions</a>.</p></body></html># Installation

## Requirements

| | |
|---|---|
| **Server software** | [[Paper](https://papermc.io/)](https://papermc.io/) or [[Folia](https://papermc.io/software/folia)](https://papermc.io/software/folia) |
| **Minecraft version** | 1.21.9+ (compiled against `paper-api` 1.21.11; `api-version: '1.21'` keeps it working across the whole 1.21.x line — see [[Compatibility](https://claude.ai/chat/Compatibility)](Compatibility)) |
| **Java** | 21+ |

> Spigot/Bukkit (non-Paper) are **not officially supported** — the plugin is built against the Paper API and ships with `folia-supported: true`, so it's tested only on Paper/Folia.

## Installing a release

1. Download a jar from [[Releases](https://github.com/cat768/anarchy-phantoms/releases)](https://github.com/cat768/anarchy-phantoms/releases):
   - **`anarchy-phantoms-latest.jar`** (tag `latest`) — always the most recent build off `main`, overwritten on every push. Good for staying current.
   - **`anarchy-phantoms-git-<sha>.jar`** — an immutable, permanent release for one specific commit. Good for pinning a version.

   Every release is only published after it passes CI smoke tests booting a real server (see [[CI Pipeline](https://claude.ai/chat/CI-Pipeline)](CI-Pipeline)), so anything in Releases is known to enable cleanly.
2. Drop it into your server's `plugins/` folder.
3. Start/restart the server. A default `config.yml` will be generated under `plugins/AnarchyPhantoms/`.
4. Adjust `config.yml` to taste (see [[Configuration](https://claude.ai/chat/Configuration)](Configuration)), then run `/anarchyphantoms reload` (or `/ap reload`) to apply changes without a restart.

## Building from source

```bash
git clone https://github.com/cat768/anarchy-phantoms.git
cd anarchy-phantoms
mvn clean package
```

The built jar will be in `target/anarchy-phantoms-<version>.jar`.

## Keeping it updated in-place

Once installed, the plugin can update itself without you re-downloading anything manually — see `/ap update` and `/ap rollback` in [[Commands and Permissions](https://claude.ai/chat/Commands-and-Permissions)](Commands-and-Permissions).