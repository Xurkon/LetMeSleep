# Changelog

## 1.14 - DMM ASI package for 1.13

- Repackaged the mod as a DMM-friendly ASI release inside the mod folder.
- Added `LETMESLEEP.ini` alongside the ASI so the mod can be configured without touching game files.
- Retained full credit to the original author, Nosty.
- Updated the build to work on the installed Visual Studio toolchain (`v143`) so the ASI can be rebuilt locally.
- Added diagnostic logging to help verify which sleep gate calls are being hit during in-game testing.
- Wildcarded the changing byte in the `CheckCanTimeWrapCore` AOB so the hook still matches the 1.13 executable.
- Removed the old sequencer/browser patch from the shipped package after it was causing the standing freeze on bed interaction.

## 1.1 STABLE - upstream ASI release

- Switched from the original 1.0.0 signature to the more flexible 1.1 hook pattern.
- Kept the core policy of promoting a blocked sleep result to an allowed one.

## 1.0.0 - upstream initial release

- First public ASI release of LET ME SLEEP.
- Hooked the sleep/wait cooldown helper and bypassed the gate when the game returned a blocked result.
