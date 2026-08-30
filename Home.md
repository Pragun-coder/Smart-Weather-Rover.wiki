<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Pragun Smart Weather Rover 2026 — Wiki</h1>
<p>An IoT-enabled, solar-assisted weather and surveillance rover built around an Arduino Nano, a Python/Termux base station, and a live web dashboard.</p>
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
</html>