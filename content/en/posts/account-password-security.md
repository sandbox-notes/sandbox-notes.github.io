---
title: "Passwords & Account Security, Sorted in One Pass — A 10-Minute Checkup"
date: 2026-12-08T10:30:00+09:00
draft: false
series: ["Everyday Security Checks"]
tags: ["account security", "passwords", "two-factor auth", "password manager", "security checkup"]
description: "Why password reuse is so dangerous (credential stuffing), and how to sort out breach-checking, a password manager, and 2FA — your whole account security in 10 minutes at home."
---

> Every post in this series ended with "keep your accounts strong, turn on 2FA." This seventh post in the "Everyday Security Checks" series is about **account security itself**, sorted in one pass.

## The short version

You can check your phone, router, and IoT all you like — but if **one account falls**, everything inside it leaks. Account security comes down to these six things.

1. Have you checked whether your email/password is **already in a breach**?
2. Are you **reusing the same password** across many sites? ← the dangerous one
3. Are you using a **password manager** so every password is different?
4. Is **two-factor authentication** on for your important accounts? (especially **email**)
5. Do you type passwords only after going to the site **directly, not via a link**? (phishing)
6. Have you **cleaned up** old, unused accounts?

## Why reuse is the most dangerous thing

No matter how complex a password is, **using the same one on many sites** means one breach exposes them all.

The flow is simple. When some shop or forum gets hacked and a list of **emails + passwords** leaks, attackers **automatically try that combo on other sites.** This is **credential stuffing.** If you reused that password, your email, shopping, even banking accounts open one after another.

![One site breached → the same password auto-tried on other sites → a chain of account takeovers: the three steps of credential stuffing](/images/account-stuffing-en.svg)

The catch is that you get hit **even when it isn't your fault** — not because your password was weak, but because **someone else's site was breached.** That's why "a different password per site" matters this much.

## 1. Check whether your account is already breached

There are services that **look up** whether your email appeared in a past breach. Notably, enter your email at [Have I Been Pwned](https://haveibeenpwned.com/) and it tells you which breaches you were caught in.

- If you're in one, change the password **everywhere you used the same one** as that site.
- Chrome, iPhone, and others will flag saved passwords that are **breached or reused.** Don't ignore those warnings.

## 2. Break the reuse

- Change them **in order of importance**: email → finance → shopping/wallets → the rest.
- There's a limit to what a person can memorize. To make them **all different**, you need a tool — that's step 3.

## 3. Use a password manager

A **password manager** is a vault that creates a long, random password per site and **remembers it for you.**

- The only password you memorize is the manager's **one master password.** Make it long and unique.
- A browser's built-in one (Chrome, Safari, Edge) or a dedicated app both work. **What matters is starting.**
- A manager **won't auto-fill on a fake (phishing) site** — that alone is phishing defense.

## 4. Two-factor authentication — especially email

**Two-factor authentication (2FA)** stops an attacker at a **second gate** even if your password leaks. Knowing the password isn't enough without the code on your phone.

![Password only vs. 2FA enabled — a comparison showing that even a leaked password is stopped at the second gate](/images/account-2fa-en.svg)

- Where possible, an **authenticator app (OTP), security key, or passkey** beats SMS.
- Above all, turn it on for your **email account** first. Email is the **password-reset gateway** for every other account — breach it and you breach them all.
- The rising **passkey** logs you in with your device's biometrics instead of a password, and is **structurally immune to phishing** — enable it where offered.

## 5. Type passwords only after going to the site directly

A large share of leaks aren't hacks but **phishing** — you typing your password into a **fake login screen** yourself.

- **Don't enter your password on a screen you reached by tapping a link** in mail or a text.
- **Type the site's address yourself**, or use a saved bookmark.
- When a login box appears, check the **address (domain) is exactly right.** (Same idea as the smishing in the [phone post](/en/posts/smartphone-hacked-check/).)

## 6. Clean up unused accounts

An account you signed up for years ago and forgot is **still a risk if it's breached** — especially if you used a reused password there.

- **Close** services you don't use, or at least give them a unique password.
- Occasionally **prune** the external apps and integrations tied in via social login ("Sign in with Google"). An unused integration is attack surface.

## Wrapping up

Account security comes down to three things — **a different password per site (a password manager), 2FA on what matters, and passwords typed only after going to the site directly.** Just these stop the most common disaster: "one breach, everything gone." And of them, **2FA on your email account** is the most urgent. Turn that one on today.

---

*Part of "Everyday Security Checks" — security you can verify yourself at home. Continues from [the router checkup](/en/posts/router-hacked-check/), [the public Wi-Fi experiment](/en/posts/public-wifi-danger/), [public Wi-Fi & VPNs](/en/posts/vpn-public-wifi/), [the home-camera checkup](/en/posts/ip-camera-check/), [the phone checkup](/en/posts/smartphone-hacked-check/), and [the IoT device checkup](/en/posts/iot-device-security/).*
