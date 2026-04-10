# Power Gating and Power Islands — Interview Questions

**Subject:** Low Power Design
**Topic:** Power Switches, Isolation, Retention, Sequencing
**Difficulty tiers:** Fundamentals / Intermediate / Advanced

---

## Fundamentals

### Q1. What is power gating, and how does it differ from clock gating?

**Answer:**

**Clock gating** stops the clock to a block, eliminating its **dynamic** power. The block is still powered (VDD is connected) and still has **leakage** power.

**Power gating** physically disconnects VDD (or VSS) from a block via switch transistors. With no supply voltage, both dynamic and leakage power drop to ~zero. The block is fully off.

**Why power gating exists:**

At advanced nodes (16 nm and below), leakage is significant — 15–30% of total power for an active chip, and **100%** of power for a chip in idle (no clocks toggling, but VDD still on). Eliminating leakage requires actually removing the supply.

**Comparison:**

| Property | Clock gating | Power gating |
|---|---|---|
| Saves dynamic? | Yes | Yes |
| Saves leakage? | No | Yes |
| Sleep entry/exit time | Fast (1 cycle) | Slow (microseconds) |
| State preservation | Yes (flops hold values) | No (all state lost) |
| Complexity | Low | High |
| Area cost | Tiny (ICG cells) | Moderate (power switches) |
| Use case | Idle for short periods | Idle for long periods |

**When to use power gating:**

- Block is idle for long periods (microseconds or more).
- Block has significant leakage relative to dynamic.
- Sleep entry/exit overhead is acceptable.

**When clock gating is sufficient:**

- Block is idle for short periods (single cycles to microseconds).
- Need to preserve internal state cheaply.
- Latency-sensitive operation that can't afford the wake-up time.

**Both together:**

A modern SoC uses clock gating everywhere (cheap, ubiquitous) plus power gating on selected large blocks that have long idle periods (CPU cores, accelerators, peripherals).

### Q2. How is power gating physically implemented?

**Answer:**

Power gating is implemented via **power switch cells** (also called **header switches** or **footer switches**):

- **Header switch:** A PMOS transistor between the global VDD rail and the block's local VDD net. When on, the local VDD is connected; when off, it's floating.

- **Footer switch:** An NMOS transistor between the block's local VSS net and the global VSS rail. Symmetric concept.

**Why both options:**

- **Header (PMOS):** Better for cutting off VDD. PMOS in cutoff has very low leakage. Most common choice.
- **Footer (NMOS):** Better for some processes. NMOS has higher current drive per area.

**Distribution:**

A single power switch can't carry the current of an entire block. Instead, many small switches are distributed throughout the block, in a grid pattern. Each switch handles a small portion of the block's current.

```
[switch][switch][switch][switch]
   |        |        |        |
[block region 1...]
   |        |        |        |
[switch][switch][switch][switch]
```

Typical distribution: a switch every few hundred microns. The number of switches scales with the block's expected peak current.

**Switch sizing:**

The total switch area must:
- Carry the peak current with acceptable IR drop (typically <5% of VDD).
- Support fast turn-on time (when the block wakes up).
- Have low enough on-resistance to not impact performance during operation.

Switch transistors are large — collectively, they can be 5–10% of the gated block's total area.

**Switch control:**

A "sleep signal" turns the switches off (block disconnected) or on (block connected). The signal must be properly sequenced — see Q4 on power-up sequencing.

**Daisy-chained turn-on:**

When the block wakes up, turning all switches on simultaneously would cause a large current spike (rush current) as the block's local VDD charges from 0 to VDD. To avoid this, switches are typically daisy-chained: switch 1 turns on first, then switch 2, etc., spreading the rush current over many cycles.

**Always-on regions:**

Inside a power-gated block, certain components must stay always-on:
- The retention flip-flops (to hold state across sleep — see Q5).
- The wake-up controller.
- The sleep signal generator.

These cells are connected to the always-on supply rail, not the gated rail. They consume continuous power even during sleep.

**Interview insight:** Knowing that switches are distributed (not a single big switch) and that wake-up uses daisy chaining to avoid rush current shows real implementation knowledge.

### Q3. What is "isolation" in power gating, and why is it required?

**Answer:**

**Isolation** is the practice of clamping signals at the boundary between a power-gated block and an always-on block, so that floating values don't propagate into the always-on logic when the gated block is off.

**The problem without isolation:**

Suppose block A is power-gated and block B is always-on. A signal goes from A to B:

```
A.signal → B.input
```

When A is powered off, A's output transistors are floating — no defined voltage. The signal could be anywhere from 0 to VDD, depending on capacitive coupling. Worse, it might be at an intermediate voltage that causes B's inputs to draw excessive crowbar current — potentially damaging B.

**The fix: isolation cells.**

An **isolation cell** is a special standard cell inserted at the power domain boundary. When A is on, the cell passes the signal through transparently. When A is off, the cell clamps the signal to a defined value (0, 1, or hold).

```
A.signal → ISO cell → B.input
              ↑
        isolation_enable
```

**Isolation cell types:**

1. **Clamp-low (clamp to 0).** Output is forced to 0 when isolation is active.
2. **Clamp-high (clamp to 1).** Output is forced to 1.
3. **Latch (hold).** Output holds whatever the value was just before isolation activated.

**Choosing the clamp value:**

The clamp must be a "safe" value for the receiver:

- For an active-high signal whose absence means "no event": clamp low.
- For an active-low signal: clamp high.
- For data buses: usually clamp low.
- For handshake protocols: often hold to maintain state.

The choice depends on the receiver's expectations.

**Where to insert:**

At every signal crossing from a power-gated domain to an always-on domain. Isolation cells are typically placed at the boundary of the gated domain in the layout — close to where the signal crosses.

**UPF specification:**

Isolation strategies are declared in UPF:

```tcl
set_isolation iso_strategy_pdgpu \
    -domain PD_GPU \
    -isolation_power_net VDD_AON \
    -isolation_ground_net VSS \
    -clamp_value 0 \
    -applies_to outputs
```

This says: for outputs of `PD_GPU`, insert isolation cells powered by `VDD_AON`, clamping to 0.

**Power for the isolation cells:**

Isolation cells must be powered when the gated domain is off — otherwise they couldn't clamp anything. They're connected to the always-on power supply.

**Common bug:**

Forgetting isolation on a signal. The first sign is usually random failures during sleep transitions, hard to debug because the floating signal doesn't show up in normal logic simulation. Power-aware simulation catches these by modelling the gated domain as X (unknown) when off.

**Interview insight:** Knowing that isolation cells are powered by the always-on supply and that the clamp value matters for the protocol shows real low-power experience.

---

## Intermediate

### Q4. Describe the power-down and power-up sequencing for a power-gated block.

**Answer:**

Power gating is not just "flip a switch". A specific sequence is required to safely transition between on and off states.

**Power-down sequence:**

1. **Block is currently active.** The CPU/controller decides to put the block to sleep.

2. **Stop new requests.** The block must finish in-flight work and stop accepting new requests. Outside logic must know not to send new transactions.

3. **Drain pending operations.** Wait for any in-flight requests to complete. The block must reach a known idle state.

4. **Save state to retention registers (if used).** State the block needs to remember across sleep is copied into retention flops (see Q5).

5. **Assert isolation.** Drive the isolation enable signal to clamp the boundary signals. The downstream always-on logic now sees defined values regardless of what happens inside the gated block.

6. **Disable clock to the block.** Stop the clock so flops stop toggling.

7. **Disable power switches.** Turn off the power switches, disconnecting VDD from the block's local rail. Power begins to decay.

8. **Block is fully powered down.** Local VDD is at ~0. No leakage. Only retention flops and isolation cells (in the always-on domain) consume power.

**Power-up sequence:**

1. **Wake-up event detected.** A wake signal arrives, indicating the block needs to be on.

2. **Enable power switches.** Turn on the power switches. Daisy-chained to avoid rush current. Local VDD ramps up over many cycles.

3. **Wait for VDD to stabilise.** A power-good signal indicates the supply is at the operating voltage.

4. **Enable clock to the block.** The clock starts driving the flops.

5. **Restore state from retention registers.** State that was saved before sleep is copied back into the regular flops.

6. **Release isolation.** Drive the isolation enable signal to disable clamping. Boundary signals now reflect the active block's outputs.

7. **Block is operational.** It can now accept new requests.

**Why ordering matters:**

- **Isolation must be asserted before power switches turn off.** Otherwise, brief glitches escape the gated domain as the supply decays.

- **Isolation must be released after power is stable.** Otherwise, the always-on logic sees the still-charging block's transients.

- **Clock must be disabled before power down.** Otherwise, flops switch with insufficient supply, possibly latching wrong values.

- **State save must complete before clock stops.** Retention flops capture data on a clock edge; the clock must be present.

**Sequence violations:**

Getting the sequence wrong has nasty failure modes:

- Premature power-off → glitches escape the domain → corrupted always-on state.
- Late isolation release → spurious activity in always-on → incorrect operation.
- Insufficient power-up wait → block runs at degraded voltage → timing failures.

These are notoriously hard to debug because they depend on timing, voltage decay rates, and analog effects not visible in functional simulation.

**Power management unit (PMU):**

A dedicated controller — the PMU — implements these sequences in hardware. It maintains a state machine for each power domain and enforces the correct order. The PMU is in the always-on domain.

**Interview insight:** A candidate who can describe both sequences in order — and explain why each step matters — shows they've worked on a real low-power design. Generic answers miss the nuances.

### Q5. What is "retention" in power gating, and how do retention flops work?

**Answer:**

**Retention** is the ability to preserve state across a power-gated sleep. Some flip-flops in a power-gated domain are special "retention flops" that retain their value even when the main supply is off.

**The problem retention solves:**

Without retention, all state in a power-gated block is lost when the block powers down. On wake-up, the block must reinitialise from scratch — slow and may lose context (e.g., a CPU's register file).

With retention, key state is preserved. The block wakes up to its previous state and resumes immediately.

**Retention flop architecture:**

A retention flop has two storage cells:

1. **Main storage:** A normal D flip-flop, powered by the gated supply. This is the "active" storage during normal operation.

2. **Shadow storage:** A small "balloon" latch, powered by the always-on supply. This holds the retained value while the main storage is off.

```
Always-on
   |
[Shadow latch]──┐
                │
         [Main flip-flop]──→ Q
                │
              gated VDD
```

**Retention sequence:**

1. **Save (just before power-off):** The save signal pulses, copying the current main storage value into the shadow latch. The shadow latch holds this value through sleep.

2. **Power off:** Main storage loses its value (gated VDD goes to 0). Shadow latch keeps the value (always-on supply still active).

3. **Power on:** Main storage starts at an undefined state (after VDD ramp).

4. **Restore (just after power-on):** The restore signal pulses, copying the value from the shadow latch back into the main storage.

5. **Resume normal operation:** The main storage holds the restored value and operates normally.

**Power and area overhead:**

- **Always-on shadow latch:** Adds area and consumes a small amount of leakage continuously.
- **Save/restore signals:** Distributed throughout the block.
- **Save/restore controller:** A small FSM in the always-on domain.

**Per-flop or selective retention:**

Not every flop needs retention. Only flops holding state that must survive sleep:
- CPU register file (for fast resume).
- Critical control state.
- Certain configuration registers.

Other flops can be normal (lose state, reset on wake-up). Selective retention saves area and always-on power.

A typical balance: 5–20% of a block's flops are retention flops; the rest are normal.

**UPF specification:**

```tcl
set_retention reten_strategy_pdgpu \
    -domain PD_GPU \
    -retention_power_net VDD_AON \
    -save_signal "save_n" \
    -restore_signal "restore_n"

set_retention_elements -elements {gpu/regfile/*} -applies_to all
```

This says: in PD_GPU, certain elements are retention flops, with shadow latches powered by VDD_AON.

**Verification:**

Power-aware simulation must verify:
- Save happens before isolation/power-off.
- Restore happens after power-on/isolation-release.
- No state corruption during the transition.
- Retained values match what was there before sleep.

Tools have specific retention checks beyond regular simulation.

**Interview insight:** Knowing about save/restore signals, the dual-storage architecture, and selective retention shows real exposure to power gating designs.

### Q6. What are "always-on" regions, and how do they coexist with power gating?

**Answer:**

**Always-on (AON) regions** are parts of a chip that never power off, even in deepest sleep. They're necessary because:

1. **Wake-up logic.** Something must detect when to wake the sleeping blocks. The wake detector cannot itself sleep — it's the source of the wake.

2. **Retention support.** Shadow latches for retention flops need always-on power.

3. **Isolation cells.** Isolation cells driving the gated domain's outputs must stay on to clamp those outputs.

4. **Clock generators / PLLs.** Some clocks may need to keep running to maintain timing references for wake-up.

5. **Real-time clock (RTC).** Time-keeping during sleep.

6. **Power management unit (PMU).** Controls the power gating sequences.

**Power consumption:**

Always-on regions consume continuous power even in deep sleep. The goal is to minimise this — but it can't be zero. Modern mobile SoCs target sub-100 µW for the AON region during deep sleep (matching typical leakage of a few hundred AON gates).

**Design constraints:**

1. **Use HVT cells.** Always-on cells should be high-Vt to minimise leakage. The performance penalty doesn't matter (these are mostly slow control logic).

2. **Minimise gate count.** Every gate in AON consumes leakage continuously. Keep the AON region small.

3. **Separate power network.** AON cells are connected to a separate power rail, distinct from the gated supplies.

4. **Physical isolation in layout.** AON cells are placed in dedicated areas of the layout, separated from gated cells.

5. **No shared cells.** A standard cell can't be "shared" between AON and a gated domain — each cell is in one domain or the other.

**Always-on hierarchy:**

Some chips have multiple always-on tiers:

- **Deep AON:** the very smallest always-on domain — wake detector, RTC, PMU. Always-on in all sleep modes.
- **Light AON:** larger always-on for less aggressive sleep modes — maintains more state. Powered down only in deepest sleep.
- **Active power:** main domains, gated as needed.

**UPF specification:**

```tcl
create_power_domain PD_AON -include_scope {.}  -boundary
set_domain_supply_net PD_AON -primary_power_net VDD_AON

create_power_domain PD_CPU -elements {cpu_top}
set_domain_supply_net PD_CPU -primary_power_net VDD_CPU
```

`PD_AON` is the always-on domain at the top level; `PD_CPU` is gated.

**Common always-on contents:**

For a typical mobile SoC:
- Wake-up controller (watching for IRQs from sensors, buttons, modem, RTC).
- PMU and power switches' control logic.
- Real-time clock with 32 kHz crystal.
- Tiny SRAM for boot loader / wake context.
- Some peripheral controllers (audio codec for "always listening" wake words).
- ~10K to 100K gates total.

**Power numbers:**

- Active state: 100 mW–10 W depending on workload.
- Deep sleep state: 10 µW–1 mW (mostly always-on).
- Ratio: typically 1000–10000x reduction from active to deep sleep.

**Interview insight:** A candidate who knows the always-on region exists, its purpose, and that it must use HVT cells to minimise leakage shows understanding of mobile SoC power architecture.

---

## Advanced

### Q7. How does power gating interact with SRAM blocks?

**Answer:**

SRAM has special considerations for power gating because:

1. **SRAM holds state intrinsically.** Every bit cell is a memory; powering it off loses the stored data.

2. **SRAM has specific voltage requirements.** Cells need a minimum voltage (V_min) to retain data — typically higher than logic V_min.

3. **SRAM has a different power profile.** Low dynamic power per cell; significant leakage due to billions of cells.

4. **Wake-up time matters more.** Re-loading data into SRAM after sleep takes time and power.

**Approaches:**

**1. Full power-off (state lost):**

Power off the SRAM block entirely. Data is lost. On wake-up, the block must be re-loaded from external storage. Used for caches and scratchpads where the data can be re-fetched.

- Saves 100% of leakage.
- Slow wake-up (re-loading takes time and bandwidth).
- Best for blocks idle for long periods.

**2. Retention voltage (drowsy mode):**

Reduce SRAM voltage to a "retention" level — high enough to preserve cell state but lower than the operating voltage. Cells become "drowsy" — they hold data but can't be read or written reliably.

- Saves significant leakage (leakage is exponential in V).
- Fast wake-up (just raise the voltage back to operating level).
- Data preserved.
- Used for caches that may be needed soon.

**3. Periodic refresh / source biasing:**

Apply a small voltage bias to the cells' source nodes, raising the effective Vt and reducing leakage without losing data.

**4. Hybrid: power-off some banks, drowsy others:**

Modern SoCs may split the SRAM into banks. Frequently-accessed banks stay drowsy; rarely-used banks power off entirely.

**Implementation challenges:**

1. **Two power rails per SRAM.** Operating VDD and retention VDD (or AON for periphery). The PMU switches between them.

2. **Periphery vs array.** The SRAM array (cells) and periphery (decoders, sense amps, IO) have different requirements. Periphery can often be powered off; only the array needs retention.

3. **Isolation at SRAM boundary.** The address, data, and control buses crossing into the gated SRAM need isolation.

4. **Wake-up sequencing.** Voltage must ramp up controllably to avoid disturbing stored cells.

**Cache-specific concerns:**

Last-level caches in CPUs and GPUs are huge — tens of megabytes. Their leakage is significant. Power management strategies:

1. **Way disabling:** Power off some ways of an associative cache. Maintains correctness (the cache simply has fewer ways) at the cost of higher miss rate.

2. **Drowsy caches:** Whole cache enters retention. Wake-up before accessing.

3. **Cache partitioning:** Some lines are "active" (full V), others are "drowsy" (retention V). Recently-accessed lines are active; old lines are drowsy.

4. **Compressed sleep:** Compress cache contents, store in a smaller buffer, power off the rest. Slow but maximum savings.

**Interview insight:** Knowing about drowsy SRAM and the array-vs-periphery distinction shows real memory power knowledge. Many candidates only think about cache as "logic that uses SRAM" without understanding the SRAM's own power management.

### Q8. What is "retention voltage" and how is it different from operating voltage?

**Answer:**

**Operating voltage** is the supply voltage at which a circuit works correctly — clocks switching, computation occurring, signals being captured.

**Retention voltage** (V_ret) is a lower voltage at which stored state is preserved but the circuit cannot perform new operations. Used for SRAM and retention flops to save power during sleep without losing data.

**Why two voltages:**

For SRAM cells, the main concerns are:
1. **Operating mode:** the cell must read and write reliably. This requires sufficient drive current, sense amplifier voltage, etc. Typical operating V: 0.7–1.0 V.
2. **Hold mode:** the cell just needs to hold its current value. The cross-coupled inverters must maintain their state without external interaction. Much lower voltage suffices: 0.3–0.5 V.

Reading or writing at V_ret would be unreliable (sense amps too noisy, write would not flip the cell). But just holding the value, V_ret is enough.

**Power savings:**

Leakage scales exponentially with V (sub-threshold leakage formula). Reducing V from 0.8 V to 0.4 V doesn't just halve leakage — it might reduce it by 5–10×. For an SRAM block consuming 100 mW of leakage at operating voltage, retention mode might drop it to 10–20 mW.

**Implementation:**

Two power rails or a switchable supply:

```
[Supply switch]
     ↓
   VDD
     ↓
[SRAM array]
```

The supply switch selects between operating VDD (1.0 V) and retention VDD (0.5 V). To enter retention:
1. Stop all accesses to the SRAM.
2. Drop the supply to retention voltage (slow ramp to avoid disturbing cells).
3. SRAM is now in retention.

To exit retention:
1. Raise the supply back to operating voltage.
2. Wait for stabilisation.
3. Resume accesses.

**Restrictions during retention:**

- **No access.** Reads or writes return garbage.
- **No clock.** Clock-related circuits don't work at V_ret.
- **No periphery.** Sense amps, decoders, etc. are also in low-voltage mode and unreliable.

**Process variation considerations:**

V_ret has a tighter window than operating voltage. Process variation causes some cells to require higher V_ret than others. The chip's V_ret must be set above the worst-case cell to ensure all cells retain — typically 100–200 mV margin above the nominal.

**Adaptive V_ret:**

Some advanced designs measure each die's V_ret characteristics at boot and use the minimum safe value for that specific die. Saves power on dies that are above the average.

**Comparison to power-off:**

| Property | Operating mode | Retention | Off |
|---|---|---|---|
| Voltage | 0.7–1.0 V | 0.3–0.5 V | 0 V |
| Leakage | Highest | Much lower | Zero |
| Data preserved | Yes | Yes | No |
| Read/write | Yes | No | No |
| Wake-up time | None | Microseconds | Milliseconds (re-load) |

**When to use:**

- **Operating mode:** when the block is being accessed.
- **Retention mode:** when idle but expected to be needed soon.
- **Off:** when idle for long periods and re-load is acceptable.

A typical mobile CPU uses all three at different times, transitioning between them based on idle duration prediction.

**Interview insight:** Knowing the retention voltage concept and that it's specifically for SRAM (and retention flops) shows real memory subsystem knowledge.

### Q9. Describe the area and complexity overhead of power gating.

**Answer:**

Power gating is not free. The overhead has several components.

**1. Power switches (5–10% of gated block area):**

The power switches are large transistors distributed throughout the block. Total switch area is typically 5–10% of the gated block's area. For a 10 mm² block, that's 0.5–1 mm² of switches.

The switch count and size are determined by:
- Peak current of the gated block.
- Acceptable IR drop (~5% of VDD).
- Required wake-up time (more switches = faster ramp).
- Layout constraints (one switch per N micrometers).

**2. Always-on cells (variable):**

Cells that must stay always-on inside the gated domain (retention shadow latches, wake-up logic, isolation cells) need their own power network and add area. For a moderately power-gated block, AON content might be 5–15% of the block's area.

**3. Isolation cells (boundary overhead):**

Each signal crossing the power domain boundary needs an isolation cell. The cell costs area and adds a delay to that signal's path. For a block with N boundary signals, isolation overhead is roughly N × (cell size).

**4. Retention flops (extra latch per retained flop):**

Every retention flop has a shadow latch. Compared to a normal flop, retention flops are ~30% larger. If 20% of flops are retention, total flop area increases by ~6%.

**5. Routing overhead:**

The gated power network must be routed separately from the always-on network. Two power grids in the same layout add routing congestion and may force larger blocks.

**6. Verification overhead:**

Power-aware simulation, power state tables, retention checks — significant additional verification effort.

**7. Sequencing overhead:**

The power management unit (PMU) and supporting logic add area in the always-on region.

**Total cost:**

For a typical power-gated block, the overhead is **15–25% of the block's total area**. This pays back when the block is in power-off state for long enough to save more leakage than the overhead consumes.

**Break-even analysis:**

For power gating to be worth it:
- Leakage savings during sleep > Overhead's continuous (always-on) power consumption + sleep entry/exit energy + dynamic power of the wake-up infrastructure.

For mobile SoCs in standby (most of the time), this is easily met — leakage savings dwarf overhead.

For datacenter chips running flat-out, power gating is harder to justify because the blocks are rarely off long enough to amortise the overhead.

**Conclusion:**

Power gating is a major investment in design complexity and area, paying back only for blocks with long idle periods. Use it selectively — gate the blocks that are clearly idle for long periods, leave the rest with simpler clock gating.

**Interview insight:** A candidate who quantifies the overhead and discusses break-even shows engineering judgement, not just textbook knowledge of power gating mechanics.

### Q10. How do you decide which blocks to power-gate and which to leave clock-gated?

**Answer:**

The decision depends on profile data and design constraints.

**Profile inputs:**

1. **Duty cycle.** What fraction of time is the block active? If <10%, power gating is worth investigating.

2. **Idle duration.** When idle, how long does it stay idle? If <100 µs, the wake-up overhead may exceed the savings.

3. **Leakage power.** What's the block's leakage when on? If low (<1 mW), gating may not be worth the overhead.

4. **Sleep entry/exit cost.** How much energy does each transition cost? Frequent short sleeps with high entry cost are net-negative.

5. **State preservation requirement.** If the block must remember a lot of state, retention is expensive. If it can re-initialise on wake-up, gating is cheaper.

**Decision matrix:**

| Profile | Recommendation |
|---|---|
| High duty cycle (>50%), short idle | Clock gating only |
| Low duty cycle (<10%), long idle (>1 ms) | Power gating |
| Medium duty cycle, medium idle | Clock gating + drowsy mode (for SRAM) |
| Long idle, large state | Power gating with retention |
| Long idle, no state to preserve | Power gating without retention |

**Examples:**

- **CPU cores in a mobile SoC:** Mostly idle, long idle periods. **Power gate** with retention (preserve register file).

- **Always-on monitor (touchscreen controller):** Continuously active. **Clock gate** internal flops, no power gate.

- **Video decoder:** Used during playback (long burst), idle between videos. **Power gate** with retention (so playback resumes quickly).

- **GPS accelerator:** Used briefly when navigating, idle most of the time. **Power gate** without retention (re-initialise from satellite data on wake).

- **Display controller:** Active when screen on, off when screen off. **Power gate**.

- **L1 cache of an active CPU:** Used continuously. **Drowsy mode** between accesses, full power during access.

- **L3 cache of a mostly-idle CPU:** Long idle periods. **Power gate** with periodic refresh, or full **off** with re-population on wake.

**Risk considerations:**

1. **Verification effort.** Each power-gated block adds verification effort. Don't gate unless the savings justify it.

2. **Wake-up latency.** A user-facing block (display) cannot have multi-millisecond wake-up. Power gating may be inappropriate.

3. **Bug surface.** Power gating sequences are a frequent source of silicon bugs. More gating means more chances for bugs.

**The 80/20 rule:**

A few large blocks (CPU cores, GPU, large accelerators) usually account for most of the leakage savings opportunity. Power-gate those and ignore small blocks where the overhead exceeds the benefit.

**Modern numbers:**

A typical mobile SoC has 10–30 power domains, mostly large compute blocks. Smaller peripherals are clock-gated only. Very small "always-on" peripherals (RTC, wake controller) are never gated.

**Interview insight:** A candidate who reasons about both savings and overhead — and uses profile data to drive the decision — shows mature low-power engineering judgement.
