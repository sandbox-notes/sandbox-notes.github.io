---
title: "Wi-Fi 7 MLO 2 — Bundling Three Links in One Association: ML Setup and MLD-Level Keys"
date: 2026-12-20T12:50:00+09:00
draft: false
series: ["Wi-Fi 7 MLO"]
tags: ["Wi-Fi 7", "802.11be", "MLO", "4-way handshake", "WPA3", "SAE", "GCMP-256"]
description: "MLO association happens once, on one link, but it settles which links are accepted and what keys they use. Per-STA Profiles, a PTK derived from MLD addresses, GTK/IGTK/BIGTK per link, and why a frame can be retransmitted on another link without re-encryption."
---

> This is the second post in the "Wi-Fi 7 MLO" series. [Part 1](/en/posts/wifi7-mlo-1-structure/) covered how a client **discovers** an AP MLD's links. This one is about **bundling** them in a single association.

## Basics: associate once, get several links

An MLO client doesn't associate per link. **It sends one association request on one link and writes "I'd also like the other links" into it.** The router answers yes or no per link. Password checking and key setup also happen **once**.

That's why these things can happen:

- Only **two of three** links come up. The router refused one, or the client never asked for it.
- Only the 6 GHz link is missing. 6 GHz **requires WPA3 and protected management frames (PMF)**, so this is common on routers that leave the other bands on WPA2.

### What to set on the router

- For an SSID that will use MLO, set **every band to WPA3 (SAE)**. "WPA2/WPA3 mixed" may switch MLO off or leave some links out.
- Set **PMF to "required"**.
- If older devices only do WPA2, give them a **separate SSID**. This is the same advice as in [Part 5 of the roaming series](/en/posts/wifi-roaming-5-security/).

![MLO setup: negotiate on one link; keys split into MLD-level and per-link](/images/mlo-keys-en.svg)

## Specialist notes

### ML setup: Per-STA Profiles

Association happens on one link chosen by the client (often called the **setup link** or association link). The flow is the usual one: authentication (SAE etc.) → Association Request/Response → 4-way handshake. What's different is inside the frames.

The **Association Request** carries a Basic Multi-Link element:

- Common Info: **the non-AP MLD's MLD MAC address**, EML and MLD Capabilities
- one **Per-STA Profile** per additional link requested: Link ID, the **client's link address** for that link, and its capabilities on that link (HT/VHT/HE/EHT Capabilities etc.). Anything identical to the setup link is omitted using the inheritance rules from Part 1.

The **Association Response** has the same structure. Each link's Per-STA Profile carries its own **status code**, so some links can succeed while others are refused. The result for the setup link itself is the status code in the frame body; if the setup link is refused, the whole association fails.

When debugging, look in this order:

1. How many links did the client request (number of Per-STA Profiles in the Association Request)? **If it didn't ask, it isn't the AP's fault.**
2. The per-link status codes in the response. The reason for a refusal is there.
3. Do the client's link addresses on the accepted links actually show up in data frames?

### Authentication and the PMKSA use MLD addresses

SAE authentication frames also carry a Basic ML element announcing the **MLD MAC address**. The SAE exchange and the resulting **PMKSA are between the two MLD addresses**. It's the same PMKSA whichever link you authenticated on, so PMKSA caching works the next time even if a different link is used as the setup link.

### 4-way handshake: one PTK, group keys per link

The EAPOL-Key exchange happens once on the setup link. The key point is **which addresses go into key derivation**.

- The **PTK** is derived with AA = AP MLD address and SPA = non-AP MLD address. So there is **one link-independent PTK** used on every link.
- The messages carry MLO-specific KDEs.

| KDE | Message | Contents |
|---|---|---|
| MAC Address KDE | M1, M2 | each side's MLD address |
| MLO Link KDE | M2, M3 | Link ID and link address per link; on the M3 side, each link's **RSNE/RSNXE** |
| MLO GTK KDE | M3 | GTK per link (with Link ID) |
| MLO IGTK KDE | M3 | IGTK per link (PMF) |
| MLO BIGTK KDE | M3 | BIGTK per link (beacon protection) |

The fact that M3's MLO Link KDEs **carry each link's RSNE** matters. The client compares the security settings it saw for each link in beacons and probe responses before association with the values inside the key-protected M3. If an attacker forged another link's beacon to advertise weaker security, the mismatch breaks the association here. It's the existing RSNE validation (downgrade protection) **extended to every link**.

Group key updates (Group Key Handshake) likewise use MLO GTK/IGTK/BIGTK KDEs to **refresh the group keys of all links at once**.

### Why group keys are per link

Broadcast and multicast go out **separately on each link**, because each affiliated AP must also deliver the same frame to the legacy clients on its own channel. Legacy clients only know that link's GTK, so group keys have to differ per link.

As a result, an MLO client can receive the same broadcast as many times as it has links. When the AP MLD sends the same group frame on each link it uses **the same sequence number**, and the client MLD drops duplicates with it. In drivers missing this de-duplication you see mDNS and ARP passed up the stack two or three times.

### Unicast encryption uses MLD addresses: retransmit on another link as-is

This is the most elegant part of MLO. When an individually addressed frame is encrypted with CCMP/GCMP, **the AAD and nonce use MLD addresses instead of link addresses**.

- A1/A2 in the header on the air are link addresses (that link's BSSID and the client's link address).
- But because the MIC and nonce are computed from MLD addresses, **the same MPDU can be resent on another link without re-encrypting it.** Only the header addresses are swapped.
- With a single PTK, the PN (packet number) is **one space across all links**, and the receiver's replay counters are per MLD, not per link.

For the same reason **sequence numbers and Block Ack** are MLD-level. Each TID has one sequence number space across links, and an ADDBA negotiated once on one link applies to all links. The reorder buffer sits at the MLD level, so a TID's MPDUs can be spread over links and still be reassembled in order.

> Practical trap: when decrypting a capture, building the nonce from link addresses gives a MIC mismatch. The decryption tool has to know the MLD addresses of the MLO association (Part 4).

### Wi-Fi 7 and security requirements

The 6 GHz link has always allowed **only WPA3-Personal (SAE), Enhanced Open (OWE) and WPA3-Enterprise**, with PMF required. If security differs between an MLD's links, implementations break in different ways: 1) the client requests only some links, or 2) the AP disables MLO altogether. The practical answer is to give every link of the SSID the same AKM and the same PMF policy.

The Wi-Fi Alliance WPA3 specification requires the following of Wi-Fi 7 devices:

- **AKM 24 (SAE-EXT-KEY)**: an AKM that extends SAE to larger groups and the SHA-384 family. It can be advertised alongside the existing AKM 8 (SAE).
- support for the **GCMP-256** cipher suite
- **Beacon Protection**

For testing with hostapd, the shape is roughly:

```ini
wpa_key_mgmt=SAE SAE-EXT-KEY
rsn_pairwise=CCMP GCMP-256
ieee80211w=2
sae_pwe=2          # use H2E (required on 6 GHz)
beacon_prot=1
```

How the MLD itself is configured (which BSSes form one AP MLD) depends on the hostapd version and the driver, especially vendor drivers, so follow the examples in your tree.

### When a link goes down

Because the association is MLD-level, **Deauthentication/Disassociation tears down the whole MLD**: every link is released, whichever link the frame arrived on. On an MLO network without PMF, one forged deauth drops all three links at once. Removing just one link is a separate procedure (link reconfiguration, or disabling it with TID-to-Link Mapping, in Part 3).

### Checklist

- [ ] Does the client's Association Request contain as many Per-STA Profiles as expected?
- [ ] Are all per-link status codes in the Association Response successful? If refused, record the code.
- [ ] Are the RSNEs of all links identical (AKM, PMF, ciphers), and do the RSNEs in M3's MLO Link KDEs match the beacons?
- [ ] If a 6 GHz link is included, are SAE H2E and PMF-required configured?
- [ ] Does an AKM 24 + GCMP-256 association actually succeed with a Wi-Fi 7 client?
- [ ] After a group rekey, are broadcasts decrypted on **every** link (check for a bug that updates only one link)?
- [ ] Does the client filter duplicate broadcasts across links (ARP/mDNS received twice)?

## Wrapping up

MLO setup is "once, on one link", but that once settles **per-link acceptance**, the **MLD-level PTK, PN, sequence numbers and Block Ack**, and the **per-link GTK, IGTK and BIGTK**. One rule keeps it straight: unicast belongs to the MLD, and whatever is shared with legacy clients (group keys, beacons) belongs to the link.

The next post covers what happens on top of those bundled links: **which link traffic goes on, and how links are switched off and changed**, including the cost of EMLSR switching in numbers.

> **Check it yourself in a minute — Airlens.** See how the Wi-Fi settings in this post look on the network you are on, the APs around you, and your own device (certificates, DNS) — all on one screen. What each check means is written up in [the Airlens security checks](/en/posts/airlens-security-report/).
>
> 📱 [Get Airlens on Google Play](https://play.google.com/store/apps/details?id=app.airlens) — the checks are **free**; exporting the result as a **PDF to keep or hand over is Pro** (one-time, about US$3.69).

### References

- IEEE 802.11be-2024 (ML setup, Per-STA Profile, MLO KDEs, MLD-address-based AAD/nonce, duplicate filtering of group-addressed frames)
- IEEE 802.11-2020 (RSNA, 4-way handshake, PMF, beacon protection)
- Wi-Fi Alliance, WPA3 Specification (Wi-Fi 7 requirements: AKM 24, GCMP-256, beacon protection)
- hostapd.conf example file (`wpa_key_mgmt`, `rsn_pairwise`, `ieee80211w`, `sae_pwe`, `beacon_prot`)
