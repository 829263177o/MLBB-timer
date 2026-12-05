# MLBB Spell Timer

Tracks enemy battle spell and item cooldowns by role: EXP, Mid, Roam, JG, Gold.

## Run

Open `mlbb-spell-timer.html` in a desktop browser. It works offline.

## Use

**1. Setup**
- JG is preset to Retribution.
- Type four spell keys, in order: EXP, Mid, Roam, Gold.
- `Shift` + `1`–`5`: cooldown emblem on/off for that role.
- `Space`: start match mode.

**2. Match**

| Input | Result |
|---|---|
| `2` `F` | Mid used Flicker |
| `2` `2` | Mid used their set spell |
| `R` or `4` `R` | JG used Retribution |
| `3` `Z` | Roam's Immortality triggered |
| `←` / `→` | Move the selected role |
| `Shift` + `1`–`5` | Add one emblem stack |
| `Esc` | Cancel the selection |
| `` ` `` | Undo |
| `/` | New match |

The match clock starts on the first spell or item logged. On-screen keys are clickable.

## Keys

| Row | Keys |
|---|---|
| Top | `Q` Purify, `W` Revitalize, `E` Execute, `R` Retribution, `T` Petrify |
| Home | `A` Aegis, `S` Sprint, `D` Flameshot, `F` Flicker, `G` Inspire |
| Bottom | `Z` Immortality, `X` Wind of Nature, `C` Winter Crown, `V` Vengeance, `B` Arrival |

Winter Crown was formerly Winter Truncheon.

## Cooldowns

- Edit cooldowns and the emblem percentage under the key map.
- The emblem defaults to 12%, plus 1% per stack (max 8). It does not apply to Immortality.
- Changes apply from the next use, not to running timers.
- Defaults may change with game patches, so check them against your game.

## Limitation

Keys register only while the timer window is focused.
