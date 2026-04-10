# Quiz — Fundamentals and Techniques

**Subject:** Low Power Design
**Topics covered:** Power equations, clock gating, power gating, DVFS
**Format:** Multiple-choice and short-answer questions. Answers at the end.

---

### Q1. Write the dynamic power equation and identify each variable.

---

### Q2. Reducing supply voltage from 1.0 V to 0.7 V reduces dynamic power by approximately:

a) 30%
b) 51%
c) 70%
d) 90%

---

### Q3. The dominant source of leakage in modern CMOS at 7 nm and below is:

a) Gate oxide tunnelling
b) Sub-threshold leakage
c) Junction leakage
d) GIDL

---

### Q4. Why is leakage exponentially dependent on temperature, and what are the consequences?

---

### Q5. Clock gating saves power by reducing which variable in P = αCV²f?

a) α
b) C
c) V
d) f

---

### Q6. Why must a clock gating cell use a latch rather than just an AND gate?

---

### Q7. Power gating saves leakage but adds complexity. Name three things that must be specified in UPF for a power-gated domain.

---

### Q8. The "race-to-idle" strategy is preferred over sustained DVFS when:

a) The workload is purely compute-bound.
b) Sleep state power is much lower than any active state, and the workload is bursty.
c) The chip has no DVFS capability.
d) The workload is I/O bound.

---

### Q9. Adaptive Voltage Scaling (AVS) differs from DVFS because:

---

### Q10. A 256-flop register block has 50% activity factor. With clock gating reducing the effective activity to 10%, dynamic power drops by approximately:

a) 40%
b) 50%
c) 80%
d) 100%

---

### Q11. Why can sub-threshold operation save energy at the cost of speed?

---

### Q12. Voltage islands enable per-block voltages, but require what cell type at boundaries?

---

### Q13. Which is the most significant disadvantage of multi-Vt design?

a) Higher cost per chip.
b) Risk of incorrect Vt selection causing performance loss or excessive leakage.
c) Slower simulation.
d) Higher voltage required.

---

### Q14. Briefly explain why the energy-delay product has a minimum at a specific voltage rather than monotonically decreasing with voltage.

---

### Q15. A power-gated block uses retention flops. What are the components of a retention flop, and where do they sit in the power architecture?

---

## Answers

**A1.** $P_{dynamic} = \alpha C V^2 f$. α = activity factor (transitions per cycle), C = load capacitance, V = supply voltage, f = clock frequency.

**A2.** (b) ~51%. (0.7/1.0)² = 0.49, so 49% remaining = 51% reduction.

**A3.** (b) Sub-threshold leakage. Gate leakage was significant at older nodes but is mostly mitigated by high-k gate dielectrics from 45 nm onward.

**A4.** Sub-threshold current scales as exp((V_gs - V_t)/(n × V_T)) where V_T = kT/q. As temperature rises, V_T increases, shrinking the exponent's denominator and increasing leakage. Roughly, leakage doubles every 10°C. Consequence: thermal runaway possibility — leakage dissipates power, raising temperature, increasing leakage further. Cooling capacity must exceed leakage's growth rate.

**A5.** (a) α. Clock gating prevents the clock from toggling at gated flops, reducing their effective activity factor (sometimes to zero for stable cycles). C, V, and f are unchanged.

**A6.** A simple AND gate produces glitches when the enable changes during the clock high period. The gated clock would briefly toggle, possibly causing the downstream flop to capture wrong data on a phantom edge. A latch-based ICG (Integrated Clock Gating) cell holds the enable stable across the entire clock high period, eliminating glitches.

**A7.** Three of: power switch insertion, isolation strategies, retention strategies, supply network connections, power state table, isolation power source, save/restore signals, always-on regions.

**A8.** (b). Race-to-idle works when finishing quickly and entering a very low power sleep state saves more energy than running slow. Bursty workloads benefit; sustained workloads do not (no idle to race to).

**A9.** AVS dynamically adjusts voltage based on real-time monitoring (critical path replicas, voltage sensors), targeting just enough voltage for the actual silicon's speed. DVFS uses fixed pre-calibrated (V, f) pairs that are designed for the worst-case die. AVS captures per-die margin that DVFS wastes.

**A10.** (c) ~80%. Activity drops from 50% to 10%, a 5× reduction. Dynamic power scales linearly with α, so power drops by 80%.

**A11.** Sub-threshold operation runs the chip at V < V_t, where the transistors are in the sub-threshold regime. Current flows exponentially with V, so much less switching current. Energy per operation is much lower (V² is much lower). But operations take much longer, because drive current is exponentially smaller. Net: energy per useful operation is minimised, but throughput is much lower. Useful only for ultra-low-power applications.

**A12.** Level shifters. They translate signal voltage between different supply rails. Without them, signals from a low-V domain may not properly drive a high-V receiver, and high-V signals may damage low-V cells.

**A13.** (b). Multi-Vt design uses different Vt cells (HVT, SVT, LVT) on different paths. The synthesis tool must correctly assign cell types based on timing slack — HVT for non-critical paths (low leakage), LVT for critical paths (fast). Wrong assignment leads to either timing failures or excessive leakage. Cost per chip is unchanged; this is purely a synthesis decision.

**A14.** Energy = P × t. Dynamic power is V², so energy per operation includes V². Delay scales as V/(V-V_t)^α, which goes infinite as V approaches V_t. So at low V, time blows up, energy goes back up despite V² dropping. The minimum is at a voltage somewhere between V_t and the conventional operating voltage — typically around 3 × V_t.

**A15.** Components: a normal D flip-flop (the main storage), powered by the gated supply; a "balloon" or shadow latch (the retention storage), powered by the always-on supply. The shadow latch is connected to capture from the main storage on save and to restore to the main storage on restore. The shadow latch retains its value while the main flop is corrupted by power-off.
