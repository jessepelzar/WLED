# Loomx WLED fork

This repository keeps Loomx firmware changes on the `loomx` branch while
tracking official, stable WLED releases from `wled/WLED`.

New here? Start with [Get the code](GET-THE-CODE.md).

## Where Loomx changes belong

- Put replacement web UI files in `loomx/ui/`, using the same relative paths as
  `wled00/data/`. For example, `loomx/ui/index.htm` replaces
  `wled00/data/index.htm` only while building.
- Put other Loomx-only tooling and documentation under `loomx/` when possible.
- Avoid editing `wled00/data/` directly. Keeping the UI as an overlay prevents
  an upstream WLED merge from overwriting it.
- Firmware changes that cannot be isolated under `loomx/` can still be committed
  normally. Git will preserve them during upstream merges unless WLED changes
  the same lines.

The empty `loomx/ui/` directory is intentional. Copy only the WLED UI files you
want to replace. Files not present in the overlay continue to come from the
current WLED release.

## Build the Loomx UI

Install WLED's dependencies once:

```sh
npm ci
```

Then build the normal WLED UI with the Loomx overlay applied in a temporary
directory:

```sh
node loomx/tools/build-ui.mjs
```

This writes WLED's generated `wled00/html_*.h` and `wled00/js_*.h` files without
modifying the tracked source files in `wled00/data/`.

Run the normal validation afterward:

```sh
npm test
pio run -e esp32dev
```

## Loomx firmware versions

The user-facing firmware version lives in `loomx/VERSION` and uses semantic
versioning, such as `1.0.0`. PlatformIO embeds that value in `/json/info`, while
the Supabase publisher writes the same value to each controller manifest and
release record.

A release raises the version, updates `loomx/CHANGELOG.md` and publishes all
three boards. See "Releases" below.

Every PlatformIO build also verifies that the selected version is embedded in
both controller binaries and writes clearly named local artifacts:

```text
build_output/release/Loomx_WLED_<version>_VX4.bin
build_output/release/Loomx_WLED_<version>_VX8.bin
```

## Releases

Releases come from the owner's Mac. A background job, `loomx/tools/mac-release.mjs`,
checks `loomx` every 5 minutes. For a new commit it runs the tests and builds VX4,
VX8 and VX8i, then asks on screen:

- **Publish** sends the update to every VX4, VX8 and VX8i over OTA. It runs
  `Build and Upload WLED.command`, checks the published files, and pushes the new
  version and changelog to `loomx` as `Release x.y.z [skip release]`.
- **Later** (also Escape, or no answer for 30 minutes) asks again after 4 hours.
- **Skip** does not ask for this commit again. Its changes go out with the next one.

Nothing is published without the click. The version is the published one plus 1;
`[minor]` or `[major]` in a commit message raises the others. Changes only to text
files, `docs/`, `images/` or `loomx/VERSION` start nothing, and so does `[skip release]`
in the newest commit message.

**Pushing to `loomx` runs that code on the Mac** (tests and build, as the logged-in
user), before anyone is asked. Give push access only to people you trust.

A failed test or compile is not retried until a new commit. Downloads that fail and
steps that time out are tried up to 3 times. A failed or cut-off publish is never
repeated by itself: check what the boards see first. If the three `latest.json` files
differ, releases stop until they match again. If Supabase cannot be reached (for
example an expired `supabase login`), the job says so and asks after it works.

A commit that was skipped or failed is not offered again, also not after a later
change to text files only. To be asked about the newest commit of `loomx` after all:

```sh
node ~/loomx-mac-release/loomx/tools/mac-release.mjs --retry
```

Publishing still needs the click on **Publish**.

### Install, pause, remove

The job needs Node.js 20, git, Python 3, PlatformIO and the Supabase CLI (`supabase
login` once), and git must be able to push to GitHub without asking. It uses its own
clone, which it resets, so do not work in that folder. From any clone of this repository:

```sh
loomx/tools/install-mac-release.sh install ~/loomx-mac-release
```

The first run stops and tells you to put your `.env.wled-deploy` in that folder; run
the same command again after that. It takes `PATH` from your Terminal, so run it again
if you move Node.js or PlatformIO. Install and uninstall refuse while a pass is running,
including while its question is on screen.

```sh
loomx/tools/install-mac-release.sh status      # loaded or not, and the saved state
loomx/tools/install-mac-release.sh uninstall   # pause or remove; install resumes
node ~/loomx-mac-release/loomx/tools/mac-release.mjs --test-build   # build only, never publishes
```

Logs are in `~/Library/Logs/Loomx Release/`, the state is in
`~/Library/Application Support/Loomx Release/`. Tests: `tools/mac-release-test.js`.

### GitHub workflow

`.github/workflows/loomx-release.yml` tests and builds pushes and pull requests to
`loomx` and publishes nothing. Starting it by hand on `loomx` releases from GitHub:
`loomx/tools/release.mjs` chooses the version, writes the changelog and packs the files,
and `loomx/tools/push-release.sh` puts the release commit and its `loomx-v` tag on
`loomx`. Tests: `tools/loomx-release-test.js`. Do not use both at the same time.

The workflow publishes through the Supabase function in
`loomx/server/publish-firmware` (project loomx-control). It accepts only a signed
GitHub token of this workflow on `loomx`, checks every file, refuses versions that are
not newer, and changes `latest.json` last. No Supabase key is stored on GitHub. Deploy
it with "Verify JWT" off, because it checks the GitHub token itself. Its checks:

```sh
deno test --allow-read loomx/server/publish-firmware/core.check.ts
```

The job uses the GitHub environment `firmware-release`. Add yourself there as a
required reviewer to approve each release before boards can see it. If a release stops
halfway, use "Re-run failed jobs"; it continues with the same files.

You can still run `Build and Upload WLED.command` yourself. Pull first, and commit and
push `loomx/VERSION` afterwards.

## Stable WLED updates

`.github/workflows/loomx-upstream-sync.yml` checks every day for the newest
stable WLED tag (release candidates and beta tags are excluded). When a newer
release is available, it:

1. merges the official tag into `loomx`;
2. builds the overlaid UI and runs the Node tests;
3. pushes the merge only if validation succeeds.

Run the same merge locally with:

```sh
loomx/tools/sync-upstream.sh
```

The UI overlay is stored separately, so a WLED update cannot replace it. No Git
workflow can guarantee that a fully redesigned UI remains compatible with every
future WLED API change. If a real code conflict or validation failure occurs,
automation leaves `loomx` unchanged and opens a GitHub issue for review instead
of discarding Loomx work or shipping an unvalidated update.

## Remotes and branches

- `origin`: `jessepelzar/WLED`, the writable fork
- `upstream`: `wled/WLED`, the official source
- `loomx`: stable WLED plus Loomx changes; this is the fork's default branch
- `main`: untouched upstream development history

## SM16714PHT outputs

The LED type list offers `SM16714PHT RGBW` (type 37) and `SM16714PHT RGB` (type 38) for each output. The RGB type sends the same frame with white always 0.

The chip holds a current gain per color. The driver appends those 20 gain bits to every frame, so an LED that loses power gets its current setting back with the next frame. Levels run from 1 to 32: `current = 2.5 mA + 1.2 mA * (level - 1)`. The default is level 13 (16.9 mA). Check the current limit of the LED product before raising it.

Levels are stored per output as `hw.led.ins[].gain = [red, green, blue, white]`. To change them live without rebuilding the outputs, post `{"hw":{"led":{"outputGain":[{"id":0,"gain":[13,13,13,13]}]}}}` to `/json/cfg`.

A frame is 32 bits per LED, black pixels up to 512 in total, the 20 gain bits, then at least 200 us low. LEDs past the configured count (skipped LEDs included) therefore stay dark on strips of up to 512 LEDs per output, with nothing to set. On a strip longer than 512 with a lower count, one LED still lights: number 513, or the one right after the count when the count is 512 or more. A frame takes about 21 ms for any count up to 512, so keep the target frame rate at the default 42 fps or lower.

`lib/NeoESP32RmtHI` generates the padding in its interrupt, so it needs no RAM, and sends the partial last byte. These outputs always use RMT, even if a configuration asks for I2S. Only the classic ESP32 boards (VX4, VX8, VX8i) support this type.

## All outputs, white LED and off refresh

The lighter **Global settings** band on the Outputs page holds what applies to the whole controller. Its **All outputs** card sets LED type, color order, white LED mode and off refresh for every output. Changing one of them there turns its switch on and writes only that setting to all outputs. Changing one output to something else turns the switch off and leaves the other outputs alone. Settings that differ read **Mixed**. Turning the switch on by hand while something is mixed asks first, then copies those four settings from output 1. The switch is stored as `hw.led.setAll`.

White LED modes are WLED's own (`hw.led.ins[].rgbwm`): 0 Off, 1 Brighter, 2 Accurate, 3 Dual, 4 Max. They show on RGBW types only. If a global white mode was set in the WLED settings, the page shows it on every output, and the next save moves it to the outputs (`hw.led.rgbwm = 255`). Off refresh is `hw.led.ins[].ref`; TM1814 always uses it.

The page does not show WLED's Swap, Reversed and Skip first LEDs. As before, a save from the Loomx page resets those three.

## Output brightness and locks

Open an output on Home (or its Brightness button under Outputs) to set 0–100%.
The controller stores the rounded 0–255 value: 0% = 0, 50% = 128, 100% = 255.
Unlocked output levels scale with master brightness. Locking captures the current
effective level, so subsequent master changes, including zero, leave it unchanged.
Explicit power-off still switches all outputs off. Levels and locks survive reboot.

Changing a locked level or changing a lock requires the hardware/settings PIN,
entered afresh in the brightness dialog. Home also offers **Lock all brightnesses**.
The live-data screen exposes the same controls without overriding the incoming stream.

Configuration stores `bri` and `briLock` on each `hw.led.ins` entry. Brightness-only
updates use `hw.led.outputBri`, an array of `{id, bri?, lock?}` objects, so they do not
rebuild LED buses. A lock-only update captures the current level; an explicit `bri`
sets the new level. Configuration writes require the configured PIN in the request.
`/json/state` reports `outputBri` entries and the actual `masterBri` (including zero).

## Wi-Fi setup and names

Fresh setup and a factory-reset reboot use `Loomx` for the AP SSID and device
name. Existing saved custom names still load from configuration; VX4/VX8 remain
product identifiers rather than default device names. On the first boot of this
firmware, known saved factory names (`WLED`, `Dig-Octa-32-8L`, `VX4`, `VX8`,
`Loomx Node`, and AP names `WLED-AP`, `Loomx-AP`, `Loomx Node`) migrate to
`Loomx`. Configuration records `id.loomxNames` so subsequent explicit name edits
are preserved, including edits back to an old factory name. No reset is needed.

The default AP password is `loomx1234` on every board (`DEFAULT_AP_PASS` in
`wled00/const.h`). It applies to fresh and factory-reset boards. A password already
saved in `wsec.json`, including the old default `wled1234`, survives an update.
The controller never reports its saved password, so the Access point sheet leaves
the field empty and sends a password only when one is typed (8 to 63 characters).

Editing the node name (pencil on the home page, or Setup) also sets the AP SSID
to the same name and restarts the node. The AP password is kept. The AP name can
still be changed on its own afterwards, until the next node name edit.

The Wi-Fi dialog and overlaid Wi-Fi settings page start a scan with
`GET /json/net?scan=1` and poll with `scan=0`. The response retains `networks`
and adds `scan`: `running`, `complete`, or `error`. Empty completed scans are
valid. Repeated UI requests share the in-progress scan, and reconnect handling
waits until the results are collected. An abandoned browser releases that
protection after 15 seconds; the radio's scan timeout still reports a real error.

Regression coverage lives in `tools/wifi-test.js`, including the actual firmware
scan serializer compiled against the bundled ArduinoJson header with a fake
radio. Run `node --test tools/wifi-test.js` or the full `npm test` suite.

Hardware acceptance checks after flashing:

- Start with erased configuration, then repeat after a factory reset: confirm the
  AP SSID and `/json/info` device name are both exactly `Loomx`.
- Save distinct custom AP/device names and reboot or update firmware: confirm
  both names persist. A complete factory reset erases those saved settings.
- From AP setup, press Connect to Wi-Fi once: loading must continue until the
  network list or an error appears. Repeat while scanning and after completion.
- Select a secured network, enter its password, and join; also try an open
  network. Confirm the selected SSID and assigned IP in the UI and after reboot.
- Try unreachable/incorrect credentials and confirm fallback AP access; verify
  scans while disconnected, connected, and with multiple saved profiles.

## OTA update authorization

Installing a release and opening local firmware upload show an Update code
card. Enter the controller's four-digit Settings PIN. Incorrect
codes and retry cooldowns appear in the card and can be retried. Cancelling
keeps installation stopped. The code is not saved to browser storage.

The UI validates the code with `POST /loomx/security/unlock` and revalidates it
just before uploading, after download and checksum verification. This endpoint
authorizes the existing Settings PIN session without modifying configuration
and retains the firmware's PIN retry cooldown. The separate OTA passphrase
lock has been removed from the firmware and both settings screens. Legacy
`ota.lock`, `ota.lock-wifi`, `ota.pwd` and `ota.psk` fields are ignored and are
no longer saved. Update controls are directly available regardless of previous
browser enable/disable preferences. Regression tests are in
`tools/ota-code-test.js`.

Opening `http://<board>/#updates` goes to Setup, opens the OTA updates sheet and
starts the update check, also while a live stream is running. It installs
nothing and the Settings PIN is still required. Pages that cannot update a
controller themselves can link to it. Tests are in `tools/ota-link-test.js`.

## LED count indicator

Changing an output's pixel count lights its complete configured run in dim
white for two seconds, then fades it to black over one second. Further count
changes restart the indicator. Shrinking or deleting an output sends black
through the old driver before releasing it, so removed pixels do not stay lit.
The black frame covers the full old length and is sent twice, because no later
frame reaches the removed LEDs. All outputs are shown together for it, since the
parallel I2S driver transmits only once each of its outputs has a frame.
Zero-count digital outputs retain their pin, type, brightness and other settings
as disabled outputs; increasing from zero starts the same preview.

The firmware owns the timer and renders directly on the physical output, so the
indicator finishes after leaving the page and covers pixels omitted by segments
or LED maps. It temporarily shows at master brightness zero, retains configured
current limiting, and leaves saved brightness, locks, colors and stream settings
unchanged. After the fade, the underlying lighting or live stream resumes.
Booting with an unchanged count does not trigger a preview.

`tools/led-count-preview-test.js` compiles the actual preview timer, resize logic,
bus configuration and digital pixel writer with a simulated LED driver. After
flashing, check increasing and decreasing counts, rapid changes, zero and back,
reversed/RGBW outputs, and two outputs with different counts. Confirm the exact
lit length and fade on hardware, also with master brightness zero and live data.

## Output tests

Every test, Identify and color calibration sends one segment with its exact pixel
range and removes all other segments. Sending a color without a range only reaches
whatever segment 0 covers: with one segment per output (`light.aseg`, the stock LED
settings page), a restored preset or an interrupted output test, that was a single
output and the others stayed dark. Starting a home test also ends an output test
that is still flashing.

`tools/output-test-coverage-test.js` runs the page's real test code against the
firmware's real segment code for those cases. After flashing, check White on Home
with every output connected, then Test output on each one.

## Pixel counts and addresses

Each output card changes its count by 1 or 10 per press, or by typing. Rapid
presses are saved once.

VX4, VX8 and VX8i always have every output, and the firmware ignores a save that
lists fewer. Removing an output on the page therefore sets it to 0 pixels in its
place; adding one uses the first output with 0 pixels. `tools/output-removal-test.js`
covers this.

On a first boot the outputs follow each other (0-29, 30-59, ...), as the page and
live data expect. Firmware up to 1.0.32 started all of them at pixel 0, so they
mirrored each other, and saved that to `cfg.json`. Those boards keep it after an
update until a pixel count is saved once. `tools/default-outputs-test.js` runs the
first-boot setup with the VX4, VX8 and VX8i build flags.
