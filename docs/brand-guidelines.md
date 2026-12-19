# TuLogs brand guidelines

## A screen for nighttime

Home leads with a short status such as “Alarm set for 07:00.” or “Tapped in at 23:00.” The time takes the stronger weight. Last night’s facts sit below the current state, separated by fine lines. On Week, the average leads and the seven daily bars share a baseline. An outlined mark represents a missing duration.

## Color and type

The Compose [theme](../app/src/main/java/com/lysanderuy/tulogs/ui/theme/) defines the palette and type styles.

| Role | Treatment |
| --- | --- |
| Background and surfaces | Ink950 `#0A0E17` behind Ink800 `#1B2233` rows, with Ink700 `#2A3348` dividers |
| Text | Paper50 `#F6F3EC` for primary text and Mist400 `#98A0B5` for supporting details |
| Action and confirmation | Amber500 `#E4A855` for registration actions, saved tags and completed bars |
| Scanning | Periwinkle400 `#8991E0` for the active tag border, pulse and cancel action |
| Incorrect scan | Error500 `#D9695F` with a written prompt to retry |

Outfit carries headlines and time values. Plus Jakarta Sans carries supporting text and navigation. IBM Plex Mono marks short labels such as dates and tag roles.

## Interaction and wording

**Bedtime** and **Wake** are the two tag roles. Use “tap” for the physical action and “scan” for registration. On the Tags screen, pair the status dot with words that distinguish waiting, saving and success. During ringing, keep the recovery action visible after a wrong scan.

Week uses a dash for a missing session duration. The “Fell asleep in” line appears only when the phone recorded a first screen-off time. The weekly estimate follows the same rule and appears when at least one night has a reading.
