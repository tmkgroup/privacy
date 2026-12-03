---
# 2026-12-03 (anh Truc "làm phần còn thiếu đi"): bê nguyên europe/index.md (cùng khung tmk_europe_calendar,
# vỏ tmk_country_calendar_shell) + mục Giờ cầu nguyện của asia-north-africa/index.md (cùng module nước
# tmk_world_calendar). Đối chiếu code E:\Onsite\flutter\tmk_southeast_asia_calendar:
#  - lib/main.dart: adBanner, rewardGate, gameHintReward, removeAdsProductId
#    'com.tmkgroup.seasiacalendar.removeads3m'; KHÔNG khai googleClientId* / outlookClientId → chỉ Apple Calendar.
#  - lib/ads/app_ads.dart: UMP consent + AdMob banner + rewarded.
#  - ios/Runner/Info.plist: location, calendar, motion, photo library, Face ID (khoá Thu chi) — KHÔNG có
#    NSUserTrackingUsageDescription → không hỏi ATT.
#  - prayer: Brunei, Indonesia, Malaysia (lib/countries/*/module.dart).
#  - Thêm so với europe: Places nearby (tmk_nearby_places_package: wikipedia / wikivoyage / wikidata),
#    Books (tmk_books_package: archive.org, wikisource, ws-export.wmcloud.org, gutendex), Face ID.
layout: default
permalink: /southeast-asia/
title: "Southeast Asia Calendar — Privacy Policy"
description: "Privacy policy for Southeast Asia Calendar."
last_updated: 2026-12-03
app_name: Southeast Asia Calendar
app_subtitle: Public holidays of Brunei, Indonesia, Malaysia, the Philippines, Singapore and Timor-Leste
app_id: com.tmkgroup.seasiacalendar
data_collected: "No account. Notes, diary and budget stay on your device. Weather, places, books and holiday updates are fetched online. Google AdMob ads collect device data."
order: 215
---

<article class="app-policy">
  <p class="app-back"><a href="{{ '/' | relative_url }}">← All policies</a></p>
  <header class="app-header">
    <h1>Southeast Asia Calendar — Privacy Policy</h1>
    <p class="app-meta">
      <span>Bundle ID: <code>com.tmkgroup.seasiacalendar</code></span>
      <span>Effective date: 2026-12-03</span>
    </p>
  </header>

<div markdown="1">

This Privacy Policy explains how the mobile app **Southeast Asia Calendar** ("the App"), published by **TMK Tech Group** ("we", "us"), handles information. The App is not directed to children under 13.

## 1. No account

- The App has no TMK account and no sign-in to our servers.
- We do not ask for your name, email address or phone number.

## 2. Information stored only on your device

The App saves on your device: your country, language and display settings, personal events, diary entries, notes, reminders, household budget entries, meal plans, timetables, your book shelf, and whether you have removed ads. This information is not sent to us. Uninstalling the App removes it.

You can export an encrypted backup file (`.tmkbak`, AES-256-GCM, protected by a passphrase you choose). The file goes only where you save or share it; we never receive it.

## 3. Holiday updates

To keep public-holiday dates current, the App downloads holiday correction files for the selected country from our server at world-calendar.tmkgroup.vn. The request contains only the country and year. Like any internet service, the server receives your IP address in order to deliver the file.

## 4. Weather and location

The weather tool gets forecasts and air quality from Open-Meteo (open-meteo.com). If you allow location access, the App sends your device coordinates to Open-Meteo to get the local forecast and to BigDataCloud (bigdatacloud.net) to show the name of your place. If you do not allow location access, the App uses the capital city of the selected country. Location is used only for the weather, prayer times and places nearby.

- Open-Meteo terms and privacy: <https://open-meteo.com/en/terms>
- BigDataCloud privacy policy: <https://www.bigdatacloud.com/privacy-policy>

## 5. Prayer times and Qibla

For Brunei Darussalam, Indonesia and Malaysia the App shows prayer times and a Qibla compass. Prayer times are calculated on your device from your coordinates; nothing is sent to us. The Qibla compass reads the device compass and motion sensors while the screen is open.

## 6. Places nearby and books

- **Places nearby:** when you open this tool, the App sends your coordinates to Wikipedia (and reads Wikivoyage and Wikidata pages) to list articles about places around you. Wikimedia privacy policy: <https://foundation.wikimedia.org/wiki/Policy:Privacy_policy>
- **Books:** when you search or download a book, the App requests it from public libraries (Internet Archive, Wikisource, Gutendex). The request contains only the book or search words.

## 7. Calendar connections (optional)

- **Apple Calendar:** if you connect it, the App reads and adds events in the Calendar on your device.

## 8. Household budget: exchange rates

The household budget tool can show exchange rates and market prices. Before it connects, the App asks you. The requests go to public rate services (such as open.er-api.com, Frankfurter, the European Central Bank, Binance, CoinGecko and Yahoo Finance) and contain only the currencies or symbols requested, not your budget entries.

## 9. Advertising (Google AdMob)

The free version shows ads using the Google Mobile Ads SDK (Google AdMob). According to Google, the SDK may collect:

- coarse location, including location derived from the IP address
- advertising data (for example, ads you have seen) and product interactions (such as app launches and taps)
- crash logs and performance data

This data is used by Google for advertising, analytics and to improve the SDK. Where required by law (for example in the EEA, the UK and Switzerland), the App asks for your consent before ads are personalised; you can change your answer later from the ad privacy settings inside the App.

On iPhone and iPad the App does **not** ask for permission to track you and does not share Apple's advertising identifier (IDFA): ads shown on iOS are not personalised using it. You can reset or limit your advertising identifier in your device settings.

Some tools offer an optional rewarded ad (for example, to unlock a Tarot reading or get more game hints). Watching it is your choice.

- Google's privacy policy: <https://policies.google.com/privacy>
- How Google uses data from partner apps: <https://policies.google.com/technologies/partner-sites>

## 10. Remove ads subscription

"Remove ads" is an optional subscription (3 months, renews automatically until you cancel). Payment is handled entirely by the Apple App Store or Google Play; we do not receive your payment details. While it is active, the App does not start the advertising SDK.

## 11. Notifications

Reminders you set are scheduled on your device and are not sent to us. You can turn them off in your device settings.

## 12. Permissions

| Permission | Why |
|---|---|
| Location (when in use) | Local weather forecast, prayer times and places nearby. Optional. |
| Calendar | Read and add events after you connect Apple Calendar. Optional. |
| Motion | Qibla compass. |
| Photo library | Choosing a file in the household budget backup screen. |
| Face ID (iOS) | Unlocking the household budget, only if you turn it on. Optional. |
| Notifications | Reminders you set. |

## 13. Children

The App is not directed to children under 13, and we do not knowingly collect personal information from children under 13.

## 14. Changes to this policy

If we change this policy, we will update the effective date above and publish the new version at the same address.

## 15. Contact

TMK Tech Group — [tmktechgroup@gmail.com](mailto:tmktechgroup@gmail.com)

</div>
</article>
