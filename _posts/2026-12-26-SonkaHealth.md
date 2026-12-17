---
title: Sonka kiosk bypass
date: 2026-12-14 00:00:00 +0300
categories: [APK, Guide]
tags: []
pin: false
---

This post is for educational purposes only. I bought a *Sonka ProCare L30*, only to find out the device's *WorkStation* application was locked.

I attempted to contact Sonka but had no luck.

Rather than leaving a fully functioning machine locked behind software, I decided to unlock it. Here's how.

## File headers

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

## Kiosk setup

Install [Termux F-droid](https://f-droid.org/en/packages/com.termux/) on the kiosk, then follow these steps:

- Connect the kiosk to a into a wire-less internet
- On the kiosk's termux type `sshd`
  - Type in the kiosk `passwd` and set up an easy to remember password <---- note that step
  - If it shows not installed type in `pkg install openssh` and try again
  - And then type in `ifconfig`
  - Look at the line that says "wlan0" or "wlp2s0"
  - Note that *IP ADDRESS*
  - IMAGE GOES HERE !!!!!!!!!
  - Paste in this code:
    ```
    su -c "cp /data/app/cn.szsonka.sonkahealth*/base.apk /sdcard/"
    ```
    <----- if failed see the troubleshooting guide at the bottom

## Windows guide

- Press `win+r`
- Write in the box `cmd`
  - Type in `mkdir WorkStation`
  - And then `scp -P 8022 root@THE_IP_FOR_YOUR_KIOSK:/sdcard/base.apk .` to copy it on your windows computer
  - enter password you made in the `passwd` step
  - Use `dir` to confirm the apk is on your computer
- Installation
  - Install java by using this [link](https://adoptium.net/) and install the LTS version
  - Install android studio cli from [here](https://developer.android.com/studio#command-line-tools-only)
    - When you confirm the installation of android studio cli tools type in `sdkmanager.bat --install "build-tools;36.0.0` to install apk signer
  - Apktool is the tool that will allow us to modify the apk install it by clicking [here](https://apktool.org/docs/install/) and follow the on screen instructions
- Confirmation (run the following in cmd)
  - Confirm java by typing in `java --version` (it should display an output if it doesn't check the troubleshooting guide at the bottom)
  - Confirm installation by using `apktool --version` (TIP: you can install jadx too for more in depth analysis by clicking [here](https://github.com/skylot/jadx/releases))
  - Confirm command line tools by running `adb --version` <------ if it says command not found see the trouble shooting guide at the bottom
- De-compile & edit
  - De-compile the apk by using `apktool d base.apk` it should take a minute or two
  - Head to the folder named `base` after you run the command
  - Edit `smali/cn/szsonka/sonkahealth/utils/PrefUtils.smali` (may differ if different version) <---------- if wrong see troubleshooting guide at the bottom
  - Look for this line `getSkipRegisterPage` (it should be line 1876)
    - Below it should be a line the says `const/4 v1, 0x0` change it to say `const/4 v1, 0x1`

    IMAGE HERE!!!!!!!!

- Compiling the apk
  - Recompile it with apktool by using `apktool b base -o base.apk` (you must not be in the directory) (CAUTION: IT WILL NOT WORK IF U DON'T SIGN IT)
  - Make a signing key by just pasting:
    ```
    keytool -genkeypair -v -keystore sonka-release.jks -alias sonka -keyalg RSA -keysize 2048 -validity 10000
    ```
    it will create the signing key

    > If you plan on editing the apk again make sure you have a backup of the file as an ease of mind this is not a required step
    {: .prompt-danger }

  - Use the key you generated to sign the APK:
    ```
    apksigner sign --ks sonka-release.jks --ks-key-alias sonka base.apk
    ```
  - confirm the apk is signed 
  ```
  apksigner verify base.apk
  ```
- Moving the file
  - You can move the file by just using "WhatsApp" making a python server or just using a service like "limewire" bluetooth sharing does NOT work

You have now officially bypassed the login of your kiosk.

## Linux guide

- Installation

  - Fedora
    - Install java `sudo dnf install java-latest-openjdk-devel`
    - Install snap `sudo dnf install snapd`
    - Install apktool via snap `sudo snap install apktool`
    - Alternatively install apktool manually if you don't like snap
      - Download the linux wrapper from [here](https://raw.githubusercontent.com/iBotPeaches/Apktool/master/scripts/linux/apktool)
      - Download the latest apktool `.jar` from [here](https://github.com/iBotPeaches/Apktool/releases)
      - Place both files in `/usr/local/bin` and rename the jar to `apktool.jar`
      - Make them executable using `sudo chmod +x /usr/local/bin/apktool /usr/local/bin/apktool.jar`

  - Ubuntu/Debian
    - Install java `sudo apt install default-jdk`
    - Install apktool `sudo apt install apktool`
    - Alternatively, install apktool via snap if you don't like snap you can install it from here
      - Install snap `sudo apt install snapd`
      - Install apktool `sudo snap install apktool`
    - Alternatively, install apktool manually using the wrapper and jar method above.

  - Arch
    - Install java `sudo pacman -S jdk-openjdk`
    - Install apktool using AUR `yay -S apktool`
    - Install android sdk tools `yay -S android-sdk-cmdline-tools-latest android-sdk-build-tools android-sdk-platform-tools`
  - Install apk signer by typing `sdkmanager --install "build-tools;36.0.0"`

- Confirmation (run the following in your terminal)
  - Confirm java by typing `java --version`
  - Confirm apktool by typing `apktool --version`
  - Confirm apk signer by typing `apksigner version`
  - Confirm command line tools by running `adb --version` (if it says command not found, check the troubleshooting guide at the bottom)
  - TIP: you can install jadx too for more in-depth analysis by clicking [here](https://github.com/skylot/jadx/releases)

- De-compile & edit
  - Create a working directory by typing `mkdir WorkStation && cd WorkStation`
  - Copy the apk from the kiosk using `scp -P 8022 root@THE_IP_FOR_YOUR_KIOSK:/sdcard/base.apk .`
  - Use `ls` to confirm the apk is on your computer
  - De-compile the apk by using `apktool d base.apk` it should take a minute or two
  - Head to the folder named `base` after you run the command
  - Edit `smali/cn/szsonka/sonkahealth/utils/PrefUtils.smali` (may differ if different version)
  - Look for this line `getSkipRegisterPage` (it should be around line 1876)
  - Below it should be a line that says `const/4 v1, 0x0` change it to say `const/4 v1, 0x1`
IMAGE GOES HERE!!!!!
- Compiling the apk
  - Return to the parent directory using `cd ..`
  - Recompile it with apktool by using `apktool b base -o base.apk`
  - Make a signing key by pasting `keytool -genkeypair -v -keystore sonka-release.jks -alias sonka -keyalg RSA -keysize 2048 -validity 10000` it will create the signing key
  - If you plan on editing the apk again make sure you have a backup of the key this is not a required step 
  - Use the key you generated to sign the apk `apksigner sign --ks sonka-release.jks --ks-key-alias sonka base.apk`
  - Verify the signature using `apksigner verify base.apk`

- Moving the file
  - You can move the file by just using WhatsApp, making a Python server or using a service like LimeWire
  - Bluetooth sharing does NOT work

You have now officially bypassed the login of your kiosk!

#  EXTRAS 
| Property | Value |
| --- | --- |
| admin Codes | `666666`,`890345`,`238910` | 
| Database    | the database sits in `/data/data/cn.szsonka.sonkahealth*/databases/sonka.db` |

( tip1: the codes are located in "YOUR_APKTOOL_OUTPUT_FOLDER"/smali/cn/szsonka/sonkahealth/constant/Constants.smali *if you followed this guide your apktool output folder would be* `base`)
( tip2: you can extract phone numbers from pre-recorded customers which you cant do even with the admin codes , the admin codes only give you reports but not the numbers , along with everything you would normally get from the admin codes ) 
you can get into the admin passcode area by clicking the sonka logo on the top middle multiple times in the language selector screen

IMAGE GOES HERE!!!!!! 
