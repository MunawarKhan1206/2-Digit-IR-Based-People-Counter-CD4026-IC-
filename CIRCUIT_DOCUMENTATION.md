# Circuit & Technical Documentation

This document describes the hardware architecture, pin configurations, signal flow, and schematic verification for the **2-Digit IR-Based People Counter (CD4026 IC)**.

---

## 1. System Block Diagram

```text
┌───────────────────┐     ┌────────────────────┐     ┌─────────────────────┐     ┌─────────────────────┐
│   IR Tx / Rx      │     │  Signal Shaper &   │     │   CD4026 IC 1       │     │   CD4026 IC 2       │
│  Entrance Sensor  │────▶│  Debounce Stage    │────▶│  (Units: 0–9)       │────▶│  (Tens: 0–9)        │
└───────────────────┘     └────────────────────┘     └──────────┬──────────┘     └──────────┬──────────┘
                                                                │ Pin 5 (CO)                │
                                                                └───────────────────────────┘
                                                                │ a–g                       │ a–g
                                                                ▼                           ▼
                                                     ┌─────────────────────┐     ┌─────────────────────┐
                                                     │  7-Segment Display  │     │  7-Segment Display  │
                                                     │    (Units Digit)    │     │    (Tens Digit)     │
                                                     └─────────────────────┘     └─────────────────────┘
```

---

## 2. CD4026BE Pin Configuration (16-Pin DIP)

Both `U1` (Units) and `U2` (Tens) use the **CD4026BE** CMOS Decade Counter/Divider with Decoded 7-Segment Display Outputs:

| Pin | Symbol | Function | Connection in This Circuit |
| :---: | :--- | :--- | :--- |
| **1** | `CLK` | Clock Input (positive-edge triggered) | `U1`: Conditioned IR sensor pulse<br>`U2`: `U1` Pin 5 (`CO`) |
| **2** | `CI` | Clock Inhibit (active HIGH) | Tied to `GND` (counting always enabled) |
| **3** | `DEI` | Display Enable In (active HIGH) | Tied to `+9V` / `VDD` (display always on) |
| **4** | `DEO` | Display Enable Out | Unconnected |
| **5** | `CO` | Carry Out (1 pulse per 10 clocks) | `U1`: Connected to `U2` Pin 1 (`CLK`)<br>`U2`: Unconnected |
| **6, 7, 9–13** | `f, g, d, a, e, c, b` | Decoded 7-Segment Outputs (active HIGH) | Connected via `330 Ω` resistors to common-cathode 7-segment displays |
| **8** | `VSS` | Ground | Connected to `GND` |
| **14** | `UCS` | Ungated C-Segment | Unconnected |
| **15** | `RST` | Master Reset (active HIGH, asynchronous) | Connected to Reset push-button (`+9V` when pressed) and `10 kΩ` pull-down to `GND` |
| **16** | `VDD` | Positive Supply (`3 V – 18 V`) | Connected to `+9V` DC |

---

## 3. Signal Flow & Logic Description

1. **Sensor & Pulse Conditioning:**
   - The IR sensor detects a beam interruption when a person passes.
   - An NPN transistor (`BC547` / `2N2222`) and RC network (`10 µF` capacitor, `1 kΩ` / `10 kΩ` resistors) square the transition and suppress contact/optical bounce, producing a clean rising-edge `CLK` pulse.
2. **Mod-100 Cascading:**
   - `U1` counts from `0` to `9` on each rising edge at Pin 1 (`CLK`).
   - On the 10th pulse (`9 → 0` transition), `U1` Pin 5 (`CO`) transitions `HIGH`, clocking `U2` Pin 1 (`CLK`) and incrementing the Tens digit by 1.
3. **Reset Logic:**
   - Pressing `S2` (Reset) pulls Pin 15 (`RST`) of both `U1` and `U2` to `VDD` (`HIGH`), asynchronously resetting all internal flip-flops to `00`. A `10 kΩ` pull-down resistor keeps `RST` at `GND` (`LOW`) during normal operation.

---

## 4. Multisim Schematic Verification Note

In [Multisim-Circuit-Diagram.webp](Multisim-Circuit-Diagram.webp):
- `S1` (`IR_SENSOR`) with a `10 kΩ` pull-down resistor (`R1`) is used to simulate the digital clock pulse into `U1` Pin 1 (`CLK`).
- **Observed Schematic Wiring Discrepancy:** In the Multisim screenshot, the segment outputs (`a–g`) of `U2` (the Tens IC) are wired to **both** `RN1` (`U3` Tens display) and `RN2` (`U4` Units display), while `U1`'s segment outputs are left unconnected. In the actual physical circuit (and for correct `00–99` operation), `U1`'s segment outputs (`a–g`) must drive the **Units** display (`U4`), and `U2`'s segment outputs (`a–g`) must drive the **Tens** display (`U3`).

---

## 5. Sensing & Functional Limitations

- **No Identification:** The IR beam only detects physical interruption; it cannot distinguish between students, teachers, or objects.
- **No Direction Sensing:** A single IR beam cannot determine whether a person is entering or exiting. The circuit only counts upward (`00 → 99`).
