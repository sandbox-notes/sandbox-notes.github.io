---
title: "Airlens for Windows: A PC Wi-Fi Analyzer That Actually Reads Wi-Fi 7"
date: 2026-12-05T09:00:00+09:00
draft: true
tags: ["Airlens", "Wi-Fi 7", "802.11be", "MLO", "Windows", "Microsoft Store", "iperf3"]
description: "After the Android app, Airlens is now on the Microsoft Store for Windows. What it shows, what I ran into building it on Windows, and how the Store submission went."
---

> Remove this note and publish once the app passes Microsoft Store certification. Store page: <https://apps.microsoft.com/detail/9P395VQ0R463>

## Introduction

I released [Airlens](https://play.google.com/store/apps/details?id=app.airlens), a Wi-Fi analyzer for Android, on Google Play at the end of November. But when I am developing and testing access points, my laptop is open far more than my phone. So I built a Windows version under the same name and submitted it to the Microsoft Store today, **free**.

There are plenty of Wi-Fi analyzers for Windows already. Put a Wi-Fi 7 AP in front of most of them, though, and they cannot tell you whether its links are bound by MLO, whether it runs 320 MHz, or whether puncturing is on. All of that is in the beacon; the parsers just do not know the EHT and Multi-Link elements yet. Airlens for Windows was built with that gap as the goal.

## What it shows

![Airlens for Windows network list and 5 GHz channel graph](/images/airlens-win-networks.png)

- **Every BSSID nearby**: SSID, vendor, signal, band, channel, width (20-320 MHz), standard (n/ac/ax/be), security (WPA2/WPA3/OWE/Enterprise), spatial streams, and the client count and channel utilization from BSS Load
- **Wi-Fi 7 details**: the MLD address from the Multi-Link element (so you can group one AP's 2.4/5/6 GHz links), EHT Operation, 320 MHz and preamble puncturing, 6 GHz operation info
- **Channel graphs** for 2.4, 5 and 6 GHz, each network drawn at its real width. A 320 MHz BSS really is 320 MHz wide.
- **Signal history** for the last five minutes
- **IE decoder tree**: HT, VHT, HE, EHT, RSN (ciphers, AKMs, PMF), BSS Load, Country, 802.11k/v/r, WMM, WPS
- **Speed test**: internet (speed.cloudflare.com, 8 parallel streams, latency and jitter) and Wi-Fi link (built-in iperf3 client)

![A 6 GHz 320 MHz BSS and the IE decoder](/images/airlens-win-wifi7.png)

No account, no ads, no tracking. Nothing leaves your PC except a speed test you start yourself.

> The screenshots were taken in demo mode (`--demo`): 21 synthetic beacons built to the 802.11 layouts and decoded by the real parser, so no real SSID, BSSID or IP appears. BSSIDs resolve to coordinates in location databases, so publishing a real scan would reveal where it was taken.

## What I ran into on Windows

### 1. Scan results need location access

Since Windows 11 24H2, `WlanGetNetworkBssList` only returns BSSIDs to desktop apps when **location access is on**. When it is off you do not get an error, you get an empty list, because a BSSID is enough to work out a location.

So the app declares the location capability but never asks for a position. If access is off it shows a banner that opens *Settings › Privacy & security › Location*.

### 2. Drivers that report a frequency of 0

With a Realtek 8812AU USB adapter, some BSSes came back with a center frequency of 0. In that case the app recomputes the channel from the beacon's DS Parameter and HT/VHT/HE/EHT Operation elements. Beacons lie less than drivers.

### 3. iperf3 without the exe

To measure only the radio link, the most accurate setup is `iperf3 -s` on the AP and a client on the PC. So users do not have to download iperf3.exe, I implemented the iperf3 protocol directly (the JSON exchange on the control channel plus the data streams). While porting the Android code to C# I found that **stream ids from the second stream on were assigned wrong**, and the original had the same bug. Porting doubles as code review.

On a PC whose wired and Wi-Fi interfaces share a subnet, traffic can leave over the cable. Pick the Wi-Fi adapter in the *Via* box so the socket binds to its address and the test measures the radio link.

## The Microsoft Store submission

It was my first time, and a few things tripped me up. Writing them down for the next person (and future me).

| Step | Notes |
|---|---|
| Developer account | Registered as an individual. You can reserve more names later (I first reserved "WiFi 7 Analyzer", then added "Airlens - WiFi 7 Analyzer"). |
| Package | WPF .NET 8 packaged as **self-contained** MSIX (about 70 MB). The Store has no .NET 8 desktop runtime framework package to depend on. Upload it unsigned and the Store signs it. |
| Manifest | `Identity` Name and Publisher and `PublisherDisplayName` come straight from Partner Center's *Product identity* page. `DisplayName` must **exactly match a reserved name**. |
| Restricted capability | `runFullTrust` needs a justification. I explained that the Native Wifi API and raw sockets are not available to partial-trust apps. |
| Privacy | Because of the location capability I added a policy URL ([Airlens for Windows privacy policy](/en/airlens-windows-privacy/)). |
| Age rating | IARC questionnaire (utility, "No" to everything) → Everyone / 3+. |
| Store listing | Language entries only appear after the package is uploaded (from the manifest's `Resources`). Screenshots are PNG, 1366×768 or larger. |

Certification usually takes a few hours and at most three business days. This post goes live once it passes.

## Wrapping up

I do not expect revenue. As someone who builds Wi-Fi 7 APs, the goal was to **ship a Windows tool that reads MLO and 320 MHz properly**. Bugs and "please decode this IE too" requests are welcome at sandbox.notes.lab[at]gmail.com.

- Microsoft Store: <https://apps.microsoft.com/detail/9P395VQ0R463>
- Google Play (Android): <https://play.google.com/store/apps/details?id=app.airlens>
