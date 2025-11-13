# 📡 SarsatJRXApp — User Interface Documentation

This page describes the user interface and functional layout of the **SarsatJRXApp**, a companion mobile application communicating with an external **COSPAS/SARSAT 406 MHz frame decoder** over Wi-Fi.

---

## 🖥️ Main Screen Overview

The main screen is divided into **three tabs**, accessible via the bottom navigation bar.



<span>&nbsp;<img width="30%" src="https://github.com/user-attachments/assets/bdcbb9ac-1599-402e-882d-9fdb2528a554" />&nbsp;</span>&nbsp;<span>&nbsp;<img width="30%" alt="image" src="https://github.com/user-attachments/assets/dbd70d8b-08e2-4959-8369-8dd235fbb5ca" />&nbsp;</span>&nbsp;<span>&nbsp;<img width="30%" alt="image" src="https://github.com/user-attachments/assets/df1a6291-0270-4748-b299-94f5acd1ba80" />&nbsp;</span>


### 🔹 1. Frame Info Tab
Displays the content of the latest received **COSPAS/SARSAT beacon frame**.

**Main elements:**
- **Frame title and type** (e.g., *Self-test 406*).
- **Protocol and decoding information.**
- **Beacon Hex ID** and serial number.
- **Latitude / Longitude** with a **navigation shortcut**:
  - Buttons to open **Google Maps** or **Waze** for direct navigation.
- **Beacon BCH1 / BCH2 integrity indicators** (green if OK, red if KO).
- **Maidenhead locator** calculated from coordinates.
- **Data field** displayed in hexadecimal, formatted over two lines.

If either **BCH1** or **BCH2** of a frame is invalid, a red frame is displayed around the frame info screen, and a red LED indicator appears in the header.

If no frame has been received yet, the message  
> “Waiting for the wave…”  
is displayed in the center of the screen.

---

### 🗺️ 2. Map Tab
Displays the **beacon location** on an interactive map using `react-native-maps`.  
- The current beacon position is shown with a marker.  
- Zoom and pan gestures are supported.  
- The map updates automatically when a new frame with valid coordinates is received.

---

### ⚙️ 3. Frame Detail Tab
Provides a structured complete view of the **decoded frame metadata**, including:
- Timestamp (date and UTC time)
- Country and protocol details
- Main and auxiliary device types
- Additional decoded data fields from the beacon frame.

---

## 🧭 Header Bar

The header is visible at the top of all screens and provides real-time system indicators.

<img width="432" height="55" alt="image" src="https://github.com/user-attachments/assets/ea2a536f-afc7-45c9-8cd6-09ce433dc579" />


| Element | Description |
|----------|--------------|
| 🕒 **Clock** | Displays the current local time. |
| 📶 **Connection status icon** | - 🖥️ `monitor-up` when the decoder is connected<br>- 🖥️ `monitor-x` (blinking) when disconnected |
| 💾 **SD card icon** | Indicates whether the decoder’s SD card is mounted. |
| 🔋 **Battery indicator** | A custom-drawn battery gauge filled in **green/orange/red** according to charge percentage, with the numeric percentage displayed inside. |
| :traffic_light: **Activity indicator** | Shows decoder signal activity status. |

---

## 🦶 Footer Bar

The footer provides **frame navigation** and **status timing**.

<img width="435" height="66" alt="image" src="https://github.com/user-attachments/assets/b15b86a9-6405-42e9-85f9-b8883e239c64" />

| Element | Description |
|----------|--------------|
| ⬅️ / ➡️ **Previous / Next buttons** | Navigate between stored frames. |
| ⏱️ **Countdown spinner** | A continuously rotating indicator showing the time remaining before the next frame is expected. |
| 🔢 **Frame index indicator** | Shows “Frame X / N”. |
| ⚙️ **Settings shortcut** | Allows quick access to the Settings screen. |

---

## ⚙️ Settings Screen

Accessible from bottom-left gear icon shortcut, the **Settings screen** is divided into several functional sections.

<span>&nbsp;
<img width="648" height="1440" alt="image" src="https://github.com/user-attachments/assets/074b84e5-823b-4f0e-bd3c-dd2d0707f644" />
&nbsp;</span>
<span>&nbsp;
<img width="648" height="1440" alt="image" src="https://github.com/user-attachments/assets/372658ea-577e-471a-b8d5-7ab728b9abb8" />
&nbsp;</span>
<span>&nbsp;
<img width="648" height="1440" alt="image" src="https://github.com/user-attachments/assets/3b604e02-b008-4a18-a634-d6168110ef7e" />
&nbsp;</span>
<span>&nbsp;
<img width="648" height="1440" alt="image" src="https://github.com/user-attachments/assets/1da73623-ad24-4b66-9837-1a5de4e5e6f4" />
&nbsp;</span>

---

### 🌐 Decoder Address
Allows configuring the IP or hostname of the decoder device.

- **Editable combo box**:  
  Lists recently used URLs and allows entering a custom one (e.g., `http://sarsatjrx.local` or a direct IP address).  
  Custom URLs are saved for future launches.
- **QR code scanner**:  
  Opens the device camera to scan a QR code containing the decoder’s URL.

---

### 🔔 Application Settings

Controls the app’s local behavior and notifications:

| Setting | Type | Description |
|----------|------|-------------|
| Countdown notification | Toggle | Enable beep during frame countdown. |
| Frame audio notification | Toggle | Play sound when a new frame is received. |
| Frame vibrate notification | Toggle | Vibrate on frame reception. |
| Audio feedback | Toggle | Enable short confirmation sounds. |
| Vibration feedback | Toggle | Enable tactile feedback for UI actions. |

---

### 📡 Decoder Configuration

The app retrieves and updates decoder configuration values through the `/config` HTTP endpoint.  
Settings are grouped into functional categories.

#### 📻 Radio
| Parameter | Type |
|------------|------|
| frameSound | Toggle |
| countdownSound | Toggle |
| countdownLeds | Toggle |
| reloadCountdown | Toggle |
| countdownDuration | Numeric (+/– buttons) |
| fliterOrbito | Toggle |
| filterInvalid | Toggle |

#### 🔊 Sound
| Parameter | Type |
|------------|------|
| touchSound | Toggle |
| buzzerLevel | Numeric (+/– buttons) |

#### 💡 Display
| Parameter | Type |
|------------|------|
| displayReverse | Toggle |
| showBatPercentage | Toggle |
| showBatWarnMessage | Toggle |
| screenOffOnCharge | Toggle |
| allowFrameSimu | Toggle |

#### 📶 Wi-Fi
| Parameter | Type |
|------------|------|
| wifiSsid / PassPhrase (1–3) | Text fields |
| timeZone | Text field |
| wifiMode, wifiStatus, wifiIP, DNS, RSSI, etc. | Read-only |

---

### 💾 SD Card Information
Read-only indicators showing:
- Mount status (checkbox)
- Total and used space (formatted in kB and bytes)

---

### ⚙️ System Information
Displays hardware and firmware details retrieved from the decoder:

| Parameter | Example |
|------------|----------|
| Firmware version | 1.0.3 |
| Chip model / cores / frequency | ESP32 (2 cores, 240 MHz) |
| RAM / PSRAM usage | 512 kB free / 2 MB total |
| Flash size / frequency | 4 MB @ 80 MHz |
| Power state / battery % / Vcc | e.g. 3.7 V @ 87 % |
| Uptime | Human-readable duration |

---

## 🧩 Data Communication

- The app communicates via **HTTP** with the decoder at  
  `http://<deviceURL>` for configuration and frame data.
- It subscribes to **Server-Sent Events (SSE)** from  
  `http://<deviceURL>/sse` to receive:
  - Real-time frame notifications
  - Countdown ticks (1 Hz updates)

---

## 🔉 Notifications and Feedback

- The app plays a short **beep sound** when:
  - A new frame is received,
  - Countdown ticks occur (if enabled).
- Optionally vibrates the device.
- Audio uses **notification output** instead of pausing media playback.

---

## 🧠 Behavior Summary

- The app maintains connection state (`connected` / `disconnected`) and reconnects automatically when the decoder becomes reachable.  
- Background operation is preserved using **AppState listeners** and **reconnect timers**.  
- The UI prevents screen sleep.  
- The app stores user preferences persistently with `AsyncStorage`.

---

## 📱 Platform Support

- **Android (recommended)**  
  Full support for SSE, sounds, haptics, and Wi-Fi.
- **iOS (via Expo Go)**  
  Same UI; QR scanning and vibration supported.

---
