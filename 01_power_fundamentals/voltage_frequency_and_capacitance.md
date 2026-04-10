# Voltage, Frequency, and Capacitance — Interview Questions

**Subject:** Low Power Design
**Topic:** CV²f, Voltage Scaling, Activity Factor, Technology Trends
**Difficulty tiers:** Fundamentals / Intermediate / Advanced

---

## Fundamentals

### Q1. Walk through the four levers of dynamic power and how each can be reduced.

**Answer:**

The dynamic power equation $P = \alpha C V^2 f$ has four levers:

**1. Activity factor α:**

Reduce the fraction of cycles signals switch.

- **Clock gating** — disable the clock to a flip-flop when its output isn't needed. Most direct savings.
- **Operand isolation** — prevent inputs to a block from changing when the block's output isn't used.
- **Glitch reduction** — minimise spurious transitions that consume energy without doing work.
- **Encoding choices** — Gray code for counters that increment slowly (only one bit changes per increment) instead of binary (multiple bit changes possible per step).
- **Bus inversion** — invert a bus when most bits would change, so most stay the same.

**2. Capacitance C:**

Reduce the load on each switching node.

- **Smaller transistors** — less gate capacitance.
- **Shorter wires** — less wire capacitance.
- **Reduced fanout** — drive fewer loads from one signal.
- **Better placement and routing** — minimise wire lengths.
- **Logic restructuring** — fewer gates or simpler gate types per function.

**3. Voltage V:**

Reduce supply voltage. Quadratic effect — biggest single lever.

- **DVFS** — dynamic voltage and frequency scaling.
- **Multiple voltage islands** — different blocks at different voltages.
- **Adaptive voltage scaling (AVS)** — chip-level closed-loop voltage based on monitored speed.
- **Body biasing** — adjust threshold voltage to compensate for low V.

**4. Frequency f:**

Reduce clock frequency. Linear effect.

- **Clock gating** (overlaps with α reduction).
- **Multiple clock domains** — slow blocks at lower f.
- **Asynchronous design** — no global clock at all (rare in commercial designs).

**Most effective combinations:**

- **Voltage + frequency together (DVFS).** When both drop, dynamic power scales as V²f, while performance scales as f. Drop both to where the workload still finishes on time.
- **Clock gating** as a baseline — it's free to add and saves significant power.
- **Multiple Vt design + clock gating** for combined leakage and dynamic savings.

### Q2. What is "activity factor" and how is it measured?

**Answer:**

The **activity factor** α is the average number of full transitions a signal makes per clock cycle.

**Examples:**

- A signal that toggles every cycle (like a clock): α = 1.
- A signal that's randomly 0 or 1 each cycle: α = 0.5 (50% chance of changing).
- A constant signal: α = 0.
- A signal that changes once every 4 cycles: α = 0.25.

**Per-bit activity in real designs:**

For typical RTL signals:
- Clocks: α = 1 (always)
- Reset (after release): ~0
- Data buses (active processing): 0.1–0.4
- Control signals: 0.05–0.2
- Average across a chip: 0.05–0.15 typically

**Measurement:**

Activity is measured by simulating the design with realistic input vectors (e.g., a benchmark workload) and recording the number of transitions per signal per cycle. The result is stored in a `.saif` (Switching Activity Interchange Format) or extracted from a `.vcd` (Value Change Dump) waveform file.

```bash
# Generate a SAIF file from simulation
vsim -do "log -r /*; run; saif_extract; quit"
```

**Vector dependence:**

Activity depends heavily on the input data. The same RTL design has different activity for:
- Random data vs structured data.
- Realistic workload vs random patterns.
- Stalled state vs full-speed operation.

For accurate power estimation, use representative vectors. Tools like PrimeTime PX consume the SAIF file and report power per gate.

**Vectorless estimation:**

Sometimes vectors aren't available (early in the design). Tools can estimate activity from:
- Specified input activity (e.g., "primary inputs are 50% active").
- Probability propagation through gates.
- Constraints on internal nodes.

Less accurate (~30% error) but useful for early estimates.

**Glitches and activity:**

A glitch is a spurious transition — the signal toggles to an intermediate value and back, consuming energy without doing useful work. Glitches contribute to activity but aren't accounted for in vectorless models. They can add 10–30% to dynamic power on poorly-balanced logic.

Reducing glitches requires balancing path delays so that all inputs to a gate arrive together, preventing intermediate values from causing transitions.

**Interview insight:** A candidate who can name both vector-based and vectorless activity estimation, and mention SAIF files, shows real exposure to power estimation flows.

### Q3. How does capacitance contribute to dynamic power, and what dominates: gate capacitance or wire capacitance?

**Answer:**

The capacitance C in the dynamic power equation is the **load capacitance** on each switching node. It includes:

1. **Gate capacitance** of all transistors driven by this node.
2. **Wire capacitance** of all wires connected to this node.
3. **Drain/diffusion capacitance** of the driving transistor (small, often grouped with gate).

**Gate vs wire capacitance — historical trend:**

- **Old technology (large nodes, ~250 nm and up):** Gate capacitance dominated. Wires were short relative to transistor sizes.

- **Modern technology (16 nm and below):** Wire capacitance often dominates, especially for global signals. Long wires connecting blocks have significant capacitance per millimetre.

**Why this matters:**

If wire capacitance dominates, the most effective way to reduce capacitance is **better physical layout** — shorter wires, fewer long signals, more local communication. RTL transformations that reduce gate count don't help much if the bottleneck is wire length.

**Numerical example (rough estimates for 7 nm):**

- A typical NAND2 gate input capacitance: ~0.5 fF.
- A 1 mm long minimum-width wire capacitance: ~150 fF.

Driving a single load 1 mm away through a wire is 300× more capacitance than driving the load locally. Long signals are expensive.

**Mitigation — buffer insertion:**

A 1 mm wire is too long to drive directly — it has too much RC delay. Buffers (repeaters) are inserted at intervals to amplify the signal. Each buffer adds capacitance but breaks the long wire into shorter segments.

There's an optimal buffer spacing that minimises both delay and energy. Closer buffers = lower delay, more energy per buffer. Farther buffers = higher delay, less energy per buffer.

**Repeater insertion is a major contributor to chip power.** 20–30% of total dynamic power can go to clock distribution and signal repeaters on a large modern chip.

**Modern techniques:**

1. **NoC (Network-on-Chip)** — instead of long point-to-point wires, route signals as packets through a small mesh. Replaces analog wire energy with digital routing energy, often more efficient.

2. **Hierarchical design** — minimise inter-block communication so most signals are local.

3. **Asynchronous communication** — avoid driving long clocks across the chip.

4. **3D stacking** — reduce wire length by going vertical.

**Capacitance scaling per process node:**

Each process shrink reduces feature sizes, which reduces both gate capacitance (smaller transistors) and wire capacitance per unit length. But chip density increases too, so the actual capacitance per gate doesn't decrease as much as one might hope.

**Interview insight:** A candidate who notes that wire capacitance dominates at modern nodes, and mentions buffer insertion as a major power consumer, shows understanding beyond the textbook "P = αCV²f" answer.

---

## Intermediate

### Q4. Why is the V² term in dynamic power so often the focus of optimisation?

**Answer:**

Of the four terms in $P = \alpha C V^2 f$, voltage is unique because:

1. **Quadratic dependence.** Halving V quarters dynamic power. Halving any other term only halves it.

2. **Tunable at runtime.** Modern chips can change their supply voltage in microseconds via integrated voltage regulators. C and f depend on architecture and design — they're harder to change dynamically. α is partially controllable via gating but mostly determined by the workload.

3. **Affects performance linearly (above $V_t$).** Reducing V slows the chip, but performance loss is linear while power saving is quadratic. So dropping V by 30% loses 30% performance but saves 51% power — a clear win when you don't need full speed.

**The DVFS sweet spot:**

When voltage and frequency are reduced together at constant performance per watt, total power scales as $V^2 \times f$ for $f \propto V$, which gives $V^3$ scaling. A 20% voltage reduction:

- Frequency: 0.8x (linear in V above $V_t$, simplified).
- Power: $0.8^3 = 0.512$x → 49% power reduction.

If the workload completes 20% slower but uses 51% less power, the energy per workload is $0.8 \times 0.51 = 0.41$ — a **59% energy savings** for the same useful work.

**Race to idle vs DVFS:**

- **Race to idle:** Run at full V and f to finish quickly, then go to deep sleep. Saves total energy if sleep states are very low power.
- **DVFS:** Run at reduced V and f. Saves dynamic energy through V³ scaling.

Which wins depends on:
- The leakage power at full V (high → race to idle better, finish quickly to escape leakage).
- The static power in sleep states (very low → race to idle better).
- The penalty for entering/exiting sleep (high → DVFS better, avoid the transitions).

For modern mobile SoCs, both techniques are used: aggressive DVFS for sustained workloads, race-to-idle for short bursts.

**Limit on voltage scaling:**

You can't drop V indefinitely:

- **Below $V_t$:** Sub-threshold operation. Frequency drops dramatically; only useful for ultra-low-power applications.
- **Below SRAM $V_{min}$:** Memory cells (SRAM) need higher voltage than logic. Most chips have separate, higher VDD for SRAM blocks.
- **Below noise margins:** Lower V means smaller noise immunity. Process variation and supply noise can cause failures.
- **Process variation hits:** Different dies have different $V_{min}$. The shipping voltage is set by the worst case.

Modern SoCs operate at ~0.6–0.8 V for logic, with separate higher rails for SRAM and high-performance blocks.

### Q5. What is "voltage island" design, and why is it more complicated than a single voltage?

**Answer:**

**Voltage island design** (or multi-voltage design, MV) partitions a chip into regions, each operating at its own supply voltage. Different islands have different voltages tuned to their performance and power needs:

- **Critical performance blocks** (CPU pipelines, GPU shaders) get a higher voltage for speed.
- **Slow background blocks** (peripherals, monitors) get a lower voltage for power savings.

**Why multiple voltages:**

Not all blocks need to run at the same speed. If the GPU needs 1.0 V to hit 1.5 GHz, but the I2C controller only needs 0.7 V to hit 100 kHz, running both at 1.0 V wastes power on the I2C.

**Power savings:**

For a slow block running at 0.7 V vs 1.0 V:
- Dynamic power ratio: $(0.7/1.0)^2 = 0.49$ — half the power.
- Combined with proportionally lower frequency: even more savings.

A multi-voltage design can save 20–50% of total power compared to a single-voltage design with the same functionality.

**Complications:**

**1. Level shifters at voltage boundaries.**

A signal crossing from a low-V domain to a high-V domain doesn't have enough swing to fully drive the high-V receiver. Crossing the other direction risks excess leakage.

Level shifters are explicit cells that translate voltages:
- **Up-shifter:** low-to-high.
- **Down-shifter:** high-to-low (often just a buffer at the lower V).

Every signal crossing a voltage boundary needs the appropriate shifter. Forgetting one causes functional failures.

**2. Power state coordination.**

Each island can be on, off, or in retention. Multiple islands have a combinatorial number of state combinations. The design must handle all sensible transitions and reject illegal ones.

**3. Power gating sequencing.**

When an island powers up, you need to:
- Enable its supply.
- Wait for the supply to stabilise.
- Enable its clock.
- Release any reset.
- Drop isolation cells.

The reverse order on power down. Getting this wrong can cause glitches, hangs, or device damage.

**4. Verification complexity.**

Power-aware simulation must model the voltage transitions and corrupt-on-power-off behaviour. Each new voltage adds verification scope.

**5. Layout challenges.**

Voltage islands need separate power grids. Boundaries between voltages need physical isolation (separate well structures, buffer zones).

**6. UPF / power intent specification.**

Each voltage island is described in UPF — its supply, its retention strategy, its level shifter requirements. Maintenance becomes complex.

**Modern reality:**

Almost every SoC ships with multiple voltage islands. 5–10 islands is common; high-end mobile and AI SoCs can have 20+. The complexity is justified by the power savings.

**Interview insight:** Knowing that level shifters are required at voltage boundaries — and that they're an explicit cell type — shows real low-power design experience. Generic "use multiple voltages" answers miss the practical complications.

### Q6. What is "glitching" and how does it affect dynamic power?

**Answer:**

**Glitching** is a spurious signal transition that consumes energy without performing useful computation. A glitch toggles a node from its old value to a different value and then back, before the next clock edge — the final correct value.

**How glitches form:**

In combinational logic, multiple inputs to a gate may arrive at different times due to varying path delays. The output may briefly take a wrong value before settling on the correct one.

**Example:**

```
input A: 0 → 1 at time 0
input B: 1 → 0 at time 5 (5 ns later than A)

Output of XOR(A, B):
- Initially: 0 XOR 1 = 1
- After A changes: 1 XOR 1 = 0   (glitch starts)
- After B changes: 1 XOR 0 = 1   (glitch ends, back to correct)
```

The output transitions 1 → 0 → 1, consuming dynamic energy on each transition. Net useful work: nothing changed.

**Magnitude of glitch power:**

In typical designs, glitches contribute **10–30%** of dynamic power. In poorly-balanced logic with mismatched path delays, it can be much higher.

**Where glitches accumulate:**

- **Deep combinational logic** (multipliers, adders) — many paths converge with different delays.
- **Long carry chains** in arithmetic — each stage's output depends on the previous, but parallel signals arrive at different times.
- **Crossing clock domains** with naive synchronisers.
- **After level shifters** if the level shifter has its own delay.

**Mitigation:**

1. **Logic restructuring.** Balance path delays so all inputs to each gate arrive at the same time. Eliminates the window for glitches.

2. **Pipelining.** Insert flip-flops to break long combinational paths. Each pipeline stage starts with synchronised inputs.

3. **Glitch-free encodings.** Gray code for counters: only one bit changes per increment, no possibility of multi-bit glitches.

4. **Operand isolation.** When a block's output isn't being used, freeze its inputs so internal nodes don't toggle.

5. **Hazard-free synthesis.** Logic synthesis tools can be told to avoid hazards in implementation.

**Trade-off:**

Eliminating glitches can require more area (extra balancing logic, pipeline stages) and may add timing constraints. The savings depend on the specific design — for arithmetic-heavy designs, significant; for control logic, less.

**Profiling glitches:**

PrimeTime PX and other power analysis tools can report glitch power separately. A high glitch percentage flag indicates a potential optimisation target.

**Interview insight:** Many candidates know dynamic power = αCV²f but don't realise α includes glitches. Knowing that glitches can add 30% to dynamic power and naming Gray coding as a fix shows depth.

---

## Advanced

### Q7. How has $V_{DD}$ scaling changed across process nodes, and why is it slowing down?

**Answer:**

Historically, supply voltage scaled with feature size — Dennard scaling. Each new process node reduced both transistor dimensions and operating voltage proportionally, keeping power density constant while doubling transistor count.

**Approximate $V_{DD}$ trend:**

| Node | $V_{DD}$ |
|---|---|
| 250 nm (1996) | 2.5 V |
| 180 nm (1999) | 1.8 V |
| 130 nm (2001) | 1.3 V |
| 90 nm (2003) | 1.2 V |
| 65 nm (2006) | 1.1 V |
| 45 nm (2008) | 1.0 V |
| 32 nm (2010) | 0.9 V |
| 22 nm (2012) | 0.85 V |
| 14 nm (2014) | 0.8 V |
| 10 nm (2017) | 0.75 V |
| 7 nm (2018) | 0.7 V |
| 5 nm (2020) | 0.65–0.7 V |
| 3 nm (2022) | 0.65 V |

The pace of voltage scaling has slowed dramatically. Voltages from 65 nm (1.1 V) to 3 nm (0.65 V) — roughly 6 process generations — only dropped by 40%.

**Why scaling has slowed:**

1. **Threshold voltage floor.** $V_t$ can't drop below ~0.3 V because sub-threshold leakage becomes catastrophic. Supply voltage needs to be at least 2-3× $V_t$ to switch transistors fast enough. So $V_{DD}$ has a floor around 0.6 V.

2. **Process variation.** At lower voltages, transistor variation has a larger relative impact. Some transistors barely work, hurting yield.

3. **Noise margins.** Lower voltage means smaller voltage swings. Power supply noise, ground bounce, and crosstalk become harder to tolerate.

4. **SRAM constraints.** SRAM cells need higher voltage than logic for reliable read/write. Modern chips often have a separate, higher rail just for SRAM.

5. **Reliability.** Some failure mechanisms get worse at low voltage (e.g., NBTI threshold drift becomes a larger fraction of the operating margin).

**The end of voltage scaling and consequences:**

- **Power density rising.** Without voltage scaling, power per transistor is no longer dropping. New nodes pack more transistors but at the same per-transistor power. Total power has been going up at each node — "dark silicon" emerged because not all transistors can be active simultaneously.

- **Cooling becomes the limit.** Datacentre and consumer device thermal envelopes are the new cap on what a chip can do, not transistor count.

- **Architectural innovation.** With process improvements giving smaller benefits, architectural innovations (better caches, specialised accelerators, smarter scheduling) are now the main source of improvement.

**Future direction:**

- **Sub-threshold operation** for ultra-low-power IoT applications. Voltages below $V_t$ give massive energy savings at huge speed loss — fine for sensors that mostly sleep.
- **Adaptive voltage** matching real-time requirements.
- **Chiplets at different voltages.** Use the most aggressive voltage on the compute chiplets while keeping IO at higher voltages.

**Interview insight:** Knowing the historical voltage trend and being able to explain why scaling has slowed shows real knowledge of process technology. This is increasingly important because it determines the ground rules for low-power design today.

### Q8. What is "near-threshold computing" and what are its trade-offs?

**Answer:**

**Near-threshold computing (NTC)** operates digital logic at voltages just above the threshold voltage — typically 0.4–0.6 V vs the conventional 0.7–1.0 V. The goal: maximum energy efficiency per operation.

**Why it's interesting:**

The energy per operation is minimised at a voltage between $V_t$ and the conventional operating voltage. Specifically, it's around $V_t$ + a small overdrive. At this voltage:

- Dynamic energy: $C V^2 \approx C \times 0.5^2 = 0.25 C$ — quarter of the energy at 1.0 V.
- Frequency: dramatically reduced (5–10× slower).
- Energy per operation: minimum.

**The energy minimum:**

Plot energy per operation against voltage. At very high V, dynamic energy dominates ($V^2$). At very low V (sub-threshold), leakage dominates because the operation takes so long that even small leakage adds up. Somewhere in between, the curve has a minimum — typically around 0.4–0.5 V.

**Trade-offs:**

**Pros:**

1. **Lowest possible energy per operation** for the same workload.

2. **Power density drops dramatically.** A chip that would dissipate 100 W at full voltage might dissipate 10 W at near-threshold for the same work — but takes 5–10× longer.

3. **Massive parallelism becomes affordable.** Each core uses 1/10 the power, so you can afford 10× more cores in the same thermal envelope.

**Cons:**

1. **Performance per core is much lower.** A near-threshold core runs at maybe 100 MHz instead of 3 GHz.

2. **Process variation amplifies.** At low voltage, $V_t$ variation has a larger relative effect. Some transistors barely switch.

3. **SRAM doesn't work at NTC voltages.** Cells fail to read/write reliably below ~0.7 V. Need separate higher voltage for SRAM, complicating the supply network.

4. **Custom standard cells needed.** Conventional cells aren't optimised for near-threshold operation. Need specialised cells with different sizing and balance.

5. **Tools and methodology immature.** EDA flows are designed around conventional voltages.

**Where it's used:**

1. **Wearable / IoT chips.** Sensor nodes that mostly sleep and only need slow computation when awake. Energy per operation matters more than peak performance.

2. **Massively parallel research designs.** Chips with thousands of small near-threshold cores aiming for maximum FLOPs/W on highly parallel workloads.

3. **Some HPC accelerators.** Where the workload is memory-bound anyway, slower compute at lower voltage doesn't hurt and saves power.

**Industrial examples:**

- Intel's research "Claremont" near-threshold Pentium prototype (2011).
- Various academic projects.
- Some wearable SoCs use near-threshold for the always-on sensor processing core.

**Mainstream relevance:**

Near-threshold remains a niche for mainstream computing because of the performance loss. But adaptive voltage scaling that approaches near-threshold during low-utilisation periods is increasingly common. The principles inform DVFS design even at conventional voltages.

**Interview insight:** Knowing about near-threshold computing and its trade-offs shows you've thought beyond conventional power scaling. The "where's the energy minimum?" question is a deep one that distinguishes researchers from textbook learners.

### Q9. What is "adiabatic switching" and why isn't it widely used?

**Answer:**

**Adiabatic switching** is a circuit technique where charge transfers between nodes are done slowly and gradually, ideally reversibly, recovering most of the energy that would otherwise be dissipated.

**Conventional CMOS energy:**

When charging a capacitor C from 0 to V, energy delivered by the supply is $CV^2$, but only $\frac{1}{2}CV^2$ is stored on the capacitor. The other half is dissipated in the channel resistance of the charging transistor.

This is not because of any specific transistor inefficiency — it's a fundamental property of charging a capacitor through a constant resistance from a constant voltage source.

**Adiabatic charging:**

If instead of charging from a fixed VDD, you ramp the supply voltage gradually from 0 to V over a time much longer than $RC$, the dissipation in the resistance drops. In the limit of infinitely slow charging, the energy dissipated approaches zero — all the energy goes into the capacitor.

The trade-off: the operation takes much longer.

**Quantitatively:**

For a charging time $t \gg RC$:

$$E_{dissipated} \approx \frac{2RC}{t} \times \frac{1}{2}CV^2$$

The factor $\frac{2RC}{t}$ is the speedup penalty: 10× slower charging gives 5× lower dissipation. This is the adiabatic trade-off.

**Why it's not widely used:**

1. **Speed penalty is unacceptable for digital computing.** You'd run 10–100× slower for moderate energy savings. Conventional CMOS is "fast enough that the energy penalty doesn't matter".

2. **Specialised power supply needed.** Instead of a constant VDD, you need a ramping or oscillating supply (a "swing voltage source"). Implementing this on-chip is hard and itself consumes energy.

3. **Reverse charging needed.** To recover the energy stored on the capacitor, the supply must "pull back" the charge. This requires careful timing and bidirectional switches.

4. **Logic styles don't match well.** Conventional CMOS gates aren't compatible with adiabatic supplies. Specialised logic families (like 2N-2N2P) are needed.

5. **Limited absolute savings.** Even ideal adiabatic operation saves at most $\frac{1}{2}CV^2$ per cycle — half of dynamic power. Not the order-of-magnitude improvement that would justify the complexity.

**Where it's been explored:**

1. **Academic research.** Energy-recovery logic for low-power CMOS.
2. **RF energy harvesting.** Some ultra-low-power circuits use principles related to adiabatic switching to recover energy.
3. **Quantum computing.** Adiabatic quantum computing (a different concept, but the term "adiabatic" originates from the same physics).

**The fundamental insight:**

Conventional CMOS dissipation is bound by the charge-voltage product, which can in principle be reduced to zero. But the practical engineering complications make adiabatic switching impractical for general computing. It exists more as a theoretical "Carnot limit" of digital efficiency than as a practical technique.

**Interview insight:** Knowing about adiabatic switching and why it doesn't see commercial use shows understanding of the limits of CMOS energy efficiency. It's an esoteric topic that distinguishes academic-leaning candidates from those who only know practical industrial techniques.

### Q10. Explain how chip activity profiling drives architectural power decisions.

**Answer:**

**Activity profiling** is the process of measuring how often different blocks of a chip are active during representative workloads. The profile guides architectural decisions about where to spend silicon, where to apply power-saving techniques, and where to focus optimisation effort.

**What you measure:**

For each block, capture:
- **Duty cycle** — percentage of time the block is doing useful work.
- **Average activity factor** — toggles per cycle when active.
- **Power consumption** — actual or estimated.
- **Standby vs active power.**
- **Sleep entry/exit cost.**

**Tools:**

1. **Software instrumentation.** Performance counters in the chip count cycles, instructions, cache misses, etc. The OS scheduler reports time spent in various power states.

2. **RTL simulation with power estimation.** PrimeTime PX or similar reports power per block over a simulation run.

3. **Silicon measurements.** Once shipping, real-world workloads can be profiled with on-chip monitors.

**Example architectural decisions:**

**1. Should we add a hardware accelerator?**

If profiling shows a CPU spends 30% of its time on a specific workload (e.g., video encoding), an accelerator can:
- Reduce CPU active time by ~30%.
- Run the same workload in 5–10% of the energy.
- Allow the CPU to enter deeper sleep states more often.

Net energy savings: maybe 50% on this workload. Worth the silicon cost if the workload is important enough.

**2. Should we power-gate this block?**

Power gating saves leakage when the block is off, but adds:
- Sleep entry/exit time and energy.
- Area for power switches.
- Verification complexity.

Worth it if: the block has significant leakage AND is off for substantial time. If leakage is small (e.g., a tiny GPIO controller), or if the block is rarely off (e.g., the main bus arbiter), gating doesn't help.

**3. Should we add a separate voltage island?**

If profiling shows a block runs at very different speeds in different modes, a voltage island lets it be at different V at different times.

Worth it if: the block is significant fraction of total power AND has wide performance variation. Otherwise, the complexity isn't worth it.

**4. Should we increase or reduce a cache size?**

Larger caches reduce miss rate (lowering memory power) but increase static cache power. Profiling reveals the sweet spot: where additional cache no longer reduces miss rate enough to offset its power.

**5. Should we add a deeper sleep state?**

Deeper sleep saves more leakage but takes longer to enter and exit. Profiling reveals: if the block is only off briefly between busy periods, a deep sleep state's overhead exceeds its savings. Better to use a lighter sleep state with faster wake-up.

**Real-world example — Apple M-series:**

The M1's design choices are profile-driven:
- Many small efficiency cores for background work (catching low activity).
- Few large performance cores for bursts (handling high activity).
- Massive on-chip caches reduce DRAM accesses (reducing memory bus power).
- Specialised accelerators (Neural Engine, ProRes encoder) for common workloads.
- Integrated DRAM (LPDDR5) on the package, reducing PCB-level power.
- DVFS at fine granularity, including per-core.

Each decision reflects a profiled understanding of where energy was being spent in laptop workloads.

**Interview insight:** A candidate who understands that low-power design starts with profiling — and can name specific architectural decisions driven by profiles — shows systems-level low-power thinking. Generic answers about "use clock gating" miss the bigger picture.
