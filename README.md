# Game Boy / Game Boy Color for KriSTer (AMD Kria KV260)

KV260 port of **Game Boy / Game Boy Color** (`gameboy`) built on the [`KriSTer-devel`](https://github.com/KriSTer-devel) FPGA framework.

## Verification Status

- **Category:** Console
- **Status:** **VERIFIED LIVE HDMI PASS**
- **Live HDMI Output:** 160x144 @ 59.73 Hz, AXI_ERR=0
- **Test Media:** Game Boy / GBC cartridge ROM (.gb/.gbc) *(no ROMs or BIOS files are included in this repository)*
- **PLL:** VCO `1577.083 MHz` (err `0.0032%`)

## Upstream Attribution

- **Upstream MiSTer Core:** [https://github.com/MiSTer-devel/Gameboy_MiSTer](https://github.com/MiSTer-devel/Gameboy_MiSTer)
- **Upstream Commit:** `f6796f3a021d`

## Repository Layout

- `rtl/` — KV260-ported HDL sources (`pll.sv`, `emu_patched.sv`, `kv260_core_emu_adapter.sv`, and Vivado-patched upstream RTL)
- `kv260/` — Portable Vivado 2024.1 build Tcl (`build_gameboy_kv260.tcl`), clock-domain constraints (`core_async_clks.xdc`), drop-in core manifest (`gameboy.kvcore`), and `manifest.json`

## Building & Deploying

1. Clone the shared KriSTer base repositories alongside this core:
   ```bash
   git clone https://github.com/KriSTer-devel/Template_KriSTer.git
   git clone https://github.com/KriSTer-devel/Main_KriSTer.git
   git clone https://github.com/KriSTer-devel/Gameboy_KriSTer.git
   ```
2. Clone the upstream MiSTer core at commit `f6796f3a021d`:
   ```bash
   git clone https://github.com/MiSTer-devel/Gameboy_MiSTer.git Gameboy_KriSTer/upstream
   git -C Gameboy_KriSTer/upstream checkout f6796f3a021d
   ```
3. Run Vivado 2024.1 in batch mode:
   ```bash
   export KRISTER_TEMPLATE_DIR="$(pwd)/Template_KriSTer"
   export UPSTREAM_CORE_DIR="$(pwd)/Gameboy_KriSTer/upstream"
   vivado -mode batch -source Gameboy_KriSTer/kv260/build_gameboy_kv260.tcl
   ```
4. Deploy the generated `.bit.bin` and `kv260/gameboy.kvcore` using `Main_KriSTer` (`kv260-hps-daemon` / `kv260-menu`), providing your own legally obtained ROMs on `/media/fat/games`.

## License & Media Policy

This repository contains **source code only**. No copyrighted ROMs, BIOSes, bitstreams, or screenshots are distributed here. Upstream RTL retains its original open-source license from `https://github.com/MiSTer-devel/Gameboy_MiSTer`.
