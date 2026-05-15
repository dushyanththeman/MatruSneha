# 🌸 Matru-Sneh — Pocket Pregnancy Guide

> A maternal health tracking Android app designed for rural expectant mothers in India.  
> **ಮಾತೃ ಸ್ನೇಹ** — *"Mother's Companion"*

---

## 📋 Table of Contents

- [About the Project](#about-the-project)
- [Problem Statement](#problem-statement)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Screenshots](#screenshots)
- [Getting Started](#getting-started)
- [Project Structure](#project-structure)
- [Impact Goals](#impact-goals)
- [Future Improvements](#future-improvements)

---

## About the Project

Matru-Sneh is a mobile-first Android application built for rural expectant mothers who rely on physical Mother-Child health cards that are frequently lost or damaged. The app serves as a **digital backup and pocket guide** — tracking fetal movement, daily nutrition, upcoming check-ups, and danger signs, all without requiring high-speed internet.

The app features bilingual content in **English and Kannada (ಕನ್ನಡ)**, designed to be intuitive enough for a first-time smartphone user.

---

## Problem Statement

Maternal health tracking in rural areas relies heavily on physical cards that are often lost. Expectant mothers need a simple way to track their nutritional intake, fetal movement (kick counts), and their next check-up date — without needing high-speed internet or technical literacy.

---

## Features

### 👶 Kick Counter
- Large, accessible tap button to log every fetal movement
- **Debounce protection** — prevents accidental double-taps (500ms minimum between valid taps)
- Session timer showing elapsed time from first kick
- Saves sessions to local Room database
- **Low kick alert** — warns if < 10 kicks recorded in a 2-hour session
- 7-day bar chart showing kicks per day

### 📅 Check-up Countdown
- Days remaining until next scan or vaccination appointment
- Set via date picker in Settings
- **Vaccination reminder** — push notification sent 24 hours before the appointment via WorkManager

### 🍽️ Nutrition Plate (ಇಂದಿನ ಆಹಾರ ಪಟ್ಟಿ)
- Daily checklist of 8 locally available, high-nutrition foods:
  - Ragi (ರಾಗಿ), Greens (ಸೊಪ್ಪು), Pulses (ಬೇಳೆ), Milk (ಹಾಲು)
  - Eggs (ಮೊಟ್ಟೆ), Banana (ಬಾಳೆಹಣ್ಣು), Groundnuts (ಕಡಲೆಕಾಯಿ), Jaggery (ಬೆಲ್ಲ)
- Progress bar showing daily intake completion
- Auto-resets at midnight via background WorkManager job

### ⚠️ Health Alerts / Danger Signs (ಅಪಾಯದ ಚಿಹ್ನೆಗಳು)
- Checklist of 8 critical danger signs (severe headache, blurred vision, heavy bleeding, etc.)
- **Red emergency alert** if any danger sign is flagged — with prompt to call 108 or visit the nearest PHC
- One-tap emergency call button (108 — national ambulance service)

### 🏠 Home Dashboard
- Weekly baby growth updates (Weeks 1–40) with size comparisons and Kannada subtitles
- Quick stats strip: today's kick count, nutrition items checked
- Mother's name greeting, current pregnancy week

---

## Tech Stack

| Layer | Technology |
|---|---|
| Language | Kotlin |
| Architecture | MVVM + Repository Pattern |
| UI | XML Layouts + ViewBinding |
| Navigation | Jetpack Navigation Component |
| Local Database | Room DB (SQLite) |
| Background Jobs | WorkManager |
| Async | Kotlin Coroutines + LiveData |
| Charts | MPAndroidChart |
| Min SDK | API 24 (Android 7.0) |
| Target SDK | API 34 (Android 14) |

---

## Screenshots

> *(Screenshots will be added after first build. Placeholder sections below.)*

| Home Screen | Kick Counter | Nutrition Plate | Health Alerts |
|---|---|---|---|
| `home_screenshot.png` | `kick_screenshot.png` | `nutrition_screenshot.png` | `alerts_screenshot.png` |

---

## Getting Started

### Prerequisites

- [Android Studio Hedgehog (2023.1.1)](https://developer.android.com/studio) or later
- Android SDK 24+
- JDK 17
- An Android device or emulator running Android 7.0+

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/your-username/matru-sneh.git
   cd matru-sneh
   ```

2. **Open in Android Studio**
   - Launch Android Studio
   - Select **File → Open**
   - Navigate to the cloned `matru-sneh/` folder and click **OK**

3. **Sync Gradle**
   - Android Studio will prompt you to sync — click **Sync Now**
   - Wait for all dependencies to download (requires internet on first run)

4. **Run the app**
   - Connect an Android device via USB (with USB Debugging enabled), **OR** start an emulator via **AVD Manager**
   - Click the **▶ Run** button or press `Shift + F10`

### Build from Command Line

```bash
# Debug build
./gradlew assembleDebug

# Release build
./gradlew assembleRelease

# Run tests
./gradlew test
```

The compiled APK will be at:
```
app/build/outputs/apk/debug/app-debug.apk
```

---

## Project Structure

```
matru-sneh/
├── app/
│   └── src/main/
│       ├── java/com/matrusneh/app/
│       │   ├── MainActivity.kt                    # Bottom nav host
│       │   ├── ui/
│       │   │   ├── home/
│       │   │   │   ├── HomeFragment.kt
│       │   │   │   └── HomeViewModel.kt
│       │   │   ├── kick/
│       │   │   │   ├── KickCounterFragment.kt     # Debounced tap counter
│       │   │   │   └── KickViewModel.kt
│       │   │   ├── nutrition/
│       │   │   │   ├── NutritionFragment.kt
│       │   │   │   ├── NutritionViewModel.kt
│       │   │   │   ├── NutritionAdapter.kt
│       │   │   │   └── FoodItem.kt
│       │   │   ├── alerts/
│       │   │   │   └── HealthAlertsFragment.kt    # Danger sign checker
│       │   │   └── settings/
│       │   │       └── SettingsActivity.kt
│       │   ├── data/
│       │   │   ├── db/
│       │   │   │   ├── MatruSnehDatabase.kt       # Room singleton
│       │   │   │   ├── dao/
│       │   │   │   │   ├── KickSessionDao.kt
│       │   │   │   │   ├── NutritionLogDao.kt
│       │   │   │   │   └── CheckupDao.kt
│       │   │   │   └── entity/
│       │   │   │       ├── KickSessionEntity.kt
│       │   │   │       ├── NutritionLogEntity.kt
│       │   │   │       └── CheckupEntity.kt
│       │   │   └── repository/
│       │   │       ├── KickRepository.kt
│       │   │       └── NutritionRepository.kt
│       │   ├── worker/
│       │   │   ├── VaccinationReminderWorker.kt   # 24hr pre-appointment notification
│       │   │   └── DailyResetWorker.kt            # Midnight nutrition reset
│       │   └── utils/
│       │       ├── Constants.kt
│       │       └── DateUtils.kt
│       └── res/
│           ├── layout/                            # XML UI layouts
│           ├── navigation/nav_graph.xml
│           ├── menu/bottom_nav_menu.xml
│           ├── values/
│           │   ├── colors.xml
│           │   ├── strings.xml                   # All strings incl. Kannada
│           │   └── themes.xml
│           └── drawable/
├── README.md
├── .gitignore
└── build.gradle.kts
```

---

## Impact Goals

| Goal | Description |
|---|---|
| 🏥 Reduced MMR | Lowering Maternal Mortality Rates through better monitoring and timely danger sign detection |
| 👶 Healthy Next-Gen | Ensuring proper nutrition for the mother leads to a healthier child |
| 📱 Health Digitization | Moving vital records to a digital-first format, reducing dependency on paper cards |

---

## Future Improvements

- [ ] Hindi and Tamil language support
- [ ] ASHA worker dashboard (companion web app)
- [ ] Cloud sync for records (Firebase / Supabase)
- [ ] Telemedicine integration — video call with PHC doctor
- [ ] Weight and BP tracking graphs
- [ ] Offline-capable PWA version for feature phones
- [ ] Integration with Ayushman Bharat digital health records

---

## License

This project was built as part of an academic submission. All rights reserved.

---

## Contact

Built with ❤️ for rural maternal health in India.  
*ಭಾರತದ ಗ್ರಾಮೀಣ ತಾಯಂದಿರಿಗಾಗಿ ಪ್ರೀತಿಯಿಂದ ನಿರ್ಮಿಸಲಾಗಿದೆ.*
