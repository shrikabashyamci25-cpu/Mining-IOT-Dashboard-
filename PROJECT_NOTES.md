# Smart Health Monitor – project notes

Context for continuing this project in another chat. Summary of a Claude Code session (Oct–Nov 2026).

## What the project is
A semester IoT project: a wearable for miners that reads vital signs and sends them to a web dashboard.
- **Board:** ESP32 DevKit 30-pin (ESP32-D0WD-V3, CP210x USB on COM7)
- **Sensors:** MAX30102 (heart rate + SpO2), MPU6050 (fall detection), DHT11 (temperature + humidity), Neo-6M GPS, SOS push button, buzzer, 0.96" I2C OLED
- **Cloud:** Blynk IoT, server `blr1.blynk.cloud`
- **Dashboard:** static web page (`index.html`, `app.js`, `style.css`, `config.js`) in the project folder. Run it with `python -m http.server 8000`, then open http://localhost:8000
- **Firmware:** `firmware/smart_health_monitor/smart_health_monitor.ino`
- **Wi-Fi name/password + Blynk token:** `firmware/smart_health_monitor/secrets.h` (git-ignored, not shared here)
- **Flashing:** Arduino IDE or `arduino-cli`, board "ESP32 Dev Module" (`esp32:esp32:esp32`), port COM7

## Wiring (ESP32)
| Part | Connections |
|---|---|
| MAX30102 | VIN→3V3, GND→GND, SDA→D21, SCL→D22 |
| OLED (0x3C) | VCC→3V3, GND→GND, SDA→D21, SCL→D22 (shares bus with MAX30102) |
| MPU6050 | VCC→VIN (5 V), GND→GND, SDA→D32, SCL→D33 (separate I2C bus) |
| DHT11 | VCC→3V3, GND→GND, DATA→D4 |
| Neo-6M GPS | VCC→VIN (5 V), GND→GND, TX→RX2 (GPIO16), RX→TX2 (GPIO17) |
| SOS button | one leg→D27, other leg→GND (use diagonal legs on a 4-leg button; internal pull-up, no resistor) |
| Buzzer | +→D25, −→GND |

Healthy serial monitor line (115200 baud) shows `sensors 1111`, `oled 1`, `Blynk OK`.
The four sensor bits are MAX30102, DHT11, MPU6050, GPS.

ESP8266 note: the firmware is ESP32-only (uses `Wire1`, `Serial2`). An ESP8266 would need a port:
one shared I2C bus, SoftwareSerial for GPS, different pins.

## Blynk virtual pins
V0 status, V1 heart rate, V2 SpO2, V3 temperature, V4 humidity, V5 fall, V6 SOS, V9 heartbeat counter,
V10 help dispatched (from dashboard), V11 latitude, V12 "lat,lng", V13 satellites, V14 connected sensors.

## How features behave
- **Fall detection:** free fall (< 0.4 g) followed within 0.8 s by an impact (> 2.5 g).
  Test by dropping the whole unit ~30–50 cm onto a bed/towel. Tilting or shaking does not trigger it.
  Constants `FREE_FALL_G`, `IMPACT_G`, `FALL_WINDOW_MS` at the top of the .ino.
- **SOS:** a short press when no alarm is active sends SOS. While an SOS/fall alarm is active, holding
  the button 3 s cancels it ("I'm OK"). Help can also be dispatched from the dashboard.
- **GPS:** needs open sky (outside / balcony, ceramic side up). Needs ≥ 4 satellites for a fix.
  First fix after power-on can take 2–10 min.

## Firmware changes made in this session (not yet committed)
1. **Wi-Fi reliability:** `WiFi.mode(WIFI_STA)`, `setAutoReconnect(true)`, prints
   `WiFi disconnected, reason N` on drops, and retries `WiFi.begin` every 15 s while offline
   (auto-reconnect could get stuck after the hotspot changed band).
2. **Heart rate / SpO2 smoothing:** the MAX30102 algorithm jumped from reading to reading. The shown value
   is now the median of the last 7 valid readings and moves by at most 1 per reading (~1 per second),
   and nothing is shown until 3 valid readings exist. Removing the finger resets it.
3. **Heart-rate upper limit (prototype setting):** `MAX_HR = 120`. Readings above 120 are ignored as noise.
   Set it back to 180 for real use.
4. Wi-Fi switched to a friend's hotspot (in `secrets.h`).

## Problems solved, and their causes
- **"Device offline" on dashboard:** board never joined Wi-Fi (first attempt to the hotspot failed and
  was never retried). Fixed with change 1.
- **Hotspot keeps going offline:** the ESP32 only supports **2.4 GHz**. The vivo phone hotspot kept switching
  to 5 GHz even when set to 2.4 GHz. Reason codes: `201` = network not found (usually 5 GHz),
  `202` = auth failed. Workaround: use a different hotspot locked to 2.4 GHz.
- **Heart rate reading high (100–110 at rest):** the MAX30102 reads high when the finger presses too hard,
  moves, or gets outside light. Rest the fingertip lightly, keep still, cover it, wait ~10 s.
  A better beat-detection algorithm and motion rejection were suggested but not implemented.

## Open problems (as of the end of the session)
- **SOS button not registering** (`btn up` always) **and MPU6050 "not found"** after the setup was moved.
  Most likely a loose shared GND wire/rail on the breadboard (full-size breadboards often have rails split
  in the middle), or loose MPU VCC/SDA/SCL wires. Test: touch a jumper from D27 to an ESP32 GND pin;
  if SOS triggers, the button/breadboard wiring is at fault.
- A false fall alarm happened while the MPU6050 was giving bad data (0.00 g / 8.00 g).

## Cardboard wearable design (no hardware changes, existing full-size breadboard)
Forearm-band case, OLED at the wrist like a watch face. Assumes 3 mm corrugated cardboard
and a 165 × 55 mm breadboard (for a half-size 83 × 55 mm board, subtract 82 mm from lengths marked ★).
Outer size 196 × 67 × 61 mm. All positions are measured from the elbow end.

| Piece | Size (mm) | Qty | Holes |
|---|---|---|---|
| Base | 196★ × 67 | 1 | MAX30102 window 14 × 14 at 176–190 along, 10–24 across (match your board size) |
| Lid | 196★ × 67 | 1 | OLED window 24 × 13 at 160–184 along, 27–40 across; 3 buzzer sound holes Ø4 on the centre line (33 mm in) at 72, 76, 80 mm |
| Side wall C1 | 196★ × 55 | 1 | DHT11 vent: 5 slots 3 × 15, starting at 120 mm, every 6 mm, 6–21 mm down from the top |
| Side wall C2 | 196★ × 55 | 1 | SOS button hole Ø8 at 175 mm along, 15 mm down from the top |
| End wall D1 (elbow) | 61 × 55 | 1 | USB slot 16 wide × 12 tall, 22.5–38.5 across, 12–24 mm down from the top |
| End wall D2 (wrist) | 61 × 55 | 1 | none |
| Shelf | 150★ × 60 | 1 | wire slot 45 × 12 at 60–105 along, 24–36 across |
| Side ledges | 150★ × 10 | 2 | none – glued with top edge 28 mm above the base |
| End ledge | 55 × 10 | 1 | none – on D1 at the same height |
| Lid tab | 30 × 20 | 1 | velcro closure on the C2 side |

Layout: breadboard stuck on the base against the elbow end; MPU6050 hot-glued flat at the wrist end beside
the MAX30102 (sensor facing the skin through the base window); shelf rests on ledges (not glued) with the
ESP32 (USB to D1 slot); OLED, buzzer and GPS module + antenna (ceramic up, between 100–140 mm) glued under the lid;
DHT11 behind the C1 vents; button through C2. Lid hinged with packing tape along C1.
Two 40 mm velcro straps glued under the base at 25–65 mm and 125–165 mm (keep the MAX window clear).
Cutting: steel ruler on the piece side, 3–4 light passes, pierce window corners first.
