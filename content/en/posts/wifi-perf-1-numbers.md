---
title: "Wi-Fi Performance Deep Dive 1 — Reading the Numbers: RSSI, SNR, MCS, Link Rate"
date: 2026-12-20T14:40:00+09:00
draft: false
series: ["Wi-Fi Performance Deep Dive"]
tags: ["Wi-Fi", "Performance", "RSSI", "SNR", "MCS", "Link rate", "PHY rate"]
description: "Where does 'link speed 1201 Mbps' in your Wi-Fi settings come from, and why is real throughput well below it? RSSI versus SNR, how MCS is chosen, a formula to compute PHY rate yourself, and what gets lost between that number and real throughput."
---

> This is the first post in a new series, "Wi-Fi Performance Deep Dive". The [roaming](/en/posts/wifi-roaming-1-basics/), [MLO](/en/posts/wifi7-mlo-1-structure/), [WPA3](/en/posts/wpa3-1-sae/) and [6 GHz](/en/posts/wifi6g-1-band/) series all said "measure it" more than once. This series is about **measuring properly**. The order is: 1) reading the numbers → 2) measuring throughput (iperf3) → 3) latency and airtime → 4) diagnosing performance from captures. The first half of each post is **basics**; the second half is **specialist notes**.

## Basics: four numbers on the screen

Wi-Fi details usually show numbers like these:

- **Signal strength (RSSI)**: e.g. −55 dBm. How strong the received signal is. Closer to 0 is stronger. The −50s are excellent; below −70 things start slowing; around −80 drops are likely.
- **Noise**: e.g. −92 dBm. The background radio noise around you. Not every device shows it.
- **Link speed**: e.g. 1201 Mbps. The **speed of the radio signal itself** right now. Not your internet speed.
- **Channel and width**: e.g. channel 36, 80 MHz.

### A strong signal doesn't mean fast

What matters more than signal strength is **how far the signal sits above the noise**. That's **SNR** (signal-to-noise ratio). Signal −55 dBm and noise −92 dBm gives an SNR of 37 dB. The same −55 dBm is slower in a noisy place.

### Real speed is well below link speed

At a link speed of 1201 Mbps, real downloads come out well below that. Before sending, Wi-Fi waits its turn, exchanges acknowledgements, and resends on failure. Because of this **overhead**, link speed is only a ceiling: "at most this much". And if your internet line is slower, the line is the ceiling.

### Try this at home

- Note **signal strength and link speed** next to the router, one room away, and two rooms away. You'll see link speed fall in steps with distance.
- At the same spot, turning the phone or cupping it in your hand easily changes a few dB. That's why you hold position fixed when measuring.

![From signal strength to real throughput: SNR → MCS → PHY rate → overhead → throughput](/images/perf-numbers-en.svg)

## Specialist notes

### RSSI, noise, SNR

- **RSSI** was originally a chip-specific relative value, but most drivers today report **received power converted to dBm**. Calibration differs by chip, antenna and driver, so **absolute comparisons between devices are off by a few dB**. It's safest for comparing locations with the same device.
- The **noise floor** is thermal noise (about −101 dBm at 20 MHz) + receiver noise figure + ambient interference. Doubling channel width raises thermal noise by 3 dB. 80 MHz has 6 dB more noise than 20 MHz, so **at the same RSSI, a wider channel has 6 dB less SNR**.
- **SNR = RSSI − noise**. What actually decides MCS is SNR (strictly, SINR including interference). Interference often doesn't show up in the noise reading, so if "SNR is good but it's slow", suspect interference or a busy channel (part 3).

### MCS: how many bits per symbol

MCS (Modulation and Coding Scheme) is a **modulation and code rate** pair.

| MCS | Modulation | Code rate | Bits per subcarrier (before coding) |
|---|---|---|---|
| 0 | BPSK | 1/2 | 1 |
| 1 | QPSK | 1/2 | 2 |
| 2 | QPSK | 3/4 | 2 |
| 3 | 16-QAM | 1/2 | 4 |
| 4 | 16-QAM | 3/4 | 4 |
| 5 | 64-QAM | 2/3 | 6 |
| 6 | 64-QAM | 3/4 | 6 |
| 7 | 64-QAM | 5/6 | 6 |
| 8 | 256-QAM | 3/4 | 8 |
| 9 | 256-QAM | 5/6 | 8 |
| 10 | 1024-QAM | 3/4 | 10 |
| 11 | 1024-QAM | 5/6 | 10 |
| 12 (Wi-Fi 7) | 4096-QAM | 3/4 | 12 |
| 13 (Wi-Fi 7) | 4096-QAM | 5/6 | 12 |

Higher MCS packs more bits into each point, so the points sit closer together and **need higher SNR**. Roughly, each step up needs a few dB more; 1024-QAM wants a clean signal in the mid-to-high 30s dB, 4096-QAM around 40 dB. Actual requirements vary by chip, so treat these as rough guides.

Client and AP keep changing MCS with a **rate adaptation** algorithm: step up when success is high, step down when failures rise. Linux's Minstrel family is the classic example.

### Computing PHY rate yourself

Link speed can be calculated. For Wi-Fi 6 (HE):

```text
PHY rate = data subcarriers × bits per subcarrier × code rate × spatial streams / symbol time

HE data subcarriers:  20 MHz 234 · 40 MHz 468 · 80 MHz 980 · 160 MHz 1960
HE symbol time:       12.8 µs + GI (0.8 / 1.6 / 3.2 µs)

e.g. 80 MHz, MCS 11, 2 streams, GI 0.8 µs
   980 × 10 × 5/6 × 2 / 13.6 µs = 1201 Mbps
e.g. 160 MHz, same conditions
   1960 × 10 × 5/6 × 2 / 13.6 µs = 2402 Mbps
```

Numbers like 1201, 2402 and 2882 (Wi-Fi 7, 160 MHz, MCS 13, 2 streams) all come from this formula. In reverse, from a link speed you can work out **whether MCS, width or stream count dropped**. For example, around 600 Mbps at 80 MHz 2 streams means either MCS 11 on one stream, or two streams with MCS fallen to around 7. If the driver shows MCS and NSS separately (Linux `iw dev wlan0 station dump`), you can see it directly.

```bash
iw dev wlan0 station dump | grep -E "signal|tx bitrate|rx bitrate"
#   signal:         -54 dBm
#   tx bitrate:     1200.9 MBit/s 80MHz HE-MCS 11 HE-NSS 2 HE-GI 0 HE-DCM 0
#   rx bitrate:     960.7 MBit/s 80MHz HE-MCS 9 HE-NSS 2 HE-GI 0 HE-DCM 0
```

**Transmit and receive link rates are separate.** The receive side (AP → client) and transmit side (client → AP) differ in transmit power and antennas, so MCS settles differently. When only one number is shown, it's usually the rate of the last received frame.

### Between PHY rate and throughput

What's lost between PHY rate and real TCP throughput:

- **Channel access wait**: DIFS/AIFS and random backoff. Tens of µs per transmission.
- **Preamble**: tens of µs before each PPDU. The shorter the data, the bigger its share.
- **Acknowledgement**: Block Ack and SIFS.
- **Headers**: MAC header, encryption (CCMP/GCMP) header and MIC, LLC/SNAP, IP/TCP headers.
- **Retransmissions**: failed MPDUs sent again.
- **Contention**: other clients and other BSSs on the same channel share the air (part 3).

The key to reducing these losses is **aggregation (A-MPDU)**. Bundling dozens of frames each time you win the channel pays the wait, preamble and acknowledgement costs once. So at the same PHY rate, **bulk TCP transfers that aggregate well** reach a fairly large share of PHY rate, while traffic of small packets gets much less. The ratio varies widely with conditions, so rather than trusting a fixed "X% of link speed", measure it (part 2).

### Checklist

- [ ] Do you compare signal strength with the same device in the same position?
- [ ] If you can see noise, do you judge by SNR (wider channels have more noise)?
- [ ] Do you read link speed as width, MCS and stream count?
- [ ] Do you look at transmit and receive link rates separately?
- [ ] Are you avoiding mistaking link speed for internet speed?

## Wrapping up

The link speed on screen is a ceiling calculated from **width × MCS × streams**, and SNR sets that ceiling. Real speed is shaved below it by waiting, acknowledgements, retries and contention. Reading the numbers this way starts to separate "it's slow" into **a signal problem, a width problem, or a busy channel**.

The next post is about **measuring real throughput properly**: the limits of speed test sites, iperf3's TCP, UDP, direction and parallel options, and common mistakes that ruin results.

> **Check it yourself in a minute — Airlens.** See how the Wi-Fi settings in this post look on the network you are on, the APs around you, and your own device (certificates, DNS) — all on one screen. What each check means is written up in [the Airlens security checks](/en/posts/airlens-security-report/).
>
> 📱 [Get Airlens on Google Play](https://play.google.com/store/apps/details?id=app.airlens) — the checks are **free**; exporting the result as a **PDF to keep or hand over is Pro** (one-time, about US$3.69).

### References

- IEEE 802.11ax-2021 (HE MCS, data subcarrier counts, GI)
- IEEE 802.11be (MCS 12 and 13, 4096-QAM)
- Linux `iw` documentation (bitrate notation in `station dump`)
- Minstrel rate adaptation documentation (Linux mac80211)
