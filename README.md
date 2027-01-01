<h1 align="center">bloodfetch</h1>

<p align="center">Shows system facts next to your distro's logo. The logo is a glass, and the blood in it<br>rises with memory use. A small Linux program written in <a href="https://github.com/anomalyco/blood">Blood</a>.</p>

<p align="center"><img src="docs/beat.gif" width="760" alt="bloodfetch --beat: the Arch logo as pixel glass, blood sloshing inside at the height of memory use, next to system facts and a running heartbeat"></p>

## Speed

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/speed-dark.svg">
  <img src="docs/speed-light.svg" width="752" alt="Distribution of 3000 runs each: bloodfetch around 0.44 ms, bloodfetch --no-cache around 2.00 ms, fastfetch around 2.98 ms">
</picture>

| Command | Mean [ms] | Min [ms] | Max [ms] | Relative | Memory |
| :--- | ---: | ---: | ---: | ---: | ---: |
| `bloodfetch` | **0.44 ± 0.03** | 0.37 | 1.17 | **1.0** | 3.7 MiB |
| `bloodfetch --no-cache` | 2.00 ± 0.72 | 1.29 | 11.77 | 4.5 | 6.2 MiB |
| `fastfetch` | 2.98 ± 1.50 | 2.49 | 82.99 | 6.7 | 14.3 MiB |

The binary is static and takes 488 KiB. fastfetch takes 1995 KiB plus shared libraries.

<details>
<summary>Measure it yourself</summary>

<br>

[hyperfine](https://github.com/sharkdp/hyperfine) 2.0.0 on one laptop, fastfetch 2.73.1 with similar modules:

```sh
hyperfine -N -w 50 -r 3000 'bloodfetch --force' 'bloodfetch --force --no-cache' \
  'fastfetch --pipe false -c none -s title:os:host:kernel:uptime:packages:shell:display:wm:terminal:cpu:gpu:memory:swap:disk:battery'
```

The two programs don't print exactly the same facts. The runs were back to back. After a pause both take longer, because caches and the processor have gone to sleep. On a laptop, bloodfetch asks the battery at most every two minutes, and that run takes about 6 ms longer.

</details>

The logos are formulas. Blood turns them into tables of light and shadow while compiling, so drawing a pixel is a table lookup. The facts come from `/proc`, `/sys` and one `statvfs` call, and bloodfetch never starts another program.

Slow answers are cached in `~/.cache/bloodfetch`. Package counts and GPU names stay until something they depend on changes, CPU and machine names until the next boot, and the battery for two minutes.

## Install

For x86-64 Linux:

```sh
curl -fLO https://github.com/Project-Sanguine/bloodfetch/releases/latest/download/bloodfetch-linux-x86_64
curl -fLO https://github.com/Project-Sanguine/bloodfetch/releases/latest/download/SHA256SUMS.txt
sha256sum -c SHA256SUMS.txt
install -Dm755 bloodfetch-linux-x86_64 ~/.local/bin/bloodfetch
```

## Use

<p align="center"><img src="docs/logos.png" width="760" alt="Arch, Debian, Fedora, Manjaro, Ubuntu and the drop, in the themes blood, yami, venom, gold, void and blood"></p>

| Command | |
| --- | --- |
| `bloodfetch` | your distro's logo, or its parent's, or a drop if neither has one here |
| `bloodfetch --logo drop` | or `arch`, `debian`, `fedora`, `manjaro`, `ubuntu` |
| `bloodfetch --theme yami` | or `blood`, `venom`, `gold`, `void` |
| `bloodfetch --beat` | animate it until Ctrl-C |
| `bloodfetch --no-art` | facts only |
| `bloodfetch --plain` | plain text, the default in a pipe, with `NO_COLOR` or with `TERM=dumb` |
| `bloodfetch --demo` | made-up facts, for screenshots that show nothing about your machine |

You need a terminal with 24-bit colour. Of the package managers, only pacman and system-wide Flatpak are counted, so on Debian, Ubuntu and Fedora the package line is missing unless you use Flatpak. None of those three has been tested yet.

## Build

With Blood 0.0.25 and Clang 16 or newer:

```sh
blood test
blood build --release --opt s --lto full -o bloodfetch
```

<details>
<summary>Build the release binary</summary>

<br>

The release is linked against musl and optimised with a profile from real runs. These commands need Arch's `musl` package and `llvm-profdata` from the same LLVM as your Clang. Another distro may keep musl in a different folder.

```sh
T=$(mktemp -d)
mkdir -p $T/musl/usr/lib $T/musl/usr/include
ln -s /usr/lib/musl/lib $T/musl/usr/lib/x86_64-linux-musl
ln -s /usr/lib/musl/include $T/musl/usr/include/x86_64-linux-musl
export BLOOD_CPU=generic BLOOD_MUSL_SYSROOT=$T/musl

# musl can't write a profile, so this build uses glibc
blood build --release --opt 2 --lto full --pgo generate=$T/pgo -o $T/bloodfetch
for i in $(seq 12); do
  for logo in system drop debian; do $T/bloodfetch --force --logo $logo; done
done >/dev/null
llvm-profdata merge -o $T/profile $T/pgo/*.profraw

blood build --release --opt s --lto full --target x86_64-unknown-linux-musl --pgo use=$T/profile -o bloodfetch
```

Blood warns about stale functions in the profile, because the two builds use different `--opt` levels. With `--opt s` in both, the binary was 67 KiB larger and about 2 % faster.

</details>

[MIT](LICENSE). The logos belong to their projects.
