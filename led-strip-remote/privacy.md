---
layout: default
lang: en
title: Privacy Policy — Universal LED Strip Remote
app: Universal LED Strip Remote
app_url: /led-strip-remote/
autre_langue: /led-strip-remote/confidentialite
autre_langue_nom: Français
---

# Universal LED Strip Remote Privacy Policy

<p class="maj">Last updated: December 22, 2026</p>

Universal LED Strip Remote is an Android and iPhone app that controls LED strips and smart lights. It is published by **{{ site.editeur }}** ({{ site.pays }}). The data controller is **{{ site.editeur }}**, reachable at **[{{ site.confidentialite }}](mailto:{{ site.confidentialite }})**.

**In short:** no account, no ads, no analytics, no server. Nothing is sent to the publisher: everything you save stays on your phone, and in its backup if you turned it on. The app only talks to your lights: over Bluetooth, on your local Wi-Fi or by infrared.

## 1. What stays on your phone

The app stores **only on your device**:

- the lights you add: the name you give them, their type, the Bluetooth or local network address of their controller, the codes of their infrared remote;
- your rooms, and which lights are in each room;
- your scenes and patterns;
- your schedules;
- your approximate location, rounded to about ten kilometers, if you set a schedule at sunrise or sunset;
- the last state sent to each light (on or off, color, effect), because many controllers don't report it back;
- the access key some lights give when you press their button (Hue bridge, Nanoleaf).

This data is **never sent** to the publisher or to any server. On Android, if your phone's backup is on, Google keeps a copy in your Google account (your lights, rooms, scenes, schedules and access keys), to put it back on your next phone. You can turn it off or erase it in Android settings. That backup is handled by Google, and the publisher never has access to it. On iPhone, it can be part of your iPhone backup (iCloud or computer) if you turned it on. That backup is handled by Apple, and the publisher never has access to it. The data on the phone is deleted when you uninstall the app, or when you clear its data in Android settings.

## 2. Bluetooth

The app looks for controllers around you when you add a light, then connects to them to send your commands. It only reads the name and address of Bluetooth devices in range, to recognize the controllers. It **does not use Bluetooth to locate you**.

## 3. Local Wi-Fi

To recognize Wi-Fi lights, the app sends short discovery messages **on your local network**. It listens for their replies: name, model and local address. Then it controls those lights directly on your network. These exchanges never leave your network: nothing goes through the internet.

## 4. Putting a new light on your Wi-Fi (Android)

A new Wi-Fi light creates its own small network. To find it, the app looks at the Wi-Fi networks around you. Android requires the location permission for this, even on recent versions. The app asks for it only at that moment and, for this, **doesn't read your location**.

You then give the name and password of your Wi-Fi. You can type them, scan your router's QR code, or pick an image of that QR code. The app sends them **only to the light**, over its small network, and doesn't save them. In the Google Play version, QR scanning goes through Google's scanner, which gives the app only the text of the code. The app receives neither the camera image nor your other photos. In the libre version (F-Droid), the scanner is built into the app and the image stays on your phone.

## 5. Infrared (Android)

If your phone has an IR blaster, the app uses it to send remote-control signals to your strips. No data is received this way. No iPhone has an IR blaster.

## 6. Reporting a problem

If you tap "Report a problem" or shake the phone, the app prepares an email that **you send yourself** from your mail app. This email contains:

- the app and system version;
- the phone model, the language and the open screen;
- the number and type of your lights, and the Bluetooth status;
- the names of the Bluetooth devices seen during the last search and, for those without a name, their type and manufacturer code (never their address);
- your answer to the question "How do you usually control this strip?", if the app found nothing.

This information is used only to fix the problem. The email only leaves if you send it. It is kept for as long as it takes to answer you.

## 7. Shortcuts and widget

The app accepts links, for example to turn a room on. A shortcut or automation app can open them on your phone. On Android, the "Rooms" widget uses these same links. These links only turn your lights on or off: they give access to no data.

## 8. Reviews and crash reports

In the Google Play version, the app may suggest leaving a review, at most 3 times. It uses Google Play's official window for this, and the app doesn't see your rating. If you agreed to share diagnostic data with Google or Apple, they may send the publisher **anonymous** crash reports: phone model, system version, where the crash happened. These reports are used only to fix bugs.

## 9. Permissions

- **Android**: the app asks for Bluetooth, to find and control lights. It also asks for location, only to see the networks of new Wi-Fi lights (and for Bluetooth on Android 11 and older), without using it to locate you. If you set a schedule at sunrise or sunset, it reads your approximate location **once**, to work out when the sun sets where you live; that location stays on your phone. It also uses Wi-Fi state, local network messages, network access, the IR blaster and vibration (touch feedback).
- **iPhone**: the app asks for Bluetooth and local network access, to find and control your lights.

It doesn't access your contacts, microphone, files or photos (except the QR code image you pick yourself).

## 10. Why this data (legal bases)

| Use | Legal basis (GDPR) |
|---|---|
| Lights, rooms, scenes, Bluetooth and local Wi-Fi search, setting up a new light's Wi-Fi | Running the app you asked for (performance of a contract) |
| "Report a problem" email | Your request (performance of a contract) |
| Crash reports | Legitimate interest in fixing bugs |

## 11. Children

The app is meant for people aged 13 and over. It collects no data, and therefore no data from children.

## 12. Your rights

Since the data stays on your phone, you control it directly. To erase it, you can delete a light or a room (long press), uninstall the app or clear its data. The copy kept by Google can be erased in Android's backup settings.

Under the GDPR, you have the right to access, rectify, erase, object and restrict processing. For any question: **[{{ site.confidentialite }}](mailto:{{ site.confidentialite }})**. You can also lodge a complaint with the French data protection authority, the **CNIL** ([cnil.fr](https://www.cnil.fr/en/)).

## 13. Changes

This policy may change with the app. The date at the top shows the latest version. For any important change, the app will let you know.
