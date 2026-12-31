# ZBee437 — Custom Zigbee 3.0 Firmware for Hanshow Nebular Pro 437Q-N

[![Version](https://img.shields.io/github/v/release/steanlab/ZBee437?style=flat-square)](https://github.com/steanlab/ZBee437/releases)
[![Zigbee2MQTT](https://img.shields.io/badge/Zigbee2MQTT-26.146.0%2B_built--in-brightgreen?style=flat-square)](https://github.com/Koenkk/zigbee-herdsman-converters/pull/14238)
[![Display](https://img.shields.io/badge/Display-480×176_BWRY-red?style=flat-square)](#key-capabilities)
[![License](https://img.shields.io/badge/License-MIT-blue?style=flat-square)](LICENSE)

> **Custom Zigbee 3.0 firmware for the Hanshow Nebular Pro 437Q-N** — turns the 4.37-inch four-color (`480×176`, Black/White/Yellow/Red) commercial Electronic Shelf Label into an autonomous Zigbee smart-home display with 0 mW static retention, native Zigbee2MQTT & Home Assistant integration, NFC tap interaction, and wireless Zigbee OTA updates.

> **Project pages:** [Releases & OTA](https://github.com/steanlab/ZBee437/releases) | [Flashing Guide](docs/FLASHING.md) | [WebSerial Backup](https://steanlab.github.io/ZBee437/flasher.html) | [HA Community](https://community.home-assistant.io/t/zbee-open-source-zigbee-3-0-firmware-for-15-hanshow-e-ink-price-tags-1-54-to-4-37-native-z2m-merged-zha-blueprints/1040825) | [Reddit](https://www.reddit.com/r/homeassistant/comments/1yqxkcw/a_comment_here_convinced_me_to_finish_the_42/)

---

<img src="docs/images/zbee_437.jpg" alt="Hanshow Nebular Pro 4.37&quot; tag running ZBee437 Zigbee 3.0 firmware" width="100%">

## Hardware Summary

| Subsystem | Specification |
|---|---|
| **Tag Model** | Hanshow Nebular Pro **437Q-N** (`HSEL4Q_04_37M_32`, factory record `0x2B`) |
| **MCU / Radio** | Hanshow `HS9118` (**Telink TLSR8258**, IEEE 802.15.4 / Zigbee 3.0, 24 MHz) |
| **Flash** | `512 KiB` internal SPI Flash (observed JEDEC IDs `eb6013`, `681013`) |
| **Display** | `4.37"` 4-color BWRY E-Paper (`480 × 176` px landscape / `176 × 480` portrait), two-pass LUT waveform from protected `0x78000..0x7AFFF` |
| **User Feedback** | Common-anode **RGB LED** (red / green / blue / yellow pulse alerts) |
| **Input** | **NFC Tap (`FM11NT083V`)** — wakes tag from deep sleep, starts pairing if unpaired, sends Zigbee `On/Off` `toggle` when online, or 5-tap factory reset |
| **Power** | `CF332544` `3.0 V` 750 mAh Li-CFx pouch cell (primary / non-rechargeable, **do not charge**) |

---

## Documentation & Tools in This Repository

| Path | Description |
|---|---|
| [`docs/FLASHING.md`](docs/FLASHING.md) | Complete RP2040 bridge wiring, safety rules, dual backup guide, `0x78FC` lock recovery, and stock rollback |
| [`docs/flasher.html`](docs/flasher.html) | [Read-Only WebSerial Backup Tool](https://steanlab.github.io/ZBee437/flasher.html) — captures verified `512 KiB` backups and inspects `0x78000` waveform CRC & `0x7E000` factory record offline |
| [`RELIABILITY.md`](RELIABILITY.md) | Why browser WebSerial writes fail on 437Q-N and why wired flashing uses `tools/nebular_debug_437.py` |
| [`tools/nebular_debug_437.py`](tools/nebular_debug_437.py) | Primary Python CLI flasher (RP2040 bridge v1.6) with dual readback verification, NV wipe, `< 0x78000` write guard, and automatic rollback |
| [`tools/probe_437.py`](tools/probe_437.py) | Read-only SWire runtime probe for CPU PC, SRAM (`0x840000`), GPIO, and clock diagnostics |
| [`tools/zbs1_test.py`](tools/zbs1_test.py) | Generates or publishes compact `ZBS1` 1–4 sensor 24h sparkline `custom_image` payloads |
| [`z2m/zbee437.mjs`](z2m/zbee437.mjs) | External Zigbee2MQTT converter for older Z2M builds (`26.146.0+` includes native built-in support with UI `custom_image`) |
| [`ha/`](ha/) | Ready-to-use Home Assistant Blueprints (24h Sparklines, Dashboard, Sensor, Alert, NFC Tap) |
| [`docs/ota/index.json`](docs/ota/index.json) | Zigbee2MQTT OTA index (`IMAGE_TYPE = 0x8437`, `MANUFACTURER_CODE = 0x1141`) |

---

## ZBee Firmware Family

All ZBee firmwares share a unified Zigbee cluster (`0xFC00`), icon set, layouts, and OTA architecture — choose the repository matching your ESL tag:

| Repository | Size | Resolution & Colors | SoC | Supported Tag Models | Protocol Engine |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **[ZBee154](https://github.com/steanlab/ZBee154)** | 1.54" / 1.60" | `200×200` (BWRY / BWR) | `TLSR8359` | Nebular 154Q-N / Plus / Pro, Nebular 154R-N, Stellar Pro-154R-N, Polaris 160SQ-NP | `0xFC00` v1 (5 layouts, 24 icons) |
| **[ZBee213](https://github.com/steanlab/ZBee213)** | 2.13" / 2.30" | `250×122` BWR/BWRY, `212×104` BW | `TLSR8359` | Stellar Pro-213R-N, Stellar-M3N@ (`JD79656`/`SSD1680`/`UC`), Stellar-MN@, Stellar-MFN@, Polaris Pro 230SQ-N | `0xFC00` v2 (7 layouts, `dashboard`, LZ4 + `ZBS1`, 32 icons) |
| **[ZBee350](https://github.com/steanlab/ZBee350)** | 3.50" | `480×232` (BWRY) | `TLSR8258` / `TLSR8359` | Polaris Pro 350EQ-HN (`HSEL40_03_50M_46`) | `0xFC00` v2 (7 layouts, `dashboard`, 20 KiB LZ4 + `ZBS1`, 32 icons) |
| **[ZBee420](https://github.com/steanlab/ZBee420)** | 4.20" | `400×300` (BWR / BWRY) | `TLSR825x` / `TLSR8359` | Stellar-XL-3N@ E31PA *(reed switch)*, Stellar Pro 420R-N D5LW, Polaris Pro 420 QN (`HSEL3_04_20M_32`) | `0xFC00` v2 (7 layouts, `dashboard`, 16 KiB LZ4 + `ZBS1`, 32 icons) |
| **[ZBee437](https://github.com/steanlab/ZBee437)** *(this repo)* | 4.37" | `480×176` (BWRY) | `TLSR8258` | Nebular Pro 437Q-N (`HSEL4Q_04_37M_32`) | `0xFC00` v2 (7 layouts, `dashboard`, 12 KiB LZ4 + `ZBS1`, 32 icons) |

---

## Key Capabilities

* **7 Procedural & Custom Layouts (`0..6`) + `ZBS1` Sparklines:** `classic`, `sensor` (hero value + unit), `alert` (high-contrast banner), `qr` (on-tag QR generator up to 106 bytes), `chart` (up to 44 bars), `custom` (`12 KiB` flash slot holding LZ4/XOR compressed `480×176` BWRY images or compact ~220–300 B `ZBS1` 1–4 sensor 24h sparkline scenes with auto-`custom` switching, all 4 rotations, `invert`, `accent`, and hash deduplication), and `dashboard` (adaptive 1–4 `key|value` tiles).
* **Runtime Rotation (`0°`, `90°`, `180°`, `270°`):** Switches seamlessly between landscape (`480×176`) and portrait (`176×480`), persisted in NV.
* **Multi-Language & Packed Fonts:** DejaVu-based `SM`/`MD` fonts supporting Latin, Polish, Lithuanian, German, French, and Cyrillic glyphs plus tightly bit-packed `LG`/`XL` hero fonts and 32 native `32×32` icons.
* **NFC Tap Action (`FM11NT083V`):** Wakes the tag immediately; starts `bdb_networkSteerStart()` when factory-new, sends Zigbee `On/Off` `toggle` + `CheckIn` + `30 s` fast-poll when online, triggers `app_rejoinNow()` when disconnected, and performs a 5-tap (`20 s` window) factory reset without opening the case.
* **RGB LED Alerts:** One-shot 5 s blink (`red`, `green`, `blue`, `yellow`) without waiting for a 28 s e-paper refresh.
* **Wireless OTA Updates:** Dedicated `184 KiB` OTA bank (`0x40000..0x6DFFF`) keeping factory waveform (`0x78000..0x7FFFF`) strictly read-only.

---

## Mandatory Safety Rules (Read Before Connecting Wires)

1. **Disconnect or desolder the `CF332544` battery** before attaching any programmer leads. It is a primary `3.0 V` Li-CFx cell — **never charge or back-feed it with external `3.3 V`**.
2. **Power exclusively from programmer `3.3 V`** (never `5 V`).
3. **Wire only to MCU-side pads (`NRST`, `SWS`, `VCC`, `GND`)** — never touch display charge-pump test pads (`VGH`, `VGL`, `VSH1`, `VSH2`, `VSL`, `VCOM`).
4. **Always keep your `before-1.bin` backup:** the 437Q-N display controller has no internal LUT storage. Its waveform tables live in internal SPI flash (`0x78000..0x7AFFF`).

---

## Getting Started

### Case 1: Your tag already has ZBee437 pre-flashed

> No programmer, no soldering, no cables needed.

1. Enable **Permit Join** in Zigbee2MQTT (`ZBee437` is natively supported in Zigbee2MQTT `26.146.0+` via PR `#14205` & `#14238`, live on Z2M `dev` and arriving in the next stable release; for older versions add `z2m/zbee437.mjs` first).
2. Because the `CF332544` battery is soldered in, wake/start pairing via NFC:
   * **Factory-new tag (showing `ZBee437 / Waiting...`):** tap an NFC-enabled smartphone against the tag — it flashes **yellow** twice and restarts Zigbee `bdb_networkSteerStart()` immediately (even if the initial boot pairing window slowed down).
   * **Tag previously paired to another/test coordinator (no `Remove` done):** tap an NFC phone **5 times within 20 seconds** (taps 1–2 flash green, taps 3–4 warn yellow, tap 5 flashes red and resets Zigbee + display NV to factory-new, rebooting straight into `Waiting...`).
   * **Already open PCB:** a brief touch between `NRST` and `GND` reboots the MCU (without wiping NV).
3. Wait ~10–30 seconds for Zigbee2MQTT interview and configuration to finish (a `60 s` fast-poll window stays active right after joining).

### Case 2: Flashing a stock Hanshow 437Q-N tag

> Requires an **RP2040-Zero** or **Raspberry Pi Pico** running **bridge firmware v1.6** ([`docs/FLASHING.md`](docs/FLASHING.md)).

1. Install Python dependencies and capture a verified `512 KiB` factory backup first (or use [Read-Only WebSerial Backup Tool](https://steanlab.github.io/ZBee437/flasher.html)):

    python3 -m pip install pyserial pyusb libusb-package
    python3 tools/nebular_debug_437.py --list-ports
    python3 tools/nebular_debug_437.py --custom-firmware ZBee437-<version>.bin --seconds 5

2. Download `ZBee437-<version>.bin` from [Releases](https://github.com/steanlab/ZBee437/releases) and flash via the RP2040 bridge:

    python3 tools/nebular_debug_437.py --apply --custom-firmware ZBee437-<version>.bin --seconds 15

3. Disconnect `SWS` and `NRST` (`PA7` is shared with the blue LED), then power the tag from `3.0 V` battery or `3.3 V`. Within ~28 seconds the screen renders `ZBee437 / Waiting...` (`ID 8437`).

*(Read [`docs/FLASHING.md`](docs/FLASHING.md) for wiring tables, Linux `udev` rules, `0x78FC` lock recovery, and `--no-wipe-nv` re-flashing.)*

---

## Home Assistant & Zigbee2MQTT Setup

### Zigbee2MQTT

1. **Zigbee2MQTT (`zigbee-herdsman-converters >= 26.146.0`):** `ZBee437` is built in natively (`PR #14205` & `PR #14238`). No external converter is required for standard layouts, LED alerts, sensors, `custom_image` UI expose, `"ZB"`-framed payloads, or raw LZ4+XOR payloads.
2. **Older Zigbee2MQTT builds:** download [`z2m/zbee437.mjs`](z2m/zbee437.mjs) into `zigbee2mqtt/data/external_converters/`, set `enable_external_js: true` in `configuration.yaml` (required on Z2M 2.11+), and restart Zigbee2MQTT.
3. **Enable ZBee437 OTA updates** (optional) by adding to `zigbee2mqtt/data/configuration.yaml`:

    ota:
      zigbee_ota_override_index_location: https://raw.githubusercontent.com/steanlab/ZBee437/main/docs/ota/index.json

Publish JSON payloads to `zigbee2mqtt/<device_name>/set`:

    {
      "layout": "dashboard",
      "line1": "[thermometer] Living|21.8°C",
      "line2": "[humidity] Humidity|46%",
      "line3": "[energy] Power|340 W",
      "line4": "[home] Security|Armed",
      "rotation": "0",
      "accent": "yellow"
    }

### Home Assistant Blueprints

Import any blueprint from [`ha/`](ha/):

| Blueprint | File | Trigger / Purpose |
|---|---|---|
| **24h Sensor Sparklines (`ZBS1`)** | [`ha/zbee437_sparklines.yaml`](ha/zbee437_sparklines.yaml) | 1–4 sensors with current/min/max & 24h sparklines via `recorder.get_statistics`, schedule & NFC `toggle` |
| **Adaptive Dashboard** | [`ha/zbee437_dashboard.yaml`](ha/zbee437_dashboard.yaml) | 1–4 `key\|value` tiles with inline `[icon]` prefixes and e-paper throttling |
| **Smart Sensor** | [`ha/zbee437_sensor.yaml`](ha/zbee437_sensor.yaml) | Hero temperature/humidity/CO2 readout, instant delta jump, red threshold alert |
| **Alert & LED** | [`ha/zbee437_alert.yaml`](ha/zbee437_alert.yaml) | High-contrast alarm banner or zero-refresh RGB LED flash |
| **NFC Tap Action** | [`ha/zbee437_nfc_tap.yaml`](ha/zbee437_nfc_tap.yaml) | Triggers any HA action on Zigbee `On/Off` `toggle` from NFC tap (`zigbee2mqtt/<name>/action` = `"toggle"`) |

---

## License

MIT License — see [LICENSE](LICENSE).
