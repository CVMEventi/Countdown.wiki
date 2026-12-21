Default port `6566` (UDP). OSC is off by default: enable it under **Settings → Remote → Other protocols**.

The first argument is always the timer ID, as a string (since v1.0.0). Copy it from **Settings → Timers**. Messages with an unknown ID are ignored.

| Description | Address | Arguments |
| --- | --- | --- |
| Start using the time in `SET` | `/start` | `<timer-id>` |
| Set the time in `SET` without starting | `/set` | `<timer-id> <hours> <minutes> <seconds>` |
| Pause | `/pause` | `<timer-id>` |
| Resume | `/resume` | `<timer-id>` |
| Toggle pause/resume. Starts the timer if it is reset | `/toggle-pause` | `<timer-id>` |
| Reset. If the timer was started it clears only the count, otherwise it clears the `SET` time | `/reset` | `<timer-id>` |
| Add to the `SET` time. Use negative values to subtract | `/jog-set` | `<timer-id> <hours> <minutes> <seconds>` |
| Add to the current time while the timer is running. Use negative values to subtract | `/jog-current` | `<timer-id> <hours> <minutes> <seconds>` |
| Stop the end sound (since v1.1.0) | `/stop-sound` | `<timer-id>` |

To start with a specific time, send `/set` and then `/start`. In v1.6.0, `/start` ignores a time sent with it.

Messages and status updates are not available over OSC. Use the [HTTP and WebSocket APIs](HTTP-APIs) instead.
