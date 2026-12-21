---
title: "What a Wi-Fi Analyzer Misses When It Only Shows Signal — The Security Checks in Airlens Reports"
date: 2026-12-21T09:00:00+09:00
draft: false
series: ["Building Airlens"]
tags: ["Airlens", "Wi-Fi security", "security check", "PMF", "WPA3", "evil twin", "certificates", "DNS"]
description: "Most Wi-Fi analyzers show signal and channels. The risks usually hide in configuration. An Airlens report puts the security checks for nearby APs and for this device on one page. What it checks, why, and where it stops."
---

> This is the second post in "Building Airlens". The [first](/en/posts/airlens-store-launch/) covered getting the app into the stores. This one covers what I think is the most important feature in it: the **security checks**, and the **report** that carries them. **Basics** first, then **specialist notes**.

## Basics: risk doesn't show up on a signal graph

Open a Wi-Fi analyzer and you usually get signal strength, channels, and which router is loudest. Good for speed problems. But **security problems appear nowhere on that screen.**

None of these can be told apart on a signal graph:

- The café network shows up **twice**. One has a password, one doesn't. Same name, so your phone may join either. Is the open one really the café's?
- Your home router runs WPA2 with **Protected Management Frames (PMF)** off. Anyone nearby can then knock you off the network over and over with one forged frame.
- A **CA certificate** you installed years ago for a work VPN or some app is still on the phone. That CA can make any site's certificate look genuine.
- After switching networks, your **DNS goes out unencrypted** to whatever server the network hands out. Anyone on the same Wi-Fi can see which sites you look up.

All of these are **configuration problems**, and most people don't know such checks exist. If the signal is good, they assume everything is fine.

![Airlens report security checks — 9 for nearby APs, 11 for this device](/images/airlens-report-security-en.svg)

### Two things Airlens looks at

Airlens splits the checks in two:

1. **Nearby APs**: judged only from the beacons the phone received (the self-introduction a router sends about every 0.1 s). No need to connect. It looks for WEP, legacy TKIP, missing PMF, WPS, open networks, and **one name broadcast both protected and open**.
2. **This device**: the current connection and the phone's settings. User-installed certificates, a proxy set by the network, whether DNS is encrypted, screen lock, wireless debugging.

Results come in three levels: **critical, warning, informational**. Critical means avoid it now (an open twin of a protected network, WEP). Warning means a setting to fix. Informational is state worth knowing. Each item says **why it matters** and **where to fix it** (for example "Settings > Security and privacy > View certificates > User").

### The report: a record you can hand over

The Security tab shows the result for where you stand right now. The **report** (PDF, a paid Pro feature) keeps it as a document, for whoever surveyed a site to hand to a client or an admin. Its "Security findings" section opens with one line like this (numbers are an example):

> 41 access points examined: 1 critical, 3 warnings, 12 informational.

The order below that is deliberate:

- **Criticals** are printed one by one, in full. They are rare and each is a different story.
- **Warnings** are grouped by kind, with the affected APs listed. On a real site, one "no PMF" warning against 41 APs once took four of a seven-page report and buried everything that mattered.
- **Informational** items are counted. Device-side ones (VPN active, sign-in required) are printed separately.

### Remember just this

- A good signal doesn't mean safe. If a network with **the same name and no password** shows up beside yours, don't join it.
- Router: **WPA3** (or WPA2-AES), **PMF on**, **WPS off**.
- Open the phone's **user certificates** list once. If you don't remember installing something, remove it.
- Turn on **Private DNS** so DNS doesn't leak when you change networks.

## Specialist notes

### Nearby AP checks: what beacons alone can tell you

Every AP check uses only the **IEs in passive scan results**. No extra probes, no association.

| Check | Level | Basis | Why it matters |
|---|---|---|---|
| Same SSID, protected + open | Critical | WPA2+ and Open/WEP coexist in one SSID group | The classic credential-harvesting evil twin. A client that lands on the open side gets a captive portal asking for the password |
| WEP | Critical | Privacy bit, no RSN/WPA IE | Key recovered in minutes |
| TKIP / WPA1 | Warning | WPA IE, or TKIP in RSN pairwise | Pre-802.11i key management; also caps rates at 11g |
| No PMF | Warning | RSN present, RSN Capabilities MFPC = 0 | One forged Deauth/Disassoc disconnects a client |
| Same SSID/band, other vendor | Warning | BSSID OUI comparison (locally administered excluded) | On a single-vendor network, the other radio isn't yours |
| Beacon fingerprint differs | Info | Same vendor, two or more groups with different IE order / vendor IE (OUI+subtype) set | Usually firmware differences; worth checking where all APs should match |
| WPA3 transition mode | Info | AKM offers SAE and PSK | Clients can be pulled down to WPA2 ([WPA3 ②](/en/posts/wpa3-2-transition/)) |
| WPS | Info | WPS IE advertised | Known offline attacks on PIN enrollment |
| Open | Info | No security | Anyone in range reads it. OWE fixes this ([WPA3 ③](/en/posts/wpa3-3-owe-enterprise/)) |

**The comparison unit matters.** Vendor and fingerprint checks compare only within **the same SSID and the same band**. Dual-band APs normally send different IE sets on 2.4 and 5 GHz, so mixing bands floods you with false positives. The downgrade check alone ignores band: WPA2 on 5 GHz and open on 2.4 GHz is still one name to the client.

**A beacon fingerprint is structure, not content.** APs of the same model and firmware send the same IEs in the same order with the same vendor extensions. So the fingerprint is built from IE ID order plus vendor IE OUI and subtype only. Contents like BSS Load and TIM change every beacon and would make it unstable. The first version flagged "same SSID, different Wi-Fi generations" instead, and it fired on every ordinary dual-band router, so it went.

**Why locally administered addresses are dropped.** Modern APs use virtual MACs with the locally administered bit (0x02 in the first octet) for multi-BSSID and guest SSIDs. Their "OUI" says nothing about the vendor and would show up as "another vendor".

**When PMF warnings swamp the report.** If all 41 APs in one office lack PMF, that's 41 warnings. The report folds them into one block, "No management frame protection — 41 APs". To the person surveying, one fact needing **one fix (PMF optional or better on the controller)** beats 41 identical paragraphs.

### Device checks: trust along the path

The device side asks "who on this network can see my traffic?" It reads Android `LinkProperties`, the user trust store, and developer option state.

| Check | Level | Meaning |
|---|---|---|
| User-installed CA | Warning | Can issue a certificate for any domain. Since Android 7 apps don't trust the user store by default, but some browsers and apps that opt in still give it a MITM path |
| Network-set proxy | Warning | Apps that follow the system proxy route through that box. Expected on corporate networks, suspicious on public ones |
| Plaintext DNS | Warning | Queries visible to every device on the Wi-Fi, and spoofable |
| No screen lock | Warning | The hardware keystore has nothing to bind credentials to |
| Wireless debugging on | Warning | Pairing is required, but the port is open to the whole Wi-Fi |
| DNS off-network | Info | DHCP hands out a resolver outside the local subnet; its operator sees every query |
| Opportunistic DNS encryption | Info | DoT if the resolver supports it, silently plaintext if not |
| VPN / captive portal / expired CA / USB debugging | Info | Context about the path and the device state |

This is why AP checks and device checks share **one report**. An evil twin is dangerous after the client joins. What the attacker can then do (spoof DNS, force a proxy, run a captive portal) and the device conditions that let it work (plaintext DNS, a user CA) are only visible from the device side. You need both to say how exposed this device is on this network.

### Limits: what it does not claim

- **It is passive observation.** It reads beacon contents, so it is not proof that an attack happened. Other-vendor warnings are normal on mixed-vendor deployments, and fingerprint mismatches are usually firmware. Each item carries the "this is normal when…" condition for that reason.
- **Beacons can be forged.** A fake AP copying the same vendor OUI and the same IE layout won't be distinguished here. Catching that needs observation over time or wired-side information.
- **The IEs come from the device.** Judgement is limited to the IEs Android passes up. Things that scan poorly, like hidden SSIDs or 6 GHz-only APs, are seen less ([6 GHz ②](/en/posts/wifi6g-2-discovery/)).
- **The Security tab is free; report export is Pro.** Every check you can look at is free. It is the reason to install the app, so hiding it would make no sense. Only keeping and handing over the result as a document is paid.
- **Not on Windows yet.** Security checks and reports are currently in the Android app.

### Checklist

- ☐ No protected and open network under the same SSID
- ☐ My AP uses WPA3 (or WPA2-AES) with TKIP and WEP off
- ☐ PMF at least optional (capable); required if WPA3-only
- ☐ WPS off
- ☐ On a single-vendor network, no other-vendor BSSIDs on the same SSID and band
- ☐ No unknown CA in the device's user certificates
- ☐ Private DNS set to a named resolver
- ☐ Wireless debugging off when not in use

## Wrapping up

You feel slow Wi-Fi immediately. A bad security setting feels like nothing, so unless you look for it, it stays. Airlens's security checks exist to put those silent problems on screen, and the report exists to keep and hand them over.

The concepts from the earlier series turn into concrete checks here: transition mode in [WPA3 ②](/en/posts/wpa3-2-transition/), PMF and deauth in [Roaming ⑤](/en/posts/wifi-roaming-5-security/), Enhanced Open in [WPA3 ③](/en/posts/wpa3-3-owe-enterprise/).

### References

- IEEE Std 802.11-2020 (RSN element, RSN Capabilities MFPC/MFPR, 9.4.2.25)
- Wi-Fi Alliance, WPA3 Specification v3.x (Transition Mode, Transition Disable)
- Android developer docs: Network security configuration (user CA trust defaults, Android 7+), Private DNS
- Airlens implementation: `ThreatDetector` (nearby APs), `PostureScanner` (device), `PdfReport.security` (report layout)
- Google Play: <https://play.google.com/store/apps/details?id=app.airlens>
