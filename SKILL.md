---
name: xpcu-macos
description: Make a Xilinx Platform Cable USB II (DLC10 / HW-USB-II-G / Cypress-FX2-based) work on macOS arm64 (and x86_64) with the open-source openFPGALoader toolchain — covers the four distinct gotchas (missing driver in nixpkgs, Cypress FX2 firmware shove on every plug-in, libusb darwin bulk-read OVERFLOW, USB state flakiness) — use when the user mentions Xilinx Platform Cable USB II, DLC10, HW-USB-II-G, xpcu, xilinxPlatformCableUsb, xusb_xp2.hex, LIBUSB_ERROR_OVERFLOW from openFPGALoader, USB IDs 0x03fd:0x0013 or 0x03fd:0x0008, or asks how to flash any Xilinx 7-series / Spartan / Zynq part from macOS with an XPCU cable.
user-invocable: true
allowed-tools:
  - Read
  - Write
  - Edit
  - Bash
  - WebFetch
  - Glob
  - Grep
---

# Xilinx Platform Cable USB II (DLC10) on macOS

This skill makes the **Xilinx Platform Cable USB II** (Xilinx product code **DLC10** / **HW-USB-II-G**, plus the dozens of AliExpress/eBay clones) work on macOS for programming any Xilinx FPGA via JTAG, using only open-source tools — `openFPGALoader` + libusb. No Vivado, no proprietary Xilinx Lab Tools, no Docker.

It does **not** cover the FPGA-side toolchain (yosys / nextpnr-xilinx / prjxray / bitstream gen). That's a separate concern — pick openXC7 or the proprietary Vivado for that. This skill is only about getting the cable to talk JTAG from a Mac.

## Hardware identification

Plug the cable in and run `system_profiler SPUSBDataType` or `ioreg -p IOUSB -l | grep -E 'idVendor|idProduct'`. The cable should enumerate as:

| State | USB IDs | Meaning |
|---|---|---|
| Pre-firmware (just plugged in) | `0x03fd:0x0013` | Cypress FX2 with no firmware in RAM; cable can't drive JTAG yet |
| Post-firmware (after `--probe-firmware`) | `0x03fd:0x0008` | FX2 has the Xilinx JTAG firmware loaded; cable is operational |

If you see `0x04b4:0x8613` instead, it's a raw Cypress FX2 dev board with no Xilinx VID-renumeration — not a Platform Cable USB II. This skill doesn't apply.

If you see `0x0403:0x6010` (FTDI FT2232H) or `0x1d50:0x6018`, you have a different programmer (FT2232H-based clone, Tigard, Bus Blaster, etc.) and **don't need any of this** — those work out of the box with `openFPGALoader --cable ft2232` on macOS.

## Four gotchas, four fixes

The cable hits four distinct macOS-specific issues. They stack.

### Gotcha 1 — `nixpkgs.openfpgaloader` (and any release ≤ v0.13.1) has no XPCU driver

The `xilinxPlatformCableUSB` driver (`MODE_XPCU`) was added in upstream commit `db92a5a` (Feb 2025), **after** the v0.13.1 tag. nixpkgs as of Nov 2024 still ships v0.12.1. If you check the binary:

```sh
openFPGALoader --list-cables | grep -i xilinx
```

and you get nothing, your build is pre-`db92a5a`. You must build from upstream master.

### Gotcha 2 — The Cypress FX2 firmware needs to be shoved into the cable on every plug-in

Inside the cable is a Cypress FX2 (CY7C68013A): an 8051 with USB 2.0 in hardware. The FX2 boots into "renumeration mode" — minimal USB stack, no JTAG capability, advertising itself as `0x03fd:0x0013`. To make it do JTAG, you push a ~24 KB Intel-HEX firmware (`xusb_xp2.hex`) into its RAM via FX2 vendor command `0xA0` (write-firmware-then-reset). The 8051 boots into the new firmware, the cable disappears from USB for ~1 s, then comes back as `0x03fd:0x0008` with bulk endpoints and a custom JTAG protocol.

The firmware is volatile — every USB unplug wipes it. `openFPGALoader --probe-firmware /path/to/xusb_xp2.hex` handles loading it for you.

The firmware itself is Xilinx-proprietary. Historically shipped with ISE 14.7 at `$XILINX/ISE_DS/ISE/bin/lin64/xusb_xp2.hex` or with Vivado at `$VIVADO/data/xicom/xusb_xp2.hex`. If you don't have either installed, several community-maintained mirrors host it. A reliable one:

```
https://raw.githubusercontent.com/bwhite/fpga-image-registration/master/edk_project/install_drivers/linux_drivers/pcusb/xusb_xp2.hex
```

(23,542 bytes, SHA-256 starts with `4fe1a679`.)

### Gotcha 3 — macOS libusb returns `LIBUSB_ERROR_OVERFLOW` for short bulk reads

This is the actual root cause that took the longest to find. After firmware load, the XPCU driver does:

```cpp
ret = libusb_bulk_transfer(dev_handle, LIBUSB_ENDPOINT_IN | endpoint,
                           buff, len /* often just 4 bytes */,
                           &actual_length, 1000);
```

The cable's bulk-IN endpoint has `wMaxPacketSize = 512` (USB 2.0 high-speed default). On Linux, libusb cheerfully reads 4 bytes from the cable's 512-byte packet and returns them. **On macOS**, libusb's darwin backend (which uses `IOUSBHostPipe::ioRead`) returns `LIBUSB_ERROR_OVERFLOW` because IOKit's bulk-read primitive requires the host buffer be sized in multiples of the endpoint's max packet — short reads aren't expressible cleanly. Linux's libusb (built on `usbfs`) doesn't have that constraint.

Symptom in the openFPGALoader output:

```
FX2 read error: LIBUSB_ERROR_OVERFLOW
- 0 -> 0x00000000
JTAG init failed with: TDO is stuck at 0
```

You see firmware-load success ("Loading firmware: 100% Done"), the cable's internal CPLD version reads work, but every JTAG IDCODE read returns `OVERFLOW` and the driver reports zero bits.

**Fix:** ~10-line patch in `src/fx2_ll.cpp::read()` that bounces small reads through a 512-byte stack buffer. Full diff in `openfpgaloader-fx2-macos-overflow.patch` in this repo (or inlined below).

There's a sibling failure: `libusb_set_interface_alt_setting(dev_handle, 0, 1)` returns `LIBUSB_ERROR_OTHER` on macOS (we think because IOKit requires the kernel-side interface to be in a state the FX2 firmware doesn't put it into). The driver already `printWarn`s and continues, but the residual state from that failure causes ~30–40 % per-call USB flakiness later (see Gotcha 4).

### Gotcha 4 — Per-call flakiness, ~30–40 % failure rate even after patching

After all of the above, single openFPGALoader invocations fail with `Error: no device found` or bogus chain-walk results about 1 in 3 times. Empirical testing at 750 kHz, 1 MHz, 3 MHz, and 6 MHz TCK shows the failure rate is **frequency-independent** — it's not signal integrity, it's residual USB-endpoint state from the failed `set_interface_alt_setting(0, 1)` at the start of every session.

**Fix:** retry up to 5× in your Makefile / shell wrapper. Each retry includes a fresh firmware load, which resets the FX2 — so eventually you hit a clean session. Empirically lands within 1–2 retries.

## Setup — recommended (Nix)

If you're already using a Nix flake for your FPGA toolchain (e.g. openXC7), add this to your `flake.nix`:

```nix
{
  inputs = {
    nixpkgs.url = "github:NixOS/nixpkgs/nixos-unstable";
  };

  outputs = { self, nixpkgs, ... }:
    let
      forAllSystems = nixpkgs.lib.genAttrs [ "aarch64-darwin" "x86_64-darwin" "aarch64-linux" "x86_64-linux" ];
    in {
      devShells = forAllSystems (system:
        let
          pkgs = nixpkgs.legacyPackages.${system};
          openfpgaloader-xpcu = pkgs.openfpgaloader.overrideAttrs (old: {
            version = "git-be5de3c";
            src = pkgs.fetchFromGitHub {
              owner = "trabucayre";
              repo  = "openFPGALoader";
              rev   = "be5de3c59667a73df810a6791b68ed71ef4a0212";
              hash  = "sha256-F8yddHA4yTGJCMZmtv/Adhts0Dv2yv8yfdI+73dKS1k=";
            };
            patches = (old.patches or []) ++ [ ./openfpgaloader-fx2-macos-overflow.patch ];
          });
        in {
          default = pkgs.mkShell {
            buildInputs = [ openfpgaloader-xpcu ];
          };
        });
    };
}
```

Copy `openfpgaloader-fx2-macos-overflow.patch` from this repo next to your `flake.nix`. Then:

```sh
nix develop
openFPGALoader --list-cables | grep -i xilinx     # expect: xilinxPlatformCableUsb  0x03fd:0013
```

The `be5de3c` commit pin is upstream master as of early 2026; bump to whatever is current when you use this. The patch applies cleanly against any commit that touches `src/fx2_ll.cpp`'s `FX2_ll::read()` — if it doesn't, the openFPGALoader maintainer probably accepted it upstream and you can drop it.

## Setup — Homebrew (no Nix)

```sh
brew install libusb libftdi cmake hidapi pkg-config
git clone --branch master https://github.com/trabucayre/openFPGALoader.git
cd openFPGALoader
git checkout be5de3c    # or master if you're feeling lucky
curl -O https://raw.githubusercontent.com/<this-repo>/main/openfpgaloader-fx2-macos-overflow.patch
git apply openfpgaloader-fx2-macos-overflow.patch
mkdir build && cd build
cmake -DCMAKE_INSTALL_PREFIX="$HOME/.local" ..
make -j && make install
$HOME/.local/bin/openFPGALoader --list-cables | grep -i xilinx
```

## Obtain the FX2 firmware

```sh
mkdir -p firmware
curl -fsSL -o firmware/xusb_xp2.hex \
  https://raw.githubusercontent.com/bwhite/fpga-image-registration/master/edk_project/install_drivers/linux_drivers/pcusb/xusb_xp2.hex
shasum -a 256 firmware/xusb_xp2.hex
# expected: 4fe1a679efcc7ed7c01e738beaf29d8a1f1201731780dfc026f724a88aee527a
```

## First detect

With the cable plugged into the Mac and into a **powered** target board (cable's status LED should be green — orange means target unpowered or VREF disconnected):

```sh
openFPGALoader --cable xilinxPlatformCableUsb \
               --probe-firmware firmware/xusb_xp2.hex \
               --detect
```

Expected (success):

```
Loading firmware: [==================================================] 100.00%
Done
Waiting reload: [==================================================] 100.00%
Done
unable to select alternate interface 1: LIBUSB_ERROR_OTHER     <-- benign on macOS
FX2 version:    fc08
CPLD version:   feff
...
status 43 connected: yes
Jtag frequency : requested 6000000 Hz -> real 6000000 Hz
index 0:
	idcode 0xNNNNNNNN
	manufacturer xilinx
	family kintex7 (or whatever you have)
	model  xc7kXXXt
	irlength 6
```

If you get `Error: no device found` or `TDO is stuck at 0` on the first try, **just retry**. Per-call success is ~60–70 %; 1–2 retries usually catches a clean session.

## Use in a Makefile (recommended workflow)

```make
CABLE    := xilinxPlatformCableUsb
FIRMWARE := firmware/xusb_xp2.hex

# Detect and program at the cable default 6 MHz. Per-call flakiness is
# freq-independent; retry up to 5x to catch a clean USB session.
detect: $(FIRMWARE)
	@for i in 1 2 3 4 5; do \
	  openFPGALoader --cable $(CABLE) --probe-firmware $(FIRMWARE) --detect && exit 0; \
	  sleep 2; \
	done; \
	echo "detect failed after 5 attempts"; exit 1

program: my_bitstream.bit $(FIRMWARE)
	@for i in 1 2 3 4 5; do \
	  openFPGALoader --cable $(CABLE) --probe-firmware $(FIRMWARE) $< && exit 0; \
	  sleep 2; \
	done; \
	echo "program failed after 5 attempts"; exit 1
```

If your card has additional JTAG devices in the chain before the FPGA (Inspur server cards, for example, have a system CPLD at IDCODE `0x10931093`), add `--misc-device 0xIDCODE,IRLEN,name --index-chain N` to both targets. See your card's documentation or run `--detect` first to identify them.

## The patch in full

`openfpgaloader-fx2-macos-overflow.patch` (also in this repo as a separate file):

```diff
--- a/src/fx2_ll.cpp
+++ b/src/fx2_ll.cpp
@@ -1,5 +1,6 @@
 // SPDX-License-Identifier: Apache-2.0

+#include <cstring>
 #include <libusb.h>
 #include <stdint.h>
 #include <unistd.h>
@@ -143,6 +144,22 @@ int FX2_ll::write(uint8_t endpoint, uint8_t *buff, uint16_t len)
 int FX2_ll::read(uint8_t endpoint, uint8_t *buff, uint16_t len)
 {
 	int ret, actual_length;
+	/* macOS workaround: libusb returns LIBUSB_ERROR_OVERFLOW when the
+	 * host buffer is smaller than the bulk endpoint's wMaxPacketSize
+	 * (512 B at HS). For small reads, bounce through a 512 B buffer.
+	 */
+	if (len < 512) {
+		uint8_t bounce[512];
+		ret = libusb_bulk_transfer(dev_handle, LIBUSB_ENDPOINT_IN | endpoint,
+				bounce, sizeof(bounce), &actual_length, 1000);
+		if (ret != LIBUSB_SUCCESS) {
+			printError("FX2 read error: " + std::string(libusb_error_name(ret)));
+			return -1;
+		}
+		if (actual_length > len) actual_length = len;
+		memcpy(buff, bounce, actual_length);
+		return actual_length;
+	}
 	ret = libusb_bulk_transfer(dev_handle, LIBUSB_ENDPOINT_IN | endpoint,
 			buff, len, &actual_length, 1000);
 	if (ret != LIBUSB_SUCCESS) {
```

The patch is harmless on Linux (you spend 512 B of stack instead of 4). No `#ifdef __APPLE__` needed.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `openFPGALoader --list-cables` shows no `xilinx*` entries | Pre-`db92a5a` build (e.g. nixpkgs 0.12.1) | Build from upstream master (see setup) |
| `Error: fail to open .../xusb_xp2.hex` | Missing FX2 firmware | Fetch `xusb_xp2.hex` (see above) and pass `--probe-firmware` |
| `FX2 read error: LIBUSB_ERROR_OVERFLOW` | macOS bulk-read sizing bug | Apply the patch |
| `JTAG init failed with: TDO is stuck at 0` (after firmware load succeeded) | Same OVERFLOW bug — driver silently filled the buffer with zeros | Apply the patch |
| Cable status LED orange instead of green | Target unpowered or VREF pin disconnected | Power the board; check VREF/VCC pin on the JTAG header |
| `Error: no device found` (first attempt only) | macOS USB state quirk from `set_interface_alt_setting(0, 1)` failure | Retry; lower TCK doesn't help |
| `Unknown device with IDCODE: 0xXXXXXXXX` | Non-FPGA device (CPLD, BMC) ahead of FPGA in JTAG chain | Add `--misc-device 0xXXXXXXXX,8,name` |
| `more than one FPGA found` | Chain-walk reports same FPGA multiple times due to misc-device interaction | Add `--index-chain 0` |
| `unable to select alternate interface 1: LIBUSB_ERROR_OTHER` | macOS IOKit rejects the alt-setting switch | Benign — ignore. It's a `printWarn`, not fatal. |

## Install this skill locally

```sh
git clone https://github.com/<you>/xpcu-macos.git
mkdir -p ~/.claude/skills/xpcu-macos
cp xpcu-macos/SKILL.md ~/.claude/skills/xpcu-macos/
```

After that, mentioning *Platform Cable USB II*, *DLC10*, *xpcu*, *xusb_xp2.hex*, or `LIBUSB_ERROR_OVERFLOW` from openFPGALoader in any new Claude Code session triggers this skill.

## Credits and links

- Upstream `openFPGALoader`: https://github.com/trabucayre/openFPGALoader
- XPCU driver commit: https://github.com/trabucayre/openFPGALoader/commit/db92a5a
- Firmware mirror used: https://github.com/bwhite/fpga-image-registration
- Cypress FX2 datasheet (for the curious): https://www.infineon.com/dgdl/Infineon-CY7C68013A_CY7C68014A_CY7C68015A_CY7C68016A_EZ-USB_FX2LP_USB_Microcontroller_High-Speed_USB_Peripheral_Controller-DataSheet-v17_00-EN.pdf
