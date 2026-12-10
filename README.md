<p align="center"><img src="screenshots/icon.png" width="96" alt=""></p>

<h1 align="center">VirtuShift</h1>

<p align="center">Zwift virtual shifting for the Wahoo KICKR V5, over Direct Connect or Bluetooth.</p>

Zwift's virtual shifting only works on trainers that support it. VirtuShift brings it to the KICKR V5, over Direct Connect or Bluetooth. It sits between Zwift and the trainer, turns your Zwift shifts into trainer resistance, and passes your real power through unchanged.

<p align="center">
  <img src="screenshots/support.png" width="300" alt="Start screen asking for a one-time license">
  &nbsp;
  <img src="screenshots/main.png" width="300" alt="Main window: connections, current gear, power, cadence and grade">
</p>

## Download

- **Windows:** [VirtuShift-Windows-setup.exe](../../releases/latest/download/VirtuShift-Windows-setup.exe)
- **Mac:** [VirtuShift-Mac.dmg](../../releases/latest/download/VirtuShift-Mac.dmg)

These links always give you the newest version. What changed is in the [changelog](CHANGELOG.md). Older versions are on the [Releases](../../releases) page.

## What you need

- A Wahoo KICKR V5, connected one of two ways:
  - **Direct Connect** (Wahoo's wired accessory) on the same network as the computer running VirtuShift. The computer can be anywhere in the house.
  - **Bluetooth**, if you don't have Direct Connect. The computer running VirtuShift needs Bluetooth and has to be near the trainer.
- Zwift, with a controller it can shift with paired to it: Zwift Click (v1 or v2), Zwift Play or Zwift Ride (v1 or v2). VirtuShift doesn't talk to the controller; it follows the gear Zwift picks, so anything that shifts gears in Zwift works. Zwift finds VirtuShift over your network either way, so it can run on another computer, tablet or Apple TV.
- Windows 10 or 11, or a Mac

Other smart trainers that support FTMS (the standard Bluetooth protocol for controllable trainers) should also work over Bluetooth, but only the KICKR V5 has been tested. Bluetooth support is new: if something feels off, please send the log (see [Help](#help)).

## Install

### Windows

1. Run `VirtuShift-Windows-setup.exe`.
2. Windows SmartScreen warns you because the installer isn't code-signed. Click **More info**, then **Run anyway**.
3. On first start, allow VirtuShift through the firewall on **private networks**. Otherwise Zwift can't find it.

Sorry about the warning! Code signing costs a yearly fee. Every license helps pay for it, so one day you won't see this screen anymore. 🙌

### Mac

1. Open `VirtuShift-Mac.dmg` and drag VirtuShift to Applications.
2. Apple hasn't notarized the app yet, so macOS won't open it the first time. Open **System Settings → Privacy & Security** and click **Open Anyway**.
3. Allow VirtuShift to find devices on your **local network** when macOS asks. For a trainer without Direct Connect, also allow **Bluetooth**.

Sorry about the extra step! Notarization needs a yearly Apple Developer membership. Every license helps pay for it, so one day you can just open the app. 🙌

## Ride

1. Wake the trainer (pedal a few turns). VirtuShift finds it by itself: first over Direct Connect, then over Bluetooth.
2. In Zwift's pairing screen, pair **VirtuShift** for power, cadence and controllable. Don't pair the trainer directly, over Direct Connect or Bluetooth: VirtuShift needs to be its only connection.
3. Shift with your controller. The current gear shows in the VirtuShift window.

When a new version is out, VirtuShift shows it in its window: click **Update** and it installs and restarts by itself. It never updates during a ride. To check, it only asks GitHub for the latest version number; nothing about you or your rides is sent.

VirtuShift can start with your computer and wait in the tray, so it's ready before Zwift is. Closing the window keeps it running in the tray. Quit it from the tray icon.

### Settings

- **Shifting feel:** SIM (default: quick, smooth and keeps race mode) or ERG (fallback, about 1 s delay).
- **Gear your bike sits in:** the real chainring and cog, for example `34x15`. In SIM, set this to the gear your chain is actually in. A wrong gear makes every virtual gear feel heavier or lighter. The chainring's tooth count is stamped on it; for the cog, count from the smallest. The KICKR V5's standard 11-speed 11–28 cassette goes 11, 12, 13, 14, 15, 17, 19, 21, 23, 25, 28.
- **Trainer:** Automatic (Direct Connect first, then Bluetooth), or pick one. **Find trainers** lists every trainer VirtuShift can see and how it connects. VirtuShift remembers the one you pick.
- **KICKR address:** Direct Connect only. Leave empty to find the KICKR automatically.
- **Name in Zwift:** what VirtuShift is called in the pairing screen.

How hard climbs feel follows Zwift's own **Trainer Difficulty** setting (50% by default). Your speed in the game depends only on your watts.

## Fair play

VirtuShift never fakes or changes your power: what the trainer measures is what Zwift gets. You still pedal and shift. It never pretends to be a Wahoo device. For races, a second power recording is a good idea.

## Support

VirtuShift is free to use, with nothing locked. On start it asks if you'd like to support it with a one-time license ($19.99, or €19.99 in Europe). Not now? Click "Continue for now" and ride.

If you do buy one, thank you! 🙏 You get a license key by email that hides the start screen. Your support keeps VirtuShift working when Zwift or Wahoo change things.

Payment goes through Stripe: card, Apple Pay, Google Pay or your local bank app. Prices include VAT.

**Refunds:** not happy? Email [info@fonsvandamme.com](mailto:info@fonsvandamme.com) within 30 days for a full refund, no questions asked. Send it from the address you paid with.

## Help

Questions and problems go in [Issues](../../issues), or email [info@fonsvandamme.com](mailto:info@fonsvandamme.com) for anything about payments or your license. For a problem, open **Activity** in the VirtuShift window, click **Open full log**, and attach that file to the issue.

## License

Free to use; see [LICENSE](LICENSE).

VirtuShift by [Fons Vandamme](https://fonsvandamme.com).

VirtuShift is an independent project. It isn't affiliated with, endorsed or sponsored by Wahoo Fitness or Zwift. KICKR and Zwift are trademarks of their respective owners.
