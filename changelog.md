## v1.0.3
- Added WebUI theme switcher with two new themes: Dark Purple and Liquid Glass (glassmorphism)
- Theme preference is persisted in browser localStorage
- Version bump to v1.0.3 (versionCode 103)

## v1.0.2
- Added "Keep Networks Active" mode: best-effort keeps Wi-Fi and Mobile Data radios enabled (not monitor-only)
- Added WebUI toggle + module info row for Keep Networks Active
- Added CLI command: `dualnet keep` (manual best-effort enable of both radios)
- Added config key `KEEP_NETWORKS_ACTIVE` (default: 1)

## v1.0.1
- Added official YouTube icon/link in WebUI footer (@CJ7xGAM1NG)
- Bumped module version metadata to v1.0.1

## v1.0.0
- Initial release
- Dual Wi-Fi + Mobile Data monitoring (coexistence/visibility, no fake bonding claim)
- Real-time WebUI dashboard (AMOLED crimson theme)
- CLI diagnostics: status/wifi/mobile/monitor/diagnose/reset
- Safe optional TCP keepalive tweaks with backup/rollback
- Magisk/KernelSU/APatch support
