# UPF Advanced — Interview Questions

**Subject:** Low Power Design
**Topic:** Retention, Multi-Voltage Corners, Hierarchical UPF
**Difficulty tiers:** Fundamentals / Intermediate / Advanced

---

## Fundamentals

### Q1. How is retention specified in UPF?

**Answer:**

Retention is specified per-element (which flops have shadow latches) and per-strategy (how the save/restore is sequenced).

**Basic retention strategy:**

```tcl
set_retention reten_pdgpu \
    -domain PD_GPU \
    -retention_power_net VDD_AON \
    -save_signal {save_n}

set_retention_elements -elements {top.gpu/regfile/*} \
    -applies_to all
```

This says:
- Strategy `reten_pdgpu` applies to PD_GPU.
- Shadow latches are powered by VDD_AON (the always-on supply).
- The save/restore is controlled by `save_n` (active-low).
- Specific elements (the GPU register file) use this retention.

**Save/restore signals:**

- **Save signal:** asserted before the domain powers down. The shadow latch captures the current value of the main flop.
- **Restore signal:** asserted after the domain powers up. The main flop receives its value from the shadow latch.

Many implementations use a single signal for both:

```tcl
set_retention reten_pdgpu \
    -domain PD_GPU \
    -retention_power_net VDD_AON \
    -save_signal {ret_n} \
    -restore_signal {ret_n}
```

The signal's assertion saves; deassertion restores.

**Per-element selection:**

You can specify exactly which flops are retention flops:

```tcl
# All flops in the regfile
set_retention_elements -elements {top.gpu/regfile/*}

# Specific named flops
set_retention_elements -elements {
    top.gpu/state_reg
    top.gpu/config_reg
}

# Exclude certain flops
set_retention_elements -elements {top.gpu/*} -exclude {top.gpu/scratch/*}
```

This lets you minimise retention overhead by only retaining what you actually need.

**Synthesis insertion:**

The synthesis tool sees the retention strategy and:

1. Replaces normal flops with retention flop variants (from the library).
2. Routes the save/restore signals from the always-on controller.
3. Connects the shadow latches to the always-on supply.
4. Verifies that the resulting netlist is consistent.

**Power-aware verification:**

Power-aware simulation models retention:

1. When the domain powers off, retention flops keep their value; non-retention flops go to X.
2. When the domain powers on, retention flops have their saved values; non-retention flops are still X (need reset).
3. The save signal causes the shadow latch to capture; mistiming causes wrong values.

Bugs are caught when the test exercises a sleep transition and notices the retained values are wrong (the shadow latch wasn't properly captured before power-off).

### Q2. Why use multiple operating voltages on the same chip?

**Answer:**

Different blocks have different performance and power requirements. Running them all at the same voltage wastes power on the slower blocks.

**Example breakdown for a mobile SoC:**

| Block | Required performance | Optimal voltage |
|---|---|---|
| GPU (during gaming) | High | 0.9 V |
| CPU (high-perf core) | High | 0.85 V |
| CPU (efficiency core) | Medium | 0.7 V |
| Audio codec | Low | 0.7 V |
| Display controller | Medium | 0.75 V |
| Always-on (RTC, wake) | Very low | 0.65 V |

A single-voltage design would force everything to the GPU's 0.9 V — the audio codec at 0.9 V wastes ~80% of its dynamic power compared to 0.7 V.

A multi-voltage design gives each block its own supply, optimised for its needs.

**Power savings:**

For a typical mobile SoC, multi-voltage saves **20–40%** of total dynamic power compared to single-voltage. This translates directly to battery life.

**Cost:**

1. **More voltage regulators.** Each domain needs its own regulator (or shared with similar domains).

2. **Level shifters at boundaries.** Signals crossing voltage domains need cells.

3. **More complex power distribution.** Separate power grids per voltage.

4. **Verification complexity.** Each combination of voltages must be verified.

5. **Power management complexity.** The PMU must coordinate transitions across domains.

**Modern SoC complexity:**

A high-end mobile SoC may have 10–30 voltage domains. Datacentre chips can have more. Each is separately controlled by the PMU.

**Voltage island design:**

The general technique is called **voltage island design** or **multi-voltage design (MV)**. Each "island" is a power domain at a specific voltage. UPF describes the islands; physical design implements them.

**Standard cell libraries:**

Each voltage domain uses standard cells characterised at that voltage. Modern libraries provide cells characterised at multiple voltages (e.g., 0.7 V, 0.8 V, 0.9 V, 1.0 V) so synthesis can pick the right characterisation per island.

**UPF support:**

```tcl
create_supply_net VDD_GPU -domain PD_GPU
add_port_state VDD_GPU -state {ON 0.9}

create_supply_net VDD_AUDIO -domain PD_AUDIO
add_port_state VDD_AUDIO -state {ON 0.7}
```

Each supply has its own voltage. UPF tells tools the actual voltage so they can select correct cells, calculate correct power, and place level shifters at boundaries.

**Interview insight:** A candidate who knows that multi-voltage is standard in modern SoCs and can name the trade-offs (level shifters, complexity, savings) shows real low-power architecture understanding.

### Q3. What is "hierarchical UPF" and why is it used?

**Answer:**

**Hierarchical UPF** is the practice of describing power intent at multiple levels of the design hierarchy: each block has its own UPF, and the top level composes them.

**Why hierarchical:**

Modern designs are large and use many IP blocks. Each block:

- May be designed by a separate team or vendor.
- Has its own internal power architecture.
- Should be reusable across multiple chips.

If everything were specified in one giant top-level UPF file, it would be:
- Hard to maintain.
- Hard to reuse.
- Hard to verify in isolation.

Hierarchical UPF solves this by letting each block's UPF be self-contained and the top-level only needs to handle integration.

**Example structure:**

```
top.upf            # top-level integration
├── cpu.upf        # CPU subsystem
│   ├── core_0.upf
│   └── core_1.upf
├── gpu.upf
└── memory.upf
```

Each UPF file is owned by the team responsible for that block.

**Loading hierarchically:**

```tcl
# top.upf
load_upf cpu.upf -scope top.cpu
load_upf gpu.upf -scope top.gpu
load_upf memory.upf -scope top.mem

# Top-level glue
create_supply_net VDD_TOP -domain PD_TOP
# ... etc
```

Each `load_upf` is scoped to a specific instance. The block's UPF objects (power domains, isolation strategies) are local to that instance.

**Block-level verification:**

Each block can be verified in isolation:

```tcl
# Verify CPU block alone
load_upf cpu.upf
power_check_block cpu
```

This lets each team verify their block before integration. Top-level verification only catches integration bugs.

**Boundary specification:**

The block's UPF declares what its inputs and outputs need (voltages, isolation, retention). The top-level UPF connects these to the actual top-level supplies and signals.

**Common issues:**

1. **Boundary mismatches.** Block expects input at 0.85 V, top connects 1.0 V. Caught at integration verification.

2. **Missing level shifters at boundaries.** The block's UPF doesn't know what's outside; the top-level must add the level shifters.

3. **Naming conflicts.** Two blocks both named their power domain "PD_CORE" — scoping resolves this but errors are easy to make.

**Why this matters for IP reuse:**

An IP vendor can ship UPF as part of the IP package. The integrator just `load_upf`s it and connects. The block's internal power architecture is hidden but enforced.

This is essential for the IP-based design model that dominates modern SoCs.

**Interview insight:** A candidate who understands hierarchical UPF and can describe the IP integration story shows real exposure to modern SoC design flows.

---

## Intermediate

### Q4. How does UPF handle multi-voltage / multi-corner verification?

**Answer:**

A chip with multiple voltage domains has many corners to verify: each combination of (process, voltage, temperature) for each supply. UPF tools handle this systematically.

**The corner space:**

For a chip with 3 voltage domains, each having 3 voltages (high, nominal, low), and 3 process corners and 3 temperature corners:

3 × 3 × 3 × 3 × 3 = 243 distinct corners.

You can't simulate all of them. UPF helps select a meaningful subset.

**Power state vs corner:**

A **power state** is a UPF concept: a valid combination of supply states (ON/LOW/OFF). It's logical.

A **corner** is a PVT condition: actual numerical values for V, P, T.

A power state can be evaluated at multiple corners (e.g., the ACTIVE state at FF_hot, TT_typ, SS_cold).

**Corner library files:**

Each cell library is characterised at multiple corners. The `.lib` files have a name encoding the corner:

```
my_lib_0p9v_25c_tt.lib   # 0.9 V, 25°C, typical-typical
my_lib_0p7v_125c_ff.lib  # 0.7 V, 125°C, fast-fast
my_lib_0p9v_-40c_ss.lib  # 0.9 V, -40°C, slow-slow
```

The synthesis or signoff tool uses the appropriate file for each domain at each corner.

**MMMC analysis:**

**Multi-Mode Multi-Corner (MMMC)** analysis evaluates the design at all important corners simultaneously. Tools (PrimeTime, Voltus) take a list of corners and report results per corner.

```tcl
# Define corners
create_operating_condition -name TT_active -voltage 0.85 -temperature 25 -library lib_tt
create_operating_condition -name FF_hot -voltage 0.95 -temperature 110 -library lib_ff
create_operating_condition -name SS_cold -voltage 0.75 -temperature -40 -library lib_ss

# Per-domain
set_operating_condition -voltage VDD_CPU -value 0.85
set_operating_condition -voltage VDD_GPU -value 0.9

# Run analysis
report_power -mode active -corner TT_active
report_power -mode active -corner FF_hot
report_power -mode active -corner SS_cold
```

**Power state combinations:**

For each power state in the PST, run analysis at the relevant corner(s):

- ACTIVE at FF_hot (worst-case power).
- IDLE at TT (typical power).
- SLEEP at any (mostly leakage).

The output is per-state, per-corner power numbers. These feed into the power budget signoff.

**Corner reduction:**

Not all corners matter for power. Common reductions:

- **Worst-power corner:** FF_hot. Always check this for thermal margin.
- **Typical corner:** TT for nominal power claims.
- **Min-power corner:** SS_cold for "best case" (rarely used).

Many flows skip the in-between corners for power.

**Signoff:**

Final power signoff produces a table:

```
                ACTIVE   IDLE    SLEEP
TT_typ          1500 mW  500 mW  10 mW
FF_hot          2200 mW  800 mW  50 mW
SS_cold         1100 mW  300 mW   2 mW
```

The numbers must satisfy the budget at every corner.

**Interview insight:** A candidate who understands MMMC and can describe the corner-state matrix shows real signoff experience.

### Q5. What is "supply set handle" and why is it useful?

**Answer:**

A **supply set handle** is a UPF abstraction grouping a domain's supplies (power, ground, backup, etc.) into a single named entity that can be passed around as a unit.

**Without supply sets:**

You declare individual supply nets:

```tcl
create_supply_net VDD_GPU -domain PD_GPU
create_supply_net VSS_GPU -domain PD_GPU
create_supply_net VDD_GPU_BACKUP -domain PD_GPU
```

When configuring a power domain or strategy, you reference each net individually:

```tcl
set_domain_supply_net PD_GPU \
    -primary_power_net VDD_GPU \
    -primary_ground_net VSS_GPU \
    -backup_power_net VDD_GPU_BACKUP
```

If you have many domains, this becomes verbose and error-prone (forgetting one net, misspelling).

**With supply sets:**

Group the nets into a set:

```tcl
create_supply_set SS_GPU \
    -function {power VDD_GPU} \
    -function {ground VSS_GPU} \
    -function {nwell VDD_GPU} \
    -function {pwell VSS_GPU}

set_domain_supply_set PD_GPU -supply_set SS_GPU
```

Now you reference the entire group as one entity. Cleaner and more maintainable.

**Why this matters:**

1. **Consistency.** All domains using the same supply set have consistent power configurations.

2. **Reuse.** A supply set can be reused across multiple domains.

3. **Tool support.** Newer UPF features (UPF 2.1+) operate on supply sets, not individual nets.

4. **Hierarchical composition.** Block-level UPF can declare supply sets that the top-level "binds" to actual supplies.

**Standard supply set functions:**

UPF defines standard functions a supply set can have:

- **power:** primary power supply.
- **ground:** primary ground.
- **nwell:** N-well bias (for body biasing).
- **pwell:** P-well bias.
- **backup_power:** backup supply (for retention).
- **backup_ground:** backup ground.

A complete supply set might have all of these, depending on what the cells need.

**Body biasing example:**

For body-biased designs, the supply set includes well biases:

```tcl
create_supply_set SS_CPU \
    -function {power VDD_CPU} \
    -function {ground VSS_CPU} \
    -function {nwell VDD_CPU_NWELL} \
    -function {pwell VSS_CPU_PWELL}
```

The well biases can be at different voltages from the main supplies, enabling forward or reverse body biasing.

**Hierarchical UPF integration:**

Block-level UPF declares an "abstract" supply set:

```tcl
# Block UPF
create_supply_set SS_block_supply -reference_only TRUE
```

The top level binds it to actual supplies:

```tcl
# Top UPF
associate_supply_set top.block.SS_block_supply -handle SS_TOP_SUPPLY
```

This is how IP blocks expose their power requirements without committing to specific voltage rails.

**Interview insight:** Knowing supply sets (rather than just individual supply nets) shows you've used modern UPF (2.1+). Older flows used only nets; modern flows use sets.

### Q6. How does UPF support body biasing and back gates?

**Answer:**

**Body biasing** is the practice of applying a voltage to the transistor body (well) terminal to dynamically adjust the threshold voltage:

- **Forward body bias (FBB):** lower $V_t$ → faster transistors but more leakage.
- **Reverse body bias (RBB):** higher $V_t$ → slower but lower leakage.

UPF supports body biasing via the **nwell** and **pwell** functions in supply sets.

**UPF specification:**

```tcl
# Define separate well biases
create_supply_net VDD -domain PD_CORE
create_supply_net VSS -domain PD_CORE
create_supply_net VBN -domain PD_CORE  ; # N-well bias
create_supply_net VBP -domain PD_CORE  ; # P-well bias

create_supply_set SS_CORE \
    -function {power VDD} \
    -function {ground VSS} \
    -function {nwell VBN} \
    -function {pwell VBP}

set_domain_supply_set PD_CORE -supply_set SS_CORE
```

The well biases are independent supply nets. They can be at different voltages from the main VDD/VSS.

**Power state table with body bias:**

```tcl
add_port_state VDD -state {ON 0.85}
add_port_state VBN -state {NORMAL 0.85} -state {RBB 1.0}  ; # raise NW above VDD for RBB
add_port_state VBP -state {NORMAL 0.0}  -state {RBB -0.2} ; # lower PW below VSS for RBB

create_pst PST_core -supplies {VDD VBN VBP}
add_pst_state PERFORMANCE -pst PST_core -state {ON NORMAL NORMAL}
add_pst_state LOW_LEAK    -pst PST_core -state {ON RBB    RBB}
```

In `PERFORMANCE` state, wells are at the same voltage as supplies (no bias). In `LOW_LEAK`, wells are biased to raise $V_t$ — higher leakage savings, slower operation.

**Tool support:**

Synthesis and place-and-route tools handle body bias if the UPF declares it. The tools must:

1. Use cell variants designed for body biasing (separate well terminals).
2. Route the well bias network separately from the supply network.
3. Verify timing at each body bias condition (the cells are faster or slower depending on bias).

**Process support:**

Body biasing requires a specific process feature: triple-well or SOI (silicon-on-insulator) wafers that allow independent well biasing. Bulk CMOS processes don't support it.

**Modern usage:**

Body biasing has had a complicated history:

- Popular in research and some commercial chips (Intel Itanium, some ST Microelectronics designs).
- Less popular at advanced nodes because the well biasing infrastructure is complex and the savings are smaller (modern transistors have high inherent leakage).
- Still used in selected designs, especially FD-SOI where body biasing is more effective than bulk CMOS.

**FD-SOI:**

**Fully Depleted SOI** (used by ST Microelectronics, Samsung, GlobalFoundries) is a process technology where body biasing is much more effective. FBB can give 30%+ speed improvement; RBB can give 90%+ leakage reduction. UPF support for body biasing is essential for FD-SOI designs.

**Interview insight:** Body biasing is niche but important for some applications. Knowing UPF supports it via well supplies, and that FD-SOI is the modern enabler, shows broad low-power knowledge.

---

## Advanced

### Q7. Describe how UPF interacts with synthesis to insert isolation cells, level shifters, and retention flops.

**Answer:**

When the synthesis tool reads UPF along with the RTL, it must transform the design to honour the power intent. The transformations include cell insertion at boundaries, replacement of normal flops with retention variants, and selection of cells from the appropriate library.

**Step-by-step:**

**1. Read UPF.**

The synthesis tool parses the UPF and builds an internal representation:

- Power domains and their elements.
- Supply nets and voltages.
- Power state table.
- Isolation strategies.
- Retention strategies.
- Level shifter strategies.

**2. Validate UPF.**

Check that:
- All referenced elements exist in the RTL.
- Supply nets are properly connected.
- The PST is consistent.
- No contradictions exist.

Errors are reported before synthesis begins.

**3. Identify boundaries.**

Walk the netlist to find every signal that crosses a power domain boundary. For each:
- Determine source and destination domains.
- Check the source and destination voltages.
- Determine if the signal is gated.
- Look up the applicable strategies.

**4. Insert isolation cells.**

For each boundary signal that needs isolation (per the strategy):

- Insert an isolation cell at the appropriate location.
- Connect the isolation enable signal.
- Use the isolation cell type from the library that matches the strategy (clamp value, power source).

The isolation cells are physical cells from the standard cell library — they're added to the netlist as new instances.

**5. Insert level shifters.**

For each boundary with voltage difference exceeding the threshold:

- Insert a level shifter cell.
- Connect both supplies (source and destination).
- Use the appropriate cell variant (up-shifter, down-shifter, ELS for combined functions).

**6. Replace flops with retention variants.**

For each flop tagged for retention:

- Replace the regular flop with a retention flop variant.
- Connect the save/restore signals.
- Connect the always-on supply for the shadow latch.

The retention flop is a different cell type from the regular flop — usually has more pins (save, restore, AON power) and slightly more area.

**7. Insert always-on cells.**

For elements tagged as always-on (or that need always-on cells, like isolation cells):

- Use cell variants from the AON library.
- Connect to the AON supply.

**8. Insert power switches.**

For power-gated domains:

- Insert power switch cells distributed throughout the domain.
- Connect to the gate control signal.
- Wire the local supply through the switches.

**9. Optimise normally.**

After all power-aware insertions, run normal synthesis optimisations: timing, area, power, etc. The tool now has the full netlist including all inserted cells.

**10. Verify.**

Run UPF checks on the synthesised netlist:

- Every boundary has the right cells.
- No missing isolation.
- All retention is wired correctly.
- Power switches are placed.

**The output:**

A synthesised gate-level netlist with all power-aware features in place. Plus an updated UPF that reflects what was inserted. Plus reports showing:

- Cell counts per category (regular, retention, isolation, level shifter).
- Power estimates per power state.
- Coverage of the UPF strategies.

**Common issues:**

1. **Library cells missing.** The cell library doesn't have the required variants (e.g., no retention flop with the needed save/restore polarity). Synthesis fails or substitutes a worse cell.

2. **Conflicting strategies.** Two strategies apply to the same signal but specify different things. Synthesis flags an error.

3. **Boundary on a wire that crosses many domains.** A bus that spans multiple domains may need isolation/shifters at multiple points. Tools handle this but it adds complexity.

4. **Always-on requirements not satisfied.** A flop tagged for retention is in a domain that doesn't have an AON supply. Synthesis can't create the shadow latch — error.

**Interview insight:** Knowing that synthesis literally inserts cells based on UPF (not just analyses) is the key insight. Many candidates think UPF only affects verification; in reality it drives netlist transformation.

### Q8. What is "power signature analysis" and how is it used in security-conscious designs?

**Answer:**

**Power signature analysis** is the practice of measuring or computing a chip's instantaneous power draw to detect what operation is being performed. It's a side channel used in attacks against cryptographic implementations.

**The security threat:**

A microcontroller running AES encryption draws different amounts of power depending on the data being processed. By measuring the power profile (often with an oscilloscope on the supply pin), an attacker can infer the AES key — without ever reading any bus or breaking any logic.

**Why this matters for low-power design:**

The same techniques used to reduce power can affect — for better or worse — the security of cryptographic operations.

- **Voltage scaling:** changes the magnitude of the power signature but doesn't eliminate it.
- **Clock gating:** can make the signature *more* informative by clearly delineating active vs gated periods.
- **Power gating sequences:** create distinctive signatures that can be identified.

**Mitigations:**

1. **Constant-power designs.** Cryptographic blocks designed so that every operation consumes the same power, regardless of data. Often achieved with dual-rail logic (compute true and complement values, total switching is constant).

2. **Power-supply randomisation.** Add deliberate random noise to the supply, masking the signal in noise.

3. **Decoupling.** On-die decoupling capacitors smooth out the supply current, reducing the visible signature.

4. **Side-channel-resistant cells.** Special standard cells with balanced switching activity.

5. **Avoid gating during crypto.** Power-gating a crypto block creates a distinctive entry/exit signature.

**Verification:**

Tools exist (typically commercial, security-focused) that simulate the power signature of a design and measure how much information leaks. These are used during signoff for security-critical chips.

**Industrial impact:**

- **Smart cards:** the original target of side-channel attacks. Major investment in countermeasures since the late 1990s.

- **Cryptocurrency hardware wallets:** sensitive to side-channel attacks; modern designs include countermeasures.

- **HSMs (Hardware Security Modules):** dedicated countermeasures to prevent power-based extraction.

- **Mobile SoCs:** generally not designed against power side channels at the hardware level (the device is protected by case, software, etc.).

**UPF and security:**

UPF doesn't directly address security. But the power-aware features it enables (clock gating, power gating, voltage islands) all interact with side-channel risk. A security-conscious design must verify that low-power features don't leak information.

**Interview insight:** A candidate who knows about power side channels and how low-power features can affect security shows interdisciplinary awareness — bridging power and security.

### Q9. How do you specify "always-on logic inside a power-gated domain" in UPF?

**Answer:**

A common scenario: a CPU domain is power-gated, but inside the domain, a small controller (wake-up logic, retention controller) must remain powered when the rest is off.

**Approach 1: Sub-domain.**

Create a sub-domain inside the gated domain that's always-on:

```tcl
create_power_domain PD_CPU -elements {top.cpu}
set_domain_supply_net PD_CPU -primary_power_net VDD_CPU

create_power_domain PD_CPU_AON -elements {top.cpu/wake_logic} -parent PD_CPU
set_domain_supply_net PD_CPU_AON -primary_power_net VDD_AON
```

The sub-domain `PD_CPU_AON` has the always-on supply, even though it's nested inside the gated `PD_CPU`. Physical layout places `top.cpu/wake_logic` cells in a region connected to VDD_AON, separate from the rest of the CPU.

**Approach 2: Always-on attribute.**

Mark specific cells as always-on without creating a sub-domain:

```tcl
set_design_attributes -elements {top.cpu/wake_logic/*} \
    -attribute "is_always_on" -value "true"
```

Synthesis treats these cells as needing an always-on supply, even if they're in a gated domain.

**Approach 3: AON cell library.**

Specify that certain cells must come from the AON cell library, which includes special always-on variants:

```tcl
set_libcell_attributes \
    -lib_cells {ICG_AON BUF_AON FF_AON} \
    -attribute "always_on" -value "true"
```

**Power network requirements:**

For any of these approaches, the physical design must:

1. **Route the AON supply to the AON cells.** Even in the middle of the gated domain, the AON supply must reach those cells.

2. **Create AON islands in the layout.** Physically group AON cells in regions that have AON supply.

3. **Avoid mixing.** AON cells and gated cells must not share local supply rails.

**Why this matters:**

The wake-up controller must function even when the CPU is asleep. It receives wake events from outside (interrupts, timers) and triggers the power-up sequence. Without it, the CPU couldn't be woken.

**Common bugs:**

1. **Wake controller in the gated domain.** When the CPU sleeps, the wake controller also sleeps — and can never wake the CPU. Silicon dead-on-arrival.

2. **Wrong supply.** AON cells connected to gated supply. When the gating happens, the AON cells lose power and stop working.

3. **Boundary issues.** Signals between AON and gated portions of the same domain need isolation.

**Verification:**

Power-aware static checks verify:

- Every cell tagged as AON is actually connected to an AON supply.
- No gated cell is connected to an AON supply (would waste power).
- Boundaries between AON and gated regions have proper isolation.

**Interview insight:** A candidate who can describe the sub-domain approach for AON-within-gated shows understanding of practical wake-up architecture.

### Q10. What is "low-power simulation" coverage, and how do you measure it?

**Answer:**

**Low-power simulation coverage** measures whether the verification has exercised all the power-relevant scenarios in the design. It's distinct from functional coverage.

**What needs to be covered:**

1. **Each power state in the PST.** Has the design been in this state during simulation?

2. **Each transition between states.** Has every legal transition been exercised?

3. **Each isolation event.** Has each isolation strategy been activated?

4. **Each retention save and restore.** Has the save/restore signal been pulsed for every retention strategy?

5. **Each level shifter direction.** Both up-shift and down-shift, in all relevant voltage states.

6. **Each power switch sequence.** Daisy-chain enable sequence, both directions.

7. **Wake-up scenarios.** Every wake source triggering the wake controller.

**Coverage metrics:**

Modern power-aware simulators report:

- **PST state coverage:** % of states visited.
- **Transition coverage:** % of legal transitions exercised.
- **Isolation coverage:** % of isolation strategies tested.
- **Retention coverage:** % of retention strategies with successful save and restore.

These are computed by instrumenting the simulation to log each power-related event.

**Coverage example:**

```
PST State Coverage:        7 / 8 (87.5%)
PST Transition Coverage:   12 / 20 (60.0%)
Isolation Coverage:        15 / 18 (83.3%)
Retention Save Coverage:   8 / 10 (80.0%)
Retention Restore Coverage: 8 / 10 (80.0%)
Total LP Coverage:         70.5%
```

The team aims for 100% on each metric. Anything below indicates verification gaps.

**Closing coverage:**

Identify the missing scenarios:

- "PST state DEEP_SLEEP_NO_GPU not visited" → write a test that puts the GPU off while in deep sleep.
- "Transition from IDLE to DEEP_SLEEP not exercised" → write a test that triggers this transition.
- "Isolation strategy iso_audio not activated" → write a test that powers off the audio domain.

Each missing item requires a specific test.

**Why low-power coverage matters:**

Functional coverage (regular logic verification) doesn't catch power bugs. A design can pass 100% functional coverage and still have:

- A retention bug that loses state on a specific transition.
- An isolation bug that lets X propagate from a gated domain.
- A wake-up bug that fails to start the clock after deep sleep.

These bugs only manifest during power transitions, which functional tests rarely exercise. Low-power coverage explicitly targets these scenarios.

**Tools:**

- **VCS LP** (Synopsys): native UPF simulation with coverage.
- **Xcelium LP** (Cadence): same, for the Cadence flow.
- **Verification Planning tools** that include LP coverage as a category.

**Best practice:**

Define LP coverage requirements as part of the verification plan. Track LP coverage in the project dashboard alongside functional coverage. Don't tape out without 100% LP coverage closure.

**Interview insight:** A candidate who knows about LP coverage metrics and the importance of explicit power-state testing shows mature verification methodology. Many teams treat power-aware simulation as a "run once" activity; mature teams treat it like functional verification with formal coverage targets.
