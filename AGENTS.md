# TuLogs project instructions

TuLogs is a Kotlin Android alarm clock and sleep log. See the [product requirements](docs/prd.md) for session rules and the [brand guide](docs/brand-guidelines.md) for Compose screens.

## Working in this repo

- Check all three [NFC entry points](docs/architecture.md#three-paths-for-an-nfc-scan) when changing tag behavior. Wake scans share `WakeTagHandler`.
- Keep the distinction between closing a sleep session and dismissing an alarm. Only closing a session skips later alarms for the day.
- For Room schema changes, check the migration chain in `data/local/`, its registration in `di/DatabaseModule.kt`, exported schemas in `app/schemas/` and instrumented migration tests.

## Verification

The [development guide](docs/development.md) lists Gradle tasks and device checks. The local JVM test covers arithmetic only. Migration checks need an Android device or emulator. Report real NFC and alarm checks separately.
