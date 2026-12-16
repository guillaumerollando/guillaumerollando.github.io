---
layout: default
lang: en
title: "How to cast to a TV without Chromecast, using DLNA"
description: "Send a video from an Android phone to a smart TV without a Chromecast, using DLNA: supported TVs, steps, and fixes when the TV does not show up."
autre_langue: /blog/caster-tele-sans-chromecast
autre_langue_nom: Français
---

# How to cast to a TV without Chromecast

<p class="maj">Updated December 16, 2026</p>

**In short:** most Samsung, LG, Sony, Philips, Panasonic and Hisense smart TVs can receive a video without a Chromecast, thanks to **DLNA**. You only need the phone and the TV on the same Wi-Fi, and an Android app that speaks DLNA. Nothing to buy or plug in.

## What is DLNA?

It is a standard built into many smart TVs. The phone gives the TV the address of a video, and the TV plays it by itself. Android's usual cast button mostly looks for Google Cast devices, so a DLNA TV can work without ever showing up there.

## The steps

1. Turn the TV on and connect it to the same Wi-Fi as the phone.
2. Install an app that supports DLNA. The examples below use [Tivicast](/universal-tv-cast/en), our own app, free and with no ads. BubbleUPnP and Web Video Caster support DLNA too.
3. Pick the TV from the list.
4. Choose what to send: a video from a website, a movie from your NAS, a photo.
5. If the TV asks you to allow the phone, accept.

## The TV does not show up?

- **Wi-Fi:** a “guest” network often stops devices from seeing each other. Put both on the main network.
- **Standby:** turn the TV fully on, it does not always answer in standby.
- **TV settings:** look for a content sharing, DLNA or mobile device connection option, and turn it on.
- **A VPN on the phone:** turn it off while you try.
- **Last resort:** in Tivicast, use “Add a TV by IP address”. The address is in the TV's network settings.

## The video does not start?

- **Unsupported format:** the TV must be able to play the video. MP4 with H.264 works almost everywhere; HEVC, AV1 and VP9 depend on the TV.
- **Protected video:** Netflix, Disney+ and similar services do not work over DLNA. Use their app on the TV.
- **Missing subtitles:** many TVs ignore subtitles sent over DLNA.

## DLNA or Google Cast?

If your TV has Google Cast (Google TV, Android TV, Chromecast), use it: subtitles work better there. Otherwise, DLNA saves you from buying a dongle.

Not sure which app to use? Here is [our comparison of cast apps with no ads](/blog/web-video-caster-alternative-no-ads).
