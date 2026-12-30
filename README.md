<img src="assets/mascot.png" width="96" alt="ClipBoi mascot, a chihuahua with a leopard bowtie">

# ClipBoi

A free clipboard manager for Windows. Everything you copy is kept on your own machine, where you can search it and encrypt it, and `Ctrl+Shift+V` brings any of it back into whatever app you're working in.

This repo is the public home for ClipBoi's installers and auto-update manifests. The app itself is closed source, so this is where the builds land.

## Install

1. Download the setup `.exe` from the [latest release](https://github.com/EzzaWan/clipboi-releases/releases/latest) and run it.
2. Windows SmartScreen will warn you, because the installer isn't code-signed (certificates cost real money and ClipBoi earns none). Click **More info**, then **Run anyway**.
3. That's the last installer you'll touch. The app checks this repo and updates itself.

Runs on Windows 10 and 11. Built with Tauri 2, so it's small and idles quietly in the tray.

> Updating from v1.1.0 or older? Those versions look for updates somewhere else and won't find them. Install the latest one manually, once, and updates resume from there.

## What it does

The core loop: copy things all day like you already do, then press `Ctrl+Shift+V` anywhere. A small palette floats up with search focused, you type a few letters, hit Enter, and the clip pastes straight into the app you came from.

| | |
|---|---|
| **history** | what you copy is kept: text, links, code, colors, and images once you turn them on in settings. each one typed and deduplicated. |
| **semantic search** | search by meaning, so "when do i travel" finds the clip about the train. the model (all-MiniLM-L6-v2, about 25 MB) downloads once from Hugging Face, then runs on your own machine. opt-in. |
| **searchable screenshots** | turn on image capture and OCR in settings, and a receipt is findable by the number printed on it. Windows does the reading, on your own machine. both are off by default. |
| **encryption at rest** | AES-256 for your clips, their notes, your snippets and the text out of screenshots. the key is parked in Windows Credential Manager. dates and the names of things stay readable. opt-in. |
| **secret guard** | API keys, tokens and private key blocks are recognized and never recorded in the first place. on by default. |
| **AI actions** | paste your own Anthropic or OpenAI key and clips grow summarize / translate / fix-grammar actions. your key, your bill. off by default. |
| **snippets** | saved boilerplate with text expansion and variables (`{date}`, `{uuid}`, `{cursor}`...). |
| **paste stack** | queue clips, then press `Ctrl+Shift+Enter` in ClipBoi to paste the next one into the app you came from. you move to the next field yourself. |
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
| semantic search | nothing. turning it on downloads the model from Hugging Face once, then it runs on your own machine. |
| screenshot OCR | nothing. local, in the background. |
| telemetry | there isn't any. |
| update check | asks this repo for the latest version number. |
| AI actions | just the clip you picked, sent to the provider you configured. off until you add a key. |

You don't make an account and the app collects nothing about you. LAN sync between your own machines is on the roadmap, with local staying the default.

## License

ClipBoi is proprietary freeware: free for personal and commercial use, source closed. The short EULA ships with the installer.

## Support

Built by one person ([lilran](https://github.com/EzzaWan)). If ClipBoi earns a spot in your tray, you can buy the dog a treat on [Ko-fi](https://ko-fi.com/ezzawan) or [Buy Me a Coffee](https://buymeacoffee.com/ezzawan).

Bug reports and feature requests are welcome in this repo's [issues](https://github.com/EzzaWan/clipboi-releases/issues).
