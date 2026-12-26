---
title: "Wi-Fi Roaming, Part 2 — 802.11k, v and r: Three Standards That Help the Client Decide"
date: 2026-12-20T12:00:00+09:00
draft: false
series: ["Wi-Fi Roaming"]
tags: ["Wi-Fi", "roaming", "802.11k", "802.11v", "802.11r", "Fast BSS Transition", "hostapd"]
description: "802.11k helps with where to look, 802.11v with where to go, 802.11r with how fast to get there. From the basic idea to the elements, action frames, status codes, hostapd configuration and the mixed-mode trap."
---

> The second post in the "Wi-Fi Roaming" series. [Part 1](/en/posts/wifi-roaming-1-basics/) said the **client decides** and the time goes to **scanning and authentication**. This part covers the standards that shorten both. **Basics** first, then **Specialist notes**.

## Basics: what each standard does

People lump them together as "k/v/r", but they do entirely different jobs.

| Standard | In one line | What it shortens |
|---|---|---|
| **802.11k** | "These APs are nearby" - hands the client a neighbour list | scan time |
| **802.11v** | "That AP would be better" - suggests where to go | bad choices, sticky clients |
| **802.11r** | "Authentication is already done" - fast reconnection | auth and key setup time |

As an analogy: 802.11k hands over a **map**, 802.11v **suggests a route**, and 802.11r is the **toll tag** that lets you through the booth without stopping. None of them takes the decision away from the client. It may ignore the map and turn down the suggestion.

![Which step of a roam 802.11k, v and r each shorten](/images/roaming-kvr-en.svg)

### Should you just turn them all on?

**k and v are safe to turn on in most networks.** A client that does not understand them ignores them.

**Be careful with r.** With 802.11r on, the AP advertises "fast transition is available" in its beacons, and some older clients **failed to connect at all** when they saw it - old printers, IoT devices, some laptop drivers. That is why home routers often ship with r off. The specialist notes below explain why.

### How to see whether your AP supports them

Look at the AP's beacon in a Wi-Fi analyzer. In Airlens, tap a network: the **Roaming support** block on the detail screen lists Neighbor Report (11k), BSS Transition (11v), Fast Transition (11r) and the Mobility Domain. Mesh systems usually have all three on; a single router usually has them off - and with only one AP there is nowhere to roam to anyway.

## Specialist notes

### 802.11k - Radio Resource Measurement

**Advertised in** the **RM Enabled Capabilities** element (Element ID 70) in beacons and probe responses: a 5-byte bitmap. The bits that matter for roaming:

- bit 1: Neighbor Report
- bits 4-6: Beacon Report (Passive / Active / Table)

**Neighbor Report exchange**: right after association, or when preparing to roam, the client asks with a Radio Measurement action frame (Category 5):

- Action 4: Neighbor Report Request (may carry an SSID subelement)
- Action 5: Neighbor Report Response - carrying several **Neighbor Report elements** (Element ID 52)

Each Neighbor Report element carries the neighbour's BSSID, a 4-byte **BSSID Information** field, Operating Class, Channel and PHY Type. The useful parts of BSSID Information:

| Bits | Field | Meaning |
|---|---|---|
| 0-1 | AP Reachability | 3 = pre-authentication possible |
| 2 | Security | same security as the current AP |
| 3 | Key Scope | same authenticator (keys can be shared) |
| 10 | Mobility Domain | same MDID as the current AP -> FT possible |
| 11/12 | High Throughput / VHT | HT / VHT support |

**How it shortens the scan**: the client scans only the channels in the report - three or four channels with neighbours instead of all 25 at 5 GHz. On 6 GHz the **RNR** from Part 1 plays a similar role, and because it rides in the beacon there is not even a request.

**Beacon Report** runs the other way: the AP asks the client to measure the beacons it hears (Radio Measurement Request, Measurement Type 5). The AP learns what the RF looks like from the client's side and uses that to choose BTM candidates, below.

**Field trap**: neighbour lists are usually **configured statically** or built by a controller. Move an AP or change a channel without updating the list and clients **scan the wrong channels** and miss the real neighbours. No 11k at all would be better.

### 802.11v - BSS Transition Management

**Advertised in** the Extended Capabilities element (Element ID 127), **bit 19 (BSS Transition)**. Both AP and client must set it for BTM.

**Frames**: WNM action frames (Category 10).

- Action 6: BTM Query - the client asks for a recommendation
- Action 7: BTM Request - the AP says "go here"
- Action 8: BTM Response - the client's answer

The **Request Mode** bits define what kind of request it is:

| Bit | Name | Meaning |
|---|---|---|
| 0 | Preferred Candidate List Included | a candidate list (Neighbor Report elements) is included |
| 1 | Abridged | treat APs not in the list as preference 0 |
| 2 | Disassociation Imminent | the AP is about to disassociate you |
| 3 | BSS Termination Included | this BSS is going away (maintenance etc.) |
| 4 | ESS Disassociation Imminent | leave the whole ESS |

With Disassociation Imminent set, the AP really does disassociate the client once the **Disassociation Timer** (in TBTTs) runs out. It is not a suggestion but **an announced eviction**. With it clear, it is purely a suggestion.

Each Neighbor Report in the candidate list carries a **BSS Transition Candidate Preference** subelement (Subelement 3), 0-255, higher is preferred.

The **BTM Response status code** is the value you will look at most when debugging in the field:

| Code | Meaning |
|---|---|
| 0 | Accept - will move (Target BSSID included) |
| 1 | Reject - unspecified |
| 2 | Reject - insufficient beacons heard from candidates |
| 3 | Reject - insufficient capacity |
| 4 | Reject - BSS termination undesired |
| 5 | Reject - delay requested (BSS Termination Delay included) |
| 6 | Reject - here is my own candidate list |
| 7 | Reject - no suitable candidates |
| 8 | Reject - leaving the ESS |

**Accept does not mean it moved.** Some clients send 0 and stay put. When you validate BTM, look for **an actual reassociation**, not the response code.

Most **band steering and load balancing** is built on BTM. It is more standard, and has fewer side effects, than the "withhold probe responses" trick in Part 1.

### 802.11r - Fast BSS Transition (FT)

**Advertised by** two elements and an AKM:

- **Mobility Domain element** (MDE, Element ID 54): a 2-byte **MDID** and FT Capability (bit 0: FT over DS; bit 1: Resource Request Protocol). FT works only between APs with the same MDID.
- **Fast BSS Transition element** (FTE, Element ID 55): MIC, ANonce, SNonce and the R0KH-ID and R1KH-ID subelements. Carried in the authentication and reassociation frames.
- **AKM in the RSN element**: FT-802.1X (3), FT-PSK (4), FT-SAE (9), FT-802.1X-SHA384 (13).

**The key hierarchy** is the heart of it. A normal roam derives the PTK from one PMK with a fresh 4-way handshake every time. FT splits the PMK one level further:

- **PMK-R0**: per mobility domain, held by the R0KH (usually the first AP or the controller).
- **PMK-R1**: derived separately for each AP (R1KH).
- **PTK**: from PMK-R1 and the two nonces.

So moving to a new AP has **no 4-way handshake**. The nonce exchange and MIC checks finish **inside the Authentication (FT, Algorithm 2) and Reassociation frames**: four frames for authentication, association and key installation. With 802.1X, the RADIUS round trips happen only once, on the first association.

**Over-the-Air vs Over-the-DS**

- Over-the-Air: the client exchanges FT Authentication directly with the new AP. Most deployments use this.
- Over-the-DS: the client sends an FT Action frame (Category 6) to its **current** AP, which forwards it over the wire to the new one. It can prepare while the new AP is still weak, but interoperability problems mean it is often turned off.

**How does the new AP get PMK-R1?** This is where real deployments break most often. With a controller, the controller handles it. With standalone APs you configure R0KH/R1KH lists and shared keys. For PSK, hostapd's `ft_psk_generate_local=1` makes **each AP derive PMK-R1 from the PSK itself**, so no key transfer is needed.

### The mixed-mode trap: why r broke legacy clients

To use FT and still admit older clients, an AP advertises two AKMs (`WPA-PSK FT-PSK`). By the standard, a client ignores an AKM it does not know. But some old drivers **failed to parse the beacon when the RSN element contained an unknown AKM or an MDE was present**, and either did not see the SSID or failed to connect.

Three ways out:

1. A separate FT-only SSID (for voice handsets).
2. Turn on mixed mode once you know there are no legacy clients.
3. Advertise FT only to known clients, as some vendors' "adaptive 11r" does.

WPA3 improved things. Most current clients support FT-SAE, and drivers were cleaned up to meet WPA3 certification.

### hostapd example

```ini
# 802.11k
rrm_neighbor_report=1
rrm_beacon_report=1

# 802.11v
bss_transition=1

# 802.11r (PSK, several standalone APs)
wpa_key_mgmt=WPA-PSK FT-PSK
ieee80211r=1
mobility_domain=a1b2          # identical on every AP in the ESS
ft_over_ds=0                  # over-the-air only
ft_psk_generate_local=1       # derive PMK-R1 locally from the PSK; no R0KH/R1KH needed
nas_identifier=ap1.example    # different on each AP
```

hostapd alone does not build the neighbour list. Add entries with `hostapd_cli set_neighbor <BSSID> ssid=... nr=<hex>`, or on OpenWrt let a daemon such as `usteer` or `dawn` exchange information between APs and fill it in.

### Validation checklist

- Do the beacons actually show **RM Enabled Capabilities, Extended Capabilities bit 19 and the MDE**? Configured is not the same as on.
- Is the **MDID identical on every AP**? One mismatch and roams to that AP are full re-authentications.
- In a capture, does the exchange with the new AP end with **Auth (FT) -> Reassoc** in four frames, or does an EAPOL 4-way follow?
- Validate BTM by **actual reassociation**, not the response code.

Airlens's roaming log splits FAST from FULL by whether a 4-way handshake was seen. When **both APs advertise 802.11r and share a mobility domain** and a full re-authentication happens anyway, it calls out separately that fast transition is offered and not used. Check then that over-the-DS / over-the-air settings match across APs, and that the authentication server is not forcing full re-authentication.

## Closing

k helps with **where to look**, v with **where to go**, r with **how fast to get there**. The client still makes the decision in all three, which is why **checking** they work matters more than switching them on.

Next part looks at the client side: what actually makes Android, iOS and Windows start a roam, and how to measure roaming time yourself.

> **Check it yourself in a minute — Airlens.** See how the Wi-Fi settings in this post look on the network you are on, the APs around you, and your own device (certificates, DNS) — all on one screen. What each check means is written up in [the Airlens security checks](/en/posts/airlens-security-report/).
>
> 📱 [Get Airlens on Google Play](https://play.google.com/store/apps/details?id=app.airlens) — the checks are **free**; exporting the result as a **PDF to keep or hand over is Pro** (one-time, about US$3.69).

### References

- IEEE Std 802.11-2020: Neighbor Report, RM Enabled Capabilities, Mobility Domain and Fast BSS Transition elements; WNM BSS Transition Management frames; clause 13, Fast BSS transition
- hostapd.conf example file (`rrm_*`, `bss_transition`, `ieee80211r`, `ft_psk_generate_local`)
- Wi-Fi Alliance, Voice-Enterprise / Optimized Connectivity program overviews
