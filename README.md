# KlinikKu

An Android app for clinic appointment booking, live queue tracking and patient management. Built with Kotlin and Jetpack Compose, with all data stored locally using Room.

<!-- Add 3-4 screenshots here, e.g.:
<p>
  <img src="docs/home.png" width="220" />
  <img src="docs/booking.png" width="220" />
  <img src="docs/queue.png" width="220" />
</p>
-->

## Features

**Patient side**
- Browse doctors by polyclinic, with schedule, fee, rating and BPJS acceptance
- Booking wizard: choose doctor, date, time slot, patient and payment type
- Medical check-up (MCU) packages
- Booking list with status tracking (scheduled, checked in, in consultation, done, cancelled) and rescheduling
- Per-polyclinic queue view with current number and average minutes per patient

**Clinic side (multi-tenant)**
- Multiple clinic branches (tenants) with their own schedule rules
- Slot reservation with a database-level lock, so two patients cannot take the same slot
- Invoices with idempotency keys to prevent duplicate payments
- Clinic chat and patient reviews
- Electronic medical records (SOAP notes), e-prescriptions and lab results
- Audit log of sensitive actions, and erasure of a patient's data
- FHIR-style export using ICD-10, LOINC and SATUSEHAT / KFA codes

## Tech stack

| Area | Choice |
|---|---|
| Language | Kotlin |
| UI | Jetpack Compose, Material 3 |
| Architecture | ViewModel, Repository, DAO (unidirectional data flow) |
| State | Kotlin Coroutines, Flow, StateFlow, `collectAsStateWithLifecycle` |
| Local database | Room (schema version 5, schema export enabled) |
| Build | Gradle Kotlin DSL, version catalog, KSP |
| Android | minSdk 24, targetSdk 36 |

## Project structure

```
app/src/main/java/com/klinikku/app/
├── MainActivity.kt          # App entry point and navigation
├── data/                    # Room entities, DAO, database, repository
├── ui/
│   ├── ClinicViewModel.kt   # UI state exposed as StateFlow
│   ├── components/          # Booking wizard, shared components
│   ├── screens/             # Home, doctors, bookings, queue, patients, SaaS screens
│   └── theme/               # Colors, typography, theme
```

## Key design decisions

- **Atomic slot booking.** `bookSlotAtomicTransaction` runs in a Room `@Transaction` and relies on a unique constraint, so concurrent requests for the same slot fail instead of creating a double booking.
- **Idempotent payments.** Invoices are looked up by an idempotency key before insertion.
- **Reactive UI.** DAOs return `Flow`, the ViewModel exposes `StateFlow`, and Compose re-renders when the database changes.

## Run locally

Requirements: [Android Studio](https://developer.android.com/studio) (recent stable) and an emulator or Android device.

1. Clone the repository:
   ```bash
   git clone https://github.com/davidsineri/klinikku.git
   ```
2. Open the project folder in Android Studio and let Gradle sync.
3. Run the `app` configuration on an emulator or device.

If the build fails because `debug.keystore` is missing, remove this line from the `debug` build type in `app/build.gradle.kts`:

```kotlin
signingConfig = signingConfigs.getByName("debugConfig")
```

The app needs no API key and no backend. It seeds sample data on first launch.

## Known limitations and roadmap

- [ ] Replace the placeholder estimated turn time with a real waiting-time estimate (min-heap over doctors' free times, accounting for the patient currently in the room)
- [ ] Replace `fallbackToDestructiveMigration()` with proper Room migrations
- [ ] Add unit tests for queue and booking logic
- [ ] Split large repository, ViewModel and screen files into smaller units
- [ ] Add dependency injection
- [ ] Add a REST API layer and sync with a backend

## Development notes

[Write 2-3 honest sentences here: which parts you designed and built yourself, which tools you used, and what you learned.]

