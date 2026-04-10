# Static Checks and Signoff — Interview Questions

**Subject:** Low Power Design
**Topic:** UPF Static Checks, Retention Coverage, IR Drop, Signoff
**Difficulty tiers:** Fundamentals / Intermediate / Advanced

---

## Fundamentals

### Q1. What is "static low-power signoff" and what does it verify?

**Answer:**

**Static low-power signoff** is the set of analyses run on the gate-level netlist to verify that the power architecture is correctly implemented before tape-out. It's "static" because it doesn't require simulation — it's structural analysis of the netlist.

**What it verifies:**

1. **Every power-domain crossing has appropriate isolation cells.**

2. **Every voltage difference at boundaries has level shifters.**

3. **Every retention flop has the correct save/restore wiring.**

4. **All always-on cells are connected to AON supplies.**

5. **No gated cells are inadvertently always-on (or vice versa).**

6. **The power switches are present and correctly distributed.**

7. **The power state table is consistent and reachable.**

8. **The supply network reaches every cell that needs it.**

**Why static checks are essential:**

Simulation can miss bugs because they require specific stimuli to manifest. Static checks examine every cell, every signal, every connection — catching structural problems regardless of stimuli.

For a chip with billions of transistors, you can't simulate every scenario, but you can statically verify every cell.

**Tools:**

- **Synopsys VC LP** (formerly MV-RC): the de facto standard for static UPF checking.
- **Cadence Conformal LP**: the Cadence equivalent.
- **Mentor Questa LP-CDC**: the Mentor offering.

These tools read the netlist and UPF, run hundreds of structural rules, and report violations.

**Output:**

A report with violations, classified by severity:

```
ERROR: ISO_MISSING_GATED_OUT - 12 occurrences
  cpu/gpu_request -> always_on/req_handler
  cpu/data_out[0..7] -> top/bus
  ...

WARNING: AON_SUPPLY_MISSING - 3 occurrences
  cpu/wake_logic/buffer1
  ...

INFO: RETENTION_VERIFIED - 248 flops
  cpu/regfile/reg[0..255]
```

The team must fix every error before tape-out. Warnings are case-by-case.

**When run:**

- After each major synthesis run.
- After each ECO (Engineering Change Order).
- Final time before signoff.

**Comparison to dynamic verification:**

| Aspect | Static checks | PA simulation |
|---|---|---|
| Speed | Fast (minutes) | Slow (hours) |
| Coverage | Comprehensive structurally | Limited by stimuli |
| What it catches | Structural bugs | Dynamic bugs |
| Run frequency | After every netlist change | Periodically |

Both are needed. Neither alone is sufficient.

**Interview insight:** A candidate who knows the major static check tools (VC LP, Conformal LP) and can list the major check categories shows real signoff experience.

### Q2. What is the most important static check, and why?

**Answer:**

The single most important static check is verifying that **every signal crossing a power domain boundary has appropriate isolation**.

**Why this is critical:**

A missing isolation is one of the easiest bugs to introduce and hardest to debug:

- **Easy to miss:** the designer adds a signal between blocks without thinking about power gating.
- **Catastrophic:** when the gated domain powers off, X (in simulation) or floating values (in silicon) propagate to the always-on logic.
- **Silent:** the bug may not manifest until a specific power state is exercised — possibly in the field, weeks after deployment.

**The check:**

For every signal in the netlist:
1. Identify its driver and its receiver.
2. Determine the power domain of each.
3. If they're in different domains:
   - Check if the source can be powered off while the receiver is on.
   - If yes, check that there's an isolation cell on the path.
   - If no isolation, flag as error.

**Why simulation alone isn't enough:**

To catch a missing isolation in simulation, you need a test that:
1. Exercises the power-down of the source domain.
2. Has the receiver actually use the corrupted signal.

If your tests don't happen to do this, the bug slips through. Static checking finds it regardless.

**Variations:**

- **Missing isolation on output:** the most common. Output of gated domain to AON, with no isolation.
- **Wrong isolation polarity:** isolation present but clamps to wrong value.
- **Isolation cell not powered:** the isolation cell itself is in the gated domain (so it loses power).
- **Isolation enable signal wrong:** isolation control is misconnected.

The static checker catches all of these.

**Other top static checks:**

After isolation, the next most important checks are:

1. **Always-on cell power.** Is every AON cell connected to an AON supply?

2. **Retention flop wiring.** Are save/restore signals correctly connected?

3. **Level shifter completeness.** Is there a level shifter at every voltage boundary?

4. **Supply network connectivity.** Does every cell have its required supplies?

These all share the property: structural problems that simulation may not exercise but that cause silicon failures.

**Interview insight:** A candidate who identifies isolation completeness as the top check shows they understand why signal-level boundary correctness is critical.

### Q3. What is "IR drop" and why is it part of low-power signoff?

**Answer:**

**IR drop** is the voltage drop across the resistance of the power network. The supply voltage at the chip's pins is the nominal voltage (e.g., 1.0 V), but by the time it reaches a cell deep in the chip, it may be slightly lower (e.g., 0.95 V) due to the resistance of the wires carrying current to that cell.

**Why it matters:**

If IR drop is too large, the local voltage at a cell drops below what's needed for reliable operation:
- Setup timing fails (cells are slower at lower voltage).
- Data corruption is possible.
- In extreme cases, logic levels are too low to switch.

The chip may work most of the time but fail intermittently when current draw spikes.

**Magnitude:**

A well-designed power network has < 5% IR drop. For 1.0 V supply, that's < 50 mV drop at the worst cell.

A poorly-designed power network can have 10–15% IR drop, which is dangerous.

**Static IR drop:**

The simpler analysis: assume average current draw and compute the voltage drop based on Ohm's law (V = IR) for the power network.

Tools: PrimeRail, Voltus, RedHawk-SC.

```bash
voltus
> read_netlist top.v
> read_supply_network top.sgrid
> set_average_current cpu 1.5A  # average current per block
> analyze_static_ir_drop
> report_violations
```

This produces a heat map showing where the worst drops are.

**Dynamic IR drop:**

The more detailed analysis: simulate the actual switching activity and compute the instantaneous current draw. The peak draws are much higher than the average — up to 3× for typical designs.

Dynamic IR drop is the worst-case the chip will see in operation. It's what determines whether the design will work reliably.

Tools: same (PrimeRail, Voltus, RedHawk) with dynamic mode.

**Inputs:**

- Gate-level netlist with parasitic extraction.
- Detailed power network description (metal layers, vias, widths).
- Switching activity (SAIF or VCD from simulation).
- Capacitance and resistance models for the wires.

**Output:**

- Per-cell voltage map: how much voltage each cell sees during peak current.
- Hotspots: regions with worst IR drop.
- Path analysis: which paths through the power network have the highest resistance.

**Mitigations:**

If IR drop violations are found:

1. **Wider power straps.** Add more metal to the power grid.
2. **More vias.** Provide more current paths between metal layers.
3. **Decoupling capacitors.** Smooth out current spikes.
4. **Spread the activity.** Layout high-activity blocks farther apart so they don't all draw from the same area.
5. **Lower-resistance metal layers.** Use wider tracks on the top metal layers (most conductive).

**IR drop and DVFS:**

DVFS makes IR drop worse: at low voltage, the same IR drop is a larger percentage of the supply. A 50 mV drop is 5% at 1.0 V but 7% at 0.7 V.

Designs that operate at low voltage need especially careful power network analysis.

**Interview insight:** A candidate who knows IR drop is a separate signoff step (not just functional verification) shows real silicon-level low-power knowledge.

---

## Intermediate

### Q4. What is "EM (Electromigration)" and how does it interact with power network design?

**Answer:**

**Electromigration (EM)** is the gradual movement of metal atoms in a wire due to the momentum transfer from flowing electrons. Over time, this causes:

- **Voids** (gaps in the wire) — increased resistance, eventually open circuit.
- **Hillocks** (bulges) — short circuits to adjacent wires.

EM is a long-term reliability problem. A wire passing too much current will eventually fail — measured in months or years.

**Why it matters for low-power design:**

EM constrains how much current you can put through a power network wire. The wire must be wide enough to handle the peak current without exceeding its EM limit.

For high-current paths (power, ground, clock distribution), this is a major constraint:
- More current → wider wires → more area on metal layers.
- Wider wires take up routing resources, complicating the layout.

**EM rules:**

The foundry provides EM rules: the maximum allowable current density for each metal layer at each operating temperature. Typical limits:

- ~1 mA per micrometer of wire width (varies by node and metal layer).
- Higher temperature → tighter limit (electromigration is faster at higher T).

**Calculating required wire width:**

For a power strap carrying I amps to a region:

```
Required width = I / (current_density_limit)
```

If a strap needs to carry 100 mA and the limit is 1 mA/µm, the strap must be 100 µm wide. For dense regions, this becomes a serious area cost.

**Power network design implications:**

1. **Wider straps for high-current regions.** Around power-hungry blocks (CPU, GPU), the power straps must be wider.

2. **More straps in parallel.** Multiple straps share the current; each can be narrower.

3. **Top-metal preference.** Top metal layers are usually thicker (more EM headroom). Power distribution uses top metals heavily.

4. **Vias matter.** EM also affects vias. A current path that bottlenecks through a few vias can fail at the vias before the wires.

**Tools for EM analysis:**

The same tools as for IR drop (Voltus, PrimeRail, RedHawk) can analyse EM. They compute the current density along each wire and report violations.

**Trade-offs with low-power techniques:**

1. **DVFS:** Lower voltage means higher current at the same power. Total current goes up, EM gets worse.

2. **Power gating:** Quiescent EM is zero (no current), so gated blocks help longevity. But the wake-up current spikes can stress the power network.

3. **Sleep / active cycling:** Frequent transitions concentrate stress at certain wires.

**Signoff:**

EM signoff is part of physical verification. The chip must pass EM rules before tape-out, with margin for the worst-case operating conditions.

**Interview insight:** Knowing that EM is a constraint on power network design — and that wider wires are needed at high current — shows understanding of physical-level low-power constraints.

### Q5. What is "retention coverage" and how is it measured?

**Answer:**

**Retention coverage** is a metric for how thoroughly the verification has exercised the design's retention strategies — both saving state before sleep and restoring it after wake.

**What it measures:**

For each retention strategy in UPF, the metric tracks:

1. **Save coverage:** Has the save signal been asserted while the strategy was active? Did it actually capture state?

2. **Restore coverage:** Has the restore signal been asserted? Was the saved state correctly restored?

3. **Verification coverage:** Was the restored state actually checked against the saved state? (i.e., did we verify the retention worked?)

**Why it's important:**

Retention is one of the easiest things to get wrong in low-power design. A flop tagged for retention may:

- Not actually save (timing bug).
- Save but not restore (control bug).
- Save and restore but get the wrong value (data path bug).

These bugs only manifest if the verification explicitly tests the save-sleep-restore cycle. Without retention coverage tracking, you can't be sure you've tested it.

**Measuring retention coverage:**

The verification environment instruments the testbench to track retention events:

```systemverilog
covergroup retention_cg @(posedge save_signal);
    coverpoint state {
        bins active = {ACTIVE};
        bins saving = {SAVING};
        bins saved  = {SAVED};
    }
endgroup

covergroup retention_restore_cg @(posedge restore_signal);
    coverpoint state {
        bins waking   = {WAKING};
        bins restored = {RESTORED};
    }
endgroup
```

Each retention strategy has its own covergroup. After a regression run, the report shows:

```
Retention Coverage Report:
  Strategy reten_pdgpu: save=100% restore=100% verified=85%
  Strategy reten_pdcpu: save=100% restore=100% verified=100%
  Strategy reten_pdaudio: save=50% restore=50% verified=0%   ← INCOMPLETE
```

The audio retention isn't well-tested. Add tests that exercise it.

**Verification (the third part):**

Just exercising save and restore isn't enough — you must verify the retained values are correct. Typical pattern:

```systemverilog
// Setup
write_register(addr, expected_value);

// Sleep
trigger_sleep();
wait_for_state(SLEEP);

// Wake
trigger_wake();
wait_for_state(ACTIVE);

// Verify
read_register(addr, actual_value);
assert (actual_value == expected_value)
    else $error("Retention failed: expected %h got %h", expected_value, actual_value);
```

This sequence guarantees retention is actually working, not just that save and restore signals toggle.

**Coverage targets:**

Closure typically requires:

- 100% save coverage for every retention strategy.
- 100% restore coverage for every retention strategy.
- 100% verified coverage (every save-restore cycle has been checked).

Anything below 100% indicates a verification gap and a risk of silicon bug.

**Interview insight:** A candidate who knows about the three levels (save coverage, restore coverage, verified coverage) shows they've actually closed retention coverage on a real project.

### Q6. What is "MMMC" and why is it essential for low-power signoff?

**Answer:**

**MMMC (Multi-Mode Multi-Corner)** analysis evaluates a design at multiple operating modes and process/voltage/temperature corners simultaneously. It's the standard methodology for timing and power signoff.

**Multiple modes:**

A modern chip has many operating modes:

- **Functional mode:** the normal use case.
- **Test mode (scan):** during DFT testing.
- **Boot mode:** during initial power-on.
- **Calibration mode:** for trimming and tuning.
- **Debug mode:** with special debug logic enabled.
- **Each power state:** the chip behaves differently in each.

Each mode has different timing constraints (some paths are active in some modes only) and different power profiles.

**Multiple corners:**

For each mode, the chip must work across:

- **Process:** SS (slow), TT (typical), FF (fast).
- **Voltage:** the supply voltage range, possibly multiple voltages per domain.
- **Temperature:** -40°C to 125°C (or commercial 0–85°C).

A design with 3 process corners × 3 voltages × 3 temperatures × 5 modes = 135 distinct corner-mode combinations.

**Why MMMC is essential:**

You can't pick one corner and call it done. The worst case for setup timing is different from the worst case for hold timing, which is different from the worst case for power, which is different from the worst case for IR drop.

MMMC ensures the design works at every relevant combination.

**Common corners for power signoff:**

1. **TT_typ (typical):** baseline power numbers for datasheet.
2. **FF_hot:** worst-case power and IR drop (highest currents).
3. **SS_cold:** lowest leakage (best case for sleep states).
4. **Each functional mode:** active, idle, sleep, deep sleep.

**Tool support:**

Modern signoff tools (PrimeTime, Tempus, Voltus) handle MMMC natively. You define the corner-mode combinations once; the tool runs analysis at all of them and produces a unified report.

```tcl
# Define modes
create_mode functional
create_mode scan_test

# Define corners
create_corner TT_typ -voltage 0.85 -temperature 25 -library lib_tt
create_corner FF_hot -voltage 0.95 -temperature 110 -library lib_ff
create_corner SS_cold -voltage 0.75 -temperature -40 -library lib_ss

# Define analysis pairs
create_scenario func_TT -mode functional -corner TT_typ
create_scenario func_FF -mode functional -corner FF_hot
create_scenario scan_TT -mode scan_test -corner TT_typ

# Run analysis
update_timing
report_power -scenario func_FF
```

**Output:**

For each scenario:

- Timing slack reports.
- Power per category (active, idle, etc.).
- IR drop maps.
- EM violations.

The team must close all violations across all scenarios before tape-out.

**Trade-off:**

MMMC analysis takes time — running the same analysis many times. A single-corner run might take an hour; a 50-scenario MMMC run takes a day or more.

To manage this:

- Run a small MMMC subset for daily regressions (coarse coverage).
- Run full MMMC weekly or before milestones.
- Prioritise the corners most likely to violate (FF_hot for setup, SS_cold for hold).

**Interview insight:** A candidate who can describe MMMC and name the relevant corners for power signoff shows real signoff methodology.

---

## Advanced

### Q7. What is "voltage drop budgeting" and how is it managed across the chip?

**Answer:**

**Voltage drop budgeting** is the practice of setting a target IR drop for each region of the chip and ensuring the implementation meets it.

**Why budgeting:**

IR drop is a "shared resource" — all blocks contribute to the current draw, all blocks see the resulting voltage. A naive approach (each block does whatever it wants) leads to one block's high current dragging down the supply for everyone.

A budget says: "This block can draw up to X amps and tolerate up to Y mV drop on its supply." Everyone designs to their budget, and the total stays within tolerance.

**Budgeting process:**

**1. Set the chip-level target.**

Total IR drop tolerance is typically 5% of VDD. For 1.0 V, that's 50 mV.

**2. Allocate per-region budgets.**

Divide the chip into regions (typically per-block or per-power-domain). Allocate a portion of the total budget to each:

- CPU: 30 mV (high current, high importance).
- GPU: 25 mV.
- Memory subsystem: 20 mV.
- I/O: 15 mV.

The total exceeds the chip's 50 mV because not all blocks draw peak current simultaneously. Statistical aggregation accounts for this.

**3. Allocate per-cell budgets within each region.**

The block designer further divides their budget. Critical timing paths get a tighter budget (less voltage variation); non-critical get more.

**4. Verify at each level.**

- Block-level IR analysis ensures the block stays within its budget.
- Top-level analysis ensures the total of all blocks stays within the chip budget.

**Tools:**

Voltus, RedHawk, PrimeRail support hierarchical IR analysis. You can analyse individual blocks and then combine them.

**Iterations:**

Initial implementation rarely meets budget. The budget process is iterative:

1. Implement the design.
2. Run IR analysis.
3. Find violations.
4. Fix (wider straps, more decoupling).
5. Repeat until clean.

For a difficult design, this can take weeks of iteration.

**Trade-offs:**

Tighter budgets cost more area (wider power network). Looser budgets risk silicon failure. The right balance depends on the design's sensitivity to voltage drop.

For high-performance chips with tight timing margins, tighter IR budgets are essential — even small voltage drops can cause timing failures.

**Per-domain considerations:**

Different power domains have different budgets:

- **High-performance CPU domain:** tight budget, heavy power network.
- **Low-power efficiency core:** looser budget acceptable.
- **Always-on:** very tight budget (any drop affects always-on functionality).

UPF describes the domains; the budget is a separate spec that goes alongside.

**Interview insight:** A candidate who can describe IR budgeting as a hierarchical, iterative process shows real chip-level signoff experience.

### Q8. Describe the relationship between low-power features and chip thermal design.

**Answer:**

Low-power techniques and thermal design are tightly coupled. A chip's thermal envelope (how much heat it can dissipate) constrains its power budget; the power budget shapes which low-power techniques are necessary.

**Thermal envelope:**

The maximum power a chip can sustain is determined by:

- **Package thermal resistance.** How much temperature rise per watt.
- **Cooling system.** Heat sink, fan, ambient temperature.
- **Maximum junction temperature.** Typically 100°C for consumer, 105°C for automotive, 125°C for enterprise.

Example: a chip with 1°C/W thermal resistance and 25°C ambient can sustain (100 - 25)/1 = 75 W before hitting Tj_max.

**Thermal design power (TDP):**

The "TDP" listed for a CPU is the chip's nominal sustained power. It's not the absolute peak; chips can briefly exceed TDP using thermal capacitance, then throttle.

For a typical desktop CPU: TDP = 65-125 W. Mobile: 5-30 W. Phone SoC: ~5 W.

**Low-power techniques as thermal management:**

**1. DVFS as thermal control:**

When the chip overheats, drop V and f. Power decreases roughly cubically. The chip cools.

This is the basis of thermal throttling. Modern chips have closed-loop control: thermal sensors report temperature, the firmware adjusts DVFS to keep temperature in range.

**2. Power gating to clear heat:**

Powering off unused blocks reduces total dissipation, lowering temperature. Especially effective for blocks that don't need to be on continuously.

**3. Dynamic load balancing:**

Spreading work across cores avoids hot spots. A single core running flat-out becomes a hot spot; spreading the same total work across two cores keeps each cooler.

**4. Race-to-idle:**

For bursty workloads, finishing quickly and then sleeping reduces total energy and lets the chip cool. May briefly exceed steady-state TDP but average is lower.

**Thermal hot spots:**

Even within a chip's overall power envelope, local hot spots can fail. A small block running flat-out concentrates power in a small area, raising local junction temperature beyond what the chip-level thermal model predicts.

**Mitigation:**

- **Spread layout:** put high-power blocks far apart.
- **Thermal sensors near hot spots:** monitor closely.
- **Per-block DVFS:** throttle the hot block specifically.
- **Heat spreading:** thermal vias and metal layers carry heat to the package.

**Thermal verification:**

Tools (Voltus-EC, RedHawk-CTA) perform thermal analysis:

1. Take the power map (per-cell power dissipation).
2. Apply thermal resistance models.
3. Compute the temperature distribution across the die.

Hot spots are identified and flagged.

**Modern challenge:**

3D stacking (chiplets, HBM-on-package) makes thermal management much harder — heat from upper dies must flow through lower dies to the heat sink. Lower dies see hot neighbours above them.

**Interview insight:** A candidate who connects DVFS to thermal control and mentions per-block thermal management shows system-level low-power thinking, not just circuit-level techniques.

### Q9. How do you sign off a chip with multiple voltage domains for power and timing simultaneously?

**Answer:**

A multi-voltage chip's signoff is significantly more complex than a single-voltage one because each domain interacts with its neighbours, and power and timing are coupled through voltage.

**The challenges:**

1. **Many corners.** Each voltage domain has multiple operating voltages; combinations multiply.

2. **Cross-domain timing.** Signals crossing voltage domains have timing that depends on both voltages.

3. **Level shifters.** Add their own delay and power, must be modeled.

4. **Per-domain power.** Each domain's power depends on its own voltage and activity.

5. **PST states.** Each power state combination must be verified separately.

**Signoff matrix:**

For a chip with 3 voltage domains, each having 3 voltages, plus 3 process corners and 3 temperatures:

3³ × 3 × 3 = 243 voltage combinations × process × temperature = many scenarios.

Realistically, you don't run all 243. You select the key ones:

- All worst-case (lowest voltage on each domain) at SS_cold for setup.
- All worst-case at FF_hot for power.
- Each "interesting" voltage combination from the PST.

Maybe 15–30 scenarios in total.

**Cross-domain timing analysis:**

For a signal driven from PD_A (at VA) to PD_B (at VB), the timing path includes:

- Source flop in PD_A — timing characterised at VA.
- Combinational logic in PD_A — at VA.
- Level shifter at the boundary — characterised at both VA and VB.
- Combinational logic in PD_B — at VB.
- Receiver flop in PD_B — at VB.

Timing tools handle this by reading library characterisations at multiple voltages and using the appropriate one for each cell.

```tcl
# Tell the tool which voltage applies where
set_operating_condition -voltage VA -domain PD_A
set_operating_condition -voltage VB -domain PD_B

# Run timing analysis — tool uses VA for PD_A cells, VB for PD_B cells
update_timing
report_timing -from PD_A -to PD_B
```

**Power signoff per scenario:**

For each PST state, run power analysis with the corresponding voltages:

```tcl
# State ACTIVE: all domains on
foreach domain {PD_CPU PD_GPU PD_AUDIO} {
    set_operating_condition -voltage 0.85 -domain $domain
}
report_power > active.rpt

# State CPU_HEAVY: CPU at high V, others at low
set_operating_condition -voltage 0.95 -domain PD_CPU
set_operating_condition -voltage 0.7 -domain PD_GPU
set_operating_condition -voltage 0.7 -domain PD_AUDIO
report_power > cpu_heavy.rpt

# Continue for all PST states...
```

**Total signoff effort:**

For a multi-voltage SoC, signoff typically takes:

- **Days of CPU time** for each MMMC pass.
- **Weeks** for the full signoff iteration cycle (run, find issues, fix, re-run).
- **Specialist effort** to interpret results and prioritise fixes.

This is a major project activity.

**Tools:**

- **PrimeTime PX:** the standard for multi-voltage power signoff.
- **Voltus, Tempus:** Cadence equivalents.
- **VC LP:** for static structural checks.
- **RedHawk-SC:** for IR/EM/thermal.

All support multi-voltage and MMMC.

**Common issues:**

1. **Library cell missing for a corner.** No characterisation exists for some voltage. Tool fails or uses approximation.

2. **Level shifter missing.** Static checks catch most, but boundaries with subtle voltage differences may slip through.

3. **Power state not in PST.** Tests use a state that wasn't declared. Confusion in interpretation.

4. **Voltage budget exceeded.** Total power across all domains exceeds the package limit.

These are managed through iteration with the design team.

**Interview insight:** A candidate who can describe both the cross-domain timing challenges and the per-state power signoff shows full multi-voltage signoff experience.

### Q10. What is "tape-out signoff" and what is the typical low-power signoff checklist?

**Answer:**

**Tape-out signoff** is the final formal review before sending the chip design to the foundry for manufacturing. The team verifies that all the criteria for shipping have been met. Low-power signoff is one part of this.

**The typical low-power signoff checklist:**

**Functional verification:**

- [ ] Power-aware simulation passes 100% of regression tests.
- [ ] LP coverage closure: 100% on PST states, transitions, isolation, retention.
- [ ] No unresolved X-propagation errors.
- [ ] Power-up and power-down sequences verified.
- [ ] Wake-up paths tested for all wake sources.

**Static checks:**

- [ ] VC LP (or equivalent) reports no errors.
- [ ] All warnings reviewed and accepted or fixed.
- [ ] Every isolation strategy verified by static checks.
- [ ] Every retention strategy verified.
- [ ] Always-on cells correctly connected to AON supplies.
- [ ] No domain crossings without proper level shifters.

**Power analysis:**

- [ ] Power budget met at all PST states.
- [ ] Per-domain power within budget.
- [ ] Worst-case (FF_hot) power within thermal envelope.
- [ ] Idle and sleep state power within targets.
- [ ] Standby power meets battery life requirements.

**IR drop:**

- [ ] Static IR drop within limits at all corners.
- [ ] Dynamic IR drop within limits under peak workload.
- [ ] No hot spots exceeding local IR limits.
- [ ] Power network verified for all power states.

**Electromigration:**

- [ ] EM rules satisfied for all power straps.
- [ ] Via current densities within limits.
- [ ] Long-term reliability (10 year lifetime) verified.

**Thermal:**

- [ ] Junction temperature within limits at peak power.
- [ ] No thermal hot spots exceeding local limits.
- [ ] Thermal sensors functional for runtime monitoring.
- [ ] Throttling mechanisms verified.

**Documentation:**

- [ ] Power state diagram documented.
- [ ] PMU programming guide written.
- [ ] Power management driver verified against hardware.
- [ ] Datasheet power specs match measured values.

**ECO verification:**

- [ ] Any late ECOs re-verified with the full LP signoff.
- [ ] Regression tests rerun after ECOs.

**Sign-off review meeting:**

The team presents the results to a panel including:

- Design lead (sponsors the tape-out).
- Verification lead (vouches for verification completeness).
- Physical design lead (vouches for layout signoff).
- Power lead (vouches for power signoff).
- Reliability engineering (vouches for EM/aging).
- Project manager (controls the schedule).

Each item on the checklist is reviewed. Any open issues must be resolved or formally accepted as risks.

**Tape-out approval:**

Once all checklist items are met, the team formally approves tape-out. The design is sent to the foundry. The first silicon arrives 2-3 months later.

**Why this matters:**

A bug found at tape-out signoff is expensive to fix (delay the project) but recoverable. A bug found in silicon is catastrophic — potentially requiring a re-spin at $1M+ cost and 3+ months delay.

The signoff process is the last chance to catch problems. It must be thorough.

**Interview insight:** A candidate who can describe a real signoff checklist and the formal review process shows project leadership in addition to technical knowledge. Tape-out signoff is where engineering rigour meets business reality.
