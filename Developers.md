## Status

What's implemented, and how far it has been tried.

| Part | State |
|---|---|
| Protocol: framing, TLS 1.2 (phone = server), version, service discovery, channels | done, unit and loopback tests |
| USB (AOA) | done, in daily use in many cars (see [Tested on real head units](https://github.com/prototux/AARE/wiki/Tested-head-units#tested-on-real-head-units)) |
| Wireless (Bluetooth bootstrap + Wi-Fi + TCP), head units on Google's receiver library included | done, works in several cars and through wireless dongles |
| Video: H.264 hardware encoding of a private virtual display, ack flow control, focus, key-frame recovery | done |
| Adaptive video bitrate: lower when the car or a weak wireless link falls behind, back up when it catches up | new, untested on hardware |
| Portrait head units: bottom bar, stacked dashboard, dock layout | done, works on the Mustang Mach-E's portrait screen |
| Touch, keys, rotary controller, steering-wheel voice/media/home/back keys | done |
| Sensors: driving restrictions, night mode, car GPS and compass (passed to nav apps) | done |
| Every other sensor the car offers (RPM, odometer, fuel and range, temperature, HVAC, doors, lights, tyres, accelerometer, gyroscope…) for car apps (car hardware API), the assistant and the car data app | new, tested only with the desktop head unit's fake car |
| Car App Library host: handshake, templates, map surface, navigation trips, alerts, car hardware, microphone | done |
| Template rendering (list, grid, pane, message, search, sign-in, tabs, navigation, map...) | done |
| Media apps: browse, search, now playing, transport, active session tracking | done |
| Messaging apps: conversations from notifications, read aloud, mark as read, reply when parked | done, in daily use |
| Turn-by-turn to the instrument cluster and now-playing to the head unit | done |
| Instrument-cluster video (cars with a cluster display): the navigation app's cluster map, or AARE's turn card | new, tested only with the desktop head unit's `--cluster` |
| Directions from Google Maps, Waze… on the phone, on the dashboard and the cluster | new, untested with Google Maps and Waze |
| Phone screen in the car, with touch | new |
| Phone audio to the car: screen capture, Shizuku, or system audio routing like Android Auto (music and navigation voice apart) | screen capture and Shizuku in use in cars; system routing new |
| Voice assistant as a bar over the screen, with car tools | done, works in a car with Lapin |
| Car microphone to apps (any `CarAudioRecord` app) | done |
| Phone status to the car (call state, caller name and photo, signal), battery level; the car's call buttons answer and hang up | new, tested only with the desktop head unit |
| More audio buffering after the car reports underflows | new, untested on hardware |
| Developer head-unit server over adb (DHU, openauto, Open Headunit), optional LAN TCP 5277 | done |

**Not planned** (rare, or redundant with what AARE draws itself):

| Missing | Why not |
|---|---|
| Radio service (AM/FM/DAB tuning, presets) | Very few head units offer it to the phone. |
| Vendor extensions | Specific to each car maker, undocumented. |
| Generic notifications service | AARE shows notifications on its own screen; sending them to the car would show them twice. |
| Native media browser service | Same: media apps are browsed on AARE's own screen. |
| User switch, connected-devices list, service discovery update | Only matter with several phones in the car or channels changing during a connection. |
| Audio kept open with silence | AARE closes the car's audio stream after a few seconds of silence and reopens it when sound comes back, like Android Auto does for navigation prompts. |

## Testing without a car: the desktop head unit

`./headunit.sh` turns your computer into a car for a phone or emulator connected with adb. You
need `adb` (Android SDK platform-tools), `ffmpeg` and a JDK 17-21.

1. On the phone, turn on USB debugging and plug it into the computer.
2. Install a **debug** build of AARE (`./build.sh && adb install -r app/build/outputs/apk/debug/app-debug.apk`).
3. Run `./headunit.sh`.

The script forwards TCP 5277 to the phone's `@aare_hu` socket over adb (`adb forward tcp:5277
localabstract:aare_hu`), switches on AARE's head-unit server (debug builds do it when asked; on
release builds, turn on *Head unit server* in AARE's settings), builds the desktop head unit and
opens a window showing the car screen. The *Phone screen* app is not offered on this server
unless you turn on *Phone screen on the server* (next to *Head unit server* in AARE's settings),
as its peer is unauthenticated.

```sh
./headunit.sh                       # AARE, through AARE's desktop head unit
./headunit.sh google                # the official Android Auto app, through Google's Desktop Head Unit
./headunit.sh --res 1920x1080 --time-scale 10 --speed 110 --rhd
./headunit.sh --cluster             # also an 800x480 instrument cluster, in a second window
./headunit.sh --portrait            # a portrait screen (720x1280)
```

| On the computer | In the car |
|---|---|
| mouse | the touch screen |
| Esc / Backspace | back |
| H | home |
| V | the steering-wheel voice button |
| wheel / arrows | rotary controller |
| K / `,` / `.` | play-pause / previous / next |
| N / P | night mode / parked |

The window also gives you:

- **Audio:** the car's audio channels play on your speakers.
- **Microphone:** your microphone becomes the car's microphone, so you can talk to the assistant.
- **Side panel:** the phone's turn-by-turn instructions and now playing.
- **Simulated drive:** follows a real 775 km **Paris → Marseille** route (OpenStreetMap data via
  OSRM), slower in towns, with pause and ×10 / ×60 / ×300 time acceleration. It is sent as the
  car's GPS, speed and gear.
- **Emulator GPS:** on an emulator, the phone's own GPS is moved along the route too, so apps
  that use the phone's location (CoMaps) follow it.
- **Headless mode:** `--headless DIR --script "tap:640,360@10 key:4@12"` runs without a window
  and saves screenshots, for automated tests.
- **Test options**, to try AARE's error and logging paths without a car: `--name`, `--make`,
  `--model`, `--year`, `--hu-make`, `--hu-model`, `--hu-sw` and `--vehicle-id` set what the head
  unit says about itself; `--fault`, `--refuse-channel`, `--ignore-channel`, `--no-audio-ack`,
  `--video-ack-delay`, `--mic-status`, `--no-audio-focus`, `--no-video-focus` and `--ping-ms` make
  it misbehave; `--aac-sink` (listed only), `--unknown-service`, `--video-codec` (the offer only:
  the window still decodes H.264 only) and `--wifi-projection` (with a fake password for phones
  that ask for the car's Wi-Fi credentials) change what it offers; and `--script` also takes
  protocol events (`bye`, `longkey:3`, `audiofocus:loss`, `garbage:7`...).
  `headunit/build/install/aare-headunit/bin/aare-headunit --help` lists them all. While unused,
  they change nothing.

AARE's head unit works with AARE (or other open-source phone implementations), not with Google's
Android Auto app: Android Auto only accepts head units whose certificate is issued by Google, and
this one's is self-signed. The head unit says so when a phone refuses it. AARE refuses a
certificate it hasn't seen until you tap *Trust* on its *New head unit* notification (or on
AARE's home screen) and connect again; the head unit keeps its own certificate in
`~/.config/aare/headunit` (`%APPDATA%\aare\headunit` on Windows), so you tap *Trust* once, unless
you give it another with `--hu-cert`/`--hu-key`.

**Google mode** runs Google's Desktop Head Unit, downloading it if needed, with the same drive on
an emulator's GPS. The official app only accepts head units with a Google-issued head-unit
certificate, which AARE doesn't include, so Google's own tool is the way to compare. Turn on
*Start head unit server* in Android Auto's developer settings first. AARE's head unit can also
present a head-unit certificate you supply (`--hu-cert`, `--hu-key`).

**Other head units on the head-unit server.** The phone only accepts the head-unit server's adb
connection from adb itself (uid shell or root), so other apps on the phone can't use it
(processes running as shell, such as `adb shell` or Shizuku, are accepted). For Google's DHU, or
any tool on the computer running adb, run `adb forward tcp:5277 localabstract:aare_hu` and point
it at `localhost:5277`; head units on another device (Open Headunit, or openauto on a Pi) need
*Accept from the network*. The desktop head unit takes `--adb-target tcp:5277` to drive the
official Android Auto app's head unit server instead. *Accept from the network* opens TCP 5277 on
every network interface with no authentication: anyone on the same Wi-Fi can connect (apps on the
phone itself are refused on every interface), so by default AARE switches it off again after one
session. openauto and Open Headunit reconnect on their own and would find it off: for them, turn
off *Turn off network mode after a session* so network mode stays on until you switch it off.

Other tools:

- `./gradlew :aap:runPhoneSim --args="test.h264"`: a desktop "phone" that serves an H.264 file
  on TCP 5277, to exercise head-unit software.
- `./build.sh :aap:test`: protocol tests, including full sessions against a simulated head unit.
- `tools/mockups.sh`: draws the car screen mockups above with Paparazzi, on the JVM.

## Car tools for assistants

The assistant the voice button opens can act on the car through
`content://net.prototux.aare.car` (`ContentResolver.call`): `call("tools")` returns tool specs in
the function-calling JSON schema, and `call("run", name, {"args": json})` runs one. AARE only
answers that assistant, and only while a car (or the preview) is connected.

| Tool | Does |
|---|---|
| `car_status` | what's on screen, driving or parked, navigation, now playing, the phone's battery and signal |
| `car_navigate` | navigates to a place in the car's navigation app |
| `car_media` | play, pause, next, previous |
| `car_open` | shows an app, home, the app list or the phone screen |
| `car_messages` | the latest messages, to read them out |
| `car_reply` | replies to a conversation (the assistant reads the reply back for confirmation first) |
| `car_mark_read` | marks a conversation as read |
| `car_display` | dark, light or the car's day/night colors |

Lapin adds them to its own device tools when it runs on AARE.

An assistant with no code path into AARE — one that answers in a notification, or whose reply
contains a link rather than calling a tool directly — can still trigger `car_navigate`,
`car_media`, `car_open` and a confirmed phone call through an `aare://` link in that reply. See
[docs/assistant-links.md](https://github.com/prototux/AARE/blob/main/docs/assistant-links.md) for the link format and what AARE checks
before acting on one. Off by default: *Links from the assistant* in the voice assistant settings.
Only the chosen assistant can open such a link (not other apps, not web pages), and navigating,
opening an app or calling waits for the driver to confirm on the car screen.

## Car apps that only trust Google

A Car App Library app decides which hosts it accepts (`HostValidator`).

- **Debug builds** of most apps accept any host.
- **Release builds:** apps built with car-app library 1.8.0-beta01 or older also accept a host
  holding `android.car.permission.TEMPLATE_RENDERER`. AARE holds it, so CoMaps (1.7.0), Organic
  Maps (1.8.0-alpha02) and Lapin (1.7.0) work today.
- **Newer library versions** dropped that path on phones. Those apps need AARE's signing
  certificate digest in their allow-list (or, on a rooted phone, the
  [Xposed module](https://github.com/prototux/AARE/wiki/Apps#running-the-apps-google-locks-to-android-auto-rooted-phones)):

  ```kotlin
  HostValidator.Builder(context)
      .addAllowedHosts(androidx.car.app.R.array.hosts_allowlist_sample)
      .addAllowedHost("net.prototux.aare", "<sha256 of AARE's signing certificate>")
      .build()
  ```

  For the releases, the digest is the release key's SHA-256 above (without the colons, in
  lowercase). For your own builds, get it with `apksigner verify --print-certs app-debug.apk`.
  For apps you build yourself, add it to their allow-list. For others, ask upstream.

## Building

CI builds and tests every push. Pushing a `v1.2.3` tag publishes a release (`.github/workflows/`).

You need a JDK 17-21 and the Android SDK (Android Studio installs both).

```sh
echo "sdk.dir=$HOME/Android/Sdk" > local.properties   # or set ANDROID_HOME
./build.sh                    # debug APK: app/build/outputs/apk/debug/app-debug.apk
./build.sh :aap:test          # protocol tests: framing, TLS, a full session against a simulated head unit
./build.sh :app:testDebugUnitTest
```

`build.sh` finds a suitable JDK and runs Gradle. On a machine without swap, set
`AARE_BUILD_MEMORY=5G` to run the build in a memory-capped systemd scope. Opening the project
in Android Studio works too.

## Layout

| Folder | What |
|---|---|
| `aap/` | the protocol, pure Kotlin/JVM: framing, TLS, session, channels, wireless bootstrap, simulators and tests |
| `aap/src/main/proto/` | AAP protobuf definitions, from [aasdk](https://github.com/opencardev/aasdk) |
| `app/.../car/` | a projection session: video, input, sensors, audio, microphone, cluster |
| `app/.../host/` | the Car App Library host, the car runtime (app list, routing, UI root), the assistant bar and car tools |
| `app/.../host/templates/` | Compose rendering of car app templates |
| `app/.../media/` | media apps: discovery, media3 browser, now playing, UI |
| `app/.../mirror/` | the *Phone screen* app: mirroring and touch |
| `app/.../audio/` | car audio: capture methods (audio policy, Shizuku, screen capture), microphone |
| `app/.../notify/` | notifications: messaging apps, and directions from navigation apps on the phone |
| `app/.../transport/` | USB accessory, TCP server, wireless (Bluetooth + Wi-Fi) |
| `app/.../ui/` | phone UI, car shell (rail, dashboard, launcher), theme |
| `headunit/` | the desktop head unit (`./headunit.sh`) |
| `tools/magisk/` | Magisk module that installs AARE as a privileged app |
| `xposed/` | the optional host-shims module for rooted phones |
| `docs/` | certificates, per-vehicle overrides, decisions; `docs/research/`: protocol notes |
