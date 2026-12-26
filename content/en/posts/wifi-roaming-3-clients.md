---
title: "Wi-Fi Roaming, Part 3 — When iPhone, Android and Windows Roam, and How to Measure Roam Time"
date: 2026-12-20T12:10:00+09:00
draft: false
series: ["Wi-Fi Roaming"]
tags: ["Wi-Fi", "roaming", "iOS", "Android", "Windows", "roam trigger", "measurement"]
description: "The client decides when to roam, so how do clients differ? Apple's published -70/-75 dBm triggers and 8/12 dB rule, Android handing it to firmware, Windows hiding it in driver settings, and three different definitions of 'roam time' with how to measure each."
---

> The third post in the "Wi-Fi Roaming" series. [Part 1](/en/posts/wifi-roaming-1-basics/) covered how roaming works, [Part 2](/en/posts/wifi-roaming-2-kvr/) covered 802.11k, v and r. This part looks at the side that makes the decision: **the client**. **Basics** first, then **Specialist notes**.

## Basics: same spot, different behaviour

In the same office, an iPhone often moves to the next AP as soon as you walk into the meeting room, while a laptop keeps hanging on to the AP at the end of the corridor. Neither is broken. **They just start roaming on different terms.**

A client looks at two things:

1. **When to start looking**: below what signal level does it scan for alternatives (the roam trigger)?
2. **Where to go**: how much better must a candidate be before it moves (the roam delta)?

A high trigger (say -65 dBm) means moving early and often. A low one (say -80 dBm) means holding on as long as possible. A large delta stops a client flapping between two similar APs, but also makes it slow to move when a better AP is available.

### By operating system

| | Roam trigger | Candidate must be | Published? |
|---|---|---|---|
| iPhone, iPad | -70 dBm | 8 dB stronger while sending data, 12 dB while idle | yes, by Apple |
| Mac | -75 dBm | 12 dB stronger | yes, by Apple |
| Android | decided by chipset firmware | varies by vendor and driver | mostly not |
| Windows laptops | decided by the Wi-Fi driver | partly adjustable in driver settings | mostly not |

Only Apple publishes numbers, which is why network designs treat the iPhone's behaviour as a de facto reference.

### The sticky client in numbers

An iPhone sitting at -75 dBm needs a candidate at -67 dBm or better (8 dB, while sending data). A Mac needs -63 dBm or better. So **a Mac moves later than an iPhone.** If you designed cell edges at -67 dBm and Macs keep clinging to distant APs, the 12 dB rule is the likely reason.

### What you can do

- **Windows laptop**: in Device Manager, Network adapters, your Wi-Fi adapter, Advanced tab, look for something like "Roaming Aggressiveness" and raise it one step. Intel's runs from 1 (lowest) to 5 (highest), default 3.
- **Phone**: there is no setting. Turning Wi-Fi off and on makes it pick the best AP from scratch.
- **Network admin**: you cannot fix the clients, so help them decide well with **cell overlap and 802.11k/v**.

![Roam triggers and candidate rules by client](/images/roaming-clients-en.svg)

## Specialist notes

### iOS and macOS: the only published rules

From Apple's Platform Deployment document "Wi-Fi roaming support in Apple devices":

- **Trigger**: iOS/iPadOS -70 dBm, macOS -75 dBm. Only past that does the device scan for candidate BSSIDs in the same ESSID.
- **Candidate rule**: iOS needs **+8 dB** while transmitting data, **+12 dB** while idle. macOS needs **+12 dB**.
- **Scan scope**: every 2.4 and 5 GHz channel plus the 6 GHz PSCs. 6 GHz is also found through RNR in 2.4/5 GHz beacons.
- **802.11k**: the **first six** Neighbor Report entries set the order of channels to scan. Without 11k every channel must be scanned, which Apple says **can add several seconds**.
- **802.11v**: BTM information is consulted when the device needs to roam.
- **802.11r**: supported with PSK and 802.1X. Intel-based Macs do not support FT, though they can join FT networks.
- Candidates are also weighed by channel utilization, client count and signal, with a preference for newer generations (Wi-Fi 7 over 6) and wider channels.

The design consequence: **the trigger (-70) and the usual overlap target (-67) are only 3 dB apart.** With overlap at -67, an iPhone still waits until -70 before it even starts looking, so it stays on one AP longer than you might expect. Apple's document points this out too.

### Android: the decision mostly lives in firmware

The Android framework (`WifiNetworkSelector`) mostly decides **which network (SSID) to join**. Moving between BSSIDs within an SSID is, on most devices, **offloaded to the chipset firmware**. The framework passes configuration down, such as a BSSID blocklist, but often does not set the trigger itself.

So the rules **vary by chipset and vendor build.** Qualcomm driver configuration files (`WCNSS_qcom_cfg.ini` and similar), for example, carry entries like "start the neighbour lookup below this RSSI" (`gNeighborLookupThreshold`) and "a candidate must be this many dB better" (`RoamRssiDiff`). Vendors tune the values per product, so the same chip behaves differently in different phones.

Android 15 added an API for managed devices (device owner and similar) to set a roaming mode per SSID (`WifiManager#setPerSsidRoamingMode`: NONE / NORMAL / AGGRESSIVE). Ordinary apps cannot use it, but it matters for work devices such as warehouse scanners that need to move quickly.

**MLO is not roaming.** When a Wi-Fi 7 client moves traffic between the 2.4/5/6 GHz links of one AP MLD, the BSSID (link address) changes but the association, which is to the MLD, does not. Count roams by BSSID changes and MLO clients will show inflated roam counts. Airlens checks the MLD address and records these separately as **link switches**.

### Windows: driver advanced properties

On Windows, WLAN AutoConfig chooses the network and **the Wi-Fi driver and firmware** handle roaming within an SSID. The only knobs a user sees are the driver's advanced properties:

- Intel: **Roaming Aggressiveness** 1-5, default 3 (medium). Higher raises the trigger and scans more often.
- Realtek and others: some drivers have a similar "Roaming Sensitivity Level".

Neither publishes exact dBm values, so Windows clients have to be judged by **measurement**.

### "Roam time" means three different things

When someone says a roam "took N ms", first ask what was measured.

| Definition | Start -> end | Includes |
|---|---|---|
| (1) Radio handover | Auth (or Reassoc Req) to the new AP -> keys installed (EAPOL M4 / FT Reassoc Resp) | auth, association, key setup |
| (2) Data gap | last data frame via the old AP -> first data frame via the new AP | (1) + the tail of the scan, channel change |
| (3) Service gap | the outage an application sees (lost pings, a call breaking up) | (2) + wired learning, IP checks |

(1) can be short while (3) is long. A classic cause is the **wired switch's MAC table**. The client has moved to AP-B, but the switch still maps its MAC to AP-A's port, so downstream traffic goes to AP-A. That is why an AP sends a **Layer 2 Update frame** (an 802.2 XID broadcast with the client's MAC as source) onto the wire right after association, so switches learn quickly. hostapd sends one on association. Controller and tunnelled architectures do this differently, so if (3) is unusually long, look at the wired side first.

### How to measure

**1. AP logs (definition 1)** - the easiest. Run hostapd with `-t` (timestamps) at debug level and the new AP logs Authentication, Association and "pairwise key handshake completed" with times. With FT you see FT authentication messages and no 4-way log.

**2. Over-the-air capture (definitions 1 and 2)** - one monitor-mode adapter **per channel**, on the old and the new AP's channels, captured simultaneously and merged by timestamp. One adapter hopping channels will miss one side. A Wireshark filter:

```text
wlan.addr == <client MAC> && (wlan.fc.type_subtype in {0x0b 0x02 0x03} || eapol)
```

(0x0b Authentication, 0x02/0x03 Reassociation Request/Response)

**3. Ping gap (definition 3)** - ping the client at a short interval from a wired host and count missing sequence numbers while walking.

```bash
# on a wired Linux host (intervals under 200 ms need root)
sudo ping -i 0.01 -D <client IP> | tee roam.log
```

Missing sequence numbers times the interval is the service gap. Direction matters: measuring only **client -> wire** will not show the MAC table problem above. Phones may answer pings late in power save, so keep the screen on or the app in front while measuring.

**4. Client logs**

- Android: supplicant state changes. This is what Airlens uses.
- Windows: Event Viewer, `Microsoft-Windows-WLAN-AutoConfig/Operational`. `netsh wlan show wlanreport` builds an HTML report of connections and roams.
- macOS: `sudo wdutil info` for the current state, and the system log for the Wi-Fi subsystem's roam records.

### Airlens measurement: 1.8 s to connect, 76 ms to roam

Airlens times roams from the supplicant state changes Android reports, which is close to definition (1). On a Galaxy Z Fold4 (Android 16) the two paths were far apart:

```text
cold connect  ASSOCIATING -> ASSOCIATED -> FOUR_WAY_HANDSHAKE ->
              GROUP_HANDSHAKE -> COMPLETED                     1,777 ms
real roam     ASSOCIATED -> COMPLETED                              76 ms
```

A `FOUR_WAY_HANDSHAKE` state during a roam means the key exchange ran from scratch (FULL) - exactly the step 802.11r in Part 2 exists to remove. So Airlens uses that one state to tell FAST from FULL. As Part 1 noted, frequency and RSSI are recorded after `COMPLETED`, once they settle.

The limit of this method is just as clear. Firmware-offloaded roaming does not report the scan and some other steps to the framework, so **scan time and wired learning are not in this number.** To judge call quality, look at the ping gap (method 3) as well.

## Closing

The first question with a roaming problem is not "what did the AP do wrong" but **"what does this client go by?"** iPhone has a published -70 dBm and 8/12 dB; Mac, -75 dBm and 12 dB. Android and Windows depend on the chipset, so measure them - and before you measure, decide **which roam time** you are measuring.

Next part builds on these rules to cover **cell design for good roaming**: overlap, transmit power, channel planning, and the traps in mesh systems.

> **Check it yourself in a minute — Airlens.** See how the Wi-Fi settings in this post look on the network you are on, the APs around you, and your own device (certificates, DNS) — all on one screen. What each check means is written up in [the Airlens security checks](/en/posts/airlens-security-report/).
>
> 📱 [Get Airlens on Google Play](https://play.google.com/store/apps/details?id=app.airlens) — the checks are **free**; exporting the result as a **PDF to keep or hand over is Pro** (one-time, about US$3.69).

### References

- Apple Platform Deployment, "Wi-Fi roaming support in Apple devices" (support.apple.com/guide/deployment/dep98f116c0f)
- Android Developers, `WifiManager#setPerSsidRoamingMode` (Android 15)
- Intel, Roaming Aggressiveness in the wireless adapter's advanced settings
- hostapd source: Layer 2 Update frame sent on association
- Airlens `RoamEvent`: FAST/FULL/reconnect/link-switch classification from supplicant states
