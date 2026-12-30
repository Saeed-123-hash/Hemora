# Hemora — Blood Donation Platform Documentation

**Live Web App:** https://hemora-blood-app.web.app  
**Android Release APK:** `hemora/build/app/outputs/flutter-apk/app-release.apk`  
**Architecture:** Clean Architecture (`domain` → `data` → `presentation`) + BLoC/Cubit

---

## 1. Project Overview

**Hemora** is a cross-platform blood donation mobile and web application built with **Flutter** and **Firebase**. It connects blood donors and recipients in real time within the same city, featuring live GPS location sharing, interactive maps, smart blood-group compatibility matching, in-app text and voice messaging, push notifications, English/Urdu localization, and Light/Dark themes.

---

## 2. Technology Stack & Tools Used

| Category | Tools / Packages (`pubspec.yaml`) | Purpose |
| :--- | :--- | :--- |
| **Framework & Language** | Flutter, Dart (`^3.4.0`) | Cross-platform UI for Android, iOS, and Web |
| **State Management** | `flutter_bloc` (`^8.1.6`), `equatable` (`^2.0.5`) | Predictable Cubit-based state management |
| **Navigation & DI** | `go_router` (`^14.2.7`), `get_it` (`^7.7.0`) | Declarative routing with custom transitions & dependency injection |
| **Backend & Cloud** | `firebase_core`, `firebase_auth`, `cloud_firestore`, Firebase Hosting | Authentication, real-time NoSQL database, security rules, and web hosting |
| **Notifications & Monitoring** | `firebase_messaging`, `flutter_local_notifications`, `firebase_analytics`, `firebase_crashlytics` | Foreground/background push alerts, usage analytics, crash reporting |
| **Maps & Geolocation** | `geolocator`, `geocoding`, `flutter_map`, `latlong2` | Live GPS tracking, city detection, OpenStreetMap rendering |
| **Media & Voice Chat** | `record`, `audioplayers`, `path_provider`, `image_picker` | WhatsApp-style voice notes and profile photo upload |
| **UI, Fonts & Localization** | `google_fonts`, `flutter_localizations`, `url_launcher` | Poppins & Noto Nastaliq Urdu fonts, English/Urdu toggle, Call/SMS actions |
| **Testing & Quality** | `flutter_test`, `flutter_lints` (`^4.0.0`), `flutter analyze` | Static analysis and 15 automated unit & widget tests |

---

## 3. Clean Architecture Structure

```text
lib/
├── core/
│   ├── domain/          # Shared entities (BloodGroup, LocationInfo)
│   ├── l10n/            # English & Urdu translations (AppStrings)
│   ├── router/          # GoRouter configuration & page transitions
│   ├── services/        # Location, Notification, Photo, Voice, Analytics services
│   ├── settings/        # AppSettingsCubit (ThemeMode & Locale)
│   ├── theme/           # AppColors, AppText, AppTheme (Light & Dark)
│   └── widgets/         # Reusable UI components, animations, live map, bottom nav
├── features/
│   ├── auth/            # Login, Signup, Google Auth, Role selection, Delete account
│   ├── donor/           # Donor profile, Urgent requests feed, History, 90-day rule
│   ├── recipient/       # Blood request, Donor matching, Fulfill/Cancel, Reviews
│   └── chat/            # Real-time text & voice messaging
├── injection_container.dart
└── main.dart
```

---

## 4. Team Member Division & Explanation Guide (4 Members)

### Member 1 — Authentication, App Theme, Animations & Localization
- **Owned Modules:** `lib/features/auth/`, `lib/core/theme/`, `lib/core/l10n/`, `lib/core/settings/`, `lib/core/widgets/`
- **Features Built:**
  - Splash screen, Welcome screen, Email/Password Login & Signup, Google Sign-In, Password Reset, and Account Deletion.
  - Light & Dark Theme support across all pages, dialogs, and sheets (`AppTheme`, `AppColors`).
  - Full English / Urdu translation toggle with `Noto Nastaliq Urdu` typography (`AppStrings`, `AppText`).
  - Profile photo upload (`image_picker`) and UI animations (`FadeSlideIn`, `BouncyTap`, `PulsingDot`, pull-to-refresh).
- **How It Works:** `AuthCubit` calls auth use cases (`LoginUser`, `RegisterUser`, `LoginWithGoogle`, `DeleteAccount`) backed by `FirebaseAuthDataSource`. `AppSettingsCubit` updates `Locale` and `ThemeMode` app-wide.

### Member 2 — Donor System, Urgent Requests & Donation History
- **Owned Modules:** `lib/features/donor/`
- **Features Built:**
  - Donor Registration & Edit Profile (blood group, city, GPS coordinates, availability toggle).
  - Donor Dashboard with live impact stats (donations, lives helped, average rating) and live GPS sharing toggle.
  - City-filtered Urgent Requests feed (`DonorRequestsPage`) with compatibility & urgency filters and one-tap **Offer Help**, **Chat**, **SMS**, and **Call**.
  - Donation History (`DonorHistoryPage`) enforcing the **90-day medical eligibility rule**.
- **How It Works:** `DonorCubit.load()` fetches profile, urgent requests, donation history, and responded request IDs in parallel (`Future.wait`), then subscribes to real-time Firestore updates via `WatchUrgentRequests`.

### Member 3 — Recipient System, Smart Donor Matching & Donor Reviews
- **Owned Modules:** `lib/features/recipient/`
- **Features Built:**
  - Blood Request creation (`RecipientRegistrationPage`) with hospital, units, urgency, and GPS/city selection.
  - Recipient Dashboard showing active request status, incoming donor offers, and matched donor count.
  - Smart Donor Matching (`MatchingResultsPage`) filtering by blood group compatibility, exact-match priority, same city, and distance.
  - **Mark Fulfilled / Cancel Request** (`closeRequest`) which immediately removes closed requests from all donor feeds, locks chat, and opens the **Donor Rating & Review** sheet (`ReviewDonorSheet`).
- **How It Works:** `RecipientCubit` writes requests to Firestore `blood_requests` (`status: 'open'`). When closed (`fulfilled` or `cancelled`), `filterAndSortRequests` excludes inactive requests from donor streams in real time.

### Member 4 — Live GPS Maps, Real-Time Chat (Text + Voice) & Push Notifications
- **Owned Modules:** `lib/features/chat/`, `lib/core/services/`, `lib/core/widgets/live_location_map.dart`, `functions/`
- **Features Built:**
  - Interactive OpenStreetMap live location map (`LiveLocationMap`) showing donors and recipients in real time.
  - Real-time 1-to-1 in-app chat (`ChatPage`) with both **text messages** and **WhatsApp-style voice messages** (`VoiceRecorderService`, inline audio player with seek bar).
  - Push notifications (`NotificationService` + Cloud Functions `functions/index.js`) and Firestore security rules (`firestore.rules`).
- **How It Works:** `ChatCubit` streams messages from `blood_requests/{requestId}/chats/{donorId}/messages` and monitors `status == 'open'`. Voice notes are recorded via `record` (AAC/Opus) and played via `audioplayers`.

---

## 5. Verification & Build Commands

```bash
# Static analysis
cd hemora && flutter analyze

# Automated unit & widget tests (15 tests)
cd hemora && flutter test

# Release Web build & Firebase Hosting deploy
cd hemora && flutter build web --release
cd hemora && firebase deploy --only hosting --project hemora-blood-app

# Release Android APK build
cd hemora && flutter build apk --release
```

