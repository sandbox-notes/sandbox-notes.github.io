---
title: "Wi-Fi Performance Deep Dive 3 — Latency and Airtime: Fast, So Why Does It Stutter?"
date: 2026-12-20T15:00:00+09:00
draft: false
series: ["Wi-Fi Performance Deep Dive"]
tags: ["Wi-Fi", "Performance", "Latency", "Bufferbloat", "Airtime", "Channel utilization", "WMM", "Power save"]
description: "The speed test looks fine, but video calls stutter and games spike. How to measure latency under load instead of throughput, how to see how busy the air is with channel utilization and survey dump, why one slow client slows everyone, and how power saving and WMM affect latency."
---

> This is the third post in "Wi-Fi Performance Deep Dive". [Part 1](/en/posts/wifi-perf-1-numbers/) read the numbers and [part 2](/en/posts/wifi-perf-2-iperf/) measured throughput. This one covers what throughput hides: **latency** and **airtime**.

## Basics: speed and responsiveness differ

Speed (throughput) is "how much per second"; latency is "how long from sending to getting a reply". Video downloads care about speed; video calls, games and remote desktops care about **latency and how much it jitters**.

### Why ping spikes when someone downloads

When someone at home starts a big download, other people's game ping often jumps to tens or hundreds of ms. Routers and devices hold outgoing data briefly in **queues (buffers)**. When a big download fills them, your small packets wait at the back of the line. That's **bufferbloat**.

### There's only one air

On Wi-Fi, every device on the same channel **takes turns** talking. A neighbour's router on the same channel joins that rotation. And one far-away device talking slowly holds the air for a long time, so everyone else waits.

### Try this at home

- Keep `ping <router address>` running on one device and start a big download or speed test on another. How far the ping rises is **latency under load**.
- If your router has features like **SQM, smart QoS or gaming priority**, turn them on and repeat the test.

![What creates latency: queues, contention for air, retries, power saving](/images/perf-latency-en.svg)

## Specialist notes

### Measuring latency under load

Ping on an idle network means little. Measure **latency with load applied**.

```bash
# terminal 1: record latency (0.2 s interval)
ping -i 0.2 192.168.0.10 | tee ping.log

# terminal 2: load (download direction, 30 s)
iperf3 -c 192.168.0.10 -R -t 30 -P 4
```

Compare the median before load with the median and 95th percentile under load. A rise of tens of ms or more is a queueing problem. `flent`'s RRUL test automates this idea (up and down load plus latency at once), and there are browser bufferbloat test sites; remember the latter include your internet line.

Latency builds up in one of three places:

- **Line-side queues** (modem, router WAN): when internet downloads fill the line. Fixed with SQM on the router (fq_codel, CAKE) and a rate limit slightly below the line rate.
- **The AP's wireless queues**: when the wireless hop is the bottleneck. Linux mac80211 applies fq_codel-style management to per-station, per-TID queues (together with airtime fairness), which greatly reduced this. It varies a lot by firmware and driver.
- **Client-side queues**: when upload is the bottleneck.

With the iperf3 server on the wired LAN, you leave out the line and see **only the wireless queues** (the setup from part 2).

### Airtime and channel utilization

Wi-Fi is a half-duplex, shared medium, so the real unit of performance is **airtime**, not bits.

There are two ways to see **how busy the channel is**:

1. **BSS Load element**: a value the AP puts in its beacons. It holds the number of associated clients and **channel utilization (0–255, 255 = 100%)**, the share of time the AP measured the channel as busy. Not every AP includes it.
2. **survey dump**: the channel state as seen by your own radio on Linux.

```bash
iw dev wlan0 survey dump
#   frequency:                      5180 MHz [in use]
#   noise:                          -92 dBm
#   channel active time:            1000 ms
#   channel busy time:              420 ms
#   channel receive time:           380 ms
#   channel transmit time:          25 ms
```

`busy / active` is channel utilization. Here it's 42%, mostly **receive** (others talking). My own transmit is only 2.5%, so this channel is busy because of neighbours. Many drivers report cumulative values, so take two readings and use the difference.

As a rule of thumb, waiting and collisions rise steeply as channel utilization climbs. On a latency-sensitive network, **moving to a less used channel** helps more than raising transmit power.

### Why one slow client slows everyone

The same 1500-byte packet sent at MCS 0 (20 MHz, a few Mbps) uses **over 100 times** the airtime of MCS 11 (80 MHz). Wi-Fi's basic channel access (DCF/EDCA) shares **transmit opportunities** fairly, not **time**, so a slow client that sends a lot eats into fast clients' time too (the performance anomaly).

Countermeasures:

- **Airtime fairness**: the AP schedules airtime per client (it can directly control downlink only).
- **Raise the lowest basic rate**: cut slow management and broadcast frames ([roaming part 4](/en/posts/wifi-roaming-4-cell-design/)).
- **Make cells smaller**: hand clients clinging on at low MCS from far away to another AP.

### Retries

Retries hurt throughput and latency at once. After a failure the backoff window grows, so the next attempt is later, and rate adaptation lowers MCS.

```bash
iw dev wlan0 station dump | grep -E "tx packets|tx retries|tx failed"
```

Watch `tx retries / tx packets` over time. If the signal is adequate but retries are high, suspect **interference or hidden nodes** (another transmitter the AP hears but your client doesn't). Part 4 shows how to see this in captures.

### Latency from power saving

Clients switch their radio off often to save battery.

- **Legacy power save (PS-Poll) and DTIM**: the AP holds frames for sleeping clients and announces them in the beacon's TIM. With a DTIM period of 3 and a 100 TU beacon interval, multicast can wait up to about 300 ms.
- **U-APSD, TWT**: wake at agreed times to exchange frames. Good for battery, but packets arriving in between wait.

A phone's ping jumping between tens and hundreds of ms on an idle network is usually **power saving**. Sometimes ping even stabilises under load. When measuring latency, keep the client awake (screen on, plugged in), and measure with power saving on separately for comparison.

### WMM: four queues

WMM (802.11e EDCA) splits traffic into four queues: **voice (VO), video (VI), best effort (BE), background (BK)**. Higher queues wait less and have smaller contention windows. A packet's DSCP value decides which queue it goes to.

- If a video call app marks voice packets DSCP EF (46), they usually go to VO.
- Conversely, marking all traffic with high DSCP removes the benefit and only adds collisions.
- When measuring, you can switch classes with `iperf3 --dscp` and check whether VO ping really rises less than BE ping under load.

```bash
ping -Q 0xb8 -i 0.2 192.168.0.10    # ToS 0xb8 = DSCP 46 (EF) → VO
ping -i 0.2 192.168.0.10            # DSCP 0 → BE
```

### Checklist

- [ ] Did you measure **latency under load** (median, 95th percentile), not idle ping?
- [ ] Did you separate line-side from wireless latency?
- [ ] Did you check channel utilization (BSS Load or survey dump) and the neighbours' share?
- [ ] Are there clients clinging on at low MCS from far away? Is airtime fairness on?
- [ ] Did you watch the retry ratio over time?
- [ ] Did you separate the effect of client power saving in latency tests?
- [ ] Is real-time traffic classified into DSCP/WMM as intended?

## Wrapping up

Throughput is about how fully you fill the air; latency is about **how long the line is**. Lines form in line-side queues, wireless queues, contention, retries and power saving. "Fast but stuttering" means finding which line is long.

The last post shows how to see all this **frame by frame**: reading MCS, retries and aggregation from radiotap in captures, a symptom table for performance problems, and a checklist for the whole series.

> **Check it yourself in a minute — Airlens.** See how the Wi-Fi settings in this post look on the network you are on, the APs around you, and your own device (certificates, DNS) — all on one screen. What each check means is written up in [the Airlens security checks](/en/posts/airlens-security-report/).
>
> 📱 [Get Airlens on Google Play](https://play.google.com/store/apps/details?id=app.airlens) — the checks are **free**; exporting the result as a **PDF to keep or hand over is Pro** (one-time, about US$3.69).

### References

- IEEE 802.11-2020 (EDCA/WMM, BSS Load element, power save, TWT)
- Heusse et al., "Performance Anomaly of 802.11b" (IEEE INFOCOM 2003)
- Høiland-Jørgensen et al., "Ending the Anomaly: Achieving Low Latency and Airtime Fairness in WiFi" (USENIX ATC 2017)
- flent (The FLExible Network Tester) documentation, RRUL test
- Linux `iw` documentation (`survey dump`, `station dump`)
