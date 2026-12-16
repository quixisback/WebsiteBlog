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

#   File headers

| Property | Value |
| --- | --- |
| Android version | `7.1.2` |
| Build number | `S223-V1.3-SHUANGJIA_LVDS_21.5_2021-12-20_v0.10` |
| Device model | `S223-V1.3-SHUANGJIA_LVDS` or `Sonka ProCare L30` |

| Property | Value |
| --- | --- |
| Name | `base.apk` |
| Size | 23 MB |
| MD5 checksum | `83710dac78a820e7593f0b5327e23138` |
| SHA-256 checksum | `bfec64f849769a75788b055afc27491b4320b4c19bef33802f5cf85ba15d1141` |

> This is a legally bought second-hand machine.
{: .prompt-danger }

- Filename: `base.apk`
- Type: Android executable

Lucky for us, the machine comes pre-rooted, and the root binaries are publicly accessible! 
#  KIOSK SETUP 
 install [Termux F-droid](https://f-droid.org/en/packages/com.termux/) on the kiosk , then follow these steps
- connect the kiosk to a into a wire-less internet 
- on the kiosk's termux type `sshd` 
  - type in the kiosk `passwd` and set up an easy to remember password <---- note that step  
  - if it shows not installed type in `pkg install openssh` and try again
  - and then type in `ifconfig`  
  - look at the line that says "wlan0" or "wlp2s0"
  - note that *IP ADDRESS*
  - IMAGE GOES HERE !!!!!!!!!
  - paste in this code `su -c "cp /data/app/cn.szsonka.sonkahealth*/base.apk /sdcard/"`            <----- if failed see the troubleshooting guide at the bottom 
#  WINDOWS GUIDE 

-  press `win+r`
-  write in the box `cmd` 
  - type in `mkdir WorkStation`
  - and then `scp -P 8022 root@THE_IP_FOR_YOUR_KIOSK:/sdcard/base.apk .` to copy it on your windows computer 
  - put it the password you made in the `passwd` step
  - use `dir` to confirm the apk is on your computer
- installation 
  - install java by using this [link](https://adoptium.net/) and install the LTS version 
  - install android studio cli from [here](https://developer.android.com/studio#command-line-tools-only)
    - when you confirm the installation of android studio cli tools type in `sdkmanager.bat --install "build-tools;36.0.0` to install apk signer " 

 -  apktool is the tool that will allow us to modify the apk install it by clicking [here](https://apktool.org/docs/install/) and follow the on screen instructions 
- confirmation (run the following in cmd)
  -  confirm java by typing in   `java --version` ( it should display an output if it doesn't check the troubleshooting guide at the bottom)
  -  confirm installation by using `apktool --version` (TIP: you can install jadx too for more in depth analysis by clicking [here](https://github.com/skylot/jadx/releases)
  -  confirm command line tools by running `adb --version`  <------ if it says command not found see the trouble shooting guide at the bottom 
- de-compile & edit 
  - de-compile the apk by using `apktool d base.apk` it should take a minute or two`
- head to the folder named `base` after you run the command 
- edit  `smali/cn/szsonka/sonkahealth/utils/PrefUtils.smali` (may differ if different version) <---------- if wrong see troubleshooting guide at the bottom 
- look for this line  `getSkipRegisterPage` (it should be line 1876) 
  - below it should be a line the says  `const/4 v1, 0x0` change it to say ` const/4 v1, 0x1`
IMAGE HERE!!!!!!!!
- compiling the apk
  - recompile it with apktool by using `apktool b base -o base.apk` ( you must not be in the directory ) (CAUTION: IT WILL NOT WORK IF U DON'T SIGN IT
  -  make a signing key by just pasting `keytool -genkeypair -v -keystore sonka-release.jks -alias sonka -keyalg RSA -keysize 2048 -validity 10000` it will create the signing key 
> if you plan on editing the apk again make sure you have a backup of the file as an ease of mind this is not a required step
{: .prompt-danger }
  - use the key you generated to sign the APK `apksigner sign --ks sonka-release.jks --ks-key-alias sonka base.apk`
- moving the file 
  - you can move the file by just using "WhatsApp" making a python server or just using  a service like "limewire" bluetooth sharing does NOT work 
you have now officaly bypassed the login of your kiost
#  LINUX GUIDE 
- installation 
  - fedora
    - install java  `sudo dnf install java-latest-openjdk-devel`
  - ubuntu/debian
    - sudo apt install default-jdk   
  - arch 
    - sudo pacman -S jdk-openjdk
    

    
