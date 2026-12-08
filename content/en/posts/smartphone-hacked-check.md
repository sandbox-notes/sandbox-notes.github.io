---
title: "Has Your Phone Been Hacked? — A 10-Minute Checkup"
date: 2026-12-08T09:30:00+09:00
draft: false
series: ["Everyday Security Checks"]
tags: ["phone security", "smishing", "app permissions", "stalkerware", "security checkup"]
description: "What happens when a phone is hacked, the 6 things you can check at home in 10 minutes — unknown apps, over-broad permissions, smishing — and what to do if it looks compromised."
---

> This is about checking your own phone. Secretly looking through someone else's phone or installing monitoring apps on it is illegal. The fifth post in the "Everyday Security Checks" series.

## The short version

You can usually tell whether a phone is compromised from these six things.

1. Is there an **unknown app** you didn't install? (especially one with **device-admin or accessibility** permission) ← the big one
2. Does a flashlight or calculator app hold **over-broad permissions** (SMS, contacts, location)?
3. Are there unknown devices in your **account's (Google/Apple) logged-in device list**?
4. Is **two-factor authentication** turned on?
5. Are the OS and security updates **current**?
6. Is **install from unknown sources (sideloading)** turned on?

If any one looks off, jump to "If it looks compromised" at the bottom.

## What happens when a phone is hacked

A smartphone holds **your bank, messengers, photos, and location all in one place.** So a breach hits hard.

- **One-time-code (OTP) interception**: silently reading your SMS makes bank transfers and account takeovers possible even when the attacker already has your password.
- **Photos, chats, contacts leaked**: your private life, exported wholesale.
- **Tracking and eavesdropping**: a malicious app with location/mic/camera permission watches in real time.
- **Carrier billing / payment fraud**: carrier micro-payments or mobile wallets get abused.
- **Stalkerware**: an ex or a family member secretly installs a monitoring app and sees everything — a common, real scenario.

Symptoms are vague — **the battery draining unusually fast**, data rising for no reason, the screen waking on its own. You can't tell by feel, so check directly.

## How phones get hacked

- **Smishing**: links in texts like "[Web] parcel delivery failed" or "traffic fine notice" → a fake site or a prompt to **install a malicious app (APK)**.
- **Over-permissioned apps**: apps asking for permissions unrelated to their function. **Accessibility** permission is especially dangerous — it can read everything on screen and tap on your behalf.
- **Outdated OS**: already-patched vulnerabilities left open.
- **Public Wi-Fi / charging**: covered in the earlier [public Wi-Fi post](/en/posts/public-wifi-danger/).

![A three-step flow: smishing text → fake app install → SMS/accessibility permission theft that intercepts one-time codes](/images/phone-smishing-en.svg)

The most common route is **smishing**. Just remember the three steps above — don't tap unknown links, and install apps only from the official store.

## 1. Unknown apps · apps with dangerous permissions (the big one)

Scroll through your installed-apps list and look for anything **you don't remember installing.** Stalkerware often hides under **inconspicuous names** like "System Service" or "Device Health."

Pay special attention to apps holding these two permissions — the main pathway for malware.

- **Device admin**: Android Settings → Security → Device admin apps. Apps here may be hard to uninstall by design.
- **Accessibility**: Settings → Accessibility. The right to read the screen and act for you. An unknown app enabled here is a strong red flag.

## 2. Check app permissions

In Settings → Apps → Permissions (or the **Permission Manager**), see who holds **location, mic, camera, SMS, and contacts.**

![A flashlight app demanding SMS, contacts and location (risky) versus a map app using only location (normal)](/images/phone-permissions-en.svg)

- Revoke permissions that **don't match the function** (why would a flashlight need SMS and contacts?).
- Narrow location/mic/camera to **"only while using the app."**
- Both Android and iOS show an **indicator dot** when the mic or camera turns on. Notice if it appears often when it shouldn't.

## 3. Check logged-in devices on your account

Your **Google/Apple account** is the core of phone security. If the account is taken over, your phone's contents leak to the cloud wholesale.

- Google: Account → Security → **Your devices** to see the logged-in list.
- Apple: Settings → (your name) → the device list at the bottom.
- If there's an unknown device, **sign it out** and change the password.

## 4. Turn on two-factor authentication

Enable **2FA** on your Google, Apple, and banking accounts. Where possible, an **authenticator app (OTP) or security key** beats SMS — SMS codes can leak along with a compromised phone.

## 5. OS and security updates

In Settings → Software update, apply the **latest security patch.** Most phone malware targets already-known vulnerabilities. A phone past its support window accumulates risk by itself.

## 6. Block unknown sources (sideloading)

On Android, if **"unknown sources / allow from this source"** is on, a malicious APK that a smishing link points to can get installed. Unless you specifically need it, **keep it off**, and get apps **only from the official store.** (iOS blocks sideloading by default, so this path matters less there.)

## If it looks compromised

1. **Turn off the internet (Wi-Fi and data)** for now, to stop the leak.
2. **Revoke the suspicious app's accessibility and device-admin permissions first**, then uninstall it. (You have to release the permissions before it will delete.)
3. If it won't delete, boot into **safe mode** and remove it.
4. **Change your Google/Apple/banking passwords and enable 2FA** — ideally from a different, uncompromised device.
5. **Update the OS** to the latest.
6. Ask your carrier to **block carrier billing and review the statement**, and check your banking-app history.
7. If you're still uneasy, **back up and factory-reset** — the most thorough fix.

## Bonus: if you suspect stalkerware

If you suspect a monitoring app installed by someone you know, **your safety comes first.** Deleting it suddenly can tip the person off. If the situation is dangerous, rather than deleting, **tell a safe person or place first**, and seek help from law enforcement or a support organization if needed. The technical cleanup comes after that.

## Wrapping up

The phone is the device we carry most and check least. The good news: phone hacks, too, mostly come in through the obvious routes — **a malicious app from smishing, over-broad permissions, and a stolen account.** Checking just these six things once a year closes nearly all of them.

---

*Part of "Everyday Security Checks" — security you can verify yourself at home. Continues from [the router checkup](/en/posts/router-hacked-check/), [the public Wi-Fi experiment](/en/posts/public-wifi-danger/), [public Wi-Fi & VPNs](/en/posts/vpn-public-wifi/), and [the home-camera checkup](/en/posts/ip-camera-check/).*
