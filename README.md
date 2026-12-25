# Aberdeen Prayer Times 2027

Printable **A4 prayer times schedule tool** and full **365-day CSV dataset** for **Aberdeen, Scotland (57.15° N, 2.09° W)** for **2027**, styled with the official **Syria 2025 visual identity** (`visual-identity.momc.gov.sy`).

## Files

- **`aberdeen_2027_prayer_times.html`** — Interactive, self-contained A4 print-to-PDF prayer timetable:
  - Strictly **1 month per A4 portrait page**
  - **Multi-month selection** with **`Select All` / `Clear`** and live page count
  - **12 distinct monthly themes** using the official `momc.gov.sy` palette, textures (`texture1–3.svg`), emblem (`logo.svg`), and `itfQomraArabic` typeface
  - Extra decoration & shading for **Ramadan 1448** (including dedicated sheet, Last 10 Nights, odd nights, Suhoor/Iftar highlights), **Eid al-Fitr**, **Hajj / Dhul Hijjah / Arafah / Eid al-Adha**, **Hijri New Year 1449**, **Ashura**, **Mawlid**, **Isra' & Mi'raj**, and **Mid-Sha'ban**
  - Editable **moon-sighting date pickers** (saved in `localStorage`)
  - Toggles for 12h/24h, Arabic/English days, Hijri sub-dates, Maghrib +5m, Dhuhr +4m, and CSV export
- **`aberdeen_2027_prayer_times.csv`** — All 365 days of 2027 (automatic GMT/BST via `Europe/London`).
- **`syria-vi/`** — Local copy of the official fonts, emblem, and SVG background textures from `https://visual-identity.momc.gov.sy/`. Keep this folder alongside the HTML file.
- **`HANDOFF.md`** — Full documentation of the calculation method, mosque sources verified, and calibration vs. AMIC 2026.

## Calculation Summary

- **Fajr:** `18°` (true angle in spring/autumn; summer May–Aug flagged to verify against AMIC / Masjid Al-Hikmah)
- **Asr:** Shāfi‘ī / Standard (*Mithl 1*)
- **Maghrib:** Sunset `+5 min` (raw Sunset also included)
- **Dhuhr:** Solar Noon `+4 min` (toggleable in HTML)
- **Isha:** Earlier of `15°` or **1/7th of the night**
- **Data source:** AlAdhan API (`method=99&methodSettings=18,0,15&school=0`, `Europe/London`)

> **Note:** All Ramadan and Eid dates marked `*` are astronomical estimates subject to moonsighting. Verify summer (May–August) Fajr/Isha and all Jamā‘ah times once AMIC / Masjid Al-Hikmah publish their official 2027 schedules.
