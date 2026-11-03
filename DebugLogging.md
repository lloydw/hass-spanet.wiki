# SpaNET Component Debugging

To turn on debug logging for the SpaNET component, edit your Home Assistant `configuration.yaml` file.

If you already have a `logger:` section, add the `custom_components.spanet` line to its `logs:` list. If not, add the whole block:

```yaml
logger:
  default: error # or whichever level you prefer
  logs:
    custom_components.spanet: debug
    # ... any other components you already log ...
```

Restart Home Assistant. You'll now see much more detailed log entries, like these:

```
2026-11-03 02:46:11.953 DEBUG (MainThread) [custom_components.spanet.coordinator] Update Dashboard { ... data ... }
2026-11-03 02:46:12.098 DEBUG (MainThread) [custom_components.spanet.coordinator] Update Pumps { ... data ... }
2026-11-03 02:46:12.333 DEBUG (MainThread) [custom_components.spanet.coordinator] Update Timers [ ... data ... ]
2026-11-03 02:46:12.427 DEBUG (MainThread) [custom_components.spanet.coordinator] Update Lights { ... data ... }
2026-11-03 02:46:12.533 DEBUG (MainThread) [custom_components.spanet.coordinator] Update Filtration { ... data ... }
2026-11-03 02:46:12.650 DEBUG (MainThread) [custom_components.spanet.coordinator] Update Settings { ... data ... }
2026-11-03 02:46:12.651 DEBUG (MainThread) [custom_components.spanet.coordinator] Finished fetching Spa data in 1.000 seconds (success: True)
```

Each section updates on its own timer, so you won't see every line on every refresh.

## What to send

When asking for help, send the log line for the area you're having trouble with. For example:

- **Pump issue:** send the `Update Pumps` line.
- **Settings issue:** send the `Update Settings` line.

Before sending, check the line for anything personal, such as your email address or spa serial number, and replace it with `REDACTED`.

When you're done, remove the `custom_components.spanet: debug` line and restart. Debug logging makes your log grow quickly.