# 2-Digit IR-Based People Counter System Using CD4026 IC

**Ziauddin University**  
*Faculty of Engineering, Science, Technology and Management*  
**Course:** EE-202 — Digital Logic Design (LAB 15: Open-Ended Lab)  
**Project Instructor:** Engr. Maryam Tariq  
**Submission Date:** 24-NOV-2026  

**Group Members:**
- Shahzaib — `4-38/2025/080`
- Munawar — `4-38/2025/083`
- Asjad — `4-38/2025/079`
- Saad — `4-38/2025/067`
- Tayab — `4-38/2025/107`

---

## 1. Abstract

This report presents the design, construction, and testing of a **2-Digit IR-Based People Counter System** built entirely with discrete Digital Logic Design (DLD) hardware. The system counts detected individuals passing an infrared (IR) sensor and displays the live count from `00` to `99` on two 7-segment LED displays without using any microcontroller or software code.

The core circuit uses two cascaded 16-pin **CD4026BE** CMOS integrated circuits, each combining a 5-stage Johnson decade counter (Mod-10) with an internal 7-segment display decoder. Connecting the Carry-Out (`CO`) pin of the Units IC to the Clock (`CLK`) input of the Tens IC forms a Mod-100 up-counter. An IR sensor module detects beam interruptions, and a transistor-capacitor stage conditions the signal into a clean rising-edge clock pulse. Powered by a `9 V` DC battery, the circuit includes a master reset push-button to clear the count to `00`.

*Scope Note:* This is a sensor-based people counting system. It does not distinguish between students and teachers, nor does it detect direction of movement (entry vs. exit); therefore, it provides a general people count rather than a verified attendance record.

---

## 2. Introduction

Counting people entering or passing through a doorway is a common requirement in classrooms, laboratories, and event halls. While many modern systems use microcontrollers, RFID cards, or biometric scanners, this project demonstrates how fundamental **combinational and sequential digital logic** can solve a practical counting problem using pure hardware.

By combining an infrared optical sensor with two **CD4026BE** CMOS decade counter/decoder ICs and two common-cathode 7-segment displays, the circuit performs sensing, pulse conditioning, counting, cascading, and display decoding directly in hardware.

---

## 3. Problem Statement

Manual headcounts in classrooms and laboratories take time and are prone to human error. On the other hand, microcontroller-based or biometric systems add programming overhead, higher cost, and maintenance complexity when only a basic headcount is needed. There is a need for a simple, low-cost, standalone hardware counter that tallies detected individuals on a clear 2-digit display and resets easily between sessions.

---

## 4. Objectives

1. **Automated People Counting:** Detect individuals passing an IR sensor and increment a 2-digit display (`00–99`).
2. **Pure Digital Logic Implementation:** Implement counting, cascading, and 7-segment decoding using **CD4026BE** CMOS ICs without microcontrollers.
3. **Clean Clock Generation:** Condition the IR sensor output using a transistor and RC filter to reduce false triggers.
4. **Manual Reset:** Provide a push-button reset (`RST`) to clear the count back to `00`.

---

## 5. Project Scope

This project is a **sensor-based people counting system** designed to count detected individuals. The current implementation does not distinguish between students and teachers or determine the direction of movement. Consequently, it provides a general people count rather than a verified attendance record.

---

## 6. Required Components

| Component | Specification / Value | Quantity | Role in Circuit |
| :--- | :--- | :---: | :--- |
| **Decade Counter / Decoder IC** | CD4026BE (16-Pin DIP CMOS) | 2 | Counts clock pulses (`0–9`) and decodes states to 7-segment outputs (`a–g`). |
| **7-Segment LED Display** | Common-Cathode 7-Segment Display | 2 | Displays the live count (`00–99`). |
| **IR Sensor Module** | Reflective IR Tx/Rx (with `10 kΩ` trimpot) | 1 | Detects a person interrupting the IR beam. |
| **NPN Transistor** | BC547 / 2N2222 (TO-92) | 1 | Buffers and squares the sensor output into a clean `CLK` pulse. |
| **Current-Limiting Resistors** | `330 Ω` (or `220 Ω`), `1/4 W` | 14 (7 per digit) | Protects 7-segment LEDs from overcurrent. |
| **Signal Resistors** | `1 kΩ` & `10 kΩ`, `1/4 W` | 2 | Transistor base current limiting and `CLK`/`RST` pull-down stabilization. |
| **Electrolytic Capacitor** | `10 µF` (`16 V` / `25 V`) | 1 | Power-supply decoupling and pulse debouncing. |
| **Power Supply** | `9 V` DC Battery + Snap Clip | 1 | Powers the CMOS ICs (`3 V–18 V` rated) and LED displays. |
| **Prototyping Board** | Veroboard / Perfboard | 1 | Holds soldered components and interconnections. |

---

## 7. Circuit Design and Working Principle

### 7.1 Block Diagram

```text
[IR Tx/Rx Sensor] ──▶ [Transistor & RC Shaper] ──▶ [CD4026 U1 (Units)] ──(Pin 5 CO)──▶ [CD4026 U2 (Tens)]
                                                          │ (a–g)                            │ (a–g)
                                                          ▼                                  ▼
                                                  [Units 7-Segment]                  [Tens 7-Segment]
```

### 7.2 Working Principle

1. **Detection & Pulse Conditioning:** When a person interrupts the IR beam, the sensor output changes state. The NPN transistor (`BC547`/`2N2222`) and RC network (`10 µF` capacitor, `1 kΩ`/`10 kΩ` resistors) convert this transition into a clean rising-edge `CLK` pulse.
2. **Units Counting (`U1`):** The `CLK` pulse enters **Pin 1 (`CLK`)** of `U1` (CD4026BE). With **Display Enable In (`Pin 3`)** tied `HIGH` (`VDD`) and **Clock Inhibit (`Pin 2`)** tied `LOW` (`GND`), `U1` increments from `0` to `9` on each rising edge and drives the Units 7-segment display.
3. **Cascading (`U2`):** On every 10th pulse (`9 → 0` rollover), `U1` outputs a carry pulse on **Pin 5 (`CO`)**, which clocks **Pin 1 (`CLK`)** of `U2`, incrementing the Tens digit.
4. **Master Reset:** Pressing the reset button pulls **Pin 15 (`RST`)** `HIGH` on both ICs, asynchronously clearing the display to `00`.

### 7.3 Multisim Schematic Note

In `Multisim-Circuit-Diagram.webp`, `S1` represents the IR sensor pulse input. Note that in the Multisim screenshot, both `RN1` (Tens) and `RN2` (Units) are shown connected to `U2`'s segment outputs; in the actual hardware circuit, `U1` drives the Units display and `U2` drives the Tens display.

---

## 8. Logic Explanation & Truth Table

Each **CD4026BE** contains a 5-stage Johnson decade counter (`10` valid states: `0–9`) and an internal combinational decoder that converts each state into active-`HIGH` 7-segment outputs (`a–g`):

| Count | `a` | `b` | `c` | `d` | `e` | `f` | `g` | Carry Out (`CO`) |
| :---: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :---: |
| **0** | 1 | 1 | 1 | 1 | 1 | 1 | 0 | `HIGH` (0–4) |
| **1** | 0 | 1 | 1 | 0 | 0 | 0 | 0 | `HIGH` |
| **2** | 1 | 1 | 0 | 1 | 1 | 0 | 1 | `HIGH` |
| **3** | 1 | 1 | 1 | 1 | 0 | 0 | 1 | `HIGH` |
| **4** | 0 | 1 | 1 | 0 | 0 | 1 | 1 | `HIGH` |
| **5** | 1 | 0 | 1 | 1 | 0 | 1 | 1 | `LOW` (5–9) |
| **6** | 1 | 0 | 1 | 1 | 1 | 1 | 1 | `LOW` |
| **7** | 1 | 1 | 1 | 0 | 0 | 0 | 0 | `LOW` |
| **8** | 1 | 1 | 1 | 1 | 1 | 1 | 1 | `LOW` |
| **9** | 1 | 1 | 1 | 1 | 0 | 1 | 1 | `LOW` (`→ HIGH` on `9→0`) |

---

## 9. Implementation, Testing, and Results

The circuit was assembled on veroboard and tested against five functional checks:
1. **Power-On & Reset:** Pressing Reset (`S2`) reliably cleared the display to `00`.
2. **Single-Pulse Counting:** Each IR beam interruption incremented the Units digit by `1`.
3. **Carry-Out Cascading (`09 → 10`):** On the 10th pulse, `U1` rolled over to `0` and `U2` incremented to `1`.
4. **Rollover (`99 → 00`):** After `99`, the next pulse rolled both digits back to `00`.
5. **Noise Immunity:** The RC filter and transistor stage prevented double-counting during normal single-person passage.

---

## 10. Limitations

- **No Student/Teacher Distinction:** The IR sensor detects any person or object breaking the beam.
- **No Directional Detection:** The circuit is a unidirectional up-counter; it cannot detect whether a person is entering or exiting.
- **Simultaneous Passages:** Two people walking side-by-side may be counted as a single event.
- **Ambient Light Sensitivity:** Direct sunlight or strong halogen light can interfere with the IR photodiode.
- **Two-Digit Capacity:** Maximum count is `99` before rolling over to `00`.

---

## 11. Proposed Future Improvements

*(Not currently implemented)*

- **Bidirectional Entry/Exit Counting:** Use two sequential IR sensors with direction-detection logic and up/down counters (`CD4029` or `74LS192`).
- **Three-Digit Expansion (`000–999`):** Cascade a third `CD4026BE` IC from `U2`'s `CO` pin.
- **Capacity Alert:** Add combinational logic gates to trigger a buzzer at a preset count.
- **Optical Shielding:** Enclose the IR receiver in a matte-black hood to block stray ambient light.

---

## 12. Conclusion

The 2-Digit IR-Based People Counter System was successfully designed, built on veroboard, and verified as a microcontroller-free Digital Logic Design project. Using two cascaded `CD4026BE` ICs, an IR sensor, and a transistor-capacitor conditioning stage, the circuit reliably counts detected individuals from `00` to `99` and resets to `00` on demand. While it does not distinguish between students and teachers or detect movement direction, it provides a clear, practical demonstration of sequential counting, cascading, and 7-segment decoding.

---

## 13. References

1. M. Morris Mano and M. D. Ciletti, *Digital Design*, 6th ed., Pearson Education, 2018.
2. Texas Instruments, *CD4026B, CD4033B CMOS Decade Counters/Dividers with Decoded 7-Segment Display Outputs* (Datasheet SCHS031B).
3. Electronics-Tutorials, *7-Segment Display Counter and Cascading Decade Counters*.
