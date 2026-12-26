---
title: "6 GHz Deep Dive 3 — Transmit Power and AFC: Why Wider Channels Go Further"
date: 2026-12-20T14:20:00+09:00
draft: false
series: ["6 GHz Deep Dive"]
tags: ["6GHz", "LPI", "Standard Power", "VLP", "AFC", "PSD", "EIRP", "Coverage"]
description: "6 GHz transmit power is set not as 'so many dBm total' but as 'so many dBm per MHz', so wider channels get more total power. Low-power indoor (LPI), standard power (SP) through AFC, very low power (VLP), why clients must talk quieter than APs, and how AFC handles location."
---

> This is the third post in "6 GHz Deep Dive". [Part 1](/en/posts/wifi6g-1-band/) covered channels and [part 2](/en/posts/wifi6g-2-discovery/) discovery and security. This one covers **transmit power rules**, the answer to "why does 6 GHz drop so quickly?". Power figures differ by country and have changed over time, so this post uses **the US FCC rules as the example** to explain the structure. For real designs, use the current rules where you install.

## Basics: someone already uses 6 GHz

6 GHz wasn't empty land set aside for Wi-Fi. **Fixed microwave links** (point-to-point radio between buildings for carriers and utilities), **satellite uplinks** and broadcast links were already there. Wi-Fi came in on condition that it doesn't interfere with them. That condition is the **transmit power class**.

### Three classes

- **Low-power indoor (LPI)**: indoors only, at low power. The premise is that walls block signals from leaking outside. Most home 6 GHz routers are this class.
- **Standard power (SP)**: stronger, for outdoors or large spaces. In return the AP must send its location to an online system called **AFC** and receive the channels and power it may use there.
- **Very low power (VLP)**: very weak, but usable anywhere indoors or out. It's meant for portable devices like phone hotspots or AR glasses.

### So 6 GHz is for short range

Home LPI routers often have lower power limits than on 5 GHz, and 6 GHz gets through walls a bit less. On top of that, the phone must transmit **even more quietly** than the router (see the notes). So you can get a situation where the phone hears the router but the router can't hear the phone, and the link drops. To use 6 GHz throughout a home you effectively need **an AP close to each room**: a mesh or multi-AP setup.

![6 GHz power classes, maximum EIRP by channel width, and the AFC flow](/images/6g-power-en.svg)

## Specialist notes

### Power set by PSD

5 GHz mostly limits **maximum EIRP over the whole channel** (say 23 dBm). Widen from 20 MHz to 80 MHz and the total limit stays the same, so the same power spreads wider, **energy per MHz drops**, and range shrinks.

6 GHz limits **power spectral density (PSD, dBm/MHz)**. There's also a total EIRP cap, but PSD usually binds first.

```text
max EIRP (dBm) = min( PSD + 10·log10(width in MHz),  EIRP cap )

US LPI AP: PSD 5 dBm/MHz, cap 30 dBm
  20 MHz  : 5 + 13.0 = 18 dBm
  40 MHz  : 5 + 16.0 = 21 dBm
  80 MHz  : 5 + 19.0 = 24 dBm
  160 MHz : 5 + 22.0 = 27 dBm
  320 MHz : 5 + 25.1 = 30 dBm  (equals the cap)
```

The result is the opposite of intuition: **the wider the channel, the more total power.** Energy per MHz stays the same, so the 5 GHz rule of thumb that "wide channels don't reach far" doesn't hold on 6 GHz. Conversely, **narrowing to 20 MHz doesn't add range.** Narrowing channels isn't a fix for poor 6 GHz coverage; narrow them only when interference is the problem.

### Classes compared (US FCC example)

| Class | AP PSD | AP EIRP cap | Client PSD | Client EIRP cap | Conditions |
|---|---|---|---|---|---|
| LPI | 5 dBm/MHz | 30 dBm | −1 dBm/MHz | 24 dBm | indoor only, U-NII-5 to 8 |
| SP | 23 dBm/MHz | 36 dBm | 17 dBm/MHz | 30 dBm | AFC required, U-NII-5 and 7 |
| VLP | −5 dBm/MHz | 14 dBm | −5 dBm/MHz | 14 dBm | indoor and outdoor, portable |

LPI APs also carry equipment conditions. In the US these include **no weatherproof enclosure, no battery power, and integrated antennas**. It enforces "don't put this outdoors" through the device's form. Putting an indoor 6 GHz AP in an outdoor enclosure can break the rules.

### Why clients talk quieter than APs

Under LPI a client must transmit at a PSD **6 dB below** the AP's. And a client may transmit on 6 GHz **only under an AP's control**. A client that hasn't heard an AP beacon can't start talking on 6 GHz on its own (the same idea as the probe restrictions in part 2).

In design terms, those 6 dB are a straight **loss in the uplink budget**.

```text
                 downlink (AP→client)   uplink (client→AP)
LPI 80 MHz       24 dBm                 18 dBm
difference                              −6 dB
```

In free space, 6 dB is roughly half the distance. That's where the typical 6 GHz symptom comes from: the AP beacon is heard fine (two or three bars), but uplink retries climb and the link drops. Set cell edges based on **the RSSI at which the AP hears the client**.

Frequency costs a little too. Free-space loss alone is `20·log10(6.5/5.5) ≈ 1.5 dB` worse going from 5.5 GHz to 6.5 GHz, and indoor wall attenuation can widen the gap further depending on materials. The default assumption is "in the same home, the 6 GHz cell is smaller than the 5 GHz cell".

### TPE: how the client learns its limit

The AP announces the maximum power clients in this BSS must respect with the **Transmit Power Envelope (TPE)** element in its beacons. On 6 GHz, TPE comes in **PSD form** and can give a value per 20 MHz. The 6 GHz Operation Information in HE Operation carries **Regulatory Info** (which of LPI, SP or VLP). The client combines these with its own country's rules to set its transmit power.

The **20 MHz PSD** value in the RNR from part 2 serves the same purpose. Before moving to 6 GHz, the client can estimate how loudly that AP will talk and decide whether to go.

### AFC: send your location, get permission

An AP using standard power (SP) must ask an **AFC (Automated Frequency Coordination) system**.

1. The AP sends its **location** (latitude, longitude, height, and their **uncertainty**), its certification ID and serial number to the AFC system. The Wi-Fi Alliance AFC interface spec is JSON over HTTPS.
2. The AFC system checks a database of incumbents around that location (microwave link receivers and so on) with a propagation model, and returns a **list of maximum PSD/EIRP per frequency range and channel**.
3. The AP transmits at standard power only within that list. Responses have a validity period, and US rules require re-checking **at least once a day**. If it can't renew, after a defined grace period it must stop SP and drop to LPI levels.

The larger the location uncertainty, the larger the area AFC must compute conservatively, giving **fewer channels and lower power**. So SP APs use built-in GPS or a surveyed location entered at install, and APs deep indoors sometimes can't get a GPS fix and can't use SP.

### AFC from a security and operations angle

AFC **trusts the location the AP reports**.

- **Integrity of location**: if the location is wrong (a config mistake or spoofed GPS), the AP can transmit too much power near an incumbent. The harm falls on the **microwave link operator**, not Wi-Fi users, and the liability on whoever runs the equipment. So the rules require devices to report how they determined location and its uncertainty honestly, and to be designed so users can't change it at will.
- **Availability of the AFC connection**: if the AP can't reach the AFC server, SP stops. If a management firewall blocks the AFC endpoint or a certificate chain expires, outdoor 6 GHz coverage quietly shrinks one day. Monitor **AFC response success and the last renewal time**.
- **Certificates and trust**: AP and AFC system authenticate each other over TLS. If the AP reaches AFC through the vendor's cloud, that cloud account and connection effectively become a precondition for outdoor coverage.

### Design takeaways

- **Indoor homes and offices**: design small cells for LPI. Space APs more densely than for 5 GHz, based on uplink RSSI.
- **Channel width**: don't narrow it for coverage. Drop 160 → 80 MHz only when many APs overlap.
- **Outdoors and large venues**: you need SP and AFC. First check whether your country allows SP and whether the device is AFC-certified there.
- **Direct links between portable devices** (e.g. phone → glasses): that's VLP territory. Assume a range of a few metres.

### Checklist

- [ ] Does the AP's regulatory class (LPI, SP, VLP) match where it's installed (indoor or outdoor)?
- [ ] Do the beacon's TPE and Regulatory Info match the real class?
- [ ] Are cell edges set by **uplink** RSSI (the client as heard by the AP), not downlink?
- [ ] Are you avoiding narrowing channel width to fix coverage?
- [ ] For SP: do you monitor AFC response success and last renewal, and does the management network allow AFC traffic?
- [ ] For SP: are the AP's location and uncertainty entered accurately?

## Wrapping up

Two things sit at the core of 6 GHz power rules. Limits are **per MHz**, so wide channels aren't penalised. And indoors, power is low and clients are lower still, so **cells are small**. Going outdoors means reporting your location to AFC and getting permission: the first time radio rules ask "where are you?" in real time.

The last post is about **checking all this in the field**: preparing to capture 6 GHz, diagnosing "6 GHz doesn't show / won't connect / drops quickly" by symptom, and a checklist for the whole series.

> **Check it yourself in a minute — Airlens.** See how the Wi-Fi settings in this post look on the network you are on, the APs around you, and your own device (certificates, DNS) — all on one screen. What each check means is written up in [the Airlens security checks](/en/posts/airlens-security-report/).
>
> 📱 [Get Airlens on Google Play](https://play.google.com/store/apps/details?id=app.airlens) — the checks are **free**; exporting the result as a **PDF to keep or hand over is Pro** (one-time, about US$3.69).

### References

- US FCC 6 GHz Report and Order (FCC 20-51), 47 CFR Part 15 Subpart E, and the follow-up order on VLP (2023)
- Wi-Fi Alliance, AFC System to AP Interface Specification
- IEEE 802.11ax-2021 (Transmit Power Envelope, Regulatory Info in 6 GHz Operation Information)
- Korea Ministry of Science and ICT technical standards for 6 GHz unlicensed devices
