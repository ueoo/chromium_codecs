# chromium_codecs

Weekly macOS arm64 builds of Chromium with the proprietary media codecs
(H.264, AAC, HEVC).

The official Chromium snapshots are built with `proprietary_codecs=false`.
That switch is compile-time. This repo builds the revision of the latest
official arm64 snapshot with the GN args of the official snapshot builder
(`mac-arm64-archive-rel`) plus `proprietary_codecs=true ffmpeg_branding="Chrome"`.
No Google branding.

Source patches, in `patches/`:
- `chrome-check-severity.patch` makes the CHECKs that are "not fatal yet"
  (`NotFatalUntil`, `DUMP_WILL_BE_CHECK`, `DUMP_WILL_BE_NOTREACHED`) log the
  failure and write a dump, as in Google Chrome. Without it, a non-official
  build crashes on them. Example: an app that reads text through the macOS
  accessibility API made the browser abort in `ui/accessibility/ax_position.h`.
- `straight-vertical-tab-separator.patch` removes the two curved corners beside
  the vertical tab strip, so that the separator is one straight line. When the
  tab strip is collapsed below the toolbar, the line under the toolbar also
  spans the tab strip. With the glass window frame (macOS 26 and later),
  outside fullscreen, there is no outline line beside the tab strip, as in
  Chromium until 2026-11-30.
- `disable-omnibox-everywhere.patch` keeps the OmniboxEverywhere feature off,
  so that there is no "Search with Chromium" item in the macOS menu bar.
- `keep-browsing-history.patch` keeps the browsing history. Chromium deletes
  the history entries that are older than 90 days, and no setting changes
  this. The patch sets the limit to 36500 days (100 years). The same limit
  applies to the omnibox shortcuts and to the history imported from Safari.

If a new Chromium revision changes that code, a patch does not apply, and
the build stops at `fetch`.

## Download

The newest build: <https://github.com/ueoo/chromium_codecs/releases/latest/download/Chromium-arm64.zip>

The app has an ad-hoc signature only. A download with `curl` gets no
quarantine flag, so the app starts without a Gatekeeper prompt.

## How the build works

`build.sh` holds all build steps. It also runs on a local Mac:

```sh
./build.sh fetch <sha>   # depot_tools + shallow checkout of chromium/src + patches + gn gen
./build.sh build         # about 75 minutes on an M3 Max
./build.sh package Chromium-arm64.zip
```

`.github/workflows/build.yml` runs every Saturday on the free GitHub-hosted
runner (3 cores, 7 GB RAM). One job can run for 6 hours, and the build needs
more. The workflow is a chain of stages (`stage.yml`): each stage builds until
its time is up, and hands the work directory to the next stage as an artifact.
The last stage uploads `Chromium-arm64.zip`, and the `release` job publishes
it. The 4 newest releases are kept.

Start a build by hand: Actions → build → Run workflow. The `rev` input selects
a snapshot revision; the default is the latest one.
