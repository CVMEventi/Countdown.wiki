Compatible with v0.0.15 and later.

Default port `6566`

| Description | Method | URL |
| --- | --- | --- |
| Start command. All parameters are optional, if called as `/start` it will start using the time set on UI | GET | `/set <timer-id> <hours> <minutes> <seconds>` |
| Set the time on `SET` | GET | `/start <timer-id> <hours> <minutes> <seconds>` |
| Pause command | GET | `/pause <timer-id>` |
| Resume command | GET | `/resume <timer-id>` |
| Toggle pause/resume command | GET | `/toggle-pause <timer-id>` |
| Reset command. If the timer is going it will reset only the time, if the timer is stopped it will reset the set time. | GET | `/reset <timer-id>` |
| Jog SET time command. Increment or decrement SET time (use negative values to decrement) | GET | `/jog-set <timer-id> <hours> <minutes> <seconds>` |
| Jog CURRENT time command. Increment or decrement CURRENT time (use negative values to decrement) | GET | `/jog-current <timer-id> <hours> <minutes> <seconds>` |
| WebSocket endpoint. You can receive update events of status. See below for explanation | WS | `/ws` |