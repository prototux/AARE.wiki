## The car screen

The **bar** is laid out like Android Auto's: on a side next to the driver, or along the bottom
(*Car screen* in the settings). It holds:

- at the driver's end, the voice button and the menu button (the app grid on the home screen,
  home anywhere else);
- in the middle, the navigation app, the media app, the apps used last, Phone and Settings;
- at the far end, the clock, the weather, the phone's signal and battery, and the notification
  bell.

The **dashboard** shows the map (or directions from Google Maps or Waze), what's playing, the next
calendar event, the latest notification and the weather, over a wallpaper if you pick one. Show,
hide and reorder its cards under *Car screen > Dashboard*: the first gets the most room, or the
map wherever it is with *Map always big*. If a navigation app draws something of its own over its
logo at the bottom of the map card (HERE WeGo's speed), *Margin under the map card* there lifts it.
On very wide screens (1920x720 and up) the cards sit side by side. The weather comes from
[Open-Meteo](https://open-meteo.com/) (no account, no Google), asked for an approximate position
(about 10 km); you can turn it off.

The **instrument cluster**, on cars whose head unit offers a cluster display, gets its own video
like with Android Auto: the navigation app's cluster map when the app supports it
(`androidx.car.app.category.FEATURE_CLUSTER`), otherwise a turn card with the next maneuver, its
distance, the road and the arrival time (also for Google Maps and Waze directions). Without
guidance it shows the time and what's playing.

**Built-in car apps:**

- **Phone:** recent calls, favourite contacts and a keypad (when parked). Incoming calls show
  over any screen with *Answer* and *Decline*, then a strip with the caller, the duration and
  *Hang up*. Calls go through the car's Bluetooth hands-free link (HFP), as with Android Auto.
- **Notifications:** the latest messages, with *Read aloud* and *Mark read*.
- **Settings:** colours, bar position, style, passenger mode, message notifications, phone audio.
- **Phone screen**, **Browser** and **Car data**, when turned on (see [Apps](https://github.com/prototux/AARE/wiki/Apps)).

On the phone, the *Apps* page sets which apps show in the car and in which order, and the
*Messages* page has Android Auto's driving options: Do Not Disturb while connected (calls and
priority conversations still come through) and an automatic reply, once per conversation per
drive.

**Passenger mode** (*Car screen > Driving* on the phone, or *Settings* in the car) ignores the
car's driving status: typing a destination, long lists and the phone screen stay available while
moving, for a passenger. The driver must not use the screen while driving.

## Styles

*Car screen > Look* on the phone, or *Settings* in the car:

- **AARE**, its own teal look;
- **Android Auto**, Google's current black design, and **Android Auto (2019)**, the one before
  it, with a bottom bar and the app grid as home;
- **CarPlay**, Apple's look, with a dock and pages of app icons;
- **Material You** (Android 12 and later), the phone's own colours;
- **High contrast**, for sun glare and weaker eyes;
- **Night**, one colour on black, like a car's night lighting;
- **Retro**, a green phosphor screen or an early digital dashboard.

A style is a theme (colours, type, shapes) with a layout (a taskbar with dashboard cards, a dock
with app pages, or a bottom bar with the app grid); either can be changed on its own. The accent
colour can be the theme's, the phone's, or amber, red, green, cyan, blue or white; on Night and
Retro it colours everything (a red Night, an amber Retro).

> [!NOTE]
> The pictures below are **mockups**, not screenshots of a car: a test draws them on a computer
> (`tools/mockups.sh`) with made-up apps, music and calendar, generated icons and a drawn
> stand-in for the map. The real car screen can look a bit different (fonts, the navigation app's
> map, the phone's status and colours).

| | |
|---|---|
| ![AARE, night](https://raw.githubusercontent.com/prototux/AARE/main/docs/screenshots/styles/aare.png) **AARE** | ![AARE, day](https://raw.githubusercontent.com/prototux/AARE/main/docs/screenshots/styles/aareDay.png) **AARE** by day |
| ![Android Auto](https://raw.githubusercontent.com/prototux/AARE/main/docs/screenshots/styles/androidAuto.png) **Android Auto** | ![Android Auto (2019)](https://raw.githubusercontent.com/prototux/AARE/main/docs/screenshots/styles/androidAuto2019.png) **Android Auto (2019)** |
| ![CarPlay, night](https://raw.githubusercontent.com/prototux/AARE/main/docs/screenshots/styles/carPlay.png) **CarPlay** | ![CarPlay, day](https://raw.githubusercontent.com/prototux/AARE/main/docs/screenshots/styles/carPlayDay.png) **CarPlay** by day |
| ![Material You](https://raw.githubusercontent.com/prototux/AARE/main/docs/screenshots/styles/materialYou.png) **Material You** (here Material's default colours) | ![High contrast](https://raw.githubusercontent.com/prototux/AARE/main/docs/screenshots/styles/highContrast.png) **High contrast** |
| ![Night, amber](https://raw.githubusercontent.com/prototux/AARE/main/docs/screenshots/styles/nightAmber.png) **Night** | ![Night, red](https://raw.githubusercontent.com/prototux/AARE/main/docs/screenshots/styles/nightRed.png) **Night**, red accent |
| ![Retro, green](https://raw.githubusercontent.com/prototux/AARE/main/docs/screenshots/styles/retro.png) **Retro** | ![Retro, amber](https://raw.githubusercontent.com/prototux/AARE/main/docs/screenshots/styles/retroAmber.png) **Retro**, amber accent |
| ![A dashboard with the music first, the map and the weather](https://raw.githubusercontent.com/prototux/AARE/main/docs/screenshots/styles/customDashboard.png) **Dashboard** set to music, map, weather | |

| | |
|---|---|
| ![The voice assistant (Lapin) listening over the map](https://raw.githubusercontent.com/prototux/AARE/main/docs/screenshots/assistant.png) | ![All apps](https://raw.githubusercontent.com/prototux/AARE/main/docs/screenshots/menu.png) |
| The voice button: the assistant as a bar over the screen | All apps |
| ![The car's settings](https://raw.githubusercontent.com/prototux/AARE/main/docs/screenshots/settings.png) | |
| The car's settings | |

AARE is not affiliated with Google or Apple.

## Voice assistant

| Choice | What the voice button does |
|---|---|
| **Same as the phone** (default) | the phone's default digital assistant (*Settings > Apps > Default apps > Digital assistant*) |
| an assistant with a car app (e.g. [Lapin](https://github.com/prototux/lapin)) | a bar over the current screen, like Android Auto's assistant: it listens through the car's microphone and answers right away |
| any other assistant | opens it on the phone; it uses the phone's microphone |

The assistant bar shows the assistant's car screen when it is a message (Lapin's is). Tap it to
open the assistant full screen; it closes by itself after the answer. Assistants can also act on
the car: navigate, play music, read and answer messages ([car tools](https://github.com/prototux/AARE/wiki/Developers#car-tools-for-assistants)).
With Lapin you can say "take me to the nearest charger", "what's the next turn?", "read my
messages" or "reply to Alex that I'm 10 minutes late".
