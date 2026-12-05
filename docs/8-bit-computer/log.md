# Build Log

Chronological bench notes, sourcing hurdles, simulation bring-up, and debugging logs for the 74HC CMOS 8-bit breadboard computer.

| Module | Status | Latest Log |
| :--- | :--- | :--- |
| Clock Module | In Simulation | 2026-12-4 |
| Registers | Planned | — |
| ALU | Planned | — |
| RAM | Planned | — |
| Program Counter | Planned | — |
| Output Register | Planned | — |
| CPU Control Logic | Planned | — |

---

## 2026-12-4 — Clock Module: Astable and Monostable Simulation in LTspice

* **Goal:** Simulate and verify the astable (automatic pulse) and monostable (manual debounced step) circuits for the NE555 clock module before building them on a breadboard.
* **Result:** Built and tested both the astable and monostable configurations in LTspice. Verified clean output waveforms, proper timing behavior, and reliable single-pulse triggering.

---

## 2026-12-2 — Clock Module: Switching from KiCad and Logisim to LTspice

* **Goal:** Simulate the analog timing behavior of the 555 timer clock circuit before wiring physical hardware.
* **Symptom / Surprise:** Logisim only models idealized digital logic rather than analog RC charging curves, and running SPICE simulations directly in KiCad ran into model compatibility and convergence issues.
* **Fix:** Installed LTspice to handle analog IC and discrete RC circuit simulation properly, and learned its schematic capture and transient waveform probing workflow.

---

## 2026-11-25 — Clock Module: Datasheet First Approach to the 555 Timer

* **Goal:** Design the clock module from first principles without copying a step-by-step tutorial.
* **Symptom / Surprise:** Initially unsure how to structure the automatic, manual step, and halt clock modes from scratch.
* **Fix:** Turned directly to the NE555 timer datasheet, studied the standard astable and monostable application circuits and timing equations, and used them as the foundation for the clock design.

---

## 2026-11-12 — Sourcing: Local Component Recovery After Shipping Loss

* **Goal:** Acquire all required 74HC logic ICs, passive components, and breadboards to start the physical build.
* **Symptom / Surprise:** The test equipment and tools arrived safely, but the electronic components package was lost during shipping.
* **Fix:** Researched alternative local electronics suppliers in Egypt, located the missing ICs and passive components domestically, and placed a replacement order.

---

## 2026-08-05 — Sourcing: Initial BOM and International Tool Order

* **Goal:** Compile the complete Bill of Materials (BOM) and source the tools and components needed for the build.
* **Symptom / Surprise:** Many of the specific tools and discrete components required for the project were unavailable or difficult to source locally in Egypt.
* **Fix:** Reached out to a friend who could source items from China and arranged an international order for the required tools and parts.
