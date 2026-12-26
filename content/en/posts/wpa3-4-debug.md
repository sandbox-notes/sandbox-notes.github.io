---
title: "WPA3 Deep Dive 4 — Checking It in Captures and Narrowing Down Why It Won't Connect"
date: 2026-12-20T13:50:00+09:00
draft: false
series: ["WPA3 Deep Dive"]
tags: ["WPA3", "SAE", "Wireshark", "capture", "debugging", "wpa_supplicant", "hostapd", "security review"]
description: "After switching to WPA3, some devices won't connect and others connect slowly. Reading RSNE and RSNXE in beacons, capturing SAE Commit and Confirm, finding causes from status codes, decrypting SAE captures, measurements worth making yourself, and a checklist for the whole series."
---

> This is the last post in the "WPA3 Deep Dive" series. After [Part 1](/en/posts/wpa3-1-sae/) on SAE, [Part 2](/en/posts/wpa3-2-transition/) on transition mode and [Part 3](/en/posts/wpa3-3-owe-enterprise/) on OWE and Enterprise, this one is about **actually looking and fixing**.

## Basics: common problems after switching to WPA3

| Symptom | Common reason | What to try |
|---|---|---|
| Old laptop or printer won't connect | it doesn't know WPA3 | give it a separate WPA2 network (Part 2) |
| Phone works, PC doesn't | outdated wireless driver | update the wireless driver from the laptop maker's site |
| Suddenly can't join a saved network | old WPA2 settings remain | "forget" the network and connect again |
| Only 6 GHz is missing | 6 GHz is WPA3-only with the newest method only | check 6 GHz security on the router is WPA3 and the device supports 6 GHz |
| Connecting is slower than before | WPA3 needs a little more computation | usually unnoticeable; if it takes seconds every time, check the router firmware |

In Airlens, tapping the router shows **whether the network advertises WPA2 or WPA3, and whether protected management frames are required**. Check there first that the settings you changed actually took effect.

![WPA3 connection capture: what to look at in beacon → SAE → association → 4-way](/images/wpa3-debug-en.svg)

## Specialist notes

### Step 1: read what the beacon advertises

Half of connection problems are solved by **what the AP advertises**. Look at three places in beacons and probe responses.

**RSNE (RSN element)**

- AKM list: 2 (PSK), 8 (SAE), 9 (FT-SAE), 24 (SAE-EXT-KEY), 18 (OWE), 1/5 (802.1X), 12 (Suite B 192)
- pairwise and group ciphers: CCMP-128, GCMP-256
- the **MFPC (PMF capable) and MFPR (PMF required)** bits in RSN Capabilities
- group management cipher: BIP-CMAC-128, BIP-GMAC-256

**RSNXE (RSN Extension element)**

- the **SAE H2E** bit, SAE-PK bit and so on. No RSNXE means the AP doesn't use H2E.

**BSS membership selectors in Supported Rates**

- **123 (SAE H2E only)**: if present, clients that don't know H2E won't consider the BSS.

Example Wireshark filters:

```text
wlan.rsn.akms.type == 8                 # BSSes advertising SAE
wlan.rsn.capabilities.mfpr == 1         # PMF required
wlan.fc.type_subtype == 0x08 && !wlan.rsnx   # beacons without RSNXE
```

Field names vary slightly between versions; check the filter reference for yours.

### Step 2: read the SAE exchange

SAE is **Authentication frames, algorithm 3**. Filter with `wlan.fixed.auth.alg == 3`.

| Sequence number | Meaning | What to look at |
|---|---|---|
| 1 | Commit | group number, status code (0 = hunting-and-pecking, **126 = H2E**), anti-clogging token present?, password identifier |
| 2 | Confirm | send-confirm counter |

Status codes narrow the cause right away.

| AP response status | Meaning | Cause |
|---|---|---|
| 76 | Anti-clogging token required | AP under SAE load; check the client retries with the token |
| 77 | Unsupported finite cyclic group | client's group isn't in `sae_groups`; does the client retry with another group? |
| 126 vs 0 mismatch | H2E expectations differ | AP is H2E only (`sae_pwe=1`) but the client tries 0, or vice versa |
| repeated Commits, no Confirm success | password mismatch or implementation issue | both Commits succeed but Confirm verification fails → check the password (or identifier) |
| 123 (Unknown password identifier) | identifier mismatch | the `sae_password ...|id=` list vs client configuration |

With SAE, **a wrong password lets the Commits go through and fails at Confirm**. What showed up as "4-way handshake M2 MIC failure" with WPA2 moves to this point with WPA3. Keep the difference in mind when reading logs.

### Step 3: association and the 4-way handshake

- The RSNE in the Association Request contains **the one AKM the client chose and a PMKID** (if cached). If you expected SAE and see AKM 2, the client profile was saved as PSK (the downgrade condition from Part 2).
- For OWE, the Association Request/Response must show the **OWE DH Parameter element** (Part 3).
- Check that the **RSNE in 4-way handshake M3 matches the beacon** and whether a Transition Disable KDE is present (M3's Key Data is encrypted, so you need decryption).

### Decrypting SAE captures

With WPA2-PSK you could compute the PMK from the password and SSID. With SAE and OWE, **the PMK comes from per-connection randomness, so the password alone can't decrypt anything.** You have to obtain the PMK and supply it.

- Run the lab hostapd with `-d -K` (include key data in debug logs), or the client's wpa_supplicant with `-d -K`, and take the **PMK** for that connection from the log.
- Enter it in Wireshark's 802.11 decryption keys as **`wpa-psk` (PMK in hex)**. With the PMK in place and the 4-way handshake captured, that session decrypts.
- Use this **only on your own lab equipment**. `-K` logs contain keys in the clear, so delete them after testing.

### Client settings and logs

**Linux (wpa_supplicant)**

```ini
network={
    ssid="lab-wpa3"
    key_mgmt=SAE
    sae_password="long-random-password"
    ieee80211w=2
    sae_pwe=2
}
```

- `sae_pwe` means the same as in hostapd. If the AP is H2E only, the client must be 1 or 2.
- With NetworkManager: `nmcli con modify <name> wifi-sec.key-mgmt sae`. Even if NM supports SAE, it fails if the underlying wpa_supplicant build lacks SAE, so check both.
- Log messages prefixed `SAE:` show the exchange stages.

**Android / Windows / macOS and iOS**

- Most pick network security automatically, but if there's a field to manually choose "WPA3-Personal", it's saved as a separate profile from an existing "WPA2/WPA3" one. If it won't connect, deleting and recreating the profile comes first.
- On Windows, the wireless driver decides WPA3 and H2E support. Check that WPA3-Personal appears in the supported authentication list of `netsh wlan show drivers`.

### Measure it yourself: lab measurements

The figures in this series come from standards and public material. Measuring on your own AP and clients produces data worth writing about in itself.

- **Connection time breakdown**: first SAE Commit → last Confirm → Association Response → EAPOL M4. Alternate with WPA2-PSK at the same spot, and split by group 19 vs 20 and H2E vs hunting-and-pecking.
- **The AP's SAE processing limit**: increase Commits from random MACs and see when anti-clogging starts and how much a legitimate client's connection time grows.
- **PMKSA caching effect**: on reconnecting to the same AP, is SAE skipped (PMKID in the Association Request), and how much shorter is the connection?
- **Transition Disable behaviour**: after joining a transition-mode AP once with `transition_disable=0x01`, does the client join a test AP with the same SSID advertising PSK only? (It shouldn't.) Results may differ by client OS.

### Checklist for the whole series

- [ ] Personal: SAE + PMF required, `sae_pwe` 2 (2.4/5 GHz) and 1 (6 GHz), group 19 included (Part 1)
- [ ] AP firmware post-Dragonblood, anti-clogging works under an SAE flood (Part 1)
- [ ] Transition mode minimised; Transition Disable and a separate WPA2-only SSID where needed (Part 2)
- [ ] SAE-PK considered where the password is posted (Part 2)
- [ ] Public open networks on OWE (Transition Disable bit 3 in transition mode), 6 GHz OWE only (Part 3)
- [ ] Corporate network: PMF required, CA and server domain deployed, moving towards EAP-TLS, RADIUS protected (Part 3)
- [ ] Is the RSNE identical on every BSS, band and MLO link of the same SSID? ([MLO Part 2](/en/posts/wifi7-mlo-2-setup-keys/))
- [ ] For Wi-Fi 7 APs: AKM 24, GCMP-256, beacon protection
- [ ] Have you checked beacon RSNE/RSNXE, SAE status codes and Association RSNE in a capture at least once? (Part 4)

## Wrapping up

WPA3 is one name with many parts: SAE for Personal, Transition Disable and SAE-PK guarding around it, OWE for open networks, PMF and 192-bit mode for corporate networks. When a connection fails, the job is finding **where in those parts the two sides' expectations diverged**, and the order is always the same: the beacon's advertisement → SAE status codes → the AKM in the association request → the 4-way handshake.

The four posts in one line each:

1. [SAE](/en/posts/wpa3-1-sae/): nothing derived from the password goes on the air. H2E closed the side channels.
2. [Transition mode](/en/posts/wpa3-2-transition/): mixed networks get dragged down. Transition Disable and SAE-PK stop it.
3. [OWE and Enterprise](/en/posts/wpa3-3-owe-enterprise/): OWE stops only eavesdropping; Enterprise is only as good as certificate validation.
4. Capture and diagnosis (this post): find the mismatch in the order advertisement → SAE → association → 4-way.

> **Check it yourself in a minute — Airlens.** See how the Wi-Fi settings in this post look on the network you are on, the APs around you, and your own device (certificates, DNS) — all on one screen. What each check means is written up in [the Airlens security checks](/en/posts/airlens-security-report/).
>
> 📱 [Get Airlens on Google Play](https://play.google.com/store/apps/details?id=app.airlens) — the checks are **free**; exporting the result as a **PDF to keep or hand over is Pro** (one-time, about US$3.69).

### References

- IEEE 802.11-2020 (RSNE, RSNXE, SAE status codes, BSS membership selectors)
- Wi-Fi Alliance, WPA3 Specification
- hostapd and wpa_supplicant documentation and example configurations (`sae_pwe`, `-K` debug option)
- Wireshark documentation: IEEE 802.11 display filter reference, WLAN decryption key formats (`wpa-psk`)
