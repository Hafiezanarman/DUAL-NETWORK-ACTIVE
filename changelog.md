## v1.0.4
- Added WebUI theme switcher with two new themes: Dark Purple and Liquid Glass (glassmorphism)
- Theme preference is persisted in browser localStorage
- Fixed WebUI features not being read: feature cards and toggles now render immediately from a bundled `state.js` snapshot even when `fetch()` is blocked or the service has not written state
- WebUI now reads real config values from `config/settings.conf` through the KernelSU/APatch exec bridge, so toggles no longer show "-"
- Added WebUI controls for `Logging` and `Monitor Interval` (5/10/15/30/60s); config/state/webui.sh synced (`logging_enabled`)
- `state.json` is written atomically and mirrored to `webroot/` (`state.json` + `state.js`) on every controller update
- Added no-cache headers so the manager WebView always loads the current dashboard
- Version bump to v1.0.4 (versionCode 104)

