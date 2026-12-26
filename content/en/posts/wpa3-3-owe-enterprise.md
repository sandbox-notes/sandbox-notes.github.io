---
title: "WPA3 Deep Dive 3 — Enhanced Open and WPA3-Enterprise: Password-less Networks and Corporate Networks"
date: 2026-12-20T13:40:00+09:00
draft: false
series: ["WPA3 Deep Dive"]
tags: ["WPA3", "OWE", "Enhanced Open", "WPA3-Enterprise", "802.1X", "EAP-TLS", "192-bit", "RADIUS"]
description: "Password-less public Wi-Fi can be encrypted too, it just doesn't check who's on the other end. What OWE stops and doesn't, the hidden SSID of OWE transition mode, and WPA3-Enterprise's three modes, 192-bit mode, server certificate validation and the weak spot in the RADIUS leg."
---

> This is the third post in the "WPA3 Deep Dive" series. [Part 1](/en/posts/wpa3-1-sae/) and [Part 2](/en/posts/wpa3-2-transition/) covered Personal networks that share one password. This one covers the two neighbours: **public networks with no password at all** and **corporate networks you join with an account**.

## Basics: WPA3 on public and corporate Wi-Fi

### Enhanced Open: no password, still encrypted

"Password-free Wi-Fi" in cafés and airports had **no encryption at all** until now. Anyone nearby just receiving the radio signal could see the outline of your traffic ([public Wi-Fi post](/en/posts/public-wifi-danger/)). Most traffic is HTTPS these days, so the content is protected, but things like which sites you visit still leak.

**Enhanced Open (OWE)** encrypts **each device separately** without a password. The moment you connect, the router and phone create a secret key on the spot and share it. So:

- **Someone who only eavesdrops** sees nothing.
- But **someone who brings up a fake router with the same name** isn't stopped. OWE doesn't check whether the other side is genuine; it just builds an equally encrypted connection with the fake router.

Phones usually show it like an "open" network without a lock, or label it "Enhanced Open". There's nothing for the user to do; the router just has to enable it.

### WPA3-Enterprise: Wi-Fi with a work account

Wi-Fi you join at work or school with a username and password (or a certificate) is **Enterprise**. While connecting, your phone talks to the organisation's authentication server. What matters most here is less whether it's WPA3 and more **whether the phone checks "is this really our server?"**

- Set the **CA certificate and server domain** as your organisation instructs.
- If you choose "do not validate certificate", a fake router with the same name can collect your work account password.

![Enhanced Open and WPA3-Enterprise: what they stop and what they don't](/images/wpa3-owe-ent-en.svg)

## Specialist notes

### OWE: Diffie-Hellman in the association request

OWE (Opportunistic Wireless Encryption, RFC 8110) is **AKM 18**. Authentication frames stay Open System; the key exchange rides in the **Association Request/Response**.

1. The client puts an **OWE Diffie-Hellman Parameter element** (group number + its public key) in the Association Request.
2. The AP returns its public key in the same element in the Association Response.
3. Both sides derive the **PMK** from the ECDH shared secret with HKDF. The PMKID is a hash of the two public keys.
4. That PMK feeds the usual 4-way handshake.

- **Group 19 is mandatory**, 20 and 21 optional. If the AP doesn't support the group it rejects with status code 77 and the client retries with another.
- **PMF is mandatory.** Enhanced Open certification requires it, so the forged deauths common on open networks are stopped too.
- Public keys are fresh per connection. Every session has a different key, and one user's key can't decrypt another user's traffic. On an open network, **eavesdropping between users** is stopped.

What it **doesn't** stop is clear. There's no authentication, so an attacker's AP performs OWE perfectly well. An active evil twin still works. OWE's goal is "prevent passive eavesdropping"; don't expect more. If you need to verify the other side, **SAE-PK** (Part 2) is the right tool, even with the password posted.

### OWE transition mode: a pair with a hidden SSID

The moment an open network switches to OWE, clients that don't know OWE can't join. So **OWE transition mode** runs two BSSes as a pair:

- **Open BSS**: the visible SSID (e.g. `Cafe-WiFi`), unencrypted. Its beacon carries an **OWE Transition Mode element** (a Wi-Fi Alliance vendor element) naming the BSSID and SSID of its OWE partner.
- **OWE BSS**: a **hidden SSID** (e.g. `Cafe-WiFi-owe`), AKM 18. Its beacon points back to the open BSS with the same element.
- When the user picks `Cafe-WiFi`, an OWE-capable client actually joins the hidden OWE BSS. Others join the open BSS.

```ini
# open BSS
ssid=Cafe-WiFi
owe_transition_ifname=wlan0-1

# OWE BSS (second BSS on the same radio)
bss=wlan0-1
ssid=Cafe-WiFi-owe
ignore_broadcast_ssid=1
wpa=2
wpa_key_mgmt=OWE
rsn_pairwise=CCMP
ieee80211w=2
owe_transition_ifname=wlan0
```

- Transition mode here has the same downgrade as Personal: if an attacker brings up only the open BSS, OWE clients join it unencrypted. Transition Disable **bit 3** prevents this; a client that has used OWE once won't join the open side of that SSID.
- Because of the hidden SSID, scanners show an extra BSSID with an empty SSID. Record it in your inventory so it isn't mistaken for an "unknown hidden AP" during audits.
- Open networks aren't allowed on 6 GHz. A 6 GHz public network has to be **OWE only**.

### The three modes of WPA3-Enterprise

WPA3-Enterprise isn't one thing.

| Mode | AKM | PMF | Ciphers | Meaning |
|---|---|---|---|---|
| WPA3-Enterprise only | 802.1X (AKM 1, 5, etc.) | **required** | CCMP-128 etc. | effectively "WPA2-Enterprise + PMF required" |
| Transition mode | 802.1X | optional | CCMP-128 | allows old clients without PMF |
| **192-bit mode** | **AKM 12 (Suite B 192)** | **required** | **GCMP-256**, BIP-GMAC-256 for management frames | CNSA-grade, aimed at government and finance |

- What most companies need is the first row. The key change is **PMF required**; authentication itself is still EAP, so the EAP method and certificate validation decide security.
- **192-bit mode** aligns every piece: EAP-TLS only, TLS cipher suites from the `TLS_ECDHE_ECDSA_WITH_AES_256_GCM_SHA384` family, certificates using ECDSA P-384 or RSA of 3072 bits or more. Any mismatch fails the connection, so start by checking key type and size on both server and client certificates.

```ini
# hostapd, 192-bit mode in rough outline
wpa_key_mgmt=WPA-EAP-SUITE-B-192
rsn_pairwise=GCMP-256
group_cipher=GCMP-256
group_mgmt_cipher=BIP-GMAC-256
ieee80211w=2
ieee8021x=1
```

### The real weakness is EAP and certificate validation

As [roaming Part 5](/en/posts/wifi-roaming-5-security/) said, fake-AP attacks on Enterprise networks work **when the client doesn't properly validate the server certificate**. With PEAP-MSCHAPv2 in particular:

- Without server validation, a fake RADIUS server collects the MSCHAPv2 response, and that response allows offline password guessing.
- The moment a user clicks "connect" past a certificate warning, they're in the same position.

So the Enterprise side of the WPA3 specification has moved towards strongly requiring **client validation of the server certificate**, even defining a procedure (TOFU-style) for showing the user a first-seen certificate and remembering it when no CA is configured. For operators, though, the right answer is still one thing:

- **Deploy the CA certificate and server domain (`domain_suffix_match` etc.) via MDM.**
- Move to **EAP-TLS** (client certificates) where possible. No password means no password to steal.
- If you keep PEAP/TTLS, enforce CA pinning and domain matching, and don't leave configuration to users.

### The RADIUS leg: behind the AP is a network too

However well the radio side is locked down, a weak link between the AP and the RADIUS server undermines it. **Blast-RADIUS** (CVE-2024-3596), published in 2024, showed that a man in the middle can forge RADIUS/UDP's MD5-based response authenticator and turn an **Access-Reject into an Access-Accept**. The attacker has to be on the path between the AP (NAS) and the RADIUS server, but branch APs reaching a head-office RADIUS server across the internet meet exactly that condition.

- Make the **Message-Authenticator attribute mandatory** on both sides (recent FreeRADIUS, hostapd and others have settings to enforce it).
- Use **RADIUS over TLS (RadSec)** where possible, or at least keep RADIUS traffic inside a management VPN or VLAN.
- Make RADIUS shared secrets long, random and different per AP.

### Checklist

- [ ] Have public open networks moved to OWE (or OWE transition mode)? Is 6 GHz OWE only?
- [ ] In OWE transition mode, is `transition_disable=0x08` on, and is the hidden OWE BSSID recorded in the inventory?
- [ ] Do guidance and policy reflect that OWE doesn't stop evil twins?
- [ ] Is the corporate network at least "WPA3-Enterprise only" (PMF required)?
- [ ] Are the CA certificate and server domain **deployed** to client profiles (no manual user configuration)?
- [ ] Is there a plan to move from PEAP-MSCHAPv2 to EAP-TLS?
- [ ] In 192-bit mode, do server and client certificate key types/sizes and TLS cipher suites meet the requirements?
- [ ] RADIUS: Message-Authenticator required, RadSec or a protected path, unique shared secret per AP

## Wrapping up

Enhanced Open gives "at least per-user encryption on password-less networks", and WPA3-Enterprise gives "PMF and stronger cipher options on corporate networks". Both come with limits to remember: **OWE doesn't verify the other side, and Enterprise is only safe when the client verifies the server.** And the RADIUS leg behind the radio is part of the same network.

The last post is about **checking each part of WPA3 covered so far in captures, and narrowing down the cause when a connection fails**.

> **Check it yourself in a minute — Airlens.** See how the Wi-Fi settings in this post look on the network you are on, the APs around you, and your own device (certificates, DNS) — all on one screen. What each check means is written up in [the Airlens security checks](/en/posts/airlens-security-report/).
>
> 📱 [Get Airlens on Google Play](https://play.google.com/store/apps/details?id=app.airlens) — the checks are **free**; exporting the result as a **PDF to keep or hand over is Pro** (one-time, about US$3.69).

### References

- RFC 8110, Opportunistic Wireless Encryption
- Wi-Fi Alliance, WPA3 Specification (Enterprise modes, 192-bit mode, server certificate validation), Wi-Fi CERTIFIED Enhanced Open
- IEEE 802.11-2020 (AKM 12 and 18, BIP-GMAC-256)
- Goldberg et al., "RADIUS/UDP Considered Harmful" (Blast-RADIUS, USENIX Security 2024), CVE-2024-3596
- hostapd.conf example file (`owe_transition_ifname`, `transition_disable`, `WPA-EAP-SUITE-B-192`, `group_mgmt_cipher`)
