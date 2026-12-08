---
title: "Is Someone Watching Your Home Camera? — A 10-Minute Checkup"
date: 2026-12-08T09:00:00+09:00
draft: false
series: ["Everyday Security Checks"]
tags: ["home camera", "IP camera", "home network", "security checkup", "firmware"]
description: "What happens when the camera in your nursery or hallway gets hacked, the 6 things you can check at home in 10 minutes, and what to do if it looks compromised."
---

> This is about checking your own home/IP camera. Accessing someone else's camera, or viewing exposed camera feeds, is illegal. The fourth post in the "Everyday Security Checks" series.

## The short version

You can usually tell whether a home camera is safe from these six things.

1. Is the camera (or app) password still the default? ← the big one
2. Is the firmware badly out of date?
3. Is it **directly exposed** to the internet? (port forwarding · UPnP · P2P)
4. Are there unknown sessions in the app's **logged-in device list**?
5. Is **two-factor authentication** turned on for the account?
6. Is it a no-name, ultra-cheap brand?

If any one looks off, jump to "If it looks compromised" at the bottom.

## What happens when a home camera is hacked

A home camera films **your most private spaces, 24/7.** Yet it sits quietly behind your router where nobody looks. So a single breach does a lot of damage.

- **Live feed leak**: your living room, nursery, or hallway is streamed to a stranger in real time.
- **Posted on public sites**: cameras left on default passwords have repeatedly ended up on sites that collect and show thousands of live feeds.
- **Deleting footage / extortion**: an intruder erases the clip of their break-in, or uses the footage for blackmail.
- **A foothold into your home**: from the camera, an attacker pivots to the NAS or PC on the same router. (This follows on from the earlier [router checkup](/en/posts/router-hacked-check/).)

What they share, again, is **almost no symptoms**. The video looks fine — there may just be one extra viewer behind it.

## Why home cameras are especially risky

- **Default passwords**: the factory default (`admin/admin`, `admin/123456`, etc.) is published online for every maker.
- **Direct internet exposure**: flip on "view from anywhere" and the camera opens a door to the internet. Depending on the settings, it can become reachable by **anyone who knows the address**.
- **Neglected firmware**: installed once, untouched for years. Known vulnerabilities stay open.
- **Cheap no-name gear**: some ultra-budget cameras have shipped with **backdoors or hardcoded passwords**.

## 1. Is the password the default? (the big one)

Check both the camera's own password and the **companion app (cloud) account password.**

- If it's still the factory default, **change it right now** to something long and unique.
- **Don't reuse a password** from another site — especially for a camera account.

> The overwhelming majority of camera hacks aren't sophisticated — they're **default or reused passwords** getting popped. Getting just this one right removes most of the risk.

## 2. Is the firmware current?

In the app's **device settings → firmware update**, check the version and date.

- Turn on auto-update if it exists.
- If the maker no longer ships updates for an old model, consider replacing it.

## 3. Is it directly exposed to the internet?

The easiest part to miss. If the camera is **directly reachable** from the internet, a weak password gets cracked immediately.

![A comparison of a risky path where the camera is directly exposed to the internet versus a safe path where external direct access is blocked](/images/homecam-exposure-en.svg)

- In the router admin page, delete any **port-forwarding / DMZ** rule pointing at the camera that you didn't create.
- If **UPnP** is on, the camera may open ports by itself. Turn it off if nothing breaks. (See the earlier post.)
- Cameras that use the maker's **cloud relay** (app-only access, no open external port) are safer.
- If `http://your-public-IP:port` shows the camera from outside, that means it's open.

## 4. Check the logged-in device list

Most camera apps have a menu showing **which devices are logged in / recent access.**

![A camera app's logged-in device list — your own devices mixed with an unknown overseas session](/images/homecam-sessions-en.svg)

- Anything that isn't your phone or tablet — an **unknown device, an unfamiliar region / overseas IP** — is reason for strong suspicion.
- If you see strange access, **log out everywhere** (disconnect other devices) and change the password.

## 5. Turn on two-factor authentication

Enable **2FA (OTP / SMS)** on the camera cloud account. Even if your password leaks, 2FA stops someone else from logging in. For something as sensitive as a camera, it's close to mandatory.

## 6. Is it a no-name brand?

Avoid nameless, ultra-cheap cameras and products with an unclear maker or no support contact. Some get no firmware updates at all, or send your **video to a server you can't identify.** Where possible, use a known brand that ships updates regularly.

## If it looks compromised

1. **Change both the camera and app-account passwords**, and log out everywhere (disconnect other devices).
2. Turn on **two-factor authentication.**
3. **Update firmware** to the latest.
4. On the router, review **port forwarding / DMZ / UPnP** and delete any unneeded rule pointing at the camera.
5. If you're still uneasy, **factory-reset the camera** and set it up from scratch.
6. If you can't act right away, **unplug the camera or cover the lens** as a stopgap.

## Wrapping up

A camera you installed for convenience becomes, with one wrong setting, **a window broadcasting your home.** The good news: most camera hacks go after the **obvious holes** — default passwords, reused passwords, and direct internet exposure. Checking just these six things once a year closes nearly all of them.

---

*Part of "Everyday Security Checks" — security you can verify yourself at home. Continues from [the router checkup](/en/posts/router-hacked-check/), [the public Wi-Fi experiment](/en/posts/public-wifi-danger/), and [public Wi-Fi & VPNs](/en/posts/vpn-public-wifi/).*
