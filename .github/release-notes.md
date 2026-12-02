# Onion Kids Mode Parents Plus (beta)

> **Beta: still in bug testing.** Tested only on a **Miyoo Mini Flip** running
> Onion OS. Expect bugs, back up your SD card first, and please report problems
> by opening an issue.

A fork of [Kids Mode](https://github.com/Veuks/onion-kids-mode) (originally by
u/daverad, further developed by Veuks) with extra parental controls. Released
under GPL-3.0. Full details are in the README under "Changes in this fork".

## What's new compared with Kids Mode

- **Daily play time that resets at midnight**, with separate weekday (30 min)
  and weekend (60 min) defaults, editable from the parent menu.
- **Play windows ("bedtime lock")**, editable on the device: weekdays 4 pm-7 pm
  and weekends 8 am-7 pm by default.
- **Bonus time**: "Add play time" works even outside the play hours, does not
  use up the daily allowance, and ends when the added minutes are used.
- **"Unlimited today"** bypass for trips; it ends at midnight.
- **Different lock screens**: "Time's up!" when the daily time is used, and
  "Not play time right now" (with the reopening time) outside the play hours.
- **One PIN** at "Time's up" opens the parent menu directly.
- **Blinking warning** during the last 30 seconds of a game.
- **Rewind** works in games while Kids Mode is locked.
- **Game rentals**: remove a game from Favorites automatically after 1-14 days,
  set from the parent menu.
- The timer is no longer shown at all times.

## Installing

1. Download `Onion-Kids-Mode-Parents-Plus.zip` from this release.
2. Exit Kids Mode through the parent menu before updating.
3. Copy the included `App` and `Media` folders to the root of the SD card and
   merge them with the existing folders.
4. Keep `Saves/KidsMode` and the other `Saves/...Profile` folders. They contain
   settings, playback history and save data.
5. Reboot or refresh the Apps list, then launch **Kids Mode**.

## Known limitations

- Beta software, tested on one device model only.
- The 30-second warning alternates its wording instead of truly flashing.
- Rewind must still be enabled per core in RetroArch.
