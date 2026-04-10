# UPF Basics — Interview Questions

**Subject:** Low Power Design
**Topic:** IEEE 1801, Power Domains, Supply Nets, Power State Tables
**Difficulty tiers:** Fundamentals / Intermediate / Advanced

---

## Fundamentals

### Q1. What is UPF and why does it exist?

**Answer:**

**UPF (Unified Power Format)** is the IEEE 1801 standard for specifying the **power intent** of a digital design. It describes the power architecture — power domains, supply networks, voltage levels, isolation, retention — separately from the functional RTL.

**Why a separate format:**

The functional RTL describes *what* the design does. The power architecture describes *how* it's powered. Mixing the two would clutter the RTL with power-specific code that varies by implementation, complicates verification, and can't be easily changed for different products.

UPF separates concerns:
- **RTL** stays clean — describes behaviour.
- **UPF** describes power partitioning — orthogonal to behaviour.

**What UPF specifies:**

1. **Power domains:** which RTL hierarchy belongs to which power domain.
2. **Supply nets:** voltage rails (power and ground), with names and properties.
3. **Power switches:** explicit power switching cells for power gating.
4. **Isolation:** which signals at domain boundaries get isolation cells, with what clamp values.
5. **Retention:** which flops use retention strategies, with save/restore signals.
6. **Level shifters:** where voltage transitions occur.
7. **Power state tables:** valid combinations of (V, on/off) across all domains.

**Tools that consume UPF:**

- **Synthesis** (Synopsys Design Compiler, Cadence Genus): inserts isolation cells, retention flops, power switches.
- **Power simulation** (VCS, Xcelium): simulates power state changes, corruption semantics.
- **Place and route** (ICC II, Innovus): physical implementation of power domains.
- **Static checking** (PrimeTime, Tempus): timing analysis with power-aware constraints.
- **Power signoff** (PrimeTime PX, Voltus): power calculation per state.

The same UPF flows through all these tools, ensuring consistency.

**History:**

- **Si2 CPF (Common Power Format):** Cadence's earlier proposal, 2007.
- **Accellera UPF 1.0:** 2007, vendor-neutral.
- **IEEE 1801-2009:** UPF 2.0, the first standard.
- **IEEE 1801-2013, 2015, 2018:** progressive enhancements.

CPF and UPF were initially competitors; UPF won industry adoption. Some flows still support both.

### Q2. What is a "power domain" and how is it specified in UPF?

**Answer:**

A **power domain** is a region of the design that shares a single power supply. All cells in the same domain are powered by the same VDD and VSS rails.

Different domains can have:
- Different voltages (one at 0.85 V, another at 0.7 V).
- Different power states (one on, another off).
- Different power gating sequences.
- Different always-on requirements.

**UPF specification:**

```tcl
create_power_domain PD_TOP
create_power_domain PD_CPU -elements {top.cpu}
create_power_domain PD_GPU -elements {top.gpu}
create_power_domain PD_AON -elements {top.aon_block}
```

- `PD_TOP` is the implicit top-level domain (everything not assigned elsewhere).
- `PD_CPU`, `PD_GPU` are explicit domains containing specific RTL hierarchies.
- `PD_AON` is the always-on domain.

**The `-elements` argument:**

Specifies which RTL instances belong to the domain. Can be:

- Specific instances: `top.cpu.core_0`
- Hierarchical scopes: `top.cpu.*` (everything under cpu)
- Multiple elements: `{top.cpu top.gpu}`

**Domain hierarchy:**

Domains can nest. A child domain inherits some properties from its parent unless explicitly overridden.

```tcl
create_power_domain PD_PARENT
create_power_domain PD_CHILD -elements {top.parent.child} -parent PD_PARENT
```

**Why separate domains:**

1. **Independent power gating.** PD_GPU can be off while PD_CPU is on.
2. **Different voltages.** PD_GPU can run at a different V.
3. **Different verification requirements.** Each domain has its own retention, isolation, etc.

**Domain boundaries:**

A signal that crosses from one domain to another is a **domain boundary signal**. UPF determines what isolation, level shifting, or retention applies to it.

The boundary is determined by hierarchy:
- An RTL signal driven inside one domain and read in another crosses the boundary.
- The crossing point is at the input/output port of the receiving domain's instance.

**Common pitfall:**

Forgetting to declare a sub-block in a separate domain. The sub-block then inherits the parent's domain — which may not be what was intended. Power-aware checks catch these by reporting "implicit domain assignment" warnings.

### Q3. What is a "supply net" and how does it relate to power domains?

**Answer:**

A **supply net** is a power or ground rail in the design — a wire that carries VDD or VSS to specific cells. Each power domain is associated with one or more supply nets.

**UPF specification:**

```tcl
create_supply_port VDD
create_supply_port VSS
create_supply_net VDD_TOP -domain PD_TOP
create_supply_net VSS_TOP -domain PD_TOP

connect_supply_net VDD_TOP -ports VDD
connect_supply_net VSS_TOP -ports VSS

set_domain_supply_net PD_TOP \
    -primary_power_net VDD_TOP \
    -primary_ground_net VSS_TOP
```

This establishes:
- A supply port VDD/VSS at the chip level.
- Internal supply nets VDD_TOP/VSS_TOP, in PD_TOP.
- The connection from external port to internal net.
- The assignment of the supply nets as PD_TOP's primary supplies.

**Multiple supplies per domain:**

A domain can have multiple supplies for different purposes:

- **Primary power/ground:** the main supply.
- **Backup power/ground:** alternative supply (for some retention schemes).
- **Always-on supply:** a separate net for always-on cells.

```tcl
set_domain_supply_net PD_GPU \
    -primary_power_net VDD_GPU \
    -primary_ground_net VSS \
    -backup_power_net VDD_BACKUP
```

**Voltage levels:**

A supply net can be at different voltage levels at different times:

```tcl
add_port_state VDD_GPU \
    -state {ON 0.85} \
    -state {LOW_POWER 0.7} \
    -state {OFF 0.0}
```

This says: VDD_GPU can be at 0.85 V (active), 0.7 V (low-power), or 0 V (off). The chip's power management can transition between these.

**Supply set:**

In UPF 2.0+, the **supply set** is a higher-level abstraction grouping a domain's power/ground/backup supplies into one named entity:

```tcl
create_supply_set SS_GPU \
    -function {power VDD_GPU} \
    -function {ground VSS}

set_domain_supply_net PD_GPU -primary_supply_set SS_GPU
```

Easier to manipulate than individual supply nets.

**Why this matters:**

The supply network is the actual wires that deliver power to cells. UPF describes them so:

1. **Power simulation** knows which cells are powered when (and which are corrupted when their supply is off).

2. **Synthesis** knows which library cells are valid for which domains (cells need their supply to be present).

3. **Place and route** physically routes the supply nets, including isolation between different supplies.

4. **Verification** checks that supply transitions are sequenced correctly.

**Interview insight:** A candidate who can write a basic UPF supply network and explain the difference between supply ports, nets, and supply sets shows real UPF familiarity.

---

## Intermediate

### Q4. What is a "power state table" and why is it important?

**Answer:**

A **power state table (PST)** enumerates the legal combinations of supply states across multiple domains. It defines all valid power configurations of the chip.

**Why it's needed:**

In a chip with multiple voltage domains, not all combinations are valid:

- It might be illegal for VDD_GPU to be ON while VDD_AON is OFF (because the GPU needs the always-on power for retention).

- It might be required that VDD_CPU is ON whenever VDD_GPU is ON (because GPU uses CPU for control).

- Voltage relationships matter: if VDD_CPU is at 0.85 V, VDD_GPU might need to be at the same or compatible voltage for cross-domain signals.

The PST captures these constraints.

**UPF syntax:**

```tcl
create_pst PST_chip -supplies {VDD_CPU VDD_GPU VDD_AON}

add_pst_state ACTIVE        -pst PST_chip -state {ON     ON     ON}
add_pst_state CPU_ONLY      -pst PST_chip -state {ON     OFF    ON}
add_pst_state IDLE          -pst PST_chip -state {LOW    OFF    ON}
add_pst_state DEEP_SLEEP    -pst PST_chip -state {OFF    OFF    ON}
```

This says: there are 4 valid power states. Each row specifies the state of each supply.

States can be more than just ON/OFF:
- ON: nominal voltage, active.
- LOW: reduced voltage, still on.
- OFF: powered down.

**How tools use it:**

1. **Power simulation:** Limits the state space to valid combinations. Won't create illegal transitions.

2. **Static checks:** Verifies that any transition between states is sequenced correctly.

3. **Power analysis:** Computes power for each state separately. Reports per-state power.

4. **Synthesis:** Constrains optimisation to support all valid states.

**State transitions:**

Beyond just enumerating states, you can specify which transitions are legal:

```tcl
# Transition from DEEP_SLEEP to ACTIVE must go through IDLE
# (i.e., must power up CPU before GPU)
```

This is enforced by power-aware verification — any test that transitions DEEP_SLEEP → ACTIVE directly fails the check.

**PST in practice:**

A typical SoC has 5–20 power states. Mobile SoCs may have many more — each combination of (CPU off, GPU off, modem off, audio off, ...). PSTs make this manageable by enumerating the legal subset rather than the exponential full combination.

**Common errors:**

1. **Missing states.** Some valid state isn't in the PST → tools can't verify transitions to it.

2. **Illegal transitions.** PST allows two states but the transition requires intermediate states.

3. **Voltage mismatches.** PST forgets to require certain voltage relationships between supplies.

These errors lead to silicon bugs where a particular state combination is reached but doesn't actually work.

**Interview insight:** A candidate who can write a basic PST and understands its role in verifying state transitions shows real UPF experience beyond the basics.

### Q5. How is "isolation strategy" specified in UPF?

**Answer:**

**Isolation strategy** specifies how signals at a power domain boundary are isolated when the domain powers off. The strategy determines:

- Where isolation cells go.
- What value they clamp to.
- Which power source the isolation cells use.
- Which signals are isolated.

**UPF syntax:**

```tcl
set_isolation iso_pdgpu \
    -domain PD_GPU \
    -isolation_power_net VDD_AON \
    -isolation_ground_net VSS \
    -clamp_value 0 \
    -applies_to outputs
```

This says:

- **`iso_pdgpu`:** name of the strategy.
- **`-domain PD_GPU`:** applies to the GPU power domain.
- **`-isolation_power_net VDD_AON`:** isolation cells are powered from the always-on supply.
- **`-clamp_value 0`:** when isolation is active, clamp signals to 0.
- **`-applies_to outputs`:** isolate signals leaving this domain (when the domain is off, downstream sees 0 instead of floating values).

**Activation:**

By default, isolation is active when the domain's primary supply is off. You can also specify an explicit control signal:

```tcl
set_isolation_control iso_pdgpu \
    -domain PD_GPU \
    -isolation_signal "iso_enable_n" \
    -isolation_sense low
```

This says: an explicit signal `iso_enable_n` (active-low) controls when isolation is asserted.

**Multiple strategies per domain:**

Different signals can have different clamp values:

```tcl
# Strategy 1: clamp data signals to 0
set_isolation iso_data \
    -domain PD_GPU \
    -clamp_value 0 \
    -elements {gpu/data_out}

# Strategy 2: clamp valid signal to 0 (so receiver doesn't see fake transactions)
set_isolation iso_valid \
    -domain PD_GPU \
    -clamp_value 0 \
    -elements {gpu/valid_out}

# Strategy 3: hold ack signal at last value
set_isolation iso_ack \
    -domain PD_GPU \
    -clamp_value latch \
    -elements {gpu/ack_out}
```

**Why clamp value matters:**

The receiving domain expects a "safe" value when the sender is off:

- **Clamp low:** for active-high signals (like valid/ready) where 0 means "no event".
- **Clamp high:** for active-low signals.
- **Latch (hold):** for handshake protocols where the last value should be preserved.

Wrong clamp values cause functional bugs that only manifest during sleep transitions — hard to catch without power-aware verification.

**Output isolation vs input isolation:**

- **Output isolation:** signals leaving a power-gated domain (most common).
- **Input isolation:** signals entering a power-gated domain (less common — usually the upstream sender knows when the domain is gated and stops driving).

The applies_to argument selects the direction.

**Verification:**

Power-aware simulation models:
- The gated domain's outputs become X (unknown) when power is off.
- Isolation cells clamp them to the specified value.
- The receiver sees the clamped value, not X.

Without isolation, the receiver would see X (and propagate X through its logic, which you'd see in waveforms as a propagation failure).

**Interview insight:** A candidate who can specify isolation in UPF and explain the clamp value choice shows hands-on experience with power-gated designs.

### Q6. What's the difference between UPF and CPF?

**Answer:**

**UPF (Unified Power Format)** and **CPF (Common Power Format)** are two competing power intent formats that emerged around the same time (~2007).

**Origin:**

- **CPF:** Created by Cadence and the Si2 (Silicon Integration Initiative) consortium. First public release 2007.
- **UPF:** Created by Accellera and major EDA companies (excluding Cadence initially). UPF 1.0 in 2007.

Both serve the same purpose — describing power intent in a tool-neutral way.

**Adoption:**

- **UPF** became the IEEE 1801 standard in 2009 and has been the dominant format ever since.
- **CPF** is supported mainly by Cadence tools but has lost ground.
- **Most flows today** use UPF; some legacy designs still use CPF.

**Syntax differences:**

UPF uses a Tcl-based syntax. CPF uses its own command syntax. The concepts overlap heavily but the keywords are different.

UPF example:
```tcl
create_power_domain PD_GPU
set_domain_supply_net PD_GPU -primary_power_net VDD_GPU
set_isolation iso_gpu -domain PD_GPU -clamp_value 0 -applies_to outputs
```

CPF example:
```tcl
create_power_domain -name PD_GPU
update_power_domain -name PD_GPU -primary_power_net VDD_GPU
create_isolation_rule -name iso_gpu -from PD_GPU -isolation_condition "PD_GPU == OFF" -isolation_target output -isolation_value 0
```

Different syntax, similar semantics.

**Conceptual differences:**

CPF was somewhat more declarative; UPF is more procedural. CPF used "rules" for isolation; UPF uses "strategies". The differences matter to people maintaining flows but rarely to designers.

**Standardisation:**

- **IEEE 1801-2009 (UPF 2.0):** First IEEE standard.
- **IEEE 1801-2013 (UPF 2.1):** Added supply sets and improved retention.
- **IEEE 1801-2015 (UPF 3.0):** Added system-level concepts, simulation semantics.
- **IEEE 1801-2018 (UPF 3.1):** Refinements, test cases.

CPF has not become an IEEE standard.

**Tool support:**

| Tool | UPF | CPF |
|---|---|---|
| Synopsys Design Compiler / VCS | Yes | Limited |
| Cadence Genus / Innovus / Xcelium | Yes | Yes (native) |
| Mentor (Siemens) Calibre | Yes | Limited |
| Most signoff tools | Yes | Some |

UPF has the broader support; CPF is supported but not native in non-Cadence tools.

**Industrial reality:**

For new designs, UPF is the right choice unless there's a strong reason to use CPF (typically: existing CPF legacy or strict Cadence-only flow). Many companies have migrated CPF designs to UPF as part of modernisation.

**Interview insight:** A candidate who knows both UPF and CPF exist and can name the IEEE 1801 connection shows broad EDA awareness. Knowing UPF is the modern default is the practical takeaway.

---

## Advanced

### Q7. How does UPF handle hierarchical designs with reusable IP blocks?

**Answer:**

Modern designs reuse IP blocks (CPU cores, memory controllers, USB controllers) across multiple chips. Each block has its own power architecture that needs to integrate cleanly with the top-level design.

UPF supports this with **hierarchical UPF** — separate UPF files for each IP, with composition rules at the top level.

**Block-level UPF:**

Each IP block has its own UPF that describes its internal power structure:

```tcl
# my_cpu_block.upf
create_power_domain PD_CPU_CORE
create_power_domain PD_CPU_L1
create_power_domain PD_CPU_L2

set_isolation iso_cpu_l1 -domain PD_CPU_L1 -clamp_value 0
# ... etc
```

This UPF describes the internal architecture without committing to specific top-level supplies or names.

**Top-level UPF:**

The top-level design includes the IP and connects it:

```tcl
# top_chip.upf
create_power_domain PD_TOP
create_supply_net VDD_CPU -domain PD_TOP

# Bind the IP's internal supplies to top-level rails
load_upf my_cpu_block.upf -scope top.cpu
bind_supply_net VDD_CPU -ports {top.cpu.VDD_in}
```

The block's internal UPF is loaded with a scope (`top.cpu`), making its definitions local to that instance. Top-level connects the block's supplies to top-level rails.

**Reuse benefits:**

- The same IP block UPF works in multiple top-level designs.
- IP vendors can ship UPF as part of the IP delivery.
- Top-level verification reuses the block's verified UPF.

**Multiple instances:**

If a CPU core is instantiated multiple times, each instance gets its own scope. The UPF objects (power domains, isolation strategies) are unique per instance.

```tcl
load_upf my_cpu_block.upf -scope top.cpu_0
load_upf my_cpu_block.upf -scope top.cpu_1

# Each instance has its own PD_CPU_CORE, isolated from the other
```

**Boundaries between IP blocks:**

When an IP block's power domain interfaces with the rest of the chip, the top-level UPF must specify isolation, level shifters, and retention strategies *for the boundary*, even though the block's internal UPF doesn't know about the rest.

This is a common source of integration bugs — the IP works in isolation but breaks when integrated because of missing boundary cells.

**UPF "include" patterns:**

Modern flows use include directives to compose UPF from multiple files:

```tcl
# top.upf
load_upf cpu.upf -scope top.cpu
load_upf gpu.upf -scope top.gpu
load_upf memory_subsystem.upf -scope top.mem

# Now define top-level glue
create_supply_net ...
set_isolation ...
```

Each sub-UPF is maintained independently.

**Versioning challenges:**

When an IP vendor updates their block, the new UPF may be incompatible with the old top-level UPF. Version mismatches between block and top-level are a common bug source.

Best practice: version-control UPF alongside the RTL, validate at each integration step.

**Interview insight:** A candidate who knows about scoped UPF and the boundary integration challenges shows real IP-based design experience. Many candidates only know flat UPF; hierarchical is the production reality.

### Q8. Describe the UPF concepts of "power down" and "corruption semantics" for simulation.

**Answer:**

When a power domain is gated off in a UPF-aware simulation, the simulator must model what happens to the signals and state in that domain.

**Power-aware simulation modes:**

1. **Functional mode:** Ignores UPF; treats everything as always-on. Simple but doesn't catch power bugs.

2. **Power-aware mode (UPF mode):** Simulator follows UPF semantics. When a domain powers off, its state is corrupted; isolation cells clamp; retention preserves selected state.

**Corruption semantics:**

When a power domain transitions from ON to OFF:

1. **All signals in the domain become X.** Combinational and sequential. The simulator treats these as undefined.

2. **Retention flops keep their value.** They don't go to X because their state is preserved by the always-on shadow latch.

3. **Isolation cells clamp boundary signals.** Their outputs are forced to the specified clamp value.

4. **Always-on cells keep their values.** They have a separate, always-on supply.

When the domain transitions from OFF back to ON:

1. **All non-retention flops are still X.** They start in an undefined state and need to be initialised.

2. **Retention flops have their saved values.** They're ready to use immediately.

3. **Isolation cells release.** Boundary signals start tracking the actual cell outputs.

4. **The block's reset must run.** To bring the X-state flops to known values.

**Why X propagation:**

X (unknown) is the simulator's way of representing "we don't know this value". When a flop is X and feeds combinational logic, the result is also X. X propagates through the design.

This is intentional — it makes power bugs *visible*. If you forget isolation on an output, the receiver sees X, which propagates and breaks the simulation. The X propagation is loud and easy to catch.

**Without power-aware simulation:**

If you simulate functionally (ignoring UPF), the gated domain's outputs are whatever the cells last computed before "power off". The receiver sees real-looking values that happen to be wrong. The bug is invisible until silicon.

**Power-on initialisation:**

When the domain comes back up:

```tcl
# In the testbench
@(power_up_event) begin
    cpu.reset = 1;     // Assert reset
    @(posedge cpu.clk);
    cpu.reset = 0;     // Deassert reset
end
```

The reset propagates through the X-state flops, bringing them to a defined state. After a few cycles, the block is operational.

Retention flops bypass this — they already have their saved value and don't need reset.

**Verification challenges:**

1. **Make sure all flops that need to retain are marked as retention.** Otherwise they go to X on power-off and lose state.

2. **Make sure all boundary signals are isolated.** Otherwise X propagates to always-on logic.

3. **Verify the power-up sequence.** Reset, isolation release, voltage stabilisation must happen in order.

4. **Cover all states in the PST.** Every state and every transition must be exercised.

These are checked by power-aware simulation tools and reported as warnings or errors.

**Interview insight:** A candidate who understands X corruption and why it's the right semantics shows real exposure to power-aware verification. The "X is loud and catches bugs" insight is the key.

### Q9. What is "always-on synthesis" and how does it interact with UPF?

**Answer:**

**Always-on (AON) cells** are specially-tagged cells that must remain powered even when their containing power domain is off. They're connected to a separate, always-on supply rail.

**Why they exist:**

Inside a power-gated domain, certain functions must continue:
- Retention flop shadow latches.
- Wake-up logic.
- Isolation control.

These cells need power even when the rest of the domain is off.

**UPF specification:**

```tcl
set_design_attributes -elements {top.cpu/wakeup_logic/*} \
    -attribute "is_always_on" -value "true"
```

Or via a power domain assignment:

```tcl
create_power_domain PD_CPU_AON \
    -elements {top.cpu/wakeup_logic} \
    -primary_power_net VDD_AON
```

This says: this part of the CPU stays in the always-on power domain, even though the rest of the CPU is in the gated domain.

**Synthesis flow:**

The synthesis tool, given the UPF, must:

1. **Use AON cells where required.** Synthesise the AON-tagged logic with cells that have the always-on supply.

2. **Insert isolation cells at the AON/non-AON boundary.** Even within the same logical block, if AON logic talks to gated logic, you need isolation between them.

3. **Use the right retention flops.** Retention flops have AON shadow latches; they're effectively a special cell type.

4. **Place AON cells appropriately.** During place and route, AON cells are placed in regions reachable by the AON power network.

**Always-on standard cell library:**

Foundries often provide a separate library variant of AON cells:

- Standard cells with explicit AON power pins.
- Different LEF/LIB files for synthesis to use.
- Sometimes physically larger to accommodate the second supply.

The synthesis tool selects from this library when an AON-tagged element is being synthesised.

**Common bugs:**

1. **Forgetting to mark something as AON.** The synthesis tool puts it in the gated domain. At runtime, it loses power and doesn't work.

2. **Marking too much as AON.** Wastes always-on power and area. Should be the minimum needed.

3. **Boundary mismatches.** AON cells expecting AON inputs but getting gated inputs (or vice versa). Causes simulation X corruption or silicon bugs.

4. **Library cell selection.** Tool picks a non-AON cell variant by mistake. The cell has no AON pin, so when its surrounding power gates off, the cell loses power.

**Verification:**

Power-aware static checks (like Synopsys Verification IP for UPF, or VC LP) verify:

- Every AON cell is connected to the AON supply.
- No non-AON cell is in an AON region.
- Isolation cells exist at boundaries.
- Retention flops have correct save/restore wiring.

These are run as part of signoff before tape-out.

**Interview insight:** Knowing about AON cells, the AON/gated boundary issues, and the static checks shows real exposure to UPF-driven implementation flows.

### Q10. How does UPF handle "level shifters" between voltage domains?

**Answer:**

**Level shifters** are special cells that translate signal voltage from one domain to another. Required when a signal crosses between domains at different voltages.

**Why they're needed:**

A signal driven at 0.7 V cannot directly drive a receiver at 1.0 V — the high-level voltage from the source isn't high enough to fully turn off the receiver's PMOS, causing leakage and possibly incorrect logic levels.

A signal driven at 1.0 V into a 0.7 V receiver may drive the receiver above its supply, causing reliability problems.

Level shifters do the voltage translation correctly.

**Types of level shifters:**

1. **Up-shifter (low-to-high):** translates a 0.7 V signal to a 1.0 V signal. Has both supplies, uses circuitry to convert.

2. **Down-shifter (high-to-low):** translates a 1.0 V signal to a 0.7 V signal. Often just a buffer at the lower voltage (since the higher voltage swings far enough to drive the lower receiver).

3. **Bidirectional:** for tri-state signals.

**UPF specification:**

```tcl
set_level_shifter ls_cpu_to_gpu \
    -domain PD_CPU \
    -applies_to outputs \
    -threshold 0.05 \
    -location parent
```

This says: signals leaving PD_CPU need level shifting if the voltage difference exceeds 0.05 V. The level shifter is placed in the parent domain.

**Where the shifter goes:**

- **In the source domain:** the shifter has access to the source supply but must also have the destination supply.
- **In the destination domain:** simpler, but the source signal may not be strong enough.
- **In the parent domain:** typical choice — the parent has access to both supplies.

**Voltage threshold:**

The `-threshold` parameter specifies how much voltage difference triggers level shifting. If two domains are within 50 mV (e.g., both at "around 0.85 V"), no shifter is needed. If they differ by 200 mV (0.7 V vs 0.9 V), shifter is required.

**Shifters and isolation combined:**

A signal crossing from a power-gated, low-voltage domain to a high-voltage always-on domain needs **both**:

- Isolation (to clamp when source is off).
- Level shifting (to translate voltage).

UPF allows a "level shifter with built-in isolation" cell type, called an **Enable Level Shifter (ELS)**:

```tcl
set_level_shifter els_gpu \
    -domain PD_GPU \
    -applies_to outputs \
    -force_shift TRUE \
    -no_shift FALSE \
    -threshold 0.05 \
    -location parent

# Combined isolation+level-shift
set_isolation_with_levelshift iso_ls_gpu ...
```

This single cell does both jobs in one cell instance — saves area compared to separate shifter and isolation cells.

**Standard cell library:**

Foundries provide level shifter and ELS cell variants. Different cells for different voltage ratios:

- LSU_07_to_10: shifts 0.7 V → 1.0 V
- LSU_07_to_09: shifts 0.7 V → 0.9 V
- LSD_10_to_07: shifts 1.0 V → 0.7 V
- ELSU_07_to_10: enable + level shift up

**Synthesis insertion:**

Modern synthesis tools (DC, Genus) read the UPF and automatically insert the appropriate cell at each domain boundary. They check:

1. The voltage difference between domains.
2. Whether the signal is gated.
3. Whether the receiving domain is always-on.

And select the right cell.

**Verification:**

Static checks verify that:

- Every cross-domain signal has appropriate level shifters.
- The level shifter's voltages match the source and destination.
- No level shifter is missing.

Missing level shifters cause silicon bugs that may not appear in functional simulation but show up as anomalous power consumption or intermittent failures.

**Interview insight:** A candidate who can describe ELS (combined isolation + level shift) cells and explain why they exist shows production UPF experience. The combined cell is a standard optimisation in modern flows.
