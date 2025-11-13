# 🛰️ SarsatJRX Decoder — User Interface Documentation

This page describes the **on-device user interface** of the **SarsatJRX 406 MHz decoder**, which provides real-time display and control of received COSPAS/SARSAT beacon frames.

The decoder features a touch display with multiple functional tabs, a shared header and footer, and a dedicated Settings area.

---

## 🖥️ Main Screen Overview

The main decoder interface is organized into **four tabs**, accessible through the bottom navigation bar.

---

### 🗺️ 1. Map Tab

Displays the **transaction information** (beacon frame data) along with the **beacon location** on a map.

**Features:**
- Same transaction details as in the app:
  - Frame title, protocol, beacon ID, coordinates, BCH1/BCH2 status, etc.
- **QR Code** that opens **Google Maps** at the beacon coordinates when scanned by a mobile device.
- **Map view** centered on the beacon’s latitude and longitude.
- Updates automatically upon each new received frame.

---

### ℹ️ 2. Info Tab

Displays **transaction information only**, without the map or QR code.

**Displayed fields include:**
- Timestamp (date and UTC time)
- Frame title and protocol
- Beacon Hex ID and serial number
- Country and protocol description
- Main and auxiliary device types
- BCH1/BCH2 integrity results
- Optional decoded auxiliary data

This view mirrors the **Info tab** in the SarsatJRX mobile app.

---

### 🧩 3. Detail Tab

Shows full **transaction information** plus an **additional QR code** that links to a detailed web page with the **complete frame decoding report**.

**Contents:**
- All standard frame information (same as Info tab)
- Detailed field breakdowns (protocol subfields, error correction, auxiliary data, etc.)
- **QR Code** linking to the internal decoder web endpoint for that frame’s decoding results.

> Scanning the QR code opens a browser or the mobile app’s detailed view.

---

### 🔍 4. Hex View Tab

Displays **transaction information** together with the **raw hexadecimal representation** of the 406 MHz beacon frame.

**Contents:**
- Standard header fields (title, protocol, timestamp)
- **Hexadecimal frame dump** formatted over multiple lines for readability
- Optional binary representation for analysis

This tab is primarily for debugging and validation purposes.

---

## 🧭 Header Bar

The decoder’s header matches that of the mobile application.

| Element | Description |
|----------|--------------|
| 🕒 **Clock** | Displays the current system time (RTC). |
| 💾 **SD card icon** | Indicates whether the SD card is mounted and writable. |
| 🌊 **Signal / activity LEDs** | Show status of the last received frame and frame validity. |
| 🔋 **Battery indicator** | Custom-rendered battery gauge (green/orange/red fill) with numeric percentage displayed inside. |
| 📶 **Connection indicator** | Shows Wi-Fi connection state and active link status. |
| ⚙️ **Settings button** | Opens the Settings screen. |

If **BCH1** or **BCH2** validation fails, the screen border turns red and the corresponding LEDs light up red and blue for two seconds.

---

## 🦶 Footer Bar

The footer is shared with the mobile app and allows navigation and status display.

| Element | Description |
|----------|--------------|
| ⬅️ / ➡️ **Previous / Next buttons** | Navigate through stored frames. |
| 🔢 **Frame index** | Shows “Frame X / N”. |
| ⏱️ **Countdown spinner** | Continuously rotating indicator showing time until the next frame is expected. |
| ⚙️ **Settings shortcut** | Quick access to decoder Settings. |

---

## ⚙️ Settings Screen Overview

The **Settings screen** contains several **tabs**, accessible through a top or side navigation bar.  
Each tab contains grouped configuration parameters.

---

### 📻 Radio Tab
Configures all parameters related to radio signal handling and frame processing.

| Parameter | Type | Description |
|------------|------|-------------|
| frameSound | Toggle | Enable sound on frame reception. |
| countdownSound | Toggle | Enable sound during countdown. |
| countdownLeds | Toggle | Use LEDs to indicate countdown. |
| reloadCountdown | Toggle | Automatically restart countdown after frame. |
| countdownDuration | Numeric | Duration (seconds) of the countdown. |
| fliterOrbito | Toggle | Enable orbital frame filtering. |
| filterInvalid | Toggle | Filter out invalid frames. |

---

### ⚙️ Settings Tab
Groups general settings for sound, network identity, and device IP configuration.

| Parameter | Type | Description |
|------------|------|-------------|
| buzzerLevel | Numeric | Output level of the buzzer (0–255). |
| touchSound | Toggle | Enable touch sound feedback. |
| decoderIP | Text + QR | Shows the decoder IP address and displays a **QR code** for easy scanning by the mobile app. |

---

### 💡 Display Tab
Controls visual display preferences.

| Parameter | Type | Description |
|------------|------|-------------|
| displayReverse | Toggle | Invert screen colors for better contrast. |
| showBatPercentage | Toggle | Display battery percentage in header. |
| showBatWarnMessage | Toggle | Show low-battery warning message. |
| screenOffOnCharge | Toggle | Automatically turn off the screen when charging. |
| allowFrameSimu | Toggle | Enable frame simulation mode. |

---

### 📶 Wi-Fi Tab
Manages Wi-Fi connectivity, credentials, and status.

| Parameter | Type | Description |
|------------|------|-------------|
| wifiSsid / wifiPassPhrase | Text | Primary Wi-Fi credentials. |
| wifiSsid1 / wifiPassPhrase1 | Text | Secondary Wi-Fi credentials. |
| wifiSsid2 / wifiPassPhrase2 | Text | Tertiary Wi-Fi credentials. |
| timeZone | Text | Time zone string for RTC synchronization. |
| wifiMode | Read-only | Operating mode (e.g. STA/AP). |
| wifiStatus | Read-only | Connection status. |
| wifiRSSI | Read-only | Signal strength. |
| wifiIP / Gateway / DNS | Read-only | Network configuration. |
| wifiMacAddress | Read-only | Device MAC address. |

---

### 💾 SD Card Tab
Displays SD card state and usage information.

| Parameter | Type | Description |
|------------|------|-------------|
| sdCardMounted | Checkbox | True if SD card is mounted. |
| sdCardTotalBytes | Read-only | Total capacity, shown in kB and bytes. |
| sdCardUsedBytes | Read-only | Used space, shown in kB and bytes. |

---

### ⚙️ System Info Tab
Shows read-only hardware, firmware, and runtime metrics.

| Parameter | Example |
|------------|----------|
| firmwareVersion | 1.0.3 |
| sketchInfo | “Build 2025-03-04, Commit a1b2c3” |
| chipModel / chipCores / chipFrequency | ESP32, 2 Cores, 240 MHz |
| ramSize / ramFree | 512 kB / 256 kB free |
| psRamSize / psRamFree | 2 MB / 1.5 MB free |
| flashSize / flashFreq | 4 MB @ 80 MHz |
| powerVcc / powerBatteryPercentage | 3.7 V / 87 % |
| powerState | On battery / Charging |
| upTime | System runtime since last boot |

---

## 🔗 Communication Summary

- The decoder exposes an **HTTP interface** for the SarsatJRXApp:
  - `/` → Current frame
  - `/sse` → Server-Sent Events (frame and countdown updates)
  - `/config` → Configuration GET/POST
  - `/system` → System information

- Data is transmitted in **key/value text format** (no JSON) for performance reasons.

---

## 🧠 Behavior Summary

- The UI updates in real time upon frame reception.
- LEDs and buzzer respond to event triggers (frame valid/invalid, countdown, etc.).
- User settings persist across power cycles.
- The system prevents screen sleep during operation.
- When the Wi-Fi link is active, the mobile app synchronizes automatically via SSE.

---

## ⚡ Platform Details

| Component | Description |
|------------|-------------|
| MCU | ESP32-S3 or equivalent |
| Display | Touchscreen TFT |
| Storage | SD card for frame logs |
| Network | Wi-Fi 2.4 GHz |
| Power | Battery-powered with charge monitoring |
| Interface | HTTP server with live SSE feed |

---

## 📱 Integration with SarsatJRXApp

The mobile application automatically connects to the decoder using the configured IP or hostname, synchronizes frames, and mirrors all data displayed on the device (including system and configuration values).  
Scanning the decoder’s QR code on the **Settings** screen automatically updates the app’s decoder URL.

---
