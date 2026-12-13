Tasky — Collaborative Android Task & Productivity App

Tasky (com.example.tasky) is a modern, native Android task-management and productivity application built with Kotlin and Jetpack Compose. It combines a dual-block daily task organizer, built-in focus utilities, local Room Database persistence, and Firebase Realtime Database cross-device syncing.

Core Features

Authentication & Persistent Sessions:

Sleek dark-themed login screen (#121212) featuring a custom vector launcher icon (ic_logo.xml), Name/Email inputs, password visibility toggle, and persistent session storage via SharedPreferences.

Today & Tomorrow Task Dashboard:

Organizes schedules into two light-themed (#F4F4F6) blocks—Today's Tasks and Tomorrow's Tasks—with quick + creation buttons.

Rich task creation modal equipped with Android's native Clock Time Picker (TimePickerDialog), Calendar Date Picker (DatePickerDialog), weekly repeat chips (Mon–Sun), a Normal / Important 🔥 priority switch, and a per-task Cloud Sync toggle.

Instant completion strikethrough and one-tap deletion.

Real-Time Cross-Device Sync:

Pair two devices using a 4-digit alphanumeric pairing code backed by Firebase Realtime Database.

Tasks with Cloud Sync enabled update in real time across paired devices, complete with time/date overlap conflict detection.

Built-In Productivity Tools:

Calendar: Interactive monthly grid with fast Month and Year (1960–2100) selectors.

Timer: Countdown timer with Start, Pause, Resume, Reset, and background AlarmManager alerts.

Stopwatch: Drift-free millisecond stopwatch (MM:SS.ms) powered by System.currentTimeMillis() deltas and Kotlin Coroutines.

Account Profile: Displays user avatar initial, account credentials, password visibility toggle, and partner sync status.

Tech Stack

Language: Kotlin

UI Framework: Jetpack Compose (Material 3)

Local Database: Room Database (AppDatabase, TaskDao, TaskEntity) with Kotlin Flow & Coroutines

Cloud Backend: Firebase Realtime Database

System APIs & Storage: SharedPreferences, AlarmManager, TimePickerDialog, DatePickerDialog

Minimum SDK: API 24 (Android 7.0 Nougat)

Project Structure

app/src/main/
├── java/com/example/tasky/
│   ├── MainActivity.kt        # App entry point & state-driven navigation
│   ├── LoginScreen.kt         # User login UI & SharedPreferences session management
│   ├── TaskScreen.kt          # Today/Tomorrow dashboard, creation modal & bottom navigation
│   ├── CalendarDialog.kt      # Interactive calendar with Month/Year pickers
│   ├── TimerDialog.kt         # Countdown timer & AlarmManager scheduling
│   ├── StopwatchDialog.kt     # Millisecond-precision stopwatch
│   ├── AccountDialog.kt       # Profile overview & 4-digit partner sync pairing
│   ├── AppDatabase.kt         # Room database configuration
│   ├── TaskDao.kt             # Data Access Object for reactive task queries
│   └── TaskEntity.kt          # Room table schema for tasks
└── res/drawable/
    └── ic_logo.xml            # Custom dark & neon-purple vector app icon


How to Run Locally

Clone the repository:

git clone https://github.com/naincy-1717/tasky.git


Open the TASKY project folder in Android Studio.

Click Sync Now (or File > Sync Project with Gradle Files) and wait for Gradle dependencies to finish downloading.

Add your google-services.json configuration file inside the app/ directory if connecting to your own Firebase Realtime Database instance.

Connect an Android device (with USB Debugging enabled) or start an Android Emulator, then press Shift + F10 (or click Run ▶).

Team & Contributions

Naincy (@naincy-1717) — Frontend Architecture, Jetpack Compose UI, Modular Dialogs (Calendar, Timer, Stopwatch, Account) & Navigation

Piyush — Backend Architecture, Room Database (AppDatabase, TaskDao, TaskEntity) & Firebase Realtime Sync
