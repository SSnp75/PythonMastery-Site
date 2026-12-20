---
title: "I²C Level 6 Projects and Assessment"
description: Fifteen capstone projects for the Level 6 track, and the final sign-off criteria for an I²C architect
---

# I²C Level 6 Projects and Final Assessment <span class="pm-badge pm-badge-expert">Level 6</span>

<div class="pm-topic-header">
  <strong>🔌 I²C Mastery</strong>
  <div class="pm-topic-meta">
    <span>Capstone work across Levels 1 to 6</span>
    <span>📚 Prerequisites: <a href="../level-6-architect/">Level 6</a></span>
  </div>
</div>

---

!!! info "Goal"
    Demonstrate Level 6 competence by completing projects that combine several engineering disciplines.

## Project list

| No. | Project | Main disciplines |
|---|---|---|
| 1 | Design an I²C controller from scratch | RTL, FSM, timing |
| 2 | Design an I²C target IP core | RTL, addressing, data handling |
| 3 | Develop a UVM verification environment | Verification, coverage |
| 4 | Formally verify arbitration behavior | Formal methods |
| 5 | Build a transistor-level output-stage model | Analog IC design |
| 6 | Model an I²C bus using SPICE | Circuit simulation |
| 7 | Optimize bus pull-up resistance | Electrical engineering |
| 8 | Build a multi-controller arbitration testbench | Protocol engineering |
| 9 | Develop an automatic bus recovery controller | Reliability engineering |
| 10 | Implement an AXI-Lite-to-I²C controller | SoC architecture |
| 11 | Build a Linux I²C kernel driver | Operating systems |
| 12 | Create an I²C timing-compliance analyzer | Test engineering |
| 13 | Develop a cross-voltage I²C subsystem | Mixed-voltage design |
| 14 | Design a fault-tolerant I²C subsystem | Reliability architecture |
| 15 | Evaluate I²C-to-I3C migration | System architecture |

## Project guidance

Each project needs a written specification, a test plan, a result, and a short write-up that explains each failure you found. Keep the artifacts in a repository, with the seeds, scripts, and captures needed to reproduce each result.

### Projects that start in Python

These projects can begin with the code on the level pages, then move to hardware or RTL:

- **Project 7, pull-up optimization.** Start with the optimizer in the Level 6 page. Verify the resulting rise time on a bench with a scope.
- **Project 8, arbitration testbench.** Extend the exhaustive arbitration check to three controllers and to the ACK bit. Then drive a real testbench with the same stimulus.
- **Project 9, recovery controller.** Write the recovery state machine (bus clear, target reset, controller reset, power cycle) as a model first. Test it against injected stuck-bus faults.
- **Project 12, timing-compliance analyzer.** Parse a captured waveform, measure tLOW, tHIGH, tSU, tHD, and tr, and compare them with the spec table.
- **Project 11, Linux driver.** Start with a client driver for a simple temperature sensor, using the adapter and client structure from the Level 4 page, and test it with `i2c-stub`.

### Projects that need hardware or silicon tools

- **Projects 1, 2, and 10** need an HDL simulator and an FPGA for the final check.
- **Project 3** needs a UVM library and a simulator.
- **Project 4** needs a formal engine.
- **Projects 5 and 6** need an analog simulator and a SPICE model of the pad.
- **Project 13** needs a bench with two rails and a level translator.

## Final mastery assessment

A Level 6 I²C engineer should be able to:

- [ ] Design controller and target hardware from specification to RTL.
- [ ] Perform transistor-level and board-level electrical analysis.
- [ ] Calculate timing and signal-integrity margins.
- [ ] Understand and verify multi-controller arbitration.
- [ ] Develop reliable embedded and Linux drivers.
- [ ] Build formal and simulation-based verification environments.
- [ ] Diagnose difficult faults using oscilloscopes and protocol analyzers.
- [ ] Integrate I²C into complex FPGA, ASIC, and SoC designs.
- [ ] Evaluate compatibility with SMBus, PMBus, and I3C.
- [ ] Architect and validate reliable, production-ready communication subsystems.

Check each item only when you have a result to show for it: a test, a measurement, a proof, or a driver that runs on hardware.

## Recommended focus

Given an interest in chip design, computer architecture, and electrical measurement, focus on Level 4 sections 21 to 27, then Level 6 sections 35 to 42. Those sections connect I²C protocol work to electrical modeling, RTL, clock-domain crossing, formal verification, and performance.

## Mandatory track

For the Level 6 track, do all five mandatory topics:

1. Protocol corner cases (Level 6, section 50)
2. Digital glitch filters and clock-domain crossing (Level 6, sections 41 and 53)
3. Controller microarchitecture (Level 6, section 52)
4. Formal verification (Level 6, section 39)
5. Post-silicon characterization (Level 6, section 60)

**Previous:** [Level 6](level-6-architect.md) · **Back to:** [I²C Mastery](index.md)
