# Low Power Design — Interview Preparation

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Subject: Low Power](https://img.shields.io/badge/Subject-Low%20Power%20Design-blue)](https://en.wikipedia.org/wiki/Low-power_electronics)

## Overview

This repository provides interview preparation material for low-power digital design. Power has become the dominant constraint on modern SoC design — performance per watt determines mobile battery life, datacentre TCO, and the thermal envelope of every shipping chip. Engineers working on SoC, mobile, or HPC silicon are expected to understand power deeply.

The material covers the underlying physics, the techniques used to reduce both dynamic and static power, the IEEE 1801 (UPF) language used to specify power intent, and the verification and signoff considerations needed to ship a low-power design.

## Table of Contents

- [01 Power Fundamentals](#01-power-fundamentals)
- [02 Low Power Techniques](#02-low-power-techniques)
- [03 Power Intent (UPF)](#03-power-intent-upf)
- [04 Verification and Signoff](#04-verification-and-signoff)
- [05 Quizzes](#05-quizzes)
- [How to Use](#how-to-use)
- [Related Repositories](#related-repositories)
- [Contributing](#contributing)

### 01 Power Fundamentals

The physics and equations underlying digital CMOS power consumption.

- `dynamic_vs_static_power.md` — Switching, short-circuit, leakage, sub-threshold, gate leakage
- `voltage_frequency_and_capacitance.md` — CV²f, voltage scaling, activity factor, technology trends
- `power_models_and_estimation.md` — Modeling at RTL and gate level, accuracy vs effort, vector-based estimation

### 02 Low Power Techniques

Architectural, RTL, and physical techniques for reducing power.

- `clock_gating.md` — RTL clock gating, latch-based gating, fine and coarse granularity
- `power_gating_and_islands.md` — Power switches, isolation, retention, sequencing
- `dvfs_and_amvs.md` — Dynamic voltage and frequency scaling, adaptive voltage scaling, AVS

### 03 Power Intent (UPF)

The IEEE 1801 Unified Power Format for specifying power architecture.

- `upf_basics.md` — Power domains, supply nets, power state tables, isolation strategies
- `upf_advanced.md` — Retention, level shifters, multiple voltage corners, hierarchical UPF

### 04 Verification and Signoff

Power verification flows and signoff criteria.

- `power_aware_simulation.md` — Power-aware simulation, corruption semantics, isolation simulation
- `static_checks_and_signoff.md` — UPF checks, retention coverage, IR drop, dynamic IR

### 05 Quizzes

Self-assessment quizzes covering the major topic areas.

- `quiz_fundamentals_and_techniques.md` — Power equations, clock gating, power gating
- `quiz_upf_and_verification.md` — UPF specification and power-aware verification

## How to Use

This repository is structured as a progressive low-power interview course:

1. **Start with fundamentals.** Understanding the physics — what dynamic and static power actually are — is prerequisite for everything else.

2. **Learn the techniques.** Clock gating, power gating, DVFS — the standard tools in every modern SoC. Be able to explain when each applies.

3. **Master UPF.** Modern designs are described in UPF (or its older sibling CPF). Reading and writing power intent is a core skill for any RTL engineer working on power-managed designs.

4. **Verification matters.** A power-managed design that has not been thoroughly verified for power-on/power-off transitions, retention, and isolation will hang in silicon. Power-aware verification is half the battle.

5. **Use the quizzes** to identify weak areas and return to the relevant section.

## Related Repositories

- **[Interview_SoC_Power_Delivery](https://github.com/BrendanJamesLynskey/Interview_SoC_Power_Delivery)** — On-chip power distribution and regulation
- **[Interview_SoC_Architecture](https://github.com/BrendanJamesLynskey/Interview_SoC_Architecture)** — System-level integration
- **[Interview_Power_Supply_Design](https://github.com/BrendanJamesLynskey/Interview_Power_Supply_Design)** — Off-chip power supplies and regulators
- **[Interview_Digital_Hardware_Design](https://github.com/BrendanJamesLynskey/Interview_Digital_Hardware_Design)** — General digital design context

## Contributing

Contributions are welcome. Please ensure:

1. Content is technically accurate and up to date with current low-power practice
2. UPF examples are syntactically correct (compatible with major EDA tools)
3. Equations and physical reasoning are correctly stated
4. Quiz questions reflect realistic interview scenarios

For significant additions, please open an issue first to discuss scope and approach.

## License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.
