# NorthernStudios-DipStickV2 (NanoVNA-H 2.8")

An independent **2.8" NanoVNA-H (`STM32F072`)** fork by **[NorthernStudios (@uzzambutt)](https://github.com/uzzambutt)**, forked from [NanoVNA-DipStick](https://github.com/HamRadioDude/NanoVNA-DipStick) by HamRadioDude, built on [NanoVNA-D](https://github.com/DiSlord/NanoVNA-D) by DiSlord and the original [NanoVNA](https://github.com/ttrftech/NanoVNA) by edy555.

Turn your 2.8" NanoVNA-H into a portrait, handheld antenna & RF analyzer—hold it with the ports on top, pick a band or custom frequency span, and inspect SWR, Smith, R + jX, Return Loss (LogMag), S21 Through, L-Match matching networks, coax length/loss, and impedance in DipStick's smooth Atkinson Hyperlegible fonts.

> **Hardware target:** **2.8" NanoVNA-H (`STM32F072`, 128 KB flash)** only. Never flash this `.bin` onto a NanoVNA-H4, F V2, or V2_2.
> **Bug reports & feature requests:** please open an issue on **[uzzambutt/NorthernStudios-DipStickV2/issues](https://github.com/uzzambutt/NorthernStudios-DipStickV2/issues)** (not on upstream `HamRadioDude/NanoVNA-DipStick`).

| Main Menu (DAY White) | Antenna Check | S21 Through (PORT 2) | L-Match Calculator |
|---|---|---|---|
| ![Main Menu](doc/dt-lite/menu.png) | ![Antenna Check](doc/dt-lite/antenna-check.png) | ![S21 Through](doc/dt-lite/s21-through.png) | ![L-Match Calculator](doc/dt-lite/match-stepup.png) |

---

## Features (NanoVNA-H `SMITH=1` Build)

### UI, Themes & Navigation
- **Portrait handheld layout (240×320, ports on top)** with full H4-style vector icons, status bar badges (`DT`, `CAL OK`/`NO CAL`, band, battery %), `▶` selection indicators, framed soft keys, and smooth anti-aliased fonts.
- **5 H4 Color Themes (`Settings → Theme`):** **DAY** (white default), **DT** (dark black & yellow), **NIGHT** (red), **PHOSPHOR** (green), and **CB SAFE** (colorblind-safe).
- **Grouped 4-Tab Band Picker (`Bands`):** Quick segmented tabs for **HF**, **V/U**, **LoRa**, and **SVC** (`Airband`, `MURS`, `Marine`, `GMRS/FRS`, `CB`), showing which calibration slot covers each band.
- **On-Screen Numeric Keypad:** Type exact target frequencies (MHz or kHz), custom sweep start/stop limits, or custom coax velocity factor (`0.30–0.99`).
- **`50 Ω / 75 Ω` Port Reference (`Settings → Port Z`)** and a built-in **Quick Reference Card (`Settings → Quick Ref`)** mapping `SWR ↔ Return Loss ↔ Forward % ↔ Reflected %`.

### Antenna Analysis & Charts (`PORT 1 / S11`)
- **Antenna Check:** Large SWR at your target frequency with 5-square rating, best SWR + frequency, **`2:1 BANDWIDTH`** readout, **`Z (TAP=MATCH)`** one-tap jump to the L-Match calculator, **SHORTEN / LENGTHEN / ON TARGET** hints, ITU region band-plan **MODE** targets (CW / Digital / SSB / AM / FM), and a live mini-graph (tap to freeze a ghost trace).
- **4 Live S11 Charts** (press **CHART** or click the jog wheel to cycle):
  1. **SWR Chart (`1.0–4.0`)** with **`[HOLD]` / `[CLR]`** ghost trace overlay for before/after tuning comparison and **`[MIN]`** dip jump.
  2. **Smith Chart** with 2:1 SWR circle, marker frequency, SWR, impedance `R ± jX`, and live equivalent series **`L` / `C`**.
  3. **R + jX Chart** auto-scaling symmetrically (`±25 Ω` to `±5000 Ω`) with resistance `R`, reactance `X`, and live equivalent **`L` / `C`**.
  4. **Return Loss (`S11 LogMag dB`)** plotted `0` to `-40 dB` with a dashed `-10 dB` (`~2:1 SWR`) line and **`[MIN]`** dip jump.
- **Tune Mode:** Continuous single-frequency sweep with huge SWR + 5-square rating, **`RL / POWER`** (`dB` + forward power %), **`Reflected %`**, **`EQ. L / C`** (`nH`/`µH`/`mH` or `pF`/`nF`/`µF`), **`Z (TAP=MATCH)`**, and live SWR bar with best-seen marker.
- **Multi-Band Scan (`Band Scan`):** Toggle between **HF Overview** (`1.5–31 MHz`, 10 HF bands) and **VHF/UHF Scan** (`45–475 MHz`, 9 bands: `6m`, `Airband`, `2m`, `MURS`, `Marine`, `1.25m`, `LoRa 433`, `70cm`, `GMRS/FRS`). Tap the hero card to jump to the best dip, or press **CHECK** to open that band.

### Two-Port S21, Custom Sweep & Matching Tools (`RF Tools`)
- **PORT 2 (`S21`) Through:** Measure filters, attenuators, traps, balun/choke isolation, and coax insertion loss (`0` to `-60 dB`, dashed `-3 dB` line). One-press **THRU** captures a `0 dB` baseline in RAM without touching saved S11 calibrations; **`[PEAK]`** jumps straight to the passband peak.
- **Custom Frequency Span (`Custom Sweep`):** Type any Start and Stop frequency (or pick quick presets: `HF 1-30`, `FM 88-108`, `VU 50-470`), check which saved calibration slot covers the span, and launch directly into **SWEEP**, **S21**, or **CHECK**.
- **L-Match Impedance Calculator (`L-Match Calc`):** Computes exact textbook Low-Pass and High-Pass L-network solutions in real `nH`/`µH`/`pF`/`nF` for both step-up (`R < Z0`) and step-down (`R > Z0`) impedances at `50 Ω` or `75 Ω`.

### Cable & Feedline Tools
- **Cable Check:** Measures cable length (feet or metres) or **distance to a short**, detects open/shorted/loaded far ends, calculates **`100 MHz` coax loss + `% power kept`**, supports **Custom Velocity Factor (`0.30–0.99`)** by tapping `COAX / VF (TAP)`, and opens a **12-band Coax Loss Table** (`160m`–`70cm`) when you tap `LOSS (TAP=TABLE)`.
- **Coax Test:** Measures a cable's characteristic impedance (**`Z0`**) from open + shorted sweeps (no VF or length required), plus one-way delay and actual **velocity factor** when you enter the cable's physical length.

### Calibration & PC Link
- **Guided Calibration Wizard:** Shows a **PORT 1** upward arrow + **PORT 2** connector icon, walks through **OPEN → SHORT → LOAD** for `HF ALL` (slot 0), `VHF/UHF` (slot 1), and `LoRa/33cm` (slot 2), and catches wrong/swapped calibration parts automatically.
- **Full USB Compatibility:** Keeps all USB commands required by **NanoVNA-Saver** and **NanoVNA-App** (`tools/check_lite.sh`: `0` contract problems).

---

## Complete NanoVNA-H Screen Gallery (240×320)

### 1. Main Menu, RF Tools, Grouped Bands & Settings

| Main Menu | RF Tools Hub | Grouped Band Picker | Settings |
|---|---|---|---|
| ![Main Menu](doc/dt-lite/menu.png) | ![RF Tools](doc/dt-lite/rf-tools.png) | ![Grouped Band Picker](doc/dt-lite/bands-grouped.png) | ![Settings](doc/dt-lite/settings.png) |

### 2. Antenna Check, Themes & Numeric Keypad

| Antenna Check (DAY White) | On Target (`✓`) | Antenna Check (DT Dark) | Frequency Keypad |
|---|---|---|---|
| ![Antenna Check](doc/dt-lite/antenna-check.png) | ![On Target](doc/dt-lite/antenna-check-on-target.png) | ![Antenna Check DT Dark](doc/dt-lite/antenna-check-dt-dark.png) | ![Keypad](doc/dt-lite/keypad-target.png) |

### 3. S11 Charts & Ghost Hold Compare

| SWR Chart | SWR Ghost `[HOLD]` | Smith Chart (`L/C`) | R + jX Chart (`L/C`) |
|---|---|---|---|
| ![SWR Chart](doc/dt-lite/swr-chart.png) | ![SWR Ghost Hold](doc/dt-lite/swr-ghost.png) | ![Smith Chart](doc/dt-lite/smith-chart.png) | ![R + jX Chart](doc/dt-lite/rx-chart.png) |

| Return Loss (`S11 LogMag dB`) |
|---|
| ![LogMag S11](doc/dt-lite/logmag-chart.png) |

### 4. Two-Port S21, Custom Sweep & L-Match Calculator

| PORT 2 (`S21`) Through | Custom Frequency Span | L-Match (Step-Up `R < Z0`) | L-Match (Step-Down `R > Z0`) |
|---|---|---|---|
| ![S21 Through](doc/dt-lite/s21-through.png) | ![Custom Sweep](doc/dt-lite/custom-sweep.png) | ![L-Match Step-Up](doc/dt-lite/match-stepup.png) | ![L-Match Step-Down](doc/dt-lite/match-stepdown.png) |

### 5. Tune Mode & Multi-Band Scan (HF + VHF/UHF)

| Tune Mode (`RL/PWR`, `L/C`) | HF Band Scan (`1.5–31 MHz`) | VHF/UHF Band Scan (`45–475 MHz`) |
|---|---|---|
| ![Tune Mode](doc/dt-lite/tune.png) | ![HF Band Scan](doc/dt-lite/hf-scan.png) | ![VHF/UHF Band Scan](doc/dt-lite/vhf-uhf-scan.png) |

### 6. Cable Check, 12-Band Coax Loss & Coax Test

| Cable Check (Open) | Cable Check (Short Fault) | 12-Band Coax Loss Table | Coax Test (`Z0` & `VF`) |
|---|---|---|---|
| ![Cable Check](doc/dt-lite/cable-check.png) | ![Cable Check Short](doc/dt-lite/cable-short.png) | ![Coax Loss Table](doc/dt-lite/cable-loss-table.png) | ![Coax Test](doc/dt-lite/coax-test.png) |

### 7. Calibration Wizard, Quick Reference & About

| Calibrate Ranges | PORT 1 OPEN Step | Wrong-Part Warning | Calibrated & Saved |
|---|---|---|---|
| ![Calibrate Ranges](doc/dt-lite/calibrate-setup.png) | ![Calibrate Open](doc/dt-lite/calibrate.png) | ![Wrong Part Warning](doc/dt-lite/calibrate-wrong-part.png) | ![Calibrated](doc/dt-lite/calibrate-done.png) |

| Quick Reference Card | About (NorthernStudios V2 + QR Codes) |
|---|---|
| ![Quick Ref](doc/dt-lite/quick-ref.png) | ![About](doc/dt-lite/about.png) |

---

## Using LogMag (`S11`) and `S21 Through`

### Return Loss (`LogMag S11`)
1. Connect your antenna or load to **PORT 1 (CH0)**.
2. Open **RF Tools → Return Loss (dB)**, or press **CHART** from SWR / Smith / R + jX to cycle **SWR → Smith → R + jX → LogMag**.
3. The dashed **`-10 dB`** line corresponds to **~1.92:1 SWR** (90% forward power); **`-14 dB`** ≈ 1.5:1 SWR; **`-20 dB`** ≈ 1.22:1 SWR.
4. Tap **`[MIN]`** (or the top hero card) to jump straight to the deepest return-loss dip.

### PORT 2 (`S21`) Through / Filter / Balun / Coax Loss
1. Open **RF Tools → S21 Through** (or set an arbitrary range in **Custom Sweep** and tap **S21**).
2. **Zero the reference (`THRU 0 dB`):** Connect a short jumper directly between **PORT 1** and **PORT 2**, let one sweep complete, and press **THRU**.
   - The baseline is stored in RAM (`202 B`) and does **not** overwrite your saved S11 calibration slots.
   - If you switch bands or change frequency span, press **THRU** again on the new span.
3. **Insert your device under test** (filter, attenuator, coax run, or common-mode choke) between **PORT 1** and **PORT 2**.
4. Read insertion loss live against the dashed **`-3 dB`** passband line, or tap **`[PEAK]`** to jump to the passband peak.

---

## Controls

| Screen | Jog Up / Down | Jog Press | Jog Long Press | Touch Shortcuts |
|---|---|---|---|---|
| **Lists** (Menu, RF Tools, Bands, Settings) | Move selection | Open / Toggle | Back / Menu | Tap row to select/open; tap tab bar on **Bands** |
| **Antenna Check** | Previous / next band | Cycle MODE | Menu | Tap **TARGET** for keypad; tap **Z** for L-Match; tap mini-graph to **HOLD/CLR** ghost trace |
| **Tune Mode** | Move frequency | Next step size | Menu | Tap **FREQUENCY** for keypad; tap **Z** for L-Match |
| **SWR / Smith / R+jX / LogMag** | Move marker | Next chart | Menu | Tap plot to move marker; tap hero or **`[MIN]`** to jump to dip; tap **`[HOLD]`** on SWR Chart |
| **S21 Through** | Move marker | Capture **THRU** | Menu | Tap plot to move marker; tap hero or **`[PEAK]`** to jump to peak |
| **Band Scan (HF / V/U)** | Move marker | Open band in Check | Menu | Tap hero to jump to dip; press **V/U** / **HF** to switch ranges |
| **Cable Check** | Cycle coax preset | Measure | Menu | Tap **COAX / VF** for custom VF keypad; tap **LOSS** for 12-band loss table |
| **Numeric Keypad** | — | Enter as MHz | Cancel / Back | Tap digits, `.`, `←`, `kHz`, `MHz`, or `RESET` |

Holding the jog wheel up or down accelerates scrolling.

---

## Installing on Your 2.8" NanoVNA-H

> **Important:** Only flash **`build/H.bin`** onto a **2.8" NanoVNA-H (`STM32F072`)**. If your NanoVNA-H has an SD card slot, remove the SD card when running the `SMITH=1` build (SD card support is disabled to free flash for Smith, R + jX, LogMag, S21, Custom Sweep, and L-Match). Your existing calibrations are preserved as long as you do not run a full-chip erase.

Flashing cannot permanently brick a NanoVNA-H: the STM32F072 hardware DFU bootloader in ROM cannot be erased. Still, like any third-party firmware, you install it **at your own risk**.

### 1. Enter DFU (Update) Mode
The screen stays dark when in DFU mode:
- **From DipStick Lite:** `Menu → Settings → Firmware` (press twice).
- **From stock NanoVNA-D:** `CONFIG → EXPERT SETTINGS → DFU → RESET AND ENTER DFU`.
- **Hardware shortcut:** Hold the jog button **in** while switching power on.
- **USB serial:** Connect over serial and send `reset dfu`.

### 2. Flash with `dfu-util` (Windows / macOS / Linux)
Check that the unit is detected as `[0483:df11]` *(on Windows, install the WinUSB driver for `STM32 BOOTLOADER` with [Zadig](https://zadig.akeo.ie/) if needed)*:
```bash
dfu-util -l
```
Back up your existing 128 KB flash (firmware + settings + calibrations), then flash:
```bash
dfu-util -d 0483:df11 -a 0 -s 0x08000000:131072 -U h-backup.bin
dfu-util -d 0483:df11 -a 0 -s 0x08000000:leave -D build/H.bin
```

### 3. Or Flash with STM32CubeProgrammer
1. Select **USB** → **Connect**.
2. **Back up:** Device memory tab → Address `0x08000000`, Size `0x20000` (128 KB) → **Read** → **Save as** `h-backup.bin`.
3. **Program:** Erasing & Programming tab → choose `build/H.bin`, Start address `0x08000000` → **Start Programming**. Leave **"Full chip erase"** unticked to preserve your calibrations, and never modify Option Bytes.

### 4. After Flashing
- Power cycle the NanoVNA-H.
- Check **`Settings → Generator`** matches your board (`Si5351` or `MS5351`), and check **`Settings → Screen`** / **`Jog`** if your unit is mounted upside down.
- Calibrate the ranges you use (`HF ALL`, `VHF/UHF`, `LoRa/33cm`) with your own OPEN / SHORT / LOAD kit.
- **Recovery / returning to stock:** Hold the jog button while powering on to enter DFU mode, then flash your `h-backup.bin` or stock NanoVNA-H firmware from [NanoVNA-D releases](https://github.com/DiSlord/NanoVNA-D/releases).

---

## Building & Testing from Source (NanoVNA-H)

Requires `arm-none-eabi-gcc` (tested with GCC 13.2.1):

```bash
git clone -b extended-rf-tools https://github.com/uzzambutt/NorthernStudios-DipStickV2.git
cd NorthernStudios-DipStickV2

# Build NorthernStudios-DipStickV2 for NanoVNA-H (build/H.bin)
make clean
make -j4 TARGET=F072 SMITH=1

# Verify flash/RAM budget & all 15 USB NanoVNA-Saver symbols
bash tools/check_lite.sh build/H.elf
```

### Memory Footprint (`TARGET=F072 SMITH=1`)
| Region | Used | Capacity | Free |
|---|---|---|---|
| **Flash** (below calibration storage at `0x08018000`) | `98,030` B | `98,304` B (96 KB) | **`274` B** |
| **RAM** | `15,376` B | `16,384` B (16 KB) | **`1,008` B** |
| **USB Symbol Contract** (`tools/check_lite.sh`) | — | — | **`0 problem(s)`** |

### Running the PC Simulator
You can run the full NanoVNA-H UI and analyzer code on a PC against simulated antennas, coax cables, calibration kits, and a simulated PORT 2 bandpass filter:
```bash
cd tools/sim
gcc -O2 -Wall -Wextra -DDT_LITE_SMITH -I../.. -I. -o dtl_sim_smith dtl_sim.c -lm
mkdir -p out_lite && ./dtl_sim_smith
```
Every sweep screen is also verified pixel-for-pixel for flicker-free incremental live redraws.

---

## Credits & Licenses

- **License:** [GNU General Public License v3.0 (GPLv3)](LICENSE) — same as upstream DipStick and NanoVNA-D.
- **Upstream DipStick:** [HamRadioDude/NanoVNA-DipStick](https://github.com/HamRadioDude/NanoVNA-DipStick) and all upstream DipStick contributors.
- **Base Firmware:** [NanoVNA-D](https://github.com/DiSlord/NanoVNA-D) by DiSlord, based on [NanoVNA](https://github.com/ttrftech/NanoVNA) by edy555 (ttrftech).
- **Fonts:** Atkinson Hyperlegible by the Braille Institute (SIL Open Font License 1.1) and Ohm glyph from DejaVu Sans; see [`vna_modules/FONTS-LICENSE.md`](vna_modules/FONTS-LICENSE.md).
- **Original NanoVNA-D documentation:** [`doc/README-NanoVNA-D.md`](doc/README-NanoVNA-D.md).

Not affiliated with RigExpert or any analyzer manufacturer. The NanoVNA outputs a very low-power test signal and must never be connected to an active transmitter.
