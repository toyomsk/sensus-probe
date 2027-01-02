# sensus-probe

A repository of apps for SPAppstore, the app installer for the Volvo Sensus head unit.

## Apps

- **CarPlay Wide** (0x000000E6) — a CarPlay receiver: full centre screen and a map on the driver display.
  **0.24.9-beta** keeps the hotspot on while waiting to send the first Bluetooth invitation. If the car takes time to report its audio source, Wide checks again for up to 12 seconds. Wireless calls use the main audio output. When the iPhone's own address is unknown, Wide can try sending microphone audio back through the port used by incoming voice packets. This is experimental. Please check both directions of a call.
  For a direct connection, turn on Wireless CarPlay. The car loses its own internet during the session. Wide can repeat the invitation twice on the same hotspot before restarting it if the saved phone stays silent. For a cable or USB adapter, turn Wireless CarPlay off.
  This build has not been tested in a car. Test only while parked. If the head unit restarts unexpectedly, disable automatic startup and Wireless CarPlay. To disable automatic startup without opening Wide, put an empty file named `CarPlayWide-off` at the root of a USB stick and insert it before starting the car.
  **0.24.8-beta** fixes a startup crash reproduced on the Sensus emulator. With “Start with the car” and “Auto-connect” enabled, Wide can connect in the background over USB or directly over Wi-Fi, even if Sensus leaves the fuel consumption tile on Home. Tap Wide or open it from Apps to see the picture. Automatic startup is off by default. Settings now use square checkboxes. Tap anywhere on a row to change it.
  **0.24.7-beta** restored “Start with the car” in Settings. Keep that option off on 0.24.7-beta. On the emulator its startup service crashed when asking Sensus to show the window.
  **0.24.6-beta** can invite the iPhone sooner when the car leaves a Wi-Fi network to start its hotspot. If the phone stays silent, Wide can repeat the invitation once before restarting the hotspot.
  **0.24.5-beta** can invite the iPhone again when Wide sees Apple's internet check go to another DNS server during wireless setup. Both in-car tests connected after one hotspot restart. Neither triggered the DNS retry.
  **0.24.4-beta** takes “Start with the car” out of Settings: with it on, the radio restarted twice in a row in a car; why is not known. Where it was on, this version switches it off when the app is first opened. On 0.24.0 to 0.24.3, switch it off yourself before the update. Nothing else has changed since 0.24.3. This build has not been tested in a car.
  **0.24.3-beta**: with Wireless CarPlay on, 0.24.2 reached the first wireless session in a car, but the picture went away after about two seconds; why is not known. This version looks for the iPhone's clock at once, leaves the network alone for the first ten seconds, and calls the iPhone again after a short session, up to three times. Not tried in a car yet: only while parked, and switch Wireless CarPlay off afterwards.
  **0.24.2-beta**: with Wireless CarPlay on, the radio answers the iPhone's own internet check and calls it again if it does not come. Give it at least three minutes.
  **0.24.1-beta**: with Wireless CarPlay on, the car now calls the iPhone itself. The iPhone has to be connected to the car over Bluetooth as an ordinary phone, and a phone that Wide has not kept yet is called only when the radio's Bluetooth library already knows it. In 0.24.0 both wireless tries stopped at Bluetooth.
  “Start with the car” no longer gives up when the launcher ends normally. This build has not been tested in a car. Try Wireless CarPlay only while parked, and switch it off afterwards. If the radio restarts during a try, leave Wireless CarPlay off.
  **0.24.0-beta** adds “Start with the car” in Settings. It is off by default and requires Wireless CarPlay to be off. Auto-connect still controls whether Wide connects to the phone. Leave Wide visible for a minute on first start. To disable automatic startup, put an empty file named `CarPlayWide-off` at the root of a USB stick and insert it before starting the car.
  Wide now tries to switch away from radio when wired music playback fails to take the audio source after a cold start. Wireless setup has revised hotspot and Bluetooth handling and additional diagnostics. This build has not been tested in a car. Try it only while parked.
  **0.23.0-beta** adds CarPlay without a cable or an adapter: Settings → Wireless CarPlay, off by default. The iPhone comes over the car's own hotspot, and the car has no internet meanwhile. After Disconnect the app puts the car's Wi-Fi and source of the internet back; wait until it says so, and note both down before the first try.
  Try it only while parked, and switch it off afterwards: with Auto-connect on, the app would begin it by itself the next time it is opened. The driver map also cleans itself, sound comes back after another source has taken it, and the logs tell more. This build has not been tested in a car.
  **0.22.1-beta** answers Disconnect at once: the button switches to "Disconnecting" and locks while the receiver ends the session, the status line and the tile follow.
  **0.22.0-beta** puts the driver map’s card area by itself: 144 lines without a route, 96 while the iPhone guides, and back after the route ends. Turn off “Place the arrow by itself” for manual heights. In through-car mode the slider always decides.
  Through the car, the centre asks for the full 748×856 picture again: the written size is checked, one early retry after 3.1 s without parameters, and a message tells when the picture stays small. Logging covers the cluster layer, centre timeouts and session begin. This build has not been tested in a car.
  **0.21.0-beta** keeps the driver map’s requested card bounds consistent after reconnecting. At arrow height 96, the arrival card can use the full visible height below the shaded edge. Tap Apply when offered after moving the map or changing its bounds.
  The receiver retries missing or stalled map video and keeps logs for up to 20 starts. The optional through-car mode uses Windows CE events to address a startup failure. This build has not been tested in a car.
  **0.20.0-beta** decides the wireless USB adapter's map by the stream 111 itself: everybody is answered as an iPhone, the map is asked for as usual, an adapter that gives no stream 111 works on without the map after about 20 seconds, and one that gives it later has the map back in the same session. The answer no longer goes by the altScreen feature.
  **0.19.0-beta** adds an optional mode for a wired iPhone. The car handles the connection, sound and calls. CarPlay Wide shows the full centre picture and driver map.
  This mode runs code in the car's CarPlay process and has not been tested in a car. Try it only while parked. Disconnect in the app, then open Diagnostics and switch “CarPlay: our receiver” to “CarPlay: through the car” before plugging in the iPhone.
  The default receiver also tries to prevent the car's CarPlay error when a wired iPhone connects.
  0.18.5: when a route begins in Yandex Maps, its turn card on the driver display should no longer slip up and be cut off; the arrow is put in its place about 4 seconds after the route begins, the map jumps once for that.
  The app stands in the place for other apps again, as before 0.18.3, so opening Homebrew or Probe closes it.
  0.18.3: the app stands in the media place of the home screen instead of the one for other apps. Each place keeps one app, so opening Homebrew or Probe closed CarPlay Wide; now it should stay open. The radio or another
  media app may still close it. If the tile has not moved after the update, restart the unit.
  0.18.2: the map on the driver display fades out at the top by itself; in 0.18.1 it began higher, but ended sharply there. New defaults for the driver display (top line 40, bottom line 416, moved up by 28); settings that were
  kept stay as they are, Reset takes the new ones. The arrow is placed a second time about 7 seconds after the map comes: the map jumps once for that.
  0.18.1: the map on the driver display begins higher, right under the icons.
  0.18.0: the app's pages look like the car's own. The first page says in large letters what to do now, with one button, Connect or Disconnect (it was Stop). The theme is chosen in the settings; the choice of the buttons'
  colour is gone, the other settings are kept. The car's own CarPlay error should no longer come up while an iPhone on the cable takes long to connect.
  0.17.0: the app's page is in English and Russian, in the car's language by default; another one is chosen in the settings (Language). The other settings of 0.16.8 are kept.
  0.16.8: an adapter that the car's own CarPlay has already taken (it was in USB when the car woke up) should come over without being unplugged: for up to 45 seconds the answers of the car's own CarPlay are held back.
  Tried once after each Connect, never with an iPhone. If it does not come, unplug it and plug it in again as before.
  0.16.7: a wireless CarPlay adapter in USB and an iPhone on the cable are told apart by the receiver itself (Diagnostics → USB adapter: automatic); ways 1, 2 and off
  can still be chosen. With an adapter that offers no second screen there is no map on the driver display. Going back to an older version, do not leave the setting at off: all display settings would be reset.
  0.16.6: with the USB adapter setting on, the receiver now also answers on the car's own port, so an adapter that knocks there reaches it; the driver-display arrow is put in its place again after a route ends too.
  0.16.5: a trial setting for wireless CarPlay adapters in USB, Diagnostics → USB adapter, off by default; with it on there is no map on the driver display.
  0.16.4: another navigation app's map on the driver display is noticed by its colours, and the arrow is put in its place again; Map + and
  Map − are gone, neither Yandex Maps nor 2GIS obeyed them. 0.16.2: after the cable was out the iPhone is called again until it comes;
  Microphone test in Diagnostics records five seconds, plays them back and keeps them for the USB stick. 0.16.1: the bar with CarPlay's
  icons can be put at the bottom or at the driver's side (Icon bar); the map can rest while the centre is behind (Driver map may pause,
  off at first).
  Beta: 0.16.3 ran in an S60 (12.3-inch driver display); in 0.16.6 a wireless USB adapter (`wirelessdongle_9203`) gave the centre picture and sound, and in 0.16.7 it was told from an iPhone by itself; 0.18.2 was driven with in the S60; **the turn card (0.18.5), the new look and the CarPlay error (0.18.0), the languages (0.17.0), taking the adapter over from the car's own CarPlay (0.16.8), the mode through the car (0.19.0), the adapter's map by the stream 111 (0.20.0) and some of what is new since 0.16.4 are not yet tried in a car**. Known: the scale of 2GIS on
  the driver display is small.
- **Probe** (0x000000E1) — a car test set: screen, FPS and touch, a system report, a read-only
  OBD probe of a Wi-Fi ELM327 dongle, file listing/copying to a USB stick, and (0.2.3) **CarPlay dump**:
  the whole window tree and the shell's modules, read-only, to `dump\` on the stick.
- **IHU eMMC Dump** (0x000000D4) — a read-only full-image dump of the DSK0 eMMC to a USB stick as 1 GiB
  parts with a CRC manifest.
- **IHU HDD Dump** (0x000000E3) — the DSK2 variant of the dump tool: dumps the DSK2 HDD instead of the
  eMMC. 0.1.1 excludes map data by default: the MBR is parsed, partitions of 1 GiB and more (on a 3.2 that
  is MAP_DATA, ~4.8 GB) are not read at all, and `manifest.txt` carries the partition table, the holes and a
  compact→LBA map for reassembly. 0.1.2 turns the catalog into a **smart selective dump** so one visit is
  enough: each skipped partition (and each logical volume of a skipped extended one) gets its whole FAT tree
  cataloged with a verdict per file, and the interesting files come home into `catalog\part<N>\files\` —
  exe/dll/nk/bin/cab/cert-keys first, then ini/xml configs, then zip/jar, fonts, small audio and small
  unknowns; map data (PSF) and large unknowns are only listed. Budget 512 MiB total, 50 MiB per file
  (app.conf). **Never run on a real car yet** — the DSK2 read limits on a 3.2 are unmeasured (the tool
  probes 4/2/1 sectors per read and backs off on its own), and it does not check the stick's free space.
- **IHU NOR Dump** (0x000000E4) — read-only NOR-flash dumper for a 3.2. 0.1.0 ran on the car: no NOR-like
  store exists and user-mode VirtualCopy is denied (err 87), so 0.2.1 goes through the car's own **DRF
  driver** (`DRF1:`, the visit-3 registry key is dumped into `manifest.txt`): opens the device, hunts the
  3.0 reader's block IOCTL (0x226448 family) and reads the NOR as 64 KiB blocks into `NOR.NNN` + CRC32.
  `ActivateDRF=off` by default — the tool never loads a kernel driver on its own. The physical-window
  fallback and the DSK0-head probe remain. **The DRF path has not met a real 3.2 yet**; "not found" with the
  full probe report is a valid, useful result.

**Probe 0.2.4, IHU NOR Dump and IHU HDD Dump 0.1.2 have run in a PC simulator only; the dumpers have never touched a car. Use everything at your
own risk.** Not affiliated with Volvo.

## Install

In SPAppstore open **Repositories**, press **Add repository** and type `toyomsk/sensus-probe`.

## Probe in the car

Open the app, go to the **Test** tab, put a USB stick in.

- **Run all** writes the report to `Probe.log` on the stick. Connect the unit to the dongle's Wi-Fi first.
  Its last step says whether the unit has internet (`internet: …`): a TCP connection to `github.com:443`,
  closed at once, nothing sent.
- **CarPlay dump** waits 30 seconds (open CarPlay during them), then writes `windows.txt`, `modules.txt`
  and `.bin` copies of the shell's modules to `dump\` on the stick. Read-only. The `.bin` files are Volvo's
  code: keep them to yourself.
- **List files** writes `files.txt` to the stick.
- **Copy files** copies the paths named in `get.txt` on the stick to `files\`; results go to `get-result.txt`.

## Network

The unit refuses an app's connections until the app opens its firewall. Probe does that for the check and for the
dongle: it asks the unit for the internet host and adds a temporary permit to the Windows Filtering Platform, for
itself or, if the unit does not go by that, for all programs. The permit ends with the check or the dongle run.

## Licenses

Probe is GPL-3. IHU eMMC Dump and IHU HDD Dump are MIT.
