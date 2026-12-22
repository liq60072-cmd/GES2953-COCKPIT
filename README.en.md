# GES2953 COCKPIT

[简体中文](README.md) · [Installation and updates](INSTALL.en.md)

A Windows x64 cockpit dashboard for Star Citizen. Move instruments to a second monitor, phone or tablet, or try out layouts offline.

**Stable 5.0.0** · [Download installer](https://github.com/liq60072-cmd/GES2953-COCKPIT/releases/download/windows-stable-v5.0.0/GES2953-COCKPIT-5.0.0-Setup-x64.exe) · [CNB mirror](https://cnb.cool/GESLEE9933/GES2953-COCKPIT/-/releases) · [Release notes and checksum](https://github.com/liq60072-cmd/GES2953-COCKPIT/releases/tag/windows-stable-v5.0.0)

Already installed? Save your edits, check for updates in the launcher or dashboard, then choose the option to update and restart.

## What's new in 5.0.0

- On the home screen, select Live telemetry, Canvases and Cockpit alerts, then choose Start selected. You can also start or stop each row separately. Auto restore remembers the last combination you used while connected. Try Offline preview to check your layout without the game.
- Add Aixi to a canvas. She lip-syncs during announcements and reacts to keyboard and mouse input and G-load. Float her on the desktop, adjust size and opacity, and enable click-through to keep working underneath.
- Open Ship companion on the home screen and choose Cartoon or Classic for flight, jump, combat and vital signs callouts. Cartoon also introduces major destinations and may comment after an in-game income alert.
- Add a charm to a canvas. Choose a design or import an image, then adjust string length and damping. Start a simulation to see how the charm swings with ship motion. Widgets already displayed on your desktop follow the preview too.
- Drag a box over widgets, Ctrl-click to add or remove individual items, or Shift-click to select a range. Move, align, distribute or group the selection. Preview layouts and save templates in Quick layouts. Press F1 for the illustrated guide.
- Set on-screen alerts independently of audio. In Voice center, turn categories on or off, adjust volume, choose devices and test playback. Use the Income alerts row to adjust the coin sound and spoken amount for in-game earnings.
- Connect both devices to the same local network. In Mobile display, enable Allow LAN access and choose Audio only. Scan the code, tap Receive PC audio and keep the page in front. On the PC, select your phone in Voice center → Manage output and test playback. The waveform is optional. Audio only shares no canvas or ship controls.
- QR and pairing codes refresh when they expire. In Mobile display, select the network your phone uses, check local HTTPS and the firewall, or export a redacted report. Set shortcuts in Key panel → Edit layout. Keys are assigned automatically. Saving a layout grants no access. Approve shortcuts on the PC again after reconnecting.
- In Star Citizen Options, open the far-right Comms tab and scroll to the bottom. For gauges on the same PC, set Local Services Access to Local Only and Game Telemetry to Yes. Copy your passphrase into Game connection in Cockpit. Ship controls can stay off.
- Gauges reuse unchanged graphics to reduce repeated drawing on the desktop and mobile displays. Telemetry interruptions cause fewer retries, peripheral scans no longer overlap, and hidden or closed media does less background work.
- Fixed missed location introductions, lost voice choices after resets, truncated pairing codes, reconnect loops, shortcuts opening after dragging and multi-selection drags moving only one widget. Failed startup preference saves now show a warning. Update errors stay visible and retries verify the signature again.
- Before updating, save your edits and exit Cockpit from the tray. Upgrading to 5.0 enables supported callouts once. Later changes are saved. Adjust scenes and frequency in Cockpit alerts → Advanced customization. Tap Receive PC audio again after bringing the page back to the foreground or reconnecting.

**Stable release history** · [5.0.0](https://github.com/liq60072-cmd/GES2953-COCKPIT/releases/tag/windows-stable-v5.0.0) · [3.1.1](https://github.com/liq60072-cmd/GES2953-COCKPIT/releases/tag/windows-stable-v3.1.1) · [3.1.0](https://github.com/liq60072-cmd/GES2953-COCKPIT/releases/tag/windows-stable-v3.1.0) · [3.0.0](https://github.com/liq60072-cmd/GES2953-COCKPIT/releases/tag/windows-stable-v3.0.0) · [2.2.0](https://github.com/liq60072-cmd/GES2953-COCKPIT/releases/tag/windows-stable-v2.2.0) · [2.0.2](https://github.com/liq60072-cmd/GES2953-COCKPIT/releases/tag/windows-stable-v2.0.2) · [2.0.1](https://github.com/liq60072-cmd/GES2953-COCKPIT/releases/tag/windows-stable-v2.0.1) · [2.0.0](https://github.com/liq60072-cmd/GES2953-COCKPIT/releases/tag/windows-stable-v2.0.0) · [1.8.0](https://github.com/liq60072-cmd/GES2953-COCKPIT/releases/tag/windows-stable-v1.8.0) · [1.7.1](https://github.com/liq60072-cmd/GES2953-COCKPIT/releases/tag/windows-stable-v1.7.1) · [1.6.0](https://github.com/liq60072-cmd/GES2953-COCKPIT/releases/tag/windows-stable-v1.6.0) · [1.4.2](https://github.com/liq60072-cmd/GES2953-COCKPIT/releases/tag/windows-stable-v1.4.2) · [1.4.1](https://github.com/liq60072-cmd/GES2953-COCKPIT/releases/tag/windows-stable-v1.4.1) · [1.4.0](https://github.com/liq60072-cmd/GES2953-COCKPIT/releases/tag/windows-stable-v1.4.0) · [1.3.0](https://github.com/liq60072-cmd/GES2953-COCKPIT/releases/tag/windows-stable-v1.3.0)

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
