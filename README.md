# Camoucat Linux

<p align="center">
  <img src="browser/assets/CamoucatLogo.svg" alt="Camoucat" width="120">
</p>

A lightweight, Linux-only fork of [Camoucat](https://github.com/daijro/camoucat)
(formerly Camoufox): an anti-detect Firefox for web scraping on Linux servers.
Every launch draws a fresh, internally consistent Linux identity and the
browser reports it from C++, so a page sees native values rather than
JavaScript overrides. Playwright drives it through an automation layer the
page cannot see.

This repository builds the browser. The Python/TypeScript launchers live in
[CamouBrowser/camoucore](https://github.com/CamouBrowser/camoucore); upstream
documentation is at [camoubrowser.com](https://camoubrowser.com).

## The contract of this fork

- **Linux identities only.** Fix `os="linux"` on every launch. The Linux
  package ships only the Linux font groups, so a Windows/macOS identity has
  no faces to render with.
- **Fixed locale list.** Only the locales in `LINUX_LOCALES`
  (`browser/Makefile`) are baked into the package; an identity outside the
  list reads en-US browser strings.
- Everything else — WebGL, WebRTC, canvas, fonts, the GPU probe — is kept
  exactly as upstream ships it. Their absence is fingerprintable.

See [docs/linux-slim-package.md](docs/linux-slim-package.md) for what is
trimmed and why.

## Quick start

```bash
pip install -U "camoucat[geoip]"
camoucat fetch
```

```python
from camoucat.sync_api import Camoucat

with Camoucat(os="linux", locale="en-US", headless=True) as browser:
    page = browser.new_page()
    page.goto("https://example.com")
```

Behind a proxy, add `proxy=...` and `geoip=True` so timezone, locale,
geolocation and the WebRTC IP match the exit IP. For many identities in one
browser, use `NewContext()` — also with `os="linux"`.

| Package | Install |
|---|---|
| Python ([PyPI](https://pypi.org/project/camoucat/)) | `pip install -U "camoucat[geoip]"` |
| TypeScript / Node.js ([npm](https://www.npmjs.com/package/camoucat)) | `npm install camoucat playwright-core` |

## How it works

1. The launcher (camoucore) draws a real device from BrowserForge's
   distribution, adds fonts, voices and a GPU seeded by that identity, and
   rejects combinations no real machine produces.
2. The identity reaches the browser as `CAMOU_CONFIG` (keys in
   [`browser/settings/properties.json`](browser/settings/properties.json));
   the patches read it through `MaskConfig` and answer from C++.
3. `NewContext()` gives one context its own identity through per-context
   setters sealed before page script runs.
4. Playwright talks to Juggler, whose page agent runs in an isolated world,
   so the page never sees automation code.

Spoofed (per identity): navigator and headers, screen/window, WebGL/WebGPU,
canvas/audio/CPU arithmetic, fonts, voices, media devices and codecs,
timezone/locale/`Intl`, geolocation, WebRTC IP. Left stock on purpose:
canvas pixels, text widths and the audio render — noise there is itself a
fingerprint (`ci/tribal-rules.yml`). Per-feature detail:
[docs/per-context-patches.md](docs/per-context-patches.md),
[docs/FONTS.md](docs/FONTS.md), [docs/input-dispatch.md](docs/input-dispatch.md).

The browser does not humanize input; each Playwright call becomes one native
event of the claimed OS, and pacing is the driver's (`humanize=True`).

## Building the Linux package

This repository is not the Firefox source: it fetches Firefox, copies in
[`browser/additions/`](browser/additions), applies
[`browser/patches/`](browser/patches) and builds. The build runs on Linux
(WSL does not work); install `ccache` first.

```bash
git clone https://github.com/HardCorey/camoucat-linux
cd camoucat-linux/browser
make dir                        # fetch Firefox, copy additions, apply patches
make bootstrap                  # one time: host packages and mach bootstrap
make build                      # ./mach build
make package-linux arch=x86_64  # slim Linux package (see below)
```

`make help` lists every target. Every build is optimized like stock Firefox
(Mozilla's PGO profile, cross-language LTO); ccache cannot cache the LTO
link, so an incremental build still relinks libxul.

### Slim Linux package

`make package-linux` differs from upstream in four ways (details and
rationale: [docs/linux-slim-package.md](docs/linux-slim-package.md)):

- `--fonts linux` — only the `L*` font groups; the `M`/`W`/`MW` faces are
  unreachable under a Linux identity.
- `--locales $(LINUX_LOCALES)` — only the fork's fixed locale list is baked
  into `omni.ja` (en-US is built in). Override on the command line:
  `make package-linux arch=x86_64 LINUX_LOCALES="zh-CN zh-TW fr de"`.
- `strip --strip-unneeded` on every ELF binary in the package.
- Optional `WITH_UBO=0` — do not bundle uBlock Origin; the driver must then
  pass `exclude_addons`.

Check the result before deploying:

```bash
du -sh * | sort -hr        # inside the extracted package
du -sh fonts/* | sort -hr
```

macOS/Windows targets keep upstream behaviour (all font groups, all locales).

### With Docker

```bash
cd browser
docker build -t camoucat-builder .
docker run -v "$(pwd)/dist:/app/dist" camoucat-builder --target linux --arch x86_64
```

## Development

| Task | Where |
|---|---|
| Rules every change must follow | [`AGENTS.md`](AGENTS.md) (incl. settled decisions in [`ci/tribal-rules.yml`](ci/tribal-rules.yml)) |
| Editing a patch | [`AGENTS.md`](AGENTS.md#changing-a-patch), [`docs/patch-upgrading-guide.md`](docs/patch-upgrading-guide.md) |
| Which tests to run | [`AGENTS.md`](AGENTS.md#testing), [`ci/README.md`](ci/README.md) |
| Contributing | [`CONTRIBUTING.md`](CONTRIBUTING.md) |

Branch off `main`; never commit to `main`. Changed `browser/scripts/` or
`ci/` code? Run its tests, e.g. `python3 -m pytest ci/tests -q`.

## Licensing

| Part | Licence |
|---|---|
| Browser (`browser/`) | [MPL-2.0](LICENSE) |
| `camoucat` release wrapper (`packages/camoucat/`) | MIT |
| Python/TypeScript drivers | MIT ([camoucore](https://github.com/CamouBrowser/camoucore)) |

Bundled fonts are listed in [`browser/bundle/FONTS-README.txt`](browser/bundle/FONTS-README.txt).

Upstream Camoucat is by [daijro](https://github.com/daijro) and contributors;
this fork additionally builds on LibreWolf, BetterFox, Ghostery and
BrowserForge. Full credits: [upstream README](https://github.com/daijro/camoucat#thanks).
