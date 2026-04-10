# Quiz — UPF and Verification

**Subject:** Low Power Design
**Topics covered:** UPF specification, power-aware simulation, signoff
**Format:** Multiple-choice and short-answer questions. Answers at the end.

---

### Q1. UPF stands for what, and what IEEE standard defines it?

---

### Q2. A power domain in UPF is:

a) A physical region of the layout.
b) A group of cells sharing a single power supply.
c) An RTL hierarchy.
d) A timing constraint.

---

### Q3. What is the purpose of a Power State Table (PST)?

---

### Q4. An isolation cell at a power domain boundary is needed because:

---

### Q5. In UPF, the `clamp_value` for an isolation strategy can typically be:

a) 0
b) 1
c) latch (hold the last value)
d) All of the above

---

### Q6. Why is the isolation cell connected to the always-on supply, not the gated supply?

---

### Q7. Retention flops have two storage elements. What are they, and what powers each?

---

### Q8. In power-aware simulation, what does "X corruption" mean and why is it useful?

---

### Q9. A signal in a power-gated domain becomes X when the domain is gated off. The X propagates to the always-on domain. The most likely cause is:

a) Wrong clock gating.
b) Missing isolation strategy at the boundary.
c) Incorrect voltage.
d) Timing violation.

---

### Q10. Static UPF checks (e.g., VC LP, Conformal LP) verify what kinds of issues?

---

### Q11. Why must the save signal for retention be asserted before the clock is disabled?

---

### Q12. The "FF_hot" corner is the worst case for what kind of analysis?

---

### Q13. A multi-voltage chip has voltage domains at 0.7 V, 0.85 V, and 1.0 V. Signals between which pair(s) of these domains require level shifters?

---

### Q14. What is "always-on" in the context of a power-gated design?

---

### Q15. Briefly explain the difference between low-power simulation and low-power static checks, and why both are needed.

---

## Answers

**A1.** UPF = Unified Power Format. Defined by IEEE 1801. Original 2009; revisions 2013, 2015, 2018.

**A2.** (b). A power domain is a logical group of cells that share a single power supply. They can be powered on/off together and run at the same voltage. Defined in UPF and implemented physically in the layout (which has a corresponding region).

**A3.** The PST enumerates all valid combinations of supply states across multiple power domains. It defines which combinations of (domain on/off, voltage levels) are legal. Tools use it to verify that all transitions and analyses are over valid states only.

**A4.** When the source power domain is powered off, its signals become floating (in real silicon) or X (in simulation). Without isolation, these undefined signals propagate to receivers in always-on domains, causing data corruption or excess current draw. Isolation cells clamp the boundary signals to a defined value, stopping the propagation.

**A5.** (d) All of the above. Different signals need different clamp behaviors: 0 for active-high signals (like valid/ready) where 0 means "no event", 1 for active-low, latch (hold) for handshake protocols where the last value should be preserved.

**A6.** Because the isolation cell must continue functioning when the gated domain is powered off. If the isolation cell's supply was gated, the cell would lose power and stop clamping, defeating its purpose. Connecting to the always-on supply ensures the cell can clamp regardless of the gated domain's state.

**A7.** Main storage: a normal D flip-flop powered by the gated supply (used during normal operation). Shadow latch (or "balloon" latch): a small latch powered by the always-on supply (holds the saved value while the main flop is unpowered). The save signal triggers a transfer from main to shadow before sleep; restore triggers shadow to main on wake-up.

**A8.** X corruption is the simulator forcing all signals in a power-gated domain to X (unknown) when the domain transitions to OFF. The X represents "we don't know this value because the source is unpowered." Useful because: (1) it accurately models reality (unpowered cells have undefined outputs), and (2) it makes power bugs *visible* — X propagation is loud and obvious in waveforms, exposing missing isolation, missing retention, and incorrect supply assignments.

**A9.** (b). Missing isolation. The X propagation across a power domain boundary into the always-on domain is the classic symptom of missing isolation. The isolation cell would clamp the signal to a known value, stopping the X.

**A10.** Structural completeness checks: every signal crossing a power boundary has isolation; every retention flop has correct save/restore wiring; every always-on cell is on the AON supply; level shifters exist where needed; the power state table is consistent; supply network reaches every cell. Catches structural bugs that don't depend on stimuli.

**A11.** Because the save operation captures the flop's value into the shadow latch via a clock edge. If the clock is disabled before save, the save signal can't trigger the capture — the shadow latch holds whatever was there from a previous save (or initial X). The correct sequence is: save with clock active, then disable clock, then power down.

**A12.** Worst case for power consumption (highest dynamic and leakage), worst case for IR drop (highest current draw), and worst case for thermal analysis. FF_hot has fast process (highest current) and high temperature (highest leakage) and typically high voltage. Used for power signoff and thermal analysis.

**A13.** All pairs require level shifters: 0.7 V ↔ 0.85 V (significant difference, needs shifter), 0.85 V ↔ 1.0 V (significant difference, needs shifter), 0.7 V ↔ 1.0 V (large difference, definitely needs shifter). The shifter type depends on direction (up or down). Each domain crossing has its own shifter cell.

**A14.** Cells inside the power-gated domain that must remain powered when the rest of the domain is off. Examples: retention shadow latches (need always-on power to preserve state), wake-up logic (must run to detect wake events), isolation cells (must clamp the gated outputs), portions of the power management unit. They're connected to a separate always-on supply rail rather than the gated supply.

**A15.** Low-power simulation is dynamic — runs the design with stimuli and verifies behavior under power transitions. Catches timing-dependent and stimulus-dependent bugs. Low-power static checks are structural — analyse the netlist without stimuli, catching missing isolation, wrong supply connections, and other structural bugs. Both are needed: simulation catches dynamic bugs that static can't see; static catches structural bugs that simulation may not exercise. Neither alone is sufficient for tape-out signoff.
