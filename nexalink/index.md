---
# NexaLink = PC server (Windows, Microsoft Store) cho tinh nang "Dieu khien PC" cua app Edu.
# Nguon (2026-11-25): tmk_edu_server lib/core/constants/api_constants.dart (cong 2222 Socket.IO + 2224 HTTP),
# lib/core/network/secure/secure_channel.dart (X25519 + HKDF-SHA256 + ChaCha20-Poly1305, PIN 6 so),
# lib/core/constants/socket_constants.dart (su kien chuot / ban phim / file / thong tin may),
# lib/features/file_transfer/data/stores/upload_save_directory_store.dart (thu muc luu do nguoi dung chon),
# pubspec.yaml (khong co quang cao, khong tai khoan, khong analytics); lib/ khong goi HTTP ra Internet.
# 2026-12-25: them phan app Android (AdMob + UMP + quang cao co thuong + goi Bo quang cao). Nguon:
# package/tmk_nexalink/lib/ads/app_ads.dart (chi Android), rewarded_ad_free.dart (24 gio),
# remove_ads_service.dart (com.tmkgroup.nexalink.remove_ads_3m), pubspec.yaml (mobile_scanner = camera quet QR).
layout: default
permalink: /nexalink/
title: "NexaLink — Privacy Policy"
description: "Privacy policy for NexaLink, the app that lets your phone control your computer over your local Wi-Fi network."
last_updated: 2026-12-25
app_name: NexaLink
app_subtitle: Control your PC from your phone over local Wi-Fi
app_id: "com.tmkgroup.nexalink · TMKTECHGROUP.NexaLink"
data_collected: "No account, no analytics. Mouse, keyboard and file data travel only between your phone and your PC on your local network, end-to-end encrypted. The Android app shows Google AdMob ads, which collect device data; the Remove ads subscription turns them off."
order: 46
---

## Summary

NexaLink runs on your computer and on your phone, and lets a phone on the **same Wi-Fi network** control that computer: move the mouse, click, scroll, type, and send files in both directions. The phone connects directly to the PC on your local network. Nothing is sent to TMK servers, there is no account and no analytics.

The **Android app** is free with ads from **Google AdMob** (see [Ads in the Android app](#ads-in-the-android-app)). The Windows, macOS and iOS versions show no ads.

Every session is paired with a QR code and a 6-digit PIN shown on the PC screen. After pairing, all traffic between the phone and the PC is **end-to-end encrypted** (X25519 key exchange, HKDF-SHA256, ChaCha20-Poly1305). A new key pair and PIN are created each time NexaLink starts.

---

## Data we collect

### Sent to TMK

None. NexaLink does not send any data to TMK Tech Group. In the Android app, Google AdMob and Google Play receive the data described below under [Ads in the Android app](#ads-in-the-android-app) and [Remove ads subscription](#remove-ads-subscription).

### Exchanged between your phone and your PC (local network only)

| What | Direction | Why |
|------|-----------|-----|
| PC name, local IP address, operating system | PC → phone | Show which computer you are connected to |
| Mouse movements, clicks, scrolls, swipes | Phone → PC | Control the pointer |
| Text and key presses you type on the phone | Phone → PC | Type on the PC |
| Files you choose to send | Phone ↔ PC | File transfer you start yourself |

This data stays inside your local network, is encrypted end to end, and is not stored by NexaLink except for files you choose to receive.

### On your phone, locally

| What | Where |
|------|-------|
| Settings (language, theme), whether ads are turned off | App's private settings storage |
| Files received from your PC | Your phone |

### On your PC, locally

| What | Where |
|------|-------|
| Settings (language, start with Windows, close behaviour) | App's private settings storage |
| The folder you chose for received files | App's private settings storage |
| Files received from your phone | The folder you chose |

---

## Permissions explained

| Capability | Why NexaLink needs it |
|------------|-----------------------|
| Local network (listen for connections on ports 2222 and 2224) | Let your phone on the same Wi-Fi connect to the PC |
| Run as a full-trust desktop app | Move the mouse and send key presses to Windows |
| Camera (phone) | Scan the pairing QR code shown on the PC. Pictures are not saved or sent. You can type the PIN and address instead |
| Internet and network state (phone) | Connect to the PC over Wi-Fi, and load ads in the Android app |
| Advertising ID (Android) | Used by Google AdMob; you can reset or delete it in Android settings |
| Billing (Android) | Buy and restore the Remove ads subscription through Google Play |

Windows Firewall may ask you to allow NexaLink on private networks the first time it starts; the app does not work across the Internet.

---

## Ads in the Android app

The Android app shows **Google AdMob** banners, and a **rewarded** ad you can choose to watch to turn ads off for
24 hours. When an ad loads, Google AdMob receives the standard ad-request data: device language, coarse location
derived from your IP address, device model, app version, ad interactions, diagnostic data and the advertising ID
where Android provides one.

- What you type, your mouse movements and your files are never part of an ad request.
- In the EEA, the UK and Switzerland the app shows **Google's consent form (UMP)** before any ad loads. The ad privacy
  options in **Settings** let you change your answer at any time.
- What Google's advertising SDK collects: <https://developers.google.com/admob/android/privacy/play-data-disclosure>
- How Google uses this data: <https://policies.google.com/technologies/partner-sites>

While the Remove ads subscription is active, no ad request is sent.

---

## Remove ads subscription

One optional auto-renewing subscription, **Remove ads** (`com.tmkgroup.nexalink.remove_ads_3m`), billed every
3 months, turns off all ads in the Android app. Google Play takes the payment; we never see your payment details.
Manage or cancel it in your Google Play subscription settings; cancelling takes effect at the end of the paid period.

---

## Third-party services

| Service | Where | Policy |
|---------|-------|--------|
| Google AdMob and Google's consent form (UMP) | Android app | <https://policies.google.com/privacy> |
| Google Play Billing | Android app | <https://policies.google.com/privacy> |

NexaLink does not use analytics, crash reporting or sign-in services.

---

## Data retention

| Data | Kept until |
|------|-----------|
| Settings | You uninstall NexaLink |
| Received files | You delete them from the folder you chose |

---

## Children's privacy

NexaLink is a tool for general audiences and is not directed to children under 13. We do not collect personal data from anyone.

---

## Your rights

Your NexaLink data stays on your own devices, so you can view, change or delete it directly: change settings in the app, delete received files from your folder, or uninstall NexaLink to remove its settings. In the Android app you can change your ad consent in Settings, and reset or delete the advertising ID in Android settings. Questions: email **tmktechgroup@gmail.com**.

---

## Changes to this policy

When this policy changes we update the "Last updated" date above and ship a new app version.
