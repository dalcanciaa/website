# Dalcanciaa | Official Website (`Dalcanciaa.com`)

<div align="center">
  <img src="assets/logo.png" width="100" height="100" alt="Dalcanciaa Logo" style="border-radius: 20px;" />
  <h1>Dalcanciaa</h1>
  <p><strong>Spiritual Clarity Meets Precision Engineering</strong></p>
  <p>The official parent website for the Dalcanciaa ecosystem of Islamic and lifestyle applications.</p>
</div>

---

## 🌟 Overview

**Dalcanciaa** develops purpose-built Islamic digital applications engineered with exquisite 3D craft, authentic heritage, and absolute privacy.

This repository hosts the official web hub for **[Dalcanciaa.com](https://dalcanciaa.com/)**, deployed directly via **GitHub Pages**.

---

## 📱 Ecosystem Applications

1. **Quran 13 Line** *(Flagship Application — [Google Play Store](https://play.google.com/store/apps/details?id=com.dalcanciaa.quran_13_line) • [View Dedicated Page](quran.html))*
   - **Mushaf Reader:** Complete 13-Line IndoPak Quran (847 canonical pages / 850 viewer pages with Cover, Tajweed Rules & Waqf guides) rendered 100% offline as live Unicode text (`Scheherazade New`) with built-in toggleable Color Tajweed highlighting and live rule legend.
   - **Translated Quran:** Offline Arabic + English (`ClearQuran`) & Tamil (`NotoSansTamil`) translations with toggleable Color Tajweed, Ayah bookmarking, Mark Read sync with the 13-Line Mushaf, Copy/Share, and direct "Read in Mushaf" jump.
   - **4-in-1 Reading Mode Sheet & Floating Dock:** Centralized controls for Color Tajweed, persistent pinch/double-tap zoom, resize slider (`0.50x–1.00x`), reading orientation (Vertical continuous scroll vs Horizontal swipe), landscape dual-page, Mark Read date badges, and realistic page curl with paper turn sound effect.
   - **GPS Prayer Times & Qibla Compass:** Accurate offline timetable calculation powered by `adhan` (5 daily prayers + Sunrise/Sunset), Monthly Timetable with single-page PDF export, Android home widget with Dark Mode, and magnetic Qibla direction finder pointing directly to the Kaaba.
   - **Zakat Calculator & PDF Statements:** Multi-currency wealth assessment with live gold/silver Nisab checks, 2.5% calculation breakdown, shareable PDF statement exports (`ZakatPdfService`), and Islamic debt jurisprudence guidance in English and Tamil.
   - **Islamic Hijri Calendar:** Official Umm al-Qura astronomical engine synchronized with Gregorian dates, annual Islamic events, 2-in-1 Month & Year Picker bottom sheet, and interactive All Months overview.
   - **Salawat Dhikr Counter & Analytics:** Automatic session rollover on chosen limits (10, 33, 100), mid-session save, SQLite persistent session tracking (`salawat_sessions`), time-window overview metrics (Today, Week, Month, All-Time), Arabic-only display toggles, and Friday Salawat reminder notifications with live dashboard banner.
   - **40+ Quran Duas:** Thematically categorized supplications with Arabic text, English transliteration, English and Tamil translations, scholarly canonical page references, and dynamic **"Read in Quran"** direct navigation.
   - **Asma-ul-Husna (99 Names of Allah):** Complete 99 Divine Names with Arabic calligraphy, transliteration, English meanings, and audio pronunciation with sequential "Play All" recitation mode.
   - **Interactive Quran Quiz:** Expanded 1,280+ question bank (938+ curated + dynamic generators) in English and Tamil (தமிழ்), Normal/Dark quiz mode, instant haptic applause, confetti animations, lifetime performance dashboard, and report card modal.
   - **Reading Analytics & Dual-Tab History:** Modular Statistics dashboard, consecutive streak counter, multi-Khatam tracking, dual-tab Reading History (`13-Line Quran` & `Translated Quran`), and chronological timeline with revert/delete.
   - **Two Flavor Editions:** Available on Google Play as **Quran 13 Line** (`com.dalcanciaa.quran_13_line`, Free with 7-day ad-free trial & ₹150 lifetime IAP) and **Quran 13 Line Ad-Free** (`com.dalcanciaa.quran_13_line.adfree`, ₹150 paid upfront, zero ads forever, no IAP, AdMob never initialized).
   - **100% Offline-First & Privacy-Focused:** All reading, fonts (`Scheherazade New`, `Plus Jakarta Sans`, `Noto Sans Tamil`), and tools operate fully offline with zero user accounts and zero telemetry. Optional Google Drive backup.

2. **Dalcanciaa Habits** *(Coming Soon)*
   - Daily 5 Salah tracking with Sunnah, Tahajjud, and Duha logging.
   - Quran Juz and Ayah daily reading goal streaks.
   - Digital Tasbih & Adhkar counters.
   - 100% on-device privacy with zero external telemetry.

3. **Dalcanciaa Baby Names** *(In Research)*
   - Verified Arabic & Islamic names with scholarly origins and root meanings.
   - Quranic occurrences and prophetic connections.
   - Native audio pronunciation guides.

---

## 🗂️ Website Structure

- **`index.html`**: Parent brand landing page showcasing the Dalcanciaa studio, product catalog, core values, and community waitlist.
- **`quran.html`**: Dedicated flagship application page showcasing the 13-Line Quran app with 3D device mockups, feature-by-feature breakdowns, and full screenshot gallery.
- **`styles.css`**: Unified modern 3D design system with glassmorphism, responsive layouts, and animations.
- **`main.js`**: Interactive particle canvas, scroll reveals, 3D tilt effects, and gallery controls.
- **`CNAME`**: Configured for custom domain `dalcanciaa.com`.
- **`sitemap.xml` & `robots.txt`**: SEO configuration.

---

## 🛠️ Local Development

Open `index.html` or `quran.html` in any browser or run a local static server:

```bash
# Using Python
python -m http.server 8000

# Or using Node
npx serve .
```

---

© 2026 Dalcanciaa. Crafted with Ihsan.
