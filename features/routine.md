# Scheduled routines

Source: <https://nanamoserver.github.io/sparrow-wiki/features/routine>

Module `routine` · Configuration `features/routine/`

Run announcements, console commands and other actions automatically, either at fixed times or at intervals. The actions and extra conditions are written as CraftEngine functions and conditions.

The module is on by default. Set `routine: false` in `modules.yml` to turn off all routines.

## Command and permission reference

All three commands share the permission `sparrow.command.admin.routine`.

| Command | Purpose |
| - | - |
| `/spr routine list` | List every routine on this server with its next check time. Routines that are switched off show as "Disabled". |
| `/spr routine run <name>` | Run a routine's actions once, right now. Also works for disabled routines. |
| `/spr routine reload` | Read all routine files again. |

## Create your first routine

Each `.yml` file in `features/routine/` is one routine, named after the file without `.yml`. Names cannot contain spaces or `@`. Files in subfolders are not read.

The first start creates a commented `example.yml`, which is disabled. To add your own:

1. Create `evening.yml` in the folder with this content.

   ```yaml
   enabled: true

   triggers:
     - at: '20:00'

   functions:
     - type: message
       target: all
       messages:
         - '<gold>Good evening! Tonight''s event has started.'
   ```

2. Run `/spr routine reload`.

3. Run `/spr routine list` to check the next check time.

4. Run `/spr routine run evening` to see the result. This is a real run, so every online player gets the message.

| Setting | Description |
| - | - |
| `enabled` | Whether the routine runs automatically. Defaults to `true`. |
| `triggers` | When to run. At least one rule. Each rule uses either `at` or `interval`, with optional `conditions`. |
| `functions` | What to run. At least one entry, run in order. All rules share this list. |

## Fixed times: at

`at` uses the server's system time zone. There are two forms:

- `hour:minute` or `hour:minute:second` runs every day. Seconds default to 0.
- `month day weekday hour:minute` or `month day weekday hour:minute:second` runs only on matching dates.

| Field | Values |
| - | - |
| Month | `1` to `12` |
| Day | `1` to `31`, or `L` for the last day of the month |
| Weekday | `1` to `7`, where Monday is `1` and Sunday is `7` |
| Hour | `0` to `23` |
| Minute, second | `0` to `59` |

Every field accepts these symbols:

| Symbol | Meaning | Example |
| - | - | - |
| `*` | Any value | `*:00` every hour on the hour |
| `,` | Several values | `12,20:00` every day at 12:00 and 20:00 |
| `-` | A range | `* * 1-5 09:30` Monday to Friday at 9:30 |
| `/` | A step, after `*` or a range | `*:*/15` at minutes 0, 15, 30 and 45 of every hour |

More examples:

| Value | Runs |
| - | - |
| `* * 6,7 20:00` | Saturdays and Sundays at 20:00 |
| `* 1 * 00:00` | Midnight on the 1st of each month |
| `* L * 23:59:59` | The last second of each month |
| `12 25 * 00:00` | Midnight on December 25 |

Month, day and weekday must all match. For example, `* 1 1 08:00` only runs when the 1st falls on a Monday. Dates that a month does not have are skipped, so a routine for the 31st does not run in April.

Put quotes around `at` values. Without them, a value starting with `*` makes the file unreadable.

## Fixed or random intervals: interval

| Value | Meaning |
| - | - |
| `30m` | Every 30 minutes |
| `1h30m` | Every hour and a half, same as `1.5h` |
| `15m~30m` | A random time between 15 and 30 minutes, picked again each round |

The units are `y`, `mo`, `w`, `d`, `h`, `m`, `s` and `ms`. `mo` counts as 30 days and `y` as 365 days. An interval cannot be shorter than 1 second.

Intervals start counting when the routine loads, so nothing runs right after startup. Restarting the server, `/spr reload` and `/spr routine reload` all start the count again. If your server restarts every day, a `24h` interval may never be reached; use `at` instead.

## Extra conditions

Add `conditions` to a rule to require more than the right time. All of them must pass. Otherwise this run is skipped and the rule waits for its next time.

```yaml
triggers:
  # Always runs at 20:00
  - at: '20:00'
  # Has a 50% chance to run every 30 minutes
  - interval: '30m'
    conditions:
      - type: random
        value: 0.5
```

Conditions only affect the rule they are written in. When several rules are due at the same moment, they are checked from top to bottom and the routine runs at most once.

See the [CraftEngine condition reference](https://xiao-momi.github.io/craft-engine-wiki/reference/conditions/) for every condition type.

## Actions

See the [CraftEngine function reference](https://xiao-momi.github.io/craft-engine-wiki/reference/functions/) for every function type. A routine is not triggered by a player, so keep the following in mind:

- Functions aimed at players, such as `message`, `title` and `actionbar`, need `target: all` to reach everyone online on this server. Without it, nobody receives them.
- `command` runs as the console by default.
- Conditions and functions that depend on a player, block or item, such as checking the held item, are not suited to direct use in routines.

### Variables

Conditions and functions can use these variables:

| Variable | Value |
| - | - |
| `<var:routine.id>` | Routine name |
| `<var:routine.trigger>` | What started the run: `at`, `interval`, or `manual` for a manual run |
| `<var:routine.index>` | Position of the rule that started the run, from 1; 0 for a manual run |
| `<var:routine.count>` | Number of this automatic run, from 1; a manual run shows the next number |

The run count is not saved and starts from 1 again after a restart or reload. Runs skipped by a rule's conditions are not counted.

## Manual runs

`/spr routine run` ignores the time rules and their `conditions` and goes straight to `functions`. Conditions on the functions themselves still apply. A manual run does not change the next run time or the run count.

Commands, rewards and backups take effect for real, so check the content before testing.

## Reloading and errors

- If any routine file has an error, the whole reload is rejected and the existing routines keep running. `/spr routine reload` names the file and the setting at fault.
- If an error is found while the server starts, no routines run. Fix the file named in the console, then run `/spr routine reload`.
- If a routine fails while running, the error is printed to the console and the rest of that run is skipped. The next run goes ahead as planned.
- Runs missed while the server was offline are not made up.
- After deleting a routine file or setting `enabled: false`, reload to stop the routine.

## Multiple servers

Each backend only runs the routines in its own folder. Put a routine that sends network-wide announcements with `broadcast` on one backend only, or players will see the same announcement several times.

## Configuration examples

### Network announcement

```yaml
triggers:
  - at: '* * 6,7 19:50'

functions:
  - type: command
    command: 'sparrow broadcast <gold>The weekend event starts in ten minutes!'
```

### Random tips

Every 10 to 20 minutes, send one of three tips to the players on this server. The same tip can come up twice in a row. When adding tips, raise the upper limit of `1~3` to the total and continue the numbering.

```yaml
triggers:
  - interval: '10m~20m'

functions:
  - type: set_variable
    name: tip
    value_type: int
    number: '1~3'
  - type: when
    source: '<var:tip>'
    cases:
      - when: '1'
        functions:
          - type: message
            target: all
            messages:
              - '<gray>Use <yellow>/home <gray>to return home.'
      - when: '2'
        functions:
          - type: message
            target: all
            messages:
              - '<gray>Use <yellow>/tpa <gray>to ask to teleport to a friend.'
      - when: '3'
        functions:
          - type: message
            target: all
            messages:
              - '<gray>Use <yellow>/back <gray>to return to where you teleported from.'
```

### Save the world every hour

```yaml
triggers:
  - at: '*:00'

functions:
  - type: command
    command: 'save-all'
```
