# Aberdeen 2027 Prayer Times — Calculation & Data Handoff

This note documents where the prayer-time data came from, how the **2027 Aberdeen prayer times** were calculated and calibrated against the local mosques, and where all generated files live.

## 1. Local Mosque Sources Investigated (as of 2026-12-25)

1. **Aberdeen Mosque & Islamic Centre (AMIC)** — `https://aberdeenmosque.org/prayer-times-central`
   - **Data source:** Client-side fetch from Google Sheets API v4 (`amic_web_prayer_timetable`, spreadsheet ID `1Lwb_Wun3wv--YXBsDlGKGdajboe7_uL--y10CMAmIW8`, tab `Sheet1`).
   - **Published method** (`https://aberdeenmosque.org/prayer-change`): follows **Wifaqululama**:
     - **Fajr:** `18°` when persistent twilight exists; *aqrabul ayyām* (nearest day of the same city with definite dawn) during summer (May–August).
     - **Isha:** `15°` when twilight exists; **1/7th of the night** (or ~50 min after Maghrib) when there is no twilight.
     - **Asr:** displays `asr_mitl_1` (**Shāfi‘ī / Mālikī / Ḥanbalī — Standard**).
   - **2027 status:** `Sheet1` only contained **2026** data (367 rows, including 1 leftover 2024 `31 Dec` row). `Sheet2` was 2022.

2. **Masjid Al-Hikmah & Community Centre** — `https://masjidalhikmah.org.uk/prayer-times/`
   - **Data source:** WordPress + custom backend at `prayers.masjidalhikmah.org.uk` (manual uploads via `PrayerTimesUploadModel.js`; printable PDFs generated with TCPDF at `/Index/printprayertimes/YYYY/MM/print`).
   - **MasjidBox:** `https://masjidbox.com/prayer-times/masjidalhikmah` mirrors the same uploaded mosque timetable (only ran through `2026-12-31`).
   - **Comparison:** Start times in December 2026 matched AMIC's Google Sheet **to the minute**; only Jamā‘ah times differ.
   - **2027 status:** `.../printprayertimes/2027/1/print` returned an empty table header only.

3. **IslamicFinder** — `https://www.islamicfinder.org/world/united-kingdom/2657832/aberdeen-prayer-times/`
   - Not linked to either mosque website (zero references on either site).
   - Displays `"Aberdeen Mosque"` as a locked preset label, which calculates times algorithmically for 2027+.
   - On `2026-12-25`, 5 of 6 prayers matched AMIC/MAH, **but Asr was 24 min later** (`13:42` vs `13:18`) because IslamicFinder defaulted to **Ḥanafī (*Mithl 2*)** instead of **Shāfi‘ī (*Mithl 1*)**.

4. **User's reference Excel file (read-only — DO NOT EDIT)**
   - `G:\Other computers\OGS_Active_Laptop\RH_OneDrive26\untitled folder\2026 صلاةR2.xlsx`
   - Sheet `Main` (365 rows, `A3:I367`): copied verbatim from AMIC `Sheet1`.
   - Columns: `Date | اليوم | ملاحظات | الفجر | الشروق | الظهر | العصر | المغرب | العشاء`.
   - Formats: `DD MMM` for dates, `H:MM` (12-hour, no AM/PM) for times.
   - Notes column (`C`) only had 3 entries: `RAMADAN*` (`19 Feb`), `EID ELFITR` (`22 Mar`), `EID ALADHA` (`27 May`).

---

## 2. How the 2027 Prayer Times Were Calculated

Generated from the **AlAdhan API** (`https://api.aladhan.com/v1/calendar/2027`) for **Aberdeen, Scotland**:

- **Coordinates:** `latitude=57.1497`, `longitude=-2.0943`
- **Timezone:** `timezonestring=Europe/London` (automatic GMT/BST transitions: `2027-03-28` → BST, `2027-10-31` → GMT)
- **Method:** `method=99&methodSettings=18,0,15` (custom: **Fajr = 18°**, **Maghrib = 0 min offset**, **Isha = 15°**)
  > **Important gotcha:** Do NOT pass `null` for the middle value (`18,null,15`), as AlAdhan returned a bogus Maghrib time (`18:04` on 1 Jan 2027). Always pass `0` (`18,0,15`).
- **Asr juristic school:** `school=0` (**Shāfi‘ī / Standard — *Mithl 1***)

### Two-pass API merge (calibrated against AMIC 2026)

A single `latitudeAdjustmentMethod` does **not** match AMIC across the year:
- With `latitudeAdjustmentMethod=2` (One Seventh of the Night), AlAdhan matched **AMIC Isha to the exact minute**, but **overrode Fajr too early** in spring/autumn (e.g. `2026-03-29`: `05:11` vs AMIC `04:28`).
- With **no** `latitudeAdjustmentMethod` (default), AlAdhan matched **AMIC Fajr (18°) to 0–1 min** in spring/autumn (`2026-03-29`: `04:27` vs `04:28`; `2026-04-15`: `03:18` vs `03:18`).

So we fetched **both** 2027 annual calendars and combined them per day:
1. **Fajr:** true `18°` response (no spring/autumn override).
2. **Sunrise, Dhuhr, Asr, Sunset:** astronomical values from `method=99&methodSettings=18,0,15&school=0`.
3. **Maghrib (+5 min):** `Sunset + 5 minutes` (stored alongside raw `Sunset` in CSV; toggleable in HTML — matches AMIC's `maghrib_start` and both mosques' Maghrib Jamā‘ah offset).
4. **Dhuhr (+4 min):** `Solar Noon + 4 minutes` (toggleable in HTML — matches AMIC's `dhuhr_start` safety margin).
5. **Isha:** earlier of true `15°` and `One Seventh of the Night` (`latitudeAdjustmentMethod=2`), compared in minutes after Maghrib (handles midnight wrap).

### Verified accuracy vs. AMIC 2026

| Date | Fajr (AMIC / Ours) | Sunrise | Dhuhr (AMIC / Ours+4m) | Asr (AMIC / Ours) | Maghrib (AMIC / Sunset+5m) | Isha (AMIC / Ours) |
| --- | :---: | :---: | :---: | :---: | :---: | :---: |
| 1 Jan | 06:21 / 06:21 | 08:48 | 12:16 / 12:16 | 13:25 / 13:23 | 15:42 / 15:42 | 17:40 / 17:40 |
| 29 Mar | 04:28 / 04:27 | 06:46 | — | — | — | 21:16 / 21:16 |
| 15 Apr | 03:18 / 03:18 | 06:00 | — | — | — | 21:41 / 21:41 |
| 21 Jun | *see caveat* | 04:12 | — | — | — | 23:00 / 23:00 |
| 25 Dec | 06:20 / 06:19 | 08:48 | 12:12 / 12:12 | 13:18 / 13:18 | 15:34 / 15:34 | 17:34 / 17:34 |

### Known caveat (May–August)
- **29 Apr – 31 Aug** are flagged in the CSV `Notes` column. In peak summer, persistent twilight occurs at 57.15° N: AMIC uses *aqrabul ayyām* (~`01:06–01:13` BST in 2026) for Fajr, whereas AlAdhan's fallback returned `~02:23–02:57` BST. Replace or verify summer Fajr/Isha (and all **Jamā‘ah** times) once AMIC / Masjid Al-Hikmah publish their official 2027 schedules.

---

## 3. Default 2027 Islamic Occasion Dates (Astronomical — `*` Moonsighting)

All key dates in the HTML tool are **editable** via moon-sighting date pickers (persisted in `localStorage` under `aberdeen_2027_dates`):

- **1 Ramadan 1448:** `2027-02-08` (Mon)
- **Last 10 Nights (21–29):** `2027-02-28` – `2027-03-08` (odd nights accented)
- **Eid al-Fitr (1 Shawwal 1448):** `2027-03-09` (Tue)
- **1 Dhul Hijjah 1448:** `2027-05-07` (Fri)
- **Day of Arafah (9 Dhul Hijjah 1448):** `2027-05-15` (Sat) — auto-computed as 1 day before Eid al-Adha
- **Eid al-Adha (10 Dhul Hijjah 1448):** `2027-05-16` (Sun)
- **Days of Tashriq:** `2027-05-17` – `2027-05-19`
- **Islamic New Year (1 Muharram 1449):** `2027-06-06` (Sun)
- **Tasu'a / Ashura (9–10 Muharram 1449):** `2027-06-14` – `2027-06-15`
- **Mawlid an-Nabi (12 Rabi' al-Awwal 1449):** `2027-08-14` (Sat)
- **Al-Isra' wal-Mi'raj (27 Rajab):** `2027-01-05` (1448) & `2027-12-25` (1449)
- **Mid-Sha'ban (15 Sha'ban 1448):** `2027-01-23`

---

## 4. Files Produced in This Workspace

- `C:\Users\ramih\.t3\scratch\2026-12-25-https-masjidalhikmah-org-uk-prayer-e22f71b9\aberdeen_2027_prayer_times.csv`
  - All 365 days of 2027 (`Date`, `Day`, `Hijri Date`, `TZ`, `Fajr (18°)`, `Sunrise`, `Dhuhr`, `Asr (Shafi/Mithl 1)`, `Sunset`, `Maghrib (+5 min)`, `Isha (15° / 1/7th night)`, `Notes`).
- `C:\Users\ramih\.t3\scratch\2026-12-25-https-masjidalhikmah-org-uk-prayer-e22f71b9\aberdeen_2027_prayer_times.html`
  - Self-contained A4 print-ready printable schedule tool (strictly 1 month per page, multi-month selection + `Select All`, editable moon-sighting date pickers, 12 distinct monthly themes using the official Syria 2025 visual identity from `https://visual-identity.momc.gov.sy/`, red three-star divider `#CE1126`, extra Ramadan/Eid/Hajj decoration, CSV export).
- `C:\Users\ramih\.t3\scratch\2026-12-25-https-masjidalhikmah-org-uk-prayer-e22f71b9\syria-vi\`
  - Official downloaded assets from `https://visual-identity.momc.gov.sy/`: `itfQomraArabic-{Light,Regular,Medium,Bold}.otf`, `logo.svg`, and `texture{1,2,3}.svg`. Keep this folder alongside the HTML file.
