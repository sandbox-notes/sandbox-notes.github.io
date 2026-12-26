---
title: "6 GHz Deep Dive 2 — Discovery and Security Requirements: RNR, FILS Discovery, and No WPA2"
date: 2026-12-20T14:10:00+09:00
draft: false
series: ["6 GHz Deep Dive"]
tags: ["6GHz", "RNR", "FILS Discovery", "Short SSID", "Probe", "WPA3", "OWE", "PMF"]
description: "Which of 59 channels is the 6 GHz AP on? RNR in 2.4/5 GHz beacons, FILS Discovery and broadcast Probe Responses every 20 ms, restricted probing, and Short SSIDs. Plus why WPA2 and open networks are banned on 6 GHz, and what follows from that."
---

> This is the second post in "6 GHz Deep Dive". [Part 1](/en/posts/wifi6g-1-band/) covered 6 GHz channels and PSCs. This one covers **how clients find** a 6 GHz AP, and **which security conditions** you must meet to be on 6 GHz at all.

## Basics: on 6 GHz, the neighbouring band tells you

Traditionally a client visits every channel asking "anyone there?" (a probe) or waits on each channel for the router's signal (a beacon). Doing that across 59 channels on 6 GHz is too slow, and countless devices shouting questions on every 6 GHz channel would become noise in itself.

So 6 GHz is mostly found **through the neighbouring band**.

- Routers today run 2.4/5/6 GHz together. **The 5 GHz beacon carries a note saying "I'm also on 6 GHz channel 37".**
- The client sees that note on the 5 GHz band it's already listening to and goes straight to that 6 GHz channel.
- A router running only 6 GHz instead sends **short announcements often (every 20 ms)** on 6 GHz.

### And 6 GHz only takes WPA3

You **can't run WPA2 or a password-free open network** on 6 GHz.

- Password networks must be **WPA3-Personal**.
- Password-free networks must be **Enhanced Open (OWE)**: you join without a password like an open network, but traffic is encrypted.
- Corporate networks use **WPA3-Enterprise**.

If the router is set to "WPA2/WPA3 mixed", it's common for 2.4/5 GHz to come up but **6 GHz alone to be missing or invisible**. Setting 6 GHz to WPA3-only in the router fixes it.

![Three ways to find a 6 GHz AP: RNR on 2.4/5 GHz, FILS Discovery or Probe Responses on 6 GHz, passive PSC scanning](/images/6g-discovery-en.svg)

## Specialist notes

### Three discovery paths

802.11ax organises 6 GHz AP discovery into three paths.

| Path | Where | How | Notes |
|---|---|---|---|
| out-of-band | 2.4/5 GHz | **RNR** element in beacons and Probe Responses | main path in practice |
| in-band (active announcement) | 6 GHz | **FILS Discovery** or **broadcast Probe Response**, ≤ 20 ms apart | needed for standalone 6 GHz APs |
| in-band (passive scan) | 6 GHz PSCs | beacons (usually 100 TU) | slow, last resort |

### RNR: 6 GHz notes inside the neighbour's beacon

The **Reduced Neighbor Report (RNR)** is the same element from [MLO part 1](/en/posts/wifi7-mlo-1-structure/). Announcing 6 GHz was its original purpose. It's a list of Neighbor AP Information fields, each carrying:

- **Operating Class and channel number**: where the 6 GHz AP is (e.g. class 133, ch 37)
- **TBTT Information**: time to that AP's next beacon (TBTT offset), **BSSID**, **Short SSID**, **BSS Parameters**, **20 MHz PSD** (power info from parts 1 and 3)

BSS Parameters gathers the bits a client uses to decide:

| Bit | Meaning |
|---|---|
| Same SSID | same SSID as the AP sending this beacon |
| Multiple BSSID / Transmitted BSSID | whether the 6 GHz side is a Multiple BSSID set, and whether this is the one that beacons |
| Member of ESS with 2.4/5 GHz co-located AP | the same ESS exists on 2.4/5 GHz → the client can trust those beacons and scan 6 GHz less |
| Unsolicited Probe Responses Active | the 6 GHz AP sends periodic broadcast Probe Responses |
| Co-Located AP | another radio of the same device |
| OCT Recommended | tunnelling 6 GHz management exchanges over the current band (On-Channel Tunneling) is recommended |

The **Short SSID** is the CRC-32 of the SSID (4 bytes). It goes in RNRs and probes instead of the full SSID to save space. It's computed even for hidden SSIDs, one more reason "hidden" isn't hidden.

The **TBTT offset** matters more than it looks. A client can move to the 6 GHz channel and listen for the beacon at that time, or probe right away. If the value is wrong, the client listens at the wrong moment and misses it.

### FILS Discovery and broadcast Probe Responses

A **standalone 6 GHz AP** with no 2.4/5 GHz radio has nowhere to put an RNR. Instead it sends short frames often on 6 GHz itself.

- **FILS Discovery frame**: a Public Action frame from 802.11ai. It carries the minimum (SSID or Short SSID, channel width, security summary) and is short.
- **Unsolicited broadcast Probe Response (UPR)**: a probe response broadcast without anyone asking. Content is close to a beacon.

One of these goes out **at least every 20 ms**. A client arriving on a PSC needs to listen only a little over 20 ms to know whether an AP is there, much faster than the beacon interval (100 TU ≈ 102.4 ms).

```ini
# hostapd (standalone 6 GHz AP)
fils_discovery_max_interval=20
# or
unsol_bcast_probe_resp_interval=20
```

There's a cost: a management frame every 20 ms eats airtime. If the AP also runs 2.4/5 GHz, RNR covers discovery and you can turn these off.

### Restricted probing

On 6 GHz a client **can't flood wildcard probes on any channel it likes.** The standard restricts it roughly like this:

- A client probes on a channel only after it **already knows an AP is there**, from RNR or by hearing it passively.
- Even on a PSC it **listens briefly first (up to about 20 ms)**. If it hears FILS Discovery or a UPR, it doesn't need to probe.
- When it does probe, it **names a BSSID or Short SSID** rather than using a wildcard.

As a result, "the client finds a hidden SSID by probing" doesn't work well on 6 GHz. A hidden SSID on 6 GHz is effectively invisible unless it's in an RNR.

### 6 GHz security requirements

The Wi-Fi Alliance requirement for 6 GHz is short: **no legacy security on the new band**.

| Allowed | Not allowed |
|---|---|
| WPA3-Personal (SAE, **H2E only**) | WPA2-Personal (PSK), WPA2-Enterprise without PMF |
| WPA3-Enterprise (including 192-bit) | Open, WEP, TKIP |
| Enhanced Open (OWE) | **WPA3 transition mode**, **OWE transition mode** |
| PMF required (`ieee80211w=2`) | PMF optional |

That leads to a few practical traps.

- **SAE is H2E only.** That's `sae_pwe=1` from [WPA3 part 1](/en/posts/wpa3-1-sae/). Older WPA3 implementations that only do hunting-and-pecking fail on 6 GHz. Beacons carry BSS membership selector 123 in Supported Rates.
- **No transition mode.** If 2.4/5 GHz run WPA2/WPA3 transition mode and the same SSID is on 6 GHz, the 6 GHz side must advertise WPA3 only. That ties in neatly with Transition Disable from [WPA3 part 2](/en/posts/wpa3-2-transition/): once a client has done SAE on 6 GHz and remembers the SSID as WPA3-only, it won't be dragged down to WPA2 on 2.4/5 GHz either.
- **No OWE transition mode.** The "hidden OWE SSID + open SSID" pair from [WPA3 part 3](/en/posts/wpa3-3-owe-enterprise/) doesn't work on 6 GHz. Put the OWE SSID on 6 GHz visibly.
- **Choosing AKMs.** Wi-Fi 7 6 GHz links are moving toward requiring `SAE-EXT-KEY` (AKM 24) with GCMP-256 ([MLO part 2](/en/posts/wifi7-mlo-2-setup-keys/)). With a mix of 6E and 7 clients, advertise AKMs 8 and 24 together.

### Discovery from a security angle

RNR is **information inside a beacon**, and beacons aren't protected by default. In theory a forged beacon's RNR could point clients at the wrong 6 GHz channel and BSSID. But actually joining on 6 GHz still requires SAE, OWE or EAP, and with PMF mandatory, forged disconnects are blocked too. So what forging RNR mostly buys is **keeping clients off 6 GHz**, holding them on the weaker 2.4/5 GHz side.

The mechanism that reduces this is **beacon protection** (a MIC on beacons using the BIGTK). Associated clients can reject forged beacon content. Keep in mind the limit: the pre-association scanning stage is still unprotected.

### Checklist

- [ ] Do 2.4/5 GHz beacons carry an RNR for the 6 GHz BSS with the correct operating class, channel, BSSID and Short SSID?
- [ ] Do the RNR's BSS Parameters (Same SSID, co-located) match the real setup?
- [ ] For a standalone 6 GHz AP: do FILS Discovery or UPRs go out every ≤ 20 ms, and is the primary a PSC?
- [ ] Is the 6 GHz SSID WPA3-only (SAE H2E) or OWE, with PMF required?
- [ ] Is Transition Disable enabled on the same SSID's 2.4/5 GHz side?
- [ ] Are you avoiding hidden SSIDs on 6 GHz (they're nearly invisible without RNR)?

## Wrapping up

6 GHz is a band that's **announced by its neighbours** more than it announces itself. RNR in 2.4/5 GHz beacons is the main path; standalone APs announce themselves every 20 ms with FILS Discovery or broadcast Probe Responses. And from the start 6 GHz only accepts WPA3, OWE and PMF, a choice possible only on a new band with no legacy.

Next is the biggest constraint on 6 GHz: **transmit power**. Low-power indoor (LPI), standard power (SP) with AFC, very low power (VLP), and the 6 GHz-specific math where wider channels actually go further.

> **Check it yourself in a minute — Airlens.** See how the Wi-Fi settings in this post look on the network you are on, the APs around you, and your own device (certificates, DNS) — all on one screen. What each check means is written up in [the Airlens security checks](/en/posts/airlens-security-report/).
>
> 📱 [Get Airlens on Google Play](https://play.google.com/store/apps/details?id=app.airlens) — the checks are **free**; exporting the result as a **PDF to keep or hand over is Pro** (one-time, about US$3.69).

### References

- IEEE 802.11ax-2021 (6 GHz discovery, RNR, Short SSID, probe restrictions, unsolicited Probe Response)
- IEEE 802.11ai (FILS Discovery frame)
- Wi-Fi Alliance, Wi-Fi 6E and WPA3 Specification (6 GHz security requirements)
- hostapd.conf example file (`fils_discovery_max_interval`, `unsol_bcast_probe_resp_interval`, `sae_pwe`)
