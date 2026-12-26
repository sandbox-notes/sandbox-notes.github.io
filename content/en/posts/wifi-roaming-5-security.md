---
title: "Wi-Fi Roaming 5 — Security While Roaming: What Gets Opened When Handoffs Get Fast"
date: 2026-12-20T12:30:00+09:00
draft: false
series: ["Wi-Fi Roaming"]
tags: ["Wi-Fi", "roaming", "security", "802.11r", "PMF", "WPA3", "KRACK", "PMKID"]
description: "Fast roaming skips authentication and trusts keys handed out in advance. Where do those keys live, and who can ask for them? Evil twins, forced disconnects, PMKID offline attacks, the FT variant of KRACK, and the key distribution channel: the gaps roaming opens and the settings that close them."
---

> This is the last post in the "Wi-Fi Roaming" series. [Part 1](/en/posts/wifi-roaming-1-basics/) through [Part 4](/en/posts/wifi-roaming-4-cell-design/) were about making roaming **fast and smooth**. This one looks from the other side: what faster roaming opens up for an attacker. The first half is **basics**; the second half is **specialist notes**.

## Basics: four places where roaming meets security

### 1. Fast roaming means skipping authentication

On first connection the client authenticates with a password or a corporate account and derives keys. Roaming fast with 802.11r (FT) or PMK caching means **not repeating** that authentication at the next AP. Instead, the APs **already hold** keys derived from the first one.

So the security question changes. On top of "is the authentication strong?" you have to ask **"where are the handed-out keys, and who can get them?"**

### 2. Clients trust the name and move

The roaming rule comes down to "the stronger AP with the same SSID" (Part 3). If an attacker brings up a fake AP with the same name (an evil twin) and transmits louder, the client moves to it on its own.

- **Shared-password networks (WPA2/WPA3-Personal)**: to build a fake AP the attacker needs the password too. Where the password is on the wall, as in a café, **anyone can pose as the real AP**.
- **Corporate-account networks (802.1X)**: if the client doesn't properly validate the server certificate, the fake AP collects credentials.

### 3. Clients can be forced to move

Deauthentication frames used to be forgeable by anyone. The client drops, and when it reconnects it may pick **the strongest AP**: the attacker's. **PMF (802.11w, protected management frames)** stops this. WPA3 requires it.

### 4. Password networks can be cracked at home

With WPA2-Personal, capturing part of the connection lets an attacker **try passwords one by one at home** (an offline dictionary attack). There is even a known method that needs only the first message from the AP, with no client involved. Short or common passwords fall eventually. **WPA3-Personal (SAE)** is designed so this doesn't work.

### What users and admins should do

- Use **WPA3** where possible, otherwise WPA2 with **PMF on**.
- Use a **long, random password** on password networks, and a separate network for guests.
- On corporate networks, **set the CA certificate and server domain** in the client profile. Never use "do not validate".
- Keep AP and client firmware current. The FT variant of KRACK below was fixed by AP updates.
- In Airlens, tap an AP and the **Management frame protection** line shows Required, Capable but not required, or Not supported. The security tab flags **same-name APs with different settings within a band (cloned SSIDs)** and **WPA3 transition mode**.

![Where roaming keys live, and where they are attacked](/images/roaming-security-en.svg)

## Specialist notes

### Where roaming keys live: trust boundaries by method

The three fast-reconnect methods share keys across different scopes. Compare them by **how far the damage reaches if one AP is compromised**:

| Method | Who holds the key | If one AP is compromised |
|---|---|---|
| PMKSA caching | The AP that did the original authentication | Only reconnects to that AP |
| OKC (Opportunistic Key Caching) | Every AP (or the controller) shares the same PMK | The same PMK works **at every AP** |
| 802.11r FT | PMK-R0 at the R0KH, a separate PMK-R1 per AP | R1 is bound to that AP. **Lose the R0KH and you lose everything** |

FT derives PMK-R1 with the R1KH-ID (usually the BSSID), so AP-B's R1 can't be used at AP-C. That is better than OKC by design. The catch is that the R0KH, the first AP or the controller, holds R0, and hostapd's default **PMK-R0 lifetime is 14 days** (`ft_r0_key_lifetime=1209600`). On an enterprise network, consider shortening it to match your RADIUS reauthentication interval.

OKC is industry practice, not a standard. In hostapd, `okc=1` shares the PMK cache only among BSSes **within the same hostapd process**. Controller-based products widen that to the whole controller.

### Protecting the FT key distribution channel

With FT, APs exchange PMK-R1s with each other. That traffic runs over wired L2, and in hostapd it is protected by the keys on the `r0kh`/`r1kh` lines.

```ini
# <MAC> <NAS-Identifier or R1KH-ID> <256-bit key, 64 hex chars>
r0kh=02:00:00:00:00:0a ap-a.example 7f3c...(64 chars)
r1kh=02:00:00:00:00:0b 02:00:00:00:00:0b 9d41...(64 chars)
```

- **Key length**: the old message format used 128-bit keys. They are still accepted for config compatibility and stretched to 256 bits, but the hostapd documentation recommends **256-bit keys** for new deployments. Generate them randomly (`openssl rand -hex 32`).
- **Wildcard entries** (`r0kh=ff:ff:ff:ff:ff:ff * <key>`, `r1kh=00:00:00:00:00:00 ...`) are convenient, but they mean **anyone on that L2 who knows the key** can register as an R1KH and request keys. In production, list the APs explicitly.
- **`pmk_r1_push=1`** pushes an R1 to **every** registered R1KH whenever a new PMK-R0 is created. Roams get faster, but you multiply copies of keys that may never be used. With it off, R1s are pulled on demand and the first roam is a little slower.
- Keep this traffic on the **management VLAN**, never on the VLAN clients sit on.
- **For FT-PSK, `ft_psk_generate_local=1`** removes distribution entirely: every AP knows the PSK, so each builds its own R1. **It does not apply to FT-SAE.** SAE's PMK is new for every connection and cannot be recreated from the password alone. If you run FT with WPA3, R0KH/R1KH distribution is back.

### The FT variant of KRACK: CVE-2017-13082

Of the ten CVEs covered in the [KRACK post](/en/posts/wifi-krack/), **this is the only AP-side one**. On an FT reassociation, an AP that received a retransmitted Reassociation Request reinstalled the PTK, which reset its transmit nonce. The attacker didn't even need a man-in-the-middle position; replaying the frame was enough. **Networks that had turned on 802.11r for roaming performance were exactly the target.**

- The fix is a patch. If an AP can't be updated, turn FT off.
- Don't confuse: hostapd's `wpa_disable_eapol_key_retries=1` is an AP-side mitigation for the **client-side** 4-way/group key reinstallation bugs (CVE-2017-13077 to 13081). It is not a fix for the FT variant.
- Test with the FT test in the public krackattacks-scripts. The AP passes if it does not reinstall the PTK on a retransmitted Reassociation Request.

### Offline attacks on PSK networks: PMKID

PMK caching and FT give keys names. The PMKID is that name.

```text
PMKID = HMAC-SHA1-128(PMK, "PMK Name" || AP MAC || STA MAC)
```

On a PSK network the PMK is computed from the password and SSID alone. So, as the hashcat developer showed in 2018, **when an AP includes the PMKID in message 1 of the 4-way handshake**, that single frame is enough to test passwords offline. There's no need to wait for a real client to connect. The key names and MIC in an FT-PSK authentication exchange are also derived from the PSK, so in principle they are the same raw material.

- **Countermeasure 1**: a long, random password. The cost of guessing is set by the password space.
- **Countermeasure 2**: WPA3-SAE. SAE's PMK comes from a Diffie-Hellman exchange on every connection, so a captured PMKID gives no equation to test passwords against. **FT-SAE (AKM 9)** keeps fast roaming.
- Early SAE implementations had Dragonblood (side channels and downgrade). In hostapd, enable hash-to-element with `sae_pwe=1` (H2E only) or `2` (both). H2E does not use the problematic hunting-and-pecking loop.

### Steering roams with management frames

Without PMF, every management frame used in roaming can be forged.

| Frame | If forged | Under PMF |
|---|---|---|
| Deauth / Disassoc | Forced drop, then steer the reconnect to a fake AP | Protected |
| BTM Request (11v) | "Go to that AP" | WNM is a robust (protected) action category |
| Neighbor Report (11k) | Slip the attacker's BSSID into the candidate list | Radio Measurement is robust too |
| Channel Switch (CSA) in beacons | Drag the client to another channel to get a MitM position | Needs beacon protection on top |

The last row is a technique KRACK actually used: move the client to a cloned AP on another channel and relay frames between the two channels, a **multi-channel man-in-the-middle**. The countermeasures come in three layers.

```ini
ieee80211w=2     # PMF required (a requirement of WPA3-Personal-only mode)
beacon_prot=1    # Beacon protection (needs PMF and driver support)
ocv=1            # Operating Channel Validation: the handshake carries and checks the current channel
```

The hostapd documentation itself describes `ocv=1` as a countermeasure against multi-channel on-path attacks. Client support is still uneven, so after enabling it, check that older clients still connect (`ocv=2` is a compatibility workaround mode with weaker protection).

### WPA3 transition mode and FT

Networks migrating to WPA3 usually accept both PSK and SAE. Add FT and you have four AKMs (`WPA-PSK FT-PSK SAE FT-SAE`). In this setup:

- Even a WPA3-capable client can be pulled down to PSK **if an attacker brings up a fake AP that advertises WPA2 only** (transition-mode downgrade). The attacker then has offline-cracking material again.
- PMF is "optional (1)", so old clients without PMF share the BSS.
- The mixed-mode trap from Part 2 is still there: old drivers that don't know the FT AKMs can misread the RSN information.

Transition mode is a **temporary state** while old clients remain. Where possible, run a separate WPA3-only SSID and isolate old clients on a WPA2 SSID.

### Same MAC, different connection: MacStealer

In 2023 Vanhoef and colleagues showed that, using the frame queues an AP keeps for a client, **an attacker who is allowed onto the same network** can connect with the victim's MAC address and receive frames meant for the victim (CVE-2022-47522, "MacStealer"). If the mechanism that keeps users apart on a hotspot or corporate network with client isolation is based on MAC addresses, it can be bypassed.

There is a parallel with roaming. When a client roams, the network receives a signal that "this MAC moved over there" (the Layer 2 Update frame from Part 3) and reroutes. **A MAC address is a label, not an identity.** Networks whose users don't trust each other should separate them by credentials.

### Enterprise: the moment an evil twin waits for

While FT or PMK caching is working on an 802.1X network, there is no EAP exchange. An attacker can only harvest credentials **when a full authentication happens**: on first connection, and after a cache expires or the client drops. Without PMF, a forged deauth lets the attacker create that moment. So the two countermeasures go together:

- Set the **CA certificate and server domain name** in the client profile (deploy via MDM).
- **Require PMF** to prevent forced drops.

### Checklist

- [ ] Do all APs support PMF, and is `ieee80211w=2` set on WPA3 SSIDs?
- [ ] Is AP firmware newer than the CVE-2017-13082 fix (if FT is used)?
- [ ] FT-PSK uses `ft_psk_generate_local=1`; FT-SAE and FT-802.1X list R0KH/R1KH **explicitly, with 256-bit keys**?
- [ ] Does R0KH/R1KH traffic flow only on the management VLAN?
- [ ] Are `pmk_r1_push` and `ft_r0_key_lifetime` set to match the network's reauthentication policy?
- [ ] Is the PSK on password networks long and random? Where possible, SAE with `sae_pwe=2`.
- [ ] If clients support them, have you tested `beacon_prot=1` and `ocv=1`?
- [ ] Do 802.1X client profiles specify the CA and server domain?
- [ ] On a walk, do any **unknown BSSIDs** show up with your SSID? The cloned-SSID warning in the Airlens security tab is a starting point.

## Wrapping up

Every mechanism that makes roaming fast amounts to **authenticating once and having several APs trust the result**. That moves the security centre of gravity from "how strong is the authentication" to **"how many copies of the key exist, where, and who can ask for them"**. Add the fact that clients trust a louder AP with the same name, and you get this post's countermeasures: PMF to stop forced moves, SAE to stop offline guessing, a narrow key distribution channel, and up-to-date patches.

That wraps up the "Wi-Fi Roaming" series. One line per part:

1. [Basics](/en/posts/wifi-roaming-1-basics/): the client decides. Trigger, scan, authenticate, associate.
2. [802.11k/v/r](/en/posts/wifi-roaming-2-kvr/): tell it the candidates, suggest the move, shorten the key exchange.
3. [Clients](/en/posts/wifi-roaming-3-clients/): iPhone, Mac, Android and Windows use different thresholds, and are measured differently.
4. [Cell design](/en/posts/wifi-roaming-4-cell-design/): second-strongest AP at −67 dBm or better, power matched to the client.
5. Security (this post): faster roaming spreads keys. Manage how far they spread.

> **Check it yourself in a minute — Airlens.** See how the Wi-Fi settings in this post look on the network you are on, the APs around you, and your own device (certificates, DNS) — all on one screen. What each check means is written up in [the Airlens security checks](/en/posts/airlens-security-report/).
>
> 📱 [Get Airlens on Google Play](https://play.google.com/store/apps/details?id=app.airlens) — the checks are **free**; exporting the result as a **PDF to keep or hand over is Pro** (one-time, about US$3.69).

### References

- hostapd.conf example file (`ieee80211w`, `beacon_prot`, `ocv`, `sae_pwe`, `okc`, `r0kh`/`r1kh`, `pmk_r1_push`, `ft_psk_generate_local`, `ft_r0_key_lifetime`)
- Mathy Vanhoef, Frank Piessens, "Key Reinstallation Attacks: Forcing Nonce Reuse in WPA2" (CCS 2017)
- Jens Steube, hashcat forum, disclosure of the PMKID-based WPA/WPA2 attack (2018)
- Mathy Vanhoef, Eyal Ronen, "Dragonblood: Analyzing the Dragonfly Handshake of WPA3 and EAP-pwd" (IEEE S&P 2020)
- Domien Schepers, Aanjhan Ranganathan, Mathy Vanhoef, "Framing Frames: Bypassing Wi-Fi Encryption by Manipulating Transmit Queues" (USENIX Security 2023)
- IEEE 802.11-2020 (FT key hierarchy, PMF, OCV)
