# ZBee437 Quick Start Guide
**Hanshow Nebular Pro 437Q-N** · 4.37" 4-Color E-Paper Display (Zigbee 3.0)

**Requires:** **Zigbee2MQTT** *(Home Assistant is supported via Zigbee2MQTT; ZHA is not supported).*

---

### 1. Add the Converter to Zigbee2MQTT *(First-Time Setup)*
*(Skip steps 1–3 if your Zigbee2MQTT installation already includes built-in ZBee437 support via `zigbee-herdsman-converters 26.145.0+` — in that case, remove any old `zbee437.mjs` from `external_converters/` unless you specifically need the UI `custom_image` field. Note: Zigbee2MQTT `2.14.x` still requires `zbee437.mjs`.)*

1. Download `z2m/zbee437.mjs` from **`https://github.com/steanlab/ZBee437`**.
2. Place it in your Zigbee2MQTT `data/external_converters/` folder (on Zigbee2MQTT `2.11.0+`, make sure `advanced: enable_external_js: true` is set in `configuration.yaml`).
3. **Restart Zigbee2MQTT** before pairing, or the tag will show as unsupported.

### 2. Pair the Tag
1. Enable **Permit join** in Zigbee2MQTT.
2. Because the `CF332544` battery is soldered in, **tap an NFC-enabled smartphone** against the tag (or power it on if unsealed). A factory-new tag will flash **yellow** twice, display **`ZBee437 / Waiting...`**, and immediately start Zigbee pairing (`bdb_networkSteerStart()`).
3. Wait **20–30 seconds** for pairing and device interview to finish (a `60 s` fast-poll window stays active right after joining).

### 3. Everyday Use
* **28-Second Refresh:** A full Black/White/Yellow/Red refresh takes ~28 seconds in two passes. Do not disconnect power during an update.
* **NFC Wake & Action:**
  * **When paired and online:** tapping an NFC phone flashes **green** twice, sends a **`toggle`** action to Zigbee2MQTT / Home Assistant, and keeps the tag awake for **30 seconds** so queued commands or custom images upload right away.
  * **When factory-new (unpaired):** tapping NFC flashes **yellow** twice and restarts Zigbee network search immediately.
  * **When disconnected from coordinator:** tapping NFC flashes **green** twice and triggers an immediate rejoin attempt (`app_rejoinNow()`).
* **Instant LED Alerts:** Use `notify_led` (`red`, `green`, `blue`, `yellow`) for a 5-second blink without spending energy on a screen refresh.
* **Layouts (`layout`):** `classic`, `sensor`, `alert`, `qr`, `chart`, `dashboard` (up to 4 `Label|Value` tiles), and `custom` (`480×176` 4-color image). Supports 32 inline icons (e.g. `[thermometer] 72°F`) and `0° / 90° / 180° / 270°` rotation.
* **OTA Updates:** Wireless firmware updates are available directly through Zigbee2MQTT OTA.

### 4. Unpairing / Factory Reset (Moving to Another Network)
* **Preferred method (when the old Zigbee2MQTT is still running):**
  1. In Zigbee2MQTT, click **Remove** on the device (**do NOT use Force remove**).
  2. Immediately **tap the tag with an NFC-enabled phone** to wake it so it receives the Zigbee `Leave` command and resets to pairing mode.
* **Factory reset without the old coordinator (e.g. after `Force remove` or moving networks):**
  * Tap an NFC-enabled phone against the tag **5 times within 20 seconds** *(available on updated ZBee437 firmware)*:
    * Taps 1–2: flash **green** (normal wake / rejoin).
    * Taps 3–4: flash **yellow** (factory-reset warning).
    * Tap 5: flashes **red**, erases Zigbee + saved display NV, and reboots straight into **`ZBee437 / Waiting...`** in pairing mode.

### 5. Troubleshooting: Hardware Reboot (`NRST + GND`)
If an unsealed tag freezes or needs a cold reboot without opening the enclosure on future steps *(power-cycling / rebooting does **not** unpair an already joined tag)*:
1. Gently lift the rubber gasket around the display near the LED at the top edge *(be careful not to pull or crease the display flex cable)*.
2. Underneath the display edge, right next to the LED, locate the two pads labeled **`NRST`** and **`GND`** *(avoid touching high-voltage display pads such as `VGH` / `VGL` / `VCOM`)*.
3. Briefly touch **`NRST`** and **`GND`** together with a metal wire or tweezers, then release.
4. The tag reboots, flashes the **green LED** twice, and on a factory-new tag automatically runs Zigbee pairing (with `ZigbeeTLc` background retries up to ~8.7 min, or instant restart on any NFC tap).

### Important Battery & Care Notes
* Powered by a **non-rechargeable** `CF332544` `3.0 V` Li-CFx primary lithium battery. **DO NOT RECHARGE.**
* To maximize battery life, avoid refreshing the screen more often than every **5–15 minutes** (use `notify_led` for frequent alerts). Below `2.55 V`, screen refreshes are safely skipped (`low_battery_skip`).

**Docs, Converters & Home Assistant Blueprints:**  
`https://github.com/steanlab/ZBee437`
