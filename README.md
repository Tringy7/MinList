# MinLish

MinLish is an Android app for building English vocabulary and reviewing it with flashcards. Organize words into study sets, track learning progress, and use spaced repetition to schedule reviews.

## Features

- Create vocabulary sets and add, edit, search, and organize words.
- Study flashcards by set or review words that are due.
- Schedule reviews using an SM-2-style spaced repetition algorithm.
- Track review history, retention, and learning streaks.
- Import and export vocabulary as CSV.
- Sign in with an email and password or Google.
- Receive study reminders.

## Requirements

- Android Studio with Android SDK 36 installed.
- JDK 21 (the Gradle daemon toolchain is configured for Java 21).
- An emulator or Android device running Android 7.0 (API 24) or later.

## Open and run

1. Clone or download this repository.
2. Open the project folder in Android Studio and let Gradle sync.
3. Select an emulator or connected Android device.
4. Run the `app` configuration.

You can also build a debug APK from the project root:

```bash
./gradlew assembleDebug
```

On Windows, use the Gradle wrapper batch file:

```powershell
.\gradlew.bat assembleDebug
```

The debug APK is written to `app/build/outputs/apk/debug/`.

## Configuration

The app's Gradle configuration loads secrets from a local `.env` file. Copy `.env.example` to `.env` if you need to configure a value, and keep real keys out of version control. `.env` is ignored by Git.

```dotenv
GEMINI_API_KEY=your_key_here
```

The current app code does not make Gemini API calls, so this key is not needed for the core vocabulary and flashcard features. Google sign-in may require configuring the appropriate credentials for your own Firebase/Google project before it works in a separately built app.

## Project layout

```text
app/src/main/java/com/example/
├── data/          # Room database, entities, DAOs, repositories, and auth
├── domain/        # Models, repository interfaces, and use cases
├── navigation/    # Compose navigation
├── presentation/  # Screens and view models
└── utils/         # CSV, spaced repetition, reminders, and helpers
```

The app uses Kotlin, Jetpack Compose, Room, DataStore, WorkManager, Retrofit, and Google Play Services Auth. Local vocabulary and user records are stored with Room.

## Tests

Run the local unit and Robolectric tests with:

```bash
./gradlew test
```

On Windows:

```powershell
.\gradlew.bat test
```

## Notes

- The release build configuration expects a signing keystore. Configure `KEYSTORE_PATH`, `STORE_PASSWORD`, and `KEY_PASSWORD` in your build environment before creating a signed release.
- The app interface currently uses Vietnamese labels.
