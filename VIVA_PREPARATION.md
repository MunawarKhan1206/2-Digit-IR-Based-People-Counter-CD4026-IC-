# Viva & Project Exhibition Preparation Guide

This guide prepares you for instructor evaluation and technical viva questions based on the **actual implemented circuit** of the **2-Digit IR-Based People Counter (CD4026 IC)**.

---

## 1. Core Project Questions

**Q1: What problem does your project solve?**  
**A:** It provides a low-cost, microcontroller-free hardware counter that tallies detected individuals passing an IR sensor and displays the count (`00–99`) on 7-segment displays, avoiding manual counting errors and software complexity.

**Q2: Why did you use the CD4026BE IC instead of a 74LS90 + 74LS47?**  
**A:** The `CD4026BE` integrates both a 5-stage Johnson decade counter and a 7-segment decoder in a single 16-pin IC. This reduces chip count, wiring complexity, and board space, and operates directly on a `9 V` battery (`3 V–18 V` CMOS range) without needing a `5 V` regulator.

**Q3: What are the inputs and outputs of the system?**  
**A:**  
- **Inputs:** IR beam interruption (from the IR Tx/Rx sensor) and the manual Reset push-button (`RST`).  
- **Outputs:** Two 7-segment LED displays showing the count from `00` to `99`.

---

## 2. Circuit & Logic Questions

**Q4: How does the circuit count from `00` to `99`?**  
**A:** Two `CD4026BE` ICs are cascaded. `U1` (Units) receives the conditioned `CLK` pulse on Pin 1 and counts `0–9`. On the `9 → 0` transition, `U1` Pin 5 (`Carry Out / CO`) sends a rising-edge pulse to `U2` (Tens) Pin 1 (`CLK`), incrementing the Tens digit.

**Q5: What is the role of Pin 2 (`CI`), Pin 3 (`DEI`), and Pin 15 (`RST`)?**  
**A:**  
- **Pin 2 (`CI` — Clock Inhibit):** Tied to `GND` (`LOW`) so the counter is always enabled to count clock pulses.  
- **Pin 3 (`DEI` — Display Enable In):** Tied to `+9 V` (`HIGH`) so the 7-segment outputs remain active.  
- **Pin 15 (`RST` — Master Reset):** Normally held `LOW` by a `10 kΩ` pull-down resistor; pressing the reset button pulls it `HIGH`, asynchronously resetting the count to `00`.

**Q6: Why is a transistor and capacitor used between the IR sensor and Pin 1 (`CLK`)?**  
**A:** The IR sensor output can have slow transitions or noise/bounce. The NPN transistor (`BC547`/`2N2222`) and RC network (`10 µF` capacitor, `1 kΩ`/`10 kΩ` resistors) square the signal and filter out glitches so `U1` receives a clean rising-edge clock pulse.

**Q7: Why are `330 Ω` resistors placed on the 7-segment display lines?**  
**A:** They limit current through each LED segment on a `9 V` supply, protecting both the LEDs and the `CD4026BE` output pins from overcurrent.

---

## 3. Honest Limitations (Important for Viva!)

**Q8: Can your system tell the difference between a student and a teacher?**  
**A:** No. The IR sensor only detects physical interruption of the infrared beam; it cannot identify who is passing.

**Q9: Can it detect whether a person is entering or exiting?**  
**A:** No. A single IR sensor cannot determine direction, and the `CD4026BE` is strictly an up-counter (`00 → 99`). It cannot decrement when someone leaves.

**Q10: How could you add entry/exit counting in a future version?**  
**A:** By using two sequential IR sensors to detect direction of movement, combined with synchronous up/down counter ICs such as `CD4029` or `74LS192`.
