AARE uses the best way to send the phone's sound to the car that the phone allows:

| Method | Needs | Navigation voice | Phone speaker |
|---|---|---|---|
| **System audio routing**, as Android Auto does it | a rooted phone, AARE installed as a privileged app (below), or the permission granted over `adb root` | yes, on the car's navigation channel | off |
| **Shizuku** | [Shizuku](https://shizuku.rikka.app/) running, Android 12+ | yes, on the car's navigation channel | off |
| **Root** | a rooted phone (KernelSU, Magisk, APatch…), Android 12+: the normal APK, nothing else to install | yes, on the car's navigation channel | off |
| **Screen-capture permission** | one consent (choose *Entire screen*) | no | still plays |

- **Privileged install (root), deprecated:** removed in the next release, since root alone now does
  the same (below). `tools/magisk/build-module.sh` makes `build/aare-magisk.zip`
  (each release has it too). Install it from Magisk (*Modules > Install from storage*) and reboot.
  AARE is then in `/system/priv-app` with `MODIFY_AUDIO_ROUTING`. Later updates install normally
  if they are signed with the same key.
- **`adb root` (no Magisk):** on builds where `adb root` works (debug builds, or ROMs with a
  *Rooted debugging* option such as LineageOS), the permission can be granted directly, and AARE
  then uses system audio routing
  ([reported in a discussion](https://github.com/prototux/AARE/discussions/146); whether it
  survives an AARE update or a reboot isn't confirmed yet). Retail phones don't allow `adb root`.

  ```sh
  adb root
  adb shell pm grant net.prototux.aare android.permission.MODIFY_AUDIO_ROUTING
  ```
- **Shizuku (no root):** install Shizuku and start it (wireless debugging, once after each
  reboot). Then on AARE's *Car audio* page tap *Shizuku* to allow AARE. The shell that Shizuku
  runs as holds `MODIFY_AUDIO_ROUTING`, so AARE registers the same audio policy as the
  privileged install from there: music and navigation voice go to their own car channels. If
  the phone refuses it, AARE falls back to recording the phone's whole output, with navigation
  voice mixed into the music.
  On phones that switch wireless debugging off when they lock (Samsung), start Shizuku from a
  computer over USB instead, with the command Shizuku shows under *Start via connecting to a
  computer*: started that way it doesn't need wireless debugging, and runs until the phone
  reboots (as long as USB debugging stays on)
  ([discussion](https://github.com/prototux/AARE/discussions/49)).
- **Root alone (no Magisk module, no Shizuku):** on AARE's *Car audio* page tap *Shizuku or root*
  and allow AARE in the root manager. AARE then starts a small helper of its own with `su`, which
  takes the shell's rights and registers the same audio policy as the privileged install: music
  and navigation voice go to their own car channels. If the phone refuses it, AARE falls back to
  recording the phone's whole output through root, with navigation voice mixed into the music.
  When Shizuku runs too, AARE uses Shizuku. The Magisk module and `adb root` remain options: they
  let AARE register the policy itself, with no helper.
- **Screen capture:** works everywhere, but Android only gives normal apps media, game and
  "unknown" sounds, so navigation voice stays on the phone, and apps may opt out. Android asks
  for the permission again once AARE has been closed. Reported but not confirmed yet: after a
  one-time `adb shell appops set net.prototux.aare PROJECT_MEDIA allow` (no root needed),
  Android approves AARE's request without the dialog, so tapping *Screen-capture permission* is
  enough ([discussion](https://github.com/prototux/AARE/discussions/88)). It may not hold on every
  phone, or after a reboot.

Some cars keep playing the phone's **Bluetooth** audio while in Android Auto mode (the Toyota
Land Cruiser in [Tested on real head units](https://github.com/prototux/AARE/wiki/Tested-head-units#tested-on-real-head-units) does). With those, none
of the above is needed: pair the phone with the car and leave *Car audio* unset.

**Samsung Galaxy / One UI:** *Settings → Sounds and vibration → Separate app sound* can route
chosen navigation or media apps directly to a paired **vehicle Bluetooth audio device**. A Galaxy
S23 owner reports hearing both music and spoken navigation guidance this way. This is **phone
Bluetooth output**, not proof that AARE captures navigation voice or sends it over an AAP audio
channel; it also does not verify simultaneous official Android Auto plus AARE projection.
See [Samsung Separate app sound and Bluetooth](https://github.com/prototux/AARE/blob/main/docs/samsung-separate-app-sound.md) for the
setup, caveats and the scoped field report.
