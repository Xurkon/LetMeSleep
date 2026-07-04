# Let Me Sleep

Let Me Sleep is a Crimson Desert mod that removes the sleep and wait cooldown gate so the player can rest without being blocked by the in-game timer.

This repository packages the DMM-compatible ASI release of the mod:
- `LETMESLEEP.asi`
- `LETMESLEEP.ini`

## What it does

The mod hooks the game's sleep and wait cooldown check and changes the blocked result so the player can continue using beds and time wrap actions without waiting for the normal cooldown to expire.

In practical terms:
- Beds no longer need the normal cooldown to finish before you can sleep again.
- Waiting/time wrap actions are also unlocked by the same gate.
- The mod is designed for the DMM ASI workflow, so the files live in the mod folder and DMM mounts them for the game.

## For New Mod Users

If you are new to Crimson Desert modding, the easiest path is:
1. Keep the game and DMM installed in the same Windows user profile.
2. Put this repo in your DMM-managed mods folder.
3. In DMM, make sure `LetMeSleep` is enabled as an ASI mod.
4. Launch the game through DMM so the mod is mounted before the game starts.
5. Test a bed interaction in-game.

If something feels wrong:
- First confirm the mod is actually enabled in DMM.
- Then check that only one sleep-related mod is active at a time.
- If the game still behaves like vanilla, remount the mod in DMM and try again.
- If the game hangs on bed interaction, clear any old browser/sequencer sleep patches before blaming the ASI.

## Installation

This repository is meant to be used with DMM.

1. Open DMM.
2. Add or refresh the `LetMeSleep_v1.13` mod folder.
3. Ensure `LETMESLEEP.asi` and `LETMESLEEP.ini` are present in the folder root.
4. Enable the mod as an ASI entry in DMM.
5. Launch Crimson Desert from DMM.

Do not copy the ASI into the game folder manually unless you are debugging DMM itself. This repo is set up to stay mod-side.

## Files

- `LETMESLEEP.asi`: the ASI plugin DMM mounts.
- `LETMESLEEP.ini`: the configuration file read by the ASI.
- `README.md`: usage notes for players and new modders.
- `CHANGELOG.md`: a record of the maintenance work done on this repo.

## Credits

Original mod author: Nosty

Source mod page: https://www.nexusmods.com/crimsondesert/mods/355

This repo preserves and maintains the original work for the current game version and DMM packaging layout.

## Notes

- `mod.json` is intentionally ignored for now.
- The original mod is still credited to Nosty, and this repo exists to keep the ASI release organized for current DMM use.
