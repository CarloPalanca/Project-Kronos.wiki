---

# ⚡ **Hardware Architecture**
This section details the physical and electronic design of the Smart Sumo Robot.

---

## 🧱 Components
* Arduino IDE
* Arduino Uno Microcontroller
* 2 BTS7960 Motor Driver
* 2 Mini-Breadboards
* 2 TCRT5000 1-Channel Line Sensors
* 4 Ultrasonic Distance Sensors
* 4 Ultrasonic Distance Sensor Bracket
* 8 3.7V 18650 Li-ion Batteries
* 1 2-Cell Battery Holder
* 2 3-Cell Battery Holder
* 2 300RPM Worm-Geared DC Motor with Wheels
* 2 Worm-Geared Motor Bracket
* Laser Cut Acrylic / Metal Sheet
* 3M Nuts, Bolts, Spacers


---

## 🔋 System Diagram
```
BAT motor pack (11.1V) ── Switch ── Fuse ──+─────────> BTS7960 #1 (motor supply) ──> Worm motor A
                                           |
                                           +─────────> BTS7960 #2 (motor supply) ──> Worm motor B
                                           |
                                          GND (common)

BAT logic pack (7.4V) ── Switch ── Fuse ──> 5V Buck ──> Arduino UNO (5V)
                                            └─> 3.3V Reg (if needed)
Arduino UNO (PWM & control pins) ──> BTS7960 control inputs (PWM / DIR)
Sensors (ultrasonics, TCRT) → Arduino (Vcc = 5V)
```

---

## ⚙️ Power Flow
* ~6–12V. Confirm motor nominal voltage. If motors are 12V-rated, use 3S or buck/boost as required.
* Electronics supply: Use a separate 5V buck (≥2–3 A) from the battery pack to feed Arduino and sensors. It’s safer to isolate motor and logic supplies with common ground but separate fuses to reduce noise transfer.
* BTS7960 wiring: Each motor driver should have large gauge wires, proper heat sinking, and a large bulk capacitor at VIN (2200 µF recommended). Put an NTC inrush limiter or precharge resistor if packs are large.
* Multiple holders caution: Do not parallel different-capacity or different-state holders without proper protection/balancing. If you must, add a balancing/PCM board.
* Safety: Motor drivers and worm motors may draw high stall currents; size fuses and wiring accordingly (e.g., 10–30 A depending on motors). Use motor driver enable/disable safety lines.

---

## ⚠️ Notes
- Always power off the robot before rewiring.  
- Use a dedicated switch for safe operation.  
- Keep sensor cables short to reduce noise interference.