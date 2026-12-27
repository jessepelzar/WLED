# Get the Loomx controller code

This is the firmware for the VX4, VX8 and VX8i controllers: WLED with the Loomx
web page. The code is on the `loomx` branch, which is the one you see first.

| Board | Controller | Build name |
|---|---|---|
| VX4 | QuinLED Dig-Quad v3, 4 outputs | `vx4` |
| VX8 | QuinLED Dig-Octa Brainboard-32-8L v1 and v2, 8 outputs | `vx8` |
| VX8i | QuinLED Dig-Octa Brainboard-32-8L v4, 8 outputs | `vx8i` |

Only want the finished firmware? Take it from
[Releases](https://github.com/jessepelzar/WLED/releases), or press
**Setup > OTA updates > Check for update** on the board's page.

## Download

**With Git** (needed to send changes back):

```sh
git clone https://github.com/jessepelzar/WLED.git loomx-controller
cd loomx-controller
```

**Without Git:** [download the ZIP](https://github.com/jessepelzar/WLED/archive/refs/heads/loomx.zip)
and unpack it. Good for reading and for building, not for sending changes.

## Build it on your computer

You don't have to: GitHub builds every change for you. To do it yourself, install
[Git](https://git-scm.com/downloads), [Node.js 20 or newer](https://nodejs.org) and
[Python 3](https://www.python.org/downloads/). Then, in the folder:

```sh
pip install -r requirements.txt
npm ci
npm test
pio run -e vx8i
```

The first build downloads the ESP32 tools and takes several minutes. The file is
then `build_output/release/Loomx_WLED_<version>_VX8i.bin`. Install it on the
board's page: **Setup > OTA updates > Advanced: install a local firmware file**.

## Where things are

- `loomx/ui/index.htm`: the Loomx page on the board
- `loomx/standalone.ini`: pins, Ethernet and memory of each board
- `wled00/`: the firmware itself (C++)
- `tools/*-test.js`: the tests, run with `npm test`
- `loomx/README.md`: how the Loomx parts work

## Send a change

1. Make a branch: `git checkout -b my-change`
2. Change the code, run `npm test`, and commit. The first line of the commit
   message appears in the changelog, so write it for the people using the boards:
   "Keep the brightness after a power cut", not "fix bug".
3. Push it: `git push -u origin my-change`. Without write access, press **Fork** on
   GitHub first and push to your copy.
4. Open a pull request to `loomx`. GitHub builds all three boards. Open the run
   under **Checks** and download `loomx-test-build` to try it on a board. Nothing is
   published yet.
5. When the pull request is merged, the update is published.

## What happens after a push to `loomx`

A merge or push to `loomx` starts [the build](https://github.com/jessepelzar/WLED/actions/workflows/loomx-release.yml):

1. It raises the version: 1.0.34 becomes 1.0.35. Put `[minor]` in a commit message
   for 1.1.0, or `[major]` for 2.0.0.
2. It adds the changes to [the changelog](CHANGELOG.md).
3. It runs the tests and builds VX4, VX8 and VX8i. If anything fails, it stops here
   and nothing is published.
4. It creates a [release](https://github.com/jessepelzar/WLED/releases) with the update
   file and the first-install file for each board, and their checksums.
5. It publishes the update. Boards offer it under **Setup > OTA updates**. Nothing
   installs by itself.

Changes to text files (`.md`) alone don't start a release. `[skip release]` in the
last commit message skips it too, and that change waits for the next release.

## License

WLED and this version of it are under the [EUPL 1.2](../LICENSE). You may use, change
and share the code. If you pass on a changed version, share its source under the same
license.
