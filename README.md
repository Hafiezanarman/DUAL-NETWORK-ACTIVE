# DUAL NETWORK ACTIVE

**Module Name:** DUAL NETWORK ACTIVE  
**Module ID:** `cj7_dual_network_active`  
**Version:** `v1.0.4`  
**Author:** CJ7xGAMING  
**License:** MIT  
**Platform:** Android 12–17 (ARM64)  
**Root Support:** Magisk / KernelSU / APatch  

A premium, safety-first Android root module for **dual-network monitoring and stability**. It keeps Wi-Fi and Mobile Data in an active/enabled state *where supported*, monitors both interfaces, and provides real-time diagnostics through a cyberpunk WebUI and CLI.

---

## Important (Honest Behavior)

- **Simultaneous activation is NOT the same as bandwidth bonding.**
- This module **does not claim** Android will automatically combine Wi-Fi + Mobile Data bandwidth.
- Android’s `ConnectivityService`/vendor stack decides the default route and which network carries traffic.
- The module focuses on **monitoring, coexistence visibility, stability diagnostics, and safe optional tweaks**.

---

## Features

### A. Dual Network Controller
- Monitors Wi-Fi state (enabled/disabled).
- Monitors Mobile Data state (enabled/disabled).
- **Keep Networks Active mode (best-effort):** tries to enable Wi-Fi and Mobile Data radios when they are off (no route/firewall/SELinux changes).
- Detects Wi-Fi and cellular network interfaces.
- Detects active/default network and interface.
- Logs network state changes (no excessive polling).
- Does not force routing/bonding; Android still decides the default route.

### B. Network Stability Engine (Conservative)
- Preserves DNS functionality (read-only checks).
- Monitors latency and packet loss (best-effort via `ping`).
- Optional **safe TCP keepalive tuning** (OFF by default, reversible backup/restore).
- No route overwrites, no firewall manipulation, no SELinux changes.

### C. Smart Connectivity
- Respects Android ConnectivityService.
- Respects network validation / captive portal behavior.
- VPN-aware (detects VPN and does not interfere).
- Supports IPv4/IPv6-aware interface detection.
- Read-only diagnostics wherever possible.

### D. Gaming Network Optimization
- Gaming Network Mode toggle (profile flag for monitoring/diagnostics focus).
- Low-latency visibility (latency + packet loss monitor).
- Stable DNS status display.
- No aggressive/unsupported “speed boost” hacks.

### E. Network Monitor
Displays real device/network information:
- Wi-Fi connection status, SSID (when available), signal (dBm), interface
- Mobile data status, carrier, signal (best-effort), interface
- Active default network and default interface
- Download/upload speed on default interface
- Latency and packet loss (best-effort)
- Network validation and VPN state

---

## WebUI Dashboard

Premium AMOLED dashboard (Crimson Red / Titanium Gray / CJ7xGAMING branding):

- Selectable themes: **Crimson** (default), **Dark Purple**, and **Liquid Glass** (glassmorphism)
- Theme choice is saved locally and restored on the next visit
- Dual Network Status
- Wi-Fi Status
- Mobile Data Status
- Default Network
- Download Speed
- Upload Speed
- Latency Monitor
- Network Stability
- Gaming Network Mode
- Module Information

### Fix WebUI (v1.0.4)
- Fitur/config/toggle tidak lagi kosong (`-`) saat `state.json` belum siap atau `fetch()` diblokir WebView.
- Dashboard render langsung dari fallback bawaan + `state.js` snapshot.
- Config nyata dibaca dari `config/settings.conf` via bridge KernelSU/APatch (`webui.sh get-config`).
- State ditulis atomik dan dimirror ke `webroot/state.json` + `webroot/state.js`.

### Controls
- Enable/Disable Dual Network Monitoring
- Enable/Disable Keep Wi-Fi + Mobile Data Active (best-effort radio enable)
- Enable/Disable Network Stability Mode
- Enable/Disable Gaming Network Mode
- Enable/Disable Network Diagnostics
- Enable/Disable Safe TCP Tweaks (optional, reversible)
- Enable/Disable Logging
- Set Monitor Interval (5/10/15/30/60 detik, cycle)
- Restore Default Settings

> The WebUI reads real data from `webroot/state.json` written by the module service, with a built-in `state.js` snapshot fallback so feature cards and toggles stay readable even when `fetch()` is blocked or the service has not written state yet.  
> Toggle controls use the KernelSU/APatch WebUI exec bridge when available; config values are read directly from `config/settings.conf` so toggles reflect the real settings. Otherwise use the CLI or edit `config/settings.conf`.

---

## CLI Commands

The module installs a CLI wrapper: `dualnet`

```sh
dualnet status     # Show dual network status
dualnet wifi       # Show Wi-Fi details
dualnet mobile     # Show mobile data details
dualnet monitor    # Live monitor (Ctrl+C to stop)
dualnet diagnose   # Full diagnostics
dualnet keep       # Best-effort enable Wi-Fi + Mobile Data radios
dualnet reset      # Restore defaults and revert safe tweaks
dualnet start      # Start background monitor
dualnet stop       # Stop background monitor
dualnet restart    # Restart background monitor
```

### Example Output

```text
[OK] Wi-Fi enabled
[OK] Mobile Data enabled
[OK] Network interfaces detected
[INFO] Default network: Wi-Fi (wlan0)
[INFO] Cellular network: Available
[WARN] Feature unsupported (if applicable)
```

---

## Installation

1. Download the `DUAL-NETWORK-ACTIVE-v1.0.4.zip`.
2. Flash in **Magisk / KernelSU / APatch**.
3. Reboot.
4. Open the module WebUI (if supported) or run:

```sh
su -c dualnet status
```

---

## Configuration

Config file: `/data/adb/modules/cj7_dual_network_active/config/settings.conf`

```conf
DUAL_NETWORK_MONITOR=1
NETWORK_STABILITY_MODE=1
GAMING_NETWORK_MODE=0
NETWORK_DIAGNOSTICS=1
MONITOR_INTERVAL=10
LOGGING_ENABLED=1
MAX_LOG_SIZE_KB=256
SAFE_TCP_TWEAKS=0
```

Notes:
- `SAFE_TCP_TWEAKS` is **OFF by default**.
- When enabled, the module only applies conservative TCP keepalive sysctls if writable and keeps a backup for rollback.
- No routes, iptables/nftables, radios, DNS servers, or SELinux settings are forced.

---

## Safety & Compatibility

- Never disables Wi-Fi automatically.
- Never disables Mobile Data automatically.
- Never forces airplane mode.
- Never overwrites default routes blindly.
- Never breaks VPN connections.
- Never disables Android network validation.
- Never applies unsupported kernel parameters.
- Skips unsupported features automatically.
- Provides rollback for optional modifications (TCP keepalive backups).
- Preserves original system configuration.

---

## Module Structure

```text
DUAL-NETWORK-ACTIVE/
├── META-INF/
│   └── com/google/android/
│       ├── update-binary
│       └── updater-script
├── module.prop
├── customize.sh
├── service.sh
├── post-fs-data.sh
├── uninstall.sh
├── system.prop
├── action.sh
├── system/
│   └── bin/
│       └── dualnet
├── dualnet/
│   ├── config.sh
│   ├── controller.sh
│   ├── diagnostics.sh
│   ├── monitor.sh
│   ├── network.sh
│   └── webui.sh
├── webroot/
│   ├── index.html
│   ├── style.css
│   ├── script.js
│   ├── state.js
│   └── state.json
├── config/
│   └── settings.conf
├── logs/
└── README.md
```

---

## Logging

- Log file: `/data/adb/modules/cj7_dual_network_active/logs/dualnet.log`
- Runtime state (for WebUI): `/data/adb/modules/cj7_dual_network_active/run/state.json`
- Backups (for rollback): `/data/adb/modules/cj7_dual_network_active/backup/`

Logs are size-limited to avoid storage bloat.

---

## Troubleshooting

- **WebUI shows “Waiting for module service state”:** reboot after install, or run `su -c dualnet start`. The dashboard still shows default/fallback values and feature toggles instead of a blank page.
- **Feature toggles show “-”:** reopen the WebUI after the module is installed (the page reads `config/settings.conf` through the WebUI exec bridge). If the bridge is unavailable, edit `/data/adb/modules/cj7_dual_network_active/config/settings.conf` manually.
- **Cellular interface shows unknown:** some devices expose rmnet/ccmni only when mobile data is active; run `dualnet diagnose`.
- **Latency/packet loss unknown:** `ping` behavior varies by ROM/busybox; diagnostics remain read-only.
- **Another network module conflicts:** `dualnet diagnose` will warn about common conflicting module names.

---

## Uninstall

Remove the module from Magisk/KernelSU/APatch and reboot.  
`uninstall.sh` stops the monitor, restores any backed-up safe TCP tweaks, and cleans runtime state.

---

## Changelog

### v1.0.4
- Version bump to v1.0.4 (versionCode 104)
- Updated all metadata/WebUI/state/package naming to v1.0.4
- Includes WebUI feature-read fix (fallback `state.js` + direct config read) and `Logging` + `Monitor Interval` controls

### v1.0.3
- Added WebUI theme switcher with Dark Purple and Liquid Glass themes
- Fixed WebUI features not being read/rendered (fallback `state.js`, direct config read, atomic state mirror)
- Added `Logging` and `Monitor Interval` controls in WebUI

### v1.0.2
- Keep Networks Active mode: best-effort keeps Wi-Fi and Mobile Data radios enabled
- Added WebUI toggle and `dualnet keep` command
- Config key `KEEP_NETWORKS_ACTIVE` (default: 1)

### v1.0.1
- Added official YouTube icon/link in WebUI footer (@CJ7xGAM1NG)
- Version bump to v1.0.1

### v1.0.0
- Initial release
- Dual Wi-Fi/Mobile monitoring controller
- Real-time WebUI dashboard
- CLI diagnostics and monitor
- Safe optional TCP keepalive tweaks with rollback
- Magisk/KernelSU/APatch install support

---

## Credits

- **Author:** CJ7xGAMING
- **Project:** DUAL NETWORK ACTIVE
- **Version:** v1.0.4
- **YouTube:** https://www.youtube.com/@CJ7xGAM1NG

MIT License.
