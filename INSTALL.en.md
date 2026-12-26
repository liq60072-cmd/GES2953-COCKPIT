# Install and update on Windows

[简体中文](INSTALL.md) · [Overview](README.en.md)

[GitHub releases](https://github.com/liq60072-cmd/GES2953-COCKPIT/releases) · [CNB releases](https://cnb.cool/GESLEE9933/GES2953-COCKPIT/-/releases)

1. Use 64-bit Windows with Microsoft Edge WebView2 and .NET Framework 4.8. Select the latest Windows Stable release and download its Setup-x64.exe attachment.
2. To verify a manual download, compare the SHA-256 reported by PowerShell Get-FileHash with the release notes. Save your work, then run setup directly.
3. New installations default to %LOCALAPPDATA%\GES2953. Choose **Change location** on the welcome page to select another folder. Manual upgrades and repairs use the current folder by default. To move the app, choose a separate empty folder. Setup keeps layouts, themes, shortcuts and background preferences. Personal files stay in the old folder. Setup creates desktop and Start menu shortcuts by default. If a file is busy, close the application and retry. Offline income audio is included. The launcher uses the bundled video by default and shows a static background if the video is absent. Choose Settings → Appearance & startup → Custom background to select personal media or restore the built-in background.
4. Start offline to arrange the dashboard. Under Options → Comms, set Local Services Access to Local Only and enable Game Telemetry. Enable Game Telemetry Actions for controls or Game Telemetry Debug Info for performance stats. Enter your own passphrase and connect to 127.0.0.1:2942. Windows protects the saved passphrase for your account. Start with User guide → First steps. See Game link for connection details.
5. Cockpit checks once at startup. Choose Review update or Not now if prompted. Open Online updates for release notes or select Check now. Stable is the default. After you select Auto update and confirm the restart, Cockpit uses CNB with GitHub fallback, verifies the download, checks the installation, then updates in place and restarts. Connections, canvases and component settings are preserved. Windows may request permission in protected folders. Older clients may still show the setup wizard once.
6. The uninstaller keeps your profile by default. Clear the checkbox and confirm to erase this account's profile.

## Canvases

With Windows app 1.6.0 or later, open Canvases → Manage and select a screen. Add modules to a new canvas or drop one onto empty screen space to use it on its own. Drag layers across screens and resize using the handles. From 1.7, closing the separate editor leaves output running. Start output to show your layout. Stop output to restore each browser's local dashboard. Pair browsers before assigning mobile screens.

On Windows 2.0.0 or later, find Firepower in Add Module. Select a weapon group or gun and use Target to pick a ship manually. The 30-second estimate starts fully loaded. Deflection estimates assume intact factory armor and no shields. Hits and actual damage are unknown.

## Mobile Display

1. Connect PC app 1.5.0 or later to the game. Join the same trusted LAN. Open Mobile Display on the PC and enable Allow LAN access.
2. **Browser**. Version 1.7 shows a QR code automatically. Select the adapter on the same network as your phone. Refresh expired codes. Earlier versions require manual code generation. Scan with the system camera or open the full HTTPS address and enter the eight-digit code. Verify the local certificate fingerprint against the PC. Disconnect if it differs. Use Wi-Fi for data and optional USB power on iPhone and iPad. Safari offers Add to Home Screen in the Share menu. Installation and wake lock depend on browser support and certificate trust. The web app refreshes on reconnect after a PC update.
3. **Android USB**. Enable tethering on the phone and choose the corresponding address on the PC before pairing the browser. Tethering can use mobile data.
4. Pair up to eight devices. Use one private, single-use code per device within two minutes. Displays never need the game passphrase. Each starts read-only with its own layout. Add Current Location and configure silent arrival titles and income notifications in display settings.
5. **Optional Ship Controls**. Enable Game Telemetry Actions under Options → Comms. On the PC, enable Ship Controls under Mobile Display → Paired devices and add the component on your display. Existing grants retain basic access. To include all desktop commands, including dangerous ones, enable Full actions separately for a trusted, connected browser. Swipe, filter by category or search in All actions. Availability depends on the game and seat. Revoke at any time from the PC. The HTTPS fallback is read-only.
6. **Virtual console**. Open it in browser display settings. Approve custom shortcuts separately on the PC for each connection. They work only while the game is in the foreground. Saving a draft grants no access.
7. **Peripheral plugins**. If using MiraBox or Stream Deck software, reimport the matching plugin from the peripherals folder in the installation directory. Direct MiraBox USB needs no plugin.
8. **Moving from the legacy Android app**. The app is no longer supported. Pair the browser as a new, read-only device. It uses a separate device slot. Assign canvases and enable Ship Controls separately on the PC if needed. Revoke the old device after testing.

An independent, unofficial fan project by GES2953. Not affiliated with or endorsed by Cloud Imperium Games or Roberts Space Industries. Free non-commercial use only. The installer includes licensing and third-party notices. The viewer displays local game telemetry and can share it with paired screens. Settings remain on this PC until removed, optionally at uninstall. Live data requires the local game service. Simulation is for preview only.

## Privacy and statistics

Both options are off by default. Turn either on or off in Global settings → Privacy. The launcher sends only the data you select to third-party PostHog Cloud servers in the US (us.i.posthog.com) for the GES2953 team.

- Usage statistics help us improve features. They include runtime, feature and component usage, display type and update results.
- Error and crash reports help us investigate faults. They include the module, event type, error code and count.

Each option uses its own random ID and includes the app version, environment and reporting time. Each session, the launcher first tries to send 15 minutes after an option becomes active, then every 24 hours. It also tries on exit or shutdown without waiting for the network. Pending totals stay in memory and failed batches are discarded. You can preview or clear both queues. Enabled options resume counting after clearing. The last attempt time and result are stored locally until that option is turned off. PostHog sees the connection IP. The project is set to discard it before storing events. Switching an option off immediately stops reporting and clears its queue and ID. Data already delivered cannot be recalled. Open “How data is sent” on the same page for details and examples.

For support or privacy inquiries, request contact at https://github.com/liq60072-cmd/GES2953-COCKPIT/issues. Do not post personal data, device IDs, pairing codes, passphrases or logs.
