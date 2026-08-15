# ESPHome

A personal collection of [ESPHome](https://esphome.io/) device configurations for ESP32-based projects, integrated with [Home Assistant](https://www.home-assistant.io/) and, in one case, [Frigate](https://frigate.video/) for object detection.

## Projects

### 1. CatFeeder

**Path:** `CatFeeder/cat-feeder.yaml`

An automatic cat feeder built on an ESP32 driving a servo-actuated auger/lid, based on the logic from [snipep/Pet-Feeder-](https://github.com/snipep/Pet-Feeder-) but rewritten as native ESPHome YAML instead of raw Arduino/PlatformIO C++.

**Hardware:** ESP32 (esp32dev board), a servo (PWM on `GPIO12`), and a flow/weight sensor on `GPIO27` (currently stubbed with a `pulse_meter` placeholder — swap for a real HX711 load cell or pulse/flow meter for accurate gram measurement).

**Behavior:**
- Configurable **total grams/day** and **number of portions**, exposed as editable `number` entities in Home Assistant.
- Auto-dispenses evenly spaced portions between **9am and 9pm**, checked every 30 seconds via an `interval`.
- A manual **"Dispense One Portion"** button in Home Assistant triggers an immediate dispense, bypassing the time window.
- Daily counters (grams dispensed, portions dispensed) reset at midnight using time synced from Home Assistant.
- Live status (`Idle` / `Dispensing...` / `Food dispensed.`) and a computed **next feed time** are published back to HA as sensors.
- All feeding logic lives in two ESPHome `script`s: `dispense_portion` (open servo, wait for the flow sensor to confirm the portion left the hopper, close servo, update counters) and `recompute_next_feed_time` (works out when the next automatic dispense should fire).

### 2. LED-Blink

**Path:** `LED-Blink/led-blink.yaml`

A minimal example project for driving a common-cathode RGB LED as a full-featured `light` entity in Home Assistant.

**Hardware:** ESP32 (esp32dev board), RGB LED with legs on `GPIO25` (red), `GPIO26` (green), `GPIO27` (blue) via ~220-330Ω resistors, common cathode to GND. (For a common-anode LED, wire common to 3V3 and add `inverted: true` to each `ledc` output.)

**Behavior:**
- On boot, blinks red → green → blue once so you get visual confirmation the flash worked, before Home Assistant even connects.
- Exposes the LED as a single RGB `light` entity with full color/brightness control, plus two built-in effects (**Blink Fast**, **Blink Slow**) and a **Flicker** effect selectable from the entity's effect dropdown.
- Adds standalone dashboard buttons — **Red On**, **Green On**, **Blue On**, **RGB Off** — for quick manual control alongside the light entity's own toggle.

This project is intended as a simple reference/sanity-check config for a fresh ESP32 board.

### 3. ESPCam-Frigate

**Path:** `ESPCam-Frigate/detection-poc/`

A proof-of-concept pairing an ESP32-CAM, run as a **standalone IP camera** (no Home Assistant dependency), with **Frigate** for person/dog/cat object detection.

#### `espcam-hosted.yaml` — the camera firmware

- **Hardware:** AI-Thinker ESP32-CAM (OV2640 camera, marked "ESP-32S"), flashed via an ESP32-CAM-MB micro-USB download module. Uses the board's onboard PSRAM (required above the smallest resolutions).
- Hosts the camera directly on the device's own IP, independent of Home Assistant:
  - **MJPEG stream:** `http://<device-ip>:8080/`
  - **Snapshot:** `http://<device-ip>:8081/`
- Native ESPHome `api` (encrypted) and `ota` are also enabled, so the device can optionally still be added to Home Assistant and updated over the air, but neither is required just to use it as a plain IP camera.
- Falls back to a local WiFi access point (captive portal) if it can't join the configured network, so the device stays recoverable without re-flashing.
- All WiFi/API/OTA credentials are pulled from `secrets.yaml` via `!secret`.

#### `config.yml` — the Frigate detection config

- Points Frigate at the ESP32-CAM's MJPEG stream (`http://192.168.1.47:8080/`) for both the `go2rtc` live view and the `detect` role.
- Uses the **CPU detector** (`cpu1`) so it runs out of the box with no extra hardware — a few FPS at best, fine for a POC but not for real-time alerting. Swap in a Coral USB accelerator or an OpenVINO/GPU detector for production use.
- Tracks **person**, **dog**, and **cat** (min score 0.5, threshold 0.7).
- `record` is disabled — MJPEG (vs. RTSP) means Frigate can only use the stream for detection, not full-quality recording/clips.
- `snapshots` are enabled with timestamp + bounding box overlays, retained for 7 days by default.
- Note left in the config: routing the stream through Home Assistant's camera proxy (to reduce the ESP32 to a single client) was tried and reverted — Frigate runs as an HA Supervisor add-on, which doesn't read arbitrary `.env` files, so the `{FRIGATE_HA_TOKEN}` substitution never worked and requests 401'd. Going direct-to-ESP32 was simpler and already worked.

#### `secrets.yaml`

Holds the WiFi SSID/password, ESPHome API encryption key, OTA password, and fallback AP password referenced by `espcam-hosted.yaml` via `!secret`.

> ⚠️ **Security note:** `secrets.yaml` currently contains real-looking plaintext credentials committed alongside the config, and `CatFeeder/cat-feeder.yaml` / `LED-Blink/led-blink.yaml` hardcode the WiFi SSID/password directly in the YAML instead of using `!secret`. Before pushing this repo anywhere shared (GitHub, etc.), rotate these credentials and move all of them into `secrets.yaml` (or per-directory `secrets.yaml` files, as ESPHome supports) and exclude that file via `.gitignore`.

## Prerequisites

- [ESPHome](https://esphome.io/guides/installing_esphome) (CLI or the Home Assistant add-on) to compile and flash the `.yaml` configs.
- A running [Home Assistant](https://www.home-assistant.io/) instance — used for time sync and dashboard control in **CatFeeder** and **LED-Blink**, and optionally for **ESPCam-Frigate**.
- [Frigate](https://frigate.video/) (e.g. as a Home Assistant Supervisor add-on) for the **ESPCam-Frigate** detection POC.

## Repo layout

```
ESPHome/
├── CatFeeder/
│   └── cat-feeder.yaml
├── ESPCam-Frigate/
│   └── detection-poc/
│       ├── config.yml          # Frigate camera/detector config
│       ├── espcam-hosted.yaml  # ESPHome firmware for the ESP32-CAM
│       └── secrets.yaml        # Credentials referenced via !secret
└── LED-Blink/
    └── led-blink.yaml
```
