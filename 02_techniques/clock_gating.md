# Clock Gating — Interview Questions

**Subject:** Low Power Design
**Topic:** RTL Clock Gating, Latch-Based Gating, Granularity
**Difficulty tiers:** Fundamentals / Intermediate / Advanced

---

## Fundamentals

### Q1. What is clock gating, and why is it the most universal low-power technique?

**Answer:**

**Clock gating** is the practice of disabling the clock signal to a block (or a single flip-flop) when its output isn't needed. With no clock, the flip-flops don't switch, eliminating their dynamic power.

**Why it's universal:**

1. **Free.** Costs almost nothing to add — a few gates per gating point.
2. **No functional change.** The design behaves identically; only the clock is suppressed during inactive cycles.
3. **No verification overhead.** Standard functional verification still applies.
4. **Composes with everything else.** Works alongside power gating, DVFS, multi-Vt, etc.
5. **Synthesis tools insert it automatically.** Modern flows add clock gating with minimal user effort.

**Power savings:**

For a typical SoC, automatic clock gating saves **30–60%** of dynamic power. Hand-tuned manual gating can push this further. It's the largest single low-power optimisation in most flows.

**Why the savings are so large:**

A clock signal toggles every cycle (α = 1). Multiplied by every flip-flop in the design, the clock tree alone consumes 20–40% of total dynamic power. Most flip-flops actually need to switch only occasionally — when their data is changing — but without gating, the clock toggles every cycle regardless.

By gating off the clock when the data is stable, you eliminate the wasted clock activity at those flip-flops.

**Basic gated flip-flop:**

```
Original: clk → flip-flop → out
Gated:    clk → AND → flip-flop → out
                ↑
               enable
```

When `enable` is low, the AND gate output is constant 0 — no clock toggling, no flip-flop switching, no power.

**Why this is more subtle than it looks:**

A naive AND gate creates **clock glitches** when `enable` changes mid-cycle. The fix: a proper gating cell with a latch to hold the enable signal stable across the entire clock high period. See Q2.

### Q2. Why use a latch-based clock gating cell instead of a simple AND gate?

**Answer:**

A simple AND gate has a critical flaw: if the `enable` signal changes while the clock is high, the AND output glitches — producing a brief clock pulse where there should be none.

**The problem with AND gating:**

```
clk:    _____|‾‾‾‾‾|_____|‾‾‾‾‾|_____
enable: _________|‾‾‾|________________
                  ↑ enable rises during clock high
gated:  _____|‾‾‾|‾‾|________________
                ↑ glitch — extra rising edge
```

The downstream flip-flop sees an extra clock edge and may sample wrong data. Worse, the glitch is too narrow to debug normally.

**Latch-based gating cell (ICG — Integrated Clock Gating):**

```
            ___________
enable → D |   latch  | Q → AND → gated_clk
clk     → C|__________|        ↑
           (active-low gating latch)         clk
```

The latch:
- Captures `enable` on the falling edge of the clock (latch is transparent when clock is low).
- Holds `enable` stable during the clock high period.
- The AND combines stable enable with clock to produce a glitch-free gated clock.

**Result:**

- During cycles where enable was high at the falling edge, the gated clock toggles normally.
- During cycles where enable was low, the gated clock stays low for the entire cycle.
- No glitches.

**Standard cell library:**

Foundries provide ICG cells (often named `CKGATING`, `CKLNQD2`, `SNPS_CLOCK_GATE_HIGH`, etc.) — standard cells with the latch + AND combination. RTL synthesis tools automatically insert these.

**Why two clock edges matter:**

The gating decision must be made when the clock is *low* (so the enable can change without glitching the AND output). A latch transparent when the clock is low achieves this.

**Verification:**

Functional simulation of clock-gated designs is straightforward — the gated clock is a real signal. Static checks ensure that no path requires the gated flip-flop to capture data on a cycle when enable is low.

**Interview insight:** A candidate who knows about the ICG cell and why a plain AND is insufficient shows real RTL-level low-power experience. The "ICG cell" or "integrated clock gating cell" is standard terminology.

### Q3. What's the difference between fine-grained and coarse-grained clock gating?

**Answer:**

**Fine-grained clock gating:**

- Gates individual flip-flops or small groups.
- Enable signal is local — derived from the flip-flop's data path.
- Inserted automatically by synthesis tools.
- Typical gain: 20–30% dynamic power reduction.

**Example:** A register that loads a new value only on certain conditions:

```verilog
always @(posedge clk) begin
    if (enable) data_reg <= data_in;
end
```

Synthesis observes "this register only loads when enable is high" and inserts an ICG cell controlled by enable. When enable is low, the register's clock is suppressed.

**Coarse-grained clock gating:**

- Gates an entire block (often a hierarchical module) when the block is idle.
- Enable signal is high-level — derived from architectural state.
- Often manually inserted by the designer.
- Typical gain: additional 10–20% on top of fine-grained.

**Example:** A floating-point unit that's only used by certain instructions:

```verilog
assign fpu_clk_enable = decode.opcode_is_fp;

ICG fpu_icg(.clk(clk), .enable(fpu_clk_enable), .out_clk(fpu_clk));
fpu_module fpu(.clk(fpu_clk), ...);
```

When the decoded instruction isn't a float operation, the entire FPU's clock is suppressed. All flip-flops in the FPU stop toggling — significant power savings, since FPU is often a large block.

**Trade-offs:**

| Property | Fine-grained | Coarse-grained |
|---|---|---|
| Granularity | Per-flop | Per-block |
| Effort | Automatic | Manual / explicit |
| Power savings | 20–30% | Additional 10–20% |
| Risk | Low (synthesis-validated) | Higher (architectural correctness) |
| Coverage | Most flops | Few large blocks |

**Combining both:**

Production designs typically use both:
1. Synthesis adds fine-grained gating throughout.
2. Architects add coarse-grained gating around large idle blocks.

The two are complementary and don't conflict.

**Limit of fine-grained:**

Some flip-flops are truly active every cycle — main pipeline registers, status registers updated continuously. Fine-grained gating doesn't help these. Most ungatable flip-flops are in the critical path; gating them would add latency.

**Limit of coarse-grained:**

Requires knowing when the block is idle. For some blocks (control logic, always-on monitors), this is hard to determine. Coarse gating is easiest for blocks that have well-defined active/inactive periods (peripherals on a bus, accelerators).

**Interview insight:** Knowing both granularities and how they combine shows you've worked with real low-power flows, not just the textbook clock gating.

---

## Intermediate

### Q4. How does the synthesis tool decide where to insert fine-grained clock gating?

**Answer:**

Modern synthesis tools (Synopsys Design Compiler, Cadence Genus) have built-in clock gating insertion. The algorithm:

**1. Identify gating candidates.**

Walk the RTL/netlist looking for flip-flops where the next-state logic is:

```verilog
always @(posedge clk) begin
    if (enable) data_reg <= data_in;
    // (no else clause means data_reg holds its value)
end
```

This pattern says: "register data_reg only changes when enable is true". The synthesis tool can replace it with:
- An ICG cell controlled by enable.
- The original flip-flop, with its D input wired directly to data_in.

**2. Identify equivalent patterns.**

Other patterns also indicate gatable behaviour:

```verilog
always @(posedge clk) begin
    if (enable)
        data_reg <= data_in;
    else
        data_reg <= data_reg;  // explicit hold
end
```

```verilog
assign next = enable ? data_in : data_reg;
always @(posedge clk) data_reg <= next;
```

```verilog
always @(posedge clk) begin
    case (state)
        A: data_reg <= ...;  // changes
        B: ;                  // doesn't change
    endcase
end
```

In each case, the tool can extract an "enable" condition.

**3. Group flip-flops with shared enables.**

Many flip-flops in a register may share the same enable. Inserting one ICG cell for the whole group is more efficient than one per flop. Synthesis groups gatable flops by their enable expression and inserts one ICG per group.

**Threshold:** Tools have a minimum group size (e.g., 4 or 8 flops) below which gating isn't worth the overhead. This is configurable.

**4. Insert ICG cells.**

For each group:
- Insert an ICG cell from the technology library.
- Connect the enable.
- Reroute the gated clock to all flops in the group.

**5. Re-time and re-balance.**

The clock tree synthesis then accounts for the new ICG cells, balancing the gated clock paths.

**User control:**

The user can guide the tool with:

- **`set_clock_gating_style`** — global parameters (minimum group size, ICG cell type, etc.).
- **`insert_clock_gating`** command — explicitly trigger insertion.
- **Don't-touch attributes** — exclude specific paths from gating (e.g., critical path flops).
- **Force clock gating** at specific levels of hierarchy.

**Reports:**

Synthesis tools report:
- Number of gating cells inserted.
- Number of flops gated.
- Estimated power savings.

A typical large design has thousands of ICG cells inserted automatically.

**Pitfalls:**

1. **Glitchy enable.** If the synthesised enable signal has glitches, the ICG cell may produce a glitched gated clock. Synthesis must ensure enables are clean.

2. **Late enable arrival.** The enable must be stable before the clock falling edge. If the enable comes too late, the gating is missed (or worse, the enable changes during the latch's transparent window). Setup constraints apply.

3. **Test mode.** During scan testing, clock gating must be bypassed (otherwise scan can't reach the gated flops). ICG cells have a "test enable" pin that overrides the gating during scan.

**Interview insight:** Knowing the synthesis-level details — enable extraction, ICG grouping, scan bypass — shows real low-power synthesis experience.

### Q5. What is "RTL clock gating" vs "synthesised clock gating"?

**Answer:**

**RTL clock gating** is the practice of writing RTL in a style that explicitly enables clock gating, making it easy for synthesis to insert ICG cells.

**Synthesised clock gating** is what the synthesis tool actually inserts — the physical ICG cells in the gate-level netlist.

**Why the distinction matters:**

RTL gating is what the designer writes; synthesised gating is what the tool produces. A well-written RTL with explicit enables makes synthesis's job easy and produces good gating coverage. Poorly written RTL forces synthesis to either miss opportunities or generate worse code.

**Good RTL for gating:**

```verilog
// Style 1: explicit enable
always @(posedge clk) begin
    if (enable) data_reg <= data_in;
end

// Style 2: ternary on next-state
assign next_data = enable ? data_in : data_reg;
always @(posedge clk) data_reg <= next_data;
```

Both are easily gatable. Synthesis identifies the enable and inserts an ICG cell.

**Bad RTL for gating:**

```verilog
// No enable — flop loads every cycle
always @(posedge clk) data_reg <= data_in;

// Enable buried in the data path
always @(posedge clk) begin
    data_reg <= compute_next(data_reg, input_a, input_b);
end
```

The first is unconditionally clocked — no enable to extract. The second has the enable inside the function `compute_next`, opaque to synthesis. Both miss gating opportunities.

**Best practices:**

1. **Make enables explicit.** Write `if (en)` blocks rather than burying the condition.

2. **Group registers with shared enables.** Many flops sharing one enable is more efficient than each having its own.

3. **Avoid unconditional flops** unless they truly toggle every cycle.

4. **Use FSMs that explicitly load registers only when needed.** State X loads data; states Y and Z don't.

5. **Don't over-optimise.** Some flops are active every cycle. Trying to gate them creates unnecessary complexity.

**Synthesis flags:**

The synthesis tool has reports showing:
- How many flops were candidates for gating.
- How many were actually gated.
- Estimated power saved.

If the gating ratio is low (<50%), the RTL probably wasn't written well for gating. Check the report and refactor.

**Modern alternative — synthesis-level inference:**

Recent synthesis tools (Genus, Design Compiler 2018+) can perform more aggressive gating inference, recognising patterns the user didn't explicitly write. They can even insert gating for unconditionally-clocked flops if the data has long-stable periods.

But hand-written explicit gating is still cleaner and more predictable.

**Interview insight:** A candidate who can write gatable RTL idiomatically — and explain why "if (enable)" patterns matter — shows they understand the synthesis-RTL relationship.

### Q6. What are the costs and risks of clock gating, and how are they mitigated?

**Answer:**

Clock gating is mostly a free win, but it does have costs and risks.

**Costs:**

**1. Area.** Each ICG cell adds a few gates worth of area. For a design with thousands of ICG cells, this is meaningful but typically <2% of total area.

**2. Timing.** The ICG cell introduces an extra delay in the clock path. The downstream gated clock arrives slightly later than the original. This affects clock skew.

**3. Power on the gating cell itself.** The ICG cell has its own internal switching power (the latch and AND gate switch when enable changes). Subtracting this from the savings, gating must save more than it costs.

**4. Setup time on the enable signal.** The enable must be valid before the clock's falling edge — adding a setup constraint to the path that drives enable.

**5. Verification overhead.** Power-aware simulation must model the gating; static checks must verify it.

**Risks:**

**1. Glitchy enables.** If the enable has glitches, the ICG cell can produce a glitched gated clock — causing the downstream flop to capture wrong data on a phantom edge. Mitigation: use latch-based ICG cells (which filter glitches in the right window), and verify enable signals are glitch-free.

**2. Wrong enable.** If the enable is logically wrong (e.g., enabled when it shouldn't be, or vice versa), the design malfunctions. Mitigation: thorough functional verification.

**3. Scan / DFT issues.** During scan testing, gated clocks block scan from reaching the gated flops. ICG cells have a `test_enable` pin that overrides during scan, but it must be wired correctly. Mitigation: DFT signoff includes verifying scan reaches all flops.

**4. Clock skew imbalance.** Different gated branches have different ICG cell counts and delays. The clock tree must balance these for reliable operation. Mitigation: clock tree synthesis (CTS) handles this automatically.

**5. Unused gating.** A poorly-chosen enable that's almost always asserted gives little power savings but pays the area and timing cost. Mitigation: review the gating reports and reject low-coverage gates.

**6. Pessimism in static timing.** Tools may not fully understand the gating's enable signal, leading to overly-pessimistic setup time analysis. Mitigation: declare clock-gating intent properly (`set_clock_gating_check`) so timing tools handle it correctly.

**Mitigations summary:**

1. **Use ICG cells, not raw AND gates** — handles glitches.
2. **Verify enables are clean** — drive directly from a flop, not from combinational logic that could glitch.
3. **Wire test_enable for DFT** — automated by synthesis if configured.
4. **Run power-aware verification** — exercises the gating logic.
5. **Review gating reports** — confirm coverage is high enough to justify the area.
6. **Apply timing constraints** — ensure enables arrive on time.

**When NOT to gate:**

1. **Critical path flops.** Adding ICG to the clock path of a timing-critical flop may push it out of timing.

2. **Always-active registers.** Registers that toggle every cycle (counters, pipeline stages) gain nothing from gating.

3. **Very small gating groups.** A single flop with its own ICG cell doesn't pay back the area cost. Group flops together when possible.

**Interview insight:** A candidate who lists both costs and risks (not just benefits) shows balanced thinking. The "test_enable for scan" detail is a strong production signal.

---

## Advanced

### Q7. What is "clock tree gating" and how does it differ from flop-level gating?

**Answer:**

**Clock tree gating** (also called "branch gating" or "midstream gating") is the practice of inserting clock gating cells in the **clock distribution tree** itself, between the clock root and the leaf flops, rather than at each individual flop.

**Where it sits:**

A clock signal goes from the PLL through buffers and a tree structure (the clock tree) to the leaf flip-flops. Each level of the tree multiplies the load. Buffers and ICG cells can be inserted at any level.

**Flop-level gating:**

```
clk → buffer → ... → buffer → ICG → flop
```

Each flop has its own ICG cell. The clock tree drives the ICG inputs.

**Clock tree gating:**

```
clk → buffer → ICG → buffer → ... → buffer → flop
                 ↑
              gates an entire branch
```

A single ICG cell at a higher level gates an entire branch — many flops at once.

**Power savings:**

- **Flop-level gating:** Saves dynamic power on the gated flop and the immediately preceding clock buffer.
- **Clock tree gating:** Saves dynamic power on the entire branch — all the buffers and all the flops downstream of the gating point.

For a deep clock tree, branch gating saves much more than per-flop gating, because the upstream buffers are typically much larger and consume substantial power.

**Trade-offs:**

**Branch gating advantages:**

1. **More power saved per ICG cell.** Gating one branch saves the buffers + many flops.
2. **Lower clock tree power.** The clock buffers themselves stop switching.

**Branch gating disadvantages:**

1. **Requires architectural-level enable.** The enable must apply to the entire branch — all flops downstream must legitimately be idle simultaneously.

2. **Coarser granularity.** Less flexibility than per-flop gating.

3. **Skew implications.** The gating point must be in the clock tree's symmetric structure; off-balance gating creates skew.

4. **DFT complications.** Test mode must somehow propagate through the gating point.

**When to use:**

- **Block-level idle conditions.** When an entire block is idle, gate its clock at the entry to the block, not at every internal flop.
- **Hierarchical designs.** Module boundaries naturally provide gating points.
- **Power islands.** Each power island typically has its own clock tree branch with a top-level ICG.

**Combining with flop-level gating:**

The two are complementary. Branch gating handles "block is idle" scenarios; flop-level gating handles "this register doesn't need to update this cycle". Use both.

**Synthesis support:**

Modern synthesis tools (Genus, DC) can insert branch-level gating in addition to flop-level. The user specifies enable signals for hierarchical instances, and the tool handles the clock tree implications.

**Interview insight:** Knowing about clock tree gating — and that it can save more than flop-level — shows you've thought about clock tree power, not just flop power. The clock tree is often 30%+ of total dynamic power; gating it matters.

### Q8. How does clock gating interact with multi-cycle paths and false paths?

**Answer:**

A **multi-cycle path** is a logic path that takes more than one clock cycle to propagate. A **false path** is a path that exists in the netlist but is never actually exercised at runtime. Both interact with clock gating in subtle ways.

**Multi-cycle paths:**

Suppose a register loads only every 4 cycles via a clock gating cell:

```verilog
counter <= counter + 1;
if (counter == 4) begin
    big_reg <= some_complex_function(...);
    counter <= 0;
end
```

The combinational logic computing `some_complex_function` has 4 cycles to complete. With clock gating, big_reg's clock is suppressed for 3 out of 4 cycles, then enabled for the 4th.

**Static timing analysis interaction:**

Without explicit hints, the timing tool assumes big_reg captures data every cycle and constrains the path to one cycle of delay. This is overly pessimistic — the path actually has 4 cycles.

The user must declare a **multi-cycle exception** so the tool knows the relaxed timing:

```tcl
set_multicycle_path -setup 4 -from {data_source} -to {big_reg}
set_multicycle_path -hold 3 -from {data_source} -to {big_reg}
```

The tool then sizes big_reg's combinational logic for 4-cycle delay instead of 1, saving power and area (slower gates use less power).

**Interaction with clock gating:**

The clock gating's enable signal also has timing constraints. The enable must reach the ICG cell before the clock falling edge — its own setup constraint. The multi-cycle path declaration applies to the data path, not the enable; the enable still has cycle-by-cycle constraints.

**False paths:**

A false path is a logically impossible path — the netlist contains it, but it can never propagate real data because of constraints elsewhere. Common cases:

1. **Mode-dependent paths.** A bus that's only used in one mode is "false" in the other mode.

2. **Synchronisation paths across clock domains.** The receiver explicitly handles asynchrony; the path itself shouldn't be constrained.

3. **Test-mode-only paths.** Scan paths that exist only in test mode are false in functional mode.

**Static timing handling:**

```tcl
set_false_path -from {bus_signal} -to {register}
```

The tool ignores this path for timing analysis.

**Interaction with clock gating:**

If a path is false, its destination register may also be permanently gated in the relevant mode. Clock gating insertion can be tied to mode signals so that registers in inactive modes are clock-gated.

**The key principle:**

Clock gating is often driven by the same conditions that determine multi-cycle and false paths. Designers should think about all three together:
- "This register is only loaded once per 4 cycles" → multi-cycle path + clock gating.
- "This register is only used in mode A" → false path in mode B + gating in mode B.
- "This register is only used in test mode" → false path in functional mode + gating in functional mode.

Coordinating these gives both correct timing analysis and good power savings.

**Interview insight:** A candidate who connects clock gating to multi-cycle and false paths shows mature understanding. Many beginners treat these as separate topics; in production designs, they're tightly coupled.

### Q9. Describe an unusual clock gating scenario: gating a clock that drives a small synchroniser.

**Answer:**

**The scenario:**

A small block needs to receive a signal from a different clock domain. It uses a 2-stage synchroniser:

```verilog
always @(posedge clk) begin
    sync1 <= async_in;
    sync2 <= sync1;
end
// sync2 is the synchronised version
```

The block is otherwise idle most of the time. Can we clock-gate this synchroniser?

**The naive answer: no.**

The synchroniser must be active to capture the cross-domain signal. Gating it would block the signal from arriving — the receiver would never see the change.

**The subtle answer: yes, with care.**

You can gate the synchroniser if:

1. **The async_in signal is itself gated** at the source side — only changes when there's actually something to communicate.

2. **The receiving block has a way to detect activity** without continuous synchronisation — e.g., the source asserts a wake signal, and the receiving block's clock is enabled in response.

**The wake-up pattern:**

1. The receiving block is in deep sleep, with all clocks gated.
2. The source domain asserts a wake signal.
3. A small "always-on" wake detector (in a separate clock domain or asynchronous) detects the signal.
4. The wake detector enables the receiving block's clock.
5. The synchroniser starts running. After 2-3 cycles, the data signal stabilises.
6. The receiving block processes the request.
7. After the request is done, the receiving block goes back to sleep.

This is called **wake-on-event** clocking. Used heavily in mobile SoCs to keep peripheral blocks asleep until something happens.

**The challenge:**

The wake detector itself must be always-on (or in an always-on domain), because it's the trigger for everything else. It must consume minimal power — typically a single asynchronous latch or simple FSM in an always-on domain.

**Implementation:**

```verilog
// Always-on wake detector
always @* begin
    if (wake_event)
        enable_main_clock = 1'b1;
end

// Main block clock gating
ICG icg(.clk(clk), .enable(enable_main_clock & main_active), .gated_clk(main_clk));

// Synchroniser (in main_clk domain)
always @(posedge main_clk) begin
    sync1 <= async_data;
    sync2 <= sync1;
end
```

When `wake_event` asserts, the main clock turns on, the synchroniser captures the data, the block processes it. After processing, `main_active` deasserts, the clock gates again.

**Verification challenge:**

Wake-on-event designs are tricky to verify. The test must cover:
- Wake from sleep at various times.
- Sync detection of changing async signals.
- Correct re-entry to sleep.
- Latency from event to processing.
- No missed events.

Power-aware simulation models the gated clock and any sync issues.

**Real-world example:**

Mobile SoCs receive interrupts from low-power "always-on" peripherals (touch sensor, accelerometer) while the main CPU is in deep sleep. The interrupt path uses exactly this wake-on-event clocking with a tiny always-on wake detector.

**Interview insight:** A candidate who can describe wake-on-event clocking shows understanding of mobile SoC architecture. This pattern is essential for sub-mW standby in modern mobile chips.

### Q10. What is "data gating" or "operand isolation" and how does it complement clock gating?

**Answer:**

**Data gating** (also called **operand isolation**) prevents data signals from changing when their result isn't needed. It complements clock gating by attacking dynamic power from a different angle.

**Clock gating vs data gating:**

- **Clock gating** prevents flip-flop clocks from toggling — flop output stays stable, flop dynamic power saved.
- **Data gating** prevents combinational logic inputs from changing — gates downstream of the gated input stay at their old values, dynamic power in the entire combinational cone is saved.

**Example — multiplier in a computation pipeline:**

```verilog
// Multiplier always computing, even when result isn't used
assign mult_result = a * b;
always @(posedge clk) begin
    if (use_mult)
        result <= mult_result;
    else
        result <= mult_result + 1;  // some other op
end
```

The multiplier `a * b` runs every cycle, consuming significant dynamic power. Even with clock gating on `result`, the multiplier itself keeps switching — clock gating doesn't help.

**With operand isolation:**

```verilog
// Hold multiplier inputs constant when result isn't used
wire [31:0] gated_a = use_mult ? a : 32'b0;
wire [31:0] gated_b = use_mult ? b : 32'b0;
assign mult_result = gated_a * gated_b;  // doesn't switch when use_mult is 0

always @(posedge clk) begin
    if (use_mult)
        result <= mult_result;
    else
        result <= mult_result + 1;
end
```

Now when `use_mult` is 0, both inputs to the multiplier are 0. The internal nodes of the multiplier stay at their "all zero input" state. They don't toggle. Power saved.

**Why this is needed beyond clock gating:**

Combinational logic doesn't have a clock to gate. Clock gating only stops flip-flop switching — combinational gates downstream of an active flop keep computing as their inputs change. If the result is unused, all that switching is wasted.

Operand isolation is the equivalent of clock gating for combinational logic: stop the inputs from changing, stop the outputs from changing, save power.

**Implementation:**

Either using AND gates (for active-low isolation) or muxes selecting between the active value and a constant. The multiplexer adds a tiny delay but saves significant power downstream.

**Synthesis tool support:**

Genus and Design Compiler can insert operand isolation automatically by analysing which signals feed which results, and which results are used when. Less standardised than clock gating but increasingly common.

**Power impact:**

For multiplier-heavy or arithmetic-heavy designs, operand isolation can save **20–30%** of dynamic power on top of clock gating.

**Cost:**

- **Area:** the isolation muxes add area.
- **Delay:** the muxes add a small delay (typically a few hundred ps) on the data path.
- **Slightly more complex verification** — must check the isolation is correct.

**When to use:**

- Wide arithmetic units (multipliers, dividers).
- Convolution and matrix multiply blocks.
- Any large combinational block whose output is conditionally used.

**Interview insight:** Knowing about operand isolation as a complement to clock gating shows sophisticated low-power knowledge. Most candidates only know about clock gating; operand isolation is a step beyond.
