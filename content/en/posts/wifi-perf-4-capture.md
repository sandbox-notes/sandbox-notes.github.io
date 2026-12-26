---
title: "Wi-Fi Performance Deep Dive 4 — Diagnosing from Captures: Reading MCS, Retries and Aggregation in Frames"
date: 2026-12-20T15:10:00+09:00
draft: false
series: ["Wi-Fi Performance Deep Dive"]
tags: ["Wi-Fi", "Performance", "Wireshark", "radiotap", "A-MPDU", "Block Ack", "Retries", "Checklist"]
description: "You don't need to decrypt Wi-Fi to diagnose performance. Signal, MCS and width in the radiotap header, the retry bit, A-MPDU aggregation and Block Ack, and Wireshark's airtime estimate: how to see 'why is it slow' frame by frame. A symptom table and a checklist for the whole series."
---

> This is the last post in "Wi-Fi Performance Deep Dive". After [part 1](/en/posts/wifi-perf-1-numbers/) on reading numbers, [part 2](/en/posts/wifi-perf-2-iperf/) on throughput and [part 3](/en/posts/wifi-perf-3-latency-airtime/) on latency and airtime, this one is about **confirming the cause from captures**.

## Basics: a capture shows what happened

Measurements only give you results. You know "downloads only reach 300 Mbps", but not whether that's **a weak signal, constant failures and resends, or neighbours using the air**. Capturing Wi-Fi directly off the air shows, for every frame, **what rate it was sent at, whether it was a resend, and how much was bundled together**.

### You don't need the contents

Wi-Fi data is encrypted, but performance diagnosis doesn't need the contents. Rate, signal and retry markers live in the unencrypted part (the radio and MAC headers). So you can analyse performance without the password. Of course, only on **your own network and devices**.

### What you need

- A wireless adapter that supports **monitor mode** (a Linux laptop or USB adapter). For accuracy it should receive the same width and stream count as the client you're measuring.
- Wireshark.
- iperf3 running as in part 2 during the capture, so you can match result numbers to frames.

![Performance in captures: MCS and signal from radiotap, the retry bit, A-MPDU and Block Ack](/images/perf-capture-en.svg)

## Specialist notes

### Capture prep

```bash
iw dev wlan0 set type monitor
ip link set wlan0 up
iw dev wlan0 set freq 5180 80 5210      # primary ch 36, 80 MHz
tcpdump -i wlan0 -w perf.pcapng
```

- Management and control frames go out on the primary 20 MHz, but to see data frames the **width and center** must match (for 6 GHz, mind the country and no-IR notes in [6 GHz part 4](/en/posts/wifi6g-4-debug/)).
- If the capture adapter has fewer spatial streams than the client, it often **can't receive 2-stream frames**. If data frames are missing from the capture, suspect this first.
- **OFDMA and MU-MIMO frames** are only partly decodable with ordinary adapters. In that case read them together with client-side stats (`station dump`).
- Put the capture adapter **close to the client being measured**. To avoid mistaking frames the capture adapter missed for "retries", pick a spot that hears both uplink and downlink well.

### radiotap: receive info on every frame

In monitor mode each frame carries a **radiotap header**. Wireshark normalises it and shows it under `wlan_radio`.

| What | Example Wireshark field | Meaning |
|---|---|---|
| Signal strength | `wlan_radio.signal_dbm` | strength as received by the capture adapter (not the client) |
| Data rate | `wlan_radio.data_rate` | this frame's PHY rate (Mbps) |
| MCS, NSS, width | `wlan_radio.11ax.*`, `wlan_radio.11ac.*` | the ingredients of the part 1 formula |
| Airtime estimate | `wlan_radio.duration` | time this frame used the air, including preamble (µs) |
| A-MPDU | `radiotap.ampdu.reference` | same value = same bundle |

Field names vary a little between Wireshark versions. Right-click the item in packet details and choose **Apply as Column** for an easy table view.

### Retries

Frame Control in the 802.11 header has a **Retry bit**, set on resent frames.

```text
wlan.fc.retry == 1                                   # retransmitted frames
wlan.fc.type == 2 && wlan.ta == <AP MAC>             # data sent by the AP
wlan.fc.type == 2 && wlan.ta == <AP MAC> && wlan.fc.retry == 1
```

Draw two lines in **Statistics → I/O Graphs**: all data frames and retried frames. If retries spike together with a throughput dip, it's link quality. If retries stay flat but the frame count itself falls, the sender **isn't getting transmit opportunities** (busy channel, contention).

There's no fixed threshold for a "bad" retry percentage. Rate adaptation deliberately tries higher MCS, so some retries are normal. **Comparing good and bad periods at the same spot** is what's meaningful.

### Aggregation and Block Ack

**A-MPDU aggregation**, the key to efficiency from part 1, looks like this in captures:

- Frames with the same `radiotap.ampdu.reference` form one bundle. The bundle size (frame count) tells you whether aggregation is working.
- After the bundle, the receiver sends a **Block Ack** (`wlan.fc.type_subtype == 0x0019`). Its bitmap marks which frames in the bundle arrived. Many holes in the bitmap mean part of the bundle is getting corrupted.
- Frequent **Block Ack Requests** (`0x0018`) mean the sender isn't getting Block Acks properly and is asking again.

Aggregation stays small for three usual reasons: **little data to send** (small-packet traffic, small TCP window), **a small negotiated maximum aggregate** (check the Association and ADDBA exchanges), or **rate adaptation shrinking bundles to cut failures**.

```text
wlan.fc.type_subtype == 0x000d && wlan.fixed.category_code == 3   # ADDBA request/response (Block Ack setup)
```

### Looking at airtime

Summing Wireshark's `wlan_radio.duration` per transmitter estimates **who used how much air**. Use Statistics → Conversations (WLAN), or add it up directly with `tshark`.

```bash
tshark -r perf.pcapng -Y "wlan_radio.duration" \
  -T fields -e wlan.ta -e wlan_radio.duration \
  | awk '{a[$1]+=$2} END {for (k in a) printf "%s %.1f ms\n", k, a[k]/1000}' | sort -k2 -nr | head
```

If **neighbouring BSSs** rather than your own AP and clients dominate the top, channel congestion is the cause (the same conclusion as part 3's survey dump, confirmed frame by frame). If one of your clients **uses a lot of air at low rates**, that's part 3's performance anomaly.

### Symptom table

| Symptom | What to look at in the capture | Common cause | Fix |
|---|---|---|---|
| Throughput far below link rate | A-MPDU bundle size, Block Ack bitmap | small aggregates, loss within bundles | check TCP parallelism and window, check interference |
| Throughput swings over time | retry ratio, neighbour BSS airtime | neighbour congestion, interference | change channel, adjust width |
| Good signal but low MCS | data rate distribution, retries | interference, hidden nodes, rising noise | change channel, AP placement |
| Only upload is slow | rate and retries of client-sent frames | weak client transmit power or antenna | place APs by uplink (for 6 GHz see [part 3](/en/posts/wifi6g-3-power-afc/)) |
| Latency spikes | gaps between frames, TIM in beacons, power-management bit | client power save, queues | measure with power save separated, SQM/AQM |
| One client slows everyone | airtime per transmitter, that client's rate | a distant client at low MCS | airtime fairness, smaller cells |
| No data frames in the capture | radiotap width/NSS, channel settings | capture adapter not capable enough | adapter with matching capability, check width and center |

### Measure it yourself

- **MCS distribution by distance**: apply the same iperf3 load through 0, 1 and 2 walls and compare the MCS histogram of data frames and the retry ratio
- **Efficiency by width**: throughput ÷ link rate at 20/80/160 MHz
- **Latency under load**: 95th-percentile latency with SQM off/on and power save off/on
- **Aggregate size**: A-MPDU bundle size for bulk TCP versus video-call traffic

### Checklist for the whole series

**Numbers (part 1)**
- [ ] Do you read link rate as width × MCS × streams?
- [ ] Do you compare RSSI with the same device, and SNR where possible?
- [ ] Do you look at transmit and receive link rates separately?

**Throughput (part 2)**
- [ ] Is the iperf3 server on the wired side, with a wired baseline first?
- [ ] Did you measure per direction, single and parallel streams, 30 s+, 3 runs?
- [ ] Did you record conditions (BSSID, channel, RSSI, MCS) with results?

**Latency and airtime (part 3)**
- [ ] Did you measure latency under load and split line-side from wireless?
- [ ] Did you check channel utilization and the neighbours' share?
- [ ] Did you separate the effects of power saving and WMM?

**Captures (part 4)**
- [ ] Does the capture adapter receive the same width and stream count as the client?
- [ ] Did you look at retries, aggregation and airtime per transmitter?
- [ ] Did you cross-check conclusions with client stats (`station dump`)?

## Wrapping up

Performance diagnosis is about breaking numbers down. Throughput is link rate × efficiency; link rate is width × MCS × streams; efficiency splits into aggregation, retries and contention. Captures let you **confirm each of these frame by frame**, without decrypting anything.

The four posts in one line each:

1. [Reading the numbers](/en/posts/wifi-perf-1-numbers/): link rate is a ceiling computed by formula, and SNR sets it.
2. [Measuring throughput](/en/posts/wifi-perf-2-iperf/): wired server, per direction, several runs, record conditions.
3. [Latency and airtime](/en/posts/wifi-perf-3-latency-airtime/): measure latency under load and find where the line gets long.
4. Diagnosing from captures (this post): read MCS, retries, aggregation and airtime from frames.

> **Check it yourself in a minute — Airlens.** See how the Wi-Fi settings in this post look on the network you are on, the APs around you, and your own device (certificates, DNS) — all on one screen. What each check means is written up in [the Airlens security checks](/en/posts/airlens-security-report/).
>
> 📱 [Get Airlens on Google Play](https://play.google.com/store/apps/details?id=app.airlens) — the checks are **free**; exporting the result as a **PDF to keep or hand over is Pro** (one-time, about US$3.69).

### References

- radiotap header definitions (radiotap.org)
- Wireshark documentation: IEEE 802.11 display filter reference, I/O Graphs, WLAN statistics
- IEEE 802.11-2020 (A-MPDU, Block Ack, ADDBA)
- Linux `iw`, `tcpdump` and `tshark` documentation
