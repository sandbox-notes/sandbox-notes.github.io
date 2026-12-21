---
title: "Shipping Airlens: One Developer, Google Play and the Microsoft Store"
date: 2026-12-18T09:00:00+09:00
draft: false
series: ["Building Airlens"]
tags: ["Airlens", "Google Play", "Microsoft Store", "Android", "Windows", "Wi-Fi 7", "indie dev"]
description: "I released the Airlens Wi-Fi analyzer on Google Play (Android) and the Microsoft Store (Windows) from a personal account. The 12-tester, 14-day rule, one rejection, a title search could not find, and MSIX packaging - both stores compared in the order I hit them."
---

> The first post in the "Building Airlens" series. I shipped the same app to Android and Windows, so I went through both stores. The Windows features are covered in more detail in [Airlens for Windows](/en/posts/airlens-windows-release/).

## Introduction

When you build and test access points, you often need to see what an AP is putting in its beacons, from your phone. Most Android Wi-Fi analyzers stop at signal bars and a channel graph. Hold one up to a Wi-Fi 7 AP and it will not tell you whether its links are bound by MLO, whether it runs 320 MHz, or whether puncturing is on.

So I built one: **Airlens**. The Android app started closed testing in October and went **live on Google Play on November 30**. The Windows app, built so I could use it on a laptop, went **live on the Microsoft Store on December 7**. Both are published from a **personal account**, not a company one.

The short version: the two stores were nothing alike. Google Play took about six weeks and one rejection. The Microsoft Store passed in two days with no rejection.

## What Airlens does (Android)

![Nearby networks: band, channel, width, generation and security on one line](/images/airlens-android-01-networks.png)

- **Beacon decoding**: security (WPA2/WPA3, PMF), 802.11k/v/r roaming support, BSS Load (channel utilization), channel width and DFS, read straight from the beacon's information elements.
- **Wi-Fi 7**: 320 MHz, 4K-QAM, preamble puncturing, and the MLD address that groups one AP's 2.4/5/6 GHz links. When connected, it shows how many of those links the phone actually brought up.
- **Roaming analysis**: every move between APs is logged, classified as a full re-authentication or a fast transition (FT) by whether a 4-way handshake happened, with the time it took in milliseconds.
- **Walk test and reports**: one sample per second while walking, exported as PDF or CSV (paid Pro).

![Wi-Fi 7 screen: three 2.4/5/6 GHz links bound to one MLD](/images/airlens-android-04-wifi7.png)

No account, no ads, no analytics SDK. Apart from a speed test the user starts, nothing leaves the phone.

> Every network name and MAC address in these screenshots is synthetic. A demo build (`-PdemoNames=true`) swaps the names and leaves the measurements alone. A BSSID resolves to coordinates in public location databases, so a real screenshot would give away where it was taken.

## Google Play: about six weeks

### 1. Personal accounts start with closed testing

A personal developer account created after 2023 cannot go straight to production. **At least 12 testers must stay opted in to a closed test for 14 consecutive days** before the production application unlocks.

What I got wrong at first:

- **12 means Google accounts, not devices.**
- Adding emails to the tester list counts for nothing. Google sends no invitation; each tester has to **open the opt-in link themselves**. I sent the link round myself.
- Family and friends got me past 12 opt-ins, and I waited out the 14 days.

### 2. Rejected once: "more testing needed"

I applied for production the day all three requirements turned green. Two days later it was **rejected**, not for the app or a policy, but for "more testing needed".

Google's documentation lists only two reasons: fewer than 12 opted in, or **too little real engagement during the test**. Opt-ins were fine, so it was the second. The number of people who actually installed the app had sat at 8 to 10 the whole time; some had opted in and never installed.

The trap: **the 14 days restart from the day of the rejection** - not from the start of testing, not from the application. I waited two more weeks, got real installs above 12 this time, reapplied and passed.

### 3. Location permission and the foreground service

On Android, Wi-Fi scan results sit behind the location permission, because a BSSID is enough to locate you. Airlens never reads coordinates, but it still needs the permission.

The walk test keeps recording with the screen off, so it runs a foreground service with background location. For that, Play Console wants **a link to a video showing the feature**. I did not know, and the release review failed on it. A short unlisted demo video fixed it.

### 4. In-app purchase and Korean developer details

I added a **Pro lifetime unlock** (KRW 4,900) covering reports and the walk test. The first design had a 7-day pass and a lifetime unlock; one product turned out simpler for everyone.

With paid features, Korea requires extra **developer details** (business registration number and so on) shown to Korean users. If they are missing, updates do not even reach review, and the error message does not say much. If you are stuck, look under App content and the payments profile first.

### 5. Live, and invisible in search

A few days after launch I searched Play for "wifi" and Airlens was nowhere. Only "airlens" found it. The other analyzers all had "WiFi Analyzer" in their names.

So I rewrote the title and short description in the words people actually type.

| Language | New title |
|---|---|
| Korean | Airlens: WiFi Analyzer 와이파이 |
| English | Airlens: WiFi Analyzer Wi-Fi 7 |
| Japanese | Airlens: WiFiアナライザー Wi-Fi 7 |

Checked signed-out right after the change: #1 for "airlens", #3 for "802.11be", #20 for "wifi 7 analyzer". It still does not show for broad terms like "wifi". Listing changes are said to take days to two weeks to reach search, so I will measure again.

## Microsoft Store: the Windows app in two days

![Airlens for Windows: network list and 5 GHz channel graph](/images/airlens-win-networks.png)

The Windows app is a new WPF (.NET 8) program. I ported the Android beacon decoder and speed test code to C#, and it shows nearby BSSIDs, Wi-Fi 7 details (MLD, 320 MHz, puncturing), channel graphs, an IE decoder tree, and internet and iperf3 speed tests. It is **free**.

The Microsoft Store has no closed-testing requirement for personal accounts. A few things still caught me out the first time.

| Step | Notes |
|---|---|
| Name reservation | Reserve the app name in Partner Center first. You can add more later ("WiFi 7 Analyzer", then "Airlens - WiFi 7 Analyzer"). |
| Package | The Store has no .NET 8 desktop runtime package, so it shipped as a **self-contained MSIX** (about 70 MB). Upload it unsigned and the Store signs it. |
| Manifest | `Identity` and `PublisherDisplayName` must match Partner Center exactly, and `DisplayName` must be **identical to a reserved name**. Any mismatch and the upload is refused. |
| Restricted capability | `runFullTrust` needs a justification. I explained that the Native Wifi API and raw sockets are not available to partial-trust apps. |
| Location | From Windows 11 24H2, with location access off the BSSID list comes back **empty, with no error**. So the app declares location and lists a privacy policy URL. |
| Rating, listing | IARC answers all "no" - rated for everyone. Listing language fields appear only **after** the package is uploaded. |

Submitted on December 5, live on December 7.

## The two stores side by side

| | Google Play (Android) | Microsoft Store (Windows) |
|---|---|---|
| First release, personal account | Closed test, 12 testers x 14 days | No requirement |
| Time taken | About six weeks, one rejection | Two days after submission |
| Hardest part | Real tester engagement, background-location demo video | Manifest name matching, package size |
| Shown publicly | A personal account shows your **legal name** | Publisher display name |
| Price | Free + in-app Pro | Free |

If you are shipping your first app alone, the Microsoft Store is far easier on requirements alone. On Google Play, the question is whether you can keep 12 people actually using it for two weeks.

## Languages: one for the screen, another for the report (Android)

The screens are in English and Japanese; PDF reports are in English, Japanese and Korean. Rather than ship a half-translated Korean UI, I did the reports properly first. The analyzers carry "string id plus arguments" instead of finished sentences, so one scan can show in Japanese on screen and print in Korean.

Three traps only showed up on a real device:

1. Android strips leading and trailing spaces from unquoted strings. Fragments meant to be joined, like `" · 3 links"`, must be quoted.
2. Line-breaking the PDF on spaces **cut whole Japanese paragraphs**. Fixed with per-character breaking and line-start rules.
3. English plurals. A store screenshot went out saying "1 links".

## Next: one-click diagnosis

Version 2.2.0, which I am finishing now, adds **one-click diagnosis**. One button checks signal, channel congestion, a stronger AP going unused, slow roaming and security settings, and shows the number behind each finding and who can fix it - the phone's owner or whoever runs the router. "Also test speed" tells a slow internet line apart from slow Wi-Fi.

On my own line (90 down / 950 up), with a 1.9 Gbps Wi-Fi link and 84 Mbps download, it correctly said "Wi-Fi is fast; the internet connection is the limit". How I caught its false alarms along the way is the next post.

> **Next in the series:** what I think matters most in this app, [the security checks in the report](/en/posts/airlens-security-report/): what it judges nearby APs and this device by, and where it stops.

## Closing

Having been through both stores, the highest wall for a solo developer was not the code. It was **getting 12 people to actually use the app for 14 days**. Thank you to the family and friends who tapped that link.

Bugs, or "please decode this element too": sandbox.notes.lab[at]gmail.com.

- Google Play: <https://play.google.com/store/apps/details?id=app.airlens>
- Microsoft Store (Windows): <https://apps.microsoft.com/detail/9P395VQ0R463>
