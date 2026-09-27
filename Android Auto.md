# Android Auto

A deliberately tiny car surface, built with the **Android for Cars App Library**
(native Kotlin, in the same APK): **one AC per screen, and nothing on it but a
huge power button**, with the unit's name in the header above it. Big **▲ / ▼**
actions step between units, wrapping around.

Everything else — temperature, mode, fan, programs — stays on the phone, on
purpose: you should be able to hit this without reading it.

The button is colour-coded (**green running, red stopped**) and labelled **ON** /
**OFF**, or *Not reachable* if the unit is offline. Taps respond immediately: the
state flips optimistically while the command flies, and reconciles when the real
state lands.

## How it authenticates

It does not, itself. The car screen reads the same cached unit list and state the
[home-screen widgets](Home-screen-widgets) use, and fires the same headless
background callback to control a unit — so it reuses the phone's Ed25519 signing
and Keystore-held credentials rather than shipping a second API client and a copy
of the crypto into the car process.

Consequence: **open the phone app once** after installing, so there is something
cached to show.

## In a real car: only from Google Play

**Android Auto in a real car lists a Car App Library app only if it was installed
from a trusted source — Google Play.** Google's
[testing guide](https://developer.android.com/training/cars/testing) says so
directly: to test in real vehicles, "you must install it from a trusted source
such as Google Play", and Auto's *Unknown sources* setting "doesn't apply to apps
built using the Android for Cars App Library". Breeze's car surface is one of
those, so a sideloaded APK — from the releases page, the package host or `adb
install` — installs, runs on the phone, shows up in the Desktop Head Unit, and is
simply not in the car's launcher.

The refusal is logged, if you know where to look:

```
W CAR.VALIDATOR: Package DENIED; failed all other checks [app.breeze.breeze]
```

**Nothing in the app can change this**, and neither can adb: recording Play as
the installer (`adb install -i com.android.vending`) is still refused — tested on
Android 16, where the system also records who actually started the install, and
adb cannot set that. The way that works is Google's own:

1. Register a **Google Play Console** account (a one-time fee).
2. Create the app with the package name `app.breeze.breeze`. Under **Play App
   Signing**, choose to use the **existing** signing key and upload the release
   key, so Play's builds are signed exactly like the releases here — switching an
   installed Breeze over to the Play install then keeps its pairing and data.
3. Upload an app bundle (`flutter build appbundle`) to the **internal testing**
   track, add your Google account as a tester, open the opt-in link, and install
   from Play. Internal testing is not reviewed.
4. **Keep that phone on Play updates.** Updating it from a sideloaded APK records
   the sideload as the installer again, and the car stops listing Breeze.

Everywhere except a car, the sideloaded APK is the same app and works the same.

## In the Desktop Head Unit

The [Desktop Head Unit](https://developer.android.com/training/cars/testing/dhu)
lists a sideloaded build — that is what it is for:

1. In **Android Auto** settings on the phone, tap *Version* about ten times to
   unlock **Developer settings**.
2. In the ⋮ menu → **Developer settings**, choose **Start head unit server**.
3. `adb forward tcp:5277 tcp:5277`, then run `desktop-head-unit`. Breeze appears
   in the launcher, and Auto posts a "new app" notification the first time it sees
   it.

## Testing the real-car rules without a car

The DHU gets its leniency by identifying itself as *Google Desktop Head Unit*.
It reads that identity from an `[identity]` section in its config, so giving it
any other make and model makes Android Auto treat it like a real car —
including refusing a sideloaded Breeze:

```ini
[identity]
make = Example
model = Car
year = 2020
```

```bash
desktop-head-unit -c headunit-car.ini
adb shell setprop log.tag.CAR.VALIDATOR VERBOSE   # until the phone reboots
adb logcat -s CAR.VALIDATOR
```

The verbose log starts with the identity the phone saw
(`preCacheProjectionApps starting CI=Example,Car,…`) and then each refusal. If
Breeze is listed with a car identity, it will be listed in a car; if it is not,
the line above says why. This is the check to run before a drive, not after one.

## The gotcha that cost a whole evening

The service declares two categories: `androidx.car.app.category.IOT` — the
semantically correct home for "control a device at my house", and what Google's
own IoT guide pairs with the `GridTemplate` used here — and `POI`.

Two things went wrong in sequence, and neither said anything in any log:

1. **IOT alone is not enough.** It is an Android *Automotive OS* category; Android
   Auto (phone projection) does not list an app that only declares it. Nothing on
   the phone side could have helped — enabling *Unknown sources* was irrelevant.
   `POI` is the only Auto-supported templated category that permits these
   templates without the navigation-template permission, so 2.1.2 added it.
2. **Declaring them as two separate `<intent-filter>` blocks still failed.**
   Through 2.2.0 the app remained invisible in the Desktop Head Unit's launcher
   on a phone with developer mode *and* unknown sources enabled. Two filters resolve perfectly
   well in `PackageManager` — both category queries return the service — but the
   host reads the categories off the first `ResolveInfo` it gets and sees only one
   of them. **One filter carrying both categories** (2.2.1) and Auto picked it up
   immediately.

If you are writing a car app and it is invisible with no error anywhere, check
that first.

POI is a stretch semantically: it is the pragmatic answer for the DHU and for
Play's internal testing track, which is not reviewed, but a reviewed Play release
would be rejected for it. Such a release would have to drop POI, and with it the
Android Auto surface, leaving it for Automotive OS only.

## Host validation

Release builds accept any host (`HostValidator.ALLOW_ALL_HOSTS_VALIDATOR`).
Validating against the library's sample allowlist is right for a reviewed Play
app and wrong here: the Desktop Head Unit is not a signed host, so it makes the
car surface untestable, and a mismatch fails silently with nothing in the log. What a rogue host gets here is the ability to toggle an air conditioner.

## Notes

Because the host renders the templates, it — not the app — decides exact sizes and
where the ▲/▼ actions sit. "Huge" means the largest primitive the library offers,
a single-item grid.

**Verified** against the Desktop Head Unit on Android Auto 17.3: discovered,
listed, bound, screen rendered — and, with a car identity, refused as a
sideloaded app exactly as a real car refuses it. If it misbehaves, the car classes log under the
tag `BreezeCar` — `adb logcat -s BreezeCar` shows the service being created, the
session opening, and each template build with its unit count.
