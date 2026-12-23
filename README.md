# ZBee437: Zigbee 3.0 Firmware for 4.37" Hanshow Nebular Pro E-Ink Tags

[![GitHub release](https://img.shields.io/github/v/release/steanlab/ZBee437?style=flat-square)](https://github.com/steanlab/ZBee437/releases)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg?style=flat-square)](LICENSE)
[![Zigbee 3.0](https://img.shields.io/badge/Zigbee-3.0-red.svg?style=flat-square&logo=zigbee)](https://csa-iot.org/)
[![Zigbee2MQTT](https://img.shields.io/badge/Zigbee2MQTT-converter-green.svg?style=flat-square)](z2m/zbee437.mjs)
[![Home Assistant](https://img.shields.io/badge/Home%20Assistant-blueprints-41BDF5.svg?style=flat-square&logo=home-assistant)](ha/)
[![Tag](https://img.shields.io/badge/Tag-Nebular%20Pro%20437Q--N-orange.svg?style=flat-square)](#firmware-targets)
[![Display](https://img.shields.io/badge/Display-4.37%22%20516x368%20BWRY-yellow.svg?style=flat-square)](#firmware-targets)
[![SoC](https://img.shields.io/badge/SoC-Telink%20TLSR8258-purple.svg?style=flat-square)](#firmware-targets)

Standalone **Zigbee 3.0** custom firmware, RP2040 SWire flasher, Zigbee2MQTT converter, Home Assistant blueprints, and OTA feed for the **Hanshow Nebular Pro 437Q-N** (`4.37"` `516×368` 4-color Black/White/Red/Yellow e-paper ESL, based on the Telink `TLSR8258` SoC).

> **Project pages:** [Hackaday.io](https://hackaday.io/project/205793-zbee437-zigbee-30-firmware-for-437-nebular-tags) | [Releases & OTA](https://github.com/steanlab/ZBee437/releases) | [Web Backup Tool (Read-Only)](https://steanlab.github.io/ZBee437/)

## ZBee Firmware Family

Part of the unified **ZBee** open-source Zigbee 3.0 firmware series for surplus Hanshow e-paper ESL tags:

| Repository | Size | Resolution & Colors | SoC | Supported Tag Models | Protocol Engine |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **[ZBee154](https://github.com/steanlab/ZBee154)** | 1.54" / 1.60" | `200×200` (BWRY / BWR) | `TLSR8359` | Nebular 154Q-N / Plus / Pro, Nebular 154R-N, Stellar Pro-154R-N, Polaris 160SQ-NP | `0xFC00` v1 (5 layouts, 24 icons) |
| **[ZBee213](https://github.com/steanlab/ZBee213)** | 2.13" | `250×122` BWR / `212×104` BW | `TLSR8359` | Stellar Pro-213R-N, Stellar-M3N@ (`JD79656`/`SSD1680`/`UC`), Stellar-MFN@ | `0xFC00` v2 (7 layouts, `dashboard`, LZ4, 32 icons) |
| **[ZBee350](https://github.com/steanlab/ZBee350)** | 3.50" | `480×232` (BWRY) | `TLSR8258` | Polaris Pro 350EQ-HN | `0xFC00` v2 (7 layouts, `dashboard`, LZ4, 32 icons) |
| **[ZBee420](https://github.com/steanlab/ZBee420)** | 4.20" | `400×300` (BWR) | `TLSR825x` | Stellar-XL-3N@ E31PA *(reed switch)*, Stellar Pro 420R-N D5LW | `0xFC00` v2 (7 layouts, `dashboard`, LZ4, 32 icons) |
| **[ZBee437](https://github.com/steanlab/ZBee437)** *(this repo)* | 4.37" | `516×368` (BWRY) | `TLSR8258` | Nebular Pro 437Q-N | `0xFC00` v2 (7 layouts, `dashboard`, LZ4) |

> **Hardware warning:** Flash memory layouts and SWire/UART unlock sequences differ between tag families. Always use the binary and flashing tool from the repository matching your exact hardware model.

## Firmware Targets

| Firmware Target | Target Model | Display Controller / Size | SoC | Status |
| :--- | :--- | :--- | :--- | :--- |
| `ZBee437` | **Hanshow Nebular Pro 437Q-N** | `4.37"` `516×368` 4-color **BWRY** | `TLSR8258` | **Verified** |

## Key Capabilities

* **Zero-framebuffer rectangular streaming engine** — renders `516×368` 4-color BWRY graphics directly to the display controller without exhausting `TLSR8258` RAM.
* **7 built-in layouts** via custom Zigbee cluster `0xFC00`: `classic`, `sensor`, `alert`, `qr`, `chart`, adaptive `dashboard`, and `custom` (LZ4/XOR compressed `custom_image` streaming).
* **Runtime orientation (`0° / 90° / 180° / 270°`)** — switch between landscape and portrait mounting directly from Zigbee2MQTT.
* **Built-in `32×32` icons & packed multi-size fonts** — crisp weather/sensor icons and multi-size UTF-8 typography.
* **NFC Tap (`ST25DV`)** — physical tag tap triggers Zigbee `nfc_tap` / `Toggle` events for Home Assistant automations.
* **Factory-data flash protection (`< 0x78000`)** — [`tools/nebular_debug_437.py`](tools/nebular_debug_437.py) backs up full `512 KB / 1 MB` flash and enforces an upper-flash protection map so factory calibration, MAC, and display LUT data at `>= 0x78000` are never overwritten.
* **Direct Zigbee OTA updates** — over-the-air `.zigbee` updates via the hosted OTA index once flashed.

## Quick Start & Flashing

### Case 1: Tag Already Has ZBee437 Installed

1. **Pair with Zigbee2MQTT:** Enable *Permit Join* in Zigbee2MQTT and power on the tag (or hold the back button / button pads for 3 seconds if present) — the green LED (`PD3`) flashes twice and the tag joins within ~10–30 seconds.
2. **If the tag does not enter pairing mode (Hard Reboot):** Gently pull back the rubber display gasket near the LED at the top of the housing (avoid stressing the display flex cable or touching high-voltage pads), and short the **`NRST`** and **`GND`** pads next to the LED for **5 seconds** with a conductor. Release — the tag reboots, flashes green, and enters pairing mode for **[3 minutes — подставьте точный таймаут из `ZBee437-src`]**.
3. **Verify:** Check that the tag appears as `ZBee437` (`steanlab`) in Zigbee2MQTT with battery voltage, percentage, and panel controls exposed.
4. **Unpairing / Moving Networks:** Always **Remove** the tag in Zigbee2MQTT (**do NOT check Force remove**) and immediately tap it with an NFC phone to wake it so it receives the Zigbee `Leave` command before transferring it to another network.

### Case 2: Initial Wired Flash (Stock Hanshow Tag)

Read **[`docs/FLASHING.md`](docs/FLASHING.md)** and **[`RELIABILITY.md`](RELIABILITY.md)** first for pad pinouts, `512 KB` backup verification, and troubleshooting.

> **Important:** The [Web Flasher](https://steanlab.github.io/ZBee437/) works reliably for **reading/backing up** the stock `512 KB` firmware, **do not use it to write firmware** onto `TLSR8258` (it has known write-timing constraints). Always flash via the command-line tool [`tools/nebular_debug_437.py`](tools/nebular_debug_437.py) with an RP2040 running **bridge firmware v1.6** (pre-built `.uf2` included in the Releases).

1. **Back up the stock flash** (using either the Web Backup Tool or `tools/nebular_debug_437.py` — never skip this step).
2. **Download** the latest `ZBee437_*.bin` from [Releases](https://github.com/steanlab/ZBee437/releases).
3. **Wire the tag** to the RP2040 bridge (`v1.6`) and flash:

```bash
sudo python3 tools/nebular_debug_437.py --port /dev/ttyACM0 --flash ZBee437_<version>.bin
```

4. **Pair** with your Zigbee coordinator as described in Case 1.

## Home Assistant & Zigbee2MQTT Setup

### Zigbee2MQTT (Recommended)

*(Skip step 1 and remove `zbee437.mjs` from `external_converters/` if your Zigbee2MQTT version already includes built-in `ZBee437` support via `zigbee-herdsman-converters 26.145.0+`.)*

1. Copy [`z2m/zbee437.mjs`](z2m/zbee437.mjs) into your Zigbee2MQTT `external_converters/` directory (and set `enable_external_js: true` under `advanced:` on Zigbee2MQTT 2.11+).
2. Enable the external converter and OTA feed in `configuration.yaml`:

```yaml
external_converters:
  - zbee437.mjs

ota:
  zigbee_ota_override_index_location: https://steanlab.github.io/ZBee437/ota/index.json
```

3. Restart Zigbee2MQTT, pair the tag, and publish display updates via MQTT:

```json
{
  "layout": "dashboard",
  "title": "Home Overview",
  "lines": [
    "[temp] 21.8 °C",
    "[humidity] 46 %",
    "[power] 340 W",
    "[home] Armed"
  ],
  "rotation": 0,
  "accent": "yellow"
}
```

### Home Assistant ZHA

> **Status:** No ZHA quirk is currently included in this repository — use **Zigbee2MQTT** (`z2m/zbee437.mjs`) for full layout, LZ4 `custom_image`, and OTA support.

### Home Assistant Blueprints

Ready-to-use Home Assistant automation blueprints (for example, weather dashboard pushing and `nfc_tap` triggers) are available in [`ha/`](ha/).

## Documentation

| Path | Contents |
| :--- | :--- |
| [Flashing & Backup Guide](docs/FLASHING.md) | Full wired flashing guide, SWire pad pinouts, `512 KB` backup, and recovery tips |
| [Reliability & Flash Safety](RELIABILITY.md) | Upper-flash protection rules (`< 0x78000`) and `TLSR8258` reliability notes |
| [Web Backup Tool](docs/flasher.html) | Browser-based WebSerial flash dumper ([hosted tool](https://steanlab.github.io/ZBee437/)) |
| [RP2040 SWire Flasher](tools/nebular_debug_437.py) | CLI flasher & `512 KB / 1 MB` dumper with `>= 0x78000` protection |
| [Z2M Converter](z2m/zbee437.mjs) | Zigbee2MQTT external converter (`classic`, `sensor`, `alert`, `qr`, `chart`, `dashboard`, `custom_image`, rotation, `nfc_tap`) |
| [HA Blueprints](ha/) | Home Assistant automation blueprints |
| [OTA Index](docs/ota/index.json) | Zigbee2MQTT OTA firmware index |

## License & Credits

* Built on [ZigbeeTLc](https://github.com/pvvx/ZigbeeTLc) / Telink Zigbee SDK and shares its `0xFC00` v2 streaming UI architecture with [ZBee213](https://github.com/steanlab/ZBee213).
* Project code and documentation are released under the [MIT License](LICENSE).
