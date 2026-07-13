# Feasibility: Phone-GPS + MyQ garage automation

**Date:** 2026-07-13
**Question:** Can we capture phone GPS location and integrate MyQ to open/close the
garage door automatically?

## Verdict

Feasible — but **not** through MyQ's API. The GPS half is trivial; MyQ is the
constraint. The reliable path is a **local hardware controller** that we drive
from our own mobile app.

## 1. Phone GPS / geofencing — ✅ Fully supported

Both mobile platforms provide native, battery-efficient geofencing that fires in
the background:

- **iOS:** Core Location region monitoring (`CLLocationManager` /
  `CLCircularRegion`), up to 20 monitored regions, wakes the app on entry/exit.
- **Android:** `GeofencingClient` (Google Play Services Location), broadcast on
  enter/exit/dwell.

Cross-platform frameworks (React Native, Flutter) wrap both. No blocker here.

## 2. MyQ integration — ⚠️ The real problem

### No usable API for unofficial integrations
- **Nov 2023:** Chamberlain Group shut off third-party API access, deliberately
  breaking Home Assistant, Homebridge, HomeSeer, and Hubitat integrations.
  - [Chamberlain press statement](https://chamberlaingroup.com/press/a-message-about-our-decision-to-prevent-unauthorized-usage-of-myq)
  - [Home Assistant removed its MyQ integration](https://www.home-assistant.io/blog/2023/11/06/removal-of-myq-integration/)
  - [Slashdot coverage](https://tech.slashdot.org/story/23/11/08/001241/chamberlain-shuts-off-access-to-myqs-apis-breaking-smart-home-integrations)
- The only sanctioned access is a **paid partner program** — automakers
  (Tesla, Hyundai, Honda, Kia, Nissan, Mercedes-Benz, VW, etc.) pay Chamberlain to
  embed MyQ Connected Garage. Not available to individuals or small projects.

### Reverse-engineered libraries are not a foundation
- [`pymyq`](https://github.com/arraylabs/pymyq) and similar still exist but face
  Cloudflare bot-blocking and app-version checks, break on Chamberlain's schedule,
  and **violate MyQ's Terms of Service**. Unsuitable for a product we intend to
  rely on.

### MyQ already ships geofencing
- The MyQ app has built-in GPS geofencing (auto-close, and auto-open via the paid
  connected-car partner program). If MyQ's own behavior is sufficient, **no
  development is needed at all** — the reason to build custom is to escape MyQ's
  cloud lock-in and get custom logic.

## 3. Recommended architecture — bypass the MyQ cloud

Wire a **local controller** to the existing opener and drive it from our app:

| Approach | Reliability | ToS | Verdict |
|---|---|---|---|
| Unofficial MyQ API (`pymyq`) | Fragile | ❌ Violates ToS | Prototype only |
| MyQ native geofence | Works | ✅ | No custom logic; use as-is if enough |
| **ratgdo / Konnected blaQ (local)** | Robust | ✅ | **Recommended** |

- **[ratgdo](https://paulwieland.github.io/ratgdo/):** ~$30 ESPHome board, connects
  to the opener's Security+ 2.0 terminals with three wires. Exposes local
  **MQTT + HTTP** for open/close/status. Fully local, no cloud, no ToS issues.
- **[Konnected blaQ](https://konnected.io/blogs/news/the-open-source-myq-alternative):**
  commercial equivalent, similar local-control model.

Target flow:

```
Phone (GPS geofence) ──► our app / backend ──► HTTP/MQTT ──► ratgdo ──► opener
```

## 4. Risks & safety

- **Auto-open is high-risk.** A door that opens on a raw GPS ping is a theft
  vector; Chamberlain gates this deliberately. Mitigate with: confirmation prompt,
  short-range geofence + speed/heading check, "only when app is foreground or a
  trusted BLE beacon is near," and a hard manual override.
- **False triggers.** GPS jitter can cause phantom enter/exit events. Debounce,
  require dwell, and combine with Wi-Fi/BLE presence.
- **Auth & security.** The local endpoint must be authenticated and not exposed to
  the open internet; prefer VPN/Tailscale or a hardened reverse proxy if remote
  access is needed.
- **Local network dependency.** A purely local controller needs the phone reachable
  to the LAN (or via VPN) at trigger time. Account for arriving-home latency.

## 5. Sources

- https://chamberlaingroup.com/press/a-message-about-our-decision-to-prevent-unauthorized-usage-of-myq
- https://www.home-assistant.io/blog/2023/11/06/removal-of-myq-integration/
- https://tech.slashdot.org/story/23/11/08/001241/chamberlain-shuts-off-access-to-myqs-apis-breaking-smart-home-integrations
- https://github.com/arraylabs/pymyq
- https://konnected.io/blogs/news/the-open-source-myq-alternative
- https://www.myq.com/auto
