# Dooz Game

Dooz Game is a small Android application written in Java. It presents a 3×3 board and lets players place red and yellow markers by tapping the board cells. The app detects horizontal, vertical, and diagonal winning lines, reports a draw when the board is full, and allows the current round to be reset.

## Current functionality

- A 3×3 game board with red and yellow markers.
- Tap-to-place moves; occupied cells and moves after a finished round are ignored.
- Win detection across the eight possible three-cell lines.
- Draw detection when all nine cells are occupied without a winner.
- A result panel with a Play Again action.
- A Reset action in the app menu.
- Random selection of the starting marker when a round is reset.

The code contains a `play_type` setting for one-player and two-player modes, but a complete computer opponent is not implemented. Do not treat the one-player mode as a finished AI feature.

## Technology

- Java 8 source compatibility.
- Android application module using Android Gradle Plugin 7.2.2.
- Compile SDK 32, minimum SDK 21, target SDK 32.
- AndroidX AppCompat 1.4.2, Material Components 1.6.1, and ConstraintLayout 2.1.4.
- Gradle Wrapper 7.3.3.
- JUnit 4.13.2 for local unit tests; AndroidX Test and Espresso are declared for instrumentation tests.

## Project structure

```text
.
├── app/
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/my/First/App/MainActivity.java
│   │   │   ├── res/                 # board, marker, layout and theme resources
│   │   │   └── AndroidManifest.xml
│   │   ├── test/                    # local JVM tests
│   │   └── androidTest/              # Android instrumentation tests
│   ├── build.gradle
│   └── proguard-rules.pro
├── gradle/wrapper/
├── build.gradle
├── gradle.properties
├── settings.gradle
├── gradlew
└── gradlew.bat
```

## Requirements

- Android Studio with Android SDK Platform 32 installed.
- JDK 11, compatible with the Android Gradle Plugin 7.2.2 toolchain.
- An Android emulator or device with Android 5.0 (API 21) or later for running the app.

## Build and run

1. Clone the repository and open its root directory in Android Studio.
2. Allow Android Studio to sync the Gradle project and install any missing SDK components.
3. Select the `app` run configuration and launch it on an emulator or connected device.

To build from a terminal:

```bash
./gradlew :app:assembleDebug
```

On Windows:

```bat
gradlew.bat :app:assembleDebug
```

The debug APK is normally written to `app/build/outputs/apk/debug/`.

## Tests

Run the local JVM unit-test task:

```bash
./gradlew :app:testDebugUnitTest
```

Run Android instrumentation tests on an available emulator or device:

```bash
./gradlew :app:connectedDebugAndroidTest
```

The repository currently contains only the generated arithmetic example unit test and instrumentation-test template. These do not yet provide meaningful coverage of game rules, win detection, or move handling.

## Known limitations

- The computer-opponent functionality is incomplete. The current menu callback invokes `SOLVE(0)`, and the non-zero path in `SOLVE` recursively calls itself without changing its argument. It must not be used with a non-zero value until that implementation is corrected.
- Game state is held in `MainActivity` fields and is not explicitly saved across Activity recreation.
- The current automated tests are templates rather than game-logic tests.
- The project targets Android API 32 and uses older pinned AndroidX/Material dependencies; upgrading these should be handled as a separate compatibility change.

## License

This project is distributed under the GNU General Public License v3.0. See [LICENSE](LICENSE) for the full terms.
