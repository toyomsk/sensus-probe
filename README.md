# sensus-probe

A repository for [SPAppstore](https://github.com/aaayd/SPAppstore), the app installer for the Volvo Sensus head unit.

It holds **Probe 0.2.0-beta**, a car test set: screen, FPS and touch, a system report, a read-only
OBD probe of a Wi-Fi ELM327 dongle, a list of the unit's files and copies of chosen files to a USB stick.

**It has run in a PC simulator only. Use it at your own risk.** Not affiliated with Volvo.

## Install

In SPAppstore open **Repositories**, press **Add repository** and type `toyomsk/sensus-probe`.

## In the car

Open the app, go to the **Test** tab, put a USB stick in.

- **Run all** writes the report to `Probe.log` on the stick. Connect the unit to the dongle's Wi-Fi first.
- **List files** writes `files.txt` to the stick.
- **Copy files** copies the paths named in `get.txt` on the stick to `files\`; results go to `get-result.txt`.
  A `get.txt` line is a full path such as `\Windows\coredll.dll`, or a folder such as `\SD2\APL\*`.

## Source and licence

The source of the published build is in `probe-0.2.0-beta-source.zip`. GPL 3.0, see `LICENSE`.
