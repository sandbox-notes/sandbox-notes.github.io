---
title: "Wi-Fi Roaming, Part 1 — The Client Decides, Not the AP"
date: 2026-12-18T08:10:00+09:00
draft: false
series: ["Wi-Fi Roaming"]
tags: ["Wi-Fi", "roaming", "802.11", "4-way handshake", "sticky client", "AP"]
description: "How Wi-Fi roaming works, from the basics to a specialist's breakdown of one roam frame by frame and millisecond by millisecond. Why does a phone stay on a distant AP when one is right next to it?"
---

> The first post in the "Wi-Fi Roaming" series. Each part has a **Basics** section anyone can read and a **Specialist notes** section for people who build and test access points. Read either half on its own.

## Basics: what roaming is

With two or more APs, at home or at work, the same network name (SSID) is broadcast from several places. As you walk, your phone moves away from the AP it is on and closer to another. **Moving the connection to another AP within the same network** is roaming.

Two things are often confused with it:

- **Switching to a Wi-Fi network with a different name** is not roaming. That is a different network: the IP address changes, and a call or download in progress breaks.
- **Mesh Wi-Fi** is, to the client, just several APs. "Mesh" means the APs are linked to each other wirelessly; roaming works the same way.

### The client decides

The single most important fact about roaming: **the phone (the client) decides when to move and where to.** The AP does not.

An AP can do only two things:

1. **Suggest**: tell the client another AP would be better (802.11v, next part). The client may ignore it.
2. **Evict**: drop the connection. The client then has to find somewhere to connect. With nowhere better nearby, it may simply rejoin the same AP.

That is why "I changed every AP setting and the phone still will not move" happens.

### What makes a client start roaming

Roughly, a client starts looking for another AP when:

- the current AP's signal **falls below a threshold** - the roam trigger;
- **link quality degrades**: missed beacons, more retries, lower rates;
- the AP **suggests a move**.

Trigger values differ by vendor and chipset and are often unpublished. Apple documents the roam trigger for iOS devices as -70 dBm.

### The four steps of a roam

1. **Find candidates**: scan for APs with the same SSID.
2. **Choose**: pick one with a clearly better signal.
3. **Reconnect**: authenticate with the new AP and derive fresh encryption keys.
4. **Resume**: carry on with the traffic that was interrupted.

Steps 1 and 3 take most of the time. When people say roaming is "slow", they almost always mean those two.

### "There is an AP right here - why is it on the far one?" - the sticky client

A phone that stays on a distant AP while standing next to another is a **sticky client**. From the client's side, the current signal is still above its trigger, so there is no reason to move - and clients avoid moving when they can, because moving interrupts traffic.

The quick fix is to turn Wi-Fi off and on: the client chooses from scratch and joins the strongest AP. The real fix is AP placement and configuration, which comes later in this series.

![One roam broken down frame by frame](/images/roaming-timeline-en.svg)

## Specialist notes: one roam, frame by frame

### The frame sequence

A WPA2/WPA3-Personal roam without fast transition (FT) exchanges these frames with the new AP:

| Step | Frames | Count | Notes |
|---|---|---|---|
| Scan | Probe Request / Response | per channel | skipped if the client scanned ahead |
| Auth | Authentication (Open System) | 2 | SAE: Commit/Confirm, 4 frames |
| Reassoc | Reassociation Request / Response | 2 | |
| Keys | EAPOL-Key 4-way handshake | 4 | installs PTK and GTK |
| 802.1X | full EAP exchange | a few to dozens | Enterprise only, includes RADIUS round trips |

With WPA3-Personal (SAE), authentication carries SAE Commit/Confirm and elliptic-curve work. A matching PMK cache entry (PMKSA) can skip it, but on an AP the client has never visited it usually runs in full.

Enterprise (802.1X) adds the entire EAP exchange. EAP-TLS includes the certificate exchange and round trips to the RADIUS server, and can take hundreds of milliseconds. **In many sites with slow roaming, the cause is not the radio but those RADIUS round trips.**

### The time budget

For voice and video calls, the interruption during a roam is commonly targeted at **50 ms or less**. The radio frames in the table take a few milliseconds. The time goes to three places:

1. **Scanning**: the client visits channels one by one, sends probes and waits (dwell time). 5 GHz has many channels, and on **DFS channels a client may not probe first** because of radar rules - it has to wait to hear a beacon. Sites that mix in DFS channels scan longer.
2. **Finding 6 GHz**: 6 GHz restricts blind active scanning. Clients look only at PSCs (Preferred Scanning Channels) or go straight to where the **RNR** (Reduced Neighbor Report) in 2.4/5 GHz beacons points. Without RNR, a client finds 6 GHz APs late or not at all.
3. **Authentication**: the SAE work or RADIUS round trips above.

The standards that speed up roaming aim at exactly these points. **802.11k** cuts the scan; **802.11r** cuts authentication and key setup. That is the next part.

### Measurement traps

Two traps I hit on Android while building Airlens's roaming log:

- **The frequency updates late.** On a 2.4 GHz to 6 GHz roam, when the `COMPLETED` state arrived, `WifiInfo` still reported 2437 MHz; it read 7055 MHz about 20 ms later. Take the value at `COMPLETED` and **you record the band you just left.**
- **RSSI takes time to settle too.** A link read as -35 dBm at `COMPLETED` was -58 dBm once settled. Judge "it moved to a good AP" from one reading right after the roam and you will be wrong.

So Airlens records the values after the link settles, and classifies a roam as a full re-authentication (FULL) or a fast transition (FAST) by whether a 4-way handshake was seen.

### The AP's blunt instruments, and their side effects

- **Minimum RSSI (client eviction)**: the AP drops clients below a signal threshold. It helps with sticky clients, but **where there is no other AP to go to, it is just a disconnection**. Never use it at the edge of coverage.
- **Withholding probe responses (band steering)**: answering 2.4 GHz probes late or not at all to push clients to 5 GHz. It is not standard behaviour, and some clients simply take longer to connect.
- **Rejecting association**: refusing a client to push it to another AP. Use with the same caution.

All of these **work against the rule that the client decides**, which is why they have side effects. Start with suggestions (802.11k/v) and cell design.

### Design checklist

- Place APs so that where cells overlap the signal is still **-67 dBm or better**, a common voice-grade figure. Without overlap, the connection drops before the client finds somewhere to go.
- Keep **SSID, security mode and PMF settings identical** on every AP. One difference and the client treats that AP as a different network, or re-authenticates from scratch on every roam.
- Put one SSID on **one VLAN and subnet**. A subnet change means a new DHCP lease and a new IP address.
- Run 2.4 GHz at lower power than 5 GHz. A loud 2.4 GHz cell pulls clients onto a distant 2.4 GHz AP.

## Closing

Roaming looks like "the AP hands the client over", but in reality **the client decides on its own and moves**. To fix a roaming problem, start with what the client looks at when it decides.

Next part: the three standards that help it decide, **802.11k, v and r** - which elements carry them in the beacon, and their frames and status codes.

> **Check it yourself in a minute — Airlens.** See how the Wi-Fi settings in this post look on the network you are on, the APs around you, and your own device (certificates, DNS) — all on one screen. What each check means is written up in [the Airlens security checks](/en/posts/airlens-security-report/).
>
> 📱 [Get Airlens on Google Play](https://play.google.com/store/apps/details?id=app.airlens) — the checks are **free**; exporting the result as a **PDF to keep or hand over is Pro** (one-time, about US$3.69).

### References

- IEEE Std 802.11-2020 (11.3 STA authentication and association; 12.7 Keys and key distribution)
- Apple Platform Deployment, "Wi-Fi roaming support in Apple devices"
- Airlens roaming log (`RoamEvent`): settled frequency and RSSI, FULL/FAST by observed 4-way handshake
