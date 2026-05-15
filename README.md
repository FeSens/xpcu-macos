# xpcu-macos

A Claude Code skill + drop-in patch that makes the **Xilinx Platform Cable USB II** (DLC10 / HW-USB-II-G / clones with Cypress FX2 inside) work on macOS arm64 and x86_64 with open-source `openFPGALoader`. No Vivado, no Xilinx Lab Tools, no Docker.

Covers the four distinct macOS-specific gotchas:

1. nixpkgs `openfpgaloader` (and any release ≤ v0.13.1) has **no** `xilinxPlatformCableUSB` driver — it was added post-tag.
2. The cable's Cypress FX2 boots with empty RAM and needs `xusb_xp2.hex` shoved into it on every plug-in.
3. macOS libusb returns `LIBUSB_ERROR_OVERFLOW` on bulk reads smaller than the endpoint's `wMaxPacketSize` (512 B). The XPCU driver issues 4-byte reads. Hence everything fails. A ~10-line patch fixes it.
4. `set_interface_alt_setting(0, 1)` fails with `LIBUSB_ERROR_OTHER` on macOS, leaving residual USB state that causes ~30–40 % per-call flakiness. A simple retry loop hides it.

## What's in this repo

| File | Purpose |
|---|---|
| `SKILL.md` | The Claude Code skill itself — descriptive enough that Claude can apply it to any user's environment (Nix, Homebrew, or arbitrary) and any Xilinx 7-series / Spartan / Zynq target. |
| `openfpgaloader-fx2-macos-overflow.patch` | The actual ~10-line patch to `src/fx2_ll.cpp`. Apply against upstream master commit `be5de3c` or later. |

## Install as a Claude Code skill

```sh
git clone https://github.com/FeSens/xpcu-macos.git
mkdir -p ~/.claude/skills/xpcu-macos
cp xpcu-macos/SKILL.md ~/.claude/skills/xpcu-macos/
```

After that, mentioning *Platform Cable USB II*, *DLC10*, *xpcu*, *xusb_xp2.hex*, or `LIBUSB_ERROR_OVERFLOW` from openFPGALoader in any new Claude Code session triggers it. Claude will walk you through the setup.

## Use without Claude

`SKILL.md` is plain markdown — read it top-to-bottom and follow the manual steps. Drop-in Nix snippet and Homebrew build instructions are both included.

## Why a separate repo

This is the cable-side workaround in isolation, useful for any Xilinx FPGA project that uses a DLC10 from a Mac. The board-specific bring-up that originally surfaced these issues (Inspur YPCB-00338 Kintex-7 accelerator with openXC7) is at <https://github.com/FeSens/inspur-adventures>.

## Upstream status

The patch is upstreamable as-is — harmless on Linux (uses 512 B of stack vs 4 B). I'll submit it to `trabucayre/openFPGALoader` when this stabilises. Until then, vendor it via `overrideAttrs.patches` (Nix) or `git apply` (everything else).

## License

The skill text and patch are MIT. The `xusb_xp2.hex` firmware is Xilinx-proprietary and **not** included — fetched at use time from a community mirror.
