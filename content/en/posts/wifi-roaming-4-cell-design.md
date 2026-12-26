---
title: "Wi-Fi Roaming, Part 4 — Cell Design for Good Roaming: Overlap, Power, Channels and the Mesh Traps"
date: 2026-12-20T12:20:00+09:00
draft: false
series: ["Wi-Fi Roaming"]
tags: ["Wi-Fi", "roaming", "cell design", "transmit power", "channel planning", "mesh", "EasyMesh"]
description: "Clients can only decide well if the APs are placed well. Working out cell overlap in numbers, matching AP power to the client, trimming cells with minimum data rates - and why roaming goes wrong in mesh Wi-Fi."
---

> The fourth post in the "Wi-Fi Roaming" series. [Part 3](/en/posts/wifi-roaming-3-clients/) showed that every client roams on different terms. You cannot fix the clients, so the network's job is to build **an environment in which they decide well**. **Basics** first, then **Specialist notes**.

## Basics: five principles of a network that roams well

### 1. Neighbouring APs need an overlap zone

A client only looks for the next AP once the current one has weakened. By then the next AP has to be strong enough to move to. With no zone where **both APs are usable**, the connection drops before the client finds somewhere to go.

The usual rule: **wherever you stand, the second-strongest AP should still be -67 dBm or better.** It is the long-standing figure for voice networks.

### 2. More power is not the answer

Turn an AP up to maximum because the signal looks weak and the cell grows, overlap becomes excessive, and **clients hold on to distant APs longer.** On top of that, the AP talks loudly and the phone talks quietly, so there is a zone where the phone hears the AP but the AP cannot hear the phone.

For roaming, **several APs at lower power** beat one loud one.

### 3. Turn 2.4 GHz down

2.4 GHz travels far and has only three channels. With 2.4 GHz at full power on every AP, clients latch on to a distant AP's 2.4 GHz radio. **Run 2.4 GHz below 5 GHz power, or switch it off on some APs.**

### 4. Identical settings on every AP

If SSID, password, security mode (WPA2/WPA3), PMF or 802.11r settings differ on any AP, clients re-authenticate from scratch when they roam there, or see it as a different network. Keep one SSID on one VLAN and subnet.

### 5. Put mesh nodes in the middle

A mesh node too far from the router has a weak link back to it (the backhaul) and is slow. Too close and its cell almost duplicates the router's. The right spot is **halfway between where the router's signal starts to fade and where you need coverage.** Most mesh apps rate node placement as good/fair/poor; follow them.

![Where an iPhone and a Mac roam when walking between two APs](/images/roaming-cells-en.svg)

## Specialist notes

### Working out the overlap

Take a simple model and lay Part 3's client rules over it. Assumptions:

- -30 dBm at 1 m, path-loss exponent 3.5 (an office with walls): RSSI(d) = -30 - 35·log₁₀(d)
- AP-A and AP-B 20 m apart, same power

In this model -65 dBm is at 10 m, -67 at 11.4 m, -70 at 13.9 m and -75 at 19.3 m.

- **Overlap check**: at the midpoint (10 m from each) both APs are -65 dBm. For the second AP to be -67 or better everywhere, spacing must be 22.8 m or less. 20 m passes.
- **iPhone**: starts scanning at 13.9 m, where A reaches -70. B is 6.1 m away at -57.5 dBm, 12.5 dB stronger - past the 8 dB rule. **It moves about 4 m past the midpoint.**
- **Mac**: does not scan until A reaches -75 at 19.3 m. **It moves only when it is right under AP-B, 0.7 m short of it.**

Real spaces have different losses through each wall, and clients weigh other things such as channel utilization. Still, the calculation makes two things plain. Even with cells designed to -67, **clients do not move at the midpoint.** And clients with a low trigger (Macs, many laptops) move only **when they have nearly reached the next AP**. Stretch the spacing to save APs and low-trigger clients lose quality before they ever move.

### Match AP power to the client

A link runs both ways: AP power sets the downlink, client power the uplink. A smartphone's 5 GHz transmit power is typically in the mid-teens of dBm, often below the AP's. Run the AP at 23 dBm and at the cell edge:

- the RSSI the client sees is still fine, so it never crosses its roam trigger;
- the client's signal at the AP is 6-10 dB weaker: uplink retries, low MCS, dropouts.

The result is the classic sticky-client symptom: **"good signal, doesn't work."** Bringing 5 GHz AP power closer to client levels (often around 14-17 dBm) brings the cell edge the client perceives closer to the real quality edge. At 6 GHz, indoor low-power (LPI) rules cap power by PSD, so wider channels get more total power but the same energy per hertz.

### Trim cells with minimum data rates

Beacons and probe responses go out at **the lowest basic rate**. With 1 Mbps (802.11b) enabled, beacons carry a long way and distant clients see the AP as a candidate. Beacons also consume a lot of airtime.

Raising the minimum basic rate to 12 or 24 Mbps:

- shrinks the range at which beacons are heard, so **distant APs drop out of the candidate list**;
- cuts the airtime used by beacons and management frames;
- locks out 802.11b-only clients (rare now).

hostapd takes rates in units of 100 kbps:

```ini
# 5 GHz: drop 6 and 9 Mbps, 12 and 24 as basic rates
supported_rates=120 180 240 360 480 540
basic_rates=120 240
```

It pushes in the same direction as lowering power, but changes only **the cell as seen through beacons**, not the data link. Go too far (36 Mbps and up) and management frames fail at the cell edge, making connections less stable rather than more.

### Channel planning

- **5 GHz width**: in a dense office, 20 or 40 MHz. 80 MHz leaves few channels to reuse and raises co-channel interference. A home with two or three APs can run 80 MHz.
- **DFS**: DFS channels add capacity, but as Part 1 showed clients may not probe first there, so **scans are slower**, and a radar detection moves the AP. For voice-first networks, decide deliberately whether to use them. Usable channels follow each country's rules.
- **Neighbouring APs on different channels; same-channel APs as far apart as possible.** Same-channel APs wait for each other wherever they can hear each other (CCA).
- **6 GHz**: put the 6 GHz radio **on the same AP** as 5 GHz so the RNR in 5 GHz beacons advertises it. A 6 GHz-only AP is hard for clients to find. At the same power 6 GHz loses a few dB more than 5 GHz, so its cells are a little smaller, and a layout designed for 5 GHz can leave 6 GHz overlap short.

### What Wi-Fi 7 MLO changes, and what it does not

An MLO client moving between one AP's 2.4/5/6 GHz links is not roaming (Part 3), so **band changes within an AP** become much smoother. But **moving between APs** is still a roam, and the client re-associates per MLD. That is why 802.11bn (Wi-Fi 8), the generation after 802.11be, targets seamless movement between APs. For designs today, MLO leaves the AP-to-AP overlap rule unchanged.

### Why roaming goes wrong in mesh

1. **When backhaul shares the client radio**, throughput roughly halves per hop, because one 5 GHz channel carries both backhaul and clients. Tri-band products with a dedicated backhaul radio, or wired backhaul, do better.
2. **All nodes share one channel.** Wireless backhaul requires nodes on the same channel, so however many nodes there are, 5 GHz is effectively one shared channel.
3. **Clients cannot see backhaul quality.** To a client the strongest node is the best one, but if that node's backhaul is weak, the signal is good and throughput is poor. So mesh systems move clients themselves with 802.11v BTM or association rejection, with the side effects described in Part 1.
4. **Mixing vendors.** Mesh systems from different vendors do not combine. Wi-Fi Alliance **EasyMesh** standardises this (a controller-agent architecture on top of IEEE 1905.1), but real mixed-vendor deployments are still limited.

### Validation: map the second AP, not the strongest

Coverage checks usually map the strongest AP. Roaming needs a map of **the second-strongest AP** (secondary coverage). Anywhere below -67 on that map is a roaming hole.

Checklist for a walk:

- Record the connected BSSID and RSSI every second. This is what the Airlens walk test does.
- Look at **the RSSI just before each roam**. If clients only move below -75, cells are too far apart or too loud.
- If, standing still, you see **another AP on the same SSID at least 10 dB stronger** than the connected one, that is a sticky client. The one-click diagnosis in the upcoming Airlens 2.2.0 calls this out when the link is weaker than -65 dBm.
- If 5/6 GHz is heard at -67 or better while the client sits on 2.4 GHz, 2.4 GHz is too loud. That is a diagnosis item too.
- Check whether roams are FAST or FULL (Parts 2 and 3).

## Closing

The client makes the roaming decision, but **cell design supplies what it decides with.** Generous overlap at -67, AP power matched to the client, beacon cells trimmed with minimum rates, 2.4 GHz turned down, identical settings on every AP - and look at the second AP, not the strongest.

The next and final part covers security during roaming: what gaps fast transition and PMK caching open for an attacker, FT-related vulnerabilities, and the defences.

> **Check it yourself in a minute — Airlens.** See how the Wi-Fi settings in this post look on the network you are on, the APs around you, and your own device (certificates, DNS) — all on one screen. What each check means is written up in [the Airlens security checks](/en/posts/airlens-security-report/).
>
> 📱 [Get Airlens on Google Play](https://play.google.com/store/apps/details?id=app.airlens) — the checks are **free**; exporting the result as a **PDF to keep or hand over is Pro** (one-time, about US$3.69).

### References

- Apple Platform Deployment, "Wi-Fi roaming support in Apple devices" (triggers and candidate rules)
- Cisco, Voice over WLAN design guide (-67 dBm cell edge and cell overlap)
- hostapd.conf example file (`supported_rates`, `basic_rates`)
- Wi-Fi Alliance, Wi-Fi EasyMesh overview
- Airlens 2.2.0 one-click diagnosis rules (upcoming): stronger same-SSID AP (A2), stuck on 2.4 GHz (A3)
