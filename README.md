# T Blur

T Blur is a free, open-source motion blur plug-in for Adobe Premiere Pro on Apple Silicon
(M-series) Macs. We actively develop T Blur and use it in our own edits.

**[Download T Blur 0.7.1](https://github.com/treydoe1/tblur/releases/download/v0.7.1/TBlur-0.7.1.pkg)** · Stable on M-series Macs running Premiere Pro 2027

T Blur uses dense optical flow to calculate **motion vectors** directly from your footage.
Each vector estimates how far a pixel moves between frames and in which direction. Faster
motion produces longer streaks, and different parts of the frame can blur in different
directions.

| Source | Motion Vectors | Output |
| :---: | :---: | :---: |
| ![Checkerboard moving to the right over a stationary grid](docs/motion-vectors/source.png) | ![Red shows rightward motion against a white background](docs/motion-vectors/vectors.png) | ![The checkerboard blurs horizontally while the grid stays sharp](docs/motion-vectors/output.png) |

In Premiere's Effect Controls, set **View** to **Motion Vectors** and scrub through the clip.
Hue shows direction, stronger colour means faster motion, and white means no detected motion.
Here, red shows the checkerboard moving right. Switch back to **Output** to see the blur.
The example uses a **Blur Amount** of 2.0.

## Requirements

- A Mac with an Apple M-series chip.
- macOS 11 or later.
- Adobe Premiere Pro. We test playback, ProRes exports and saved projects in Premiere Pro 2027.

## Install

1. Open the release page, <https://github.com/treydoe1/tblur/releases>, and download the
   `TBlur-<version>.pkg` attached to the latest release.
2. Quit Premiere Pro and After Effects. They load plug-ins only when they start.
3. Double-click the package and follow the installer's steps. The package is signed with an
   Apple Developer ID and notarized by Apple, so macOS opens it without a warning.
4. The installer copies `TBlur.plugin` to
   `/Library/Application Support/Adobe/Common/Plug-ins/7.0/MediaCore/`, replacing any earlier
   copy there. It also removes `FlowBlur.plugin` from that folder if FlowBlur is installed.
5. Start Premiere Pro. The effect is in the Effects panel under Video Effects, T Blur.

### Upgrading from FlowBlur

T Blur was called FlowBlur through version 0.6.0. The installer removes FlowBlur. If a
project lists FlowBlur as a missing effect, apply T Blur to those clips again.

### Uninstall

Quit Premiere Pro and After Effects, then run `packaging/uninstall.sh` from this repository as
your normal user:

```sh
./packaging/uninstall.sh
```

It asks for your password (through `sudo`), removes
`/Library/Application Support/Adobe/Common/Plug-ins/7.0/MediaCore/TBlur.plugin`, and removes
the installer receipt. It removes an installed FlowBlur the same way. It refuses to delete a
bundle that is not T Blur or FlowBlur. It leaves the update-check folder
`~/Library/Application Support/TBlur` in place and prints how to remove it.

## Build from source

You need:

- a Mac with Apple Silicon,
- the Xcode Command Line Tools (`xcode-select --install`), which provide `codesign`, `pkgbuild`,
  `productbuild` and the other tools the scripts use,
- a recent stable Rust toolchain (the crates use Rust edition 2024), for example from
  <https://rustup.rs>.

The first build downloads the Rust dependencies, including the Adobe plug-in bindings from
GitHub.

Get the source:

```sh
git clone https://github.com/treydoe1/tblur.git
cd tblur
```

Build the plug-in bundle:

```sh
plugin/build.sh
```

This compiles the effect in release mode and writes a code-signed bundle to
`dist/TBlur.plugin` at the top of the repository. It uses a "Developer ID Application" or
else an "Apple Development" signing identity if your keychain has one, and an ad-hoc signature
otherwise (Premiere Pro refuses unsigned plug-ins). The script installs nothing.

Build the installer package:

```sh
packaging/build_pkg.sh            # runs plugin/build.sh first
packaging/build_pkg.sh --no-build # packages the existing dist/TBlur.plugin
```

This writes `dist/TBlur-<version>.pkg`. The package is signed only if a "Developer ID
Installer" identity is in your keychain, and it is notarized only with `--notarize` (see below).

To install a bundle you built without making a package, copy it (a real copy, not an alias or
symlink) into the plug-in folder and restart Premiere Pro:

```sh
sudo cp -R dist/TBlur.plugin "/Library/Application Support/Adobe/Common/Plug-ins/7.0/MediaCore/"
```

Run the tests with `cargo test --release` in `core/` and in `plugin/`.

The repository has three parts:

- `core/`: the image-processing engine (optical flow and blur). It has no Adobe dependencies and
  includes a small command-line tool, `tblur-cli`, that processes PNG files.
- `plugin/`: the Premiere Pro effect, which reads frames from the host, calls the engine and
  writes the result.
- `packaging/`: the installer package build, its preinstall script, and the uninstall script.

### Signed and notarized release

A package that opens with a normal double-click needs an Apple Developer Program membership
with two certificates in your keychain, "Developer ID Application" (for the plug-in bundle)
and "Developer ID Installer" (for the package), and Apple's notary service.

Once, store your notary service credentials in the keychain under a profile name of your
choice (it asks for your Apple ID, team ID and an app-specific password; an App Store Connect
API key works too, see `xcrun notarytool store-credentials --help`):

```sh
xcrun notarytool store-credentials tblur-notary
```

Then build, sign, notarize and staple in one step:

```sh
packaging/build_pkg.sh --notarize tblur-notary
```

Before uploading anything, the script checks that the package is signed with a Developer ID
Installer identity and that the bundle in it is signed with a Developer ID Application identity,
the hardened runtime and a secure timestamp, and names any requirement that is missing. It fails
if Apple does not accept the package (and prints Apple's log), or if stapling or the Gatekeeper
check fails.

Settings, as environment variables:

- `TBLUR_SIGN_IDENTITY`: the identity `plugin/build.sh` signs the bundle with, as a name or
  SHA-1 hash (`security find-identity -v -p codesigning` lists them); `-` forces an ad-hoc
  signature. Without it, the first Developer ID Application identity is used, else the first
  Apple Development identity, else ad-hoc.
- `TBLUR_INSTALLER_IDENTITY`: the name of the identity the package is signed with; `-`
  leaves it unsigned. Without it, the first Developer ID Installer identity is used, else none.
- `TBLUR_NOTARY_PROFILE`: the same as `--notarize <profile>`.

A Developer ID signature carries the certificate holder's name and team ID, and anyone can read
them from the package and the bundle (`pkgutil --check-signature`, `codesign -dvv`).

## Parameters

**Blur Amount** (default 0.50, range 0 to 4): how long the virtual shutter stays open, as a
fraction of one frame interval. 0.5 corresponds to a 180-degree shutter and 1.0 to a 360-degree
shutter. 0 turns the blur off and passes the frame through unchanged.

**Motion Sensitivity** (default 70, range 0 to 100): how much of the detected motion is trusted.
Lower values smooth the motion field more, ignore motion the flow is less sure about, and ignore
small movements, so only clear, larger motion is blurred. Higher values also blur finer and
smaller motion. Lowering it never adds blur; 0 turns the blur off.

**Max Blur (%)** (default 15, range 0 to 50): the longest blur streak allowed, as a percentage
of the frame's longer side. Longer streaks are shortened to this length.

**Quality** (Draft, Normal, High; default Normal): the resolution at which motion is analysed
(a longer side of 384, 640 or 1024 pixels), how much work the optical flow does, and how many
samples the blur takes along each streak. Higher settings are slower.

**Blend in Linear Light** (default on): averages colours in linear light rather than on the
gamma-encoded values, which keeps bright highlights bright when they are smeared. Turn it off to
blend the encoded values directly.

**View** (Output or Motion Vectors; default Output): choose Motion Vectors to see which
movements T Blur picks up as you adjust Motion Sensitivity. Choose Output to see the blur.

**Use Source Frame Rate** (default on; Premiere Pro only): when a clip's own frame rate is
clearly higher than the sequence's (for example 119.88 fps footage in a 23.976 fps sequence),
T Blur compares the current frame with the clip's directly adjacent source frames instead of
the frames one sequence frame away, and scales the blur to match. Without this, such footage
would be compared with frames several source frames apart. Off, or when the
clip does not qualify (including adjustment layers, nested sequences and footage at or below the
sequence rate), the neighbouring frames are taken one sequence frame apart.

**Update notice** (a button, always last): the row is named `T Blur <version>` and the button
Release Notes, or, when the update check has found a newer release, the row is named "Update
available" and the button is named after that version. Clicking it opens the release page
in your browser and does nothing else. It does not affect rendering and cannot be keyframed.

## How motion vectors drive the blur

T Blur compares the brightness patterns in the current frame with those in the previous
and next frames. It estimates horizontal and vertical movement at the resolution set by
**Quality**, rejects scene cuts and filters out unreliable motion estimates.

T Blur then scales the motion vectors to the full frame size. For each pixel, it samples
colours along the vector and blends them into a streak. **Blur Amount** scales the length
of that streak, and **Max Blur (%)** caps it.

When T Blur is applied to an adjustment layer, the neighbouring frames are the composite of
the layers below, and they are fetched through Premiere Pro's GPU filter interface. The frames
are processed by the same engine as on the CPU path. Everywhere else, T Blur uses the standard
CPU effect path.

## Update check

When Premiere Pro or After Effects loads the plug-in, T Blur checks at most once every 24
hours whether a newer release exists. The same happens in any other program that loads the
plug-in, for example Adobe Media Encoder; the shared check time usually keeps them from all
checking.

- It makes one HTTPS request to github.com, asking for
  `https://github.com/treydoe1/tblur/releases/latest`, and reads only the address GitHub
  redirects to, which names the latest release's version. The request runs in the system
  `curl` program in the background, so loading the plug-in does not wait for it.
  A network monitor therefore shows the request as coming from `curl`. The request is made
  directly, so it does not go through a configured proxy; where direct connections are
  blocked, the check finds nothing.
- GitHub can see your IP address and the client name `TBlur/<version>`. Nothing about your
  projects, footage or computer is sent.
- Nothing is downloaded or installed. When the release is newer than the installed version,
  the About text and the last parameter row say so; installing it is up to you.
- The time of the last check and the latest version seen are kept in
  `~/Library/Application Support/TBlur/update-check`. The About text shows a newer release
  as soon as a check has found it, even in the same session; the parameter row changes the
  next time the plug-in is loaded.

To turn the check off (no request and no notice):

```sh
mkdir -p ~/Library/Application\ Support/TBlur && touch ~/Library/Application\ Support/TBlur/no-update-check
```

To turn it on again:

```sh
rm ~/Library/Application\ Support/TBlur/no-update-check
```

## Switches

Three files act as switches. Create them with `touch` and delete them to switch back. The two in
`/tmp` take effect on the next rendered frame, without restarting Premiere Pro; `/tmp` is
emptied when the Mac restarts.

- `/tmp/tblur-no-gpu`: turns the GPU path off, so adjustment layers also use the CPU path.
- `/tmp/tblur-debug`: writes one line per rendered frame to `/tmp/tblur-debug.log`. The
  file must be a regular file owned by you and not writable by other users, which is what
  `touch /tmp/tblur-debug` creates.
- `~/Library/Application Support/TBlur/no-update-check`: turns the update check off (see
  Update check). It is read each time the plug-in is loaded and stays across restarts.

## Known limitations

- Intel Macs are unsupported. We haven't tested other versions of Premiere Pro.
- On clips, previewing before export can change the blur slightly. In tests with 120 fps
  footage on a 24 fps timeline, T Blur sometimes used timeline frames instead of adjacent
  source frames after a preview. This also happens in 0.7.0.
- Clips that run slightly slower than the timeline (for example 23.976 fps footage on a 25 fps
  timeline) can show the blur strength changing about once a second.
- Slowed-down high-frame-rate clips that use Frame Blending or Optical Flow time interpolation
  get too much blur.
- Speed-changed nested sequences have not been tested.
- After Effects loads the effect, but it has not been tested there.

## Licence

T Blur is dual-licensed under either of

- the MIT licence (`LICENSE-MIT`), or
- the Apache License, Version 2.0 (`LICENSE-APACHE`),

at your option.

Unless you explicitly state otherwise, any contribution you intentionally submit for inclusion
in T Blur is accepted under the same terms, dual-licensed as above, without any additional
terms or conditions.

## Trademarks

T Blur is not affiliated with or endorsed by Adobe. Adobe, Premiere Pro and After Effects are
either registered trademarks or trademarks of Adobe in the United States and/or other countries.
