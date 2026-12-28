<h1 align="center">bloodfetch</h1>

<p align="center">Your system's logo as a glass, filled with blood as high as your memory is in use.<br>One small Linux program, written in <a href="https://github.com/anomalyco/blood">Blood</a>.</p>

<p align="center"><img src="docs/beat.gif" width="760" alt="bloodfetch --beat: the Arch logo as pixel glass, blood sloshing inside at the height of memory use, next to system facts and a running heartbeat"></p>

## Speed

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/speed-dark.svg">
  <img src="docs/speed-light.svg" width="760" alt="Median time per run: bloodfetch 0.41 ms, bloodfetch with nothing remembered 1.35 ms, fastfetch 2.88 ms">
</picture>

| | bloodfetch | fastfetch 2.73.1 |
| --- | ---: | ---: |
| Median time per run | **0.41 ms** | 2.88 ms |
| Program size | **485 KiB**, static | 1995 KiB, plus shared libraries |

<details>
<summary>How it was measured</summary>

<br>

`bbench -N` on one laptop, runs back to back, output to `/dev/null`: `bloodfetch --force`, `bloodfetch --force --no-cache`, and fastfetch with similar modules:

```sh
fastfetch --pipe false -c none -s title:os:host:kernel:uptime:packages:shell:display:wm:terminal:cpu:gpu:memory:swap:disk:battery
```

The two do not print exactly the same facts. After a pause both take longer, because caches and the processor have gone to sleep. On a laptop, the first run in two minutes also waits about 6 ms for the battery.

</details>

**Where the time goes, and does not:**

- **The compiler draws the logos.** Each one is a formula that Blood turns into tables of light and shadow while building. At run time a pixel is a lookup.
- **Nothing is started.** Facts come from `/proc`, `/sys` and one `statvfs` call.
- **Slow answers are remembered** in `~/.cache/bloodfetch`: package counts and GPU names until something they depend on changes, CPU and machine names until the next boot, the battery for two minutes.
- **No option-parsing library.** Reading the few options by hand made the program a third smaller.

## Install

For x86-64 Linux:

```sh
curl -fLO https://github.com/chpetri/bloodfetch/releases/latest/download/bloodfetch-linux-x86_64
curl -fLO https://github.com/chpetri/bloodfetch/releases/latest/download/SHA256SUMS.txt
sha256sum -c SHA256SUMS.txt
install -Dm755 bloodfetch-linux-x86_64 ~/.local/bin/bloodfetch
```

## Use

<p align="center"><img src="docs/logos.png" width="760" alt="Arch, Debian, Fedora, Manjaro, Ubuntu and the drop, in the themes blood, yami, venom, gold, void and blood"></p>

| Command | |
| --- | --- |
| `bloodfetch` | the logo of your system; its family's or a drop if there is none |
| `bloodfetch --logo drop` | or `arch`, `debian`, `fedora`, `manjaro`, `ubuntu` |
| `bloodfetch --theme yami` | or `blood`, `venom`, `gold`, `void` |
| `bloodfetch --beat` | let the heart beat until Ctrl-C |
| `bloodfetch --no-art` | facts only |
| `bloodfetch --plain` | plain text, as when piped or with `NO_COLOR` |
| `bloodfetch --demo` | made-up facts, so a screenshot gives nothing away |

It counts pacman and Flatpak packages, and needs a terminal with 24-bit colour.

## Build

With Blood 0.0.25 and Clang 16 or newer:

```sh
blood test
blood build --release --opt s --lto full -o bloodfetch
```

The release binary is also linked against musl and built with a profile from real runs (`--pgo`).

[MIT](LICENSE). The logos belong to their projects.
