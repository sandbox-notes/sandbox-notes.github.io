---
title: "Airlens for Windows Privacy Policy"
date: 2026-12-03
description: "What the Airlens Windows app reads, what it keeps, and the network tests it runs when you ask."
---

**Effective date:** 4 December 2026
**Published by:** Sandbox Notes
**Contact:** sandbox.notes.lab@gmail.com

This policy covers **Airlens for Windows** (Microsoft Store). The Android app
has its own policy: [Airlens Privacy Policy](/en/airlens-privacy/).

## In short

Airlens for Windows has no server, no account, and no analytics, telemetry,
crash-reporting or advertising code. Nothing it measures is sent to the
developer. The only network traffic it creates is a speed test you start
yourself, described below.

## What Airlens does not do

- No account, sign-in or user identifier
- No analytics, telemetry, crash reporting or advertising SDK
- No data transmitted to the developer
- No background activity: scanning runs only while the app window is open
- **No location fix is ever requested.** Airlens does not read GPS or the
  Windows location service, and does not derive, store or transmit a position.

## Why Windows asks about location

Windows treats the list of nearby Wi-Fi access points (BSSIDs) as location
information, so it only returns Wi-Fi scan results to apps that have location
access. Airlens declares the `location` capability for that reason alone: it is
the precondition Windows sets for reading the Wi-Fi scan list through the
Native Wifi API. Airlens never asks Windows for a position.

## Capabilities and what each is for

| Capability | Used for |
|---|---|
| `location` | Required by Windows before it returns Wi-Fi scan results. No position is requested or stored. |
| `runFullTrust` | Airlens is a standard desktop app that uses the Windows Native Wifi API. |
| `internetClient` | The internet speed test only (see below). |
| `privateNetworkClientServer` | The Wi-Fi link test (iperf3) against a local network address that you type in. |

## The two network tests

Both run only when you press **Start**.

- **Internet speed test** connects to `speed.cloudflare.com`, downloads and
  uploads random test data for about 16 seconds, and measures the time taken.
  As with any HTTPS connection, Cloudflare sees your IP address; Airlens sends
  nothing else. Cloudflare's handling of connection data is described in its
  own privacy policy.
- **Wi-Fi link test (iperf3)** connects only to the server address you enter,
  typically your own access point, and exchanges random test data with it.

Results are shown on screen and are not stored or sent anywhere.

## Data stored on your PC

None beyond the running session. Scan results and test results are held in
memory and discarded when the app closes.

## Children

Airlens is a network diagnostic tool and is not directed at children.

## Changes

If this policy changes, the new version will be published at this address with
a new effective date.
