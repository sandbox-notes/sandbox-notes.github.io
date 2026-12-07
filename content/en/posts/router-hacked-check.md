---
title: "How to Check If Your Home Router Has Been Hacked — A 10-Minute Checkup"
date: 2026-12-08T06:30:00+09:00
draft: false
series: ["Everyday Security Checks"]
tags: ["router", "wifi", "home network", "DNS", "security checkup"]
description: "What happens when a router is hacked, the 6 things you can check at home in 10 minutes, and what to do if something looks off."
---

> This is about checking your own router. Logging into someone else's router admin page is illegal.

## The short version

You can usually tell whether a router has been hacked from these six things.

1. Is the admin password still the default?
2. Has the **DNS server address** been changed? ← the big one
3. Are there unknown devices in the client list?
4. Is **remote management** turned on?
5. Are there port-forwarding / DMZ / UPnP entries you didn't create?
6. Is the firmware badly out of date?

If any one looks off, jump to "What to do if something's wrong" at the bottom.

## What happens when a router is hacked

Your PC and phone have antivirus; nobody watches the router. Yet every device in the house reaches the internet through it. So taking over the router makes these possible.

- **Redirect to fake sites**: you type your bank's address exactly and still land on a fake one. Changing the router's DNS setting is enough. "Pharming" attacks that sent users to fake bank sites this way have been reported for years.
- **Conscription into a botnet**: the router becomes a zombie attacking others. Apart from a slower connection, there's almost no sign. This is how malware like Mirai spread.
- **A foothold inside your home**: a stepping stone to the IP cameras, NAS and printers behind the router.

What they share is that there are **almost no symptoms**. So "it feels fine" isn't enough — you have to check the settings.

## Getting into the router admin page

1. On a PC connected to the router, press `Win + R`, type `cmd`, and run it.
2. Type this command.

```
ipconfig
```

3. The address next to **Default Gateway** (e.g. `192.168.0.1`) is your router.
4. Type that address into a browser and the admin page opens.

The admin id/password is often on the sticker underneath the router. Menu names vary by maker, so match the closest name below.

## 1. Is the admin password the default?

If it's still something like `admin / admin` or `admin / 1234`, **change it right now**, hacked or not. Default passwords are published online for every maker.

The Wi-Fi password and the admin password are **two different things**. Changing the Wi-Fi password does not change the admin password.

## 2. Check the DNS server address (the big one)

DNS is the phone book that turns a name like `www.yourbank.com` into a real server address. Swap that phone book for the attacker's and you land on a fake site even when you type the address exactly.

In the admin page, find the **Internet / WAN / DNS** menu and look at the DNS server fields.

![A router's DNS settings: a normal example versus one that looks tampered with](/images/router-dns-check-en.svg)

**Normal**
- Set to "Obtain automatically" or your ISP's DNS.
- If entered manually, it's a well-known address like the ones below.

| DNS | Address |
|---|---|
| Google | 8.8.8.8 / 8.8.4.4 |
| Cloudflare | 1.1.1.1 / 1.0.0.1 |
| Quad9 | 9.9.9.9 |
| (your ISP's own DNS) | — |

**Suspicious**
- A strange address you don't recognize is entered manually, and you don't remember putting it there.

> On a PC, `ipconfig /all` often shows the DNS server as the router's address (e.g. 192.168.0.1). That's normal — the router relays it. So check this **in the router admin page, not on the PC**.

## 3. The connected-device list

Open a menu like **DHCP client list / Connected devices / Attached devices**.

Count your devices (phones, PCs, TV, set-top box, robot vacuum…) one by one and look for anything you don't recognize.

- For a device with no name, the first 6 digits of its MAC address identify the maker. Search "MAC address vendor lookup."
- Modern phones use a **randomized MAC** per network, so the vendor may not show. If a device looks suspicious, turn your devices' Wi-Fi off one at a time and see which entry disappears.

An unknown device usually means **your Wi-Fi password leaked** rather than the router itself being hacked. The fix is the same either way.

## 4. Is remote management on?

Find the **Remote Management / External Access** menu. If it's on, the admin page can be reached from anywhere on the internet.

Without a specific reason, it should be **off**. If it's on and you didn't turn it on, be very suspicious.

## 5. Port forwarding / DMZ / UPnP

Look at **Port Forwarding / NAT / Virtual Server**, **DMZ**, and **UPnP**.

- **Port forwarding**: a door straight to a specific device inside. Delete any rule you didn't create.
- **DMZ**: exposes one inside device wholesale to the internet. Unless you turned it on for a game, it should be off.
- **UPnP**: lets inside devices open ports by themselves. Convenient, but malware uses it too. If the list is full of unfamiliar entries, turn it off; if nothing breaks, leave it off.

## 6. Firmware version

In **Firmware Upgrade / System Info**, check the version and date. Most router hacks target **already-known vulnerabilities**. Years without an update is itself a risk.

- Turn on auto-update if it exists.
- If the maker no longer ships updates for an old model, consider replacing it.

## Bonus: two Wi-Fi networks with my name?

Beyond the router itself, there are attacks that stand up a **fake Wi-Fi with the same name as yours** nearby to lure you in (an "evil twin").

![Two entries with the same SSID but different BSSIDs — an evil-twin example](/images/router-evil-twin-en.svg)

In a Wi-Fi analyzer app, when the same name (SSID) appears more than once, each has a different **BSSID** (the device's unique address). You have one router, so if the same name shows up a second time with an unfamiliar BSSID, it's worth suspecting. (Mesh routers, or ones that split 2.4/5 GHz, show several by design — so learn your own device's BSSID first.)

## What to do if something's wrong

If anything looks suspicious, don't just fix the one setting — it's safer to **start over from scratch**, because the attacker may have left a back door elsewhere.

1. **Factory reset**: hold the reset button on the back for about 10 seconds.
2. **Update firmware** to the latest.
3. **Change the admin password** to something other than the default.
4. **Set a new Wi-Fi password**, with security set to **WPA2 or WPA3** (not WEP or "none").
5. **Turn off remote management, WPS and UPnP.**
6. If DNS tampering was suspected, **change the passwords of the banking/portal sites** you've used and review your transaction history.

If the router was rented from your ISP, you can also ask their support to "reset the router and update the firmware."

## Wrapping up

A router is a box nobody looks at for years after it's installed. That makes it the easiest target from an attacker's point of view. Checking just these six things once a year blocks most router attacks.

---

*Next up: [Is Public Wi-Fi Really Dangerous? I Checked With My Own Phone](/en/posts/public-wifi-danger/)*
