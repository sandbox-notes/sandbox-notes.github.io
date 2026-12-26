---
title: "6 GHz Deep Dive 1 — Band and Channels: How 1200 MHz Is Divided"
date: 2026-12-20T14:00:00+09:00
draft: false
series: ["6 GHz Deep Dive"]
tags: ["6GHz", "Wi-Fi 6E", "Wi-Fi 7", "PSC", "Channels", "320MHz", "hostapd"]
description: "6 GHz for Wi-Fi 6E and 7 gets called an 'empty highway'. Is it? How channel numbers map to frequencies, the 20–320 MHz channel plan, PSCs that make scanning fast, how much spectrum each region opened, and how 'no legacy devices' shaped the design."
---

> This is the first post in a new series, "6 GHz Deep Dive". The [MLO](/en/posts/wifi7-mlo-1-structure/) and [WPA3](/en/posts/wpa3-1-sae/) series said "6 GHz is discovered through RNR" and "6 GHz is WPA3 only" more than once. This series looks at the 6 GHz band itself. The order is: 1) band and channels → 2) discovery and security requirements → 3) transmit power and AFC → 4) capture, troubleshooting and design. The first half of each post is **basics**; the second half is **specialist notes**.

## Basics: what's new about 6 GHz

For a long time Wi-Fi used just two bands, 2.4 GHz and 5 GHz. Starting with the US in 2020, many countries opened the **6 GHz band** to Wi-Fi. The standards that use it are **Wi-Fi 6E** (Wi-Fi 6 on 6 GHz) and **Wi-Fi 7**.

### It's wide

It varies by country, but the US and Korea opened the full **1200 MHz** (5925–7125 MHz). That's more than all of 5 GHz Wi-Fi combined. So you can have **several 160 MHz channels**, which are hard to fit even once in other bands, and with Wi-Fi 7, **320 MHz channels**.

### It's quiet — for now

There are **no legacy devices** on 6 GHz. To get on 6 GHz a device has to be at least Wi-Fi 6E, so nothing speaks the older, slower modes. Slow devices don't hog airtime, and the standard could be designed cleanly from the start. As more devices use 6 GHz, though, "empty highway" becomes less true.

### But it's short-range

Higher frequencies get through walls less well. 6 GHz is slightly weaker than 5 GHz, and indoors its **transmit power is capped lower** (part 3). It's very fast in the same room as the router or next door, but two or three walls away you'll usually drop to 5 GHz. "6 GHz doesn't reach" is often a design range difference, not a fault.

### How to check whether your device is on 6 GHz

- Your phone or laptop needs **Wi-Fi 6E** or **Wi-Fi 7** in its specs, and so does the router.
- On Windows check **Band** in `netsh wlan show interfaces`; on Android check the frequency in Wi-Fi details. Anything at or above 5925 MHz is 6 GHz.
- Analyzer apps like Airlens show nearby 6 GHz APs with their channels and widths.

![The 6 GHz band: channel numbers, PSCs, 80/160/320 MHz layout and how much each region opened](/images/6g-band-en.svg)

## Specialist notes

### Channel number math

A 6 GHz 20 MHz channel number n maps to a center frequency like this:

```text
center frequency (MHz) = 5950 + 5 × n        (n = 1, 5, 9, …, 233)
  ch 1   → 5955 MHz
  ch 5   → 5975 MHz
  ch 233 → 7115 MHz
```

20 MHz channels start at n = 1 and step by 4 up to 233: **59 channels**. Stepping by 4 is the same as 5 GHz, but the starting point differs. The same number (say 36) exists in both 5 GHz and 6 GHz, so in logs and configs **always read the channel number together with the band (operating class)**.

Wider channels bond 20 MHz channels and are named by the **center number** of the group.

| Width | Count (1200 MHz) | Example centers | Operating class |
|---|---|---|---|
| 20 MHz | 59 | 1, 5, 9, … 233 | 131 |
| 40 MHz | 29 | 3, 11, 19, … | 132 |
| 80 MHz | 14 | 7, 23, 39, … | 133 |
| 160 MHz | 7 | 15, 47, 79, … | 134 |
| 320 MHz (Wi-Fi 7) | 3 (non-overlapping) | 31, 95, 159 / 63, 127, 191 | 137 |

320 MHz joins two 160 MHz channels, so there are two sets with different starting points (often called 320-1 and 320-2). Without overlap, 1200 MHz holds three.

**Channel 2** (5935 MHz) at the bottom is a separately defined 20 MHz channel (operating class 136). It's off the regular grid and most APs don't use it. If it shows up in a scan, treat it as special-purpose.

### PSCs: why listening on 15 is enough

Scanning 1200 MHz by listening on each of 59 channels, even at 100 ms per channel, takes almost 6 seconds. So 6 GHz has **Preferred Scanning Channels (PSCs)**.

- There is **one PSC per 80 MHz block**: channels 5, 21, 37, … 229, **15 in total** (n mod 16 = 5).
- An AP running 6 GHz on its own is **recommended to put its primary 20 MHz channel on a PSC**.
- Clients doing a passive scan only need to visit the PSCs. A standalone 6 GHz AP that isn't announced from 2.4/5 GHz can still be found by listening on just these 15.

For example, if you use 80 MHz channel 7 (the group of channels 1, 5, 9, 13), make **5** the primary. Put the primary on 1 or 9 and clients that only visit PSCs may miss it unless it's announced through RNR. That's a common cause of the "6 GHz SSID doesn't show up" problem in part 2.

### Regions differ

How much 6 GHz is open, and under what rules, varies by region. The big picture:

| Region | Band | Notes |
|---|---|---|
| United States | 5925–7125 MHz (1200 MHz) | U-NII-5 to 8; low-power indoor and AFC-based standard power |
| Korea | 5925–7125 MHz (1200 MHz) | opened 2020, starting with low-power indoor |
| European Union | 5945–6425 MHz (~500 MHz) | lower part only |
| Japan | 5925–6425 MHz (500 MHz) | lower part only |

Where only the lower 500 MHz is open, there are **three 160 MHz channels** and **effectively one 320 MHz channel**. A review that says "two 320 MHz channels…" may describe something only possible in its own country. Power limits and rules for portable devices keep changing, so **check the current national rules before designing**.

The US splits the band into four. This split comes back in part 3 on AFC.

```text
U-NII-5  5925–6425 MHz   standard power (AFC) allowed
U-NII-6  6425–6525 MHz   low-power indoor only
U-NII-7  6525–6875 MHz   standard power (AFC) allowed
U-NII-8  6875–7125 MHz   low-power indoor only
```

### What "no legacy devices" changed

Much of the 6 GHz design follows from the premise that **no pre-Wi-Fi 6E device is here**.

- **No HT/VHT elements.** 6 GHz beacons carry no HT Capabilities or VHT Capabilities. The **6 GHz Operation Information** inside the HE Operation element announces channel width and center. Clients describe themselves with the **HE 6 GHz Band Capabilities** element.
- **A higher security floor.** With no old clients to accommodate, WPA2 and open networks are banned outright, and WPA3, OWE and PMF are mandatory (part 2).
- **Different scanning.** Clients can't flood every channel with probes; they find APs through RNR from 2.4/5 GHz and through PSCs (part 2).
- **No DSSS (11b) rates.** Management frames go out as OFDM too. No 1 Mbps beacons eating the air as on 2.4 GHz.

### 6 GHz channels in hostapd

For reference, a skeleton 6 GHz 80 MHz hostapd config shows the channel concepts directly. Required keys vary with driver and version, so read it for **what each value means**, not as a drop-in config.

```ini
hw_mode=a
op_class=133                    # 6 GHz, 80 MHz
channel=5                       # primary = a PSC
ieee80211ax=1
he_oper_chwidth=1               # 80 MHz
he_oper_centr_freq_seg0_idx=7   # center number of the 80 MHz group
country_code=US
ieee80211d=1
# security per the 6 GHz requirements (part 2)
wpa_key_mgmt=SAE
sae_pwe=1
ieee80211w=2
```

Mixing up `channel` (the primary 20 MHz) and `he_oper_centr_freq_seg0_idx` (the center of the whole width) is a common mistake. If the primary falls outside the group the center points to, the AP won't start or falls back to a narrower width.

### Checklist

- [ ] Is a standalone 6 GHz AP's primary channel a PSC (5, 21, 37, … 229)?
- [ ] Do logs and configs record channel numbers with the operating class (131–137)?
- [ ] Is the primary inside the configured 80/160/320 MHz group?
- [ ] Are you only using channels open in your country (lower 500 MHz in the EU and Japan)?
- [ ] If using 320 MHz, did you pick a set that doesn't overlap neighbouring APs?
- [ ] Does `country_code` match where the AP is actually installed?

## Wrapping up

6 GHz is wide, has no legacy devices, and is short-range. Channels follow `5950 + 5n`, and a standalone AP puts its primary on one of 15 PSCs. Regions open different amounts, so the same config doesn't work everywhere.

But how does a client know which of 59 channels has an AP? The next post covers **discovery** on 6 GHz: RNR in 2.4/5 GHz beacons, FILS Discovery every 20 ms, restricted probing, and the security requirements that ban WPA2 on 6 GHz.

> **Check it yourself in a minute — Airlens.** See how the Wi-Fi settings in this post look on the network you are on, the APs around you, and your own device (certificates, DNS) — all on one screen. What each check means is written up in [the Airlens security checks](/en/posts/airlens-security-report/).
>
> 📱 [Get Airlens on Google Play](https://play.google.com/store/apps/details?id=app.airlens) — the checks are **free**; exporting the result as a **PDF to keep or hand over is Pro** (one-time, about US$3.69).

### References

- IEEE 802.11ax-2021 (6 GHz channel numbering, PSC, HE 6 GHz Band Capabilities, 6 GHz Operation Information)
- IEEE 802.11-2020 Annex E (operating classes 131–137)
- IEEE 802.11be (320 MHz channels)
- US FCC 6 GHz Report and Order (FCC 20-51); Korea Ministry of Science and ICT 6 GHz unlicensed notice (2020)
- hostapd.conf example file (`op_class`, `he_oper_chwidth`, `he_oper_centr_freq_seg0_idx`)
