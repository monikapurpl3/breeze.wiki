# Settings and theming

- **Servers** — add, switch, rename, forget. See [Multiple servers](Multiple-servers).
- **Re-pair** — start the pairing handshake again against the current server.
- **°C / °F** — display only; the wire and the server stay Celsius, and the
  [temperature bar](The-control-screen#the-temperature-bar) computes its geometry
  in Celsius so proportions are identical either way.
- **Language** — the phone's, or one of seven. See [Language](#language).
- **Theme** — light, dark, or follow the system.
- **AMOLED Black** — whenever the dark theme shows, the backgrounds are black
  rather than dark grey, with Material You or a colour of your own alike.
- **Beep on control** — off by default, so a 3 a.m. setpoint change is silent.
  Needs Breeze Core ≥ 3.0.0, where `beep` became an optional control field.
- **Licences** — the open-source licences of every dependency.
- **About** — the version number. Tap it seven times for
  [the Nerd screen](Diagnostics-and-the-Nerd-screen#the-nerd-screen).

<p align="center">
  <img src="https://imlink.salataputarica.hr.eu.org/h/Ym3mzlCZ8IZUHPYIbuySu4ENszsEslCL4Hp9kunk.png" alt="Settings: server, this device, language, theme, AMOLED Black, temperature unit, beep" width="240">
</p>

## Language

Breeze speaks English, Croatian, Serbian (in Cyrillic), Slovenian, French,
Italian and Chinese (Simplified). **Settings → Display → Language** lists each
by its own name, so you can find yours even if the current language is one
you cannot read. **System default** follows the phone, or English when the
phone's language is none of the seven.

- Numbers take the language's decimal separator: **23,5 °C** in Croatian,
  Serbian, Slovenian, French and Italian. That is display only; the server
  is always sent a dot.
- On **Android 13 and newer** the choice is also Android's own per-app
  language (Settings → Apps → Breeze → Language), so the
  [home-screen widget](Home-screen-widgets) and [Android Auto](Android-Auto)
  follow it. On older Android they follow the phone's language.
- The [Nerd screen](Diagnostics-and-the-Nerd-screen#the-nerd-screen) is
  translated too, playfully: Štreber, Штребер, Geek, Secchione, 极客.
- What the server sends stays as it is: unit names, and the technical detail
  of an error, inside a translated sentence.

The translations live in `lib/l10n`, with a glossary of the terms and tone
for each language. Corrections are welcome as an issue or a pull request.

## Theming

**Material You** dynamic colour on Android 12+: the palette comes from your
wallpaper, and the whole app — including the
[home-screen widgets](Home-screen-widgets) — follows it. Older devices get a teal
fallback. To use a colour of your own instead, on any phone, see the Nerd
screen's [Internal tab](Diagnostics-and-the-Nerd-screen#colours).

Light and dark follow the system by default, and the override is remembered.
Each unit's screen is additionally tinted to its **active mode**, so cool and heat
do not look alike at a glance.

<p align="center">
  <img src="https://imlink.salataputarica.hr.eu.org/h/Hc7QtbbgHYFiYRehd9ldenU3L3LgSBLRS5y8A8r0.png" alt="The control screen in the light theme: the bedroom heating to 22°, fan low, both flaps, eco on" width="220">
  <img src="https://imlink.salataputarica.hr.eu.org/h/8avU8kcP8FXRYAVwdw8Y6RMj7JW7bwcZzRXwQRZB.png" alt="The control screen in the dark theme: the living room cooling to 23.5°, fan high, vertical flap, turbo on" width="220">
  <img src="https://imlink.salataputarica.hr.eu.org/h/8rRuAZOUbIoGxxZFC6PmIalKld8Nsncw2wSSyjzn.png" alt="The control screen in AMOLED Black: the back room drying at 24°, fan on auto, horizontal flap, a sleep timer with 1 h 30 min left" width="220">
  <br><sub>Light, dark and AMOLED Black, each room tinted to its mode.</sub>
</p>
