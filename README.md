# AMK Multi-Boot App Launcher for ESP32 CYD

A powerful, hardware-level multi-boot application launcher for ESP32 Cheap Yellow Displays (CYD) and smart display modules. Flash the launcher once to your board, then load and switch between any Arduino or ESP-IDF `.bin` applications directly from your MicroSD card.

> **Version:** `v2.0.0`  
> **Developer:** Aung Moe Khine  
> **Display Library:** `AMK_CYD_Universal_TFT` (Hardware auto-detection & frozen color standard)

---

## 🌟 Key Features

- **Hardware-Level Dual-Boot:** Boots into the launcher on every startup. Double-tap the screen anytime during the 5-second countdown to switch apps, or do nothing to auto-boot your active application.
- **MicroSD Card Carousel:** Simply drop compiled `.bin` sketches into the `/apps/` folder on a FAT32 MicroSD card — no recompiling or USB reflashing required.
- **Wireless Wi-Fi Web Drop:** Upload new applications directly from your phone or PC browser over local AP (`AMK-Launcher-WiFi`) with instant SD rescan and auto-return countdown modal.
- **Audio DAC Sound FX:** Crisp boot chime, button tap ticks, and action beeps via ESP32 DAC GPIO 26.
- **Universal Hardware Support:** Powered by `AMK_CYD_Universal_TFT`, supporting all ESP32 & ESP32-S3 boards (2.4", 2.8", 3.2", 3.5", 4.0", 4.3", 5.0", and 7.0") with both **Resistive (XPT2046)** and **Capacitive (GT911, CST820, FT6336U)** touch, and USB-C (ESP32-32E) & Micro-USB variants.
- **Light Sensor (LDR) Auto-Dimming:** Dynamic moving-average ambient light monitoring that smooths brightness automatically.
- **Smart Sleep:** Powers down the display backlight after 2 minutes of inactivity; simply tap the screen to wake.
- **Emergency Recovery:** Hold down the **BOOT button (GPIO 0)** during power-on or reset to immediately force-boot back to the launcher menu.

---

## 🆕 What's New in v2.0

- 🚀 **1.21 MB Launcher Partition (`test` @ `0x010000`):** Expanded launcher flash partition to 1,216 KB, providing abundant space for high-fidelity graphics, Wi-Fi web stack, and audio engine without bootloader overflow.
- 📡 **Built-in Wi-Fi Web Drop:** Wirelessly upload `.bin` firmware straight to your MicroSD card via softAP (`AMK-Launcher-WiFi` at `192.168.4.1`) from any smartphone or laptop with a dedicated `Finish & Return` button.
- 🔘 **Interactive AP Mode Exit Touch Feedback:** Added real-time visual touch responses (active cyan highlight, glowing border, and dynamic "Stopping AP Mode..." status) and audible click feedback to the Wi-Fi AP dismissal button, matching all primary navigation controls.
- ⏱️ **Auto-Rescan & Countdown Modal:** Automatic directory scanning immediately after Wi-Fi upload, featuring an animated 3-second countdown modal with tap-to-skip.
- 🔊 **Integrated Audio DAC Feedback:** Natural audio responses via ESP32 DAC on GPIO 26 — boot chime, touch clicks, and success tones.
- 🎨 **Seamless Borderless Boot Splash:** Refined boot screen geometry and background matching, eliminating square logo borders while maintaining 100% natural, crisp 16-bit RGB565 color reproduction.
- 🗺️ **Balanced 1.08 MB SPIFFS Partition:** Dedicated SPIFFS storage (`0x2F0000`) ensuring full compatibility with FlightRadar (OpenStreetMap flight tile caching) and yoRadio (Web UI, playlists, and station logos).

---

## 🚀 Quick Installation (Web Flasher)

1. Connect your **ESP32 CYD** (or supported smart display board) to your computer via USB using **Google Chrome** or **Microsoft Edge** (Web Serial API required).
2. Open the **Web Installer** page and click **⚡ Install AMK Launcher**.
3. Select your board's serial port (e.g., `COM4` on Windows or `/dev/ttyUSB0` on Linux/macOS) and wait for flashing to complete.
4. Prepare a **FAT32-formatted MicroSD card** using the starter kit below and insert it into the display's SD card slot.

---

## 📁 MicroSD Card Organization & Included Apps

Format your MicroSD card with **FAT32**. Extract the starter kit `AMK_CYD_SD_Card_Files.zip` directly to the root of your MicroSD card:

```text
SD Card Root (FAT32)
├── apps/
│   ├── AMK_Launcher.bin       <- Launcher
│   ├── Aquarium.bin           <- Digital Virtual Aquarium
│   ├── FlightRadar.bin        <- Live ADS-B Aircraft Tracking with OpenStreetMap
│   ├── FlipClock.bin          <- Retro Split-Flap Clock with NTP TimeSync
│   ├── TouchCalibration.bin   <- Precision Touchscreen Calibration Tool
│   ├── WeatherStation2.8.bin  <- Full Weather Station with 7-Day Forecast (2.8" CYD)
│   ├── WeatherStation3.5.bin  <- High-Resolution Weather Station (3.5" CYD)
│   └── yoRadio.bin            <- yoRadio Internet Radio
├── BMP32X32/                  <- Compact BMP Weather Icons (Root)
├── BMP64x64/                  <- High-Res BMP Weather Icons (Root)
├── PNG32x32/                  <- 32x32 PNG Weather Icons (Root)
├── PNG48x48/                  <- 48x48 PNG Weather Icons (Root)
├── PNG64x64/                  <- 64x64 PNG Weather Icons (Root)
├── PNG128x128/                <- 128x128 PNG Weather Icons (Root)
├── PNG256x256/                <- 256x256 PNG Weather Icons (Root)
├── flags/                     <- BMP Country Flags for World Clock (Root)
├── flags_png/                 <- PNG Country Flags for World Clock (Root)
└── Logo/                      <- AMK System & Splash Logos (Root)
```

### 📦 Included Applications

1. **🚀 AMK_Launcher.bin** — Multi-Boot App Launcher binary for MicroSD updates and recovery.
2. **🐠 Aquarium.bin** — Digital Virtual Aquarium with animated aquatic life and interactive touch feeding.
3. **✈️ FlightRadar.bin** — Live ADS-B aircraft flight tracking on OpenStreetMap with interactive pan & zoom.
4. **🕰️ FlipClock.bin** — Retro split-flap clock with automatic Wi-Fi NTP time synchronization, auto-DST timezones, LDR auto-dimming, and web control panel.
5. **🎯 TouchCalibration.bin** — Interactive touchscreen hardware calibration & test utility with jitter filter tuning, live drawing test, and permanent NVS flash storage.
6. **☀️ WeatherStation2.8.bin** — Full-featured weather station with current conditions, 7-day forecast, hourly temperature graph, and astronomical sun/moon tracking (for 2.8" CYD).
7. **🌤️ WeatherStation3.5.bin** — High-resolution weather station optimized for 3.5" (320x480) CYD displays.
8. **📻 yoRadio.bin** — yoRadio Internet Radio player with web UI, station playlists, and audio playback support.

> [!IMPORTANT]
> **Crucial Asset Placement Rule:**
> - Application `.bin` files **must** go inside the `/apps/` directory.
> - All supporting icon and asset folders (`BMP32X32/`, `BMP64x64/`, `PNG32x32/`, `PNG48x48/`, `PNG64x64/`, `PNG128x128/`, `PNG256x256/`, `flags/`, `flags_png/`, and `Logo/`) **must be placed directly in the ROOT of the SD card**, NOT inside `/apps/`.
>
> 📁 **Download Ready-to-Run Starter Kit:** [AMK_CYD_SD_Card_Files.zip](AMK_CYD_SD_Card_Files.zip) *(Direct Download from this Repository)*

---

## 📖 How to Use

### 1. Booting & Switching Apps
- On power-up, the board displays a **5-second boot countdown** and then automatically launches the last active application.
- **Double-tap the screen** during the countdown to open the **MicroSD App Carousel**.
- Swipe or tap through available `.bin` files in `/apps/` and tap to flash & boot your chosen app into `app0`.

### 2. Wireless App Upload (Wi-Fi Web Drop)
1. Tap the **Wi-Fi Web Drop** button inside the launcher menu to start the local Access Point.
2. Connect your phone or PC to Wi-Fi SSID **`AMK-Launcher-WiFi`**.
3. Open **`http://192.168.4.1`** in your browser and upload any `.bin` firmware directly to `/apps/`.
4. Tap **Finish & Return** (or exit AP mode on screen) — the launcher automatically rescans the MicroSD card with a 3-second countdown modal (tap to skip).

### 3. Emergency Recovery
- If a third-party app hangs, crashes, or hides the boot prompt, **press and hold the `BOOT` button (`GPIO 0`)** while powering on or pressing `RST` to force-boot straight back into the AMK Launcher.

---

## 🧩 Adding Your Own Custom Apps

You can run any compatible ESP32 Arduino or ESP-IDF firmware with the launcher:

1. Ensure your compiled sketch binary fits within the **`app0` slot (`1,728 KB` max)**.
2. In Arduino IDE, export your compiled binary via **Sketch → Export Compiled Binary** (generates a `.bin` file).
3. Copy the `.bin` file into `/apps/` on your FAT32 MicroSD card — or upload it wirelessly using **Wi-Fi Web Drop**.
4. *(Tip)* Run **TouchCalibration.bin** once per resistive-touch board so calibrated coordinates are saved in NVS flash for all apps using `AMK_CYD_Universal_TFT`.

---

## 🖥️ Supported Hardware & Displays

Powered by `AMK_CYD_Universal_TFT` autonomous hardware probing at boot:

- **Screen Sizes:** 2.4", 2.8", 3.2", 3.5", 4.0" SPI CYDs & 4.3", 5.0", 7.0" ESP32-S3 RGB panels
- **Board Variants:** Micro-USB CYD, USB-C (ESP32-32E), Elecrow, Waveshare, and ESP32-S3 RGB boards
- **Display Drivers:** `ILI9341`, `ST7789`, `ST7796`, `ST7262`
- **Touch Controllers:** Resistive (`XPT2046`) and Capacitive (`GT911`, `CST820`, `FT6336U`)

---

## 🛠️ Flash Memory Partition Table Layout (4MB Flash)

The installer configures an optimized 4MB flash layout with a dedicated 1.08 MB SPIFFS filesystem:

| Name | Type | SubType | Flash Offset | Size | Purpose |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Bootloader** | `bootloader` | — | `0x001000` | 28 KB | KeyBoot interceptor bootloader |
| **Partitions** | `partition` | — | `0x008000` | 3 KB | AMK Custom Partition Table |
| **otadata** | `data` | `ota` | `0x00E000` | 8 KB | OTA boot partition selector |
| **test** | `app` | `test` | `0x010000` | 1,216 KB | AMK Multi-Boot Launcher Application |
| **app0** | `app` | `ota_0` | `0x140000` | 1,728 KB | Target user application slot (flashed from SD card) |
| **spiffs** | `data` | `spiffs` | `0x2F0000` | 1,088 KB | Dedicated SPIFFS storage for OSM maps (FlightRadar), web UI & assets (yoRadio) |
