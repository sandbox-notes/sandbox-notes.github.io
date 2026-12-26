---
title: "Wi-Fi 7 MLO 1 — Three BSSIDs, One AP: MLD Structure and Link Discovery"
date: 2026-12-20T12:40:00+09:00
draft: false
series: ["Wi-Fi 7 MLO"]
tags: ["Wi-Fi 7", "802.11be", "MLO", "MLD", "EMLSR", "RNR", "AP"]
description: "MLO is usually summed up as 'using three bands at once', but underneath there are two layers of addresses, link discovery, and client radio architectures (STR, NSTR, EMLSR). What an AP MLD puts in its beacons, and how a client finds the other links, frame by frame."
---

> This is the first post in the "Wi-Fi 7 MLO" series. Like the [roaming series](/en/posts/wifi-roaming-1-basics/), each post has a **basics** half and a **specialist notes** half, but this series is written for people who work on APs and drivers, so the specialist notes are longer. The order is: 1) structure and discovery → 2) setup and keys → 3) traffic and link management → 4) measurement, debugging and security checks.

## Basics: MLO is "one connection, several roads"

Up to Wi-Fi 6, a client was attached to **one AP on one band** at a time. Even on a router that supported 2.4 GHz and 5 GHz, the client saw two APs that happened to share a name. Changing band meant disconnecting and reconnecting.

Wi-Fi 7's **MLO (Multi-Link Operation)** changes that. The router's 2.4/5/6 GHz radios are bundled into **one device (an MLD)**, and the client **connects once and picks among the bands like lanes (links)**.

- There is one connection and one IP address. Switching links doesn't drop anything.
- If one link is busy or hit by interference, traffic goes over another. **Latency spikes shrink.**
- If the client can transmit on several links at once, **throughput adds up too**. That depends on the client's radio design (below).

### "Three bands of combined speed" doesn't apply to most phones

Marketing describes MLO as "all three bands at once, speeds combined", but most Wi-Fi 7 phones today **move a single radio quickly between links (EMLSR)**. They listen on several links and exchange data on whichever one frees up first. The gain is **steadier latency**, not peak speed. Laptops and some high-end devices really do use 5 GHz and 6 GHz simultaneously.

### MLO is not roaming

Moving between MLO links happens **inside one router**. Moving to a different router is still roaming, exactly as in the [roaming series](/en/posts/wifi-roaming-1-basics/). Wi-Fi 7 doesn't make roaming go away.

### How to tell whether you're on MLO

- In **Airlens** (Android/Windows), tap an AP and the 2.4/5/6 GHz links sharing one MLD address appear as a single group. While connected, it also shows the link in use.
- Routers often have a separate "MLO" or "Multi-Link" setting. Some ship with it off.
- The client must support Wi-Fi 7 and MLO too, and some OS or driver versions won't use MLO.

![AP MLD structure: two layers of addresses and link discovery](/images/mlo-structure-en.svg)

## Specialist notes

### Terms: MLD, affiliated AP, link

802.11be splits a device into two layers.

| Layer | AP side | Client side | Address |
|---|---|---|---|
| MLD (upper) | AP MLD | non-AP MLD | one **MLD MAC address** |
| Link (lower) | affiliated AP (one per link) | affiliated STA (one per link) | one **link address** per link (the BSSID on the AP side) |

- An **AP MLD** has several affiliated APs. Each affiliated AP is also **an ordinary AP beaconing with its own BSSID on its own channel**, which is why a Wi-Fi 6 client that knows nothing about MLO simply joins one of them.
- Each affiliated AP has a **Link ID** (0–14) unique within the MLD.
- The **MLD MAC address** is what's visible above the MAC layer (at the MAC SAP). It's the client address that bridging, DHCP and ARP see. On the air, A1/A2 in most frames are **link addresses**. These "two layers of addresses" are half of MLO debugging.
- The AID is assigned once per MLD, so an AP MLD hands out AIDs that don't collide across its affiliated APs.

### What's in the beacon: the Basic Multi-Link element

Beacons and probe responses from an affiliated AP carry a **Basic Multi-Link element**. Its Common Info mainly holds:

- the **AP MLD MAC address**
- **Link ID info**: the link number of the affiliated AP that sent this beacon
- **BSS Parameters Change Count**: incremented whenever a critical parameter of this link changes (the critical update in Part 3)
- **Medium Synchronization Delay info**: the conservative channel-access rule NSTR/EMLSR clients use when returning to a link
- **EML Capabilities**: EMLSR/EMLMR support, padding and transition delay values
- **MLD Capabilities**: maximum number of simultaneous links, TID-to-Link Mapping negotiation support, and so on

The Basic ML element in a beacon usually carries **only the common info**. The full configuration of the other links (the complete Per-STA Profile) is too large to put in every beacon, so the client asks for it or gets it in the association response.

### The other links come from the RNR

If a client heard only a 5 GHz beacon, how does it learn about the 2.4 GHz and 6 GHz links? Through the **Reduced Neighbor Report (RNR)** element. RNR arrived with Wi-Fi 6E to advertise 6 GHz APs in 2.4/5 GHz beacons (out-of-band discovery), and 11be added **MLD parameters to the TBTT Information field**:

- **AP MLD ID**: which MLD this neighbor belongs to (0 for the same MLD)
- **Link ID**
- **BSS Parameters Change Count**
- the link's channel, BSSID and short SSID

So one beacon's Basic ML element plus its RNR is enough to say "this AP MLD has three links, on these channels with these BSSIDs". Airlens groups MLDs by combining exactly these two elements.

Finding a 6 GHz-only link without scanning 6 GHz directly also relies on the RNR. Passive scanning on 6 GHz is slow and broadcast probing is restricted, so in practice **the RNR in 2.4/5 GHz beacons is the main path to discovering the 6 GHz link**. A missing or wrong RNR shows up as "only the 6 GHz link never joins".

### When the full profile is needed: ML Probe Request

Before associating, a client may need the full capabilities of the other links (HT/VHT/HE/EHT Capabilities, security and so on). It sends a **Multi-Link Probe Request**: a probe request carrying the Probe Request variant of the Multi-Link element, asking for "the complete profile of links Y and Z of MLD ID X". The response's Basic ML element then carries a **Per-STA Profile** per link. Profiles are compressed with **inheritance** rules: elements identical to the reporting link are omitted and only differences are carried. Inheritance handling is where parsers most often go wrong.

### Client radio architectures: STR, NSTR, EMLSR, EMLMR

Real MLO performance depends on **how a client can handle its links concurrently**.

| Mode | Meaning | Typical devices | What you get |
|---|---|---|---|
| STR | can transmit on one link while receiving on another | APs, some laptops (5+6 GHz) | aggregated throughput + latency |
| NSTR | links too close (e.g. upper 5 GHz and lower 6 GHz) for simultaneous TX and RX | devices with tight filter margins | simultaneous TX or simultaneous RX, not mixed |
| EMLSR | listens on several links in a low-capability state, then moves all radio chains to the link that's addressed | most Wi-Fi 7 phones | grabs the first free link → steadier latency |
| EMLMR | like EMLSR but redistributes multiple radios between links | rare | concentrates spatial streams where needed |
| MLSR | one radio, one link at a time | low-end | link switching only (slower than EMLSR) |

- An AP serving an **NSTR link pair** must **align the end times** of the PPDUs it sends to that client, because the client's ACK on one link would ruin reception on the other.
- With **EMLSR**, after picking a link the AP first sends an **initial control frame** (usually an MU-RTS trigger), and the client gathers its radios during the padding that follows. That cost is the topic of Part 3.
- These capabilities are exchanged through the EML/MLD Capabilities in beacons and the client's association request. In other words, **"supports MLO" alone tells you nothing about performance.** Check the spec sheet for STR vs EMLSR first.

### Medium Synchronization Delay

An NSTR or EMLSR client **can't listen** on other links while it transmits on one. It has missed NAV information (who reserved the channel) on those links, so accessing the channel as usual the moment it comes back risks hidden-node collisions. For a period after returning (MediumSyncDelay) it therefore uses a **lower ED threshold and a limit on TXOP attempts**. The AP advertises the values in the Basic ML element. This is one reason EMLSR clients show long uplink latency tails in busy environments.

### Sharing the BSS with legacy clients

To a legacy client, an affiliated AP is an ordinary AP, so beacons grow: EHT Operation, Basic ML and RNR (with MLD parameters) go into every beacon, and three links means more RNR entries. The practical consequences:

- **Parsing bugs in old drivers**: unknown elements are supposed to be skipped, but implementations that overflowed on a large RNR or new elements did exist. If a particular old client stops seeing the network after MLO is enabled, suspect beacon size and element order first.
- **Beacon airtime**: the 2.4 GHz link sends beacons at a low basic rate, so every extra byte costs airtime on every beacon, multiplied by the number of SSIDs.

### Checklist

- [ ] Do all affiliated AP beacons carry the same AP MLD address, with no duplicate Link IDs?
- [ ] Does the RNR in 2.4/5 GHz beacons list the 6 GHz link with **MLD ID 0** and the correct channel and BSSID?
- [ ] Does the BSS Parameters Change Count actually increment on channel or EDCA changes?
- [ ] Do the padding and transition delay values in EML Capabilities match the chipset documentation?
- [ ] Do legacy (Wi-Fi 5/6) clients still connect after enabling MLO? Record beacon size and 2.4 GHz beacon airtime.
- [ ] Have you confirmed from the association request whether the target client is STR, NSTR or EMLSR?

## Wrapping up

The first step of MLO is **"how do you recognise the links of one device?"** An AP MLD keeps each link an ordinary AP, says "I'm link N of this MLD" in the Basic ML element, and advertises its sibling links in the RNR. The client reads that and, if needed, fetches full details with an ML probe.

And the client's radio architecture decides what MLO is worth: STR clients add throughput, EMLSR clients smooth latency. The next post covers **bundling those links in a single association**: per-link requests and keys at the MLD level.

> **Check it yourself in a minute — Airlens.** See how the Wi-Fi settings in this post look on the network you are on, the APs around you, and your own device (certificates, DNS) — all on one screen. What each check means is written up in [the Airlens security checks](/en/posts/airlens-security-report/).
>
> 📱 [Get Airlens on Google Play](https://play.google.com/store/apps/details?id=app.airlens) — the checks are **free**; exporting the result as a **PDF to keep or hand over is Pro** (one-time, about US$3.69).

### References

- IEEE 802.11be-2024 (multi-link operation, Basic Multi-Link element, MLD parameters in RNR, EMLSR/EMLMR, medium synchronization)
- IEEE 802.11ax-2021 (Reduced Neighbor Report, 6 GHz out-of-band discovery)
- Wi-Fi Alliance, Wi-Fi CERTIFIED 7 overview material
- Wireshark 802.11 dissector (EHT and Multi-Link element field names)
