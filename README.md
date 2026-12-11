


<div align="center">

# Nexora

**A fast, private web browser for Windows, written in Rust.**

Built-in ad and tracker blocking · HTTPS-only · 20 languages · No data kept after you close it

</div>

---

## Overview

Nexora is a lightweight Windows browser that puts privacy first without asking you to configure anything. It renders pages with Microsoft WebView2 and does everything else itself: tabs, bookmarks, history, downloads, extensions, and its own ad and tracker blocker, **Nexora Shield**. The core is written in Rust with no third-party dependencies and is covered by unit tests.

## Features

### Nexora Shield: ad and tracker blocking

- Judges **every request of every tab** before it is sent, using a domain list with subdomain matching and rules for requests to other sites.
- **A separate on/off switch for each tab.** Turning it off in one tab leaves all others protected.
- **Pause per site** for pages that need to load ads or scripts.
- Hides ad elements, pop-ups and video ads, and removes cookie and consent banners.
- Blocked requests get an empty, successful answer, so video players that wait for an ad carry on without it.
- Live counter of what was blocked on the current page.

### Privacy and security

- **HTTPS-only mode**, with an exception list for sites that only work over HTTP.
- **Strict tracking prevention** for third-party trackers and their storage.
- **Tracking parameters removed** from addresses (`fbclid`, `gclid`, `utm_*` and more).
- **Global Privacy Control** and **Do Not Track** signals, and fewer device details exposed to pages.
- **Cookies, cache and site data deleted** when Nexora closes, and optionally also your history and download list.
- **Padlock and warning indicator** in the address bar.
- **Pop-up protection:** a page can open a new tab or window only right after you clicked or pressed a key, and only one per action. Unrequested pop-ups are blocked and you are told.
- **Panic key** (`Ctrl+Shift+X`): closes private tabs and hides the window.
- **Panic button of your choice:** set any key or key combination in Settings; one press erases history, bookmarks, cookies, cache and saved passwords, and ends Nexora completely, including its background processes.
- Pages can only send harmless commands to the browser; privileged actions are protected by per-session tokens.

Each of these options can be changed in Settings.

### Browsing

- Pinned tabs, colour-coded tab groups, tab search, private tabs, reopen closed tab.
- Bookmarks bar with folders, drag and drop, a right-click menu, and import from other browsers.
- Reader view, find in page, zoom, print, view source, full screen and developer tools.
- Browser extensions installed from a downloaded ZIP file (experimental).
- Fast with many bookmarks and tabs: background tabs from your last session load only when you open them.
- Download manager, history and a start page with your favourites.
- **Offline game:** when you have no connection, play *Nexora Dash* until the page reloads by itself.

### Languages

Nexora starts in the language you chose in the installer, or in your Windows language, and you can change it at any time under Settings.

English · Deutsch · Français · Italiano · Español · Português · Nederlands · Polski · Čeština · Svenska · Dansk · Suomi · Română · Magyar · Ελληνικά · Türkçe · Русский · Українська · 日本語 · 한국어 · 简体中文

## Download and install

1. Open the **Releases** page and download `Nexora-Setup-1.28.0.exe`.
2. Run the installer and choose your language.
3. Start Nexora from the Start menu.

Nexora needs the Microsoft Edge WebView2 Runtime, which is included in current versions of Windows 10 and 11. The installer also lists Nexora under **Settings → Apps → Default apps**, so links and `.html` files can open in it.

## macOS (preview)

There is no ready-made Mac download yet. The source for macOS (11 or later, Apple Silicon and Intel) is provided as `Nexora-Mac-<version>.zip`. On a Mac, unzip it and run `bash mac/build-local.sh` in Terminal: it builds the app and a disk image (`Nexora-<version>.dmg`) that you open and drag onto Applications. See `mac/README-Mac.md`. An app you build yourself opens without the "unknown developer" warning. Because the app is not signed with a paid Apple certificate, open it the first time with a right-click, then **Open**.

The Mac version uses the system WebKit engine, so it has fewer features than the Windows version:

- The ad blocker works inside pages only; the request-level filter and the strict tracking prevention need WebView2.
- Browser extensions are not available.
- Shortcuts use the **Command** key instead of Ctrl.
- The panic button, delete-on-exit, bookmarks, history, languages, offline game and the design are the same.

## Keyboard shortcuts

| Action | Shortcut |
| --- | --- |
| New tab / private tab | `Ctrl+T` / `Ctrl+Shift+N` |
| Close / reopen tab | `Ctrl+W` / `Ctrl+Shift+T` |
| Address bar | `Ctrl+L` or `Alt+D` |
| Bookmark this page | `Ctrl+D` |
| Bookmarks / history / downloads | `Ctrl+Shift+O` / `Ctrl+H` / `Ctrl+J` |
| Find in page | `Ctrl+F` |
| Reader view | `Alt+R` |
| View source | `Ctrl+U` |
| Search open tabs | `Ctrl+Shift+A` |
| Zoom in / out / reset | `Ctrl++` / `Ctrl+-` / `Ctrl+0` |
| Full screen | `F11` |
| Developer tools | `F12` |
| Panic key (soft) | `Ctrl+Shift+X` |
| Panic button (wipe and close) | any key you choose in Settings |

## Architecture

| Component | Description |
| --- | --- |
| `nexora-core` | A `std`-only Rust crate: JSON parser, persistence, SHA-256, base64, CRX3 reader, blocking rules, translations and the built-in pages. Unit-tested. |
| App | A frameless `tao` window with one `wry` WebView2 view for the toolbar and one per tab. |

## Build from source

```powershell
cargo build --release
```

The program is created as `target\release\nexora.exe`. A Windows target and the WebView2 Runtime are required.

## Limitations

- **No browser is 100% secure.** Nexora lowers the risk, but it cannot stop phishing, malicious files you open yourself, or flaws in WebView2. Keep Windows and the WebView2 Runtime up to date.
- With HTTPS-only on, sites that work only over `http://` do not load unless you add them to the exception list.
- Ads served from a site's own domain, some video ads and anti-adblock pages can still get through.
- Extension support is experimental; not every Chrome extension works with WebView2.
- Right-to-left languages are not available yet.











<img width="1919" height="1029" alt="Screenshot 2026-12-09 132002" src="https://github.com/user-attachments/assets/7aea80c3-3553-434a-a1c0-20f30fa615c4" />

