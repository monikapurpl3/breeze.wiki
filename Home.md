# Breeze

A native **Flutter (Android)** client for a
[**Breeze Core**](https://github.com/monikapurpl3/breeze-core) server —
self-hosted control for Midea air conditioners, over your own LAN, with no cloud
in the path.

Branding is deliberately generic: on first launch it asks for a server address
and an access key, and reveals nothing about the backend.

<p align="center">
  <img src="https://imlink.salataputarica.hr.eu.org/h/8avU8kcP8FXRYAVwdw8Y6RMj7JW7bwcZzRXwQRZB.png" alt="The control screen in the dark theme: the living room cooling to 23.5°, fan high, vertical flap, turbo on" width="170">
  <img src="https://imlink.salataputarica.hr.eu.org/h/Hc7QtbbgHYFiYRehd9ldenU3L3LgSBLRS5y8A8r0.png" alt="The control screen in the light theme: the bedroom heating to 22°, fan low, both flaps, eco on" width="170">
  <img src="https://imlink.salataputarica.hr.eu.org/h/8rRuAZOUbIoGxxZFC6PmIalKld8Nsncw2wSSyjzn.png" alt="The control screen in AMOLED Black: the back room drying at 24°, fan on auto, horizontal flap, a sleep timer with 1 h 30 min left" width="170">
  <img src="https://imlink.salataputarica.hr.eu.org/h/yCUmaKqTJvi8Scsl9DPegu3BY8tpcdotPu4Dzldg.png" alt="The timer sheet: turn the unit off later, or on at a set day and time" width="170">
  <img src="https://imlink.salataputarica.hr.eu.org/h/Ym3mzlCZ8IZUHPYIbuySu4ENszsEslCL4Hp9kunk.png" alt="Settings: server, this device, language, theme, AMOLED Black, temperature unit, beep" width="170">
</p>

## It needs a server

Breeze is a client. Somebody has to run
[Breeze Core](https://github.com/monikapurpl3/breeze-core) on your network — a
Pi, a NAS, an old laptop is plenty. Its
[wiki](https://github.com/monikapurpl3/breeze-core/wiki) covers that side.

Control, pairing and diagnostics work against **any** server version.
**Breeze Core ≥ 3.0.0** unlocks the full experience — Ed25519 request signing,
live SSE updates, network scan-to-add, per-command beep — and older servers still
work, falling back to bearer-token auth and manual add. The Programs screen needs
the server's scheduler; the Nerd screen needs ≥ 3.0.5.

## Where to go

| If you want to… | Read |
|---|---|
| build and install it | [Installing it](Installing-Breeze) |
| know what the main screen does | [The control screen](The-control-screen) |
| control a unit without opening the app | [Home-screen widgets](Home-screen-widgets) · [Android Auto](Android-Auto) |
| set up schedules and curves | [Programs](Programs) |
| work out why something misbehaves | [Diagnostics and the Nerd screen](Diagnostics-and-the-Nerd-screen) |
| use more than one server | [Multiple servers](Multiple-servers) |
| know how credentials are held | [Security](Security) |
| work on the app | [Architecture](Architecture) · [Building and releasing](Building-and-releasing) |
| see what each release changed | [Version history](Version-history) |
| try it on an iPhone (untested) | [iOS](iOS) |

## What it gives you

- **One unit per screen, swipe to switch.** Each unit fills the screen, tinted to
  its active mode. No menus to dig through, no dashboard to configure.
- **It reacts immediately.** Every control is optimistic with haptic feedback, and
  the server pushes state over SSE — so the screen is right without waiting on a
  poll or a cloud round-trip.
- **Control without opening it at all** — home-screen widgets and an Android Auto
  screen that is one big power button.
- **Schedules that do not need your phone.** Favourites, schedules and temperature
  curves live on the server and fire with the phone off.
- **Two permissions, total:** internet and vibrate. No location, no contacts, no
  ads, no analytics, nothing to opt out of.
- **It is quiet.** Beep is off unless you turn it on.
- **Material You**, light/dark, °C/°F, and a real diagnostics screen.

The full comparison with the vendor app, including what you give up:
[Compared to NetHome Plus](Compared-to-NetHome-Plus).

## Licence

[AGPL-3.0](https://github.com/monikapurpl3/breeze/blob/main/LICENSE), the same as
the server. All dependencies are permissive (Flutter, `http`,
`flutter_secure_storage` BSD-3; `dynamic_color` Apache-2.0), which AGPL-3.0
permits.
