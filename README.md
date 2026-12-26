# sensus-probe

A repository for [SPAppstore](https://github.com/aaayd/SPAppstore), the app installer for the Volvo Sensus head unit.

## Apps

- **Probe** (0x000000E1, by aerowave) — a car test set: screen, FPS and touch, a system report, a read-only
  OBD probe of a Wi-Fi ELM327 dongle, file listing/copying to a USB stick, and (0.2.3) **CarPlay dump**:
  the whole window tree and the shell's modules, read-only, to `dump\` on the stick.
- **IHU eMMC Dump** (0x000000D4, **by [elliotnash](https://github.com/elliotnash/ihu-emmc-dump)**, MIT) —
  a read-only full-image dump of the DSK0 eMMC to a USB stick as 1 GiB parts with a CRC manifest.
  Redistributed here unchanged from the author's repository; all credit is his.
- **IHU HDD Dump** (0x000000E3, by ihu-probe) — our [DSK2 variant](https://github.com/toyomsk/ihu-probe)
  of elliotnash's tool: dumps the DSK2 HDD instead of the eMMC. **Never run on a real car yet** — the DSK2
  read limits on a 3.2 are unmeasured (the tool probes 4/2/1 sectors per read and backs off on its own),
  and it does not check the stick's free space.

**Probe 0.2.3 has run in a PC simulator only; the dumpers have never touched a car. Use everything at your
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

Probe is GPL-3. IHU eMMC Dump is MIT (c) ihu-dump, by elliotnash. IHU HDD Dump is MIT, by ihu-probe,
derived from elliotnash's work.
