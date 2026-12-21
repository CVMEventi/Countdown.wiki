Default port `6565`. The web server is on by default and can be configured under **Settings → Remote → Web server**.

All commands are `GET` requests. The paths below need v1.0.0 or later. For older versions, see [Paths without a timer ID](#paths-without-a-timer-id).

## Timer ID

Copy it from **Settings → Timers**, or read it from `/timers`. An unknown ID returns `404`.

## Commands

| Description | URL |
| --- | --- |
| List all timers and their settings, as JSON keyed by timer ID | `/timers` |
| Start using the time in `SET` | `/timer/<timer-id>/start` |
| Set the time and start | `/timer/<timer-id>/start/<hours>/<minutes>/<seconds>` |
| Set the time in `SET` without starting | `/timer/<timer-id>/set/<hours>/<minutes>/<seconds>` |
| Pause | `/timer/<timer-id>/pause` |
| Resume | `/timer/<timer-id>/resume` |
| Toggle pause/resume. Starts the timer if it is reset | `/timer/<timer-id>/toggle-pause` |
| Reset. If the timer was started it clears only the count, otherwise it clears the `SET` time | `/timer/<timer-id>/reset` |
| Add to the `SET` time. Use negative values to subtract | `/timer/<timer-id>/jog-set/<hours>/<minutes>/<seconds>` |
| Add to the current time while the timer is running. Use negative values to subtract | `/timer/<timer-id>/jog-current/<hours>/<minutes>/<seconds>` |
| Show a message. It must be URL encoded | `/timer/<timer-id>/message/<message>` |
| Delete the message | `/timer/<timer-id>/message` |
| Stop the end sound (since v1.1.0) | `/timer/<timer-id>/stop-sound` |

Hours, minutes and seconds are all required when a path includes them.

### Examples

```bash
# start a 10 minute countdown
curl http://localhost:6565/timer/<timer-id>/start/0/10/0

# take 30 seconds off the running timer
curl http://localhost:6565/timer/<timer-id>/jog-current/0/0/-30

# show "Please wrap up"
curl http://localhost:6565/timer/<timer-id>/message/Please%20wrap%20up
```

## Paths without a timer ID

The same commands work without `/timer/<timer-id>`, for example `/start/0/10/0`. They control the first timer, in order of ID. They are kept for older integrations and do not include `stop-sound`.

## WebSocket

Connect to `ws://<address>:6565/ws` to receive updates. The connection only sends updates: use the HTTP commands to control timers.

Every frame is JSON with a `type` and an `update`:

```json
{ "type": "message", "update": { "timerId": "<timer-id>", "message": "Please wrap up" } }
```

| Type | Sent | `update` |
| --- | --- | --- |
| `snapshot` (since v1.2.0) | Once, on connection | `timers`, `timerEngine` and `messages`, each keyed by timer ID, and `playingTimerIds` |
| `timerEngine` | When a timer changes, and every second while it runs | State of one timer, see below |
| `message` | When a message changes | `timerId`, `message`. An empty or missing `message` means it was deleted |
| `config` | When the settings change | All timers, as in `/timers` |
| `audio` | When an end sound starts | `timerId` |
| `audioStop` | When an end sound is stopped | `timerId` |
| `audioState` | On connection, and when the sounds playing change | `playingTimerIds` |

Ignore types you do not know, as new ones may be added.

### `timerEngine` fields

| Field | Description |
| --- | --- |
| `timerId` | Timer the update is about |
| `state` | `Not Running`, `Running`, `Paused`, `Expiring` or `Expired` |
| `setTime` | Time in `SET`, in seconds |
| `currentTime` | Current time in seconds, negative after zero |
| `timeSetOnCurrentTimer` | Time the current countdown started from, in seconds |
| `timerEndsAt` | When the countdown ends, as `HH:mm` in the computer's time zone. Empty if it is not counting down |
| `timerEndsAtEpochMs` | The same moment, in milliseconds since 1970, or `null` |

`setTime`, `currentTime` and `timeSetOnCurrentTimer` also come as text, without a sign, by adding a suffix to the name:

| Suffix | Format |
| --- | --- |
| `Hms` | `HH:mm:ss` |
| `Ms` | `mm:ss` |
| `H`, `M`, `S` | Hours, minutes or seconds, two digits |

`state` is `Expiring` when a color threshold set on any window of the timer is active.

When a [timer source](Supported-Protocols#timer-sources) is driving the timer, `state`, `currentTime`, `timeSetOnCurrentTimer` and `timerEndsAt` describe the clip, and these fields are useful:

| Field | Description |
| --- | --- |
| `source` | Name of the source, or `null` if none is active |
| `sourceTitle` | Title of the clip |
| `sourceMedia` | More details about the clip, depending on the system |
| `timerState` | State of the timer's own count |
| `timerCurrentTime` | The timer's own current time, in seconds |
| `ownEndsAt` | When the timer's own count ends, as `HH:mm` |
