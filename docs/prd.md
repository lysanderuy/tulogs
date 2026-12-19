# TuLogs product requirements

## Accounts and tags

People sign up or sign in with email and password. **Settings** offers sign-out. The signed-in account determines which local alarms, tags and sleep history appear.

On **Tags**, choose **Register** or **Re-scan** for Bedtime or Wake. The next scan saves that tag for the selected role, replacing the previous assignment. **Cancel** leaves the assignment unchanged. Use two distinct tags so the phone can tell the actions apart.

## Bedtime and wake-up

| Event | Expected result |
| --- | --- |
| Scan Bedtime in the open app outside registration | Start a session and show the bedtime on Home. |
| Android delivers a Bedtime scan while the app is in the background | Show **Ready for bed?** Choosing **Yes** starts the session at confirmation time. **Not now** leaves the log unchanged. |
| Scan Bedtime again during a session | Keep the original start time. |
| Turn off the screen during the session | Record the first screen-off time. Later screen changes leave it intact. |
| An alarm rings | Play the alarm sound and prompt for the Wake tag. A wrong tag shows an error and the sound continues. |
| Scan Wake during a session | Record the wake time, stop tracking, silence any ringing alarm and skip alarms due later today. |
| Scan Wake without a session | Silence any ringing alarm. Leave later alarms scheduled and create no sleep entry. |

## Alarms

An alarm has a time, an optional label and either a single date or a set of weekdays. People can edit, disable or delete it. A one-time alarm saved or re-enabled with a past time moves forward by whole days until its time is in the future.

When an alarm fires or gets skipped for today, TuLogs disables a one-time alarm and moves a repeating alarm to its next selected day. Skipping later alarms depends on closing a session, even when an alarm has already sounded.

## Reading the log

**Home** shows the active bedtime, next enabled alarm and latest completed session when available. **Week** covers today and the six preceding local dates. Each session belongs to the date it started, even if it ended the next morning.

For multiple sessions on one date, an open session takes priority. Otherwise the longest completed session wins. Earlier bedtime breaks ties. Only the selected session contributes to each average.

- Session duration is wake time minus bedtime. Only completed entries count.
- Estimated time to fall asleep is first screen-off minus bedtime. Entries with a screen-off time count even if still open.
- Missing readings stay out of their respective averages.

For example, a completed night with a 10-minute estimate and an open session with a 14-minute estimate give a 12-minute average. Only the completed night counts toward average session length. The night count beside that average refers to completed sessions.

See [device checks](development.md#device-checks) to exercise these flows.
