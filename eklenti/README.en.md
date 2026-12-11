<!-- synced-from: README.md sha256:d29de07e42caeb8848e70cb7fceb358f39dd9437b5a318cc68fa343d7f52dac2 -->

# Tepsi — Logseq Plugin for logseq-tepsi

<p align="center">
  <a href="https://github.com/Ercaner1988/logseq-tepsi/blob/main/eklenti/README.md">🇹🇷 Türkçe</a> | <a href="https://github.com/Ercaner1988/logseq-tepsi/blob/main/eklenti/README.en.md">🇬🇧 English</a>
</p>

<p align="center">
  <a href="https://github.com/Ercaner1988/logseq-tepsi/releases"><strong>⬇️ Download (Releases)</strong></a> • <a href="#whats-new"><strong>📰 What's New</strong></a> • <a href="https://github.com/Ercaner1988/logseq-tepsi/blob/main/README.en.md"><strong>🖥️ Tray tool</strong></a> • <a href="https://github.com/Ercaner1988/logseq-tepsi/issues"><strong>🐞 Report an issue</strong></a> • <a href="https://github.com/Ercaner1988/logseq-tepsi/blob/main/eklenti/LICENSE"><strong>⚖️ License</strong></a>
</p>

> **Tepsi:** hides Logseq to the Windows system tray with one click or `Ctrl+Shift+X`, shows the tray tool's status, opens a quick note, returns to the page you left when Logseq starts, and lets you manage all of the tray tool's settings from Logseq's settings page. The UI is in English and Turkish.

<p align="center">
  <img src="https://raw.githubusercontent.com/Ercaner1988/logseq-tepsi/main/docs/gorsel/logseq-arac-cubugu.png" alt="The Tepsi button in the Logseq toolbar">
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/Ercaner1988/logseq-tepsi/main/docs/gorsel/tepsi-menusu.png" alt="The tray menu and its Settings submenu">
</p>

---

## 📑 Contents and Tabbed Index

<details open>
<summary><strong>[Collapse / Expand the tree]</strong></summary>

- [What it does](#what-it-does)
  - [Commands and shortcut](#commands-and-shortcut)
- [Requirements](#requirements)
- [Installation](#installation)
- [Usage examples](#usage-examples)
- [Settings](#settings)
  - [Language (Turkish / English)](#language-turkish--english)
- [Architecture](#architecture)
  - [Modules](#modules)
  - [Local endpoint contract](#local-endpoint-contract)
- [Troubleshooting](#troubleshooting)
- [Development and testing](#development-and-testing)
- [Limits](#limits)
- [Dependencies](#dependencies)
- [What's New](#whats-new)
- [License](#license)

</details>

---

## What it does

The Logseq desktop app has no tray feature. A small Windows tool, [logseq-tepsi](https://github.com/Ercaner1988/logseq-tepsi/blob/main/README.en.md), fills that gap: it hides Logseq's window to the notification area and holds global shortcuts. The **Tepsi** plugin is that tool's remote control inside Logseq.

The plugin cannot hide the window itself: Logseq plugins run in an isolated iframe with no access to the window. Instead it sends requests to the tool's local endpoint (`127.0.0.1:47123`), which only this computer can reach. If the tool is not running, the plugin still loads and only shows a warning.

| Parameter | Value | Operational role |
|---|---|---|
| **Version** | `0.2.1` | Same version number as the tray tool |
| **Plugin id** | `logseq-tepsi` | Folder name; `logseq://` URLs reach the plugin through this id |
| **Network** | `127.0.0.1` only | No request ever leaves the machine |
| **Language** | Turkish / English | Default: follows Logseq's UI language |
| **Tests** | 137 unit tests | `bun test`, with a fake `fetch` and a fake Logseq API |
| **Runtime dependency** | `@logseq/libs` 0.3.4 | The only dependency |

<details>
<summary><strong>1.1 Hide to tray</strong></summary>

The Tepsi toolbar button, the `Tepsi: hide Logseq to the tray` command or `Ctrl+Shift+X` (`Cmd+Shift+X` on Mac) hides Logseq to the tray. The plugin calls the tool's `POST /gizle` (hide) endpoint. To bring Logseq back, click the tray icon or press the tool's global shortcut (`Ctrl+Alt+L`).

</details>

<details>
<summary><strong>1.2 Status and startup check</strong></summary>

`Tepsi: status` shows whether the tool is running, its version and the number of hidden windows. If the tool is not running when Logseq starts, the plugin warns once (can be turned off in settings). `Tepsi: start tool` tries to start a stopped tool; see [Troubleshooting](#troubleshooting).

</details>

<details>
<summary><strong>1.3 Quick note</strong></summary>

The tray tool's global shortcut (`Ctrl+Alt+N`) or "Quick note" in the tray menu sends Logseq this URL:

```text
logseq://x-callback-url/invokeCommand?action=plugin.logseq-tepsi.models.anindaNot&payload=<target>
```

The plugin receives it through `provideModel({ anindaNot })` and, depending on the target, opens an empty block at the end of today's journal page or on a new "Not YYYY-MM-DD HH:mm" page and puts the cursor there. The `Tepsi: quick note` command does the same.

<details>
<summary><strong>Flow details (<code>src/not.ts</code>)</strong></summary>

The Logseq API is injected through the `DefterApi` interface, and the logic is unit tested.

- **Journal:** first a `:block/journal-day` query (today's `YYYYMMDD`); if the page does not exist, `createJournalPage("YYYY-MM-DD")`.
- **New page:** `createPage` with "Not YYYY-MM-DD HH:mm" (local time); if the name is taken, ` 2`, ` 3` … is appended.
- Then `appendBlockInPage(page, "")` for an empty block, `pushState('page', {name: <uuid>})` to navigate, a 300 ms wait and `editBlock(uuid)`.
- If any Logseq call fails, a message is shown in the active language and the plugin does not crash.

**Model names and payload.** The tool calls these functions by URL: `anindaNot` (payload `gunluk` or `yeni_sayfa`; if invalid, the plugin setting `notHedefi`, and failing that the journal) and `apiSunucusu` (payload `baslat` or `durdur`). Verified in the Logseq 2.0.2 asar: `invokeCommand` splits `action` on `.`, expects `plugin.<id>.models.<function>` and calls the model with the `payload` string as its first argument ([verification status in the main README](https://github.com/Ercaner1988/logseq-tepsi/blob/main/README.en.md#verification-status-and-limits)).

</details>

</details>

<details>
<summary><strong>1.4 Return to the last page</strong></summary>

The plugin records the name of the last open page (with its graph) through `onRouteChanged` in its own storage. When Logseq starts, if the setting is on, you have not navigated yet and the page still exists, it goes there. If the page was deleted, Logseq quietly stays on the home page.

<details>
<summary><strong>Details (<code>src/kalinan.ts</code>)</strong></summary>

- Only `/page/:name` routes are stored.
- Storage: first `logseq.FileStorage` (the plugin's storage), otherwise the iframe's `localStorage`. A layer that throws on access is skipped; if none works, the record is silently skipped.
- At startup it waits 1.5 s, then polls until the graph is loaded (at most 10 s). If the user navigated to a page meanwhile (`gezildi`) or the record belongs to another graph, nothing happens.
- A quick note sets `gezildi` as soon as it starts (before the first async step). If it is set while the page query is running, the return is checked again right before navigating and cancelled: a quick note at startup is not overridden by the return to the last page.

</details>

</details>

<details>
<summary><strong>1.5 Start / stop the API server (experimental)</strong></summary>

The `Tepsi: start API server (experimental)` and `… stop API server (experimental)` commands try to control Logseq's local HTTP API server. **This channel has not been verified in a live Logseq.**

<details>
<summary><strong>How it works (<code>src/sunucu.ts</code>)</strong></summary>

Logseq's own UI controls the server through `window.apis.doAction` (`ipc :server/do :restart` / `:stop`). With feature detection, if `window.top.apis.doAction` exists, the plugin calls it with the array `["server/do", "restart"|"stop", "js-obj"]` (`decode-main-ipc-message` in the asar accepts the array form). If it does not exist, access throws `SecurityError` or the call fails, the plugin says "Logseq does not allow this in this version; use Logseq's own server menu." 1.5 s after the request it reports the server's real state from the `api=` line of the tool's `/durum` (status) response. If the plugin iframe is isolated from the main window, the channel is unavailable and the warning path takes over.

</details>

</details>

<details>
<summary><strong>1.6 The tool's settings inside Logseq</strong></summary>

All of the tray tool's settings (minimize behaviour, click type, global shortcuts, start hidden at sign-in, start with the computer, quick note target, API autostart, language) appear on the plugin's settings page and can be changed there. The single source of truth is the tool's `ayar.toml`; see [Settings](#settings).

</details>

### Commands and shortcut

Run them from the command palette (`Ctrl+Shift+P`). Labels follow the UI language; command ids do not change with the language.

| Id | Turkish label | English label |
|---|---|---|
| `tepsi-gizle` | Tepsi: Logseq'i tepsiye gizle | Tepsi: hide Logseq to the tray |
| `tepsi-durum` | Tepsi: durum | Tepsi: status |
| `tepsi-baslat` | Tepsi: aracı başlat | Tepsi: start tool |
| `tepsi-aninda-not` | Tepsi: anında not | Tepsi: quick note |
| `tepsi-api-baslat` | Tepsi: API sunucusunu başlat (deneysel) | Tepsi: start API server (experimental) |
| `tepsi-api-durdur` | Tepsi: API sunucusunu durdur (deneysel) | Tepsi: stop API server (experimental) |

The in-Logseq shortcut defaults to `Ctrl+Shift+X` (`Cmd+Shift+X` on Mac) and is bound only to `tepsi-gizle`; it can be changed in settings. The tool's global shortcuts (`Ctrl+Alt+L`, `Ctrl+Alt+N`) are separate and work in every program.

## Requirements

- **Windows** and a running **logseq-tepsi tool** (`logseq-tepsi.exe`). Download the tool from [Releases](https://github.com/Ercaner1988/logseq-tepsi/releases); installation is described in [the tool's README](https://github.com/Ercaner1988/logseq-tepsi/blob/main/README.en.md#installation).
- Once the tool is registered with `logseq-tepsi kur`, the `Tepsi: start tool` command works too (the tool registers the `logseq-tepsi://baslat` URL).
- The plugin's **Tool port** must match the tool's port (default `47123`).

## Installation

<details open>
<summary><strong>Tab A: From the Logseq marketplace (recommended)</strong></summary>

In Logseq open **Plugins → Marketplace**, search for "Tepsi" and click **Install**. The marketplace build is the `logseq-tepsi-v*.zip` file on the [Releases](https://github.com/Ercaner1988/logseq-tepsi/releases) page; you can also install that zip by hand: extract it, put the `logseq-tepsi` folder under `~/.logseq/plugins/` and restart Logseq.

</details>

<details>
<summary><strong>Tab B: With the script (no developer mode needed)</strong></summary>

Requires [Bun](https://bun.sh). In the repository's `eklenti` folder:

```sh
sh kur.sh            # builds, tests, copies to ~/.logseq/plugins/logseq-tepsi
sh kur.sh --sabitle  # also pins the toolbar button (with Logseq closed)
```

Then (re)start Logseq. Logseq loads every folder under `~/.logseq/plugins` as a plugin at startup; the folder name (`logseq-tepsi`) becomes the plugin id. The `LOGSEQ_DIZIN` environment variable can point to a different Logseq folder.

</details>

<details>
<summary><strong>Tab C: By hand</strong></summary>

1. `bun install --frozen-lockfile && bun run build`
2. Copy `package.json`, `icon.svg`, `README.md`, `LICENSE` and the `dist/` folder into `~/.logseq/plugins/logseq-tepsi/`.
3. Restart Logseq.

Or turn on developer mode under **Settings → Advanced** in Logseq and pick this folder with "Load unpacked plugin" on the Plugins page.

</details>

## Usage examples

1. With Logseq open, click the Tepsi toolbar button or press `Ctrl+Shift+X`: Logseq leaves the taskbar and goes to the tray.
2. Click the tray icon, or press `Ctrl+Alt+L` from any program: Logseq comes back.
3. While working in another program, press `Ctrl+Alt+N`: Logseq comes to the front (starting it if closed) and an empty block, ready for typing, opens at the end of today's journal page.
4. `Ctrl+Shift+P` → `Tepsi: status`: a notification like "The tray tool is running (version 0.2.1). Hidden windows: 0. Logseq: open. API server: closed." appears.
5. Set **Where quick notes go** to `yeni_sayfa` in the plugin settings: the next quick note goes to a new page such as "Not 2026-12-11 14:30".

## Settings

Settings ending in "(tool)" belong to the tray tool, and their single source of truth is the tool's `ayar.toml`. At startup the plugin reads them with `GET /ayar` and aligns the settings page with the tool; when you change one on the page, it writes it to the tool with `POST /ayar` (syncing from the tool does not write back, so there is no loop).

| Setting | Default | Description |
| --- | --- | --- |
| Tool port | `47123` | The tool's local endpoint port |
| Warn on startup if the tool is missing | on | One-time warning when Logseq starts |
| Hide-to-tray shortcut | `mod+shift+x` | In-Logseq shortcut. Empty means no shortcut; a change takes effect when the plugin is reloaded |
| Minimize button (tool) | `tepsi` | `tepsi` (hide to tray) or `gorev_cubugu` (stay on the taskbar) when minimized |
| Tray icon click (tool) | `tek` | `tek` (single) or `cift` (double): which click shows/hides |
| Clicking the icon opens Logseq when it is closed (tool) | on | Whether clicking the tray icon starts Logseq when it is closed |
| Global shortcut: show/hide Logseq (tool) | `Ctrl+Alt+L` | Global shortcut that works in every program (ASCII only); empty = off. Separate from the in-Logseq shortcut |
| Start Logseq hidden at sign-in (tool) | off | When the tool starts from its startup shortcut, it starts Logseq and hides it to the tray |
| Start the tool with the computer (tool) | off | Adds or removes the tool's shortcut in the Startup folder |
| Quick note: global shortcut (tool) | `Ctrl+Alt+N` | Global shortcut; shows Logseq (starting it if closed) and opens a note line. Empty = off |
| Where quick notes go (tool) | `gunluk` | `gunluk`: an empty block at the end of today's journal page. `yeni_sayfa`: a page named "Not YYYY-MM-DD HH:mm" (a number is appended on collision) |
| Return to my last page when Logseq opens (tool) | on | At startup, if you have not navigated yet, goes to the last page |
| Start the API server automatically when Logseq opens (tool) | off | Logseq's `configs.edn` `:server/autostart` value. It cannot be written while Logseq is open: the tool queues it and applies it when Logseq closes; the plugin reports this as "applied when Logseq closes" |
| Dil / Language (tool) | `otomatik` | `otomatik` (automatic), `tr` or `en`; details below |

<details>
<summary><strong>How sync errors are handled</strong></summary>

- **If the tool is not running**, the change cannot be delivered: the plugin says so in a warning, and the setting returns to the tool's value the next time the plugin starts.
- **If the tool rejects a value** (for example an invalid shortcut, or both shortcuts being the same), the reason is shown and the setting is reverted to the tool's value.
- **If the response times out or returns 503** (the tool may have applied the change), the setting is aligned with the tool's real value.
- **API autostart:** the tool reports the result in the `POST /ayar` response (written / pending / error). On error (unexpected file structure) the plugin warns with the reason and reverts the setting to the tool's value.

</details>

### Language (Turkish / English)

The active language comes from the `dil` setting (`src/metin.ts`, the pure `dilKarar` function): `tr` or `en` if selected; with `otomatik`, Logseq's UI language (`preferredLanguage` from `logseq.App.getUserConfigs()`; Turkish if it starts with `tr`, otherwise or if it cannot be read, English). The `dil` setting is also synced with the tray tool (`GET/POST /ayar`, key `dil`).

<details>
<summary><strong>When things refresh after a language change</strong></summary>

Determined by reading the Logseq 2.0.2 asar and the plugin library code; **not tried in a live Logseq**.

- **Notifications:** immediately. Each notification is built from the active language's table when it is shown.
- **Command palette labels:** immediately. On a language change the plugin removes each command with the remover returned by `registerCommandPalette` and registers it again with the new label (registering again without removing would duplicate the command). Command ids and model names (`anindaNot`, `apiSunucusu`) never change, so the tool's URLs are unaffected.
- **Toolbar button tooltip:** immediately (Logseq's `register-plugin-ui-item` replaces the item with the same key).
- **Settings page:** the schema is sent again immediately (`useSettingsSchema` can be called again); a settings window that is already open may not refresh itself, so close and reopen it. `enum` options (`tepsi`, `gorev_cubugu`, `otomatik`, `tr`, `en` …) appear in Logseq as the values themselves with no separate labels, so they are not translated; the descriptions explain them.

**Older tool versions** do not return a `dil` line. This is not an error: the setting then lives only in the plugin and is not sent to the tool (an old tool would reject the unknown key; it is also not sent while the tool has not been read yet, and the first successful `GET /ayar` syncs it). If the tool rejects a setting with `400`, the reason comes in the tool's own language; the plugin does not translate it.

</details>

## Architecture

The plugin is a thin bridge between Logseq and the tray tool. `src/main.ts` is the only file that touches Logseq; the rest is pure modules, independent of Logseq and the network, tested through injected interfaces.

```text
Logseq (plugin iframe)                          Windows
┌─────────────────────────────┐                 ┌──────────────────────────┐
│ main.ts  ── commands,       │  HTTP + header  │ logseq-tepsi.exe         │
│             button, schema  │ ──────────────▶ │ 127.0.0.1:47123          │
│ eylemler.ts / ayar.ts       │  X-Logseq-Tepsi │ /durum /gizle /goster    │
│ ag.ts (fetch, 3 s)          │                 │ /ayar                    │
│ not.ts  kalinan.ts          │ ◀────────────── │ logseq://…invokeCommand  │
│ sunucu.ts  metin.ts         │  quick note,    │ (Ctrl+Alt+N, tray menu)  │
└─────────────────────────────┘  API start      └──────────────────────────┘
```

For the tool's own structure (7 Rust crates), see the [architecture diagram](https://github.com/Ercaner1988/logseq-tepsi/blob/main/README.en.md#architecture) in the main repository.

### Modules

| File | Role |
|---|---|
| `src/main.ts` | The only link to the Logseq API: toolbar button, commands, shortcut, settings schema, `provideModel`, route tracking |
| `src/eylemler.ts` | Hide, status and start actions; tested without depending on Logseq |
| `src/ag.ts` | Requests to the local endpoint; error classes `kapali` (refused), `yasak` (403), `zaman-asimi` (3 s timeout), `beklenmedik` (unexpected) |
| `src/ayar.ts` | Mapping and validation between the tool's settings and the plugin's settings |
| `src/not.ts` | Quick note flow (`DefterApi` injected) |
| `src/kalinan.ts` | Storing the last page and returning to it at startup |
| `src/sunucu.ts` | API server start/stop (experimental) |
| `src/metin.ts` | Every user-visible string, both languages in one table (`Record<Dil, Metinler>`) |
| `src/mesajlar.ts` | Thin facade that picks strings by the active language |

### Local endpoint contract

The address is `http://127.0.0.1:<port>`; every request must carry the `X-Logseq-Tepsi: 1` header (the tool rejects requests without it).

| Request | Response |
| --- | --- |
| `GET /durum` | `200 text/plain`: `logseq-tepsi <version>`, `gizli=<count>`, `logseq=<acik\|kapali>` lines; newer tools also add an `api=<acik\|kapali>` line (absent in older responses; the plugin accepts both) |
| `POST /gizle` | `204` |
| `POST /goster` | `204` |
| `GET /ayar` | `200 text/plain`: `key=value` lines (`kucultme`, `tik`, `kapaliyken_tik_acar`, `kisayol_goster_gizle`, `oturumda_gizli_baslat`, `baslangicta_calis`, `kisayol_not`, `not_hedefi`, `kalinan_sayfa`, `api_otomatik_baslat`, `api_otomatik_bekleyen`; newer tools also `dil=otomatik\|tr\|en`) |
| `POST /ayar` | Body: one or more `key=value` lines. `204` on success; if the body contains `api_otomatik_baslat`, `200` + `api_otomatik_baslat=yazildi\|beklemede\|hata` (plus `api_otomatik_neden=...` on error); if invalid (including both shortcuts being the same, or a conflict between two concurrent requests) `400` + reason; `503` if the window owner does not answer in time |

<details>
<summary><strong>CORS and origin</strong></summary>

The plugin iframe sends requests with `Origin: lsp://logseq.io` (`lsp://logseq.com` on some installs). Because a custom header is sent, the browser first makes an `OPTIONS` preflight; the tool answers with `Access-Control-Allow-Origin` (for allowed origins only), `Access-Control-Allow-Headers: X-Logseq-Tepsi` and `Access-Control-Allow-Methods: GET, POST, OPTIONS`.

</details>

## Troubleshooting

<details>
<summary><strong>A "tray tool is not running" warning appears, but the tray icon is there</strong></summary>

Check that the plugin's **Tool port** matches the tool's port (default `47123`). With a wrong port the button and commands cannot find the tool. A rejected CORS preflight produces the same warning, because the browser does not let the plugin tell the two apart.

</details>

<details>
<summary><strong>The Tepsi button does not appear in the toolbar</strong></summary>

Once any plugin button has been pinned, Logseq shows only pinned buttons in the toolbar; the others sit in the toolbar's plugin menu. Find the Tepsi button there and pin it, or run `sh kur.sh --sabitle` with Logseq closed. The command palette and the shortcut are not affected.

</details>

<details>
<summary><strong><code>Tepsi: start tool</code> opens a confirmation dialog</strong></summary>

Logseq's `logseq.App.openExternalLink` only opens `http(s)` URLs and silently ignores custom schemes. So the plugin opens `logseq-tepsi://baslat` with `window.open`. Logseq intercepts it and shows a confirmation dialog for schemes other than `http`, `https` and `mailto`. If you confirm, Windows passes the URL to the registered application (the tool itself); the plugin then polls `/durum` for a few seconds and reports the result. If the URL is not registered, run `logseq-tepsi kur` first.

</details>

<details>
<summary><strong>A shortcut change did not take effect</strong></summary>

The in-Logseq shortcut (`Hide-to-tray shortcut`) takes effect when the plugin is reloaded. The tool's global shortcuts apply immediately.

</details>

## Development and testing

```sh
bun install --frozen-lockfile
bun test          # network layer, settings mapping, actions (fake fetch) and bilingual strings
bun run build     # dist/main.js + dist/index.html
```

`bun test` runs 137 tests (2026-12-11: 137 passed, 0 failed). `test/metin.test.ts` checks that both languages have the same key set, that no string is empty and that the English strings contain no Turkish-specific letters. `node_modules` and `dist` are not committed; `dist` goes into the release package (the GitHub release zip). The repository's CI builds and tests the plugin on every push.

## Limits

- Windows-focused; the tray tool itself is Windows-only.
- A change to the in-Logseq shortcut does not apply until the plugin is reloaded (global shortcuts apply immediately).
- If the CORS preflight is rejected, the plugin reports it as "tool not running" (the browser does not distinguish the two).
- The API server start/stop channel and the live refresh after a language change were designed by reading Logseq's code and have not been verified in a live Logseq.

## Dependencies

| Dependency | Version | Role |
|---|---|---|
| `@logseq/libs` | `0.3.4` (pinned) | Logseq plugin API |
| [Bun](https://bun.sh) | development | Build (`build.ts`) and tests; not needed for a user install |

## What's New

- **v0.2.1:** Release fix. The v0.2.0 tag sat on a commit with a broken CRLF test, so no release package was built; the content is the same as v0.2.0.
- **v0.2.0:** Bilingual UI (Turkish/English) and the `Dil / Language` setting; command labels, notifications, tooltip and settings page refresh on a language change. Review fixes.
- **v0.1.0:** First release. Toolbar button, commands, shortcut, startup check; the tool's settings on the plugin settings page; quick note, return to the last page, API server start/stop (experimental); `kur.sh`.

## License

MIT. See [LICENSE](https://github.com/Ercaner1988/logseq-tepsi/blob/main/eklenti/LICENSE).
