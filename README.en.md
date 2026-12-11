<!-- synced-from: README.md sha256:94c5d414e6041c54b6b8fc684c4e30bb9b891e964c87cab1bb36248fe733ef94 -->

# logseq-tepsi — Windows Tray Tool and Plugin for Logseq

<p align="center">
  <a href="README.md">🇹🇷 Türkçe</a> | <a href="README.en.md">🇬🇧 English</a>
</p>

<p align="center">
  <a href="https://github.com/Ercaner1988/logseq-tepsi/releases"><strong>⬇️ Download (Releases)</strong></a> • <a href="#whats-new"><strong>📰 What's New</strong></a> • <a href="eklenti/README.en.md"><strong>🧩 Plugin</strong></a> • <a href="https://github.com/Ercaner1988/logseq-tepsi/issues"><strong>🐞 Report an issue</strong></a> • <a href="LICENSE"><strong>⚖️ License</strong></a>
</p>

> **logseq-tepsi:** When you minimize Logseq, it leaves the taskbar and hides in the system tray (notification area); one click or `Ctrl+Alt+L` brings it back, and `Ctrl+Alt+N` opens a quick note. A Windows tool (Rust) plus a Logseq plugin ("Tepsi", Turkish for "tray").

<p align="center">
  <img src="docs/gorsel/tepsi-menusu.png" alt="Tray menu and the Settings submenu">
</p>

<p align="center">
  <img src="docs/gorsel/tepsi-kapali.png" alt="Faded tray icon while Logseq is closed"> <img src="docs/gorsel/logseq-arac-cubugu.png" alt="The Tepsi button in the Logseq toolbar">
</p>

---

## 📑 Contents and Tabbed Index

<details open>
<summary><strong>[Collapse / Expand the Tree]</strong></summary>

- [What it does](#what-it-does)
  - [Capability tabs](#capability-tabs)
- [Quick start](#quick-start)
- [Architecture](#architecture)
  - [Crates](#crates)
  - [What happens when you press the tray button](#what-happens-when-you-press-the-tray-button)
- [Installation](#installation)
- [Usage examples](#usage-examples)
- [Settings](#settings)
  - [API server autostart](#api-server-autostart)
- [Local endpoint](#local-endpoint)
- [Security and privacy](#security-and-privacy)
- [Troubleshooting](#troubleshooting)
- [Testing](#testing)
- [Verification status and limits](#verification-status-and-limits)
- [Dependencies](#dependencies)
- [What's New](#whats-new)

</details>

---

## What it does

The Logseq desktop app has no tray feature: a minimized Logseq takes up taskbar space, and closing it quits it entirely. **logseq-tepsi** fills that gap with two parts:

1. **Tray tool** (`logseq-tepsi.exe`): a small Windows program that runs in the background. It puts the Logseq icon in the tray, hides Logseq's window when it is minimized, registers global hotkeys, and opens a local-only endpoint (`127.0.0.1:47123`) for the plugin to talk to.
2. **Logseq plugin** ("Tepsi"): manages the tool from inside Logseq. It adds a hide button to the toolbar, commands to the command palette, and a settings page, and returns to the page you were on when Logseq starts.

The tool never touches the network. It interacts with Logseq only by starting `Logseq.exe`, passing commands to the plugin through a `logseq://` URL, probing Logseq's API port `127.0.0.1:12315` with a bare connection, and, while Logseq is closed, editing a single key (`:server/autostart`) in `configs.edn`.

| Parameter | Value | Operational role |
|---|---|---|
| **System type** | Rust desktop tool (Win32, single binary) + TypeScript Logseq plugin | `logseq-tepsi.exe` is the tray process; the plugin runs inside Logseq |
| **Version** | 0.2.1 | `Cargo.toml`, `eklenti/package.json` |
| **License** | MIT | `LICENSE` |
| **Platform** | Windows only | Win32 API through `windows-sys` |
| **UI language** | Turkish, English | The tool follows the Windows language, the plugin follows Logseq's |
| **Local endpoint** | `127.0.0.1:47123` (loopback only) | Plugin ↔ tool contract |
| **Network access** | None | No outbound requests |
| **Idle load** | CPU close to zero | Minimize is caught by an event, no polling |
| **Tests** | 288 Rust + 137 plugin tests | Last run 2026-12-11, all passing |

### Capability tabs

<details open>
<summary><strong>1.1 Hiding to the tray</strong></summary>

- Puts a single icon in the tray (Logseq's own icon, tooltip "Logseq"). While Logseq is closed the icon is faded (grey, semi-transparent) and the tooltip says "Logseq is closed, click to open" (the tooltip follows the `tik` and `kapaliyken_tik_acar` settings; it adds "hotkey could not be registered" if a hotkey failed and "hotkeys conflict" if both hotkeys are the same key). The state is polled every 2 s and the icon is refreshed only on change. If the icon cannot be added or the minimize hook cannot be installed, the tool logs it and retries with growing delays (1 s ... 30 s); without the hook the tooltip says "minimize cannot be tracked".
- When a Logseq main window is minimized it is hidden: the taskbar button disappears (not with `kucultme = gorev_cubugu`). The event is caught with `SetWinEventHook(EVENT_SYSTEM_MINIMIZESTART)`; no polling, zero idle CPU. If the event arrives before `IsIconic` updates, the tool checks once more after a short delay.
- **Multiple windows:** each window is tracked separately (the hidden set). Left click: if any window is visible, all are hidden; otherwise the most recently hidden one is shown (restored and brought to front); if Logseq is not running, Logseq is started (not with `kapaliyken_tik_acar = hayir`). In the default `tik = tek` mode a double click counts as a single click; in `tik = cift` mode only a double click shows/hides and a single click does nothing.
- **Startup scan:** if the tool starts while Logseq is open, it hides a minimized window (not with `kucultme = gorev_cubugu`) and remembers an already hidden one so it can be brought back from the tray.
- The close (X) button is left alone: Logseq quits, the tool and icon stay.
- **Single instance:** a second copy exits immediately, but first tells the running copy to "re-add the icon" (icon, hook and startup scan are refreshed).

</details>

<details>
<summary><strong>1.2 Tray menu</strong></summary>

- Right-click menu: **Show**, **Show all**, **Hide to tray**, **Exit**, **Close tray tool**, **Quick note**, **Start/stop API server (experimental)** and the **Settings** submenu.
- **Exit** closes every Logseq main window (a hidden one is made visible first, then `WM_CLOSE`); the tool stays in the tray, and clicking the icon opens Logseq again.
- **Close tray tool** closes only the tool and leaves Logseq alone (a hidden window is shown first). When the session ends (`WM_ENDSESSION`) a hidden window is shown.
- The API item is faded while Logseq is closed; its label states the server's status. It relies on the plugin's undocumented `doAction` channel and has not been verified live, so it is marked "experimental".
- The **Settings** submenu contains every option in the [Settings](#settings) table; a choice takes effect immediately and is saved.

</details>

<details>
<summary><strong>1.3 Global hotkeys</strong></summary>

- `Ctrl+Alt+L` (`kisayol_goster_gizle`): hides Logseq if visible, shows it if hidden, starts it if closed.
- `Ctrl+Alt+N` (`kisayol_not`): opens a [quick note](#capability-tabs).
- Hotkeys are registered with `RegisterHotKey`. If another program holds the key, the tool logs it, the tooltip warns, and registration is retried with growing delays (1 s ... 30 s). The two hotkeys cannot be the same key; they can be swapped. Syntax rules are in the [Settings](#settings) table.

</details>

<details>
<summary><strong>1.4 Quick note</strong></summary>

- Global hotkey `kisayol_not` (default `Ctrl+Alt+N`) or **Quick note** in the menu: if Logseq is hidden it is shown and brought to front; if closed it is started, and the tool waits until the main window is visible **and the plugin has checked in with the tool** (at most 60 s, polling every 500 ms; if the plugin never checks in but the window is visible, one attempt is made when the time runs out).
- It then runs `Logseq.exe "logseq://x-callback-url/invokeCommand?action=plugin.logseq-tepsi.models.anindaNot&payload=<target>"`. The URL reaches the running Logseq instance and calls the plugin's `anindaNot` model: `gunluk` appends an empty block to today's journal page, `yeni_sayfa` creates a page named "Not YYYY-MM-DD HH:mm" (a number is appended on a name clash); Logseq navigates there and opens the block for editing.
- **Why it waits:** a URL that arrives before the plugin has loaded is silently dropped by Logseq. The ready mark is recorded as a contact time (unix ms) when an authorised request with an allowed `Origin` arrives (the plugin's `GET /ayar` at startup). Only contact after the start of the CURRENT main Logseq process (`GetProcessTimes`) counts as ready, so a contact from a previous instance never counts, even if Logseq is closed and quickly reopened. The mark is reset whenever Logseq is seen closed and when the tool starts Logseq itself. A second request while a note is being prepared is ignored.

</details>

<details>
<summary><strong>1.5 Logseq plugin ("Tepsi")</strong></summary>

- **Toolbar button:** hides Logseq to the tray when clicked.
- **Command palette** (`Ctrl+Shift+P`): `Tepsi: hide Logseq to the tray`, `Tepsi: status`, `Tepsi: start tool`, `Tepsi: quick note`, `Tepsi: start/stop API server (experimental)`.
- **Plugin shortcut:** default `Ctrl+Shift+X` (`Cmd+Shift+X` on Mac).
- **Settings page:** changes the tray tool's settings from inside Logseq (synchronised with the tool through `GET/POST /ayar`).
- **Last page:** returns to the last viewed page when Logseq starts (stays on the home page if that page was deleted).
- **Startup check:** warns once if the tool is not running when Logseq starts.
- Details: [eklenti/README.en.md](eklenti/README.en.md).

</details>

<details>
<summary><strong>1.6 API server (experimental)</strong></summary>

- The tool knows whether Logseq's HTTP API server on `127.0.0.1:12315` is running through a short TCP connection (300 ms). `GET /durum` ends with `api=acik|kapali` from a live probe; the menu label uses the latest result of a background thread that updates every 2 s. While Logseq is closed nothing is probed, so opening the menu never waits.
- Start/stop from the menu calls the plugin's `apiSunucusu` model through the same `logseq://` URL path. The plugin's access to `window.top.apis.doAction` has not been verified live, so the menu labels and plugin commands are marked "(experimental)".
- The `api_otomatik_baslat` setting is the `:server/autostart` value in Logseq's `configs.edn`; see [API server autostart](#api-server-autostart).

</details>

<details>
<summary><strong>1.7 Language (Turkish / English)</strong></summary>

- The tray menu, Settings submenu, icon tooltip, `kur`/`kaldir` console output, the startup shortcut's description and the human-readable reasons returned by the endpoint (`POST /ayar` 400 body, `api_otomatik_neden`) follow the `dil` setting.
- `otomatik` (default) follows the Windows display language (`GetUserDefaultUILanguage`; Turkish if the primary language is Turkish, otherwise English); `tr` and `en` override it. The **Language** section at the end of the Settings submenu has three radio items; a choice applies immediately (tooltip at once, menu on its next opening).
- All texts live in the `metin/` crate; every text exists in both languages and a missing translation does not compile.
- **Not translated:** setting keys and values (`evet`/`hayir`, `tepsi`, ...), the endpoint contract (`GET /durum`, `key=value` bodies, HTTP status lines), `gunluk.txt` (internal log, Turkish) and the output of the `--sina-*` test commands.

</details>

<details>
<summary><strong>1.8 Logseq path, log and DPI</strong></summary>

- **The Logseq path is not hard-coded.** Order: the process path of the running main window; `%LOCALAPPDATA%\logseq-tepsi\logseq-yolu.txt` (last known path, written by the tool); registry Uninstall entries (HKCU, HKLM, WOW6432Node; `InstallLocation`, `DisplayIcon`, `UninstallString`; highest `DisplayVersion` first, numeric comparison: `0.10.15` < `2.0.2`); hard-coded paths as a last resort. A path older than the highest installed version (e.g. an old Squirrel install next to 2.x) is neither saved nor read. The first existing one is used.
- Logseq is started as a detached process (`ELECTRON_RUN_AS_NODE` removed, empty stdio, `DETACHED_PROCESS` + new process group + breakaway from the job object when allowed).
- **Log:** `%LOCALAPPDATA%\logseq-tepsi\gunluk.txt` (UTC timestamps; rotates to `gunluk.eski.txt` at 64 KB; panic messages go here too).
- **DPI:** `PER_MONITOR_AWARE_V2` is requested at runtime (no manifest).

</details>

## Quick start

1. Download `logseq-tepsi.exe` from [Releases](https://github.com/Ercaner1988/logseq-tepsi/releases) and put it in a permanent folder (e.g. `C:\Tools\logseq-tepsi\`).
2. Run it once: `logseq-tepsi kur`. This registers a shortcut that starts the tool when you sign in and the `logseq-tepsi://` URL. Then start the tool with `logseq-tepsi` (or sign in again).
3. In Logseq: **Plugins → Marketplace → "Tepsi" → Install**. The Tepsi button appears in the toolbar.
4. Minimize Logseq: the window goes to the tray. Click the icon or press `Ctrl+Alt+L`: it comes back.

## Architecture

[![logseq-tepsi architecture diagram](docs/mimari.en.svg)](docs/mimari.en.html)

**[Open the interactive architecture](docs/mimari.en.html)** · GitHub does not run HTML in the page; download the file via **Raw / Download** and open it in a browser. You can select nodes and drag and zoom the map. The diagram is generated from Archify-Graft's workspace index (Cargo dependencies); it is not a runtime execution trace.

Design principle: **decisions in pure code, side effects in the shell.** Everything that decides what to do (decision tables, settings parsing, the HTTP parser, the EDN editor, the hotkey parser) lives in Win32-free crates and is verified by unit tests. Win32 calls are made only in `sistem/` and the binary crate (`src/`).

### Crates

| Crate | Folder | Responsibility |
|---|---|---|
| `logseq-tepsi` | `src/` | Win32 shell: window, tray icon, message loop, applying settings (`ayarlar`), sending quick-note/API URLs (`not_gonder`), bridge to the TCP server (`uc_sunucu`) |
| `logseq-tepsi-cekirdek` | `cekirdek/` | Win32-free pure code: decision tables (`mantik`), setting-dependent behaviour (`davranis`), the hidden set (`gizlenen`), path candidates and registry value parsing (`yollar`), reading/writing `ayar.toml` (`ayar`), menu model (`menu`), the `logseq://` URL and Logseq-ready decision (`not`), log format (`gunluk`), command line (`komut`) |
| `logseq-tepsi-metin` | `metin/` | ALL user-facing texts (Turkish and English), the `dil` preference and the `LANGID` → language decision; dependency-free. `gunluk.txt` texts are not here |
| `logseq-tepsi-kisayol` | `kisayol/` | Global hotkey string parser and registration plan (release first, then register); depends only on `metin` |
| `logseq-tepsi-uc` | `uc/` | Local endpoint: HTTP parser and authorisation decision (`uc`), thread-per-connection TCP server (`sunucu`), synchronous settings hand-off to the window owner (`devir`), `/durum` cache (`onbellek`) |
| `logseq-tepsi-logseq` | `logseq/` | Logseq side (Win32-free): narrow EDN editor for `configs.edn` (`edn`), backed-up atomic writes (`yapilandirma`), API server probing and the `api_otomatik_baslat` decision table (`api`) |
| `logseq-tepsi-sistem` | `sistem/` | Windows layer: registry (`kayit`), startup shortcut and `kur`/`kaldir` (`kurulum`), Windows display language (`dil`), global hotkey registration (`tus`), faded tray icon (`soluk`), process queries (`surec`) |
| Plugin | `eklenti/` | TypeScript Logseq plugin (built and tested with Bun); talks to the local endpoint with `fetch` |

### What happens when you press the tray button

1. The **Tepsi** button in Logseq (the plugin) sends `POST http://127.0.0.1:47123/gizle`; the request carries the `X-Logseq-Tepsi: 1` header and the plugin's origin (`Origin: lsp://logseq.io`).
2. The tool's local endpoint (`uc/`) reads the request on its own thread and checks the header, origin and `Host`; a request that fails gets 403.
3. The endpoint does not touch windows itself: it hands the job to the tool's hidden message window with `PostMessageW` and returns `204` at once.
4. The message window (`src/`) hides every visible Logseq main window and adds them to the hidden set; the taskbar button disappears.
5. Clicking the tray icon or pressing `Ctrl+Alt+L` brings back the most recently hidden window.

The plugin finds the tool through **the "Tool port" in its settings** (default `47123`). If the tool is not listening on that port, the plugin reports "The tray tool is not running or cannot be reached"; see [Troubleshooting](#troubleshooting).

## Installation

<details open>
<summary><strong>Tab A: Prebuilt binary (recommended)</strong></summary>

1. Download `logseq-tepsi.exe` from [Releases](https://github.com/Ercaner1988/logseq-tepsi/releases) and put it in a permanent folder.
2. Run once:

```sh
logseq-tepsi kur
```

</details>

<details>
<summary><strong>Tab B: Build from source</strong></summary>

```sh
git clone https://github.com/Ercaner1988/logseq-tepsi.git
cd logseq-tepsi
cargo install --path . --locked
logseq-tepsi kur
```

</details>

<details>
<summary><strong>Tab C: Logseq plugin</strong></summary>

- **Marketplace:** in Logseq, Plugins → Marketplace → "Tepsi" → Install.
- **Zip:** unpack `logseq-tepsi-v*.zip` from [Releases](https://github.com/Ercaner1988/logseq-tepsi/releases), put the `logseq-tepsi` folder under `~/.logseq/plugins/` and restart Logseq.
- **From source:** `cd eklenti && sh kur.sh` (builds, tests and copies to `~/.logseq/plugins/logseq-tepsi`). Details: [eklenti/README.en.md](eklenti/README.en.md).

</details>

<details>
<summary><strong>Tab D: What <code>kur</code> and <code>kaldir</code> do</strong></summary>

`kur` ("install"; idempotent, reports what it does; the output language follows the `dil` setting in `ayar.toml`, or the Windows language if the file is missing; `kur` does not write the settings file):

- Creates the startup shortcut `%APPDATA%\Microsoft\Windows\Start Menu\Programs\Startup\Logseq-tepsi.lnk` with the `--oturum` argument (`oturumda_gizli_baslat` applies only when started with this argument). If the shortcut exists and points to the same exe with the same argument it is left alone; if it points elsewhere, has a different argument (old install) or is broken, it is rewritten and the tool says so.
- Writes the `HKCU\Software\Classes\logseq-tepsi` URL scheme (`"<exe>" --url "%1"`). The `--url` argument only starts the tool (if it is already running, the running copy gets "re-add the icon").
- Task Scheduler is not used.

`logseq-tepsi kaldir` ("remove"): deletes only the shortcut and scheme key it added.

</details>

## Usage examples

| Command | Syntax | Effect |
|---|---|---|
| Start | `logseq-tepsi` | Starts the tool; if already running, refreshes the icon and exits |
| Session start | `logseq-tepsi --oturum` | Mode used by the startup shortcut; with `oturumda_gizli_baslat = evet` it starts Logseq hidden |
| Install | `logseq-tepsi kur` | Startup shortcut + `logseq-tepsi://` URL scheme |
| Remove | `logseq-tepsi kaldir` | Deletes only what it added |
| Status | `curl -H "X-Logseq-Tepsi: 1" http://127.0.0.1:47123/durum` | Version, hidden window count, Logseq and API state |
| Hide | `curl -X POST -H "X-Logseq-Tepsi: 1" http://127.0.0.1:47123/gizle` | Hides visible Logseq windows to the tray |
| Setting | `curl -X POST -H "X-Logseq-Tepsi: 1" --data "tik=cift" http://127.0.0.1:47123/ayar` | Applies and saves the setting immediately |

## Settings

Single source: `%LOCALAPPDATA%\logseq-tepsi\ayar.toml` (TOML; values are strings, `evet`/`hayir` mean yes/no). The **Settings** submenu in the tray, the plugin settings and `GET/POST /ayar` read and write the same settings; a choice takes effect immediately and is saved atomically (temporary file + rename).

| Key | Values (default first) | What it does |
| --- | --- | --- |
| `kucultme` | `tepsi`, `gorev_cubugu` | `tepsi`: minimizing hides Logseq to the tray. `gorev_cubugu`: the minimize hook does not hide (the menu's "Hide to tray" and `POST /gizle` still do) |
| `tik` | `tek`, `cift` | Which click on the tray icon shows/hides (single or double); the other click type does nothing. The right-click menu opens in both modes |
| `kapaliyken_tik_acar` | `evet`, `hayir` | Whether clicking the icon while Logseq is closed starts Logseq (Show in the menu and the global hotkey always start it) |
| `kisayol_goster_gizle` | `Ctrl+Alt+L`; empty = off | Global hotkey (`RegisterHotKey`): hides if visible, shows if hidden, starts Logseq if closed. `Ctrl`, `Alt`, `Shift`, `Win` + letter/digit/`F1`-`F24`/`Space`/`Enter`/`Tab`/`Esc`/arrow and navigation keys; case-insensitive, ASCII only; at least one of `Ctrl`/`Alt`/`Win` is required (`Shift` alone only with an F key). Stored in canonical form (`Ctrl+Alt+L`). If registration fails (another program uses it) it is logged, the tooltip warns, and registration is retried with growing delays (1 s ... 30 s). When settings change, all changed hotkeys are released first and then registered (the two hotkeys can swap). Turning it off in the menu empties it, turning it on writes the default |
| `oturumda_gizli_baslat` | `hayir`, `evet` | Only when the tool starts from the startup shortcut with `--oturum`: starts Logseq if it is not running and hides it to the tray once its main window appears (polled every 1 s for at most 90 s). No effect when started by hand |
| `baslangicta_calis` | `evet`, `hayir` | NOT stored in the file: it is whether the startup shortcut (`Startup\Logseq-tepsi.lnk`) exists. Changing it creates/deletes the shortcut (the URL scheme is untouched) |
| `kisayol_not` | `Ctrl+Alt+N`; empty = off | Global hotkey for quick note (same syntax rules as `kisayol_goster_gizle`). It may NOT equal `kisayol_goster_gizle`: `POST /ayar` returns 400 + reason, and a menu request is logged and rejected; swapping both in one body is accepted |
| `not_hedefi` | `gunluk`, `yeni_sayfa` | Where a quick note goes (today's journal or a new page); passed to the plugin as the URL's `payload` |
| `kalinan_sayfa` | `evet`, `hayir` | Whether the plugin returns to the last viewed page when Logseq starts. Stored in the file and synchronised with the plugin setting; the plugin does the navigation |
| `api_otomatik_baslat` | `evet`, `hayir` | NOT stored in the file: the real source is the top-level `:server/autostart` value in `%APPDATA%\Logseq\configs.edn` (missing key or `nil` = `hayir`) |
| `dil` | `otomatik`, `tr`, `en` | UI language. `otomatik`: Turkish if the Windows display language is Turkish, otherwise English. Case-insensitive; an invalid value gets 400 from `POST /ayar` |

<details>
<summary><strong>If the settings file is missing, corrupt or locked</strong></summary>

If the file is missing, defaults are used (and logged). If the content is corrupt (TOML error, invalid value or non-UTF-8 byte) it is moved aside as `ayar.toml.bozuk-<unix seconds>` (older aside files are never overwritten; a suffix is added within the same second), defaults are used and it is logged; if it cannot be moved aside, the file is never overwritten. If the file cannot be read (an I/O error such as a lock or permission, which does not mean the content is corrupt) the file is left alone, defaults are used and it is not overwritten during that session. Unknown keys are kept with a warning and written back unchanged on save.

</details>

### API server autostart

Logseq reads `:server/autostart` at startup (asar: `electron.server/reset-state!`; the `server-indicator` component sends `:server/do :restart` 1 s later if `:autostart` is true). The tool manages this key as follows:

<details>
<summary><strong>Write rules, the EDN editor and the backup</strong></summary>

- **Writes happen only while Logseq is closed.** A request made while Logseq is open (menu, `POST /ayar`, plugin) is stored in `ayar.toml` as `api_bekleyen = "evet"|"hayir"` (not settable through the endpoint); the menu label, `GET /ayar` (`api_otomatik_bekleyen`) and the plugin say "will apply when Logseq closes". The "Logseq is closed" rule is the SAME for menu requests and for the pending path in status polling: no main window **and** no `Logseq.exe` process (`CreateToolhelp32Snapshot`; only processes at known Logseq paths count, another program with the same name does not; a process whose path cannot be read and a process list that cannot be taken count as present) **and** the window is absent in **2 consecutive status polls** 2 s apart (~2 s at the earliest, ~4 s at the latest after the window disappears). If any condition fails, the request waits. If the requested value is already the real one, the pending value is removed. `POST /ayar` reports the result: written, pending, or error + reason. If `configs.edn` cannot be read or has an unexpected structure, the real value is unknown: the request returns `hata` (error) + reason (it never assumes `false` and claims "written").
- **Narrow text editor** (`logseq/src/edn.rs`; not a full EDN parser): finds the elements of the top-level `{ ... }` map (aware of strings, `;` comments, `\x` character literals, nested `{ [ (`, `#{}`, `#"..."`, tagged elements). If `:server/autostart` exists, only its value (`true`/`false`) changes (a value other than `true`/`false`/`nil` is not overwritten); `##Inf`/`##-Inf`/`##NaN` are single symbols; if the key is missing it is added before the closing `}` using the file's line ending (LF/CRLF) and indentation; all other bytes stay as they are and a UTF-8 BOM is preserved. Output is re-parsed before writing (a fuse): unless the key appears exactly once with the expected value, nothing is written. **Writing is refused on unexpected structure** (`#_`, `^`, a non-map top level, an unclosed container, trailing content, an odd number of elements, a duplicate key, a value other than `true/false/nil`) and only a fixed reason is logged.
- A one-time backup `configs.edn.tepsi-yedek` is taken before the first write (no backup, no write); both the backup and the write are atomic (`configs.edn.tepsi-yedek-tmp` / `configs.edn.tepsi-tmp` + rename). **The backup contains the whole file, including the tokens in `:server/tokens`**: do not put it in a repository, a share or the cloud.
- File content, tokens and values are NEVER printed to the log, error messages or test output; tests use fake content generated from a word list and never touch the real `configs.edn`.
- The API server probe is a 300 ms TCP connection to `127.0.0.1:12315` (Logseq's default; if `:server/host`/`:server/port` were changed, the probe is wrong).

</details>

## Local endpoint

`127.0.0.1:47123` (loopback only; if binding fails it is logged and the tool keeps running). This contract is shared with the plugin and is stable.

| Request | Response |
| --- | --- |
| `GET /durum` | 200 `text/plain; charset=utf-8`: `logseq-tepsi <version>\ngizli=<count>\nlogseq=<acik\|kapali>\napi=<acik\|kapali>\n` (the first three lines are a fixed contract; `api` is the TCP probe of Logseq's API server, cached for 1 s) |
| `POST /gizle` | 204; hides all visible Logseq main windows to the tray |
| `POST /goster` | 204; shows all main windows in the tray, the most recently hidden one in front |
| `GET /ayar` | 200 `text/plain; charset=utf-8`: `key=value` lines (`kucultme`, `tik`, `kapaliyken_tik_acar`, `kisayol_goster_gizle`, `oturumda_gizli_baslat`, `baslangicta_calis`; fixed order) + `kisayol_not`, `not_hedefi`, `kalinan_sayfa`, `api_otomatik_baslat`, `api_otomatik_bekleyen` + `dil` last |
| `POST /ayar` | Body: one or more `key=value` lines (`Content-Length` required, at most 1024 bytes). If all are valid, the request waits until the window owner has applied and saved them (at most 1.5 s): 204; if the body contains `api_otomatik_baslat`, 200 + `api_otomatik_baslat=yazildi\|beklemede\|hata` (written/pending/error; on error also `api_otomatik_neden=...`). Without a timely answer the request is cancelled: 503. If any is invalid, none is applied: 400 + reason (in the active `dil`). Missing `Content-Length` 411, larger than 1024 bytes 413 |
| `OPTIONS` (preflight) | For an allowed Origin 204 + `Access-Control-Allow-Origin: <same origin>`, `Access-Control-Allow-Methods: GET, POST, OPTIONS`, `Access-Control-Allow-Headers: X-Logseq-Tepsi`, `Access-Control-Allow-Private-Network: true`; otherwise 403 |

<details>
<summary><strong>Server details</strong></summary>

Blocking `accept` (zero idle CPU); each connection is handled on its own thread (at most 8 at once, beyond that 503 immediately), so a slow or stuck client (2 s read limit) never blocks the others. A minimal HTTP/1.1 parser: request line and headers; a body is read only for an authorised `POST /ayar`; header block at most 8 KB, total read 2 s, every connection is closed. Unknown path 404, wrong method 405, malformed request 400, oversized request 431, timeout 408. Window and settings work is not done on the HTTP thread: hide/show is handed to the message window with `PostMessageW`, setting values through a queue and `SendMessageTimeoutW` (the result is awaited and cancelled on timeout).

</details>

## Security and privacy

- **Closed to the outside:** the endpoint listens only on `127.0.0.1`; the tool connects to no external address.
- **Header required:** every request except `OPTIONS` must carry `X-Logseq-Tepsi: 1`, otherwise 403. The body of an unauthorised request is never read.
- **Origin allow-list:** if present, `Origin` must be `lsp://logseq.io` or `lsp://logseq.com` (`cekirdek/src/uc.rs` `IZINLI_ORIGINLER`). `null` and `file://` are deliberately excluded: sandboxed iframes and local HTML files send them too. A local process that sends no Origin (such as curl) passes only with the custom header.
- **DNS rebinding defence:** if present, `Host` must be `127.0.0.1:47123` or `localhost:47123`.
- **Secrets:** `configs.edn` content and tokens are never written to the log, error messages or test output.

## Troubleshooting

<details open>
<summary><strong>The plugin says "tray tool is not running" but the tray icon is there</strong></summary>

The plugin looks for the tool on **the port in its own settings**. If that setting differs from `47123` (e.g. `47122`), the tool is not found even though it is running and the hide button fails; the tray icon and global hotkeys keep working because they do not go through the plugin.

1. See which port the tool listens on: the line `yerel uc: 127.0.0.1:47123 dinleniyor` ("local endpoint listening") in `%LOCALAPPDATA%\logseq-tepsi\gunluk.txt`.
2. In Logseq, set **Plugins → Tepsi → Settings → Tool port** to the same number (default `47123`) and restart Logseq.

</details>

<details>
<summary><strong>A hotkey does nothing or the tooltip says "hotkey could not be registered"</strong></summary>

Another program holds that key combination. The tool keeps retrying with growing delays; if it persists, pick another combination in the Settings submenu or the plugin settings.

</details>

<details>
<summary><strong>The Tepsi button is missing from the toolbar</strong></summary>

Once any plugin button has been pinned, Logseq shows only pinned buttons in the toolbar; the others sit in the toolbar's plugin menu. Find the Tepsi button there and pin it, or run `cd eklenti && sh kur.sh --sabitle` while Logseq is closed.

</details>

<details>
<summary><strong>The tool was killed and the Logseq window stayed hidden</strong></summary>

Start the tool again: the startup scan remembers the hidden window, and clicking the icon brings it back.

</details>

## Testing

```sh
cargo test --workspace --locked   # core, hotkey, text, system, endpoint, logseq and binary crates
cd eklenti && bun test            # plugin: network, settings mapping, quick note, last page, API start/stop
```

Last run (2026-12-11): **288 Rust tests and 137 plugin tests passed, 0 failed.** CI runs `cargo fmt --check`, `cargo clippy -D warnings`, `cargo test` and the plugin's `bun test` + `bun run build` on every push (`.github/workflows/ci.yml`).

<details>
<summary><strong>Live test commands (need the running tool and Logseq)</strong></summary>

```sh
logseq-tepsi --sina-gizle-goster   # calls the left-click handler twice (hide, show)
logseq-tepsi --sina-kucult         # tests the running tray process from outside: minimize, wait for hide, restore
logseq-tepsi --sina-simge-tikla    # sends a click to the running process's message window and checks the icon is registered
logseq-tepsi --sina-tik            # sends a single left-click message (even if Logseq is not open)
logseq-tepsi --sina-pencereler     # prints Logseq main windows and their state
```

The test commands leave the Logseq window visible and restored at the end. Output goes to the parent process's console.

</details>

## Verification status and limits

<details>
<summary><strong>Verified against Logseq 2.0.2 (asar reading)</strong></summary>

`C:\Program Files\Logseq\resources\app.asar` (ClojureScript text inside the source maps; searched read-only with `rg -a -o '.{0,300}pattern.{0,500}' app.asar`). None of this was tested against a live Logseq:

- **invokeCommand URL.** In the `(= action "/invokeCommand")` branch, the `electron.core` URL handler reads `{:action :payload}` with `get-URL-decoded-params parsed-url ["action" "payload"]` (`URL.searchParams`: standard percent decoding) and sends `send-to-focused-renderer "invokeCommand"`. In the renderer, `(defevent! :editor/invoke-command ...)` splits `action` on `.` (`[type id group]`, action = last) and, for `:plugin`, calls `plugin-api/invoke_external_plugin_cmd` with `id group action` and `payload` in a one-element vector; the `:models` group calls the plugin's `provideModel` function through `plugin-handler/call-plugin-user-model!` **by its exact name** (case preserved) with the `payload` string as the first argument. On the plugin side (`@logseq/libs` 0.3.4 `_callUserModel`) the `userModel[name]` function runs with the `payload` argument. That is why the plugin id must equal the folder name (`logseq-tepsi`) and `.` is not encoded in the URL.
- **Second instance.** `Logseq.exe <url>` goes to the `electron.core` `second-instance` handler: `win/switch-to-window!` (restores if minimized, calls `focus`) and processes the first `logseq:` argument on the command line with `open-url-handler`. This handler does not itself show a hidden (`SW_HIDE`) window (inferred from reading; the tool shows the window beforehand for quick notes). For the API start/stop URL the window is not shown.
- **A URL arriving before the plugin loads is lost.** `call-plugin-user-model!` is `(when-let [pl (get-plugin-inst pid)] ...)`; without a plugin instance it silently returns `nil`. That is why the tool waits for the plugin to reach it (the `Origin` mark).
- **API server.** `electron.server/do-server!` `:start` (only in state `nil/:closed/:error`), `:stop`, `:restart`; the renderer's own menu sends `:restart` to start and `:stop` to stop (`(ipc/ipc :server/do :restart)`). Default address `get-host` = `127.0.0.1`, `get-port` = `12315`. Autostart: `reset-state!` reads `:autostart (cfgs/get-item :server/autostart)`; the `server-indicator` component loads the state at startup and sends `:server/do :restart` 1 s later if `:autostart` is true.
- **doAction format.** `frontend.util/ipc` passes a transit JSON string to `window.apis.doAction` when the arguments contain no JS object; `electron.handler/decode-main-ipc-message` applies `bean->clj` if it is not a string, the `handle` multimethod dispatches on `(keyword (first args))`, and if the last element is `js-obj` it returns the result through `bean->js`. That is why the plugin passes the array `["server/do","restart","js-obj"]` (`handle :server/do [_win [_ action]]`).
- **Page APIs.** `logseq.api/create_page` returns an existing page (`<get-block name`); `create_journal_page` takes `YYYY-MM-DD` or a `Date` and calls `create_page ... {:journal true :redirect false}`. The plugin first looks for today's journal with a `:block/journal-day` query and calls `createJournalPage` only if there is none.

</details>

<details>
<summary><strong>Not verified live</strong></summary>

The following rest on the asar reading and unit tests; they have not been tried in a running Logseq:

- That the `invokeCommand` URL reaches the running instance through a real `Logseq.exe` second instance and triggers the plugin's `anindaNot`/`apiSunucusu` models (including Windows command-line argument passing).
- The quick-note chain: `:block/journal-day` query with `logseq.DB.datascriptQuery`, an empty block with `Editor.appendBlockInPage(.., "")`, `App.pushState('page', {name: <uuid>})` and `Editor.editBlock`; the journal page name may differ between DB and file graphs. A uuid is used for page routing.
- Access to `window.top.apis.doAction`: if the plugin iframe is isolated from the main window, `window.top.apis` throws `SecurityError`; the plugin then says "Logseq does not allow this in this version". Whether it works is unknown.
- Whether the `second-instance` `focus` call shows a hidden window (for quick notes the window is shown beforehand anyway; with the API start/stop URL a hidden window may appear).
- The exact timing of the plugin checking in with the tool (ready mark) after Logseq reopens; when the time runs out (60 s) one attempt is made if the window is visible.
- The synchronous `POST /ayar` hand-off (`SendMessageTimeoutW`) was tested only with a fake message window; not with the real tray window while a menu or another modal loop is open.
- The API status in the menu label is the background poller's latest result (at most 2 s old).
- Writing `configs.edn` was tested only with fake content; Logseq rewriting the file while closing was not measured beyond the ~4 s wait.

</details>

<details>
<summary><strong>Limits</strong></summary>

- Windows only.
- If the tool is killed with Task Manager, a hidden window may stay hidden; on restart the startup scan remembers it and clicking the icon brings it back.
- Multiple Logseq main windows are covered by unit tests (decision tables); live, only a single window was measured.
- The tray icon uses the version 0 callback (no `NIM_SETVERSION`): selecting with the keyboard (Enter) does not work. Moving to version 4 requires changing `mantik::tepsi_olayi` as well.
- With several Logseq installations in the registry and no running window or saved path, the first one found (HKCU, then HKLM) is tried.

</details>

## Dependencies

| Dependency | Declared version |
|---|---|
| `logseq-tepsi-cekirdek` | `{ path = "cekirdek" }` |
| `logseq-tepsi-uc` | `{ path = "uc" }` |
| `logseq-tepsi-sistem` | `{ path = "sistem" }` |
| `logseq-tepsi-logseq` | `{ path = "logseq" }` |
| `windows-sys` | `{ version = "0.59", features = [...] }` (13 Win32 features) |

Plugin (`eklenti/package.json`): `@logseq/libs` `0.3.4`; built and tested with Bun.

## What's New

- **Docs — README rewritten:** CHM layout, Archify-Graft architecture diagram, quick start, troubleshooting and a full English mirror (this file).
- **0.2.1 — release repair:** the `v0.2.0` tag sat on a commit with a broken CRLF test, so no release was built; the text test now counts correctly on a CRLF checkout too.
- **0.2.0 — bilingual UI:** tray menu, tooltip, `kur`/`kaldir` output and endpoint reasons in Turkish and English; `dil` setting (`otomatik`/`tr`/`en`); the plugin follows Logseq's language.
- **0.2.0 — review fixes and screenshots:** README images of the tray menu, the faded icon and the toolbar button.
- **0.1.0 — first release:** hide to tray on minimize, faded icon, global hotkeys, tray menu and Settings submenu, local endpoint (`/durum`, `/gizle`, `/goster`, `/ayar`), quick note, last page, API server start/stop (experimental) and `:server/autostart` management, Logseq plugin, CI and release workflows.
- **0.1.0 — deadlock fix:** showing/hiding by hotkey or click locked up the message loop (the set lock was held inside an `if let` condition).
- All releases: [Releases](https://github.com/Ercaner1988/logseq-tepsi/releases).
