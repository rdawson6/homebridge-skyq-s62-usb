# Changelog
## [1.2.1] - 2026-12-09
### Fixed
- Panel no longer shows stale text after Homebridge starts. If the first poll finished before the serial port had opened, that update was dropped and not resent until the channel or programme changed. Opening the port now always triggers a resend.
## [1.2.0] - 2026-12-09
### Added
- **Recordings now show on the S6.2 panel.** When a Sky Q box or Mini plays a recording, the plugin looks it up on the box (`/as/pvr/details/<id>`) and sends the recorded channel, the title (prefixed `Rec: `), the synopsis and the original broadcast time. Previously the panel kept showing the last live programme.
- If the recording can't be looked up, the panel shows a plain "Recording" screen instead of stale live data
### Fixed
- Recording playback is now detected from the `file://pvr/<id>` URI that Sky Q actually reports (the plugin only checked for `pvr://`, which Sky Q doesn't use)

## [1.1.0] - 2026-08-13

### Fixed
- **Serial port now reconnects automatically.** Previously, if the USB serial adapter dropped off the bus (cable unplugged, power glitch, hub hiccup) the plugin silently stopped writing to the S6.2 until Homebridge was restarted. It now detects the loss and retries every 10 seconds until the device returns.
- Plugin no longer fails permanently if the serial port is unavailable at startup — it retries instead
- Write errors now trigger reconnection rather than being logged and ignored

### Changed
- Each Sky Q box now owns and manages its own serial port independently, so one cable dropping out no longer affects the other
- After a reconnect, change-detection state is cleared so the current channel and programme are resent immediately — the S6.2 would otherwise keep displaying whatever was on screen when the cable dropped

## [1.0.1] - 2026-08-10

### Added
- README: "Stable device paths" section explaining udev rules for consistent USB serial assignment across reboots
- README: Troubleshooting section updated with "wrong device opened after reboot" guidance

## [1.0.0] - 2026-08-07

### Initial release
- Sky Q now-playing data forwarded to S6.2 via USB-to-RS232 serial cables
- Each Sky Q box gets its own serial port — no shared connections
- SOAP/UPnP for current channel SID (supports both main box and Mini)
- Full EPG data from awk.epgsky.com (programme title, synopsis, start time)
- Sky Gnome RS232 packet builder (byte-perfect, verified against spec)
- Only sends packets on change — quiet logs, no unnecessary serial writes
- Auto-discovery of SkyPlay control path on both GatewaySkyControl and MRSkyControl devices
- Channel map cached at startup (300+ channels)
- Configurable poll interval (default 15s)
- Built with Kiro AI
