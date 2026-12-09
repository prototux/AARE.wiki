## Which apps appear

| Kind of app | Found by | In AARE |
|---|---|---|
| Car App Library apps (CoMaps, Organic Maps, OsmAnd, EV charging…) | `androidx.car.app.CarAppService` | yes |
| Media apps | `MediaBrowserService` / media3 `MediaLibraryService` | yes |
| Messaging apps | `<uses name="notification"/>` in `automotive_app_desc`, and the default SMS app | yes, from their notifications |
| Google Maps, Waze and other apps on Google's private car interface | Android Auto only | with root ([below](https://github.com/prototux/AARE/wiki/Apps#running-the-apps-google-locks-to-android-auto-rooted-phones)) |

Some apps, Google Maps and Waze among them, draw their car screen through an undocumented
interface that only Google's Android Auto app can host, and they check that the host is Google's.
AARE's settings list every app that declares Android Auto support but that AARE can't show, with
the reason. Without root, two things make up for it:

- **Their directions in the car.** While Google Maps, Waze or another app guides you on the
  phone, AARE reads its navigation notification and shows the next turn, the distance and the
  arrival time on the dashboard and on the car's instrument cluster. Their voice prompts reach
  the car through the phone's Bluetooth link.
- **The phone screen** (below), which shows navigation apps even while driving.

## Phone screen, browser, phone apps and car data

Extra apps for the car's app list, each off by default:

- **Phone screen:** the phone's own screen in the car, to use any app from there.
  - It uses the screen-capture permission (*Car audio* page, choose *Entire screen*).
  - Touching it needs AARE's accessibility service (*Touch on the phone screen* in *Setup*; for a
    sideloaded APK, Android may first ask you to *Allow restricted settings* in AARE's app info).
  - Turn on *Phone screen in the car* in *Setup*. It is not offered on a session from the
    developer head unit server unless you also turn on *Phone screen on the server* under *Head
    unit server* (risky: whoever connects sees the phone's screen and can tap on it).
  - The phone must stay unlocked: the mirror and the touch replay pause while it is locked, and
    the picture is the phone's, in portrait unless you turn the phone.
  - While driving it only shows a navigation app (Google Maps, Waze, Amap, Yandex and others it
    knows, or the one that is guiding).
- **Browser:** a web browser with the car keyboard, parked only.
- **Phone apps:** ordinary phone apps of your choice, on the car screen, parked only. Needs root
  or Shizuku (*Apps > Apps on the car screen (advanced)*).
- **Car data:** the live data the car shares (speed, RPM, fuel and range, temperatures, doors,
  lights, tyres…), in a diagnostics app.

## Running the apps Google locks to Android Auto (rooted phones)

Three separate checks keep a non-Google host like AARE out of the apps that otherwise support
Android Auto. Each is tied to Google's own signing certificate or to a signature-level permission
that only Google-signed software can hold, so on a normal phone there is no way around them. On a
**rooted phone**, the optional [AARE host-shims Xposed module](https://github.com/prototux/AARE/blob/main/xposed/README.md) lifts each one,
and the apps then run in AARE.

1. **The Car App Library host check.** Navigation and other template apps built on
   `androidx.car.app` check the host's signing certificate against an allowlist of Google's car
   apps; AARE's isn't on it, so they refuse the connection (*"Unrecognized host"*). The module's
   `HostValidator` hook makes them accept AARE.
   *Impacted:* **Waze, 2GIS, Yandex Maps, EasyPark**, and newer builds of other template apps.
2. **The media caller check.** Media apps hand their Android Auto browse tree only to callers
   whose package, and for many whose signing certificate, is on an allowlist of Google's car apps.
   The module makes AARE's requests pass that check, admitting AARE by **its own real
   certificate**, so no Android Auto install is needed.
   *Impacted:* **Spotify, YouTube Music, SoundCloud, Tidal, VRadio**, and other media apps that
   gate on Android Auto.
3. **Google Maps' private projection.** Maps doesn't use the public library at all: it renders
   through an undocumented `ICarProjection` interface and checks a signature-level permission
   (`CAPTURE_VIDEO_OUTPUT`) on whatever hosts it. AARE implements that interface, and the module
   grants that one permission to AARE's own UID.
   *Impacted:* **Google Maps**.

> **A rooted phone is required, by design: Google's, not AARE's.** None of these checks exist for
> safety or for the apps to function; they exist only to lock car projection to software Google
> has signed, and to shut out every independent host. On an unrooted phone these apps stay in the
> *can't show* list, and only their directions and the phone screen are available.
