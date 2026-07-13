# garage-automation

Automatically open and close the garage door based on your phone's GPS location.

This project captures the phone's location (geofence around home) and triggers a
garage-door open/close action when you arrive or leave.

## TL;DR feasibility

- **Phone GPS geofencing:** easy and fully supported on iOS and Android.
- **MyQ integration:** ⚠️ Chamberlain **blocked all unofficial third-party API
  access in November 2023** and has confirmed the block is permanent. There is no
  free public/developer API — only a **paid partner program** (automakers, etc.).
  Reverse-engineered libraries (e.g. `pymyq`) are fragile, break repeatedly, and
  violate MyQ's Terms of Service.
- **Recommended approach:** bypass MyQ's cloud with a **local controller**
  ([ratgdo](https://paulwieland.github.io/ratgdo/) or Konnected blaQ) wired to the
  existing opener. It exposes a stable local HTTP/MQTT endpoint that our own app
  can trigger — robust, fully local, no ToS issues.

See [`docs/FEASIBILITY.md`](docs/FEASIBILITY.md) for the full assessment and
[`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) for the proposed design.

## Chosen direction

| Concern | Decision |
|---|---|
| GPS client | Mobile app (iOS/Android), OS-native geofencing |
| Garage backend | **Local controller (ratgdo)** — primary; unofficial MyQ documented as fallback prototype |

## Safety note

Auto-**open** on a GPS ping is intentionally restricted even by MyQ for
security/liability reasons (an unattended door opening to a location event is a
theft risk). Design open/close with confirmation, presence checks, and
notifications — see the architecture doc.

## Status

Greenfield. This repo currently contains the feasibility assessment and proposed
architecture only. No app code has been written yet.
