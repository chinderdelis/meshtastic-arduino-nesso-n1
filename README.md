# Meshtastic for Arduino Nesso N1

Community firmware port of [Meshtastic](https://meshtastic.org/) for the
**Arduino Nesso N1** (ESP32-C6).

> **Status: BETA** — the firmware boots and is used for daily testing. The
> BLE 0.2 fixes make Bluetooth **noticeably more stable**, including on
> Android, but the port is still under active testing. Some peripherals are
> missing or only partially verified (see [Known issues](#known-issues)).
>
> This is an unofficial, community-maintained port. It is **not** affiliated
> with, sponsored by, or endorsed by Meshtastic or Arduino. Use at your own
> risk.

## Overview

This repository contains the board support needed to build Meshtastic for the
Arduino Nesso N1, on top of the upstream firmware:

- Upstream base: Meshtastic firmware **v2.8.3** (tag `v2.8.3.65961e2`), release `2.8.3-nesso.1`. The earlier v2.8.1 builds and patches stay available in the releases and in `patches/`.
- Board variant: `arduino-nesso-n1`
- MCU: **ESP32-C6**, 8 MB partition table (the board has 16 MB of flash), Bluetooth (BLE) enabled

The changes are provided as a patch against upstream (`patches/`), plus a copy
of the board variant sources (`variants/`) for reference.

## Changes from 2.8.1-beta to 2.8.3-nesso.1

The base moved from `v2.8.1.8e6a88d` to `v2.8.3.65961e2`. The 2.8.1 patch was
re-applied with `git apply --3way`, conflicts were resolved by hand, and the BLE
0.2 delta is now part of the single patch
(`patches/meshtastic-2.8.3-arduino-nesso-n1.patch`, 24 files instead of 27).
Unchanged from 2.8.1: the polled FT5x06 touch driver (`TFTDisplay.cpp`), the
PI4IO button path (`i2cButton.*`, `InputBroker.cpp`), the ESP32-C6 `Serial1`
fallback (`SerialModule.cpp`) and the BLE 2M PHY/DLE code.

| Area | Change | Effect |
| --- | --- | --- |
| Battery (`Power.cpp`) | New `NessoBatteryLevel : HasBatteryLevel` reads the BQ27220: state of charge, voltage, battery present (`BATTPRES`), USB present (`!DSG`), charging (VBUS in and current > 0). | 2.8.1 defined `HAS_BQ27220` but nothing consumed it, so the node reported "battery absent". Upstream's `LipoCharger` path needs `HAS_PPM` (BQ25896), which this board does not have. Level, voltage and USB state now reach the UI and telemetry. |
| Gauge init | Probe at `BQ27220_I2C_ADDRESS`, set `BQ27220_DESIGN_CAPACITY` (250 mAh), 3 attempts, then retry every 60 s (`Throttle`). | The first boot after flashing logs one `BQ27220 init failed (2 retries left)` while the gauge is reprogrammed; later boots are clean. |
| Touch at `0x38` (`ScanI2CTwoWire.cpp`) | The Nesso guard that skipped AHT10 on `0x38` is removed; 2.8.3 tells FocalTech from AHT10 by reading registers `0xA8`/`0xA3`. | One board check less in shared code. Touch confirmed working. |
| Menu colour picker (`MenuHandler.*`, 139 lines) | Dropped. | It no longer compiled against 2.8.3's `TFTColorRegions` theme code. Screen colours now follow upstream; the port no longer patches the menu. |
| `QMP6988` sensor type id (`telemetry.pb.h`) | 58 → 60. | Upstream assigned 58 (INA228) and 59 (MAX31865) in between. The header is generated and was edited by hand; 60 is a local value, not assigned upstream, so other nodes see this type as unknown. Regenerate from the `.proto` if upstream allocates the id. |
| `variant.h`, `pins_arduino.h` | Added `<stdint.h>`/`<stdbool.h>`; removed `MOSI`/`MISO`/`SCK` (defined by `pins_arduino.h`); deleted the empty `GpioExtLogic.cpp`. | In 2.8.3 `src/platform/extra_variants/*/variant.cpp` include the active `variant.h` before their `#ifdef` guard, so it must be self-contained and not redefine pins. |
| `platformio.ini` | `board_level = extra`; `custom_meshtastic_*` metadata (`hw_model = 155` is a placeholder, the firmware still reports `PRIVATE_HW`); LovyanGFX pinned to `1.2.35` (was `^1.2.0`); removed the Bluetooth/WiFi `build_unflags`, `-D HAS_BLUETOOTH=1`, the `libpax` `lib_ignore` and `MESHTASTIC_EXCLUDE_PAXCOUNTER`. | Follows the upstream variant convention and gives reproducible library versions. The node now reports `hasWifi: true`. The image is about 140 KB smaller than the first 2.8.3 build of this port (flash 45.7 % → 43.3 %); the cause was not analysed. |
| Toolchain | pioarduino platform `53.03.13` → `55.03.312-1`; SCons 4.8.1 → 4.11.1. | PlatformIO Core 6.2.0 still pins SCons 4.8.1 and needs a local change, see [Build troubleshooting](#build-troubleshooting). Full build about 14 min (about 30 min on a clean tool cache); RAM 33.8 %, flash 2.61 MB of the 6 MB app partition. |

### Verification

Checked on one unit (serial log and `meshtastic --info`): ST7789 and backlight,
touch (tap, long press, swipe), both buttons, LoRa send and receive against
another node, BLE paired with an iPhone and an Android phone, battery level
(100 %) and voltage (4.208 V) with USB connected, `hwModel: PRIVATE_HW`.

Not verified: battery discharge and charging without USB; the QMP6988 sensor
(it is on the external M5Stack ENV III unit, none was attached); upgrading from
2.8.1-beta with settings kept (the first 2.8.3 flash used the full image);
`trunk fmt` and the native test suite.

### Earlier: 2.8.1-beta (BLE 0.2)

`NimbleBluetooth::onConnect()` requests 2M PHY and DLE (251 bytes) on every
ESP32-C6 connection; `Power::reboot()` disconnects BLE and waits 250 ms before
`ESP.restart()`; the controller is built with
`CONFIG_BT_NIMBLE_LL_CFG_FEAT_LE_2M_PHY=y`. Result: faster app commands and
reliable re-pairing after a reboot, on Android and iOS.

## Hardware support

| Feature | Status | Notes |
| --- | --- | --- |
| ESP32-C6 MCU | Working | |
| SX1262 LoRa radio | Working | WaveShare Core1262-868M class SPI module |
| ST7789 TFT display | Working | Landscape, 240×135 |
| Touchscreen (FT5x06, `0x38`) | Working | Polled; shares IRQ line with the system |
| Buttons (PI4IO I2C expanders) | Working | KEY1 / KEY2 |
| Battery gauge (BQ27220) | Working | level and voltage reported since 2.8.3-nesso.1 |
| Charger init (AW32001E) | Working | Init only; charge/discharge not measured |
| QMP6988 pressure/temperature | Experimental | on the external M5Stack ENV III unit (Grove/Qwiic), not on the board; type id 60 is local |
| M5Stack CardKB | Working | existing I2C keyboard path |
| Bluetooth (BLE) | Working (beta) | 2M PHY + DLE; stable in testing, see above |
| GPS | Not present | |

## Known issues

- **Bluetooth / BLE is still beta**: it is now stable in testing, but unusual
  phone/OS combinations may still expose edge cases. Please report them.
- The ~7 second countdown before a reboot is upstream Meshtastic behaviour
  (`DEFAULT_REBOOT_SECONDS`), not a bug of this port.
- The node reports `hwModel: PRIVATE_HW`: there is no Nesso N1 entry in the upstream protobufs, so apps show it as private hardware.
- Battery behaviour without USB (discharge, charge detection) is not verified.
- The `QMP6988` telemetry type id (60) is not assigned upstream (see the changes table).
- Some peripheral connections and functions are still unverified or missing.
- Environmental sensor support is limited by I2C address conflicts (see below).
- Beta quality: expect rough edges and breaking changes between builds.

## Quick start (prebuilt image)

Download the 8 MB merged image from the [latest release](../../releases)
and flash it at offset `0x0`:

```bash
esptool --chip esp32c6 --port /dev/ttyACM0 --baud 921600 \
  write-flash 0x0 NessoN1-Meshtastic-2.8.3-nesso.1-8MB.bin
```

Optional, for a clean start (erases settings/NVS):

```bash
esptool --chip esp32c6 --port /dev/ttyACM0 erase-flash
```

Then reset / re-plug the USB cable. If the serial port does not appear, hold
**BOOT**, press and release **RESET**, then release **BOOT**, and retry.

> Flashing the merged image at `0x0` resets the configuration (factory
> settings). The image does **not** contain any personal configuration, WiFi
> credentials, or keys — only bootloader, partitions, application, and the
> LittleFS assets.

### Upgrading from an earlier build

After flashing, **forget/remove the device from your phone's Bluetooth list
and pair again**. Old bonds from earlier firmware are the most common cause
of odd BLE behaviour after an update.

If you only want to test the Bluetooth changes and keep your current settings,
flash the application partition instead (bootloader and partition table are
unchanged):

```bash
esptool --chip esp32c6 --port /dev/ttyACM0 --baud 921600 \
  write-flash 0x10000 NessoN1-Meshtastic-2.8.3-nesso.1.app.bin
```

## Build from source

1. Clone the upstream firmware and check out the base tag:

   ```bash
   git clone https://github.com/meshtastic/firmware.git
   cd firmware
   git checkout v2.8.3.65961e2
   ```

2. Apply the combined patch:

   ```bash
   git apply /path/to/patches/meshtastic-2.8.3-arduino-nesso-n1.patch
   ```

   (For the older v2.8.1 base use tag `v2.8.1.8e6a88d` and
   `patches/meshtastic-2.8.1-arduino-nesso-n1.patch`.)

   (Alternatively, copy `variants/esp32c6/arduino_nesso_n1/` into the tree and
   apply only the `src/` changes; the combined patch already includes both.)

   If you already applied the alpha port patch, apply only the BLE 0.2 delta
   on top of it:

   ```bash
   git apply /path/to/patches/meshtastic-2.8.1-ble0.2.patch
   ```

3. Build the variant with PlatformIO:

   ```bash
   pio run -e arduino-nesso-n1
   ```

   The build target is `arduino-nesso-n1` (ESP32-C6, 8 MB, BLE on, LovyanGFX,
   BQ27220). The touchscreen can be disabled at build time with
   `-D HAS_TOUCHSCREEN=0`.

### Build troubleshooting

The 2.8.3 base uses the pioarduino platform `55.03.312-1`, which needs SCons
4.11.1, while PlatformIO Core 6.2.0 pins SCons 4.8.1 (the 2.8.1 base used
platform `53.03.13` and SCons 4.8.1). The two disagree over `tool-scons` and the
build stops with `ModuleNotFoundError: No module named 'SCons.Tool.FortranCommon'`
or `can't open file '.../tool-scons/scons.py'`.

Fix, verified on Linux with a pipx install of Core 6.2.0. Core keeps the
requirement in **three** copies of `platformio/dependencies.py`; all three must
agree:

```text
~/.local/share/pipx/venvs/platformio/lib/python3.12/site-packages/platformio/dependencies.py
~/.platformio/penv/lib/python3.12/site-packages/platformio/dependencies.py
~/.platformio/.cache/uv/archive-v0/*/platformio/dependencies.py
```

- First file: set `"tool-scons": "~4.41101.0"`.
- Other two: replace the `tool-scons` URL with
  `https://github.com/pioarduino/scons/releases/download/4.11.1/scons-local-4.11.1.tar.gz`.
- Delete `~/.platformio/packages/tool-scons` and rebuild.

Do not clear `~/.platformio/.cache/uv` (it is regenerated with the original
value), and repeat the edit after reinstalling or upgrading PlatformIO. The
`penv` copy is the easy one to miss: it runs the final build step.

A stale `sdkconfig.<env>` file wins over `sdkconfig.defaults`: if a key is
present as `# CONFIG_... is not set`, change it to `=y` (or delete the file)
before rebuilding the IDF libraries.

## Technical notes

### Bluetooth (BLE)

- On ESP32-C6, `NimbleBluetooth::onConnect()` requests 2M PHY
  (`ble_gap_set_prefered_le_phy`) and DLE 251 bytes
  (`ble_gap_set_data_len`). Both calls are logged at info/warn level.
- `NimbleBluetooth::prepareForReboot()` (called from `Power::reboot()` through
  `prepareBleForReboot()`) marks the stack as de-initialising, releases any
  pending BLE read wait, disconnects the current connection and waits 250 ms
  before the reset.
- The controller is built with `CONFIG_BT_NIMBLE_LL_CFG_FEAT_LE_2M_PHY=y` via
  the variant's `custom_sdkconfig`.

### Display

The board uses an ST7789 panel driven through LovyanGFX in landscape
orientation (`TFT_HEIGHT 240`, `TFT_WIDTH 135`, offsets `X -52`, `Y 40`,
`TFT_OFFSET_ROTATION 2`).

### I2C addresses

- The touchscreen (FocalTech FT5x06) uses `0x38`, the default AHT10 address too.
  Since 2.8.3 the generic upstream check separates the two by register reads
  (`0xA8`/`0xA3`); the board-specific AHT10 guard of 2.8.1 is gone.
- The onboard PI4IO expanders use `0x43` and `0x44`.
- CardKB through the Grove/I2C port uses the existing Meshtastic I2C keyboard
  path and needs no board-specific driver.
- **M5Stack Unit ENV III is not compatible** over the Qwiic/Grove port: the
  onboard expander already uses `0x44`, which is also the SHT30 address used by
  ENV III, so the two cannot share the bus. QMP6988 pressure readings are
  supported independently. (Carried over from the 2.8.1 port, not re-tested
  on 2.8.3.)

### LoRa

The board has been validated with the LoRa frequency slot set explicitly in the
app. A mismatch between the configured slot and the other mesh nodes can look
like successful local TX with no network join.

## Repository layout

```text
patches/
  meshtastic-2.8.3-arduino-nesso-n1.patch  Current: port + BLE 0.2, against v2.8.3.65961e2
  meshtastic-2.8.1-arduino-nesso-n1.patch  Combined port + BLE 0.2 (all changed files)
  meshtastic-2.8.1-ble0.2.patch            BLE 0.2 delta, for the alpha port patch
variants/                                  Board variant sources (pins, display, touch, GPIO expander, README)
```

## Credits

- [Meshtastic firmware](https://github.com/meshtastic/firmware) — upstream
  project and firmware.
- [Arduino](https://www.arduino.cc/) — Nesso N1 hardware.
- LovyanGFX, RadioLib and the other open-source dependencies used by Meshtastic.

## License

This project follows the upstream Meshtastic firmware license: **GPL-3.0**
(see [LICENSE](LICENSE)).
