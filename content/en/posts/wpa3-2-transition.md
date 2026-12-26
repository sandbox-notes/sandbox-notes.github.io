---
title: "WPA3 Deep Dive 2 — The Transition Mode Trap: Downgrades, Transition Disable, SAE-PK"
date: 2026-12-20T13:30:00+09:00
draft: false
series: ["WPA3 Deep Dive"]
tags: ["WPA3", "transition mode", "downgrade", "Transition Disable", "SAE-PK", "evil twin", "hostapd"]
description: "In transition mode, which accepts both WPA2 and WPA3, even a WPA3 client can be dragged down to WPA2. How the attack works, Transition Disable, which makes clients remember 'WPA3 only', and SAE-PK, which stops fake APs even where the password is on the wall."
---

> This is the second post in the "WPA3 Deep Dive" series. [Part 1](/en/posts/wpa3-1-sae/) showed how SAE stops capture-based guessing. This one covers the gaps outside SAE: **networks that mix WPA2 and WPA3**, and **fake APs run by people who know the password**.

## Basics: why "WPA2/WPA3 mixed" is the default, and what it costs

When you turn on WPA3 on a router there are usually two choices: "WPA3 only" and "WPA2/WPA3 mixed (transition mode)". If there's even one old device at home that doesn't know WPA3 (an old laptop, a printer, a smart plug), you pick mixed. In mixed mode:

- devices that know WPA3 connect with WPA3;
- devices that don't connect with WPA2.

Convenient, but there's a cost. **If an attacker brings up a fake router with the same name that only does WPA2, even a WPA3-capable phone may connect to it with WPA2**, because from the phone's point of view "this network also allows WPA2". At that moment the **capture-and-guess attack** that Part 1 ruled out becomes possible again. The fake router doesn't need the password to collect the early connection messages.

### What you can do

- Put networks used only by new devices on **WPA3 only**.
- Gather old devices on a **separate WPA2 network with its own name**, ideally isolated from internal devices like a guest network.
- If the router has a **"Transition Disable"** setting (or something like "disable WPA3 transition"), turn it on. Devices that have connected with WPA3 once will remember the network as WPA3-only.
- Keep the password long and random. Even if a downgrade succeeds, it's the last line of defence that makes guessing slow.

![Transition mode downgrade, Transition Disable and SAE-PK](/images/wpa3-transition-en.svg)

## Specialist notes

### What transition mode looks like exactly

WPA3-Personal transition mode is one BSS advertising two AKMs:

```ini
wpa_key_mgmt=WPA-PSK SAE     # AKM 2 + AKM 8
ieee80211w=1                 # PMF optional (can't be required if WPA2 clients must join)
sae_pwe=2
```

- The RSNE's AKM list contains both 2 (PSK) and 8 (SAE). With FT, there are four: 4 (FT-PSK) and 9 (FT-SAE) as well.
- PMF is "optional", so WPA2 clients without PMF share the BSS and remain exposed to forged deauths.
- WPA3 clients choose AKM 8 and use PMF. Those clients are safe. **As long as they join this BSS.**

### When the downgrade attack works

The transition-mode downgrade described in the Dragonblood paper goes like this:

1. The attacker brings up a **fake AP advertising only AKM 2 (PSK)** with the same SSID, on a different channel from the real AP and louder.
2. The client has the SSID saved as "a network that also allows PSK", so it tries PSK with the fake AP. If needed the attacker detaches it from the real AP with forged deauths (this works against WPA2 clients since PMF is optional; for WPA3 clients with PMF, the attacker waits for some other reconnection).
3. The fake AP doesn't know the password, but **it can send 4-way handshake message 1 and receive the client's message 2**. Message 2 contains a MIC computed with a PTK derived from the password.
4. The attacker takes messages 1 and 2 home and guesses offline.

The crux is that **the client doesn't remember that "this network is WPA3"**. Beacon RSNEs aren't signed, so from the beacon alone a client can't tell real from fake. On the real AP, comparing the RSNE in 4-way handshake M3 would reveal a downgrade, but **with the fake AP it never gets to M3**. Once message 2 is in hand, the attacker already has what they came for.

### Defence 1: Transition Disable

The WPA3 specification (and 802.11) defines a **Transition Disable** indication. The AP puts a Transition Disable KDE in 4-way handshake **M3**, telling the client "disable transition mode for this network". M3 is key-protected, so it can't be forged.

| Bit | Meaning |
|---|---|
| 0 | WPA3-Personal: don't join this SSID with PSK (AKM 2) |
| 1 | SAE-PK: this SSID is SAE-PK only |
| 2 | WPA3-Enterprise: don't join with 802.1X without PMF |
| 3 | Enhanced Open: don't join the open side of this SSID |

```ini
transition_disable=0x01
```

- The client **stores this in the network profile**. Afterwards it won't join a PSK-only fake AP with the same SSID.
- Limitation: **it does nothing before the first connection.** If the first connection is to a fake AP, nothing stops it. And the client must support the indication. Recent Android and wpa_supplicant-based Linux do; other OSes need checking per version.
- Operationally, turning on Transition Disable means "**any device that has joined with WPA3 even once will never join this network with WPA2 again**". If your rollback plan involves reverting the AP to WPA2 only, those devices' profiles have to be deleted.

### Defence 2: separate networks and H2E only

- A **WPA3-only SSID** doesn't advertise PSK, so client profiles are saved as SAE-only from the start. There's no way onto a fake PSK AP.
- With `sae_pwe=1` (H2E only) and BSS membership selector 123, clients that saved the SSID expect H2E only, closing the path down to hunting-and-pecking as well.
- 6 GHz is WPA3-only with H2E only from the start. Running the same SSID in transition mode on 2.4/5 GHz **mixes BSSes with different security levels under one name**. As in [MLO Part 2](/en/posts/wifi7-mlo-2-setup-keys/), that can break MLO too.

### The remaining problem: whoever knows the password can be the real AP

SAE authenticates "two parties who know the password". Turned around, **anyone who knows the password can play the AP**. In cafés, hotels or meeting rooms where the password is on the wall, any guest can bring up a fake AP with the same SSID and password and relay other guests' traffic. WPA2 or WPA3, it's the same.

### Defence 3: SAE-PK

**SAE-PK** (SAE Public Key) solves this by embedding a fingerprint of the AP's public key in the password itself.

- The operator generates a key pair. The password becomes **a string containing part of a hash of the AP's public key** (Base32 characters separated by `-`, something like `abcd-efgh-ijkl`).
- During connection, the AP sends **a value signed with its private key, along with the public key**, in the SAE Confirm step. The client checks the signature and checks that the public key's hash matches the fingerprint in the password.
- An attacker who knows only the password **doesn't have the AP's private key**, so it can't produce the signature. The fake AP can't complete the connection.
- Because only part of the fingerprint fits in the password, key generation requires **extra work (the Sec parameter)** to make finding another key pair with the same fingerprint (a second-preimage attack) expensive. A higher Sec gives a shorter password but longer key generation.

In hostapd you generate the key and password with the `sae_pk_gen` tool and append a `|pk=` suffix to `sae_password`:

```ini
wpa_key_mgmt=SAE
ieee80211w=2
sae_pwe=1                    # SAE-PK needs H2E
sae_password=<password from sae_pk_gen>|pk=<private key, Base64>
transition_disable=0x02      # this SSID is SAE-PK only
```

- Client support is required. A WPA3 client that doesn't know SAE-PK uses the password as an ordinary SAE password, so **it connects but isn't protected**. That's why Transition Disable bit 1 pins "clients that have used SAE-PK once use SAE-PK only from then on".
- A new password means a new key, i.e. **rotating the key means changing the password on the wall too**. Put that in the operating procedure.

### Aside: the same problem in Enterprise

In 802.1X networks, fake APs are stopped by server certificate validation. A client that doesn't validate the certificate is in the same position as a Personal network without SAE-PK. WPA3-Enterprise and its validation requirements are in the next post.

### Checklist

- [ ] Are you running SSIDs in transition mode that could be WPA3-only?
- [ ] If transition mode is needed, is `transition_disable=0x01` on, and does the rollback plan include cleaning up client profiles?
- [ ] Is security the same on every band of an SSID (6 GHz: WPA3-only with H2E only)?
- [ ] For networks whose password is posted publicly, have you considered SAE-PK, and do the main clients support it?
- [ ] Is there a procedure for changing the posted password when the SAE-PK key is rotated?
- [ ] When walking the site, do you see **BSSIDs advertising only PSK** for your SSID (a sign of downgrade attempts)?

## Wrapping up

SAE is solid, but it can't protect the whole network alone. Transition mode leaves the gap that clients don't remember "this network is WPA3", and shared-password networks leave the gap that "knowing the password = qualifying as the AP". The first is closed with **Transition Disable and network separation**, the second with **SAE-PK**.

The next post covers the two things outside Personal: **Enhanced Open (OWE)**, which encrypts password-less public networks, and **WPA3-Enterprise (including 192-bit mode)**.

> **Check it yourself in a minute — Airlens.** See how the Wi-Fi settings in this post look on the network you are on, the APs around you, and your own device (certificates, DNS) — all on one screen. What each check means is written up in [the Airlens security checks](/en/posts/airlens-security-report/).
>
> 📱 [Get Airlens on Google Play](https://play.google.com/store/apps/details?id=app.airlens) — the checks are **free**; exporting the result as a **PDF to keep or hand over is Pro** (one-time, about US$3.69).

### References

- Wi-Fi Alliance, WPA3 Specification (transition mode, Transition Disable, SAE-PK)
- IEEE 802.11-2020 (RSNE and RSNXE, 4-way handshake KDEs)
- Mathy Vanhoef, Eyal Ronen, "Dragonblood: Analyzing the Dragonfly Handshake of WPA3 and EAP-pwd" (IEEE S&P 2020)
- hostapd.conf example file and the `sae_pk_gen` tool (`transition_disable`, `sae_password ... |pk=`)
