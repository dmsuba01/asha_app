# 🏥 Swasthya — Smart Rural Health App
### *आपकी सेहत, हमारी जिम्मेदारी*

A Flutter-based smart medication and health management app designed for rural India — offline-first, multilingual, and built for low-connectivity environments.

---

## ✅ Phase 1: Patient Dashboard (COMPLETE)

### What's built:
- ✅ Full SQLite schema (patients, medications, logs, vitals, alerts, conditions, EHR)
- ✅ Seed data for demo patient "Ramesh Kumar" (Varanasi)
- ✅ Patient greeting card with blood group, location
- ✅ Today's adherence ring with taken/pending/missed stats
- ✅ Health vitals grid (BP, Blood Sugar, Heart Rate, SpO2)
- ✅ Medication log cards with **Take / Skip** actions
- ✅ Chronic conditions display (Diabetes + Hypertension)
- ✅ Upcoming reminders with countdown
- ✅ Drug interaction alert banner
- ✅ SOS emergency quick-launch button
- ✅ Offline/Sync status indicator
- ✅ Full bottom navigation shell (Phase placeholders for 2–5)
- ✅ Loading shimmer skeleton
- ✅ Pull-to-refresh

---

## 🚀 Setup Instructions

### 1. Prerequisites
```bash
flutter --version  # Flutter 3.10+ required
```

### 2. Get dependencies
```bash
cd swasthya_app
flutter pub get
```

### 3. Run the app
```bash
flutter run
```

### 4. Run on specific device
```bash
flutter devices          # list devices
flutter run -d <device>  # run on device
```

---

## 📁 Project Structure

```
lib/
├── core/
│   ├── theme/
│   │   └── app_theme.dart        # Colors, typography, spacing, shadows
│   └── constants/
│       └── app_constants.dart    # Routes, strings, enums, languages
│
├── features/
│   └── dashboard/
│       ├── providers/
│       │   └── dashboard_provider.dart   # State management (Provider)
│       ├── screens/
│       │   ├── main_app_screen.dart      # Bottom nav shell
│       │   └── dashboard_screen.dart     # Main dashboard UI
│       └── widgets/
│           └── dashboard_widgets.dart    # All dashboard components
│
├── shared/
│   ├── models/
│   │   └── models.dart           # Patient, Medication, Vital, Alert etc.
│   ├── services/
│   │   └── database_helper.dart  # SQLite singleton, CRUD, full schema
│   └── widgets/
│       └── app_widgets.dart      # Reusable widgets (Card, Badge, Vital etc.)
│
└── main.dart                     # Entry point, MultiProvider setup
```

---

## 🗄️ Database Schema

| Table | Purpose |
|-------|---------|
| `patients` | Core patient profiles |
| `medications` | Active medications with dosage, frequency |
| `medication_logs` | Daily dose tracking (taken/missed/pending) |
| `health_vitals` | BP, sugar, heart rate, SpO2, weight |
| `prescriptions` | Scanned/uploaded prescriptions |
| `chronic_conditions` | Diabetes, hypertension etc. with targets |
| `emergency_contacts` | SOS contacts |
| `drug_interactions` | Offline interaction database |
| `alerts` | Drug alerts, reminders, warnings |
| `sync_log` | Tracks offline changes for sync |

---

## 🔜 Coming Phases

| Phase | Feature | Key Packages |
|-------|---------|--------------|
| **2** | Smart Medication Reminders + Voice | `flutter_local_notifications`, `speech_to_text`, `flutter_tts` |
| **3** | Prescription History + EHR | `image_picker`, `syncfusion_flutter_pdf` |
| **4** | Drug Interaction AI + Monitoring Charts | `fl_chart`, Anthropic API |
| **5** | Emergency SOS + Auto-Refill | `geolocator`, `telephony`, `workmanager` |

---

## 🌐 Multilingual Support
Languages planned: English, Hindi, Tamil, Telugu, Kannada, Marathi, Bengali, Gujarati

---

## 🔒 Offline-First Architecture
- All data written to SQLite first
- Sync status tracked per record (`pending`, `synced`, `failed`)
- `sync_log` table queued for background sync when connectivity returns

---

## 📱 Design System
- **Colors**: Teal primary + Saffron secondary (health + India identity)
- **Fonts**: Poppins (headings) + Nunito (body)
- **Spacing**: 4/8/16/24/32/48 scale
- **Radius**: 8/12/16/24/100 scale

---

*Built with ❤️ for rural India's healthcare needs*