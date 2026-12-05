---
layout: default
lang: en
title: Privacy Policy — Kipo
app: Kipo
app_url: /kipo/
autre_langue: /kipo/confidentialite
autre_langue_nom: Français
---

# Kipo Privacy Policy

<p class="maj">Last updated: December 5, 2026</p>

Kipo is an Android and iOS app to organise events and chat in groups, published by **{{ site.editeur }}** ({{ site.pays }}). The data controller is **{{ site.editeur }}**, who can be reached at **[{{ site.confidentialite }}](mailto:{{ site.confidentialite }})**.

**In short:** you need an account (email, Google or Apple). Your messages and your event album photos are end-to-end encrypted: we cannot see them. Messages are erased from our servers after 7 days. Kipo never handles your money, only reads your calendar if you ask it to (and keeps only the times), and only shares your availability if you turn it on. No ads, no usage analytics, no selling of data. You can delete your account at any time from the app or at [kipo-app.fr/delete-account](https://kipo-app.fr/delete-account).

## 1. Your account data

- **Identity:** email address, first and last name, profile photo (optional). Your email is never shown to other users.
- **Sign-in:** password (stored hashed in our database, never in plain text) or Google / Apple identifier; a 6-digit code sent by email confirms your address and is used if you forget your password.
- **Your activity in the app:** events you created or joined, invitation replies, groups, favourites, people met by QR code, users you blocked, reports you made.
- **Device:** notification token (to send you alerts), IP address and device type in the server's technical logs.

## 2. Your messages, media and albums

- Messages (text, voice, photos, videos) and **event album photos** are **encrypted on your phone** before they are sent (AES-256-GCM, keys exchanged between members). We only store data we cannot read.
- **Messages are erased from our servers at most 7 days after they are sent.** Album photos stay as long as the event exists (see "How long"). Messages you *save* and albums you keep as a *memory* stay only on your phone.
- Your private encryption key is backed up in your phone's vault (Google Block Store on Android, iCloud Keychain on iPhone), encrypted by Google or Apple with your screen lock: neither they nor we can read it. For an email account, a backup copy encrypted with your password is also kept on our servers (we cannot read it). If your key is lost, the other members' phones automatically send you back the keys of the conversations you share.
- Android automatic backups are disabled for Kipo.

## 3. Organising together: expenses, money pots, dates

- **Shared expenses and money pots:** Kipo keeps the accounts, but **no money goes through the app**. We store what participants enter: expense titles and amounts, who paid, who they are split between, repayments recorded, money pots (title, suggested amount, target) and each person's pledge (amount, "transfer sent", "received"). This data is **not** end-to-end encrypted: it is visible to the event's participants and stored on our servers like events.
- **Your repayment details** (optional: account holder name, IBAN, phone number for Wero, payment link): you add them in your profile. They are only shown to the participants of an event **who owe you money** or who take part **in your money pot**, so they can send you a transfer. Never elsewhere, never to third parties. You can erase them at any time.
- **Date poll:** the proposed dates and everyone's answers (free, maybe), visible to participants.
- **Money pot reminder:** the person collecting can send a notification to those who haven't paid yet, at most once every 3 days.
- **"Activity" summary (the bell):** it is computed from the data above when you open it; nothing more is stored.

## 4. Shared availability and calendar

- **Off by default.** If you turn it on, you choose who sees your availability: your favourites, or your Kipo network (people from your groups, your events and people you have chatted with). A blocked user never sees it.
- **Only "busy" time slots are shared**, never what you are doing, where or with whom. They come from the Kipo events you attend and from slots you add yourself (without a title).
- **Phone calendar import (optional):** if you turn it on, Kipo reads your calendar **on your phone, read-only** (it cannot write anything to it). Only the **start and end times** of appointments in the next 31 days are sent: never the title, place, notes or guests. All-day events and appointments marked "free" are ignored. These times are replaced at each sync and **erased as soon as you turn the import off**.
- In a date poll, participants only see how many people are busy on each date, not who.

## 5. Reporting and blocking

You can block a user (they can no longer message you privately or see your availability) or report them. A report contains the reason, your optional comment and, if you choose to attach them, a few messages you decrypted yourself. It is reviewed by the publisher and is not shared with the reported person. We may suspend or delete an account that breaks the [terms](terms).

## 6. Who processes your data (processors)

| Provider | Role | Data |
|---|---|---|
| **Clever Cloud** (French company, servers in France — Paris region) | Hosting of the app server, the database (daily backup) and files | Account, events, groups, encrypted messages, profile photos, encrypted media and albums, expenses and money pots, repayment details, availability; IP address and technical logs |
| **Brevo** (French company) | Sending the app's emails (confirmation code, forgotten password) | Your email address and the content of these emails |
| **Google Firebase Cloud Messaging** / **Apple Push** | Sending notifications | Notification token, generic alert text (never the content of a message) |
| **Google / Apple** | "Sign in with…" (optional); phone vault for your encryption key | Identifier and email of the chosen account; encrypted key, unreadable to them |
| **event-to-calendar.com** | "Add to calendar" button (optional) | Title, description and place of the event you add |

Some of these providers may process data outside the European Union, with contractual safeguards (European Commission standard clauses). We sell no data and show no ads.

## 7. Android / iOS permissions

- **Camera, microphone:** take a photo, send a voice message, scan a QR code.
- **Photos and videos:** you pick the images to send with the phone's picker (Kipo does not browse your gallery); save a media you received to your gallery (write only).
- **Calendar (optional, read-only):** only if you turn on calendar import in "My availability".
- **Notifications:** be told about a message, an invitation, an announcement, a money pot or a date poll.

None of these permissions are used in the background for other purposes. Kipo does not access your contacts, your location or your text messages.

## 8. Why we use this data (legal bases)

| Use | Legal basis (GDPR) |
|---|---|
| Account, events, groups, messages, albums | Performance of the service you asked for (contract) |
| Expenses, money pots, date polls, repayment details | Performance of the contract (tools you choose to use) |
| Shared availability, calendar import | Your choice, which you can withdraw at any time (consent) |
| Notifications | Performance of the contract; you can turn them off on your phone |
| Technical logs, security, abuse prevention, reports | Legitimate interest of the publisher in protecting the platform and its users |
| Add to calendar | Your choice each time (consent) |
| Legal obligations (court order) | Legal obligation |

## 9. How long

| Data | Duration |
|---|---|
| Messages and media sent | 7 days at most on our servers |
| Events, with their albums, expenses, money pots and polls | Deleted 7 days after they end; up to 60 days if accounts are still to be settled. "Memories" stay only on your phone |
| Repayment details | Until you erase them, or until the account is deleted |
| Availability | Setting and slots: until you remove them; imported calendar: replaced at each sync, erased when turned off |
| Account and profile | Until the account is deleted |
| Technical logs | Depending on the host (a few weeks at most) |
| Reports | As long as needed for the platform's safety |

## 10. Delete your account

*Profile › Edit my profile › Delete my account*, or the page [kipo-app.fr/delete-account](https://kipo-app.fr/delete-account) if you no longer have the app. Your access, name, email, photo, keys, repayment details, availability, date poll answers and links with groups and events are erased. Expenses and money pots you took part in remain, without your name, so others can settle their accounts; photos you added to an album remain, encrypted, until the event is deleted. Details of what may remain are on that page.

## 11. Minimum age

Kipo is for people **aged 15 and over**. If you think a younger child has an account, write to us: we will delete it.

## 12. Your rights

You can access, correct, erase or retrieve your data, and restrict or object to its processing, by writing to [{{ site.confidentialite }}](mailto:{{ site.confidentialite }}). We reply within one month. You can also file a complaint with the **CNIL** ([cnil.fr](https://www.cnil.fr)).

## 13. Changes

If this policy changes, the date above changes and, for a significant change, the app lets you know.
