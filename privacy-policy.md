---
title: Privacy policy
permalink: /privacy/
---

# Privacy policy — Roadbrief

**Effective 2026-12-23.** This policy describes the installed iOS and Android apps published
as Roadbrief (legal/product name: Tahoe Road Briefing). The app has no accounts, no
telemetry, no advertising, and no custom backend.

## What the app stores on your device

- Briefing evidence, corridor coverage and feed response metadata in a local SQLite cache.
- Your preferences (units, voice settings, notification choice, optional model download).
- The last corridor and direction you viewed, so the app can reopen on it.
- A local count of launches and completed drives, used only to decide whether Apple or
  Google may show a rating prompt. It is never uploaded.

Deleting the app removes this local data. The in-app **Clear cache** action removes saved
briefings without touching your preferences.

## Location

Location is optional. When you start a drive, the app asks for location access so it can
match your position to a mapped corridor, show the road ahead, and keep the briefing
updating while the phone is in your pocket. Matching happens on the device against the
bundled corridor graph. Location is never uploaded, sold or shared, and there is no cloud
location history. Ending a drive stops location updates.

## Network requests

The app fetches public agency and open-data feeds directly from their publishers, including
Caltrans, CHP, NDOT/NV511, the National Weather Service, NIFC, CAL FIRE, EPA AirNow, and
public local news/RSS sources. Those publishers receive the ordinary network metadata any
request carries (such as an IP address and user agent) under their own policies. The app
sends no account identifier, advertising identifier or location with these requests.

Two feeds (NDOT/NV511 and EPA AirNow) use a publisher API key embedded in the app at build
time; it is not a secret tied to you and is not sent anywhere else.

If you opt in to downloading the on-device language model, the transfer runs over Wi-Fi
only, from the model host named in the app, and is verified by SHA-256 before use. The
model is optional; deterministic briefings work without it.

Maps are drawn with Apple MapKit on iOS and MapLibre with OpenFreeMap/OpenStreetMap tiles on
Android. Those providers receive map-tile requests under their own policies.

## What the app never does

- No account creation or sign-in.
- No analytics, crash-reporting SDK, advertising SDK or tracking across apps.
- No sale or sharing of personal information.
- No recording of audio, camera images, contacts or precise location history.

## Children

The app is a general-audience travel utility and does not knowingly collect personal
information from anyone, including children.

## Changes

Material changes will be published in this file with a new effective date and noted in
`CHANGELOG.md`.

## Contact

Open an issue at <https://github.com/angoratek/tahoe-road-brief/issues>.
