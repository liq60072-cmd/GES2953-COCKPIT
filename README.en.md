# GES2953 COCKPIT

[简体中文](README.md) · [Installation and updates](INSTALL.en.md)

A Windows x64 Star Citizen dashboard. Start telemetry, canvases and arrival titles independently. Drag canvases and standalone panels between monitors and paired browser displays. Use Android, iPhone, iPad or a modern browser as a Mobile Display. Paired devices start in read-only mode. Grant Ship Controls to individual devices on your PC.

## Downloads

[GitHub releases](https://github.com/liq60072-cmd/GES2953-COCKPIT/releases) · [CNB releases](https://cnb.cool/GESLEE9933/GES2953-COCKPIT/-/releases)

Download only the **Stable** Windows installer (Setup-x64.exe). On a phone or tablet, scan the QR code with the system camera and open the display in a browser. No mobile app is required. Check for Windows updates in the launcher or dashboard.

This repository distributes application binaries and signed update feeds. Keep passphrases, logs and private settings off public pages.

An independent, unofficial fan project by GES2953. Not affiliated with or endorsed by Cloud Imperium Games or Roberts Space Industries. Free non-commercial use only. The installer includes licensing and third-party notices. The viewer displays local game telemetry and can share it with paired screens. Settings remain on this PC until removed, optionally at uninstall. Live data requires the local game service. Simulation is for preview only.

## Privacy and statistics

Both options are off by default. Turn either on or off in Global settings → Privacy. The launcher sends only the data you select to third-party PostHog Cloud servers in the US (us.i.posthog.com) for the GES2953 team.

- Usage statistics help us improve features. They include runtime, feature and component usage, display type and update results.
- Error and crash reports help us investigate faults. They include the module, event type, error code and count.

Each option uses its own random ID and includes the app version, environment and reporting time. Each session, the launcher first tries to send 15 minutes after an option becomes active, then every 24 hours. It also tries on exit or shutdown without waiting for the network. Pending totals stay in memory and failed batches are discarded. You can preview or clear both queues. Enabled options resume counting after clearing. The last attempt time and result are stored locally until that option is turned off. PostHog sees the connection IP. The project is set to discard it before storing events. Switching an option off immediately stops reporting and clears its queue and ID. Data already delivered cannot be recalled. Open “How data is sent” on the same page for details and examples.

For support or privacy inquiries, request contact at https://github.com/liq60072-cmd/GES2953-COCKPIT/issues. Do not post personal data, device IDs, pairing codes, passphrases or logs.
