<img src="assets/mascot.png" width="96" alt="ClipBoi mascot, a chihuahua with a leopard bowtie">

# ClipBoi

A free clipboard manager for Windows. Everything you copy is kept on your own machine, searchable and encrypted, and `Ctrl+Shift+V` brings any of it back into whatever app you're working in.

This repo is the public home for ClipBoi's installers and auto-update manifests. The source went closed in v1.1.1; this is where the builds land.

## Install

1. Download the `.msi` from the [latest release](https://github.com/EzzaWan/clipboi-releases/releases/latest) and run it.
2. Windows SmartScreen will warn you, because the installer isn't code-signed (certificates cost real money and ClipBoi earns none). Click **More info**, then **Run anyway**.
3. That's the last installer you'll touch. The app checks this repo and updates itself.

Runs on Windows 10 and 11. Built with Tauri 2, so it's small and idles quietly in the tray.

> Updating from v1.1.0 or older? Auto-update for those versions broke when the source repo went private. Install the latest version manually once and updates resume from there.

## What it does

The core loop: copy things all day like you already do, then press `Ctrl+Shift+V` anywhere. A small palette floats up with search focused, you type a few letters, hit Enter, and the clip pastes straight into the app you came from.

| | |
|---|---|
| **history** | every copy is kept: text, links, code, colors, images. each one typed and deduplicated. |
| **semantic search** | a local embedding model (all-MiniLM-L6-v2, ~25 MB, fully offline) lets "sweet food" find the cake recipe. opt-in. |
| **searchable screenshots** | OCR runs on copied images in the background, so a receipt is findable by the number printed on it. |
| **encryption at rest** | AES-256, key parked in Windows Credential Manager. the database file alone is noise. opt-in. |
| **secret guard** | API keys, tokens and private key blocks are recognized and never recorded in the first place. on by default. |
| **AI actions** | paste your own Anthropic or OpenAI key and clips grow summarize / translate / fix-grammar actions. your key, your bill. off by default. |
| **snippets** | saved boilerplate with text expansion and variables (`{date}`, `{uuid}`, `{cursor}`...). |
| **paste stack** | queue clips, then fire them into a form field by field with `Ctrl+Shift+Enter`. |
| **drag shelf** | an always-on-top strip you drag chips off, into any app. |
| **sessions** | history grouped into work bursts, so tuesday's rabbit hole stays findable. |
| **profiles & tags** | separate spaces, auto-tagging rules, and per-app routing of copies. |
| **copy as** | JSON pretty, base64, URL encode, case transforms and friends, applied on the way out. |
| **command palette** | `Ctrl+K` finds every action; pin your favorites to the navbar. |
| **skins** | four of them: Cabin (cozy pixel), Paper (manila and ink), Instrument (hardware grey), Classic (graphite). |
| **languages** | english and polish. |

## Privacy

Your clipboard is the most sensitive stream on your computer, and ClipBoi treats it that way. Network traffic, by feature:

| feature | what leaves your machine |
|---|---|
| clips & history | nothing. stays on disk, encrypted if you enable it. |
| semantic search | nothing. the model runs offline. |
| screenshot OCR | nothing. local, in the background. |
| telemetry | there isn't any. |
| update check | asks this repo for the latest version number. |
| AI actions | just the clip you picked, sent to the provider you configured. off until you add a key. |

You don't make an account and the app collects nothing about you. LAN sync between your own machines is on the roadmap, with local staying the default.

## License

ClipBoi is proprietary freeware: free for personal and commercial use, source closed. The short EULA ships with the installer. Versions before v1.1.1 were released under MIT and remain MIT as published.

## Support

Built by one person ([lilran](https://github.com/EzzaWan)). If ClipBoi earns a spot in your tray, you can buy the dog a treat on [Ko-fi](https://ko-fi.com/ezzawan) or [Buy Me a Coffee](https://buymeacoffee.com/ezzawan).

Bug reports and feature requests are welcome in this repo's [issues](https://github.com/EzzaWan/clipboi-releases/issues).
