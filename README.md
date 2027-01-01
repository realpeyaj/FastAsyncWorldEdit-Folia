<div align="center">
  <img src="https://raw.githubusercontent.com/realpeyaj/FastAsyncWorldEdit-Folia/test/all-fixes/.idea/icon.svg" alt="FastAsyncWorldEdit" width="72" />
  <br /><br />
  <a href="https://github.com/realpeyaj/FastAsyncWorldEdit-Folia"><img src="https://tr7zw.github.io/uikit/social_buttons_icon/Github-Button-64.png" alt="GitHub" width="44" /></a>
  <br /><br />
  <p><strong>FastAsyncWorldEdit (Folia Fork)</strong> is a personal fork of <a href="https://github.com/IntellectualSites/FastAsyncWorldEdit">IntellectualSites/FastAsyncWorldEdit</a> for Folia and Folia forks on top of upstream <code>feature/folia-v3</code>.</p>
</div>

<table>
  <tr>
    <td width="50%" valign="top">
      <strong>Upstream PRs</strong><br />
      Clean topic branches targeting upstream <code>feature/folia-v3</code> for <code>26.1</code> and <code>26.2</code>.
    </td>
    <td width="50%" valign="top">
      <strong>Combined Test Branch</strong><br />
      All Folia fixes merged with upstream <code>v3</code> and <code>main</code> on <code>test/all-fixes</code> (<code>26.1</code> - <code>26.4.1</code>).
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <strong>CanvasMC Support</strong><br />
      Folia and CanvasMC fork compatibility for <code>26.1</code> - <code>26.4.1</code> included on <code>test/all-fixes</code>.
    </td>
    <td width="50%" valign="top">
      <strong>Region Thread Safety</strong><br />
      Routes block flushes, chunk finalizers, tile reads, and entity access via <code>RegionScheduler</code>.
    </td>
  </tr>
</table>

<details>
<summary><strong>PR Progress</strong></summary>

<br />

| PR | Scope | Status |
| :--- | :--- | :--- |
| [#3680](https://github.com/IntellectualSites/FastAsyncWorldEdit/pull/3680) | Folia scheduler and timer thread safety | Merged |
| [#3686](https://github.com/IntellectualSites/FastAsyncWorldEdit/pull/3686) | Entity thread safety on Folia | Merged |
| [#3756](https://github.com/IntellectualSites/FastAsyncWorldEdit/pull/3756) | Adapter region-thread block operations (`26.1` - `26.2`) | Open |
| [#3777](https://github.com/IntellectualSites/FastAsyncWorldEdit/pull/3777) | Per-block biome editing and undo (`26.4+`) | Merged |
| `fix/folia-regen` | `//regen` on Folia | Waiting on #3756 |

</details>

<details>
<summary><strong>Building</strong></summary>

<br />

**Requirements:** Java `25`, Folia or CanvasMC (`26.1` - `26.4.1`).

1. Run `./gradlew :worldedit-bukkit:shadowJar`.
2. Copy `worldedit-bukkit/build/libs/FastAsyncWorldEdit-Paper-3.0.0-SNAPSHOT.jar` into your server's `plugins/` folder.
3. Restart the server.

*All credit for FastAsyncWorldEdit goes to [IntellectualSites](https://github.com/IntellectualSites/FastAsyncWorldEdit).*

</details>

<br />

<p align="center">
  <a href="https://github.com/IntellectualSites/FastAsyncWorldEdit"><img src="https://img.shields.io/badge/Upstream-FastAsyncWorldEdit-4c8fcc?style=for-the-badge&logo=github&logoColor=white&labelColor=141816" alt="Upstream FastAsyncWorldEdit" /></a>
  &nbsp;
  <a href="https://github.com/IntellectualSites/FastAsyncWorldEdit/pull/2682"><img src="https://img.shields.io/badge/Tracking-PR%20%232682-4c8fcc?style=for-the-badge&logo=github&logoColor=white&labelColor=141816" alt="Tracking PR #2682" /></a>
</p>
