---
title: "Wi-Fi 7 MLO 3 — Which Link Gets the Frame: TID-to-Link Mapping, EMLSR Switching Cost, Link Reconfiguration"
date: 2026-12-20T13:00:00+09:00
draft: false
series: ["Wi-Fi 7 MLO"]
tags: ["Wi-Fi 7", "802.11be", "MLO", "TTLM", "EMLSR", "power save", "critical update"]
description: "The standard doesn't decide which link a frame goes on. TID-to-Link Mapping builds the fence and each vendor's scheduler decides inside it. The time an EMLSR client spends switching links, per-link power save and traffic indication, and the procedures for disabling or changing a link."
---

> This is the third post in the "Wi-Fi 7 MLO" series. [Part 1](/en/posts/wifi7-mlo-1-structure/) found the links and [Part 2](/en/posts/wifi7-mlo-2-setup-keys/) bundled them in one association. This one is about **how traffic actually flows** over those links.

## Basics: picking a link is down to the router's and the client's skill

Once connected with MLO, something has to decide every time whether data goes on 2.4, 5 or 6 GHz. The standard **doesn't specify how**. Each vendor builds its own, which is why two Wi-Fi 7 products can feel different.

Broadly it works like this:

- The quiet, fast link (usually 6 GHz or 5 GHz) carries most traffic.
- When that link is busy or the signal weakens, traffic goes over another.
- A phone usually uses only one link at any moment (EMLSR, Part 1), and every link change costs a very short preparation time.

### Matching it to what you notice

- **Games and video calls don't stutter**: this is MLO's main benefit. If one link is momentarily blocked, another takes over.
- **Speed test numbers don't change**: normal if the phone is EMLSR, since it uses one link at a time.
- **Battery**: clients can put unused links to sleep. Listening on several links with EMLSR can cost more power than a single link, though, so vendors tune it, for example dropping to one link when the screen is off.

![How an EMLSR client switches links, and TID-to-Link Mapping](/images/mlo-traffic-en.svg)

## Specialist notes

### Default mapping: every TID on every link

Right after association the default is **all TIDs (0–7) mapped to all accepted links, in both directions**. Which link each MPDU goes on within that is up to the transmitter's scheduler. Since sequence numbers, PN and Block Ack are MLD-level (Part 2), the scheduler can send an MPDU from the queue **on whichever link wins the channel first**. That is the core mechanism behind MLO's latency gains.

Common scheduler strategies:

- **First-available**: run a separate backoff on each link and send on the one that gets a TXOP first. Good for latency.
- **Load-balancing**: split by weights from per-link MCS and airtime use. Good for aggregate throughput on STR devices.
- **Fixed preference**: prefer 6 GHz, fall back to another link only on failure or congestion. Simple and power-friendly.

Since the standard is silent, **the quality of the AP scheduler is a product differentiator**. Grouping MPDUs for the same link into one A-MPDU is efficient, so scattering them too finely can actually lower throughput.

### TID-to-Link Mapping (TTLM): building the fence

TTLM restricts which TIDs may be sent on which links. There are two kinds.

| Kind | How | Used for |
|---|---|---|
| **Negotiated** | client and AP agree via TID-To-Link Mapping Request/Response action frames | policies like voice (TID 6/7) on 6 GHz only, backup traffic on 2.4 GHz only |
| **Advertised** | the AP announces it to all clients in the beacon's TID-To-Link Mapping element, with a Mapping Switch Time and duration | the AP **temporarily disabling** a link (channel checks, power saving, moving load) |

- With advertised TTLM, a link with no TIDs mapped to it is effectively **disabled**: the association stays up, only traffic is pulled. It's the standard tool for resting a link without removing it.
- Support for negotiated TTLM is signalled by "TID-To-Link Mapping Negotiation Support" in MLD Capabilities. Clients that actually use negotiated TTLM are still rare; running on the default mapping is the norm.
- TTLM frames are robust action frames too. Without PMF, a forged TTLM can pin a client to a slow link.

### EMLSR: the switching cost in numbers

An EMLSR client normally listens on several links in a **low-capability listening state** (typically 1x1, able only to receive the initial control frame). A frame exchange on one link goes like this:

1. The AP wins a TXOP on that link.
2. The AP sends an **initial control frame** (an MU-RTS or BSRP trigger), followed by padding at least as long as the client's advertised **EMLSR Padding Delay** (one of 0, 32, 64, 128 or 256 µs).
3. During the padding the client moves all its radio chains to that link and answers with a CTS.
4. Data is exchanged at the client's full capability (e.g. 2x2).
5. After the exchange, the client spends the **EMLSR Transition Delay** (0–256 µs) going back to multi-link listening. The AP doesn't start a new exchange with it during that time.

When the client starts an uplink, it picks a link and backs off itself, usually opening with a short frame such as an RTS.

Do the arithmetic: 128 µs padding plus 128 µs transition gets added to each frame exchange. Negligible for long, large A-MPDUs, but significant for **traffic with frequent small packets (games, the small uplink packets of VoIP)**. Entering and leaving EMLSR mode itself is signalled by the client with an **EML Operating Mode Notification** frame, which is how clients drop out of EMLSR to a single link in states like screen-off.

### Power save per link, indication per MLD

- Each affiliated STA has a **per-link power state**. A client can keep one link awake and doze the rest.
- If the AP MLD has frames buffered for the client, it has to say so in the beacons of the awake link. Beacons therefore carry a **Multi-Link Traffic Indication element**, a per-link bitmap saying "this AID has data waiting on these links".
- The client then wakes those links, or, if TTLM allows, collects the data over the link that's already awake.
- Other power-save features such as TWT are negotiated per link (there is also a way to apply them across links).

Power-save bugs show up as "with MLO on, push notifications arrive late while idle". The cause is usually Multi-Link Traffic Indication handling, or TIDs mapped only to dozing links.

### Critical update: telling a sleeping link about changes

Suppose a client keeps only link A awake, and link B changes channel (CSA) or its EDCA parameters. The client doesn't hear B's beacons, so it doesn't know. Hence the **critical update** rules:

- When a critical parameter of its link changes (CSA, eCSA, Quiet, EDCA, operation element changes and so on), each affiliated AP increments its **BSS Parameters Change Count**.
- **Beacons on the other links** of the same MLD set the **Critical Update Flag** in Capability Information, and the RNR entry for that link carries the new count.
- From the awake link's beacon alone the client learns "something changed on another link", then receives that link's beacon or re-fetches its profile with an ML probe.

A common AP bug is changing the parameter without bumping the count. Clients keep contending with stale EDCA, or miss the CSA and lose beacons on that link.

### Link reconfiguration: removing and adding links

- **Removing a link**: the AP MLD puts a **Reconfiguration Multi-Link element** in its beacons announcing "Link ID X removed in N TBTTs" (the AP Removal Timer). Clients move traffic off that link and drop it; the association as a whole stays.
- **Adding a link**: procedures to add a link to an already-associated client were strengthened after base 11be. Support varies by device and certification generation (e.g. Wi-Fi 7 Release 2), so confirm both sides support it before testing.
- Disabling (TTLM) and removal (reconfiguration) are different: **temporary → TTLM, permanent → reconfiguration**. Which one is used when DFS radar forces the 5 GHz link off its channel depends on the implementation.

### Throughput expectations

| AP | Client | Expectation |
|---|---|---|
| STR | STR (e.g. laptop on 5+6 GHz) | approaches the sum of both links; how close depends on scheduler quality |
| STR | EMLSR (most phones) | peak throughput about that of the best single link; the gain is a smaller latency tail (p99) |
| STR | single link (legacy, or MLO off) | same as earlier Wi-Fi |

So if you evaluate MLO **by average throughput alone, an EMLSR client's gain is nearly invisible**. Measure the latency distribution (p50/p99) on a busy channel, and recovery when one link is hit by interference. The next post covers how.

### Checklist

- [ ] Under the default mapping, does real traffic flow on each link per client (per-link TX counters)?
- [ ] When a link is disabled and re-enabled with advertised TTLM, does the association survive and traffic return?
- [ ] For EMLSR clients, is the padding after the initial control frame at least the client's advertised value?
- [ ] Have you measured EMLSR switching overhead on small-packet traffic (versus single link)?
- [ ] When the client has only one link awake, does Multi-Link Traffic Indication announce traffic buffered for the other links?
- [ ] Do BSS Parameters Change Count and the Critical Update Flag move together on CSA and EDCA changes?
- [ ] After a link is removed (reconfiguration), does the client keep working on the remaining links?

## Wrapping up

MLO traffic flow is easiest to read in three layers: **TTLM builds the fence**, **the scheduler picks a link inside it**, and the client's **radio architecture (switching cost, if EMLSR)** caps the real benefit. Links tell each other about changes through critical updates, and when needed they rest under TTLM or leave through reconfiguration.

The last post is about **seeing all this for yourself**: capturing several links at once, tying them together by MLD address, narrowing common faults from symptom to cause, plus a security review.

> **Check it yourself in a minute — Airlens.** See how the Wi-Fi settings in this post look on the network you are on, the APs around you, and your own device (certificates, DNS) — all on one screen. What each check means is written up in [the Airlens security checks](/en/posts/airlens-security-report/).
>
> 📱 [Get Airlens on Google Play](https://play.google.com/store/apps/details?id=app.airlens) — the checks are **free**; exporting the result as a **PDF to keep or hand over is Pro** (one-time, about US$3.69).

### References

- IEEE 802.11be-2024 (TID-to-Link Mapping, EMLSR/EMLMR operation and Padding/Transition Delay, Multi-Link Traffic Indication, critical update, ML reconfiguration)
- IEEE 802.11ax-2021 (MU-RTS and BSRP trigger frames, TWT)
- Wi-Fi Alliance, Wi-Fi CERTIFIED 7 overview material
