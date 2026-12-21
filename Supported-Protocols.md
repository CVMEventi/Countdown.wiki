All of these are configured in the app under **Settings → Remote**.

## Control

| Protocol | Default | Default port | Since | Use |
| --- | --- | --- | --- | --- |
| [HTTP](HTTP-APIs) | On | `6565` TCP | v0.0.15 | Control timers, send messages, open the browser remote at `/remote` |
| [WebSocket](HTTP-APIs#websocket) | On, with the web server | `6565` TCP | v0.0.15 | Receive live timer updates at `/ws` |
| [OSC](OSC-APIs) | Off | `6566` UDP | v0.0.26 | Control timers |
| Internet remote (WebRTC) | Off | None to open | v1.2.0 | Control or view timers from a browser on another network |

[Bitfocus Companion](https://bitfocus.io/companion) can control Countdown too.

HTTP, WebSocket and OSC have no password: anyone who can reach these ports can use them. The internet remote uses one code for full control and another that is view only.

## Video outputs

| Protocol | Default | Since | Transparency |
| --- | --- | --- | --- |
| NDI | Off | v0.0.21 | Optional, with the **Alpha** setting |
| OMT (Open Media Transport) | Off | v1.0.0 | Always sent |

Every countdown window is its own source, named `Countdown <timer name>-<window id>`. Hidden windows are sent too. Outputs carry video only, no audio.

On Linux, both need the Avahi daemon to be running.

## Timer sources

*Since v1.3.0.* A timer can show the remaining time of the clip a playback system is running, and go back to its own count when the clip ends. Add sources under **Settings → Remote → Timer sources**, then select them for each timer in **Settings → Timers**.

| System | Protocol | Default port | Setup in the other system |
| --- | --- | --- | --- |
| vMix | HTTP | `8088` on the vMix computer | Web Controller enabled |
| Millumin | OSC | `5001` on the Countdown computer | Device manager → OSC → **API feedback**, pointed at Countdown |
| QLab | OSC | `53000` on the QLab computer, replies on `53001` | Settings → Network → **OSC replies** on |
| OSCPoint (PowerPoint) | OSC | `35550` on the Countdown computer | Remote host and port in the OSCPoint ribbon tab, pointed at Countdown |
| GrandShow EE | Central control | `30303` on the GrandShow computer | Settings → Software Settings → **Central Control** on |
| Lumina (since v1.6.0) | OSC | `53100` on the Lumina computer, feedback on `53101` | None |

Give Millumin and OSCPoint sources a different port from Countdown's own OSC port.

## Network discovery

*Since v1.4.0, on by default.* Countdown advertises its services over Bonjour/mDNS while they are running, as `Countdown (<computer name>)`.

| Service type | Advertised when |
| --- | --- |
| `_countdown._tcp` | The web server is running |
| `_http._tcp` | The web server is running |
| `_osc._udp` | OSC is running |
