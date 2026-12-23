# Homebrew Tap for IdleCrews

Official Homebrew tap for **[IdleCrews](https://github.com/gadzillachannel/IdleCrews)** — a zero-AI-token, ultra-lightweight 3D mini-crew desktop companion & floating overlay for AI coding agents and local GPU AI workflows.

- **Main Repository & Full Docs:** https://github.com/gadzillachannel/IdleCrews
- **Live Interactive Web Demo (No Download):** https://gadzillachannel.github.io/IdleCrews/
- **Releases & Checksums:** https://github.com/gadzillachannel/IdleCrews/releases/latest

## Install (macOS — Apple Silicon & Intel)

```bash
brew install gadzillachannel/tap/idlecrews
idlecrews
```

- Compiles the single-file native Swift floating overlay (`NSPanel` + transparent `WKWebView` + `NSStatusItem` Menu Bar) locally with **zero macOS TCC privacy permissions** (no Screen Recording, no Accessibility, zero Gatekeeper quarantine).
- For browser preview or transparent 60 FPS OBS Browser Source (`http://127.0.0.1:47821/?obs=1&fps=60`), run:
  ```bash
  idlecrews --preview
  ```

## Upgrade

```bash
brew update && brew upgrade idlecrews
```

## Uninstall

Clean up any optional IDE hooks first, then uninstall the formula:

```bash
idlecrews --uninstall-cleanup && brew uninstall idlecrews
```

To also remove local settings and logs:

```bash
rm -rf "$HOME/Library/Application Support/IdleCrews"
```

## License

Licensed under **GNU General Public License v3.0 (GPL-3.0-or-later)** — see [LICENSE](LICENSE).
