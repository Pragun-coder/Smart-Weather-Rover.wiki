<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Pragun Smart Weather Rover 2026 — Wiki</h1>
<p>An IoT-enabled, solar-assisted weather and surveillance rover built around an Arduino Nano, a Python/Termux base station, and a live web dashboard.</p>
<hr>
<h2>Table of Contents</h2>
<ul>
<li><a href="https://claude.ai/chat/4e36844f-24a4-4dfb-8aa2-1f56adea0063#overview">Overview</a></li>
<li><a href="https://claude.ai/chat/4e36844f-24a4-4dfb-8aa2-1f56adea0063#system-architecture">System Architecture</a></li>
<li><a href="https://claude.ai/chat/4e36844f-24a4-4dfb-8aa2-1f56adea0063#hardware">Hardware</a></li>
<li><a href="https://claude.ai/chat/4e36844f-24a4-4dfb-8aa2-1f56adea0063#wiring-reference">Wiring Reference</a></li>
<li><a href="https://claude.ai/chat/4e36844f-24a4-4dfb-8aa2-1f56adea0063#software-stack">Software Stack</a></li>
<li><a href="https://claude.ai/chat/4e36844f-24a4-4dfb-8aa2-1f56adea0063#setup-guide">Setup Guide</a></li>
<li><a href="https://claude.ai/chat/4e36844f-24a4-4dfb-8aa2-1f56adea0063#thingspeak-field-mapping">ThingSpeak Field Mapping</a></li>
<li><a href="https://claude.ai/chat/4e36844f-24a4-4dfb-8aa2-1f56adea0063#vdoninja-live-video--camera-control">VDO.Ninja Live Video &amp; Camera Control</a></li>
<li><a href="https://claude.ai/chat/4e36844f-24a4-4dfb-8aa2-1f56adea0063#known-issues--fixes">Known Issues &amp; Fixes</a></li>
<li><a href="https://claude.ai/chat/4e36844f-24a4-4dfb-8aa2-1f56adea0063#future-scope">Future Scope</a></li>
</ul>
<hr>
<h2>Overview</h2>
<p>The rover combines real-time teleoperation, environmental sensing, live video, and cloud data logging into a single solar-assisted platform. It's driven and monitored remotely through a web dashboard, with a phone mounted on the rover acting as the bridge between the Arduino and the internet.</p>
<p><strong>Core capabilities:</strong></p>
<ul>
<li>Real-time driving over MQTT (press-and-hold controls with auto-repeat)</li>
<li>Live temperature, humidity, pressure, rain, and soil moisture sensing</li>
<li>Live GPS position and route tracking on the dashboard map</li>
<li>WebRTC video streaming with genuine remote camera on/off control</li>
<li>Automatic cloud data logging to ThingSpeak</li>
<li>Dual, electrically isolated power rails with solar-assisted charging</li>
<li>Motor safety watchdog (auto-stops if commands stop arriving)</li>
</ul>
<hr>
<h2>System Architecture</h2>
<pre><code>[ Web Dashboard ] --(MQTT over WebSockets, wss:8084)--&gt; [ Python Bridge on Phone (Termux) ] --(USB Serial)--&gt; [ Arduino Nano ]
                                                                    |                                              |
                                                                    v                                              +--&gt; PCF8574 --&gt; Right Motor (Fwd/Rev)
                                                             ThingSpeak (~every 16s)                                +--&gt; Direct Pins --&gt; Left Motor (Fwd/Rev)
                                                                                                                     +--&gt; PCF8574 --&gt; Headlight Relay
                                                                                                                     +--&gt; Direct Pin (D6) --&gt; Cooling Fan Relay
                                                                                                                     +--&gt; Sensors (DHT11, BMP180, GPS, Rain, Soil)

[ Web Dashboard ] --(WebRTC via VDO.Ninja, proxy mode)--&gt; [ Phone Camera (VDO.Ninja App) ]
</code></pre>
<p><strong>Telemetry path:</strong> Arduino → USB Serial → Python bridge (auto-detects CSV or JSON) → MQTT publish → Dashboard (charts, map, battery readouts) → periodic snapshot to ThingSpeak.</p>
<p><strong>Command path:</strong> Dashboard button (press-and-hold) → MQTT publish (repeated every 300ms while held) → Python bridge → USB Serial → Arduino → motor/relay outputs.</p>
<p><strong>Video path:</strong> Phone (VDO.Ninja app, room-based) → VDO.Ninja relay (proxy mode) → Dashboard viewer iframe. Camera on/off is sent separately via VDO.Ninja's HTTP relay API, independent of the video/telemetry paths.</p>
<hr>
<h2>Hardware</h2>

Component | Purpose
-- | --
Arduino Nano | Main microcontroller
DHT11 | Temperature & humidity
BMP180 | Barometric pressure (I2C)
Rain sensor | Analog precipitation detection
Soil moisture probe | Servo-deployed, attaches only while sampling
GPS module | Live position & route tracking
DS1302 RTC | Telemetry timestamps
PCF8574 I2C port expander | Drives right motor + headlight relay from 2 Arduino pins
2-channel relay module | Headlight (IN1) + cooling fan (IN2)
Android phone | Runs Termux bridge + VDO.Ninja camera app
Dual BMS (3A + 10A) | Isolated logic and motor power rails
TP5100 module | Solar-assisted charging


<hr>
<h2>Future Scope</h2>
<ul>
<li>Autonomous navigation via GPS waypoint following</li>
<li>Obstacle avoidance (ultrasonic or LiDAR)</li>
<li>Expanded sensor suite (air quality, UV index, soil nutrients)</li>
<li>Weatherproof sealed enclosure for long-term outdoor deployment</li>
</ul></body></html><!--EndFragment-->
</body>
</html># Pragun Smart Weather Rover 2026 — Wiki

An IoT-enabled, solar-assisted weather and surveillance rover built around an Arduino Nano, a Python/Termux base station, and a live web dashboard.

---

## Table of Contents
- [[Overview](https://claude.ai/chat/4e36844f-24a4-4dfb-8aa2-1f56adea0063#overview)](#overview)
- [[System Architecture](https://claude.ai/chat/4e36844f-24a4-4dfb-8aa2-1f56adea0063#system-architecture)](#system-architecture)
- [[Hardware](https://claude.ai/chat/4e36844f-24a4-4dfb-8aa2-1f56adea0063#hardware)](#hardware)
- [[Wiring Reference](https://claude.ai/chat/4e36844f-24a4-4dfb-8aa2-1f56adea0063#wiring-reference)](#wiring-reference)
- [[Software Stack](https://claude.ai/chat/4e36844f-24a4-4dfb-8aa2-1f56adea0063#software-stack)](#software-stack)
- [[Setup Guide](https://claude.ai/chat/4e36844f-24a4-4dfb-8aa2-1f56adea0063#setup-guide)](#setup-guide)
- [[ThingSpeak Field Mapping](https://claude.ai/chat/4e36844f-24a4-4dfb-8aa2-1f56adea0063#thingspeak-field-mapping)](#thingspeak-field-mapping)
- [[VDO.Ninja Live Video & Camera Control](https://claude.ai/chat/4e36844f-24a4-4dfb-8aa2-1f56adea0063#vdoninja-live-video--camera-control)](#vdoninja-live-video--camera-control)
- [[Known Issues & Fixes](https://claude.ai/chat/4e36844f-24a4-4dfb-8aa2-1f56adea0063#known-issues--fixes)](#known-issues--fixes)
- [[Future Scope](https://claude.ai/chat/4e36844f-24a4-4dfb-8aa2-1f56adea0063#future-scope)](#future-scope)

---

## Overview

The rover combines real-time teleoperation, environmental sensing, live video, and cloud data logging into a single solar-assisted platform. It's driven and monitored remotely through a web dashboard, with a phone mounted on the rover acting as the bridge between the Arduino and the internet.

**Core capabilities:**
- Real-time driving over MQTT (press-and-hold controls with auto-repeat)
- Live temperature, humidity, pressure, rain, and soil moisture sensing
- Live GPS position and route tracking on the dashboard map
- WebRTC video streaming with genuine remote camera on/off control
- Automatic cloud data logging to ThingSpeak
- Dual, electrically isolated power rails with solar-assisted charging
- Motor safety watchdog (auto-stops if commands stop arriving)

---

## System Architecture

```
[ Web Dashboard ] --(MQTT over WebSockets, wss:8084)--> [ Python Bridge on Phone (Termux) ] --(USB Serial)--> [ Arduino Nano ]
                                                                    |                                              |
                                                                    v                                              +--> PCF8574 --> Right Motor (Fwd/Rev)
                                                             ThingSpeak (~every 16s)                                +--> Direct Pins --> Left Motor (Fwd/Rev)
                                                                                                                     +--> PCF8574 --> Headlight Relay
                                                                                                                     +--> Direct Pin (D6) --> Cooling Fan Relay
                                                                                                                     +--> Sensors (DHT11, BMP180, GPS, Rain, Soil)

[ Web Dashboard ] --(WebRTC via VDO.Ninja, proxy mode)--> [ Phone Camera (VDO.Ninja App) ]
```

**Telemetry path:** Arduino → USB Serial → Python bridge (auto-detects CSV or JSON) → MQTT publish → Dashboard (charts, map, battery readouts) → periodic snapshot to ThingSpeak.

**Command path:** Dashboard button (press-and-hold) → MQTT publish (repeated every 300ms while held) → Python bridge → USB Serial → Arduino → motor/relay outputs.

**Video path:** Phone (VDO.Ninja app, room-based) → VDO.Ninja relay (proxy mode) → Dashboard viewer iframe. Camera on/off is sent separately via VDO.Ninja's HTTP relay API, independent of the video/telemetry paths.

---

## Hardware

| Component | Purpose |
|---|---|
| Arduino Nano | Main microcontroller |
| DHT11 | Temperature & humidity |
| BMP180 | Barometric pressure (I2C) |
| Rain sensor | Analog precipitation detection |
| Soil moisture probe | Servo-deployed, attaches only while sampling |
| GPS module | Live position & route tracking |
| DS1302 RTC | Telemetry timestamps |
| PCF8574 I2C port expander | Drives right motor + headlight relay from 2 Arduino pins |
| 2-channel relay module | Headlight (IN1) + cooling fan (IN2) |
| Android phone | Runs Termux bridge + VDO.Ninja camera app |
| Dual BMS (3A + 10A) | Isolated logic and motor power rails |
| TP5100 module | Solar-assisted charging |

---

## Wiring Reference

Confirmed by direct pin-by-pin testing on the physical build (not just the datasheet defaults) — see [[Known Issues & Fixes](https://claude.ai/chat/4e36844f-24a4-4dfb-8aa2-1f56adea0063#known-issues--fixes)](#known-issues--fixes) for how this was diagnosed.

| Pin | Function | Notes |
|---|---|---|
| PCF8574 P1 | Headlight relay (IN1) | **Active-LOW** — LOW = on, HIGH = off |
| PCF8574 P2 | Right Motor Forward | Active-HIGH |
| PCF8574 P4 | Right Motor Reverse | Active-HIGH |
| PCF8574 P5 | Left Motor Forward | Active-HIGH (direction not independently re-verified after last rewiring) |
| PCF8574 P6 | Left Motor Reverse | Active-HIGH (direction not independently re-verified after last rewiring) |
| PCF8574 P0, P3 | Unused / spare | — |
| Arduino D6 | Cooling fan relay (IN2) | Wired **directly** to the Arduino, not through the PCF8574. Assumed active-LOW (same relay board as the headlight channel) |
| PCF8574 I2C address | `0x27` | Confirmed via testing; this is the common default for these boards with A0/A1/A2 left open |
| Arduino A4 / A5 | I2C bus (SDA/SCL) | Shared between the PCF8574 and the BMP180 — needs pull-up resistors (4kΩ–4.7kΩ) if not already present on the board |

**PCF8574 I2C bus note:** this bus previously caused erratic behavior (motors running until physically jiggled) due to missing pull-up resistors combined with unchecked I2C write failures — see Known Issues below.

---

## Software Stack

| Layer | Technology | Role |
|---|---|---|
| Firmware | Arduino C++ | Sensor reading, PCF8574 control, servo, motor watchdog, serial telemetry |
| Bridge | Python (runs in Termux) | USB serial ↔ MQTT bridge, ThingSpeak uploads |
| Transport | MQTT over WebSockets | Real-time two-way command & telemetry channel |
| Dashboard | HTML/CSS/JavaScript | Live charts, GPS map, video embed, control UI |
| Video | VDO.Ninja (WebRTC) | Live camera streaming + remote camera control |
| Cloud logging | ThingSpeak | Long-term sensor data storage |

**MQTT broker:** `wss://broker.emqx.io:8084/mqtt` (port 8084 specifically — this is the TLS WebSocket port; port 8083 is the non-TLS port and will fail when paired with `wss://`).

**MQTT topics:**
- Commands: `pragun_rover_2026/cmd`
- Sensor telemetry: `pragun_rover_2026/sensors`

---

## Setup Guide

1. **Flash the Arduino** with the rover's `.ino` sketch.
2. **On the rover phone:**
   - Run a serial-server app (TCP bridge to the Arduino over USB OTG)
   - Separately, run the VDO.Ninja app and connect it to your room (see [[VDO.Ninja section](https://claude.ai/chat/4e36844f-24a4-4dfb-8aa2-1f56adea0063#vdoninja-live-video--camera-control)](#vdoninja-live-video--camera-control))
3. **Run the Python bridge script** in Termux on the same phone. It connects to the local serial server, publishes telemetry over MQTT, relays incoming commands back to the Arduino, and uploads periodic snapshots to ThingSpeak.
   - ⚠️ Make sure only **one** copy of this script is running at a time — a duplicate background instance will silently double up on ThingSpeak's rate limit.
4. **Open the dashboard** (locally or hosted via GitHub Pages) — it connects to the same MQTT broker and VDO.Ninja room.
5. **Set matching credentials in all 3 places** — MQTT topics, VDO.Ninja room/password/stream ID/API key — must be identical across the dashboard, the phone's VDO.Ninja session, and the Python bridge's config section.
   - Treat all of these as real credentials. Don't reuse guessable values, and don't commit real values to a public repo.
   - **Rotate your ThingSpeak Write API Key** if it's ever been shared or pasted anywhere public.

---

## ThingSpeak Field Mapping

| Field | Data |
|---|---|
| Field 1 | Temperature (°C) |
| Field 2 | Humidity (%) |
| Field 3 | Rain |
| Field 4 | Soil Moisture |
| Field 5 | Air Pressure (hPa) |
| Field 6 | Motor Battery (%) |
| Field 7 | Logic Battery (%) |

GPS latitude/longitude is **not** sent to ThingSpeak — it's shown live on the dashboard's own map instead, to keep the cloud log focused on environmental + power data.

**Upload interval:** ~16 seconds (1 second above ThingSpeak's hard 15-second minimum, as a safety margin against timing jitter).

---

## VDO.Ninja Live Video & Camera Control

The dashboard embeds two VDO.Ninja iframes:
1. A **visible viewer** iframe showing the clean live video feed
2. A **hidden director** iframe, used only to send the remote camera on/off command via VDO.Ninja's HTTP relay API

Both use `&proxy` mode, which routes the connection through Cloudflare instead of hitting VDO.Ninja's main signaling server directly — this avoids WebSocket connection failures on networks/ISPs that block the default signaling path.

**Setup requires 3 matching values across the phone app and the dashboard:**
- Room name
- Password
- Stream ID (on the phone) / API key (for camera control specifically)

The phone's VDO.Ninja app must stay open and in the foreground — backgrounding it can drop the stream.

---

## Known Issues & Fixes

A running log of real problems hit during development, for future reference.

| Issue | Root Cause | Fix |
|---|---|---|
| Dashboard stuck "Connecting..." | MQTT broker URL paired `wss://` (TLS) with the non-TLS port (8083) | Corrected to port 8084 |
| Telemetry showing all zeros | Python bridge only parsed CSV; Arduino (over USB to a laptop) sends JSON | Bridge now auto-detects and parses both formats |
| Motors ignored commands entirely | Arduino read serial one byte at a time; the trailing `\n` after every command was read as an implicit Stop | Filter out `\n`/`\r` before processing a command byte |
| Servo buzzing at idle | Servo held under constant PWM signal even at rest | Now attaches only while actively moving, detaches immediately after |
| Motors ran until physically jiggled | Missing I2C pull-up resistors + `Wire.endTransmission()`'s return value was never checked, so a failed "Stop" write went unnoticed | Added pull-up resistors; firmware now checks/retries I2C writes and includes an 800ms motor watchdog that force-stops if no fresh command arrives |
| Pressing headlight button moved a motor instead | Physical wiring didn't match the firmware's assumed PCF8574 pin layout | Diagnosed pin-by-pin with a temporary test sketch, then remapped firmware bit patterns to match real wiring |
| Forward command self-stopped after ~1 second while held | The 800ms motor watchdog (above) requires a **fresh** command periodically; the dashboard was only sending one command per button press | Directional buttons now use press-and-hold with auto-repeat (resends every 300ms while held) |
| ThingSpeak rate-limit errors | A failed/rejected upload never reset the internal retry timer, causing rapid re-attempts that kept re-triggering the rate limit | Timer now resets on every attempt, not just successful ones |

---

## Future Scope

- Autonomous navigation via GPS waypoint following
- Obstacle avoidance (ultrasonic or LiDAR)
- Expanded sensor suite (air quality, UV index, soil nutrients)
- Weatherproof sealed enclosure for long-term outdoor deployment
