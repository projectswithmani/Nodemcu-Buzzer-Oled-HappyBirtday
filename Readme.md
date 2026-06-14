# 🎂 NodeMCU Birthday Countdown

A fun birthday surprise gadget using a NodeMCU (ESP8266), SSD1306 OLED display, and a passive buzzer.
Counts down from 10 with a ticking sound, then bursts into a Happy Birthday animation with the full melody!

---

## 📦 Hardware Required

| Component               | Quantity |
|-------------------------|----------|
| NodeMCU ESP8266 (V2/V3) | 1        |
| SSD1306 OLED 128x64 I2C | 1        |
| Passive Buzzer          | 1        |
| Jumper Wires            | ~6       |
| USB Cable + Power Bank  | 1        |

> ⚠️ **Use a PASSIVE buzzer** — not an active one.
> Active buzzers only make one fixed beep tone and cannot play melodies.
> Passive buzzers accept a frequency signal from `tone()` and play actual music.

---

## 🔌 Wiring Diagram

```
NodeMCU        OLED SSD1306 (I2C)
─────────      ──────────────────
3.3V     ───►  VCC
GND      ───►  GND
D1       ───►  SCL
D2       ───►  SDA

NodeMCU        Passive Buzzer
─────────      ──────────────
D3       ───►  + (signal pin)
GND      ───►  - (ground pin)
```

### NodeMCU Pinout Reference

```
                  ┌──────────────┐
             RST  │ □          □ │  TX
              A0  │ □          □ │  RX
              D0  │ □          □ │  D1  ◄── OLED SCL
              D5  │ □          □ │  D2  ◄── OLED SDA
              D6  │ □          □ │  D3  ◄── BUZZER +
              D7  │ □   [USB]  □ │  D4
              D8  │ □          □ │  GND ◄── OLED GND / BUZZER -
              3V3  │ □          □ │  5V
                  └──────────────┘
```

---

## 💻 Software Setup

### 1. Install Arduino IDE
Download from: https://www.arduino.cc/en/software

### 2. Add ESP8266 Board Support
- Open Arduino IDE → **File → Preferences**
- Add this URL to "Additional Boards Manager URLs":
```
http://arduino.esp8266.com/stable/package_esp8266com_index.json
```
- Go to **Tools → Board → Boards Manager**
- Search `esp8266` → Install **ESP8266 by ESP8266 Community**

### 3. Install Libraries
Go to **Sketch → Include Library → Manage Libraries** and install:

| Library Name         | Author    |
|----------------------|-----------|
| Adafruit SSD1306     | Adafruit  |
| Adafruit GFX Library | Adafruit  |

### 4. Select Board & Port
- **Tools → Board** → `NodeMCU 1.0 (ESP-12E Module)`
- **Tools → Port** → Select your COM port (e.g. COM3 on Windows, /dev/ttyUSB0 on Linux)

### 5. Upload
- Paste the code into a new sketch
- Click **Upload** (→ arrow button)
- Wait for "Done uploading"

---

## ▶️ How It Works

```
Power ON
   │
   ▼
┌─────────────────────────────────┐
│  COUNTDOWN PHASE                │
│  • OLED shows: GET READY...     │
│  • Big number counts 10 → 0     │
│  • Progress dots fill up        │
│  • Buzzer: tik tik tik (1800Hz) │
│    every second                 │
└────────────────┬────────────────┘
                 │ hits 0
                 ▼
┌─────────────────────────────────┐
│  BIRTHDAY PHASE (simultaneous)  │
│                                 │
│  OLED Animation:                │
│  • "HAPPY BIRTHDAY!" bouncing   │
│  • Birthday cake + candle flicker│
│  • Twinkling stars              │
│  • Blinking heart               │
│  • Confetti scrolling           │
│  • "Have a Great Day!" banner   │
│                                 │
│  Buzzer: Full Happy Birthday    │
│  melody playing in sync         │
│  (loops continuously)           │
└─────────────────────────────────┘
```

---

## ⚙️ Customization

### Change countdown duration
At the top of the code:
```cpp
#define COUNTDOWN_SECONDS 10   // change to any number
```

### Change animation speed
In `loop()`, find:
```cpp
if (now - animTimer >= 125)   // milliseconds per frame
```
Lower = faster animation, Higher = slower.

### Change candle flicker speed
```cpp
if (animFrame % 5 == 0) cakeCandle = !cakeCandle;  // every 5 frames
```

### Change heart blink speed
```cpp
if (animFrame % 7 == 0) showHeart = !showHeart;    // every 7 frames
```

### Change OLED I2C address
If your OLED doesn't show anything, try address `0x3D`:
```cpp
display.begin(SSD1306_SWITCHCAPVCC, 0x3D)
```

---

## 🔧 Troubleshooting

| Problem | Fix |
|---|---|
| OLED shows nothing | Check SDA→D2, SCL→D1. Try I2C address `0x3D` instead of `0x3C` |
| No sound from buzzer | Make sure it's a **passive** buzzer, not active. Check D3→+ and GND→- |
| Buzzer only beeps, no melody | You have an active buzzer — swap it for a passive one |
| Upload fails | Hold FLASH button on NodeMCU while clicking Upload, release after upload starts |
| Garbled OLED display | Check 3.3V power, not 5V — OLED is 3.3V only |
| Music too slow/fast | Change `hbDur[]` values — smaller = faster notes |

---

## 📁 File Structure

```
birthday-countdown/
│
├── birthday_countdown.ino    ← Main Arduino sketch
└── README.md                 ← This file
```

---

## 🛠️ Built With

- **Platform:** NodeMCU ESP8266
- **Display:** SSD1306 128x64 OLED via I2C
- **Audio:** Passive buzzer on D3
- **Framework:** Arduino (ESP8266 core)
- **Libraries:** Adafruit GFX + SSD1306

---

## 📜 License

Free to use and modify for personal projects. Have fun! 🎉
