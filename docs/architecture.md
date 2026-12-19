# TuLogs architecture

## Accounts and local state

[MainActivity](../app/src/main/java/com/lysanderuy/tulogs/MainActivity.kt) observes the Firebase sign-in state and hosts the Compose navigation graph. Hilt supplies authentication and database dependencies. Feature view models turn repository flows into screen state.

The [repositories](../app/src/main/java/com/lysanderuy/tulogs/data/) switch Room queries when the Firebase user ID changes. Alarms, sleep logs and tag assignments live on the device. Signing in on a different phone does not copy the records there.

The database uses a unique index on the account and tag role. Re-registering a role replaces its row. The index allows both roles to share a tag identifier, so the routine relies on registering distinct tags.

## Three paths for an NFC scan

[NfcTagReader](../app/src/main/java/com/lysanderuy/tulogs/nfc/NfcTagReader.kt) extracts the tag identifier from the Android intent. Matching uses the identifier alone. The app does not need to write a payload to the tag.

| Entry point | Responsibility |
| --- | --- |
| `MainActivity` | Foreground dispatch gives registration priority. Outside registration, a recognized Bedtime tag can start tracking immediately and a Wake tag invokes the shared handler. |
| `NfcDispatchActivity` | Receives Android’s `TAG_DISCOVERED` intent. A Wake match goes straight to the handler. A Bedtime match offers a notification when no session is open. |
| `RingingActivity` | Compares each scan with the account’s Wake tag. A mismatch keeps the ringing screen open and shows feedback. |

The notification’s **Yes** action reaches `BedtimeConfirmReceiver`, which checks again for an open session. Both bedtime paths insert a log and start `ScreenTrackingService`. The service listens for `ACTION_SCREEN_OFF`. A [conditional Room update](../app/src/main/java/com/lysanderuy/tulogs/data/local/SleepLogDao.kt) writes the timestamp only while the field is empty.

## Alarm lifecycle

1. [AlarmRepository](../app/src/main/java/com/lysanderuy/tulogs/data/AlarmRepository.kt) saves the alarm in Room. `AlarmOccurrence` calculates the next local trigger and `AlarmScheduler` calls `AlarmManager.setAlarmClock` with a pending intent keyed by the alarm ID.
2. `AlarmReceiver` looks up that ID for the current account. It schedules the next repeat or disables the one-time alarm before starting `AlarmRingingService`.
3. The foreground service loops the bundled sound and posts a high-priority notification with a full-screen intent for `RingingActivity`. Android controls whether the full-screen view opens.
4. [WakeTagHandler](../app/src/main/java/com/lysanderuy/tulogs/nfc/WakeTagHandler.kt) stops both services. If it closed a session, the repository also cancels later triggers for the current local date and schedules future repeats.

After reboot, `BootReceiver` asks the repository to schedule enabled alarms for the signed-in account. This restores alarm schedules only.

## Schema history

Room follows `1 → 2 → 4 → 5`. Version 2 kept the same schema. Version 4 added alarm scheduling fields. Version 5 added account IDs and changed the tag index. Older rows received empty account IDs, so they do not automatically belong to the next signed-in account.

The [migrations](../app/src/main/java/com/lysanderuy/tulogs/data/local/Migrations.kt) run through [DatabaseModule](../app/src/main/java/com/lysanderuy/tulogs/di/DatabaseModule.kt). The [development guide](development.md) explains how to check the exported schemas.
