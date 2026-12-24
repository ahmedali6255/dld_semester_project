# 🔐 4-Bit Digital Password Lock System

![Logic](https://img.shields.io/badge/Logic-74LS%20TTL-blue)
![Supply](https://img.shields.io/badge/Supply-%2B5V%20DC-green)
![Type](https://img.shields.io/badge/Type-Hardware%20Only-orange)
![Course](https://img.shields.io/badge/Course-Digital%20Logic%20Design-purple)

A simple electronic password lock built with **74LS logic ICs**. No microcontroller and no programming needed.

---

## 📌 How It Works

1. Set the secret password on the `SW_PASS` switches (example: `1011`).
2. Enter your code on the `SW_USER` switches.
3. Press **ENTER** to check the code.
4. Press **RESET** to turn off both LEDs and try again.

| Result | LED |
| :--- | :--- |
| Correct code | 🟢 Green ON (Access Granted) |
| Wrong code | 🔴 Red ON (Access Denied) |

The result stays on even if you change the switches, until you press **ENTER** again or **RESET**.

---

## 🔄 Block Diagram

```text
SW_USER ─┐
         ├─► 74LS85 (compare) ─┬──────────────► 74LS74 (FF 1) ─► Green LED
SW_PASS ─┘                     └─► 74LS04 ────► 74LS74 (FF 2) ─► Red LED

ENTER ─► Clock of both flip-flops
RESET ─► 74LS04 ─► Clear of both flip-flops
```

---

## 🛠️ Components

| Component | Qty | Use |
| :--- | :---: | :--- |
| 74LS85 (4-bit comparator) | 1 | Compares the two codes |
| 74LS04 (hex inverter) | 1 | Inverts the match and reset signals |
| 74LS74 (dual D flip-flop) | 1 | Holds the result |
| 4-way DIP switch | 2 | User code and password |
| Push button | 2 | ENTER and RESET |
| 12 kΩ resistor | 10 | Pull-down for switches and buttons |
| 330 Ω resistor | 2 | LED current limiting |
| 0.1 µF capacitor | 3 | Noise filtering for each IC |
| LED (green, red) | 2 | Shows the result |
| +5V DC supply | 1 | Power |

---

## 🔌 Wiring

### Power

| IC | +5V | GND |
| :--- | :---: | :---: |
| 74LS85 | Pin 16 | Pin 8 |
| 74LS04 | Pin 14 | Pin 7 |
| 74LS74 | Pin 14 | Pin 7 |

### Signals

| IC | Pin(s) | Connect To |
| :--- | :--- | :--- |
| 74LS85 | 15, 13, 12, 10 | `SW_USER` 1–4 (A3–A0), each with 12 kΩ to GND |
| 74LS85 | 1, 14, 11, 9 | `SW_PASS` 1–4 (B3–B0), each with 12 kΩ to GND |
| 74LS85 | 3 | +5V |
| 74LS85 | 2, 4 | GND |
| 74LS85 | 6 | 74LS74 pin 2 and 74LS04 pin 1 |
| 74LS04 | 2 | 74LS74 pin 12 |
| 74LS04 | 3 | RESET button, with 12 kΩ to GND |
| 74LS04 | 4 | 74LS74 pins 1 and 13 |
| 74LS74 | 3, 11 | ENTER button, with 12 kΩ to GND |
| 74LS74 | 4, 10 | +5V |
| 74LS74 | 5 | 330 Ω → Green LED → GND |
| 74LS74 | 9 | 330 Ω → Red LED → GND |

The other side of each switch and button connects to +5V.

---

## 📊 Truth Table (Password = `1011`)

| Action | RESET | ENTER | SW_USER | Match | Green | Red |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| Reset | 1 | X | XXXX | X | OFF | OFF |
| Correct code | 0 | ↑ | 1011 | 1 | ON | OFF |
| Switches changed | 0 | 0 | 0000 | 0 | ON | OFF |
| Wrong code | 0 | ↑ | 0101 | 0 | OFF | ON |

---

## ⚠️ Important Notes

- Use **+5V only**. Do not connect a 9V battery directly.
- All grounds must be connected together.
- Check that breadboard power rails are not split in the middle.
- Place each 0.1 µF capacitor close to its IC.

---

## 📁 Repository Structure

```text
4-bit-digital-password-lock/
├── README.md
├── docs/
│   └── 4-Bit_Digital_Password_Lock_System_Final_Report.docx
└── images/
    └── circuit_pic.png
```

---

## 👥 Project Team

**Department of Electrical Engineering, Military College of Signals (MCS), NUST**

- **Instructor:** Dr Aamina Akbar
- **Lab Engineer:** Sir Suleiman
- **Group Members:** Ahmed Ali, Afaq Faheem, Malaika Nawaz

---

## ✍️ Author

**Ahmed Ali**
Electrical Engineering Student, NUST
