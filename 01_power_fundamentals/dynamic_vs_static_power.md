# Dynamic vs Static Power — Interview Questions

**Subject:** Low Power Design
**Topic:** Switching, Short-Circuit, Sub-Threshold, Gate Leakage
**Difficulty tiers:** Fundamentals / Intermediate / Advanced

---

## Fundamentals

### Q1. What are the major sources of power consumption in a CMOS digital circuit?

**Answer:**

CMOS power has two main categories: **dynamic power** (consumed only when signals switch) and **static power** (consumed all the time, even when idle).

**Dynamic power components:**

1. **Switching power** — energy charging and discharging load capacitances. This is by far the largest dynamic component:

$$P_{switching} = \alpha \cdot C \cdot V^2 \cdot f$$

where α is the activity factor (fraction of cycles a node switches), C is the load capacitance, V is the supply voltage, and f is the clock frequency.

2. **Short-circuit power** — during a switching transition, both NMOS and PMOS are momentarily on, conducting current directly from VDD to ground. Typically 5–15% of dynamic power.

**Static power components:**

3. **Sub-threshold leakage** — current flowing through the channel of an "off" transistor. Exponentially dependent on threshold voltage. Dominant leakage source at most modern nodes.

4. **Gate leakage** — current tunnelling through the thin gate oxide. Was significant at 65/45 nm; mostly mitigated by high-k gate dielectrics from 45 nm onward.

5. **Junction leakage** — reverse-biased junction current. Small but increases at high temperatures.

6. **GIDL (Gate-Induced Drain Leakage)** — leakage at the drain edge under negative gate bias. Significant in some bias conditions.

**Modern proportions:**

For a typical mobile SoC at 5 nm:
- Dynamic switching: 60–80% of total
- Sub-threshold leakage: 15–30%
- Short-circuit: 5–10%
- Other (gate leakage, GIDL, etc.): a few percent

For a high-performance datacentre chip running flat-out:
- Dynamic switching: 80–90%
- Leakage: 5–15%

For a chip in standby (clocks off, but power still on):
- Leakage: ~100% (no switching)

**Why this matters:**

Different optimisations target different components. Voltage scaling reduces dynamic (V²) more than leakage. Power gating eliminates leakage entirely for the gated region. Clock gating reduces dynamic only. The right technique depends on which is dominant.

### Q2. Derive the dynamic switching power equation.

**Answer:**

Consider a CMOS inverter driving a capacitive load C. When the input transitions from 0 to 1:

1. The PMOS turns off, NMOS turns on.
2. The output transitions from VDD to 0.
3. The charge stored on C (`Q = C × VDD`) discharges through NMOS to ground.
4. Energy dissipated in NMOS = `½ × C × V²`.

When the input transitions back from 1 to 0:

1. The PMOS turns on, NMOS turns off.
2. The output transitions from 0 to VDD.
3. Charge `C × VDD` flows from VDD through PMOS to charge C.
4. Energy supplied by VDD = `C × V²`.
5. Half of this (`½ × C × V²`) is dissipated in PMOS.
6. The other half is stored in C (and dissipated on the next discharge).

**Energy per full cycle (one rise + one fall):**

$$E_{cycle} = C \cdot V^2$$

**Power = energy per second:**

$$P = E_{cycle} \times f \times \alpha$$

where:
- $f$ is the clock frequency.
- $\alpha$ is the **activity factor** — the average number of full transitions per clock cycle.

So:

$$P_{dynamic} = \alpha \cdot C \cdot V^2 \cdot f$$

**Activity factor:**

- A clock signal toggles every cycle: α = 1.
- A typical data signal changes about every other cycle: α = 0.5.
- A constant signal: α = 0.
- Realistic gate-level activity in modern designs: 0.05–0.2 average.

**Why this is the dominant equation:**

Every term matters and is targetable:
- **α (activity):** Reduce by gating, by smarter encodings, by reducing glitches.
- **C (capacitance):** Reduce by smaller transistors, shorter wires, less fanout.
- **V (voltage):** Reduce via DVFS — quadratic effect, the biggest lever.
- **f (frequency):** Reduce by lowering clock when not needed.

Almost every low-power technique attacks one of these four levers.

### Q3. Why is voltage scaling such a powerful lever for dynamic power?

**Answer:**

Dynamic power is proportional to **V²**. Reducing voltage by 30% (from 1.0 V to 0.7 V) reduces dynamic power by:

$$\frac{P_{new}}{P_{old}} = \frac{0.7^2}{1.0^2} = 0.49$$

A **51% reduction** in dynamic power for a single voltage step.

**The catch — performance is also voltage-dependent:**

Lower voltage means slower transistors (longer delay), so the chip can't run as fast. Maximum frequency scales roughly linearly with `V - V_t`:

$$f_{max} \propto \frac{(V - V_t)^\beta}{V}$$

where $V_t$ is the threshold voltage and β ≈ 1.3 for modern technologies. As V approaches $V_t$, frequency drops sharply.

**Trade-off — DVFS:**

- High voltage, high frequency: maximum performance, high power.
- Low voltage, low frequency: lower performance, much lower power.

If you lower both V and f together, you get **cubic** power savings (V² × f) for **linear** performance loss. This is the entire idea behind dynamic voltage and frequency scaling — when you don't need full performance, scale down both.

**Numerical example:**

Drop V from 1.0 V to 0.85 V and f from 2.0 GHz to 1.5 GHz:
- $V^2 f$ ratio: $(0.85^2 \times 1.5) / (1.0^2 \times 2.0) = 1.084 / 2.0 = 0.542$
- ~46% power reduction
- Performance loss: 25% (the lower frequency)

For a workload that doesn't need the full 2.0 GHz (e.g., it's already memory-bound), this is a clear win — half the power for the same effective performance.

**Limit — voltage cannot go arbitrarily low:**

1. **Threshold voltage.** Below ~$V_t$, transistors barely turn on. Frequency drops catastrophically.
2. **Noise margins.** Lower voltage means smaller voltage swings, reducing noise immunity.
3. **Process variation.** Threshold variation matters more at low V — some transistors barely work, increasing yield loss.
4. **Memory.** SRAM cells have stricter voltage requirements than logic. Modern SoCs often use separate, higher VDD for SRAM blocks.

The minimum operating voltage ($V_{min}$) for a given chip is typically 0.5–0.7 V on modern processes.

### Q4. What is leakage power and why has it become important?

**Answer:**

**Leakage power** is the power consumed by transistors that are nominally "off" — current flowing despite the input being below threshold. The dominant component is **sub-threshold leakage**.

**The sub-threshold equation:**

$$I_{leak} \propto e^{(V_{gs} - V_t) / (n V_T)}$$

where $V_t$ is the threshold voltage, $n$ is the sub-threshold slope factor (~1.4), and $V_T$ is the thermal voltage (~26 mV at room temperature).

Critically, this is **exponential in $V_t$**. A 100 mV reduction in $V_t$ increases leakage by about 10× (since $V_T \approx 26$ mV, 100 mV is roughly 4 × $V_T$, exp(4) ≈ 55, but the slope factor reduces this to ~10×).

**Why leakage has become important:**

Historically, leakage was negligible — far less than dynamic. But:

1. **Threshold scaling.** As supply voltage was reduced (for dynamic power benefit), threshold voltage was reduced too (to maintain switching speed). Lower $V_t$ → exponentially more leakage.

2. **Transistor count growth.** Even small per-transistor leakage multiplied by billions of transistors becomes significant.

3. **Temperature dependence.** Leakage increases exponentially with temperature. A hot chip leaks dramatically more than a cool one — creating a positive feedback loop (leakage heats the chip, which increases leakage).

4. **Process scaling.** Each new node pushes leakage higher because of thinner oxides, shorter channels (more drain-induced barrier lowering), and smaller transistors.

**Modern split:**

For a 7 nm/5 nm chip running at full power, leakage is ~15–25% of total power. At low voltage / idle, it's the dominant component.

**Mitigations:**

1. **High-Vt transistors** for non-critical paths — slower but much lower leakage.
2. **Multi-Vt design** — mix Hi-Vt, Std-Vt, Lo-Vt transistors based on path criticality.
3. **Power gating** — physically disconnect supplies to idle blocks, eliminating leakage entirely.
4. **Body biasing** — apply a back-gate bias to dynamically increase $V_t$ in low-power modes.
5. **FinFET / Gate-All-Around (GAA) devices** — better electrostatic control reduces sub-threshold slope and leakage compared to planar transistors.

**FinFET impact:**

The introduction of FinFET (Intel 22 nm, 2012; foundries 16 nm) dramatically reduced leakage compared to planar transistors at the same node — by 50% or more. This was the main reason FinFET became universal: it made it possible to keep scaling without leakage exploding.

---

## Intermediate

### Q5. What is "short-circuit power" and how is it minimised?

**Answer:**

**Short-circuit power** is the power dissipated when both NMOS and PMOS in a CMOS gate are momentarily on at the same time, creating a low-resistance path from VDD to ground.

**When it occurs:**

During an input transition. The NMOS turns on as the input rises through $V_{tn}$, but the PMOS hasn't yet turned off — it stays on until the input rises through $V_{DD} - |V_{tp}|$. In the window between these voltages, both transistors are on, conducting "crowbar current".

**The current pulse shape:**

The short-circuit current peaks roughly at the midpoint of the transition. Its magnitude depends on:

1. **Slew rate of the input.** Fast transitions (steep edges) have a short overlap window — small short-circuit current. Slow transitions (gentle edges) have a long window — large current.

2. **Transistor strength.** Strong transistors have higher drive current → larger crowbar current.

3. **Output load.** A heavily-loaded gate has a slower output transition, but only the input edge matters for short-circuit (the output transition affects switching power, not short-circuit).

**Minimisation:**

1. **Match input and output slew rates.** A general rule: design transistor sizes so that the slew rate of the gate's output is roughly equal to the input slew rate it's driving. This minimises the time both NMOS and PMOS are simultaneously on.

2. **Avoid large fan-out from a single driver.** A small driver pushing a large load creates slow output transitions that propagate as slow input transitions to the next gate, increasing short-circuit power throughout the chain.

3. **Buffer insertion.** Long wires with high capacitance need buffers (repeaters) to maintain edge sharpness.

4. **Don't over-design.** Slowing down a path artificially to "save power" can backfire by increasing short-circuit losses. Optimum slew rates are typically 5–15% of the cycle time.

**Magnitude:**

Short-circuit power is typically **5–15%** of total dynamic power. Less than switching, but not negligible. In poorly-designed circuits with very slow inputs, it can become the dominant component.

**Profiling:**

Power analysis tools (PrimeTime PX, PowerPro, Voltus) report short-circuit power separately from switching power. A high ratio (>20%) suggests slew-rate problems somewhere in the netlist.

### Q6. How does temperature affect leakage power, and what is "thermal runaway"?

**Answer:**

Sub-threshold leakage current depends exponentially on temperature:

$$I_{leak}(T) \propto e^{T/T_0}$$

where $T_0$ is a process-dependent constant. Roughly, **leakage doubles for every 10°C increase** in junction temperature on modern processes.

**Why this matters:**

A chip dissipating its power as heat raises its own temperature. If leakage power is significant, this creates positive feedback:

1. Chip operates at temperature $T_1$ with leakage $P_{L1}$.
2. Total power $P_{tot1}$ heats the chip to $T_2 > T_1$.
3. At $T_2$, leakage rises to $P_{L2} > P_{L1}$.
4. Total power rises to $P_{tot2} > P_{tot1}$.
5. Chip heats further to $T_3 > T_2$.
6. Loop continues.

If the cooling system can absorb the additional power, the system reaches a stable temperature. If not, the temperature rises indefinitely until the chip's safe operating limit is exceeded — **thermal runaway**.

**Stability condition:**

For thermal stability, the cooling capacity must increase faster with temperature than the leakage power does:

$$\frac{dP_{cool}}{dT} > \frac{dP_{leak}}{dT}$$

Most cooling systems are linear in temperature ($P_{cool} = (T_{junction} - T_{ambient}) / R_{thermal}$), while leakage is exponential. At sufficiently high temperatures, leakage's slope exceeds cooling's slope and runaway begins.

**Real-world implications:**

1. **Datacenter cooling.** Servers must maintain junction temperatures well below the runaway point. Hot ambient conditions increase the risk.

2. **Mobile phones.** Throttle aggressively when temperature rises to prevent runaway. The user sees "phone is hot, performance reduced" warnings.

3. **Power gating during idle.** Eliminating leakage in idle blocks prevents them from contributing to runaway.

4. **Body biasing.** Some advanced chips dynamically increase threshold voltage (via reverse body bias) when temperature rises, reducing leakage at the cost of performance.

5. **DVFS as a thermal control loop.** When temperature rises, drop voltage and frequency. Lower V both reduces dynamic power and reduces leakage (the latter via the exponential dependence on $V_{ds}$ which is proportional to V).

**Numerical example:**

A chip with 100 W dynamic power and 30 W leakage at 70°C, with a cooling system providing 1 W/°C above 30°C ambient:
- $T_{junction} = 30 + 130 \times 1 = 160$°C? No, the system is unstable.
- 100 W dynamic + 30 W leakage at 70°C → cooling delta needed = 130 W → temperature rise of 130°C → 160°C operating.
- But at 160°C, leakage is much higher than at 70°C — call it 4× = 120 W. New total: 220 W. Cooling can only sink 130 W. Runaway.
- Solution: cap power, force throttling, or improve cooling.

**Interview insight:** A candidate who can describe the leakage-temperature feedback and name "thermal runaway" shows understanding of the system-level constraint, not just the device-level physics.

---

## Advanced

### Q7. Explain the relationship between threshold voltage, supply voltage, and the energy-delay product.

**Answer:**

The **energy-delay product (EDP)** is a metric used to evaluate the efficiency of a digital circuit:

$$EDP = E \times t_{delay}$$

It captures the trade-off between energy consumption and speed. Lower EDP is better.

**How V and $V_t$ affect E and t:**

- **Energy per operation:** $E \propto V^2$ (dynamic switching).
- **Delay:** $t \propto \frac{V}{(V - V_t)^\alpha}$ for some α (~1.3 in modern devices).

So:

$$EDP \propto V^2 \times \frac{V}{(V - V_t)^\alpha} = \frac{V^3}{(V - V_t)^\alpha}$$

This expression has a minimum with respect to V. Taking the derivative and setting it to zero:

$$\frac{d}{dV}\left[\frac{V^3}{(V-V_t)^\alpha}\right] = 0$$

Solving (with some calculus): the optimal V is around $V_t \times \frac{3}{3-\alpha}$, or roughly **3 times $V_t$** for typical α ≈ 1.

**Implication:**

If you can dynamically choose V, the optimum for energy efficiency is around 3 × $V_t$. For a typical $V_t = 0.3$ V, that's about 0.9 V. Many modern processors operate close to this point.

**Below the EDP optimum:**

Reducing V further saves more dynamic energy ($V^2$ continues to drop) but delay increases faster than energy decreases. EDP gets worse — the chip is slower without proportional energy savings.

**Above the EDP optimum:**

Higher V buys speed at the cost of energy. If you need maximum performance (e.g., short bursts), this is fine — but for sustained operation, you're paying for performance you might not need.

**Related: $E \cdot D^2$:**

Some analyses use Energy × Delay² instead of EDP. This metric weighs delay more heavily — appropriate when speed matters more. The optimum V shifts higher.

**Sub-threshold operation:**

Pushing V *below* $V_t$ (sub-threshold operation) gives extreme energy savings (much less than V²) but extremely slow operation. Used in ultra-low-power applications like wireless sensor nodes that mostly sleep and only need to compute slowly when awake. EDP isn't necessarily optimal there because the metric assumes operation at speed.

**Body biasing changes V_t dynamically:**

Forward body bias reduces $V_t$ → faster but more leaky. Reverse body bias increases $V_t$ → slower but less leaky. Combined with DVFS, body biasing gives finer control over the EDP curve.

**Interview insight:** A candidate who can describe the EDP optimum and where it falls (around 3 × $V_t$, typically ~0.9 V on modern processes) shows quantitative understanding of the energy-performance trade-off. Generic "voltage scaling saves power" answers miss the optimum.

### Q8. How does process variation affect low-power design?

**Answer:**

**Process variation** is the variability in transistor properties due to manufacturing imperfections. At advanced nodes (16 nm and below), variation is significant enough to dominate design margins.

**Sources of variation:**

1. **Inter-die variation** — different dies on a wafer have slightly different overall characteristics. One die might be "fast" (low $V_t$, faster but leakier) and another "slow".

2. **Intra-die variation** — within a single die, individual transistors have random differences in threshold voltage, dimensions, and oxide thickness.

3. **Random Dopant Fluctuation (RDF)** — at small dimensions, the number of dopant atoms per channel is small enough that statistical variation matters. A 14 nm transistor might have 50–200 dopant atoms; ±15% variation is normal.

4. **Line Edge Roughness (LER)** — gate edges aren't perfectly straight; small variations affect channel length.

5. **Temperature gradients** within the die.

**Impact on low-power design:**

1. **$V_{min}$ variation.** Different dies have different minimum operating voltages. To ship a product at a given voltage, all dies must work — so the design $V_{min}$ is the worst case across the population. This wastes power on most dies.

2. **Leakage variation.** "Fast" corners have low $V_t$ and high leakage; "slow" corners have high $V_t$ and low leakage. Leakage power can vary by 5–10× across the manufacturing distribution.

3. **Body biasing for compensation.** Some chips include sensors that detect each die's actual leakage and apply per-die body bias to compensate. Slow dies get forward bias (faster, more leakage); fast dies get reverse bias (slower, less leakage). Brings the population closer to the desired operating point.

4. **DVFS sweet spots.** The optimal voltage for energy efficiency varies per die. Adaptive Voltage Scaling (AVS) measures each die at boot or runtime and picks the right voltage.

5. **Yield-power trade-off.** Designing for tight power can reduce yield (some dies don't meet the spec). Designing loose increases yield but wastes power. Manufacturers tune this balance for each product line.

**Margin reduction with sensors:**

Modern chips embed many on-die sensors:
- **Critical path replicas** — circuits that mimic the critical path; if they fail, the chip is operating too fast.
- **Temperature sensors** — for thermal management.
- **Voltage sensors** — to detect IR drop and supply noise.
- **Process monitors** — to characterise the actual silicon at boot.

These sensors enable closed-loop control: instead of designing for the worst case (worst die, worst temperature, worst voltage), the chip adapts to its actual operating conditions, saving power on average.

**Interview insight:** Process variation is a topic that distinguishes design engineers (who think about worst case) from device engineers (who think about distributions). A candidate who can articulate the variation-margin-power trade-off and name AVS shows real low-power experience.

### Q9. Compare static power models and dynamic power models, and discuss when each is used.

**Answer:**

Power estimation is needed at many stages of chip design, from architecture exploration to signoff. Different models serve different purposes.

**Architectural / RTL power models:**

Estimate power without simulation, based on:
- Block-level activity factors (e.g., "this block toggles 10% per cycle").
- Approximate capacitance per gate type, scaled by gate count.
- Coarse leakage based on transistor count and process Vt.

Tools: SoC-Designer, SystemC-based estimators, custom spreadsheets.

- **Pros:** Fast (seconds). Useful for what-if analysis early in the project.
- **Cons:** Inaccurate (±30–50%). Misses fine-grained effects.

**Gate-level power models:**

Use the synthesised gate-level netlist plus library characterisation (.lib files) to compute switching power per gate, leakage per gate, and short-circuit per gate.

Inputs:
- The gate-level netlist.
- A simulation activity file (`.saif` or `.vcd`) recording switching activities.
- The technology library with characterised power tables.

Tools: PrimeTime PX, PowerPro, Voltus.

- **Pros:** Accurate (±10%). Full visibility into per-gate contributions.
- **Cons:** Slow (hours for a large design). Requires good simulation vectors.

**Circuit-level (SPICE) power analysis:**

Detailed transistor-level simulation of small portions of the design. Captures:
- Exact short-circuit currents.
- Crowbar in transitions.
- Glitches and capacitive coupling effects.

Tools: HSPICE, Spectre.

- **Pros:** Most accurate (±5%). Captures all the physics.
- **Cons:** Extremely slow. Only practical for small blocks.

**Vector-based vs vectorless estimation:**

- **Vector-based:** Use an actual simulation trace (`.vcd`/`.saif`) to know which signals switch when. Highest accuracy but limited to whatever vectors you have.

- **Vectorless:** Estimate average activity from RTL analysis and toggle propagation models. Used when vectors aren't available or to cover more states.

**When each is used:**

- **Architecture phase:** Custom estimators with rough activity assumptions. Goal: pick the right architecture before committing to RTL.
- **RTL phase:** RTL power tools (e.g., PowerArtist) on simulation traces. Goal: identify high-switching regions and clock-gating opportunities.
- **Gate-level synthesis:** PrimeTime PX with synthesis netlist. Goal: signoff-quality power numbers for design intent.
- **Final signoff:** PrimeTime PX with extracted parasitics, multiple corners, multiple workloads. Goal: shipping-quality power signoff.
- **Circuit-level:** Selected critical paths or analog blocks. Goal: detailed verification of specific concerns.

**The key insight:**

Power must be tracked from architecture to signoff with progressively more accurate models. Catching power issues at signoff is too late — the design is mostly fixed. The earlier you find them, the cheaper they are to fix.

**Interview insight:** A candidate who knows the hierarchy of power tools (and can name PrimeTime PX as the standard signoff tool) shows real exposure to industrial low-power design flows.

### Q10. Why is "energy per operation" sometimes a better metric than "power"?

**Answer:**

**Power** is energy per unit time — watts. **Energy per operation** is the energy required to complete one useful unit of work — joules per operation, or joules per inference, joules per pixel, etc.

**Why energy per operation can be more meaningful:**

1. **Total cost of work.** Power tells you instantaneous draw. Energy tells you the total cost of finishing a task. For a battery-powered device, what matters is how many tasks the battery can do before dying — that's an energy question.

2. **Race-to-idle effects.** A faster CPU running at higher power might use less *energy* than a slower CPU running longer at lower power. The equation: $E = P \times t$. If P doubles but t halves, E stays the same. If P doubles but t reduces by more than half, E decreases.

3. **Comparable across designs.** Two chips with different power profiles can be fairly compared on energy per inference (or per FLOP, or per byte processed). Power alone doesn't account for speed differences.

**Race-to-idle example:**

- Chip A: 5 W, 1 second per task = 5 J per task.
- Chip B: 2 W, 4 seconds per task = 8 J per task.

Despite Chip B having lower power, Chip A is more energy-efficient per task. A burst of high power followed by deep sleep is often better than sustained low power.

**When this fails:**

- **Static workloads.** A device that's always doing something doesn't have an idle state to race to. Lower power directly equals lower energy.
- **Thermal limits.** Race-to-idle requires the chip to handle peak power transients without throttling.
- **Switching costs.** Going to deep sleep takes time and energy (saving state, restoring state). Frequent sleep cycles can negate the benefit.

**Modern energy metrics:**

For different domains:

- **CPUs:** Energy per instruction (often quoted in pJ/instruction).
- **GPUs:** Energy per FLOP (TFLOP/W is the inverse).
- **Mobile SoCs:** Energy per benchmark score (e.g., Geekbench points / Joule).
- **ML accelerators:** Energy per inference, energy per token (LLMs), energy per training step.
- **Storage:** Energy per byte read/written.
- **Networking:** Energy per packet, energy per bit.

**Interview insight:** Knowing that race-to-idle can beat low-power-and-slow shows energy-aware thinking. A candidate who reflexively reaches for "energy per useful operation" rather than "average power" is operating at a higher level than someone who only knows the basic equations.
