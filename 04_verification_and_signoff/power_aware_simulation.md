# Power-Aware Simulation — Interview Questions

**Subject:** Low Power Design
**Topic:** Power-Aware Simulation, Corruption, Isolation, Verification
**Difficulty tiers:** Fundamentals / Intermediate / Advanced

---

## Fundamentals

### Q1. What is "power-aware simulation" and why is it different from regular simulation?

**Answer:**

**Power-aware simulation** (also called **low-power simulation** or **PA simulation**) is RTL or gate-level simulation that models the power architecture defined in UPF — including power domains, gating, isolation, retention, and level shifting.

**Regular simulation** assumes everything is always-on. It verifies functional correctness but ignores power.

**Why power-aware is different:**

A power-managed design has behaviour that only manifests under power transitions:

1. **Gated logic loses state** when its supply is removed.
2. **Isolation cells clamp signals** when their domain is gated.
3. **Retention flops preserve state** while others lose it.
4. **Level shifters translate voltages** at boundaries.
5. **Wake-up sequences** must run in order to bring the design back to operational state.

None of this is captured in regular simulation. Power-aware simulation models all of it.

**X corruption — the key mechanism:**

When a power domain is gated off, the simulator drives all signals in that domain to **X** (unknown). This propagates through the logic — anything that reads from a gated signal becomes X.

The X is the simulator saying "I don't know what this is, because the source is unpowered."

**Why X is the right model:**

In real silicon, the gated cells' outputs are floating — at some indeterminate voltage. Different cells will be at different voltages depending on their last state and the leakage paths. Treating this as X in simulation matches the reality.

**X exposes bugs:**

If the design has missing isolation, the X propagates to the always-on domain and breaks logic there. The simulation fails loudly. Without power-aware simulation, the bug would silently produce wrong results — and only manifest in silicon.

**Tools:**

- **Synopsys VCS-NLP / VCS-LP:** native UPF support in VCS.
- **Cadence Xcelium-LP:** Cadence equivalent.
- **Mentor (Siemens) Questa-LP:** Mentor equivalent.

All major simulators support UPF.

**Workflow:**

1. **Compile** the RTL with UPF enabled:
   ```bash
   vcs -upf my_design.upf my_design.v testbench.v
   ```

2. **Run** the simulation. Any UPF-related events (state transitions, isolation activations, retention saves) are logged.

3. **Inspect waveforms** to verify the design's response to power transitions.

4. **Check coverage** to ensure all power scenarios were exercised.

### Q2. What does "corruption" mean in power-aware simulation?

**Answer:**

**Corruption** is the act of forcing all signals in a power-gated domain to X (unknown) when the domain transitions to OFF.

**The corruption rule:**

When a power domain's primary supply transitions from a "good" state to an "off" state:

1. Every flop in the domain has its output set to X.
2. Every combinational signal in the domain becomes X (because its inputs are X).
3. The X propagates to the boundaries.
4. Isolation cells clamp the boundary signals to their specified clamp values, **stopping the X propagation** at the boundary.
5. Beyond the isolation, signals see the clamp value, not X.

**What's preserved:**

1. **Retention flops.** Their shadow latches in the always-on domain hold the saved value. They don't go to X.

2. **Always-on cells.** They keep operating because they have a separate supply.

3. **Domain control logic.** The PMU (in the always-on domain) keeps running.

**On power-up:**

When the supply transitions back to a "good" state:

1. **Non-retention flops are still X.** They were corrupted on power-down and remain X until something defines them.

2. **Retention flops have their saved values** (restored from the shadow latches).

3. **Combinational logic** sees a mix of X and retained values — usually mostly X.

4. **Reset must run** to bring the X-state flops to defined values. This is part of the wake-up sequence.

**Why this is important:**

In real silicon, the cells' behaviour during power-on is undefined until the reset propagates. Power-aware simulation models this faithfully, exposing bugs where:

- Reset isn't applied in the right order.
- A flop is supposed to be retention but isn't tagged.
- Combinational logic depends on a value that wasn't preserved.
- Isolation isn't released at the right time.

**Corruption granularity:**

Corruption happens at the cell level, not the signal level. A flop is "corrupted" — its output goes to X. A wire is corrupted if its driver is corrupted.

This means a wire driven by an always-on cell remains valid even if it crosses through a gated region — the driver's value still propagates.

**Disabling corruption (for debug):**

Sometimes you want to disable corruption during specific tests — e.g., to verify the functional correctness of the post-power-up behaviour without dealing with X propagation.

```tcl
# Disable corruption (debugging only)
set_pa_rule -rule corruption -value off
```

This isn't a normal mode — corruption is essential for catching power bugs. Disable only for specific debug scenarios.

**Interview insight:** A candidate who can describe corruption as the mechanism that exposes power bugs shows real PA simulation experience.

### Q3. How is a power state transition simulated in UPF mode?

**Answer:**

A power state transition is a sequence of events: the power management unit (PMU) commands a transition; the simulator models the resulting changes in supply states, signal values, and corruption.

**Example transition: ACTIVE to DEEP_SLEEP for the GPU domain.**

1. **PMU asserts isolation** for the GPU domain. The isolation enable signal goes active. Isolation cells start clamping their outputs to the configured values.

2. **PMU asserts retention save.** The retention flops capture their current values into the shadow latches. This happens on a clock edge while the domain is still powered.

3. **PMU disables GPU clock.** The clock to the GPU stops toggling.

4. **PMU disables GPU power switches.** The supply to the GPU domain drops to 0. The simulator triggers corruption: all GPU signals (except retention flops and AON cells) go to X.

5. **State is now DEEP_SLEEP for the GPU.** The simulator continues with the GPU in this state.

6. **(Later) PMU enables GPU power switches.** The supply rises (instantly in simulation; gradual in reality).

7. **PMU enables GPU clock.** The clock starts toggling. Non-retention flops are still X.

8. **PMU asserts retention restore.** The retention flops load from their shadow latches.

9. **PMU runs the GPU's reset sequence.** Reset propagates, bringing remaining X flops to defined values.

10. **PMU releases isolation.** The isolation cells stop clamping. Boundary signals now reflect the GPU's actual outputs.

11. **GPU is operational.**

**Simulator events:**

The simulator logs each step, with timestamps. A typical waveform shows:

```
gpu_iso_enable:    _____|‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾|_____
gpu_save:          _____| |__________________
gpu_clk_enable:    ‾‾‾‾‾| |__________________ (then back on)
gpu_power_switch:  ‾‾‾‾‾‾‾‾| |‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾
gpu_state:         ACTIVE | OFF | ACTIVE
gpu_reset_n:       ‾‾‾‾‾‾‾‾‾‾‾‾‾‾| |‾‾‾‾‾‾‾‾‾‾
```

The waveform makes the transition visible. Bugs (out-of-order events, missing steps) are obvious in waveforms.

**Verification scenarios:**

A power-aware test plan covers:

1. **Each power state.** Simulate the design entering each state.

2. **Each transition.** Verify each legal transition completes correctly.

3. **Activity during transitions.** What happens if a request arrives mid-transition? The design must handle it gracefully.

4. **Corner cases:** simultaneous transitions, races, illegal states.

5. **Reset interactions:** the reset signal must interact correctly with power transitions.

6. **Long sleep / wake cycles:** ensure repeated transitions don't accumulate state errors.

**Common bugs found:**

1. **Wrong save/restore order.** Save happens after clock disables → flops don't capture.

2. **Missing retention.** A flop wasn't tagged for retention but is needed → goes to X on wake.

3. **Isolation polarity wrong.** Isolation clamps to 1 when 0 was needed → downstream sees wrong value.

4. **Out-of-order PMU sequence.** Power switches off before isolation asserted → glitches escape.

5. **Reset not deep enough.** Reset only initialises some flops, leaving others X.

**Interview insight:** A candidate who can describe both the test scenarios and the typical bugs shows real verification experience. Generic answers about "simulate the transitions" miss the depth.

---

## Intermediate

### Q4. What is "isolation simulation" and what bugs does it catch?

**Answer:**

**Isolation simulation** is the part of power-aware simulation that models isolation cells: their activation, their clamp values, and their interaction with surrounding logic.

**What it models:**

1. **The isolation cell's transparent mode.** When isolation is not active, the signal passes through unchanged. The cell behaves as a buffer.

2. **The isolation cell's clamp mode.** When isolation is active, the cell forces its output to the clamp value (0, 1, or "latch" — the last value).

3. **The transition between modes.** When the isolation enable signal toggles, the cell switches mode.

**Bugs caught:**

**1. Missing isolation.**

If a signal crosses a power domain boundary without an isolation strategy in UPF, no isolation cell is inserted. When the source domain is gated, the signal goes to X (corruption), and the X propagates to the receiver. The simulation fails with X propagation in the always-on domain — clearly visible in waveforms.

**2. Wrong clamp value.**

If the clamp value is wrong for the protocol, the receiver sees the "wrong" but defined value. For example, if a "request" signal is clamped to 1 instead of 0, the receiver sees a permanent request and may try to process a non-existent transaction.

This is a more subtle bug — no X propagation, but functionally wrong. Caught when the test exercises the gated state and verifies the receiver doesn't act on the clamped signal.

**3. Wrong isolation control.**

If the isolation enable is connected to the wrong signal (e.g., always 0 instead of "active when domain is off"), isolation never activates. The same as missing isolation — X propagates.

Or, if isolation is always active, signals are always clamped — the design never actually communicates with the gated domain.

**4. Timing-related isolation bugs.**

Isolation must be asserted *before* the domain powers off. If asserted after, there's a brief window where the gated cells produce X but the isolation hasn't yet clamped. The X escapes to the receiver.

Power-aware simulation models the order of events. If the test exercises the wrong order, the simulator catches the X propagation.

**5. Isolation cell power.**

Isolation cells must be powered when the gated domain is off. They're typically connected to the always-on supply. If the cell is mistakenly connected to the gated supply, it loses power along with the rest — and stops clamping.

Static UPF checks (separate from simulation) catch this, but simulation also exposes it indirectly when the cell appears to be doing nothing.

**Coverage:**

Power-aware coverage tracks:
- Number of isolation strategies.
- Number that have been activated during simulation.
- Number that have been deactivated.

100% isolation coverage means every isolation strategy has been seen in both modes.

**Tools:**

The major simulators (VCS LP, Xcelium LP, Questa LP) all model isolation. The simulation log shows isolation events:

```
[time 1000] Isolation strategy iso_gpu activated for PD_GPU
[time 1500] Domain PD_GPU powered down — corruption applied
[time 5000] Domain PD_GPU powered up
[time 5500] Isolation strategy iso_gpu released for PD_GPU
```

**Interview insight:** A candidate who can describe both X propagation (missing isolation) and clamp-value bugs (wrong isolation) shows full understanding of what simulation catches.

### Q5. What is "retention simulation" and what bugs does it catch?

**Answer:**

**Retention simulation** models retention flops: their save and restore operations, the shadow latch storage, and the interaction with the surrounding logic.

**What it models:**

1. **The retention flop's normal mode.** When the domain is powered, the flop behaves as a regular D flip-flop.

2. **The save operation.** When the save signal is asserted, the flop's current value is captured into the shadow latch.

3. **The off state.** When the domain is powered down, the main flop is corrupted (X), but the shadow latch keeps its saved value.

4. **The restore operation.** When the domain powers up and the restore signal is asserted, the value from the shadow latch is loaded back into the main flop.

5. **The post-restore mode.** The flop is back in normal operation with the restored value.

**Bugs caught:**

**1. Save signal at the wrong time.**

If save is asserted before the right value is in the flop, the wrong value is saved. For example, save during a busy operation captures intermediate state.

**2. Save signal after clock stops.**

If save is asserted after the clock to the flop is gated, the shadow latch doesn't capture (because the save mechanism uses a clock edge). Wake-up brings back the previous saved value (or initial X if never saved).

**3. Forgetting to save.**

If the design transitions to OFF without asserting save first, the shadow latch holds whatever was there from a previous save (or stale data). Wake-up restores the stale value.

**4. Restore at the wrong time.**

Restore must happen after the supply is stable but before the design starts using the flop. Too early (supply not stable) → wrong load. Too late (logic already running with X) → late correction confuses the design.

**5. Forgetting to restore.**

If restore isn't asserted, the flop stays X after wake-up. Logic that depends on it fails.

**6. Retention flop missing for required state.**

A flop that should preserve state across sleep wasn't tagged for retention. After wake, it's X. Logic that depends on it fails.

This is the most common bug — tag the wrong subset of flops for retention.

**7. Always-on supply for shadow latch is also gated.**

The shadow latch's supply must be always-on. If it's mistakenly connected to a gated supply, the shadow latch loses power and the saved state is corrupted.

This is mostly a static UPF check, but simulation exposes it when the wake-up reveals X.

**Test scenarios:**

A retention test sequence:

1. **Setup:** put the design in a known state.
2. **Modify retained values:** change the contents of retention flops to specific values.
3. **Trigger sleep:** assert save, isolate, gate, etc.
4. **Wait in sleep state:** verify no activity.
5. **Wake-up:** ungate, restore, release isolation.
6. **Verify retained values:** read the retained flops and confirm they have their pre-sleep values.

If the values are wrong, retention is broken somewhere.

**Coverage:**

Retention coverage tracks:
- Number of retention strategies.
- Number where save was successfully exercised.
- Number where restore was successfully exercised.
- Number that had at least one save-restore cycle.

100% retention coverage means every retention strategy has had save and restore tested.

**Interview insight:** A candidate who can list the typical retention bugs (timing of save, missing tag, supply errors) shows real exposure to retention verification.

### Q6. What is the difference between "low-power simulation" and "low-power static checks"?

**Answer:**

These are two complementary methods for verifying power intent.

**Low-power simulation:**

- Dynamic — simulates the design with a testbench.
- Catches bugs that depend on specific sequences of events.
- Requires test stimuli that exercise the power transitions.
- Slow — full simulation runs.
- Coverage-driven — measure what scenarios were exercised.

**Low-power static checks:**

- Static — analyse the design without simulation.
- Catches structural bugs that don't depend on stimuli.
- Runs quickly (minutes for a large design).
- Doesn't need testbenches.
- Comprehensive — checks every cell, every signal, every domain.

**What each catches:**

**Simulation catches:**

- Race conditions in power transitions.
- Functional bugs at specific power states.
- Wrong clamp values that affect functionality.
- Wake-up sequence bugs.
- State inconsistency across transitions.
- X propagation due to missing isolation.

**Static checks catch:**

- Structural completeness: every signal that crosses a domain has isolation.
- Cell-level correctness: every flop in a domain has the right cell type.
- Supply network correctness: every cell's supply matches its domain.
- UPF syntax and consistency: contradictions, missing definitions.
- Always-on coverage: every always-on cell has the right supply.
- Retention completeness: retention flops have proper save/restore wiring.

**Examples:**

Simulation catches: "The receiver of a clamped signal acts on the clamp value, even though it shouldn't."

Static catches: "There's a signal from PD_GPU to PD_AON without any isolation strategy."

The two are complementary — neither alone is sufficient.

**Static check tools:**

- **Synopsys VC LP** (Verification Compiler — Low Power).
- **Cadence Conformal LP**.
- **Mentor Questa LP-CDC** (clock domain crossing also).

These read the UPF and the netlist and produce a report of structural violations. They're typically run at every netlist update.

**Workflow:**

1. **Static check first.** Run after each synthesis or RTL change. Fast, catches structural problems early.

2. **Simulation second.** Run for verification of dynamic behaviour. Slower, exercises the design.

3. **Both before tape-out.** Both must pass before signoff.

**Coverage:**

- **Static check coverage:** 100% — every cell and signal has been checked. The tool finds every violation it can structurally detect.

- **Simulation coverage:** depends on test stimuli. Targeted at 100% via verification planning.

**Interview insight:** A candidate who knows both methods exist and can describe what each catches shows mature verification methodology.

---

## Advanced

### Q7. How do you debug X propagation in a power-aware simulation?

**Answer:**

X propagation in PA simulation usually means something is wrong with the power architecture — missing isolation, incorrect retention, wrong supply, or out-of-order sequencing.

**Diagnostic process:**

**Step 1: Identify the X.**

In the waveform, find the signal that's X when it shouldn't be. Note its time of becoming X.

**Step 2: Trace upstream.**

Walk backward through the netlist:
- Which signal feeds this one?
- Is the source X?
- If yes, repeat upstream.
- If no, the X started here.

**Step 3: Identify the X source.**

Eventually you reach a flop that went to X due to corruption. This is the "ground zero" of the X propagation.

**Step 4: Check the corruption cause.**

The flop went to X because:
- Its power domain was gated off → check if the gating happened at the right time.
- Its supply is incorrect → check the supply connections.

**Step 5: Check for missing isolation.**

The X reached the always-on logic via some path. That path crosses a power domain boundary somewhere. At the boundary:
- Is there an isolation strategy?
- Does it cover this signal?
- Is the strategy active at the right time?

**Step 6: Check for missing retention.**

If the corrupted flop should have retained its value (e.g., it's part of a register file that needs to preserve state), then the retention strategy is missing or wrong.

**Diagnostic tools:**

Modern simulators provide:

1. **X propagation tracing.** Click on an X signal in the waveform and ask "where does this X come from?". The tool walks the dependency chain and highlights the source.

2. **Power domain visualisation.** A visualization of the power domains and their current states. Lets you see which domains are off at any given time.

3. **UPF event log.** Every power-related event (state transition, isolation activation, save/restore) is logged with timestamps. Compare against the X propagation timing.

**Common patterns:**

**Pattern 1: Missing isolation.**

- A signal in PD_GPU goes to X.
- No isolation cell at the boundary.
- The X propagates to PD_AON and beyond.
- **Fix:** add isolation strategy in UPF.

**Pattern 2: Isolation activated too late.**

- Isolation is correct in UPF.
- But the isolation enable activates after the domain is powered down.
- During the gap, X escapes.
- **Fix:** correct the PMU sequence.

**Pattern 3: Retention not applied.**

- A register file should retain across sleep.
- Wake-up shows the registers as X.
- The flops weren't tagged for retention.
- **Fix:** add `set_retention_elements` for the register file.

**Pattern 4: Always-on cell has wrong supply.**

- A cell tagged as AON went to X when its surrounding domain gated.
- The cell is connected to the gated supply, not the AON supply.
- **Fix:** correct the supply connection (a synthesis configuration bug).

**Pattern 5: Reset doesn't clear X.**

- After wake-up, some flops are still X even after reset.
- The reset doesn't reach those flops.
- **Fix:** wire the reset properly.

**Tooling tips:**

- Run with `+UVM_NO_RELNOTES +xprop` to enable strict X propagation reporting.
- Use the simulator's "X-debug" mode to track origins of X values.
- Compare waveforms of "good" runs (functional sim) and "bad" runs (PA sim) to see where they diverge.

**Interview insight:** A candidate who can walk through this debug process — from finding the X to identifying the root cause — shows real PA simulation debugging experience.

### Q8. How does power-aware simulation handle the transition from RTL to gate-level?

**Answer:**

Power-aware simulation can run at both RTL and gate-level, but each level has different fidelity and use cases.

**RTL power-aware simulation:**

- Faster, used for early verification.
- Models power domains, isolation, retention at the abstract RTL level.
- Doesn't have actual cells — corruption is applied at the RTL signal level.
- Useful for catching architectural bugs (wrong transitions, wrong control flow).

**Gate-level power-aware simulation:**

- Slower, more accurate.
- Uses the actual synthesised netlist with isolation cells, retention flops, level shifters.
- Catches synthesis-related bugs (wrong cell types, wrong connections).
- Required for signoff.

**Key differences:**

| Aspect | RTL PA sim | Gate-level PA sim |
|---|---|---|
| Speed | Fast (RTL is small) | Slow (full netlist) |
| Cell models | Abstract (UPF describes intent) | Actual cells |
| Bug coverage | Architectural | Implementation |
| When used | During design | After synthesis |

**Why both:**

RTL catches architectural bugs early, when they're cheap to fix. Gate-level catches implementation bugs after synthesis. Without RTL PA sim, architectural bugs aren't discovered until after the much-slower gate-level simulation, late in the project.

**RTL PA simulation specifics:**

At RTL, there are no isolation cells in the netlist. The simulator needs to *simulate* the behaviour:

1. When the source domain is gated, the simulator drives the source signal to X (corruption).
2. The simulator looks up the isolation strategy in UPF.
3. At the boundary, the simulator inserts a "virtual" isolation behavior — clamping the boundary signal to the strategy's clamp value.
4. The downstream logic sees the clamped value, not X.

The "virtual" isolation is computed by the simulator from the UPF. It models what the eventual gate-level netlist will do.

**Gate-level PA simulation specifics:**

At gate level, the isolation cells are real instances in the netlist. The simulator just uses the cells' Verilog models:

```verilog
module ISO_LO (input I, EN, output O);
    assign O = EN ? I : 1'b0;
endmodule
```

When EN is high, output equals input (transparent). When EN is low, output is 0 (clamped to 0).

The cell's behavior is determined by its standard cell model, not by UPF interpretation. UPF was used at synthesis time to insert the cell; at gate-level simulation, the cell is just there.

**Consistency between RTL and gate-level:**

The same UPF should produce equivalent behaviour at both RTL and gate-level. If RTL simulation passes but gate-level fails (or vice versa), there's a synthesis bug — the gate-level netlist doesn't faithfully implement the UPF intent.

Tools provide cross-checks: run the same test at RTL and gate level, compare the results. Differences indicate a problem in the UPF-to-netlist transformation.

**Migration from RTL to gate-level:**

A typical project flow:

1. **Early:** RTL PA simulation for architectural verification.
2. **Mid-project:** synthesise to gate-level. Run gate-level PA simulation.
3. **Compare:** does the gate-level behaviour match RTL? Investigate differences.
4. **Final:** full gate-level PA verification across multiple corners.

**Common issues at the transition:**

1. **Synthesis didn't insert isolation as expected.** Often due to missing UPF specification or tool configuration.

2. **Library cells don't match UPF.** The library doesn't have a cell that matches the strategy.

3. **Wrong supply connections.** Synthesis connected an AON cell to a gated supply.

4. **Missing retention flops.** Synthesis didn't replace tagged flops with retention variants.

These bugs are caught by gate-level PA simulation but invisible at RTL.

**Interview insight:** A candidate who knows both RTL and gate-level PA simulation, and can describe the migration challenges, shows real flow experience.

### Q9. What is "low-power coverage closure" and how is it managed in a verification project?

**Answer:**

**Low-power coverage closure** is the process of ensuring that the verification has exercised all the power-relevant scenarios required by the verification plan, achieving 100% (or near-100%) on each LP coverage metric.

**Why it's a project activity:**

LP coverage isn't free. Each missing scenario requires a test that explicitly exercises it. Finding what's missing, writing the test, debugging it, and integrating into the regression takes time.

For a real project, LP coverage closure is a multi-week effort done in parallel with functional coverage closure.

**The verification plan:**

Before tests are written, the team creates a **verification plan** that lists every coverage requirement:

- **Functional coverage:** every feature, every corner case.
- **LP coverage:** every power state, every transition, every isolation, every retention.

The plan is a tracking document; each item is "covered" or "not covered" by specific tests.

**Closure process:**

1. **Run regression.** Execute the test suite, collect coverage.

2. **Check coverage report.** Identify items that are not yet covered.

3. **For each missing item:**
   - Identify why it's missing (no test, test exists but isn't reaching the scenario, scenario is unreachable due to design bug).
   - If no test, write one.
   - If test exists but not reaching, modify the test or constraints.
   - If unreachable, escalate as a design issue or close as "won't fix".

4. **Re-run regression.** Verify the new tests cover the missing items.

5. **Iterate** until all items are covered.

**Tracking:**

A coverage dashboard shows:

```
Functional coverage: 87% → 92% → 96% → 99%
LP State coverage:    65% → 80% → 95% → 100%
LP Transition cov:    50% → 70% → 90% → 100%
LP Iso coverage:      75% → 90% → 100%
LP Reten coverage:    80% → 95% → 100%
```

Trends are watched at each weekly review.

**Common LP coverage gaps:**

1. **Rare power states.** A "graceful degradation" state that's only entered on thermal warning. Tests must explicitly create this scenario.

2. **Corner-case transitions.** The transition from "GPU off" to "GPU on while CPU is in deep sleep". Requires a specific stimulus sequence.

3. **Boundary conditions.** Wake immediately during a save (race). Requires precise timing in the test.

4. **Multi-domain interactions.** Two domains transitioning simultaneously. Tests usually transition them serially; combined transitions need explicit testing.

5. **Long-duration scenarios.** Sleep for 1 second of simulated time. Slow but sometimes necessary.

**Resource cost:**

A typical SoC project might allocate:

- 2-3 engineer-months on LP test development.
- 1-2 engineer-months on coverage closure.
- 100+ regression runs to converge on full coverage.

**Tooling support:**

- **VC LP:** Synopsys's verification IP for low-power. Provides built-in coverage models, X propagation checks, and debug tools.

- **Xcelium-LP:** Cadence equivalent, with similar coverage support.

- **Verification IP from third parties** for specific power architectures (PMICs, Power Management ICs).

**Closure criteria for tape-out:**

Most projects require:

- **100% LP state coverage.** Every defined power state must be visited.
- **95–100% LP transition coverage.** Every legal transition must be exercised.
- **100% isolation/retention strategy coverage.** Every strategy must be activated.
- **No unresolved X-propagation warnings.** All X propagations are either explained or fixed.

Anything below these targets is escalated. Tape-out without closure is a major risk.

**Interview insight:** A candidate who has actually managed LP coverage closure shows project leadership in addition to technical knowledge. The discipline of "write the verification plan, track coverage, close systematically" is mature methodology.

### Q10. Describe the trade-off between simulation time and verification thoroughness for power-aware verification.

**Answer:**

Power-aware simulation is significantly slower than functional simulation. Each test takes more wall-clock time. Limited compute resources mean trade-offs.

**Why PA simulation is slower:**

1. **More events to track.** Each cell change is checked against the power state. Each boundary signal needs isolation lookup.

2. **X propagation tracking.** When X propagates, the simulator must track how far it spreads.

3. **Power state machine simulation.** The PMU's state machine and the supply voltage machinery add CPU load.

4. **Larger memory footprint.** UPF data structures, isolation cell models, retention shadow latches.

5. **More waveform data.** Extra signals (isolation enables, retention controls, supply states) to log.

Typical slowdown: PA simulation is **2-5×** slower than equivalent functional simulation.

**Total simulation time:**

A large SoC project may have:

- 1000 functional tests, each 1 hour at ~5 minutes per test in regression mode → ~80 hours.
- 100 PA tests at ~30 minutes each → ~50 hours.

PA tests are fewer but more expensive per test.

**Trade-offs:**

**1. PA simulation only on critical tests.**

Not every functional test needs PA mode. Choose a subset:
- Tests that exercise power transitions.
- Tests that exercise idle/sleep modes.
- Tests covering retention scenarios.

Other tests (functional regression, performance benchmarks) run without PA.

**2. Reduce test duration.**

PA tests don't need full benchmark workloads. They need to exercise specific power scenarios. A 1000-cycle PA test might cover what a 10000-cycle functional test does.

**3. Coverage-driven test selection.**

After establishing baseline coverage, run only tests that contribute to uncovered scenarios. Skip redundant tests.

**4. RTL vs gate-level.**

Run most PA verification at RTL (faster). Run a smaller subset at gate level (slower but verifies post-synthesis correctness).

**5. Parallelism.**

Distribute PA tests across many machines in parallel. EDA tools support this via various job control mechanisms.

**6. Hardware acceleration.**

For very long PA simulations (e.g., booting Linux on the SoC with PA enabled), use emulation (Palladium, ZeBu) instead of software simulation. Much faster — millions of cycles per second instead of thousands.

**7. Strategic checking.**

Don't check every cycle. Use assertion-based checking that fires on power-relevant events. Saves CPU compared to scanning the full waveform.

**Practical balance:**

A typical SoC project balances:

- ~70% of regression: functional, no PA (fast).
- ~20% of regression: PA at RTL (medium speed).
- ~10% of regression: PA at gate level (slow but thorough).

Plus periodic full-coverage runs that include all PA scenarios.

**Tools for managing this:**

Verification dashboards show pass rates and coverage, separated by test category. The team decides which categories to prioritise based on risk.

**Risk acceptance:**

For some scenarios, full verification is impractical. The team explicitly accepts the risk:

- "This rare 5-domain transition combination won't be exercised in simulation. We'll catch any issue in silicon bring-up."

This is risky but sometimes necessary. The decision is documented and reviewed.

**Interview insight:** A candidate who can describe the speed trade-offs and the strategic test selection shows project-management maturity, not just technical knowledge.
