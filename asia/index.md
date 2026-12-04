---
# 2026-12-04 ("làm đi"): app MỚI tmk_asia_calendar thay tmk_world_calendar (bị Apple từ chối).
# Bê nguyên asia-north-africa/index.md (cùng code, chép từ tmk_world_calendar), đổi tên + bundle ID.
# Đối chiếu code tmk_asia_calendar:
#  - lib/main.dart: adBanner, rewardGate, gameHintReward, removeAdsProductId
#    'com.tmkgroup.asiacalendar.remove_ads_3m'; KHÔNG khai googleClientId* → chỉ Apple Calendar.
#  - ios/Runner/Info.plist: location, calendar, motion, photo library — KHÔNG có
#    NSUserTrackingUsageDescription → không hỏi ATT (đoạn IDFA lấy từ southeast-asia/index.md).
#  - prayer: Brunei, Indonesia, Malaysia (lib/countries/*/module.dart `PrayerSetup? get prayer`).
#  - holidayBaseUrl 'https://world-calendar.tmkgroup.vn' (tmk_country_calendar_shell shell_config.dart).
layout: default
permalink: /asia/
title: "Asia Calendar — Privacy Policy"
description: "Privacy policy for Asia Calendar."
last_updated: 2026-12-04
app_name: Asia Calendar
app_subtitle: Public holidays of West, Central and South Asia, Southeast Asia and North Africa
app_id: com.tmkgroup.asiacalendar
data_collected: "No account. Notes, diary and budget stay on your device. Weather and holiday updates are fetched online. Google AdMob ads collect device data."
order: 220
---

<article class="app-policy">
  <p class="app-back"><a href="{{ '/' | relative_url }}">← All policies</a></p>
  <header class="app-header">
    <h1>Asia Calendar — Privacy Policy</h1>
    <p class="app-meta">
      <span>Bundle ID: <code>com.tmkgroup.asiacalendar</code></span>
      <span>Effective date: 2026-12-04</span>
    </p>
  </header>

<div markdown="1">

This Privacy Policy explains how the mobile app **Asia Calendar** ("the App"), published by **TMK Tech Group** ("we", "us"), handles information. The App is not directed to children under 13.

## 1. No account

- The App has no TMK account and no sign-in to our servers.
- We do not ask for your name, email address or phone number.

## 2. Information stored only on your device

The App saves on your device: your country, language and display settings, personal events, diary entries, notes, reminders, household budget entries, and whether you have removed ads. This information is not sent to us. Uninstalling the App removes it.

You can export an encrypted backup file (`.tmkbak`, AES-256-GCM, protected by a passphrase you choose). The file goes only where you save or share it; we never receive it.

## 3. Holiday updates

To keep public-holiday dates current, the App downloads holiday correction files for the selected country from our server at world-calendar.tmkgroup.vn. The request contains only the country and year. Like any internet service, the server receives your IP address in order to deliver the file.

## 4. Weather and location

The weather tool gets forecasts and air quality from Open-Meteo (open-meteo.com). If you allow location access, the App sends your device coordinates to Open-Meteo to get the local forecast and to BigDataCloud (bigdatacloud.net) to show the name of your place. If you do not allow location access, the App uses the capital city of the selected country. Location is used only for the weather and for prayer times.

- Open-Meteo terms and privacy: <https://open-meteo.com/en/terms>
- BigDataCloud privacy policy: <https://www.bigdatacloud.com/privacy-policy>

## 5. Prayer times and Qibla

For Brunei Darussalam, Indonesia and Malaysia the App shows prayer times and a Qibla compass. Prayer times are calculated on your device from your coordinates; nothing is sent to us. The Qibla compass reads the device compass and motion sensors while the screen is open.

## 6. Calendar connections (optional)

- **Apple Calendar:** if you connect it, the App reads and adds events in the Calendar on your device.

## 7. Household budget: exchange rates

The household budget tool can show exchange rates and market prices. Before it connects, the App asks you. The requests go to public rate services (such as open.er-api.com, Frankfurter, the European Central Bank, Binance, CoinGecko and Yahoo Finance) and contain only the currencies or symbols requested, not your budget entries.

## 8. Advertising (Google AdMob)

The free version shows ads using the Google Mobile Ads SDK (Google AdMob). According to Google, the SDK may collect:

- coarse location, including location derived from the IP address
- advertising data (for example, ads you have seen) and product interactions (such as app launches and taps)
- crash logs and performance data

This data is used by Google for advertising, analytics and to improve the SDK. Where required by law (for example in the EEA, the UK and Switzerland), the App asks for your consent before ads are personalised; you can change your answer later from the ad privacy settings inside the App.

On iPhone and iPad the App does **not** ask for permission to track you and does not share Apple's advertising identifier (IDFA): ads shown on iOS are not personalised using it. You can reset or limit your advertising identifier in your device settings.

Some tools offer an optional rewarded ad (for example, to unlock a Tarot reading or get more game hints). Watching it is your choice.

- Google's privacy policy: <https://policies.google.com/privacy>
- How Google uses data from partner apps: <https://policies.google.com/technologies/partner-sites>

## 9. Remove ads subscription

"Remove ads" is an optional subscription (3 months, renews automatically until you cancel). Payment is handled entirely by the Apple App Store or Google Play; we do not receive your payment details. While it is active, the App does not start the advertising SDK.

## 10. Notifications

Reminders you set are scheduled on your device and are not sent to us. You can turn them off in your device settings.

## 11. Permissions

| Permission | Why |
|---|---|
| Location (when in use) | Local weather forecast and prayer times. Optional. |
| Calendar | Read and add events after you connect Apple Calendar. Optional. |
| Motion | Qibla compass. |
| Photo library | Choosing a file in the household budget backup screen. |
| Notifications | Reminders you set. |

## 12. Children

The App is not directed to children under 13, and we do not knowingly collect personal information from children under 13.

## 13. Changes to this policy

If we change this policy, we will update the effective date above and publish the new version at the same address.

## 14. Contact

TMK Tech Group — [contact@tmktechgroup.com](mailto:contact@tmktechgroup.com)

</div>
</article>
