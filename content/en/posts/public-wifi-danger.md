---
title: "Is Public Wi-Fi Really Dangerous? I Checked With My Own Phone"
date: 2026-12-08T07:00:00+09:00
draft: false
series: ["Everyday Security Checks"]
tags: ["public wifi", "wifi security", "HTTPS", "VPN", "evil twin", "SNI"]
description: "Is the old warning about cafe and airport Wi-Fi still true in 2026? In an isolated lab I connected only my own phone and captured exactly what an attacker on the same Wi-Fi can see."
---

> This experiment was run in an isolated lab I own, against my own device and a throwaway test account only. Intercepting other people's traffic is illegal. This post is written from a defender's point of view — what is visible — not as an attack guide.

## The short version

- The **content** of HTTPS (padlock) sites is safer than you'd think. An attacker cannot read your password or messages.
- But **(1) logging in to an HTTP (no-padlock) site sends your password in plaintext.**
- **(2) Which site you connect to (DNS and SNI) is visible even over HTTPS.**
- **(3) Which phone and which apps you use leaks even while you do nothing.**
- And the **real** danger is connecting to a fake Wi-Fi an attacker put up.

Defenses are at the bottom.

## Is the warning still true?

A few years ago, grabbing someone's password off a cafe hotspot was an easy demo. Since then most of the web moved to HTTPS, so you now hear both "it's fine these days" and "it's still dangerous." Rather than trust either, I captured it and looked.

## How I checked (observation, not attack)

Capturing a stranger's traffic in a real cafe is illegal, so I built an **isolated lab Wi-Fi at home and connected only my own phone**.

- A fully isolated **open Wi-Fi** (named `LAB-TEST-...`) with no path to the internet.
- The only device on it was my phone, and the capture kept only my phone's traffic.
- Every domain resolved to a lab server, so my phone never actually reached any real site.

In other words: "if I were the person running that Wi-Fi — or an attacker running a fake one — what would I see from my phone?", reproduced with nothing but my own device. Analysis was done with Wireshark/tshark.

## What showed up

### (1) HTTP sites: the password flies in plaintext

I logged in to a lab **HTTP** page with a test account. The capture shows exactly what I typed.

```
POST /login HTTP/1.1
userid = testuser
passwd = (the password I typed, in plaintext)
```

![An HTTP login form's id and password captured in plaintext](/images/wifi-lab-http-pw-en.svg)

If a site has **no padlock (🔒)**, pressing the login button sends your id and password through the air in **plaintext**, and anyone on the same Wi-Fi can write it down. Banks and portals are almost all HTTPS now, so this is rarer — but old forums, internal pages and some shops still use HTTP.

### (2) HTTPS: you can't read the content, but you can see where it's going

I only *visited* a (lab) address, `https://login.mybank-test.lab`, without typing a password. Before encryption even began, the destination hostname went out in plaintext.

```
DNS query          : login.mybank-test.lab          (plaintext)
TLS ClientHello(SNI): login.mybank-test.lab          (plaintext)
```

![HTTPS exposes the destination via SNI in plaintext while the body stays ciphertext](/images/wifi-lab-https-sni-en.svg)

HTTPS encrypts the **content**, but "which server to connect to" is exchanged in plaintext first (this is called SNI). So an attacker can't read the content yet still knows **"this person is on this bank's login page right now."** The pattern of sites you move through is itself sensitive.

### (3) So the HTTPS content? — unreadable

The body of that same HTTPS session was just a blob of ciphertext.

```
appdata: 90d403ac7b56f061e86564e483769a4ae...   ← undecodable
```

Whatever went inside HTTPS — a password or a message — the attacker cannot read it. That is the basis for "it's fine these days."

### (4) The phone chatters on its own

The most striking part: before I even opened a browser, the phone had already sent a stream of signals. Just the background apps' DNS and connection attempts revealed this much.

![Domains the phone queried on its own, revealing the device and its apps](/images/wifi-lab-leak-en.svg)

Even without a name, you can sketch **"a Korean on a Samsung phone, with Nate and a game installed, and a Chromecast at home"** from the traffic alone.

## The real danger is something else — fake Wi-Fi

Everything above is what the **owner of the Wi-Fi you joined** can see. Now, if an attacker stands up a **fake Wi-Fi with the same name as the cafe's** and lures people onto it (an "evil twin"), the attacker gets all of (1), (2) and (4). Some go further and put up a fake login page to harvest passwords directly.

So "public Wi-Fi is dangerous" really means less "the crypto breaks" and more **"you're handing your whole connection to a network run by someone you don't know."**

## What to do

1. **Never log in to a site with no padlock (🔒)** — especially on public Wi-Fi.
2. **Use a VPN on public Wi-Fi.** It puts (1), (2) and (4) inside an encrypted tunnel, hidden from the attacker. This is the single most effective move.
3. **Turn off Wi-Fi auto-connect** so your phone doesn't silently rejoin an open network you used once.
4. **Don't join unknown open Wi-Fi.** If you see the same name more than once, be more suspicious.
5. For anything important (banking, payments), prefer **cellular (LTE/5G)** when you can.

## Wrapping up

The 2026 answer is "half and half." Thanks to HTTPS, the classic risk of your **content** being stolen has shrunk. But **where you connect and which device/apps you use are still exposed**, and HTTP sites and fake Wi-Fi remain wide-open holes. You can't avoid public Wi-Fi entirely — but making **a VPN a habit** covers most of the risk.

---

*This series verifies public security concepts hands-on in an isolated lab. Next time: capturing the same session with a VPN on, to show exactly what gets hidden.*
