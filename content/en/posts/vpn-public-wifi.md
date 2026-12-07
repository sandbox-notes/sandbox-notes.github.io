---
title: "Do You Really Need a VPN on Public Wi-Fi? — What It Hides and What It Doesn't"
date: 2026-12-08T08:30:00+09:00
draft: false
series: ["Everyday Security Checks"]
tags: ["VPN", "public wifi", "HTTPS", "privacy", "security checkup"]
description: "Last time, public Wi-Fi leaked a password, the sites being visited, and device/app signals. How much of that does a VPN actually cover — and what can a VPN never protect you from? An honest split."
---

> This is a follow-up to the earlier [public Wi-Fi experiment](/en/posts/public-wifi-danger/). Not ad copy — a defender's split of what a VPN actually changes and what it does not.

## The short version

- On public Wi-Fi a **VPN is worth it: it covers everything that leaked last time (① HTTP passwords, ② the sites you visit, ④ device/app signals) in one tunnel.**
- But a VPN is **not a cure-all.** It does not make you anonymous, and it does not stop hacking, phishing, or malware.
- A VPN does not so much *protect* your traffic as **move who you have to trust** — from the Wi-Fi operator to the VPN company.
- **A free VPN can be worse than the risk it claims to fix.**
- On a network you trust (home, office), if you only use HTTPS, you don't really need one.

## Last time's leftovers — what the person on the same Wi-Fi saw

In the [previous post](/en/posts/public-wifi-danger/) I connected only my own phone to an isolated lab, and an observer on the same Wi-Fi could see this.

- **① Log in to an HTTP (no-lock) site and the password flew by in plaintext.**
- **② Even over HTTPS, which site you were visiting (DNS·SNI) was visible in the clear.**
- **④ Even idle, the phone's own signals revealed the device and its apps.**

HTTPS kept the **content** safe, but those three holes stayed open. So what does flipping on a VPN do to them?

## With a VPN on, what does that observer see?

A VPN opens one **encrypted tunnel** between your phone and the VPN server. After that, all your traffic goes inside the tunnel, and to someone on the same Wi-Fi it looks like **one blob of ciphertext heading to the VPN server** — nothing more. Which site you visit, which app you use: the tunnel swallows it.

![With VPN off, the password, destination domains and app signals are all visible; with VPN on, only encrypted traffic to the VPN server is visible](/images/vpn-tunnel-en.svg)

So everything that leaked last time — ①②④ — moves inside the tunnel.

- **① HTTP passwords** → inside the tunnel. The observer sees no plaintext.
- **② Destination domains (DNS·SNI)** → everything looks like it's going only to the VPN server. The observer can't tell which bank you visited.
- **④ Device/app signals** → inside the tunnel too.

Even if you accidentally join an attacker's **fake Wi-Fi (evil twin)**, all that operator gets is "ciphertext to a VPN server." That's why one habit — turning on a VPN on public Wi-Fi — covers most of the risk.

## But here's what a VPN can't protect

Stop here and it's an ad. Trusting a VPN as "body armor for the internet" is dangerous. Here's what a VPN simply **cannot** block.

### It doesn't make you anonymous — it just changes who you trust

Turn on a VPN and the Wi-Fi owner and your ISP can't see your traffic. Instead, **the VPN company sees all of it.** You didn't stop the tracking; you **moved who you have to trust.** So a VPN comes down to how much you believe its "no-logs" promise.

### The moment you log in, it's over

A VPN hides your IP, but log in to an account and that service knows exactly who you are. Cookies, logged-in accounts, and device fingerprints follow you regardless of the VPN. A VPN blocks **the observer in the hallway** — not the name tag you hand over yourself.

### Useless against phishing, fake sites, and malware

A VPN only encrypts the path. If *you* type your password into a fake login page, install a malicious app, or tap a phishing link, the VPN **faithfully encrypts and delivers it.** Viruses, ransomware, and smishing have nothing to do with a VPN.

### If your device is already compromised, it won't help

The tunnel starts on your phone. If that phone has a keylogger or malicious app, the VPN just **encrypts already-stolen data and ships it.**

### HTTPS content was already safe

One key misconception: the **content** of a lock (🔒) site was unreadable to an attacker whether or not a VPN was on. A VPN doesn't "newly" protect that content. What it mainly adds is **hiding ② the destinations and ④ device signals**, and **covering ① the HTTP sites that remain.**

## The free-VPN trap

Be especially wary of "free VPNs." In exchange for a free tunnel, **your traffic often becomes the product.**

![A checklist comparison of what a VPN protects versus what it does not](/images/vpn-myth-en.svg)

- **They collect your browsing and sell it to ad firms** — the very ② they promised to hide.
- **Some inject ads or tracking code** into your traffic.
- There's no guarantee they keep no logs, and they may hand data to authorities.

The point is simple. **A VPN means moving your trust to the VPN company** — so if that company runs for free, your first question is how it actually makes money.

## So when to turn it on, and how to choose

**Worth turning on**

- On **public / open Wi-Fi** at cafes and airports (the whole point of this post)
- Networks run by someone unknown, networks you can't trust
- When you'd rather your ISP not log the sites you visit
- Region-locked content (more a workaround than security)

**Fine to leave off**

- On trusted Wi-Fi (home, office) using only HTTPS sites. (Though if you dislike ISP tracking, go ahead and keep it on.)

**A checklist for choosing**

- **Pay for it.** Avoid the hidden cost of "free."
- A provider with a **no-logs policy backed by an external audit.**
- **Kill switch** support (cuts traffic automatically if the VPN drops).
- The provider's **home jurisdiction** and reputation — if you're sensitive, consider the 5/9/14 eyes data-sharing alliances too.

## Wrapping up

On public Wi-Fi a VPN is **one habit worth building** — it covers last time's holes (①②④) in a single move. But turning on a VPN is **"adding one more trusted path,"** not becoming invisible. Don't lean on it for anonymity, phishing defense, or virus blocking. **Knowing which holes a VPN covers and which it doesn't** — that's the difference between an ad and actual security.

---

*Part of "Everyday Security Checks" — security you can verify yourself at home. Continues from [the router checkup](/en/posts/router-hacked-check/) and [the public Wi-Fi experiment](/en/posts/public-wifi-danger/).*
