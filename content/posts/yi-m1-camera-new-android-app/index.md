---
title: "My YI M1 Was Abandoned, So I Had AI Help Me Write It a New App"
date: 2026-12-19
draft: false
tags: ["camera", "yi-m1", "android", "reverse-engineering", "bluetooth", "ai", "open-source"]
summary: "I own a YI M1, a cheap Chinese mirrorless camera its maker walked away from years ago. The official app no longer installs on new phones, and the camera is useless without it. With AI doing the decompiling and protocol digging, I wrote a new open-source app: M1 Revive."
keywords: [
  "yi m1 app",
  "yi mirrorless app not working",
  "yi mirrorless app android",
  "yi m1 android 14",
  "yi m1 wifi password",
  "yi m1 remote control app",
  "xiaoyi m1 camera app",
  "yi m1 install failed no matching abis"
]
---

I have a YI M1, an el-cheapo Chinese "DSLR". Technically it's mirrorless, but it has the look
and it takes real lenses. YI, the Xiaomi-backed company better known for action cams, launched
it in 2016 for about $330.

{{< gallery >}}
  <img src="camera-front.jpg" class="grid-w50" alt="The YI M1 with a Lumix 25 mm f/1.7 lens, front" />
  <img src="camera-side.jpg" class="grid-w50" alt="The YI M1 with a Lumix 25 mm f/1.7 lens, from the side" />
{{< /gallery >}}

For the money it's a lot of camera:

- 20 MP Micro Four Thirds sensor (a Sony one), RAW in DNG
- takes any Micro Four Thirds lens, Panasonic or Olympus; mine wears a Lumix 25 mm f/1.7
- 4K video at 30 fps
- 3-inch touchscreen; few buttons, so most settings live on the screen
- no viewfinder, no flash

It still takes nice pictures.

YI abandoned it. The last firmware is 3.2. The last version of the phone app, *YI Mirrorless*,
is 3.1.6 from May 2019. Without that app there's no remote shutter and no way to get photos
onto the phone, other than pulling the SD card.

## The app stopped working

My new phone wouldn't install it:

```text
INSTALL_FAILED_NO_MATCHING_ABIS
```

The app ships only 32-bit code, and current phones (Pixel 7 and later, among others) run only
64-bit apps. A [community-patched 64-bit build](https://github.com/feletoch/Yi-M1-Android-app-patch)
exists, so I tried that. It installed, then asked
me to type the camera's Wi-Fi password by hand, and the phone still wouldn't join.

Two things are broken there:

- Since Android 10, apps can't add Wi-Fi networks the old way, which is exactly what the app
  tries to do.
- Even after I joined the camera's Wi-Fi by hand, the app's traffic went out over mobile data.
  The camera's Wi-Fi has no internet, so Android doesn't send anything through it unless an app
  asks for that network specifically. The old app never asks.

Turning mobile data off made it work. That's a workaround, not a fix.

## Letting AI do the digging

I didn't want to spend weeks reading decompiled Java, so I gave the job to Claude Code and plugged the phone in over USB.

It decompiled the APK, read through the code, and worked out how the camera talks to the app.
It cross-checked that against what others had already reverse engineered:
[bullbin](https://github.com/bullbin/xiaoyi_m1_re_liveview) (Bluetooth handshake and live
view) and [Qgrade](https://gist.github.com/Qgrade/ad147a94043ec2319f0156031e0c6d48) (HTTP
commands). Then it wrote a new app from scratch, installed it on the phone, and read the logs
while I held the camera.

My job was the physical part: switch the camera on, press **Accept** when it asked to pair,
point it at the Christmas tree, report what I saw on the screen.

It got things wrong along the way, and the real camera caught them. It guessed that the camera
lists files oldest first, so auto-save never fired; the camera lists them newest first. The
editor waited for the full 7 MB photo before you could touch anything, which takes 20 seconds
over the camera's slow Wi-Fi, so it switched to editing the preview. Each fix took minutes,
because it could read the logs itself.

## How the camera talks

Once you know it, it's simple:

{{< mermaid >}}
sequenceDiagram
    participant P as Phone
    participant C as YI M1
    P->>C: Bluetooth: pair (press Accept on the camera, once)
    P->>C: Bluetooth: unlock session
    C-->>P: Bluetooth: Wi-Fi name and password
    P->>C: Join the camera's Wi-Fi
    P->>C: HTTP commands to 192.168.0.10 (shutter, settings, photos)
    C-->>P: Live view: JPEG frames over UDP
{{< /mermaid >}}

The Android 10+ fix is one call: ask Android for that exact Wi-Fi network, then bind the app to
it. Traffic goes to the camera even with mobile data on, and you never type a password.

The whole protocol is written up in the repo's
[PROTOCOL.md](https://github.com/phoinixgrr/m1-revive/blob/main/docs/PROTOCOL.md).

## M1 Revive

The result is **M1 Revive**. No account, no cloud, no tracking.

Version 1.0 goes further than YI's app ever did: focus peaking, false colour, subject tracking, a
smile shutter, star trails. It's about 21 MB, most of it face detection that runs on the phone
(the old app was 23 MB).

{{< gallery >}}
  <img src="welcome.png" class="grid-w25" alt="Connect screen" />
  <img src="remote.png" class="grid-w25" alt="Live view with focus peaking, focus meter and exposure meter" />
  <img src="exposure.png" class="grid-w25" alt="EV slider over the live view" />
  <img src="modes.png" class="grid-w25" alt="Exposure modes explained in plain words" />
  <img src="false-colour.png" class="grid-w25" alt="False colour exposure map" />
  <img src="tracking.png" class="grid-w25" alt="Subject tracking box on the live view" />
  <img src="assists.png" class="grid-w25" alt="Assists, face detection, smile and motion shutter" />
  <img src="more.png" class="grid-w25" alt="Timer, time-lapse, bracketing and scenes" />
  <img src="photos.png" class="grid-w25" alt="Photos on the card, grouped by day" />
  <img src="create.png" class="grid-w25" alt="Create from photos: time-lapse video, HDR, star trails, smooth long exposure" />
  <img src="share.png" class="grid-w25" alt="Quick share or original" />
  <img src="edit.png" class="grid-w25" alt="Quick editor" />
{{< /gallery >}}

*The photos on my card are family pictures, so they're blurred in the screenshots.*

- **One-tap connect.** Bluetooth finds the camera, and the phone joins its Wi-Fi by itself. With
  the app open, switching the camera on is enough.
- **Remote.** Live view, every setting on one screen, an EV slider, tap to focus, and the volume
  keys as a shutter button. Self-timer, time-lapse, bracketing and one-tap scenes.
- **Assists.** Focus peaking with a focus meter for manual lenses, zebras, false colour, and an
  exposure meter that tells you in words when a shot is too dark or the highlights are gone.
- **Smart shooting, on the phone.** Face autofocus, a smile shutter that waits for open eyes,
  subject tracking (press and hold anything), and a motion shutter like a trail camera.
- **Photos.** Browse the card by day, save new ones in one tap, and share to Viber, WhatsApp or
  Messenger. *Quick share* sends a 2048 px copy, which is about ten times smaller.
- **Create.** Turn a burst into a time-lapse MP4, an HDR merge, star trails, or a silky long
  exposure.
- **Quick edits.** Crop for Instagram, rotate, warm it up, then share.

Two things the app can't fix, because they're in the camera. Live view stutters when neighbours'
Wi-Fi crowds channel 11, which the camera can't leave; the app now says so instead of leaving you
guessing. And once the camera has autofocused, its focus ring stops working in manual focus until
it restarts. YI's app has the same bug. M1 Revive spots it and offers to restart the camera for you.

## Get it

It's free and open source: **[github.com/phoinixgrr/m1-revive](https://github.com/phoinixgrr/m1-revive)**.
Download the APK from [Releases](https://github.com/phoinixgrr/m1-revive/releases/latest).
It needs Android 10 or newer.

I've only tested it with my own camera (firmware 3.2-int) and a Pixel 10 Pro XL. If you try it
on another phone or firmware, tell me in the comments or open an issue on GitHub, whether it
works or not.

If your M1 is sitting in a drawer, charge the battery and give it another go.
