---
title: Sonka kiosk bypass
date: 2026-12-14 00:00:00 +0300
categories: [APK, Digest]
tags: []
pin: false
---

This post is for educational purposes only. I bought a *Sonka ProCare L30*, only to find out the device's *WorkStation* application was locked.

I attempted to contact Sonka but had no luck.

Rather than leaving a fully functioning machine locked behind software, I decided to unlock it. Here's how.

### File headers

| Property | Value |
| --- | --- |
| Android version | `7.1.2` |
| Build number | `S223-V1.3-SHUANGJIA_LVDS_21.5_2021-12-20_v0.10` |
| Device model | `S223-V1.3-SHUANGJIA_LVDS` or `Sonka ProCare L30` |

| Property | Value |
| --- | --- |
| Name | `WorkStation.apk` |
| Size | 23 MB |
| MD5 | `83710dac78a820e7593f0b5327e23138` |
| SHA-256 | `bfec64f849769a75788b055afc27491b4320b4c19bef33802f5cf85ba15d1141` |

> This is a legally bought second-hand machine.
{: .prompt-danger }

- Filename: `WorkStation.apk`
- Type: Android executable

Lucky for us, the machine comes pre-rooted, and the root binaries are publicly accessible! 

 install [Termux F-droid](https://f-droid.org/en/packages/com.termux/) on the kiosk , then follow these steps
- connect the kiosk to a into a wire-less internet 
- on the kiosk's termux type `sshd` 
  - type in the kiosk `passwd` and set up an easy to remember password <---- note that step  
  - if it shows not installed type in `pkg install openssh` and try again
  - and then type in `ifconifg`  
  - look at the line that says "wlan0" or "wlp2s0"
#![fig0]({{ '/assests/img/fig0.png' | relative url }})
  - note that *IP ADDRESS* 
#  WINDOWS GUIDE 
-  press `win+r`
-  write in the box `cmd` 
  - type in `mkdir WorkStation`
  - and then `scp -P 8022 root@THE_IP_FOR_YOUR_KIOSK:/DA
  - and  
