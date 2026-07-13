# Proposed architecture

GPS-triggered garage automation with a mobile app front end and a local controller
back end. This is the design to build against; no app code exists yet.

## Components

```
┌─────────────────────────┐        HTTPS/MQTT        ┌──────────────────┐
│  Mobile app (iOS/Android)│ ───────────────────────► │  Controller layer │
│  - OS geofencing         │                          │  (adapter)        │
│  - trigger logic         │ ◄─────────────────────── │                   │
│  - notifications         │        status/state       └────────┬─────────┘
└─────────────────────────┘                                     │
                                                                 │ local
                                                     ┌───────────▼───────────┐
                                                     │ ratgdo (primary)       │
                                                     │  or MyQ adapter (fallback)
                                                     └───────────┬───────────┘
                                                                 │ Security+ 2.0
                                                          ┌──────▼──────┐
                                                          │  Opener      │
                                                          └─────────────┘
```

## 1. Mobile app (GPS client)

- **Geofencing:** OS-native region monitoring (iOS Core Location / Android
  GeofencingClient) so triggers fire in the background with low battery cost.
- **Trigger logic:**
  - *Arrive* (enter geofence): optionally auto-open — **gated** behind safety
    checks (see below). Default to notify-and-confirm rather than silent open.
  - *Leave* (exit geofence): auto-close after dwell + door-open confirmation.
- **Debounce:** require dwell/hysteresis and combine with Wi-Fi SSID or BLE beacon
  presence to reject GPS jitter.
- **Manual control + status:** open/close buttons and live door state.
- **Notifications:** push on every automated action and on "door left open."

## 2. Controller adapter (the seam)

A small backend/service interface abstracting the garage backend so the app never
hard-codes a vendor:

```
interface GarageController {
  open(): Promise<void>
  close(): Promise<void>
  getState(): Promise<'open' | 'closed' | 'opening' | 'closing' | 'unknown'>
}
```

Implementations:
- **`RatgdoController` (primary):** talks MQTT/HTTP to the local ratgdo board.
- **`MyqUnofficialController` (fallback prototype only):** wraps a `pymyq`-style
  cloud client. Documented as fragile / ToS-violating; not for production.

This seam lets us start on ratgdo and swap/extend without touching the app's
trigger logic.

## 3. Local controller (hardware)

- **ratgdo** wired to the opener's Security+ 2.0 terminals; exposes local
  open/close/status over MQTT + HTTP. Fully local, no MyQ cloud.

## Safety-gated auto-open

Auto-open must NOT fire on a bare GPS enter event. Require a combination of:
1. Enter geofence **and** dwell for N seconds within a tight radius, **and**
2. A trusted-presence signal (home Wi-Fi SSID visible, or a paired BLE beacon in
   range), **and**
3. Door currently reports `closed`.

Otherwise fall back to a push notification with a one-tap "Open" action.

## Suggested tech (to confirm before building)

- **App:** React Native or Flutter for one codebase across iOS/Android; both have
  mature geofencing plugins. Native (Swift/Kotlin) if maximum background-location
  reliability is required.
- **Adapter/backend:** lightweight service (Node/TypeScript or Python) if a hub is
  desired, or direct app→ratgdo MQTT if going hub-less.

## Open decisions

- [ ] Confirm hardware: ratgdo vs Konnected blaQ vs keep MyQ native geofence.
- [ ] Confirm app stack (cross-platform vs native).
- [ ] Remote access model (LAN-only vs VPN/Tailscale vs hardened proxy).
- [ ] Auto-open policy (allowed with gating, or notify-only).
