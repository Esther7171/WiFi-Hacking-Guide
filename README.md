# WiFi Hacking and Penetration Testing Guide

A **hands-on WiFi hacking and penetration testing guide**, written from my own lab notes. It walks the *full wireless workflow* the way I run it on an <mark>authorised engagement</mark>: **Recon**, **Monitor mode**, **Capturing a WPA/WPA2 handshake**, **Cracking it offline**, **WPS**, the **Evil twin**, and just as importantly *how a blue team detects and shuts all of this down*.

It shows how a ***real attacker actually attacks***, then replicates those same attacks in a <mark>lab you control</mark>, so you understand each one **hands-on** and *not just in theory*.

## How a Hacker cracks a WiFi password
<a id="overview"></a>

This is the most common attack on a home WiFi. It happens in five simple steps:

```mermaid
flowchart LR
    A[Scan the available<br/>WiFi networks] --> B[Pick one and<br/>listen to it]
    B --> C[Kick a connected<br/>device off for a second]
    C --> D[Capture the login<br/>as it reconnects]
    D --> E[Guess the password<br/>offline with a wordlist]
    E --> F[WiFi password<br/>cracked]
```

1. **Scan the networks.** The hacker scans all the available WiFi networks around them and picks the one they are allowed to test. They note its name and the channel it runs on.
2. **Listen to it.** They tune their adapter to that one network and start recording, waiting for a device to join.
3. **Kick a device off.** They send a small fake "disconnect" signal to a phone or laptop that is already connected. It drops for a second, then reconnects on its own.
4. **Capture the login.** That reconnect is the key moment. The device and the router swap a scrambled version of the password (called a "handshake"), and the hacker records it. This is not the password itself, just a locked version of it.
5. **Guess it offline.** Now away from the network, they run through a huge list of common passwords (`hashcat`) until one unlocks that handshake. Weak or common passwords fall fast. Long random ones usually survive.

The real password never travels through the air. The hacker only grabs the locked version and tries to crack it later, somewhere else. Company networks (WPA2-Enterprise) have no single shared password, so they need a different attack, covered later in this guide.

## Set up the lab: Linux and a packet-injection adapter
<a id="setup"></a>

Two things before any command.

**1. Boot a real Linux system, not VirtualBox.** Run **Kali** or **Parrot** as a dual boot or from a **live USB**, so the wireless card talks straight to the kernel. In VirtualBox or VMware you have to pass the USB adapter through, and monitor mode and injection are flaky or fail outright. A real boot is the reliable choice.

**2. Use an external adapter that supports packet injection.** Do not rely on your laptop's internal card: most (especially Intel) cannot inject, and tying up your only card is risky. An external USB adapter keeps your normal WiFi free and is the one piece of kit that actually matters. Monitor mode is a software mode and does **not** harm the adapter.

### Which adapter to buy

The chipset is everything. These have solid monitor mode and injection on Linux.

| Adapter | Chipset | Bands | Amazon | AliExpress |
| --- | --- | --- | --- | --- |
| **Alfa AWUS036NHA** (classic, rock-solid injection) | Atheros AR9271 | 2.4GHz | [Amazon](https://www.amazon.com/s?k=Alfa+AWUS036NHA) | [AliExpress](https://www.aliexpress.com/w/wholesale-alfa-awus036nha.html) |
| **Alfa AWUS036ACM** (best modern dual-band) | MediaTek MT7612U | 2.4 / 5GHz | [Amazon](https://www.amazon.com/s?k=Alfa+AWUS036ACM) | [AliExpress](https://www.aliexpress.com/w/wholesale-alfa-awus036acm.html) |
| **Alfa AWUS036ACH** (long range, dual-band) | RTL8812AU | 2.4 / 5GHz | [Amazon](https://www.amazon.com/s?k=Alfa+AWUS036ACH) | [AliExpress](https://www.aliexpress.com/w/wholesale-alfa-awus036ach.html) |
| **TP-Link TL-WN722N v1** (only v1) | Atheros AR9271 | 2.4GHz | [Amazon](https://www.amazon.com/s?k=TP-Link+TL-WN722N+v1) | [AliExpress](https://www.aliexpress.com/w/wholesale-tl-wn722n.html) |
| **TP-Link Archer T2U Plus** (budget, ~1000 INR) | RTL8821AU | 2.4 / 5GHz | [Amazon](https://www.amazon.com/s?k=TP-Link+Archer+T2U+Plus) | [AliExpress](https://www.aliexpress.com/w/wholesale-archer-t2u-plus.html) |

- **Alfa** adapters ship worldwide and are the most reliable; the **AWUS036ACM** is my top pick (dual-band, in-kernel driver, no out-of-tree mess).
- **TP-Link** is a cheaper way to learn on, but monitor mode is less reliable. For the **TL-WN722N get v1 only**: v2 and v3 use a Realtek chip that needs patched drivers.
- Avoid the TP-Link Archer T3U Plus (RTL8812BU): it needs an out-of-tree driver and injection is unreliable.

