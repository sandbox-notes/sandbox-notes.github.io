---
title: "6 GHz Deep Dive 4 — Capture and Troubleshooting: Invisible, Won't Connect, Drops Quickly"
date: 2026-12-20T14:30:00+09:00
draft: false
series: ["6 GHz Deep Dive"]
tags: ["6GHz", "Wireshark", "monitor mode", "regulatory", "RNR", "Troubleshooting", "Checklist"]
description: "6 GHz capture often stalls before Wireshark, at the adapter checking whether it may use 6 GHz in this country. Regulatory domains and no-IR flags, preparing monitor mode, where to look in beacons, RNR and association, a symptom table for 'invisible, won't connect, drops quickly', and a checklist for the whole series."
---

> This is the last post in "6 GHz Deep Dive". After [part 1](/en/posts/wifi6g-1-band/) on channels, [part 2](/en/posts/wifi6g-2-discovery/) on discovery and security, and [part 3](/en/posts/wifi6g-3-power-afc/) on power, this one is about **checking and fixing things in the field**.

## Basics: 6 GHz problems fall into three groups

Most 6 GHz questions are one of these:

1. **Invisible**: no 6 GHz network in the Wi-Fi list.
2. **Visible but won't connect**: selecting it fails, or the device joins 5 GHz instead.
3. **Connects but drops quickly**: move a little away from the router and it drops or slows down.

### Check these at home first

- **Do both devices support 6 GHz?** Phone or laptop and router must all be Wi-Fi 6E or 7. Even with a 6E chip, a laptop with an old **driver or OS** may have 6 GHz disabled. On Windows, update the wireless driver; Windows 11 or later is recommended.
- **Is the router's 6 GHz security WPA3?** With WPA2/WPA3 mixed, many routers turn 6 GHz off or hide it (part 2).
- **Did you test in the same room?** 6 GHz cells are small (part 3). Joining 5 GHz two or three walls away is normal.
- **Does the router pick the band for you?** Routers that put 2.4/5/6 GHz under one name move devices around on their own (band steering). To test 6 GHz alone, create a separate 6 GHz SSID temporarily.

![6 GHz troubleshooting order by symptom: invisible → won't connect → drops quickly](/images/6g-debug-en.svg)

## Specialist notes

### Capture prep: the adapter needs "permission" first

The first wall in 6 GHz capture is **regulatory**, not Wireshark. A client that doesn't know which country it's in must not initiate transmission on 6 GHz. So many adapters and drivers start with 6 GHz channels marked **no-IR (no initiating radiation)** or disabled.

On Linux you can see the state like this:

```bash
iw reg get                       # current country and rules per band
iw phy phy0 channels | grep -A2 "5955 MHz"   # disabled / no IR on 6 GHz channels
iw dev wlan0 scan | grep -i "freq: 59"       # whether nearby 6 GHz APs are heard
```

- Some chips (e.g. the Intel AX210/BE200 families) open 6 GHz only **after confirming the country from nearby AP beacons**. Scanning once near a 6 GHz AP and then switching to monitor mode often opens the channels.
- Setting the country with `iw reg set US` may have no effect if the chip prefers its own regulatory database.
- Monitor mode only **receives**, so it can sometimes listen on no-IR channels, but some drivers block switching to them at all. Check per adapter.

Set the monitor channel **by frequency** to avoid confusion, because 6 GHz channel numbers overlap with 5 GHz (part 1).

```bash
ip link set wlan0 down
iw dev wlan0 set type monitor
ip link set wlan0 up
iw dev wlan0 set freq 6135 80 6145   # primary ch 37, 80 MHz, center 6145 MHz (ch 39)
```

Even at 80/160 MHz, management frames go out on the primary 20 MHz, so to see beacons and association you only need the **primary** right. To see all data frames the width and center must match too, and the adapter must be able to receive that width (especially 320 MHz).

### Where to look

**5 GHz beacons (discovery)**

- Is there an RNR? Do the 6 GHz neighbour's operating class (131–137) and channel match reality?
- Do the BSSID and Short SSID match the real 6 GHz values?
- The Same SSID and co-located bits in BSS Parameters, and the 20 MHz PSD

**6 GHz beacons and FILS Discovery (advertisement)**

- 6 GHz Operation Information in HE Operation: primary channel, width, center, Regulatory Info (LPI/SP/VLP)
- Transmit Power Envelope (PSD form)
- RSNE: is the AKM SAE (8), SAE-EXT-KEY (24), OWE (18) or an 802.1X variant, and is the MFPR (PMF required) bit set?
- The H2E bit in RSNXE and BSS membership selector 123 in Supported Rates
- For a standalone 6 GHz AP: FILS Discovery or broadcast Probe Responses every ≤ 20 ms

**Association**

- SAE Commit status code: it must be 126 (H2E). If it comes as 0 (hunting-and-pecking), the AP rejects it
- The HE 6 GHz Band Capabilities element in the Association Request
- 4-way handshake and PMF. From here on it's the same as [WPA3 part 4](/en/posts/wpa3-4-debug/)

In Wireshark, narrow things down with these filters first:

```text
wlan.fc.type_subtype == 0x0008                      # Beacon
wlan.fc.type_subtype == 0x0005                      # Probe Response
wlan.fc.type_subtype == 0x000b                      # Authentication (SAE)
wlan.fc.type_subtype == 0x0000 || wlan.fc.type_subtype == 0x0001   # Assoc Req/Resp
wlan.fc.type_subtype == 0x000d                      # Action (including FILS Discovery)
```

Field names for individual elements vary between Wireshark versions, so to filter on an element it's more reliable to right-click it in packet details and choose **Apply as Filter**.

### Symptom tables

**1. Invisible**

| Check | Cause | Fix |
|---|---|---|
| Client scan shows 5 GHz but no 6 GHz | client driver/OS has 6 GHz disabled, country not confirmed | update driver/OS, check country settings |
| No RNR in 5 GHz beacons | AP doesn't include RNR (config, firmware) | enable RNR, update firmware |
| RNR present but wrong channel or BSSID | RNR not refreshed after an AP config change | restart AP, report the bug |
| Standalone 6 GHz AP, primary not a PSC | PSC-only clients can't find it | move primary to a PSC |
| Standalone 6 GHz AP, no FILS/UPR | clients must wait for a 100 ms beacon | `fils_discovery_max_interval=20` |
| 6 GHz SSID is hidden | effectively invisible due to probe restrictions | unhide it |
| 6 GHz security is WPA2 or transition mode | AP won't bring up 6 GHz | set 6 GHz to WPA3-only or OWE |

**2. Visible but won't connect**

| Check | Cause | Fix |
|---|---|---|
| AP rejects at SAE Commit; client Commit status code is 0 | client doesn't support H2E | update client; leave this one on 5 GHz |
| SAE succeeds, rejected at association | AKM/cipher mismatch (AKM 24, GCMP-256, etc.) | advertise AKMs 8 and 24 together |
| Moves to 5 GHz right after connecting | AP band steering, RSSI threshold | check steering thresholds; use a separate test SSID |
| Client never picks 6 GHz | client judges 5 GHz to be stronger | may be normal; retest in the same room |
| On an MLO client only the 6 GHz link is missing | 6 GHz security or MLD info in RNR | see the [MLO part 4](/en/posts/wifi7-mlo-4-debug-security/) table |

**3. Drops quickly or slow**

| Check | Cause | Fix |
|---|---|---|
| Beacon RSSI fine but lots of uplink retries | LPI client power 6 dB below the AP | add or move APs based on uplink RSSI |
| Falls off sharply past one wall | 6 GHz wall attenuation | place APs per room |
| 160 MHz but slower than expected | client spatial streams/width limits, overlapping neighbours | check client capabilities; compare with 80 MHz |
| Outdoor SP AP coverage shrank one day | AFC renewal failed, fell back to LPI | check AFC connectivity, certificates, logs |
| Narrowed to 20 MHz but range didn't improve | PSD rules: same power per MHz when narrowed | fix it with AP placement, not width |

### Measure it yourself

This series summarises rules and standards. Measuring a few things in a real home or office gives you far more convincing data of your own:

- **5 GHz vs 6 GHz downlink/uplink RSSI and throughput from the same AP at the same spots**: through 0, 1 and 2 walls
- **RSSI and throughput at the same spot at 20/80/160 MHz**: does RSSI actually rise as you widen, because of PSD rules?
- **6 GHz discovery time**: with RNR versus standalone 6 GHz (FILS at 20 ms), until the client lists the SSID
- **Band steering thresholds**: the distance at which the client moves from 6 to 5 GHz

### Checklist for the whole series

**Channels (part 1)**
- [ ] Is a standalone AP's primary channel a PSC?
- [ ] Are channels recorded with operating class, and is the primary inside the width group?
- [ ] Is it within the band open in your country?

**Discovery and security (part 2)**
- [ ] Do 2.4/5 GHz beacons' RNRs announce the 6 GHz BSS correctly?
- [ ] Do standalone 6 GHz APs send FILS Discovery or UPRs every ≤ 20 ms?
- [ ] Is 6 GHz WPA3-only (SAE H2E), OWE or WPA3-Enterprise, with PMF required?
- [ ] Is Transition Disable enabled on the same SSID's 2.4/5 GHz side?

**Power (part 3)**
- [ ] Does the class (LPI/SP/VLP) match the location, and is TPE advertised correctly?
- [ ] Are cell edges set by uplink RSSI?
- [ ] For SP, is AFC renewal monitored?

**Troubleshooting (part 4)**
- [ ] Can the capture adapter open 6 GHz channels (country and no-IR checked)?
- [ ] Do you split symptoms into "invisible, won't connect, drops" and check in that order?

## Wrapping up

Most 6 GHz problems separate quickly if you look in order. **Invisible**: discovery paths (RNR, PSC, FILS) and security settings. **Won't connect**: H2E and AKMs. **Drops**: power rules and the uplink. And the capturing side is a client too, so getting the adapter to confirm the country and open 6 GHz is step one.

The four posts in one line each:

1. [Band and channels](/en/posts/wifi6g-1-band/): channels follow `5950 + 5n`; a standalone AP's primary is one of 15 PSCs.
2. [Discovery and security](/en/posts/wifi6g-2-discovery/): 6 GHz is found through the neighbour band's RNR and only takes WPA3, OWE and PMF.
3. [Power and AFC](/en/posts/wifi6g-3-power-afc/): limits are per MHz, so wide channels aren't penalised, and cells are small.
4. Capture and troubleshooting (this post): check invisible → won't connect → drops, in that order.

> **Check it yourself in a minute — Airlens.** See how the Wi-Fi settings in this post look on the network you are on, the APs around you, and your own device (certificates, DNS) — all on one screen. What each check means is written up in [the Airlens security checks](/en/posts/airlens-security-report/).
>
> 📱 [Get Airlens on Google Play](https://play.google.com/store/apps/details?id=app.airlens) — the checks are **free**; exporting the result as a **PDF to keep or hand over is Pro** (one-time, about US$3.69).

### References

- IEEE 802.11ax-2021 (6 GHz Operation Information, HE 6 GHz Band Capabilities, RNR, Transmit Power Envelope)
- Linux wireless documentation: `iw` usage, regulatory (`iw reg`) and the no-IR flag
- Wireshark documentation: IEEE 802.11 display filter reference
- hostapd.conf example file
