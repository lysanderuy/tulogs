# TuLogs

TuLogs is an Android alarm clock and sleep log for people who can switch off an alarm without getting out of bed. Keep one NFC tag by the bed and another across the room. Tap the first at bedtime. In the morning, the trip to the second tag both silences the alarm and records when you got up.

<table>
  <tr>
    <td align="center" valign="top" width="33%">
      <img src="docs/screenshots/home.png" alt="Home showing the 08:00 alarm and the previous night’s sleep log"><br>
      <em>Home</em>
    </td>
    <td align="center" valign="top" width="33%">
      <img src="docs/screenshots/alarms.png" alt="Recurring alarms with separate schedules for weekdays and weekends"><br>
      <em>Alarms</em>
    </td>
    <td align="center" valign="top" width="33%">
      <img src="docs/screenshots/week.png" alt="Week showing an average session of 7 hours 34 minutes and a 14-minute average time to first screen-off"><br>
      <em>Week</em>
    </td>
  </tr>
</table>

These Compose previews use sample sleep records and alarms.

## Product overview

| Feature | How it works |
| --- | --- |
| **Home** | Check the next alarm, see whether bedtime is logged and review the last completed night. |
| **Alarms** | Set a one-time alarm for a date or repeat it on selected weekdays. The alarm plays on a loop and prompts you to tap the Wake tag. |
| **Tags** | Register or replace the Bedtime and Wake tags by scanning them with the phone. |
| **Early wake-up** | Close a sleep session with the Wake tag to skip any alarms still due later that day. Repeating alarms keep their future schedule. |
| **Week** | Compare seven days of bedtime and wake times. See each night’s session length and estimated time to fall asleep, with a separate average for each measure. |

## Tech stack

| Layer | Technology |
| --- | --- |
| Android app | Kotlin, Jetpack Compose, Material 3, Navigation Compose |
| State and dependencies | ViewModel, Kotlin coroutines and Flow, Hilt |
| Accounts and storage | Firebase Authentication, Room |
| Device integration | Android NFC, AlarmManager, foreground services, notifications, MediaPlayer |
| Testing | JUnit, AndroidX Test, Room migration testing |

## Project structure

```text
app/
├── src/main/java/com/lysanderuy/tulogs/
│   ├── MainActivity.kt       Navigation, sign-in and foreground scans
│   ├── TuLogsApplication.kt  Hilt application entry point
│   ├── alarm/                Scheduling, ringing and screen-off tracking
│   ├── nfc/                  Tag identification, bedtime confirmation and wake handling
│   ├── data/                 Repositories and local Room database
│   ├── di/                   Firebase and Room bindings
│   ├── ui/                   Compose screens, view models and theme
│   └── util/                 Time and duration formatting
├── src/test/                 Local JVM tests
├── src/androidTest/          Device tests and migration checks
└── schemas/                  Exported Room schemas
```

## How a night is logged

A Bedtime scan in the open app starts a session immediately. When Android delivers the scan in the background, TuLogs asks for confirmation first. The [tracking service](app/src/main/java/com/lysanderuy/tulogs/alarm/ScreenTrackingService.kt) records the first time the screen switches off after bedtime.

The [Wake tag handler](app/src/main/java/com/lysanderuy/tulogs/nfc/WakeTagHandler.kt) stops the alarm and closes any open session. Session length runs from bedtime to the Wake scan. Time to first screen-off is a separate estimate of how long it took to fall asleep.

Firebase handles sign-in. Alarms, tag assignments and sleep logs stay in the phone’s Room database, grouped by account.

## Documentation

The [documentation index](docs/README.md) covers the product brief, requirements and visual design. See [architecture](docs/architecture.md) for scan handling and scheduling, or [development](docs/development.md) for Android setup and device checks.
