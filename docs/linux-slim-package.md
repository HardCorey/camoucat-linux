# Linux-only slim package

This fork ships one target: a Linux browser for crawling, with identities
drawn as `os="linux"`. Everything below is unreachable weight in that
package — removing it changes no value a page can read on a Linux identity.

## What `make package-linux` leaves out

| Removed | Where | Why it is unreachable |
|---|---|---|
| Font groups `M`, `W`, `MW` | `Makefile` (`--fonts linux`) | On Linux, fontconfig is handed exactly the claimed OS's group directories (see `browser/bundle/FONTS-README.txt`): `L`, `LM`, `LW`, `LMW`. The other groups are never on the search path. |
| Language packs outside `LINUX_LOCALES` | `Makefile`, `scripts/package.py --locales` | Only the listed locales are baked into `omni.ja`. A drawn locale outside the list reads the base (en-US) browser strings. |
| uBlock Origin (opt-in, `WITH_UBO=0`) | `scripts/package.py --without-ubo` | Only when the driver also passes `exclude_addons`; the default stays bundled. |
| `.symtab` of every ELF binary | `scripts/package.py` (`strip_elf_files`, Linux packages only) | `--disable-debug-symbols` already keeps DWARF out; this drops the remaining symbol table `libxul.so` ships. Nothing consumes it with the crash reporter off. |
| `crashreporter`, `minidump-analyzer`, `updater`, `pingsender` | `assets/base.mozconfig` (disabled at build) + `UNNEEDED_PATHS` (belt and braces) | A headless crawler never uses them. |

`LINUX_LOCALES` (tier 1 + tier 2, en-US is the base locale and never an XPI):

```
en-GB zh-CN zh-TW zh-HK es-ES es-MX fr de ja ko pt-BR pt-PT ru ar it hi-IN nl pl tr vi th id
```

The macOS and Windows package targets keep their previous behaviour (all
font groups, all locales, uBO bundled).

## What is deliberately kept

- `gfxtest` — dropping the GPU probe empties `nsIGfxInfo` and the driver
  blocklist then refuses every WebGL context
  (`browser/tests/playwright/patches/gfx-probes-packaged.py`).
- WebRTC, WebGL, canvas and the fontconfig directory — their absence or
  abnormal answers are exactly what high-risk checks fingerprint.
- All `L*` font groups and `bundle/fontconfig` — a Linux identity's fonts
  must render as stock Ubuntu does.
- uBlock Origin by default — the launchers load `addons/UBO/` from beside
  the binary unless the caller excludes it.

## Building

```bash
cd browser
make package-linux arch=x86_64
# narrower locale set, or no bundled uBO:
make package-linux arch=x86_64 LINUX_LOCALES="zh-CN zh-TW fr de"
make package-linux arch=x86_64 WITH_UBO=0
```

Find what is actually large before and after (run inside the extracted
package):

```bash
du -sh * | sort -hr
du -sh fonts/* | sort -hr
```

## Requirements on the crawler side

- Fix `os="linux"` on every launch. A Windows/macOS identity drawn on this
  package finds no `M`/`W`/`MW` faces; that is the fork's contract, not a
  fallback to paper over.
- If you built with `WITH_UBO=0`, pass `exclude_addons` for the default
  addon so the launcher does not look for `addons/UBO/`.
- Keep `locale` inside `LINUX_LOCALES` (or accept en-US browser strings
  for an identity outside it).

## Smoke test

After packaging, launch one Linux identity, load a page, and check that
fonts render and WebGL answers:

```python
from camoucat.sync_api import Camoucat

with Camoucat(os="linux", locale="en-US") as browser:
    page = browser.new_page()
    page.goto("https://example.com")
    print(page.evaluate("() => [document.fonts.size, !!document.createElement('canvas').getContext('webgl2')]"))
```
