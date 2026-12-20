---
title: "I²C Mastery"
description: A six-level roadmap from I²C fundamentals to silicon design, verification, and system architecture
---

# I²C Mastery Roadmap

<div class="pm-topic-header">
  <strong>🔌 I²C (Inter-Integrated Circuit)</strong>
  <div class="pm-topic-meta">
    <span>⏱️ Six levels, Level 1 to Level 6</span>
    <span>📚 Audience: embedded, firmware, hardware, FPGA, ASIC, and validation engineers</span>
  </div>
</div>

---

I²C is a two-wire, multi-device serial bus. This section takes you from the first START condition to designing an I²C controller in RTL, verifying it, and deciding where it belongs in a larger system.

The technical foundation is NXP's I²C specification, UM10204. The Linux I²C subsystem documentation, the SMBus and PMBus specifications, and MIPI I3C extend it. Always check the current revision of each specification before you design to a number from these pages.

## The six levels

| Level | Stage | Focus | Page |
|---|---|---|---|
| 1 | Foundation | Bus architecture, transactions, addressing, speed modes, basic use | [Level 1](level-1-fundamentals.md) |
| 2 | Intermediate | Transaction structure, timing, state machines, clock stretching, arbitration | [Level 2](level-2-protocol.md) |
| 3 | Advanced | Electrical design, PCB layout, level shifting, firmware, measurement | [Level 3](level-3-electrical-firmware.md) |
| 4 | Expert | Multi-controller systems, high-speed mode, topologies, SMBus, PMBus, Linux | [Level 4](level-4-systems.md) |
| 5 | Professional | Controller and target RTL, verification, reliability, silicon flow | [Level 5](level-5-ip-verification.md) |
| 6 | Architect | Electrical modeling, signal integrity, formal methods, performance, I3C | [Level 6](level-6-architect.md) |

The [Level 6 projects and final assessment](projects.md) page lists the 15 capstone projects and the sign-off criteria.

## How the levels build on each other

```
  L1 Bus & transactions ──► L2 Timing & state machines ──► L3 Electrical & firmware
                                                                  │
  L6 Modeling, formal, I3C ◄── L5 RTL, UVM, reliability ◄── L4 Multi-controller & Linux
```

Each level ends with an outcome statement. You are ready to move on when you can do that outcome on real hardware or in simulation, not only when you have read the section.

## Mastery is more than topic coverage

Reading about a topic does not establish mastery. For every Level 6 topic, expect to produce some combination of:

- A specification analysis that cites the clause you relied on.
- A derivation or a calculation you can reproduce with new numbers.
- An RTL or firmware implementation.
- A simulation, a bench measurement, or a verification test.

The five topics below are mandatory for the Level 6 track, because they decide whether an I²C design works in silicon:

1. Protocol corner cases and undefined bus conditions
2. Digital glitch filters and CDC for SDA and SCL
3. Controller microarchitecture
4. Formal verification of arbitration and protocol properties
5. Post-silicon characterization

## Key reference documents

- **NXP UM10204, I²C-bus specification and user manual.** Primary reference for protocol, electrical limits, timing, and UFm. [nxp.com](https://www.nxp.com/docs/en/user-guide/UM10204.pdf)
- **Linux I²C subsystem documentation.** Adapter and client drivers, multiplexers, userspace interfaces, and fault handling. [docs.kernel.org](https://docs.kernel.org/driver-api/i2c.html)
- **SMBus specification.** Standard transaction formats, PEC, timeouts, and SMBALERT#. [smbus.org](https://smbus.org)
- **PMBus specification.** Power-management command set built on SMBus. [pmbus.org](https://pmbus.org)
- **MIPI I3C specification.** Successor two-wire interface with legacy I²C coexistence. [mipi.org](https://www.mipi.org)
- **VESA E-DDC standard** for display EDID access, and **JEDEC** memory standards for SPD and sideband buses.

!!! tip "Pair every page with a bench"
    A logic analyzer or a cheap USB-I²C adapter and a small sensor board cover most of Levels 1 to 3. The Python examples on these pages use the standard library so you can run them without hardware, and the hardware-facing examples note which library they need.
