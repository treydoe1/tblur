# T Blur

T Blur adds motion blur to clips and adjustment layers in Adobe Premiere Pro. It uses
optical flow to estimate how each part of the image moves between frames.

**[Download T Blur 0.7.1 for Mac](https://github.com/treydoe1/tblur/releases/download/v0.7.1/TBlur-0.7.1.pkg)** · [Release notes](CHANGELOG.md)

Requires Apple Silicon and macOS 11 or later. Tested in Premiere Pro 2027.
Other Premiere Pro versions and After Effects are untested.

| Source | Motion Vectors | Output |
| :---: | :---: | :---: |
| ![Checkerboard moving right over a stationary grid](docs/motion-vectors/source.png) | ![Red shows rightward motion against a white background](docs/motion-vectors/vectors.png) | ![The checkerboard blurs horizontally while the grid stays sharp](docs/motion-vectors/output.png) |

## Install and use

1. Quit Premiere Pro and After Effects, then run the downloaded `.pkg`. The installer
   replaces previous versions of T Blur and removes FlowBlur if installed.
2. Open Premiere Pro. Drag **Video Effects → T Blur → T Blur** onto a clip or adjustment layer.
3. In **Effect Controls**, adjust **Blur Amount**. Start at **0.5** for a 180° shutter.
   The example above uses **2.0**.

To see what T Blur detects, set **View** to **Motion Vectors** and scrub the clip.
Hue shows direction, stronger colour means faster motion, and white means no detected
motion. Adjust **Motion Sensitivity**, then switch back to **Output**.

## Controls

| Control | Default | What it does |
| --- | --- | --- |
| Blur Amount | 0.5 | Sets exposure in frame intervals. 0 disables blur. 1 equals a 360° shutter. The slider stops at 2, but you can enter up to 4. |
| Motion Sensitivity | 70 | Lower it to ignore small or uncertain movements. Raise it to pick up finer motion. Range 0–100. |
| Max Blur (%) | 15 | Limits streak length to a percentage of the frame’s longer side (0–50%). |
| Quality | Normal | Draft renders faster. High analyses motion in more detail and takes more samples. |
| Blend in Linear Light | On | Keeps bright highlights from darkening as they blur. |
| View | Output | Switches between the blurred image and the motion vectors. |
| Use Source Frame Rate | On | Uses adjacent source frames when the clip’s frame rate is much higher than the sequence’s. Turn it off to sample one sequence frame apart. |

## Known issues

- With 120 fps footage in a 24 fps sequence, previewing before export can change which
  frames T Blur samples, slightly changing the blur.
- Blur strength can pulse when the clip frame rate is slightly below the sequence rate,
  such as 23.976 fps in a 25 fps sequence.
- Slowed high-frame-rate clips can blur too much with Frame Blending or Optical Flow enabled.
- Nested sequences with speed changes are untested.

## Updates and removal

T Blur checks GitHub for updates when an app loads the plug-in, at most once every
24 hours. GitHub sees your IP address and T Blur version. Your footage and project
stay local. The update button opens the release page. Installation is manual.

To disable checks, run these commands and restart Premiere Pro. Delete `no-update-check`
to turn checks back on.

```sh
mkdir -p "$HOME/Library/Application Support/TBlur"
touch "$HOME/Library/Application Support/TBlur/no-update-check"
```

To uninstall, quit Premiere Pro and After Effects and run
[`./packaging/uninstall.sh`](packaging/uninstall.sh) from the repository root.
It removes T Blur and FlowBlur but leaves the update settings in place.

## Build from source

With the Xcode Command Line Tools and [stable Rust](https://rustup.rs) installed,
run these commands to build the plug-in and installer.

```sh
git clone https://github.com/treydoe1/tblur.git
cd tblur
./plugin/build.sh
./packaging/build_pkg.sh --no-build
```

The bundle and installer go in `dist/`. See the [bundle script](plugin/build.sh) for
signing options and the [installer script](packaging/build_pkg.sh) for notarization.

Run `cargo test --release` in both `core/` and `plugin/`.

For diagnostics, `touch /tmp/tblur-debug` logs renders to `/tmp/tblur-debug.log`.
Use `touch /tmp/tblur-no-gpu` to force CPU rendering on adjustment layers.
Delete either flag to undo it.

## Licence

Choose either the [MIT licence](LICENSE-MIT) or the [Apache License 2.0](LICENSE-APACHE).

Unless you explicitly state otherwise, any contribution you intentionally submit for inclusion
in T Blur is accepted under the same terms, dual-licensed as above, without any additional
terms or conditions.

T Blur is not affiliated with or endorsed by Adobe. Adobe, Premiere Pro and After Effects are
either registered trademarks or trademarks of Adobe in the United States and/or other countries.
