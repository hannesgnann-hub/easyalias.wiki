# Timed Automations

Timed Automations run an existing automation on a schedule.

They are available in the direct macOS, Windows, and Linux editions, and in the TUI. The sandboxed Mac App Store edition does not include timed automations.

## Trigger Types

Open the clock icon on an automation card and choose:

- **Time:** fixed `HH:MM`.
- **Sunrise:** that day's sunrise for a selected region.
- **Sunset:** that day's sunset for a selected region.

You can optionally restrict schedules to specific weekdays. If no weekdays are selected, the schedule runs every day.

## Native Schedulers

EasyAlias uses the operating system scheduler:

| Platform | Scheduler |
| --- | --- |
| macOS | `launchd` agents |
| Linux | systemd user timers |
| Windows | Task Scheduler |

Clock-time schedules get exact native jobs. Sunrise and sunset schedules use a shared periodic checker because the event time changes every day.

## Sunrise and Sunset Regions

Sunrise/sunset uses an approximate region selected from a dropdown, such as:

- US Pacific
- US Eastern
- UK & Ireland
- EU Central (Berlin)
- East Asia
- South Asia
- Australia

The selected region is stored in:

```text
~/.easyalias/sun-location.json
```

## Run History

Timed automation entries store the latest run outcome:

- last run time
- last run status
- last run output
- last triggered date

The desktop app shows the latest result on the automation card and schedule modal.

## Platform Notes

macOS launch agents run while you are logged in and the Mac is awake. A job missed while the Mac sleeps may run after wake.

Linux systemd user timers run inside the user session. To allow runs without an active login session, enable lingering:

```bash
loginctl enable-linger $USER
```

Windows uses Task Scheduler tasks named for EasyAlias timed automations.
