# GES2953 COCKPIT

[简体中文](README.md) · [Installation and updates](INSTALL.en.md)

A Windows x64 cockpit dashboard for Star Citizen. Move instruments to a second monitor, phone or tablet, or try out layouts offline.

**Stable 6.0.0** · [Download installer](https://github.com/liq60072-cmd/GES2953-COCKPIT/releases/download/windows-stable-v6.0.0/GES2953-COCKPIT-6.0.0-Setup-x64.exe) · [CNB mirror](https://cnb.cool/GESLEE9933/GES2953-COCKPIT/-/releases) · [Release notes and checksum](https://github.com/liq60072-cmd/GES2953-COCKPIT/releases/tag/windows-stable-v6.0.0)

Already installed? Save your edits, check for updates in the launcher or dashboard, then choose the option to update and restart.

## What's new in 6.0.0

- Plan freight, purchases, mining and refining in Operations. Check quantities in the quick window and post confirmed purchases to the voyage ledger. View local statistics and create share cards in the captain’s log.
- Compare similar contracts by location and pickup channel. Browse recipes, possible rewards and historical shop prices offline, with manual database updates.
- Compare the planned route with live travel on the 3D star map. Arrival fuel estimates are shown when readings are sufficient and cleared when stale.
- Updated launcher, canvas and mobile controls distinguish current access from saved settings. Local briefings are available on demand.
- Fixed growing widgets on fractional-scale mobile displays, a missing star map icon in landscape and stale readings after seat changes.

**Stable release history** · [6.0.0](https://github.com/liq60072-cmd/GES2953-COCKPIT/releases/tag/windows-stable-v6.0.0) · [5.0.8](https://github.com/liq60072-cmd/GES2953-COCKPIT/releases/tag/windows-stable-v5.0.8) · [5.0.7](https://github.com/liq60072-cmd/GES2953-COCKPIT/releases/tag/windows-stable-v5.0.7) · [5.0.6](https://github.com/liq60072-cmd/GES2953-COCKPIT/releases/tag/windows-stable-v5.0.6) · [5.0.5](https://github.com/liq60072-cmd/GES2953-COCKPIT/releases/tag/windows-stable-v5.0.5) · [5.0.4](https://github.com/liq60072-cmd/GES2953-COCKPIT/releases/tag/windows-stable-v5.0.4) · [5.0.1](https://github.com/liq60072-cmd/GES2953-COCKPIT/releases/tag/windows-stable-v5.0.1) · [5.0.0](https://github.com/liq60072-cmd/GES2953-COCKPIT/releases/tag/windows-stable-v5.0.0) · [3.1.1](https://github.com/liq60072-cmd/GES2953-COCKPIT/releases/tag/windows-stable-v3.1.1) · [3.1.0](https://github.com/liq60072-cmd/GES2953-COCKPIT/releases/tag/windows-stable-v3.1.0) · [3.0.0](https://github.com/liq60072-cmd/GES2953-COCKPIT/releases/tag/windows-stable-v3.0.0) · [2.2.0](https://github.com/liq60072-cmd/GES2953-COCKPIT/releases/tag/windows-stable-v2.2.0) · [2.0.2](https://github.com/liq60072-cmd/GES2953-COCKPIT/releases/tag/windows-stable-v2.0.2) · [2.0.1](https://github.com/liq60072-cmd/GES2953-COCKPIT/releases/tag/windows-stable-v2.0.1) · [2.0.0](https://github.com/liq60072-cmd/GES2953-COCKPIT/releases/tag/windows-stable-v2.0.0) · [1.8.0](https://github.com/liq60072-cmd/GES2953-COCKPIT/releases/tag/windows-stable-v1.8.0) · [1.7.1](https://github.com/liq60072-cmd/GES2953-COCKPIT/releases/tag/windows-stable-v1.7.1) · [1.6.0](https://github.com/liq60072-cmd/GES2953-COCKPIT/releases/tag/windows-stable-v1.6.0) · [1.4.2](https://github.com/liq60072-cmd/GES2953-COCKPIT/releases/tag/windows-stable-v1.4.2) · [1.4.1](https://github.com/liq60072-cmd/GES2953-COCKPIT/releases/tag/windows-stable-v1.4.1) · [1.4.0](https://github.com/liq60072-cmd/GES2953-COCKPIT/releases/tag/windows-stable-v1.4.0) · [1.3.0](https://github.com/liq60072-cmd/GES2953-COCKPIT/releases/tag/windows-stable-v1.3.0)

## Get started

- **Multiple displays** — Drag instruments to a screen. Press F1 in the canvas editor for the illustrated guide.
- **Offline preview** — Try normal flight, combat damage, quantum travel and emergency alerts without starting the game. Preview sends no commands.
- **Mobile display** — Scan the QR code with a phone or tablet and open the browser. No app is required. Approve read-only access or full ship controls on the PC. You can change or revoke access later.
- **Audio and devices** — Choose Aixi’s Cartoon or Classic voice or your own recordings. Plugins are available for MiraBox and Elgato Stream Deck.

This repository distributes application binaries and signed update feeds. Keep passphrases, logs and private settings off public pages.

An independent, unofficial fan project by GES2953. Not affiliated with or endorsed by Cloud Imperium Games or Roberts Space Industries. Free non-commercial use only. The installer includes licensing and third-party notices. The viewer displays local game telemetry and can share it with paired screens. Settings remain on this PC until removed, optionally at uninstall. Live data requires the local game service. Simulation is for preview only.

## Privacy and statistics

Both options are off by default. Turn either on or off in Global settings → Privacy. The launcher sends only the data you select to third-party PostHog Cloud servers in the US (us.i.posthog.com) for the GES2953 team.

- Usage statistics help us improve features. They include runtime, feature and component usage, display type and update results.
- Error and crash reports help us investigate faults. They include the module, event type, error code and count.

Each option uses its own random ID and includes the app version, environment and reporting time. Each session, the launcher first tries to send 15 minutes after an option becomes active, then every 24 hours. It also tries on exit or shutdown without waiting for the network. Pending totals stay in memory and failed batches are discarded. You can preview or clear both queues. Enabled options resume counting after clearing. The last attempt time and result are stored locally until that option is turned off. PostHog sees the connection IP. The project is set to discard it before storing events. Switching an option off immediately stops reporting and clears its queue and ID. Data already delivered cannot be recalled. Open “How data is sent” on the same page for details and examples.

For support or privacy inquiries, request contact at https://github.com/liq60072-cmd/GES2953-COCKPIT/issues. Do not post personal data, device IDs, pairing codes, passphrases or logs.
