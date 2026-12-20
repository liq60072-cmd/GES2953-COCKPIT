# Install and update on Windows

[简体中文](INSTALL.md) · [Overview](README.en.md)

[GitHub releases](https://github.com/liq60072-cmd/GES2953-COCKPIT/releases) · [CNB releases](https://cnb.cool/GESLEE9933/GES2953-COCKPIT/-/releases)

1. Use 64-bit Windows with Microsoft Edge WebView2 and .NET Framework 4.8. Select the latest Windows Stable release and download its Setup-x64.exe attachment.
2. To verify a manual download, compare the SHA-256 reported by PowerShell Get-FileHash with the release notes. Save your work, then run setup directly.
3. New installations use %LOCALAPPDATA%\GES2953 by default and create desktop and Start menu shortcuts. Upgrades retain the current folder, layouts, themes, shortcuts and personal backgrounds. If a file is busy, close the application and retry. The installer includes the launcher video and poster.
4. Start offline to arrange the dashboard. Under Options → Comms, select Local Only and enable Game Telemetry. Enable actions only for controls and debug info only for performance data. Enter your own passphrase and connect to 127.0.0.1:2942. See Connection guide in the launcher.
5. Open Updates & history from the launcher or dashboard. Choose daily, twice daily or manual checks. Stable is the default. Beta is opt-in. Each download source operates independently. The viewer verifies releases before opening setup.
6. The uninstaller keeps your profile by default. Clear the checkbox and confirm to erase this account's profile.

## Canvases

With Windows app 1.6.0 or later, open Canvases → Manage and select a screen. Add modules to a new canvas or drop one onto empty screen space to use it on its own. Drag layers across screens and resize from the lower right. Start output to show your layout. Stop output to restore each browser's local dashboard. Pair browsers before assigning mobile screens.

## Mobile Display

1. Connect PC app 1.5.0 or later to the game. Join the same trusted LAN. Open Mobile Display on the PC and enable Allow LAN access.
2. **Browser**. Select Browser, select the accessible PC address and generate a code. Scan with the system camera or open the full HTTPS address and enter the eight-digit code. Verify the local certificate fingerprint against the PC. Disconnect if it differs. Use Wi-Fi for data and optional USB power on iPhone and iPad. Safari offers Add to Home Screen in the Share menu. Installation and wake lock depend on browser support and certificate trust. The web app refreshes on reconnect after a PC update.
3. **Android USB**. Enable tethering on the phone and choose the corresponding address on the PC before pairing the browser. Tethering can use mobile data. For an existing app, select Legacy APK.
4. Pair up to eight devices. Use one private, single-use code per device within two minutes. Displays never need the game passphrase. Each starts read-only with its own layout. Add Current Location and configure arrival titles and voice in display settings.
5. **Optional Ship Controls**. Enable Game Telemetry Actions under Options → Comms in the game. Under Mobile Display → Paired devices on the PC, authorize your device, then add Ship Controls on that display. Available actions depend on the game and seat. Revoke at any time from the PC. The HTTPS fallback is read-only.
6. **Android app updates**. On 1.1.0 or earlier, install 1.1.1 or later over the existing app once. In Companion → Updates & history, select daily (default), twice daily or manual checks. While the app is open, updates can download automatically over unmetered connections. Tap Install after verification and approve the Android system prompts.

An independent, unofficial fan project by GES2953. Not affiliated with or endorsed by Cloud Imperium Games or Roberts Space Industries. Free non-commercial use only. The installer includes licensing and third-party notices.
