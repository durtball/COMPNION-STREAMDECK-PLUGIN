# Stream Deck Touch Strip for Companion

Surface plugin targeting **Companion 5.1.3 on Apple Silicon Macs, including M3**. It does not rebuild or replace Companion.

## Download

Open **Actions → Build M3 Companion Plugin**, select a successful run, and download **Companion-5.1.3-M3-Installable-Plugin**. Extract the ZIP to get the importable `.tgz`. A running or failed build does not provide a release.

## Install

1. Import the generated `.tgz` through Companion’s Modules page.
2. Add/select **Stream Deck Touch Strip** in Surfaces. Disable the standard Elgato surface integration for this device so only one owns USB.
3. Quit Elgato’s Stream Deck application and reconnect the deck.
4. Open the full local editor address shown in the surface settings.
5. Select a background, video and swipe effect, then Save and apply.

The Mac package includes ARM64 FFmpeg and ffprobe helpers. No Homebrew or source build is required on the target Mac. The package is unsigned and not notarized. Physical USB testing is still required before production use.

## Features

Full-width PNG/JPEG/MP4 backgrounds, silent video looping, procedural swipe effects, native Companion page navigation, persistent per-device/per-page appearances, control graphics, previews and backups. This plugin cannot redesign Companion 5.1.3’s main button editor.

## Source and checks

The complete plugin source is in `touchstrip-plugin-source.zip`. The workflow extracts it, restores locked dependencies, compiles/packages only the plugin and runs media checks on a Mac runner. It contains no Companion core patches. Upstream integration source: https://github.com/bitfocus/companion-surface-elgato-stream-deck/tree/v1.4.8

Source license: MIT. The combined package with media helpers is declared GPL-3.0-only; third-party license/build information accompanies the helpers. This is an unofficial extension.
