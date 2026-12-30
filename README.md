# Hemora – Blood Donation App (Flutter)

Flutter conversion of `hemora_blood_donation_system_updated.html` (13 screens + splash)
using **Clean Architecture**, feature-first, with `flutter_bloc` (Cubit), `go_router` and `get_it`.

## Run

```bash
flutter create . --project-name hemora --platforms=android,ios   # generates android/ & ios/ (keeps lib/)
flutter pub get
flutter run
```

Demo login: `demo@hemora.app` / `123456` (or just create an account).

**Phone calls (`url_launcher`)**
- Android: add inside `<manifest>` of `android/app/src/main/AndroidManifest.xml`
  `<queries><intent><action android:name="android.intent.action.DIAL"/><data android:scheme="tel"/></intent></queries>`
- iOS: add `tel` to `LSApplicationQueriesSchemes` in `Info.plist`.

## Structure

```
lib/
├── core/            theme (colors/text), router, error (Failure), usecase base,
│                    utils (validators/formatters), shared widgets (design system)
├── features/
│   ├── auth/        splash, welcome, sign up, login, role category, logout
│   ├── donor/       donor registration, dashboard, edit profile
│   └── recipient/   blood request, dashboard, matching results, no-match, donor contact
│       └── each feature:  domain/ (entities, repository contracts, use cases)
│                          data/   (models, data sources, repository impls)
│                          presentation/ (cubit, pages)
├── injection_container.dart   get_it wiring
└── app.dart / main.dart
```

Dependency rule: `presentation → domain ← data`. Domain has no Flutter or data imports.

## Going to production
All data sources are in-memory mocks (`*MockDataSource`). Implement the same abstract
`AuthDataSource`, `DonorDataSource`, `RecipientDataSource` with Firebase/REST and change
the three registrations in `injection_container.dart` – nothing else changes.
Matching currently = same blood group + available; real ABO/Rh compatibility and
donor eligibility must be decided by the backend / medical staff.
