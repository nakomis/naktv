# NakTV — a launcher app for the LG TV, starting with the 3D printer camera

<img src="docs/logo.png" alt="NakTV logo" width="200" align="right"/>

Remotes have a Netflix button. Mine has a NakTV button. It opens a tabbed app
on the 77" LG, and the first tab shows the 3D printer's camera full-screen, so a
print can be watched from the sofa.

## Support

If you find this useful, please consider buying me a coffee:

[![Donate with PayPal](https://www.paypalobjects.com/en_GB/i/btn/btn_donate_SM.gif)](https://www.paypal.com/donate?hosted_button_id=Q3BESC73EWVNN&custom=naktv)

## Table of Contents

<!-- toc -->

- [Architecture Diagram](#architecture-diagram)
- [What it does](#what-it-does)
- [Repository layout](#repository-layout)
- [Adding a tab](#adding-a-tab)
- [Why it's built the way it is](#why-its-built-the-way-it-is)
- [Setting up the TV](#setting-up-the-tv)
- [Building and installing](#building-and-installing)
- [Android TV](#android-tv)
- [iOS and macOS](#ios-and-macos)
- [Testing](#testing)
- [CI and releases](#ci-and-releases)
- [Architecture Diagrams](#architecture-diagrams)
- [Support](#support)

<!-- tocstop -->

## Architecture Diagram

![Architecture](docs/architecture/naktv.svg)

## What it does

- **Tab strip** across the top. It is up when the app opens and whenever a key
  is pressed, and fades after four seconds so the picture has the whole screen.
  While it is hidden a keypress only brings it back; while it is up, Left and
  Right change tab and Down dismisses it. Back exits. The Magic Remote pointer
  works too.
- **Printer Cam** shows OctoPrint's mjpg-streamer feed scaled to fill the
  screen. It reconnects after a dropout, falls back to polling single frames
  if the stream keeps failing, and retries the stream every five minutes.
  While a camera tab is on the MJPEG fallback rather than H.264, a small
  `MJPEG` pill sits in the bottom-right corner, so a jerky picture reads as
  the fallback rather than a fault.
- **Camera feeds let go in the background.** When the app is hidden — another
  input or app in front of it — a camera tab closes its websocket to go2rtc
  (or its MJPEG stream) and releases the MediaSource, rather than streaming to
  a TV nobody is watching. Once it has been back in front for a second it
  reconnects with a fresh MediaSource, showing `Reconnecting…` until the
  picture returns.
- **Elegoo** shows the resin printer (a Mars 5 Ultra) via cthulhu's camera
  service, with the same reconnect/fallback behaviour, and a status overlay
  from cthulhu's `/api/status` — job, layer count and progress rather than
  OctoPrint's temperatures. The overlay hides quietly if cthulhu can't be
  reached; the video keeps playing regardless.
- **No screen saver.** The app vetoes webOS's screen saver, which would
  otherwise cover a static-looking feed after a few idle minutes.
- The **NakTV button** lives in [tv-remote](https://github.com/nakomis/tv-remote)
  and launches the app over SSAP (`ssap://system.launcher/launch`).

## Repository layout

```
app/                 The webOS app: Vite + React + TypeScript, plain CSS
  src/shell/         Tab strip, key handling, auto-hide
  src/tabs/          One directory per tab, plus registry.ts
  src/webos/         webOS platform glue (screen-saver veto)
  webos/             appinfo.json and launcher icons, copied into dist/
android/             A thin Kotlin WebView shell hosting the same app on Android TV
apple/               A thin Swift WKWebView shell hosting it on iOS, iPadOS and macOS
infra/               CDK: GithubCiStack, the OIDC role CI assumes
feed/                go2rtc, ffmpeg and librespot: the muxed camera + Spotify stream
scripts/install-tv.sh       Build, sideload and relaunch on the LG
scripts/install-android.sh  Build, sideload and relaunch on Android TV
scripts/install-apple.sh    Build and install on a Mac, an iPhone/iPad or the Simulator
docs/                Logo, candidates and architecture diagrams
```

## Adding a tab

Write a component under `app/src/tabs/<name>/` and add one entry to
`app/src/tabs/registry.ts`. Only the active tab is mounted, so a tab starts its
work on mount and must release streams and timers on unmount.

## Why it's built the way it is

The LG B3 runs webOS 23, whose browser engine is **Chromium 108** (from the
TV's own user agent). That rules some things out:

- **No Tailwind 4.** It needs Chrome 111+. The CSS is plain and sized in `vh`.
- **No ES modules.** A sideloaded app loads from `file://`, where the origin is
  `null`, and Chromium refuses module scripts from a null origin. The bundle is
  built as one IIFE, and a small Vite plugin turns the tags into a classic
  `<script defer>`. The symptom when this goes wrong is a black screen.
- **IPs, not `.local` names.** webOS doesn't reliably resolve mDNS.
- **A cleartext LAN port for the camera.** The `*.home.nakomis.com` vhosts need
  an mTLS client certificate, which a sideloaded app cannot present, so
  mjpg-streamer is exposed on Mace at `:9151` for the LAN only (Leia's `:8090` until Nov 2026).

## Setting up the TV

1. Install **Developer Mode** from the LG Content Store and sign in with an LG
   developer account.
2. Turn on **Dev Mode Status** (the TV restarts), then turn on **Key Server**
   and note the passphrase.
3. On the Mac, register the TV as `b3` and fetch its key:

   ```sh
   cd app && pnpm install
   pnpm exec ares-setup-device          # name b3, IP 172.29.0.19, port 9922
   pnpm exec ares-novacom --device b3 --getkey
   ```

Developer Mode sessions expire after about 50 hours unless they are reset, and
an expired session takes the sideloaded apps with it. Luke, Leia and Cal each
reset the session every twelve hours, staggered four hours apart (see
`home-servers`). The token they use is kept in SSM at
`/naktv/devmode-session-token` in the prod account. If Developer Mode is ever
set up from scratch the token changes, so it has to be written again:

```sh
# ares-novacom prints an "[Info] Set target device" line on stdout, so keep
# only the hex token line. Don't echo it: it re-arms the TV's dev mode.
TOKEN=$(pnpm exec ares-novacom --device b3 --run 'cat /var/luna/preferences/devmode_enabled' \
  | grep -E '^[0-9a-f]{32,}$' | tail -1)
aws ssm put-parameter --profile nakom.is-admin --region eu-west-2 \
  --name /naktv/devmode-session-token --type SecureString --overwrite --value "$TOKEN"
```

The reset endpoint answers `{"result":"success","errorCode":"200",…}` when it
works.

## Building and installing

```sh
cd app
pnpm install
pnpm dev                     # in a desktop browser; Esc stands in for Back
pnpm run install-tv          # build, package, sideload and relaunch on the TV
../scripts/install-tv.sh --latest   # install the newest GitHub Release instead
```

Set `TV_DEVICE` to target a device other than `b3`.

To debug on the TV, run `pnpm exec ares-inspect --device b3 --app com.nakomis.naktv`
and open the URL it prints in Chrome.

## Android TV

The same web app also runs on an Android TV (tested on a Sony BRAVIA
KD-49XH81), inside a small Kotlin WebView shell in `android/` — see that
directory and its build for how the two platforms diverge (mainly: Back has to
be forwarded into the page by hand, and `window.close()` has to be redirected
to actually finish the Activity).

To enable ADB debugging on the Bravia (or any Android TV):

1. **Settings → Device Preferences → About**, then select **Build** and tap it
   seven times to unlock Developer options.
2. Back out to **Device Preferences → Developer options** and turn on
   **ADB debugging** (also **USB debugging** shows as **Network debugging** or
   similar on some sets — enable whichever grants a TCP endpoint).
3. From the Mac:

   ```sh
   adb connect <tv-ip>:5555   # accept the prompt on the TV the first time
   ```

Then build, sideload and launch:

```sh
cd app
pnpm run install-android                       # device 172.29.0.13:5555
TV_DEVICE=<ip>:5555 pnpm run install-android    # a different device
```

This builds the web app exactly as `install-tv` does, copies `app/dist` into
`android/app/src/main/assets/www/` (git-ignored — always regenerated), runs
`android/gradlew assembleDebug`, then `adb install -r` and launches it. The
APK is debug-signed; nothing here is published anywhere, so that's fine for
sideloading.

The Gradle build wants a JDK the Android Gradle Plugin accepts —
`android/.tool-versions` pins one via asdf. Point `local.properties`
(git-ignored, one line: `sdk.dir=...`) at the Android SDK if it isn't at the
default macOS location.

## iOS and macOS

The same web app runs on iPhone, iPad and the Mac, inside a small Swift
WKWebView shell in `apple/`. The Xcode project is generated from
`apple/project.yml` by [XcodeGen](https://github.com/yonaskolb/XcodeGen)
(`brew install xcodegen`); the generated `NakTV.xcodeproj` is git-ignored.

```sh
scripts/install-apple.sh mac                   # build, copy to /Applications, launch
scripts/install-apple.sh ios                   # the one connected iPhone/iPad
scripts/install-apple.sh ios "Martin's iPad"   # a named device, or its UDID
scripts/install-apple.sh sim                   # iOS Simulator (iPhone 17 Pro)
```

Like the Android build, this builds the web app, copies `app/dist` into
`apple/www/` (git-ignored), then runs `xcodegen` and `xcodebuild`. The full
build log goes to `/tmp/naktv-apple-build.log`.

These builds are installed directly, never through the App Store — they rely
on WebKit preferences Apple doesn't publish (see below), which App Review
would refuse.

- **Signing.** `apple/Config/NakTV.xcconfig` sets team `62YFUFBSFX`. The Mac
  app is signed with the Developer ID certificate. Built here it runs here;
  to copy it to another Mac, notarise it first —
  `NAKTV_NOTARY_PROFILE=<profile> scripts/install-apple.sh mac`, after
  storing credentials once with `xcrun notarytool store-credentials`. The iOS app uses automatic signing: Xcode must be signed in to the
  team's Apple ID, and `-allowProvisioningUpdates` lets it make the
  development certificate and profile, and register the device, first time
  round. Override either in `apple/Config/Local.xcconfig` (git-ignored).
- **iOS 17.1 or later on an iPhone.** iPhone WebKit has no classic
  `MediaSource`, so the player uses `ManagedMediaSource` there (iPad and Mac
  have both, and use the classic one). Before 17.1 an iPhone gets the MJPEG
  fallback.
- **No sound.** The feeds carry the TV's soundtrack; the Apple builds keep
  the player muted (a user script pins `muted` to true), so they show the
  picture only and leave whatever else is playing alone.
- **Back.** Escape on a keyboard is Back, as on the TVs. On a Mac it leaves
  full screen first, then closes the window (which quits); an iOS app doesn't
  quit itself, so on iOS it does nothing. Tap anywhere to bring the tab strip
  back, then tap a tab.
- **Debugging.** The page's console goes to the unified log, subsystem
  `com.nakomis.naktv`:
  `log stream --level info --predicate 'subsystem == "com.nakomis.naktv"'`.
  `NAKTV_PROBE=1 scripts/install-apple.sh …` also logs the player's state
  every five seconds; on a device, read it with
  `idevicesyslog -u <udid> -p NakTV` (`brew install libimobiledevice`). The
  web view is inspectable from Safari's Develop menu.

## Testing

```sh
cd app && pnpm lint && pnpm typecheck && pnpm test     # Vitest, 70% line floor
cd infra && pnpm typecheck && pnpm test                # Jest
```

## CI and releases

On a pull request, GitHub Actions lints, typechecks, tests and packages the app,
and tests and synthesises the infra. A merge to `main` computes the next version
from the shared deployment tracker, then:

- **publishes the `.ipk` as a GitHub Release** and records it as the prod
  deployment (the TV sits on the LAN, so installing it is still a manual
  `install-tv.sh --latest`);
- **deploys `GithubCiStack`** to sandbox, then to prod after approval, when
  `infra/` has changed.

Put `--bump-minor` or `--bump-major` in the PR title or description to bump
more than the patch number.

## Architecture Diagrams

`docs/architecture/naktv.drawio` is the source for the diagram above, and
`docs/architecture/feed.drawio` for the pipeline diagram in `feed/README.md`.
The SVGs are auto-regenerated on commit by the pre-commit hook in `.githooks/pre-commit`.

To activate the hook after cloning:

```bash
git config core.hooksPath .githooks
```

## Support

If you find this useful, please consider buying me a coffee:

[![Donate with PayPal](https://www.paypalobjects.com/en_GB/i/btn/btn_donate_SM.gif)](https://www.paypal.com/donate?hosted_button_id=Q3BESC73EWVNN&custom=naktv)
