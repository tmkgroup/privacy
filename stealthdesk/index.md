---
# StealthDesk = Chrome extension "StealthDesk – Work Mode" (E:\Onsite\extention\stealthdesk-extension)
# + Windows app "Stealth Desk" (E:\Onsite\flutter\tmk_stealthdesk_overlay, Microsoft Store TMKTECHGROUP.StealthDesk).
# Nguon (2026-12-23): manifest.json (permissions tabs, storage, scripting, activeTab; host_permissions trang ho tro;
# optional_host_permissions); background.js + options.js (chrome.storage.local: link tab cong viec, che do an/dong,
# ngon ngu, nen tang, stealthState tab da an); disguise.js (fetch chi trang chuong tiep theo cung trang truyen,
# credentials same-origin); src/main.rs (stealthdesk-overlay.ini, doc tieu de cua so trinh duyet tim dau U+2063,
# hook ban phim chi xet Ctrl+Alt+mui ten/0, khong goi mang). Khong quang cao, khong analytics, khong tai khoan.
layout: default
permalink: /stealthdesk/
title: "StealthDesk — Privacy Policy"
description: "Privacy policy for the StealthDesk – Work Mode Chrome extension and the Stealth Desk app for Windows."
last_updated: 2026-12-23
app_name: StealthDesk
app_subtitle: Switch your screen to work with one shortcut
app_id: kehijdjhijjmjekljjgocoalggaahaao · TMKTECHGROUP.StealthDesk
data_collected: "No account, no ads, no analytics. Settings stay in your browser and on your PC; nothing is sent to TMK or anyone else."
order: 225
---

## Summary

This policy covers two products that work together:

- **StealthDesk – Work Mode**, a Chrome extension: a shortcut hides or closes the current tab and opens the work tab you choose, another shortcut brings it back, and Alt+A shows the current page in a work-style layout.
- **Stealth Desk**, a Windows app: while a tab is disguised by the extension, it covers the browser's address bar.

Neither product sends any data to TMK Tech Group or to any other company. There is no account, no advertising and no analytics.

---

## Data we collect

### Sent to TMK

None.

### Stored in your browser by the extension (chrome.storage)

| What | Why |
|------|-----|
| The work tab link you enter, hide or close mode, interface language, which sites can be disguised, extra comic sites you add | Your settings |
| The tab you hid or closed (its link and window) | Bring it back when you press the restore shortcut |
| Which tab is currently disguised | Turn the disguise off again |

### Read on the page, on your device only

When you press Alt+A on a supported site, the extension reads that page to redraw it in a work-style layout. On comic sites it may load the next chapter from the same site. This content is shown in your browser and is not stored or sent anywhere.

### Stored on your PC by the Windows app

| What | Where |
|------|-------|
| Settings (show tray icon, position and height adjustment of the cover) | stealthdesk-overlay.ini in the app's settings folder |

The Windows app reads the title of the browser window in front to know whether the extension has disguised that tab, and listens for Ctrl+Alt+arrow keys to adjust the cover. It does not record titles or key presses and does not use the network.

---

## Permissions explained

| Permission | Why |
|------------|-----|
| tabs | Hide, close, reopen and switch tabs when you press the shortcuts |
| storage | Save your settings in the browser |
| scripting, activeTab | Show the work-style layout on the tab you are viewing when you press Alt+A |
| Access to supported sites | Redraw those pages when you press Alt+A; other comic sites are asked one by one when you add them |
| Windows: start with Windows (optional) | Start the app when you sign in; you can turn it off in Windows Settings > Startup apps |

---

## Third-party services

None.

---

## Data retention

| Data | Kept until |
|------|-----------|
| Extension settings | You remove the extension |
| Windows app settings | You uninstall the app |

---

## Children's privacy

StealthDesk does not collect personal data from anyone, including children under 13.

---

## Your rights

All data stays on your own devices: change it in the extension's Settings or the app's settings window, or remove the extension / uninstall the app to delete it. Questions: email **tmktechgroup@gmail.com**.

---

## Changes to this policy

When this policy changes we update the "Last updated" date above.
