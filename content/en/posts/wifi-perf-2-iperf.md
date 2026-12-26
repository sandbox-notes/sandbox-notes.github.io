---
title: "Wi-Fi Performance Deep Dive 2 — Measuring Throughput: Using iperf3 Properly"
date: 2026-12-20T14:50:00+09:00
draft: false
series: ["Wi-Fi Performance Deep Dive"]
tags: ["Wi-Fi", "Performance", "iperf3", "TCP", "UDP", "Throughput", "Methodology"]
description: "Speed test sites measure your internet line, not just your Wi-Fi. To measure only the wireless hop: where to put the iperf3 server, TCP or UDP, how many streams, which direction. Common mistakes that ruin results, and a template for recording them."
---

> This is the second post in "Wi-Fi Performance Deep Dive". [Part 1](/en/posts/wifi-perf-1-numbers/) covered how link speed is calculated. This one is about **measuring** real throughput.

## Basics: what does a speed test site measure?

Internet speed test sites measure the whole path: **your device → Wi-Fi → router → internet line → test server**. When the result is low, you can't tell whether Wi-Fi, the line or the test server is to blame.

To measure only Wi-Fi, test against **a wired computer right behind the router**. The tool for that is **iperf3**: run a server on one side, connect from the other, and push as much data as possible.

### The simplest measurement

1. On a PC **wired (LAN) to the router**, start the server: `iperf3 -s`
2. From a laptop or phone (iperf3 app) on Wi-Fi, connect: `iperf3 -c 192.168.0.10`
3. Measure the other direction too: `iperf3 -c 192.168.0.10 -R`

Without `-R` you measure **Wi-Fi device → router (upload)**; with `-R`, **router → Wi-Fi device (download)**. It's normal for the two directions to differ quite a bit (part 1: transmit and receive link rates are separate).

### Rules while measuring

- Measure **at least three times** at the same spot and use the middle value.
- Pause big downloads and video on other devices while measuring.
- Keep the phone screen on. When it turns off, power saving drops the speed.

![iperf3 setup: server on the wired side, measure each direction and TCP/UDP separately](/images/perf-iperf-en.svg)

## Specialist notes

### Test setup

```text
[wireless client] ~~~ Wi-Fi ~~~ [AP] ─── wired (≥ 2.5 GbE recommended) ─── [iperf3 server]
```

- **Put the server on the wired side.** If the server is wireless too, traffic crosses the air twice and the result halves.
- **Check the wired segment isn't the bottleneck** first. If a Wi-Fi 7 client can do 2+ Gbps but the server sits on 1 GbE, you'll cap near 940 Mbps. Run iperf3 wired-to-wired first for a baseline.
- **When the AP also routes**, NAT and firewall processing can bottleneck its CPU. Put the server on the same subnet (same LAN side) as the client to skip routing and NAT.
- **Running the iperf3 server on the AP itself** makes the AP CPU generate packets too, and often reads lower than the wireless can do. Use it only as a reference.

### TCP and UDP

| | TCP | UDP |
|---|---|---|
| Measures | throughput real apps get | loss and jitter at a set send rate |
| Strength | realistic, includes congestion control | sees the wireless limit without congestion control |
| Trap | affected by window size, CPU, congestion control | set the rate too high and you only measure loss |
| Command | `iperf3 -c S -t 30 -P 4` | `iperf3 -c S -u -b 800M -t 30` |

The default measurement is **TCP**. UDP is for "how much loss at this rate?". Raise `-b` step by step to find where loss starts exceeding 1%; that gives a rough ceiling for what the wireless hop handles without congestion control.

### Options to watch

```bash
iperf3 -c S -t 30 -O 3          # 30 s, omit the first 3 s (TCP ramp-up)
iperf3 -c S -P 4                # 4 parallel streams
iperf3 -c S -R                  # server → client (download direction)
iperf3 -c S --bidir             # both directions at once
iperf3 -c S -w 4M               # socket buffer (window) size
iperf3 -c S -J > run1.json      # JSON record
```

- **Give `-t` room.** The default 10 s is short. Rate adaptation needs time to settle and TCP needs time to grow its window. 30 s plus `-O 3` is recommended.
- **`-P` (parallel)**: a single stream can hit a TCP window or single-core processing limit. Measure both 1 and 4; if 4 is much higher, there's a single-flow limit. Report with a thought to how many flows real apps (download managers, streaming) use.
- **`--bidir`**: simultaneous two-way traffic shares the same air, so it's normal for the sum not to exceed one direction alone. It demonstrates that the medium is half-duplex.
- **iperf3 used to be single-threaded.** From 3.16 it uses a thread per stream. Measuring several Gbps on an old version makes iperf3 itself the bottleneck. Check with `iperf3 --version`.

### Common mistakes that ruin results

- **Background limits on phone apps**: when the screen turns off or the app goes to the background, the OS throttles networking.
- **Laptop power saving**: on battery, wireless power saving hurts throughput and latency. Measure plugged in, in high-performance mode.
- **VPNs and security software**: packet inspection maxes out the CPU first.
- **Roaming or band moves mid-test**: if band steering moves you from 6 to 5 GHz, results mix. Record BSSID and channel before and after.
- **A single run**: wireless swings by tens of percent even at the same spot. Run at least 3 times and record median, min and max.
- **Confusing line asymmetry**: when comparing with a speed test site on a plan with different upload and download speeds, it's easy to blame the difference on wireless. iperf3 doesn't cross the line, so it avoids this.

### Recording template

Comparable measurements start with recording the conditions.

```text
time | spot (walls) | client | AP + firmware | band/channel/width | BSSID
RSSI / noise | tx/rx link rate (MCS, NSS)
TCP up P1 / P4 | TCP down (-R) P1 / P4 | median of 3 (min–max)
notes (retries, roaming, number of nearby APs)
```

Logging `iw station dump` from part 1 once per second alongside iperf3 lets you later match a throughput dip to **whether MCS fell or retries rose**.

```bash
while true; do date +%T; iw dev wlan0 station dump | grep -E "signal:|tx bitrate|rx bitrate|tx retries|tx failed"; sleep 1; done > link.log &
iperf3 -c S -t 30 -O 3 -R -J > dl.json
```

### Checklist

- [ ] Is the iperf3 server on the wired side, with a wired baseline measured first?
- [ ] Did you measure upload and download (`-R`) separately?
- [ ] 30 s or more, first seconds omitted, median of 3 or more runs?
- [ ] Did you measure both single and parallel streams?
- [ ] Did you confirm BSSID and channel were the same before and after?
- [ ] Did you record RSSI, MCS and conditions with the results?

## Wrapping up

Wi-Fi performance becomes a comparable number only when you measure **against a wired server, per direction, several times**. TCP shows reality; UDP shows limits. And **recording the conditions** matters as much as the result.

Yet even with good throughput, video calls can stutter and games can spike. The next post is about **latency** rather than throughput, plus airtime and channel congestion.

> **Check it yourself in a minute — Airlens.** See how the Wi-Fi settings in this post look on the network you are on, the APs around you, and your own device (certificates, DNS) — all on one screen. What each check means is written up in [the Airlens security checks](/en/posts/airlens-security-report/).
>
> 📱 [Get Airlens on Google Play](https://play.google.com/store/apps/details?id=app.airlens) — the checks are **free**; exporting the result as a **PDF to keep or hand over is Pro** (one-time, about US$3.69).

### References

- iperf3 documentation and release notes (ESnet): `-O`, `-P`, `--bidir`, multithreading (3.16)
- RFC 6349, Framework for TCP Throughput Testing
- Linux `iw` documentation (`station dump`)
