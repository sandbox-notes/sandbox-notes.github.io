---
title: "Wi-Fi 7 MLO 4 — Seeing It for Yourself: Multi-Link Capture, Troubleshooting, Security Review"
date: 2026-12-20T13:10:00+09:00
draft: false
series: ["Wi-Fi 7 MLO"]
tags: ["Wi-Fi 7", "802.11be", "MLO", "Wireshark", "capture", "debugging", "PMF", "security review"]
description: "One sniffer can't see MLO. You need a monitor interface per link, tied together by MLD address and sequence number, before one association becomes visible. A table that narrows symptoms like 'only one link joins', 'only 6 GHz is missing' and 'throughput doesn't add up' to causes, and a security checklist for MLO networks, to close the series."
---

> This is the last post in the "Wi-Fi 7 MLO" series. After [Part 1](/en/posts/wifi7-mlo-1-structure/) on structure and discovery, [Part 2](/en/posts/wifi7-mlo-2-setup-keys/) on setup and keys, and [Part 3](/en/posts/wifi7-mlo-3-traffic/) on traffic and link management, this one is about **actually checking and fixing things**.

## Basics: what you can check at home

### Is my phone on MLO?

1. Make sure **both** the router and the phone are Wi-Fi 7. If only one is, there's no MLO.
2. In the router's admin page, check that MLO (or Multi-Link) is on and that **every band of that SSID uses WPA3** (Part 2).
3. In **Airlens**, tap the router to see the links grouped under one MLD and, while connected, the link in use. Some routers also mark MLO in their "connected devices" list.

### What to check first, by symptom

| Symptom | Check first |
|---|---|
| MLO doesn't work at all | both phone and router Wi-Fi 7? router MLO setting? WPA3? |
| Only 6 GHz won't join | 6 GHz requires WPA3; does the phone support 6 GHz, and is the country set correctly? |
| Speeds don't add up | most phones use one link at a time (normal) |
| Old devices can't connect after enabling MLO | give them a separate SSID |

![Multi-link capture: one monitor per link, tied together by MLD address](/images/mlo-capture-en.svg)

## Specialist notes

### Start with state: how do the AP and the client see each other?

Before capturing, look at the state output on both sides. The format varies by driver and version, but the items to check are the same.

- **AP side**: the client's **MLD address**, the list of **accepted links (Link ID and link address)**, and per-link RSSI, MCS and TX counters. With hostapd, start from `hostapd_cli`'s `sta <MLD address>` output; with a vendor driver, from the vendor tool's peer statistics.
- **Client side (Linux)**: recent `iw` shows per-link information for MLO connections in `iw dev <if> info`/`link`. Older `iw` shows one link or nothing at all, so suspect the tool version first.
- **Android/Windows**: the built-in OS screens often don't show MLO links in detail. Use a tool that decodes the ML elements in beacons directly, such as Airlens, or vendor debug logs.

The first branch is **whether the AP and the client see the same number of links**. If not, the problem is at setup (Part 2); if so, it's in traffic handling (Part 3).

### Multi-link capture setup

To see one MLO association you need **one monitor interface per link**: three adapters for 2.4/5/6 GHz.

- Tune each adapter to the link's exact **channel and bandwidth**. Capturing a 320 MHz link needs an adapter that can receive 320 MHz; with a narrower one you'll see beacons but almost no data.
- Ideally match the **number of spatial streams** too. A 1x1 adapter can't decode a 2x2 client's data.
- The three captures need **time alignment**. Run them on one host using the same clock (hardware timestamps if possible), then merge with `mergecap`.
- Monitor mode on 6 GHz only opens if the OS regulatory setting (country code) allows 6 GHz.

### Tying link addresses back to the MLD

In the merged capture one association is scattered across **three link addresses**. Three clues tie them together:

1. **Association frames**: the Basic ML element in the setup link's Association Request/Response holds the MLD address and the link address of each Per-STA Profile. That's your dictionary (link address → MLD). **If you missed the moment of association, this gets much harder.** Make a habit of starting the capture and then making the client reconnect.
2. **Sequence numbers**: since each TID's sequence number space is MLD-level (Part 2), the SNs of one TID continue across links. SN 100 and 101 on one link followed by 102 on another means one flow.
3. **Block Ack**: the BA bitmap for MPDUs sent on one link can arrive on another. Looking at one link alone, this is easy to misdiagnose as "the ACK never came".

Wireshark decodes EHT and Multi-Link elements, so `wlan.eht`-family filters pick out Basic ML elements, Per-STA Profiles, TTLM and Reconfiguration elements. Field names change between versions; check the filter reference for yours.

### Decryption

As always, decrypting a PSK/SAE capture requires the 4-way handshake in the capture. What's different with MLO, as in Part 2, is that **PTK derivation and the nonce/AAD are based on MLD addresses**. The decryption tool has to know this; computing from link addresses gives MIC mismatches. Recent Wireshark recognises MLO associations and handles this, but with an older version the handshake is captured and the data still won't decrypt. On SAE networks you have to supply the PMK directly (the password alone doesn't yield the PMK).

### Symptom → cause table

| Symptom | Common causes | Where to look |
|---|---|---|
| Associates on one link only | client didn't include Per-STA Profiles (OS policy, MLO disabled in driver); AP not advertising MLO | number of Per-STA Profiles in the Association Request; Basic ML element in beacons |
| One specific link refused | per-link security mismatch, capability mismatch on that link, per-link client limit | per-link status codes in the Association Response; per-link RSNE |
| Only the 6 GHz link missing | WPA2 mixed mode, H2E not set, client country code, RNR missing | 6 GHz RSNE, `sae_pwe`, RNR in 2.4/5 GHz beacons |
| Drops right after connecting | RSNE in M3's MLO Link KDE doesn't match beacon RSNE; per-link GTK install failure | 4-way handshake M3/M4; RSNE mismatch in client logs |
| Broadcasts received twice | client MLD missing duplicate filtering of group frames | whether group frames with the same SN are passed up twice |
| Throughput doesn't add up | client is EMLSR (normal), TTLM restricting links, scheduler bias | client EML Capabilities, TTLM element, per-link TX counters |
| Higher latency for small packets | EMLSR switching overhead, medium sync recovery | padding of initial control frames, link switch frequency |
| Delayed push while idle | traffic buffered on a dozing link, ML Traffic Indication handling | Multi-Link Traffic Indication in beacons, client power state |
| One link unstable after channel change | missing critical update | BSS Parameters Change Count, Critical Update Flag |
| Older clients can't see the SSID | larger beacons, parsing failure on new elements | compare with MLO off; beacon size |

### Measuring performance: distributions, not averages

As Part 3 said, an EMLSR client's gain barely shows in average throughput. Design the measurement like this:

- **Latency distribution**: send small UDP packets at a fixed interval and measure round-trip p50/p95/p99. Alternate MLO on and off repeatedly at the same spot and time of day.
- **Interference injection**: load one link (e.g. 5 GHz) with another device to keep the channel busy, then see how much less the latency tail grows. MLO's real advantage shows under this condition.
- **Throughput**: for STR clients, measure aggregate throughput with multi-stream TCP and compare with per-link TX counters to see whether the scheduler favours one side.
- **Link events**: the traffic gap during link disable/removal and channel changes. The method from Part 3 of the roaming series ([measuring by capture timestamps](/en/posts/wifi-roaming-3-clients/)) works as-is.

### Security review of an MLO network

MLO doesn't add much new attack surface, but it widens the **blast radius of existing weaknesses to every link**.

- **PMF required**: one forged deauth drops the whole MLD, i.e. every link (Part 2). TTLM and link reconfiguration action frames are protected only with PMF too.
- **Beacon protection (`beacon_prot=1`)**: forging the TTLM element, the Reconfiguration ML element, CSA or RNR in beacons can pin clients to a given link, make them drop a link, or send them to the wrong channel. Beacon protection prevents this with a per-link BIGTK. It's also a Wi-Fi 7 certification requirement.
- **Identical security on all links**: if settings differ per link, the RSNE validation from Part 2 breaks the association, and depending on the implementation a path to join on the weaker side can appear. Give one SSID one AKM, PMF policy and cipher set.
- **Keep WPA3 transition mode separate**: make the MLO SSID WPA3-only and send WPA2 clients to a separate SSID.
- **MAC address randomization**: to avoid tracking, a client has to randomize its MLD address together with its link addresses. Changing only link addresses while keeping the MLD address fixed reveals the same device through the ML element in association frames. It's a client-side implementation point to check from a privacy angle.
- **Duplicate SSIDs**: a group of APs with the same SSID but a different MLD address suggests a fake AP. Start from Airlens's duplicate-SSID warning on the security tab and compare the MLD addresses of the grouped links.

### Checklist (whole series)

- [ ] Beacons: same AP MLD address, no duplicate Link IDs, all sibling links in the RNR (Part 1)
- [ ] Setup: Per-STA Profiles requested = links accepted, all per-link status codes successful (Part 2)
- [ ] Security: identical RSNE on all links, WPA3 (SAE H2E), PMF required, AKM 24 and GCMP-256, beacon protection (Parts 2 and 4)
- [ ] Group keys: broadcasts decrypt on all links after rekey, client de-duplication works (Part 2)
- [ ] Traffic: per-link TX counters under default mapping, TTLM disable/restore (Part 3)
- [ ] EMLSR: padding and transition delays honoured, small-packet overhead measured (Part 3)
- [ ] Changes: critical update on CSA/EDCA changes, correct operation after link removal (Part 3)
- [ ] Measurement: latency distribution (p99) with MLO on/off, recovery under single-link interference (Part 4)
- [ ] Legacy: no regression for Wi-Fi 5/6 clients after enabling MLO (Part 1)

## Wrapping up

From the air, MLO is three links; from above, it's one association. So you check it on both layers: **capture each link below, and tie them together above by MLD address and sequence number.** Most faults narrow down to one of two questions: "how many links came up?" (setup) and "does traffic flow on them?" (scheduling).

The four posts in one line each:

1. [Structure and discovery](/en/posts/wifi7-mlo-1-structure/): two layers of addresses. Sibling links found via the Basic ML element and RNR. The client's radio architecture decides performance.
2. [Setup and keys](/en/posts/wifi7-mlo-2-setup-keys/): associate once. Unicast keys, PN and SN belong to the MLD; group keys belong to the link.
3. [Traffic and link management](/en/posts/wifi7-mlo-3-traffic/): TTLM is the fence, the scheduler chooses, EMLSR pays a switching cost.
4. Measurement, debugging and security (this post): capture every link and tie them by MLD. PMF and beacon protection guard all links.

> **Check it yourself in a minute — Airlens.** See how the Wi-Fi settings in this post look on the network you are on, the APs around you, and your own device (certificates, DNS) — all on one screen. What each check means is written up in [the Airlens security checks](/en/posts/airlens-security-report/).
>
> 📱 [Get Airlens on Google Play](https://play.google.com/store/apps/details?id=app.airlens) — the checks are **free**; exporting the result as a **PDF to keep or hand over is Pro** (one-time, about US$3.69).

### References

- IEEE 802.11be-2024 (MLO overall, MLD-address-based encryption, group frame handling, ML-related elements in beacons)
- IEEE 802.11-2020 (PMF, beacon protection)
- Wi-Fi Alliance, WPA3 Specification (Wi-Fi 7 requirements)
- Wireshark documentation: IEEE 802.11 display filter reference, WLAN decryption (entering a PMK directly)
