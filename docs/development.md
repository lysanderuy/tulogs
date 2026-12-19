# TuLogs development

## Local setup

1. Open the repository root in Android Studio with Android SDK 35 installed. The [Gradle daemon](../gradle/gradle-daemon-jvm.properties) requests JDK 21. The [app module](../app/build.gradle.kts) targets Java and Kotlin bytecode 17, compiles and targets Android API 35, and supports API 26 and later.
2. Configure a Firebase Android app matching the module’s application ID and enable Email/Password authentication. Place its configuration at `app/google-services.json`. Git ignores the file, so a fresh checkout needs a local copy.
3. Sync Gradle. Run the `app` configuration for interactive testing or use the wrapper commands below.

## Gradle tasks

Run from the repository root. On Windows PowerShell, replace `./gradlew` with `.\gradlew.bat`.

| Command | Purpose |
| --- | --- |
| `./gradlew :app:assembleDebug` | Build the debug APK. |
| `./gradlew :app:lintDebug` | Run Android lint on the debug variant. |
| `./gradlew :app:testDebugUnitTest` | Run the local JVM test. It checks sample arithmetic only. |
| `./gradlew :app:connectedDebugAndroidTest` | Run the package-name check and Room migration tests on a connected device or emulator. |

If lint crashes in `NonNullableMutableLiveDataDetector` with an `IncompatibleClassChangeError`, run `./gradlew "-Pandroid.experimental.lint.version=8.11.2" :app:lintDebug`. This selects a compatible lint version for that invocation and keeps the check enabled.

[MigrationTest](../app/src/androidTest/java/com/lysanderuy/tulogs/data/local/MigrationTest.kt) checks each migration and the full version 1 to 5 chain against [exported schemas](../app/schemas/). The Android test source set includes these schemas as assets. The tests cover preserved rows, default fields and the account-specific tag index. They do not exercise alarm delivery, NFC or weekly summaries.

## Device access

The [manifest](../app/src/main/AndroidManifest.xml) marks NFC hardware optional, so installation alone does not establish that a phone can dismiss alarms. Use an NFC-enabled Android phone with NFC switched on and two distinct tags. Register and check the Wake tag before setting a ringing alarm. Keep the phone unlocked when scanning.

On launch, TuLogs checks exact alarm access on Android 12 and later, requests notification permission on Android 13 and later, and checks full-screen intent access on Android 14 and later. Allow these when prompted to test background bedtime confirmation and lock-screen ringing.

## Device checks

Use a test account with disposable alarms. Closing a session affects every later alarm due today for that account.

1. Register both tags in **Tags**. Verify that cancelling a re-scan keeps the old assignment.
2. Tap Bedtime on **Home**. Tap again and check that the displayed bedtime stays the same. On **Week**, check that the open session has no “Fell asleep in” line yet. Switch the screen off after a minute and unlock the phone. Check that the estimate appears. Wait another minute and repeat. The estimate should keep the first reading. Tap Wake and confirm that the session duration now appears alongside the estimate.
3. With TuLogs in the background, scan Bedtime and choose **Not now**. Confirm no session starts. Scan again and choose **Yes** to start a session.
4. Schedule a one-time alarm a few minutes ahead and a repeating alarm later today. Lock the phone. Check the alert and looping audio, unlock, try the wrong tag, then tap Wake. Check that the later repeat moves to its next selected day.
5. Repeat the ringing check without an open session. A Wake tap should stop the sound and leave later alarms scheduled. To check reboot recovery, restart with a future alarm enabled and confirm that it rings.

For expected results when comparing nights, see [reading the log](prd.md#reading-the-log).
