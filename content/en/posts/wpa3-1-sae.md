---
title: "WPA3 Deep Dive 1 — SAE: Proving You Know the Password Without Sending It"
date: 2026-12-20T13:20:00+09:00
draft: false
series: ["WPA3 Deep Dive"]
tags: ["WPA3", "SAE", "Dragonfly", "H2E", "Dragonblood", "PMKID", "hostapd"]
description: "With WPA2-PSK, one capture was enough to try passwords at home. Why doesn't that work against WPA3's SAE? The Commit/Confirm exchange, a fresh PMK on every connection, anti-clogging, and H2E, which became the standard after Dragonblood."
---

> This is the first post in a new series, "WPA3 Deep Dive". The [roaming](/en/posts/wifi-roaming-5-security/) and [Wi-Fi 7 MLO](/en/posts/wifi7-mlo-2-setup-keys/) series said "switch to WPA3" more than once. This series looks at **what WPA3 actually stops and what it doesn't**, at the level of frames and settings. The order is: 1) SAE → 2) transition mode and downgrades → 3) Enhanced Open and WPA3-Enterprise → 4) checks, captures and troubleshooting. The first half of each post is **basics**; the second half is **specialist notes**.

## Basics: how WPA2 and WPA3-Personal differ

A network where everyone shares one password, like a home network, is a Personal network. WPA2 and WPA3 both connect with a password, but they **handle the password during connection** in fundamentally different ways.

### WPA2: capture it, crack it at home

With WPA2-Personal, an attacker who overhears a few messages exchanged while a device connects can take them home and **try password candidates one by one** to see which fits (an offline dictionary attack). There is even a method that needs only one message from the router, with no need to wait for a device to connect. Common or short passwords fall quickly to a few graphics cards.

### WPA3: overhearing gives you nothing to test

WPA3-Personal connects using **SAE**. Three things matter:

- **Nothing that lets you test a password goes over the air.** Captured messages can't tell an attacker at home whether a password is right. To test one, the attacker has to **try connecting to the router, once per guess**, which is slow and noticeable.
- **Every connection gets a new key.** Even if the password leaks later, traffic recorded earlier can't be decrypted (forward secrecy).
- **Protected management frames (PMF) are mandatory**, which stops attacks that kick devices off with forged disconnects.

### Still, use a long password

WPA3 stops offline guessing but not **an attacker on site trying guesses one at a time**. And anyone who knows the password gets in. Where there are many guests, a separate guest network is still the baseline.

![WPA2-PSK vs WPA3-SAE: what goes over the air and what an attacker can do](/images/wpa3-sae-en.svg)

## Specialist notes

### The SAE exchange: Commit and Confirm

SAE (Simultaneous Authentication of Equals) carries the Dragonfly key exchange (RFC 7664) in 802.11 authentication frames. As the name says, **both sides are equals**: either the AP or the client can send first, and both perform the same computation. The authentication algorithm number is 3.

The exchange is four Authentication frames:

1. **Commit (client → AP)**: group number, `commit-scalar`, `COMMIT-ELEMENT`
2. **Commit (AP → client)**: same structure
3. **Confirm (client → AP)**: `send-confirm` counter and `confirm` value
4. **Confirm (AP → client)**

In equations (for an elliptic-curve group):

```text
PWE        = a curve point derived from the password (+ SSID etc.)
rand, mask = random secrets
scalar     = (rand + mask) mod r
ELEMENT    = inverse(mask • PWE)

K          = rand • (peer-scalar • PWE + PEER-ELEMENT)   ← both sides reach the same point
k          = x-coordinate of K
kck | PMK  = KDF(k, "SAE KCK and PMK", (scalar + peer-scalar) mod r)
PMKID      = L((scalar + peer-scalar) mod r, 0, 128)
confirm    = HMAC(kck, send-confirm, scalar, peer-scalar, ELEMENT, PEER-ELEMENT)
```

The security properties follow from this:

- The `scalar` and `ELEMENT` on the air are blinded by `rand` and `mask`. Testing a password candidate would require `rand`, which never goes over the air. So **offline guessing from a capture doesn't work.**
- The only way to test a candidate is to **send your own Commit and see whether the Confirm checks out**: one guess per attempt (an online attack).
- The PMK comes from per-exchange randomness. Leaking the password later doesn't recover past PMKs.
- **The PMKID is also independent of the password** (it's the sum of the two scalars). That's why the PMKID attack from [roaming Part 5](/en/posts/wifi-roaming-5-security/) doesn't work against SAE networks.

After SAE, that PMK feeds **the usual 4-way handshake**. SAE replaces only the single line "PMK = PBKDF2(password, SSID)" of a PSK network; the key hierarchy after it is the same.

### Groups

- **Group 19 (NIST P-256)** is mandatory; 20 (P-384) and 21 (P-521) are optional.
- hostapd's `sae_groups=19 20 21` sets the allowed groups. If a client sends a Commit with a group the AP doesn't allow, the AP rejects it with status code **77 (UNSUPPORTED_FINITE_CYCLIC_GROUP)** and the client retries with another group.
- This "reject → retry" was originally unprotected, so an attacker could forge rejections to **push the client down to a weaker group**. With H2E, the list of rejected groups (the Rejected Groups element) goes into the next Commit and is bound into the Confirm computation, exposing such a downgrade.

### Two ways to make the PWE: hunting-and-pecking and H2E

Turning the password into a curve point (the PWE) is the trickiest part of SAE.

**Hunting-and-pecking (the original method)** hashes the password, both MAC addresses and a counter into an x-coordinate, and repeats with an incremented counter until the result is a point on the curve. The problem is that **the number of iterations depends on the password**.

In 2019 Vanhoef and Ronen's **Dragonblood** research exploited exactly that:

- **Timing side channel** (CVE-2019-9494): remotely measuring response-time differences caused by the iteration count to filter password candidates. Especially pronounced with MODP groups (22–24).
- **Cache side channel** (CVE-2019-9495): unprivileged code on the same device learns branch information from cache access patterns.
- **Downgrades**: down to WPA2 in transition mode (Part 2), and the group downgrade above.
- **Denial of service**: processing one Commit is expensive, so a flood of forged Commits ties up the AP's CPU.

In response, hunting-and-pecking implementations were changed to **use a fixed iteration count** (hostapd runs at least 40 iterations and keeps going after finding a point) and branch-free arithmetic. And 802.11-2020 added the real fix.

**H2E (Hash-to-Element)** derives a point called **PT deterministically, without a loop**, from the password and SSID (and optionally a password identifier). No MAC addresses go in, so PT can be precomputed; per connection, the PWE is made from PT and the two MAC addresses. With no loop there's no password-dependent timing.

H2E use is signalled like this:

- The AP sets the **SAE H2E support bit** in the RSNXE (RSN Extension element).
- An AP that accepts only H2E puts **BSS membership selector 123 (SAE H2E only)** in Supported Rates. A client that doesn't understand it sees an "unsupported basic rate" and won't join.
- A Commit using H2E carries status code **126 (SAE_HASH_TO_ELEMENT)**. Status code 0 means hunting-and-pecking.

```ini
# hostapd
wpa_key_mgmt=SAE
ieee80211w=2
sae_pwe=2        # 0: hunting-and-pecking only, 1: H2E only, 2: both
sae_groups=19
```

**6 GHz allows H2E only.** Without `sae_pwe=1`, SAE won't work on 6 GHz. On 2.4/5 GHz, `2` is the usual choice for the sake of older WPA3 clients.

### Anti-clogging: stopping Commit floods

Processing an SAE Commit means elliptic-curve arithmetic, which is expensive. An attacker spraying Commits from changing MAC addresses can tie the AP up in computation. Hence the **anti-clogging token**:

- When the number of SAE sessions in progress exceeds a threshold (hostapd `sae_anti_clogging_threshold`, default 5), the AP answers new Commits without computing anything, returning status code **76 (ANTI_CLOGGING_TOKEN_REQUIRED)** and a token.
- The token is bound to the client's MAC address. The client resends its Commit with the token, and only then does the AP compute.
- Only an attacker who can **actually receive replies at that MAC address** can trigger computation, so floods from random spoofed addresses are filtered out. It doesn't stop a flood from an attacker who really can receive.

On the AP side it's common to move SAE processing into a separate queue and rate-limit it. On low-end APs with MLO or many SSIDs on top, an SAE flood can become a real outage, so include it in load testing.

### Password identifiers: a different password per person

SAE supports a **Password Identifier**. One SSID can have several passwords, and the client puts an identifier in its Commit to say "I'm using this one".

```ini
sae_password=family-pass-long-random|id=family
sae_password=guest-pass-long-random|id=guest|vlanid=20
```

It achieves something like per-user PSK (PPSK) in a standard way. Client support varies by OS, though, and the identifier goes out in clear text, so don't put personal information in it.

### Checklist

- [ ] Is every SAE network `ieee80211w=2` (PMF required)?
- [ ] Is `sae_pwe` 2 (or 1) on 2.4/5 GHz and 1 on 6 GHz?
- [ ] Does `sae_groups` include 19, with unnecessary MODP groups removed?
- [ ] Is the AP firmware post-Dragonblood (fixed iteration count, branch-free arithmetic)?
- [ ] Under a Commit flood test, does anti-clogging kick in while the AP keeps accepting legitimate clients?
- [ ] Is the password still long and random (SAE doesn't stop online guessing or insiders)?

## Wrapping up

SAE lets both sides prove they know the password **without putting anything derived from it on the air**. Captures become useless, and an attacker has to try one guess at a time in front of the AP. The implementation weaknesses (Dragonblood) were cleaned up by H2E and constant-time code.

The remaining gaps are not in SAE itself but **around** it: transition mode, which accepts WPA2 and WPA3 together, and the problem of anyone who knows the password posing as the real AP. The next post covers both: downgrades in transition mode, and the Transition Disable and SAE-PK mechanisms that stop them.

> **Check it yourself in a minute — Airlens.** See how the Wi-Fi settings in this post look on the network you are on, the APs around you, and your own device (certificates, DNS) — all on one screen. What each check means is written up in [the Airlens security checks](/en/posts/airlens-security-report/).
>
> 📱 [Get Airlens on Google Play](https://play.google.com/store/apps/details?id=app.airlens) — the checks are **free**; exporting the result as a **PDF to keep or hand over is Pro** (one-time, about US$3.69).

### References

- IEEE 802.11-2020 (SAE, H2E, Rejected Groups, status codes 76/77/126, RSNXE, BSS membership selectors)
- RFC 7664, Dragonfly Key Exchange
- Mathy Vanhoef, Eyal Ronen, "Dragonblood: Analyzing the Dragonfly Handshake of WPA3 and EAP-pwd" (IEEE S&P 2020)
- Wi-Fi Alliance, WPA3 Specification
- hostapd.conf example file (`sae_pwe`, `sae_groups`, `sae_anti_clogging_threshold`, `sae_password`)
