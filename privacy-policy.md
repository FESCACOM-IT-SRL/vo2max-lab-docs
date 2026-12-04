---
layout: page
title: Privacy Policy
permalink: /privacy-policy/
---

**App:** VO2max Lab (`com.fescacomit.vo2maxlab`)
**Publisher / Data Controller:** FESCACOM IT SRL, a private limited liability company under Belgian law
**Registered office:** Rue du Président 71, 1000 Brussels, Belgium
**Crossroads Bank for Enterprises (BCE):** 0699.769.480
**VAT number:** BE 0699.769.480
**Legal representative:** Federico Scanu
**Contact:** [scanufe@fescacomit.com](mailto:scanufe@fescacomit.com)
**Last updated:** 2026-12-04
**Effective date:** 2026-05-08

# Privacy Policy

## TL;DR

VO2max Lab is a local-first Android app. We do not run any backend server. We never receive your personal data and we never sell it. Everything you record (heart rate samples, GPS tracks, treadmill speed, workout history, profile information) stays on your device. Android backup and device-to-device transfer are turned off for the app, so no copy goes to Google Drive or to a new phone. The only data that leaves your phone is the requests to OpenFreeMap for the map tiles you see during outdoor workouts: they carry your IP address and the area shown on the map, which is why the Play Store's Data safety section lists location as collected and shared (section 4). Uninstalling the app deletes all data we ever held about you, because we never held any in the first place.

If you only read one section, this is it.

---

## 1. Who we are

VO2max Lab is published by **FESCACOM IT SRL**, a private limited liability company (Société à Responsabilité Limitée / Besloten Vennootschap) incorporated under Belgian law, with registered office at Rue du Président 71, 1000 Brussels, Belgium. The company is registered at the Belgian Crossroads Bank for Enterprises (BCE) under number 0699.769.480 (VAT BE 0699.769.480). Federico Scanu is the legal representative. There is no parent company, no third-party publisher, and no external team handling user data. Questions, complaints, data requests: **scanufe@fescacomit.com**.

For the purposes of the GDPR (Regulation (EU) 2016/679), FESCACOM IT SRL is the **Data Controller** for any personal data processed by this app. The competent supervisory authority is the **Belgian Data Protection Authority (Autorité de protection des données / Gegevensbeschermingsautoriteit)**, https://www.autoriteprotectiondonnees.be.

The Google Play package name is `com.fescacomit.vo2maxlab`. If you see another app claiming to be VO2max Lab under a different package name, it is not ours.

---

## 2. Scope of this policy

This policy applies to:

- The Android app **VO2max Lab** distributed via Google Play and any direct APK channel we control;
- The static GitHub Pages website at `https://fescacom-it-srl.github.io/vo2max-lab-docs/` that hosts this policy.

It does **not** cover:

- Other apps you use alongside VO2max Lab (Health Connect, your Bluetooth tapis-roulant manufacturer's app, mapping apps);
- Services we link out to (the GitHub repository page, your device's system settings, the Google Play Store listing).

Read each of those services' own policies for how they handle your data.

---

## 3. Data we process

VO2max Lab handles the following categories of data **on your device only**.

We treat as health data your heart rate, your V̇O2max (measured or estimated), your workouts and the health answers in your profile: waist circumference, resting heart rate and the three physical-activity answers. All of them are handled the same way: they stay on your device.

### 3.1 Profile data

You enter a profile name, your age and your biological sex. Optionally you also enter your waist circumference, your resting heart rate and three answers about your physical activity: how often you exercise, how hard, and how long each session lasts. Maximum heart rate is never entered: the app computes it from your age (Tanaka formula). The app supports multiple profiles per device for households or coaches.

Weight and height are no longer asked. If an earlier version of the app saved them, updating to this version erases them from every profile.

- **Storage:** Local Room database (SQLite) inside the app's private storage directory. Other apps cannot read it without root access.
- **Use:** Computing V̇O2max (Cooper formula from the test distance; before your first test, the Nes 2011 non-exercise estimate from age, waist circumference, resting heart rate and the activity answers), Tanaka maximum heart rate for the training zones, fitness age (comparison of your V̇O2max with the HUNT3 reference values for your sex).
- **Health data:** waist circumference, resting heart rate and the activity answers are health data, like heart rate and V̇O2max (sections 3.2 and 3.3). They are never written to Health Connect.
- **Transmission off-device:** None.
- **Retention:** Until you delete the profile in-app or uninstall the app.

### 3.2 Heart rate

Live heart rate during a workout comes from one of two sources:

- **Health Connect** (permission `android.permission.health.READ_HEART_RATE`), for example from a watch. It is used only for the profile marked "This profile is me: use Health Connect" (section 3.3), because Health Connect holds the data of the phone's owner.
- **A Bluetooth heart-rate monitor**, such as a chest strap, that you pair in the app. It works for every profile. See section 3.6 for what the app keeps about the monitor.

The app does not read the phone's body sensors and does not declare the `BODY_SENSORS` permission.

- **Storage:** Local Room database, attached to each Cooper or 4x4 workout you complete.
- **Use:** Real-time HR display during workouts, average and peak HR computation in the post-workout summary, training-zone analysis.
- **Transmission off-device:** None.
- **Health Connect:** We only **read** heart rate. Health Connect remains the source of truth and you can revoke our access at any time from the Health Connect settings.

### 3.3 V̇O2max readings (read + write)

We declare two Health Connect permissions for V̇O2max: `READ_VO2_MAX` to display historical results and `WRITE_VO2_MAX` to write the result of a Cooper test you run on foot into Health Connect, **on your device**, so other health apps you use can see it; only a result between 10 and 100 ml/kg/min is written. A Cooper test recorded with another activity (cycling, swimming, rowing) is experimental: it stays in the app's history, without updating your profile baseline or your fitness age and without being written to Health Connect. A running Cooper test whose V̇O2max falls outside 10 to 100 ml/kg/min, for example because the GPS measured a wrong distance, is handled the same way: it stays in the history with a note, without a fitness age, without updating your baseline and without being written to Health Connect. Estimates are never written to Health Connect: neither the V̇O2max estimated from your profile before any test, nor the one computed from a past run.

- **One person per phone:** Health Connect holds the data of one person, the owner of the phone. On the Profile screen, the switch "This profile is me: use Health Connect" says which profile that is. It is on by default only for the first profile created on the device, and at most one profile can have it on. For every profile with the switch off, its Cooper results are not written to Health Connect, run import (section 3.4) is not available, and V̇O2max readings from Health Connect are not used for it; during its workouts, live heart rate from Health Connect is not used either, while a Bluetooth heart-rate monitor still works (section 3.2).
- **Storage:** Health Connect (managed by Google's Health Connect app, on-device) plus our own Room database for the workout summary.
- **Transmission off-device:** None. Health Connect is an on-device data exchange platform; the data does not leave your phone unless **you** authorise a third-party app inside Health Connect to sync it.

### 3.4 Exercise sessions and distance (Health Connect read)

Permissions `READ_EXERCISE` and `READ_DISTANCE` let the app surface external workouts (e.g. an outdoor run logged by another fitness app) when you choose to associate them with a fitness-age recalculation. We never write exercise sessions ourselves.

- **Use:** The import screen lists your runs of the last 30 days from Health Connect. When you pick one, the app converts it into a V̇O2max and saves it as the profile's baseline, in the app only: it is not written to Health Connect. Import is available only for the profile marked "This profile is me: use Health Connect" (section 3.3).
- **Transmission off-device:** None.

### 3.5 GPS location

GPS is used **only** during two specific activities:

- **Cooper test, outdoor mode** (`Fase D WS4`): the FusedLocationProvider samples your position every ~3 seconds for 12 minutes to compute the distance covered.
- **Norwegian 4x4 test, outdoor mode** (`Fase H WS-H3`): the same provider samples during the four high-intensity intervals and three active recoveries (~43 minutes total).

Permissions involved: `ACCESS_FINE_LOCATION`, `ACCESS_COARSE_LOCATION`, `FOREGROUND_SERVICE`, `FOREGROUND_SERVICE_LOCATION`.

- **Background access:** **None.** Location sampling stops the moment the workout ends, you press Stop, or the foreground service is killed.
- **Geofencing:** **None.**
- **Activity recognition:** **None.** The app holds `ACTIVITY_RECOGNITION` only because Android requires it to keep the workout timer running with the screen off (section 6); it reads no activity data.
- **Storage:** The path is stored as a list of timestamped `(latitude, longitude, accuracy)` points in the local Room database, attached to that single workout record.
- **Transmission off-device:** the recorded path never leaves the device. We do not reverse-geocode locations and we do not look up nearby places; the only exception is the map tiles below.
- **Map tiles:** Rendering your path on a map requires fetching map tiles from OpenFreeMap (see Section 4). The tile request URL contains tile coordinates, not your exact GPS coordinates, but it does reveal the rough area you are looking at to OpenFreeMap's CDN.

### 3.6 Bluetooth (BT FTMS treadmill, heart-rate monitor)

Permissions `BLUETOOTH_SCAN` (declared with `neverForLocation` flag), `BLUETOOTH_CONNECT`, and on Android 11 and earlier the legacy `BLUETOOTH` and `BLUETOOTH_ADMIN`.

- **Use:** Discover and connect to a tapis-roulant supporting the Fitness Machine Service (FTMS, standard service UUID `0x1826`). During a workout we read the treadmill's reported total distance and instantaneous speed and, only for the 4x4 test (`Fase M WS-M1`), we send target-speed write commands so the treadmill can auto-adjust between intervals and recoveries.
- **Heart-rate monitor:** the same permissions discover and connect a Bluetooth heart-rate monitor (standard Heart Rate service, UUID `0x180D`). The app only receives its heart-rate measurements. To reconnect quickly, it remembers the last monitor you paired (Bluetooth address, name and time of last use) on the device; this never leaves the phone.
- **Storage:** The treadmill's readings are kept in the local Room database only as part of the workout, such as the Cooper test distance; the app does not keep a log of the treadmill's speed. To reconnect quickly, the app remembers the last treadmill you paired (Bluetooth address, name and time of last use) on the device, as it does for the heart-rate monitor. Neither device's address or name leaves the phone, and the app does not write them to its logs.
- **Transmission off-device:** None.
- **`neverForLocation` flag:** Declared so Android does not infer location from BLE scans. We genuinely do not use BLE for location.

### 3.7 Foreground service notifications

Permission `POST_NOTIFICATIONS` is required from Android 13 (API 33) onward to display the persistent notification that keeps the workout's foreground service alive while your screen is off.

- **Use:** Show the running workout countdown so the OS does not kill the timing service mid-test.
- **Personal data in notifications:** Workout type and remaining time only.

### 3.8 Vibration

Permission `VIBRATE` provides haptic feedback at workout phase transitions (interval start, recovery start, test end). No data implication.

### 3.9 Network state

Permission `ACCESS_NETWORK_STATE` is read by the MapLibre map rendering library to detect Wi-Fi vs mobile data switches and adjust tile caching behaviour. It does not transmit anything.

---

## 4. Network traffic generated by the app

VO2max Lab makes outbound HTTPS requests **only** to:

- **`tiles.openfreemap.org`**: vector map tiles, the style descriptor (`style.json`) and the label glyphs and icons the style points to, used by the MapLibre map view during Cooper outdoor mode and 4x4 outdoor mode. Requests go out only while a map is on screen during a tracked workout.

That is the entire list. There is no analytics endpoint, no crash-reporting endpoint, no advertising endpoint, no remote configuration endpoint, no authentication endpoint.

OpenFreeMap is operated by a third party. The information they receive in a tile request consists of: your IP address, the tile coordinates (z, x, y) and your User-Agent. The tile coordinates reveal the area shown on the map; during an outdoor workout the map follows you, so they reveal roughly where you are: the most detailed tiles cover about 1.5 km per side at European latitudes. We do not control OpenFreeMap. Their privacy posture is documented at [`https://openfreemap.org`](https://openfreemap.org).

If you never use the outdoor map (i.e. you only run the Cooper or 4x4 test in indoor mode or with a treadmill), the app makes **zero** network requests after install.

---

## 5. Third-party services

We do **not** integrate any of the following:

- Google Analytics, Firebase Analytics, or any other analytics SDK;
- Firebase Crashlytics, Sentry, Bugsnag, or any other crash-reporting SDK;
- AdMob or any other ad network;
- Facebook SDK, TikTok SDK, or any other social-platform SDK;
- Push notification services (FCM, OneSignal);
- A/B testing or remote-configuration services;
- Single-sign-on or identity providers.

The only third-party SDKs in the app are libraries that operate fully on-device (Room, Hilt, MapLibre, Nordic BLE, Health Connect Jetpack, Google Play Services Location). Of these, only Google Play Services Location and MapLibre have any network capability, and we configure them as described above (location: device-local; MapLibre: OpenFreeMap tiles only).

The app also ships two typefaces, Inter and Space Grotesk, under the SIL Open Font License 1.1, together with their licences. They are part of the app package, so the app never downloads fonts from Google; the map labels use the glyphs OpenFreeMap serves with the tiles (section 4).

---

## 6. Permissions summary

Every permission declared in the Android manifest, in plain language:

| Permission | Why we ask for it | Optional? |
|---|---|---|
| `health.READ_HEART_RATE` | Read heart rate during workouts, only for the profile marked as you | Yes (granted via Health Connect) |
| `health.READ_VO2_MAX` | Show your historical V̇O2max from Health Connect, only for the profile marked as you | Yes |
| `health.WRITE_VO2_MAX` | Save the result of a running Cooper test to Health Connect, on-device, only if it is between 10 and 100 ml/kg/min and only for the profile marked as you; estimates are never written | Yes |
| `health.READ_EXERCISE` | List your recent runs for import, only for the profile marked as you | Yes |
| `health.READ_DISTANCE` | Read the distance of those runs to convert them into V̇O2max | Yes |
| `ACCESS_FINE_LOCATION` | GPS distance during outdoor Cooper / outdoor 4x4 | Yes (only needed if you use outdoor mode) |
| `ACCESS_COARSE_LOCATION` | GPS coarse fallback during outdoor mode | Yes |
| `BLUETOOTH_SCAN` (`neverForLocation`) | Discover FTMS treadmills and Bluetooth heart-rate monitors | Yes (only for treadmill mode or a heart-rate monitor) |
| `BLUETOOTH_CONNECT` | Connect to the FTMS treadmill or the heart-rate monitor | Yes |
| `BLUETOOTH` / `BLUETOOTH_ADMIN` (`maxSdkVersion=30`) | Same as above on Android 11 and earlier | Yes |
| `INTERNET` | Fetch OpenFreeMap tiles when the outdoor map is on screen | Yes (no map = no traffic) |
| `ACCESS_NETWORK_STATE` | MapLibre tile-cache behaviour | Yes |
| `ACCESS_WIFI_STATE` | Declared by the MapLibre map library, not by the app: the app never reads Wi-Fi information. Granted at install, no dialog | No (Android grants it with the app) |
| `FOREGROUND_SERVICE`, `FOREGROUND_SERVICE_HEALTH`, `FOREGROUND_SERVICE_LOCATION`, `FOREGROUND_SERVICE_CONNECTED_DEVICE` | Keep workout timer alive while screen is off | No (Android requirement) |
| `ACTIVITY_RECOGNITION` (Physical activity) | Asked before a 4x4 or a manual Cooper test, on Android 14 and later: Android requires it to keep the workout timer running as a health service while the screen is off. The app reads no activity data with it | Yes (without it those workouts do not start; GPS and treadmill Cooper tests do not need it) |
| `POST_NOTIFICATIONS` | Show the foreground-service notification (Android 13+) | Yes (system grant) |
| `VIBRATE` | Haptic feedback on phase transitions | No (granted at install, no data implication) |

The androidx.core library also adds `com.fescacomit.vo2maxlab.DYNAMIC_RECEIVER_NOT_EXPORTED_PERMISSION`, the app's own internal permission (protection level `signature`): only apps signed with the same key can hold it, it gives access to no data, and Android grants it without asking. The app's build reads this table and checks the final manifest, libraries included, against it: if a permission is added or missing, the build stops. So `BODY_SENSORS` and `HIGH_SAMPLING_RATE_SENSORS` cannot reach the published app unnoticed.

You can revoke any runtime permission at any time from Android Settings → Apps → VO2max Lab → Permissions, or, for Health Connect, inside the Health Connect app. The relevant feature will degrade gracefully (e.g. revoking GPS disables outdoor mode but the app continues to work).

---

## 7. Children's privacy

VO2max Lab is **not directed to children under 13**. We do not knowingly collect data from children under 13 because we do not collect data from anyone, but the app's content (cardiovascular fitness testing, predicted V̇O2max, training zones) is aimed at adults exercising under their own responsibility. If you are under 13, please ask a parent or guardian before using the app and consult a physician before any maximal-effort test.

---

## 8. Data retention and deletion

Because all data is local:

- **Per-record deletion:** delete a workout from the in-app history screen.
- **Per-profile deletion:** delete a profile from the in-app profile screen; this cascades to that profile's workouts.
- **Full app deletion:** uninstall the app from Android Settings → Apps → VO2max Lab → Uninstall. This wipes the Room database and all DataStore preferences. Android backup and device-to-device transfer are disabled for the app, so no copy is left in a Google Drive backup or on another phone.
- **Health Connect data:** any data we wrote to Health Connect (the V̇O2max of the running Cooper tests of the profile marked as you) stays in Health Connect after uninstall, because Health Connect is a separate app. Manage it from the Health Connect app directly.

We have no servers, no backups, no logs, no support tickets containing your data. There is nothing to forward an erasure request to.

---

## 9. Your rights (GDPR / Codice Privacy)

Even though we do not process your personal data on any server, you retain the rights granted by the EU General Data Protection Regulation (GDPR) and the Italian Codice in materia di protezione dei dati personali (D.Lgs. 196/2003 as amended):

- **Right of access:** exercised via the in-app history and export features (planned for a future release; until then, contact us).
- **Right of rectification:** edit your profile in-app.
- **Right of erasure:** delete the profile or uninstall the app.
- **Right to data portability:** export feature planned; in the meantime, ask us by email.
- **Right to object / restrict processing:** there is no processing to object to off-device; on-device processing is wholly under your control.
- **Right to lodge a complaint:** with the Garante per la protezione dei dati personali (`https://www.garanteprivacy.it`) or your local Data Protection Authority.

To exercise any of these rights, write to **scanufe@fescacomit.com**. We respond within 30 days as required by Article 12 GDPR.

---

## 10. Security

The data lives in your phone's app-private storage, which Android isolates from other apps. We rely on the device's full-disk encryption (default on Android 10+) for at-rest protection. We do not implement an in-app passcode or biometric lock; if you share a device, consider Android's per-app lock features in your launcher or in Android 14+ App Lock.

If you discover a security issue affecting the app, email **scanufe@fescacomit.com** with `[security]` in the subject line. We aim for a first response within 5 working days.

---

## 11. Changes to this policy

We may update this Privacy Policy when the app gains a feature that materially changes data handling (for example, an opt-in cloud sync that does not exist today). When we do:

- The `Last updated` date at the top changes.
- For non-trivial changes, we display an in-app notice on the next launch and ask you to acknowledge it before continuing.
- Older versions of this policy remain available in the GitHub repository's commit history at `https://github.com/FESCACOM-IT-SRL/vo2max-lab-docs`.

If a future change degrades your privacy compared with the version you originally accepted, we will require explicit re-consent.

---

## 12. Disclaimer (medical)

VO2max Lab is a fitness self-assessment tool. It is not a medical device and does not diagnose, treat, cure, or prevent any disease. Maximal-effort tests like Cooper and the Norwegian 4x4 carry cardiovascular risk; consult a physician before performing them, especially if you are over 35, sedentary, or have a known cardiac, pulmonary, or metabolic condition.

This disclaimer does not affect your rights under this Privacy Policy; it is included for completeness.

---

## 13. Contact

**Email:** [scanufe@fescacomit.com](mailto:scanufe@fescacomit.com)
**Postal address:** FESCACOM IT SRL, Rue du Président 71, 1000 Brussels, Belgium

For privacy-specific requests, please include `[privacy]` in the subject line so we route it correctly.
