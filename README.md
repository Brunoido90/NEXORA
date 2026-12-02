# Nexora

**A fast, modern web browser for Windows with a futuristic neon design, written in Rust.**

Nexora combines a custom interface built in Rust with Microsoft Edge WebView2 for displaying websites.

## Highlights

- **Nexora Shield:** a built-in blocker for ads, trackers, pop-ups and video ads.
  Turn it on or off with one click, pause it on a single site, and see how much it blocked.
- **Smart favorites:** folders, site icons, quick editing, drag and drop, and a "bookmark all tabs" shortcut.
  Import from Brave, Chrome, Edge or an HTML file, and export at any time.
- **Tabs:** private tabs, tab groups, pinned tabs, drag to reorder, tab search and session restore.
- **Page tools:** find in page, reader view, print, and a panic key that closes private tabs and hides the window.
- **Extensions (experimental):** install from the Chrome Web Store or a ZIP file, with toolbar buttons you can show or hide.
- **Privacy:** clear browsing data at any time, Microsoft SmartScreen stays enabled.
- **Comfort:** starts maximized, zoom, full screen, downloads list and developer tools.

## Requirements

- Windows 10 or 11 (64-bit)
- Microsoft Edge WebView2 Runtime

## About Nexora Shield

Shield works in two layers. The in-page layer blocks requests, pop-ups and ad elements and switches on and off immediately.
The network layer blocks a list of advertising domains for the whole browser and takes effect after a restart.
Ads served from a site's own domain and sites that detect ad blockers can still get through.

## Status

Nexora is an early version. Please report bugs under *Issues*.
Extension support is experimental, there is no sync or automatic updating, and the program is not code-signed.

<img width="1919" height="1030" alt="Nexora" src="https://github.com/user-attachments/assets/bff019b0-778d-4345-988c-8283b49693ec" />
