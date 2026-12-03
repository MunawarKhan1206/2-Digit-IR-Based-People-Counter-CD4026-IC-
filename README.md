# 2-Digit IR-Based People Counter (CD4026 IC)

A **microcontroller-free, pure Digital Logic Design (DLD)** hardware project that counts detected individuals passing an infrared (IR) sensor and displays the live count (`00–99`) on a 2-digit 7-segment LED display.

> **Academic Context:** EE-202 Digital Logic Design — Lab 15 (Open-Ended Lab), Ziauddin University (Faculty of Engineering, Science, Technology and Management).

---

## Project Overview

Manual headcounts in classrooms, laboratories, and small venues take time and are prone to human error. Instead of using a microcontroller (such as an Arduino) or software code, this project demonstrates how **combinational and sequential digital logic circuits** can implement a standalone hardware counter.

When a person interrupts the **Infrared (IR) transmitter-receiver** beam, the signal-conditioning stage generates a clean rising-edge clock pulse (`CLK`). This pulse increments two cascaded **CD4026BE** decade counter/decoder ICs, which directly drive two common-cathode 7-segment displays from `00` to `99`.

> **Important Scope Note:** This system is a **sensor-based people counter** designed to count detected individuals. The current implementation **does not distinguish between students and teachers**, and **does not determine the direction of movement** (entry vs. exit). Consequently, it provides a general people count rather than a verified attendance record.

---

## Objectives

- **Automated People Counting:** Count detected individuals passing the IR sensor up to `99` (`00–99`).
- **Pure Digital Logic Implementation:** Build the counting, cascading, and 7-segment decoding stages using **CMOS CD4026BE ICs** without any microcontroller or firmware.
- **Reliable Pulse Conditioning:** Convert the IR sensor transition into a clean rising-edge clock pulse to reduce false triggers.
- **Manual Session Reset:** Provide a push-button reset (`RST`) to clear the displayed count back to `00` between sessions.

---

## Implemented Features

- **00–99 Counting Range:** Two cascaded Mod-10 decade counters form a Mod-100 up-counter.
- **Direct 7-Segment Driving:** Each CD4026BE integrates a 5-stage Johnson counter and a 7-segment decoder, eliminating external BCD-to-7-segment decoder ICs.
- **Carry-Out Cascading:** Pin 5 (`CO`) of the Units IC clocks Pin 1 (`CLK`) of the Tens IC on every `9 → 0` rollover.
- **Asynchronous Master Reset:** Pressing the reset button pulls Pin 15 (`RST`) `HIGH` on both ICs, immediately resetting the display to `00`.

---

## Circuit Diagram

![Multisim Circuit Diagram](Multisim-Circuit-Diagram.webp)

> **Schematic Note:** In the Multisim simulation screenshot above, `S1` represents the IR sensor pulse input. Please see [CIRCUIT_DOCUMENTATION.md](CIRCUIT_DOCUMENTATION.md) for a detailed pin-by-pin breakdown and a note on a display-wiring discrepancy visible in the Multisim screenshot.

---

## Components Used

| Component | Specification / Value | Quantity | Role in Circuit |
| :--- | :--- | :---: | :--- |
| **Decade Counter / Decoder IC** | CD4026BE (16-Pin DIP CMOS) | 2 | Counts clock pulses (`0–9`) and decodes states to 7-segment outputs (`a–g`). |
| **7-Segment LED Display** | Common-Cathode 7-Segment Display | 2 (or 1 dual-digit) | Displays the live count (`00–99`). |
| **IR Sensor Module** | Reflective IR Tx/Rx (with 10 kΩ trimpot) | 1 | Detects a person interrupting the IR beam. |
| **NPN Transistor** | BC547 / 2N2222 (TO-92) | 1 | Buffers and squares the sensor output into a clean `CLK` pulse. |
| **Current-Limiting Resistors** | 330 Ω (or 220 Ω), 1/4 W | 14 (7 per digit) | Protects 7-segment LED segments from overcurrent. |
| **Pull-Down / Base Resistors** | 1 kΩ & 10 kΩ, 1/4 W | 2 | Base current limiting and `CLK`/`RST` pull-down stabilization. |
| **Electrolytic Capacitor** | 10 µF (16 V / 25 V) | 1 | Power-supply decoupling and pulse debouncing. |
| **Power Supply** | 9 V DC Battery + Snap Clip | 1 | Powers the CMOS ICs (`3 V–18 V` rated) and LED displays. |
| **Prototyping Board** | Veroboard / Perfboard | 1 | Holds soldered components and interconnections. |

---

## Working Principle

1. **Detection & Pulse Conditioning:** When a person passes the IR sensor, the beam interruption triggers the sensor output. The transistor and RC network shape this transition into a clean rising-edge `CLK` pulse.
2. **Units Stage (`CD4026 IC 1`):** The `CLK` pulse enters **Pin 1 (`CLK`)** of IC 1. With **Display Enable In (`Pin 3`)** tied `HIGH` (`VDD`) and **Clock Inhibit (`Pin 2`)** tied `LOW` (`GND`), IC 1 increments from `0` to `9` and drives the Units 7-segment display.
3. **Tens Stage (`CD4026 IC 2`):** When IC 1 rolls over from `9` to `0`, **Pin 5 (`CO`)** outputs a carry pulse to **Pin 1 (`CLK`)** of IC 2, incrementing the Tens digit.
4. **Master Reset:** Pressing the reset button pulls **Pin 15 (`RST`)** `HIGH` on both ICs, asynchronously clearing the count to `00`.

---

## Limitations

- **No Student/Teacher Distinction:** The IR sensor detects any person or object breaking the beam; it cannot identify who is passing.
- **No Directional Detection:** The circuit is a unidirectional up-counter; it cannot tell whether a person is entering or exiting, nor can it decrement the count.
- **Simultaneous Passages:** Two people walking side-by-side may interrupt the beam once and be counted as a single event.
- **Ambient Light Sensitivity:** Strong direct sunlight or intense halogen light can interfere with the IR photodiode.
- **Two-Digit Ceiling:** Maximum count is `99`; the 100th pulse rolls the display over to `00`.

---

## Proposed Future Improvements

*(Not currently implemented)*

- **Bidirectional Entry/Exit Counting:** Use two sequential IR sensors with direction-detection logic and synchronous up/down counters (e.g., `CD4029` or `74LS192`) to increment on entry and decrement on exit.
- **3-Digit Expansion (`000–999`):** Cascade a third `CD4026BE` IC from the Tens stage's `CO` pin.
- **Capacity Alert:** Add combinational logic gates to trigger a buzzer when a preset count is reached.
- **Optical Shielding:** Add a matte-black hood around the IR receiver to reduce ambient light interference.

---

## Repository Structure & Documentation Guide

Each documentation file in this repository serves a specific purpose for academic submission, hardware review, and evaluation:

| File | Purpose |
| :--- | :--- |
| [README.md](README.md) | Quick project overview, implemented features, components, and limitations for GitHub visitors. |
| [CIRCUIT_DOCUMENTATION.md](CIRCUIT_DOCUMENTATION.md) | Technical reference with `CD4026BE` pinout, signal flow, and notes on the Multisim schematic—useful for reproducing or troubleshooting the hardware. |
| [VIVA_PREPARATION.md](VIVA_PREPARATION.md) | Common instructor evaluation and viva questions with technically accurate answers based on the actual circuit. |
| [Project-Report-Improved.md](Project-Report-Improved.md) | Clean, print-ready Markdown version of the full university lab report. |
| [Project-Report-Docx.docx](Project-Report-Docx.docx) | Editable Microsoft Word lab report for university submission. |
| [project-intro.md](project-intro.md) | Original project introduction notes kept for reference. |
| [Multisim-Circuit-Diagram.webp](Multisim-Circuit-Diagram.webp) | NI Multisim simulation schematic screenshot. |

---

## How to View

- **Documentation:** Read [CIRCUIT_DOCUMENTATION.md](CIRCUIT_DOCUMENTATION.md) for hardware details and [VIVA_PREPARATION.md](VIVA_PREPARATION.md) for evaluation Q&A.
- **Full Report:** Open [Project-Report-Improved.md](Project-Report-Improved.md) for the revised, print-ready report, or [Project-Report-Docx.docx](Project-Report-Docx.docx) for the original Word document.
