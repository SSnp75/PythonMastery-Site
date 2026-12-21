---
title: "I²C Level 5: Professional IP Design and Verification"
description: Controller and target RTL architecture, filters and CDC, state-machine recovery, UVM verification, protocol compliance, silicon flow, and reliability
---

# I²C Level 5: Professional IP Design and Verification <span class="pm-badge pm-badge-advanced">Level 5</span>

<div class="pm-topic-header">
  <strong>🔌 I²C Mastery</strong>
  <div class="pm-topic-meta">
    <span>Stage: Professional</span>
    <span>📚 Prerequisites: <a href="../level-4-systems/">Level 4</a>, digital design (RTL, FSMs, clock domains)</span>
  </div>
</div>

---

!!! info "Goal"
    Design, verify, and optimize I²C controller and target intellectual-property (IP) blocks. Create and verify I²C IP suitable for FPGA or ASIC integration.

## What you'll learn

- [x] Partition a controller into bit-level, byte-level, and command layers
- [x] Design a glitch filter and a synchronizer for SDA and SCL, and state the trade-offs
- [x] Specify the controller and target FSMs and their recovery paths
- [x] Plan a UVM environment with a monitor, scoreboard, and coverage
- [x] Write checks for protocol compliance from the specification
- [x] Describe the silicon flow from RTL synthesis to silicon bring-up
- [x] Build a fault model for reliability testing

---

## 28. I²C controller RTL architecture

*A controller IP turns register commands into START, address, data, and STOP events on the pins.*

### Hardware architecture

A typical controller has four layers:

```
  Register interface (APB or AXI-Lite)
            │
   Command sequencer  ──►  Byte engine  ──►  Bit engine  ──►  SCL/SDA pads
            │                  │                 │
   TX/RX FIFOs           ACK / data shift    Timing generator, clock divider
```

- **Bit-level engine.** Generates the SCL timing, START, STOP, and single bits. It samples SDA and detects arbitration loss.
- **Byte-level engine.** Shifts eight bits, handles ACK and NACK, and presents a byte to the FIFO.
- **Command sequencer.** Turns a list of commands (write address, write data, read N bytes, STOP) into engine operations.

### RTL specification

Write the specification before the RTL. Include:

- Supported modes and speeds, and the clock divider formula.
- Register map, with the reset value of every bit.
- Interrupt sources and the clear behavior of each.
- Timeout and stretch-limit behavior.
- Reset and low-power behavior.

### Implementation notes

- **Verilog and SystemVerilog.** Use SystemVerilog for interfaces, assertions, and verification. Keep the synthesizable RTL to a conservative subset that every tool accepts.
- **FSM architecture.** Use one-hot encoding for the bit engine when speed matters, and binary or Gray encoding when area matters. Make the error states explicit.
- **Clock-generation logic.** Generate the SCL phases from a divided system clock. Count the phases in system-clock cycles, and reload the counter from the programmed timing registers.
- **START and STOP generation.** Drive SDA while SCL is HIGH, in the right order. Guard against glitches on the SDA output.
- **Address and data shift registers.** Shift on the SCL phase that the spec requires, not on the system clock edge alone.
- **Input sampling.** Sample SDA and SCL after the synchronizer and filter (Level 6, sections 40 and 41).
- **Output control.** Drive open-drain outputs as "pull LOW or release." Never drive HIGH.
- **Arbitration detection.** Compare the driven bit with the sampled SDA while the controller drives HIGH. A mismatch means arbitration is lost.
- **Clock-stretch handling.** After releasing SCL, wait for the sampled SCL to go HIGH before the HIGH phase timer starts.
- **Timeout detection.** Count the stretch time and abort the transaction when the limit is reached.
- **Interrupt generation.** Assert on transaction done, NACK, arbitration lost, timeout, and FIFO thresholds. Keep the sources separate in the status register.
- **Configuration registers.** Hold the divider and timing values. Lock them while a transaction is active.
- **Reset architecture.** Reset the FSMs to idle with SCL and SDA released. A reset in the middle of a transaction must not leave a line driven LOW.
- **Low-power operation.** Gate the clock when idle, and keep a wake path for a START from another controller.

## 29. I²C target RTL architecture

*A target IP matches its address, shifts data in and out, and never holds a line it should release.*

### Datapath and control

- **Address matching.** Compare the received 7-bit address with the configured address, and with the general call address if enabled. Ten-bit addressing needs a second comparison.
- **START and STOP detection.** Detect START and STOP on the sampled lines. A START during a transaction is a repeated START.
- **Receive and transmit datapaths.** Shift in and out, with the ACK decision made at the ninth clock.
- **Read/write state machines.** Separate states for address, receive, transmit, and idle. The R/W bit selects the transmit path.
- **ACK generation.** Drive ACK only when the address matches or the data is accepted. Release SDA otherwise.
- **Clock stretching.** Hold SCL LOW while the register interface or FIFO is not ready. Release it when the data is ready.

### Register interface and FIFOs

- **Register interface.** The target exposes registers through the bus or a local bus, with a clear policy for reads while a write is in progress.
- **FIFO architecture.** Choose the FIFO depth from the worst-case burst and the software response time.
- **Buffer management.** Handle FIFO overflow by NACKing or stretching. Document which one the IP uses.
- **General call support.** Respond to address `0x00` and handle the second byte as a command.
- **Ten-bit addressing.** Recognize the `11110` prefix, match the second byte, and handle the repeated START case.
- **Target reset behavior.** Reset the target FSM, flush the FIFOs, and release SDA. Document whether the register map resets.
- **Timing closure.** Meet setup and hold on the sampled inputs, and meet the output timing for open-drain pads.

## 30. I²C IP integration

*A controller in a SoC connects to the system bus, shares clocks and resets with other blocks, and exposes its pins through the pad ring.*

### Bus interfaces

- **APB-connected controllers.** Simple, low-speed register access. The most common choice for peripheral I²C.
- **AHB integration.** Useful when the controller needs burst access or a DMA path.
- **AXI-Lite integration.** A common choice in FPGA and SoC designs. Write the bridge from AXI-Lite to the internal register bus carefully, because the response channel must stay in order.

Project 10 on the [projects page](projects.md) builds an AXI-Lite-to-I²C controller.

### Integration concerns

- **Register-map architecture.** Keep one source of truth, generated from a spec file, so software and hardware match.
- **Interrupt interfaces.** One interrupt per block, or one per source, depending on the interrupt controller.
- **DMA interfaces.** Request and acknowledge signals, with a threshold that matches the FIFO.
- **Clock-domain crossing.** The bus clock and the I²C timing clock are usually different. Section 41 covers the crossing.
- **Reset-domain crossing.** Assert and release each reset in a known order, and synchronize deassertion.
- **FIFO implementation.** Use an asynchronous FIFO when the two clock domains differ.
- **Clock gating and power gating.** Gate the clock when idle. Power gating needs isolation on the pads and a retention plan for the registers.
- **Pin multiplexing.** The I²C function shares pads with GPIO. The default state after reset must release both lines.
- **Multi-instance integration.** Give each instance a unique base address, interrupt, and clock tree leaf.
- **SoC subsystem integration.** Connect the instance to a pad ring with an open-drain cell and the required ESD protection.

## 31. I²C verification methodology

*Verification proves the IP obeys the protocol, not only that a few tests pass.*

### Layers of verification

- **RTL simulation.** Run directed tests first, then constrained-random tests.
- **SystemVerilog testbenches.** A driver, a monitor, and a scoreboard around the DUT.
- **UVM architecture.** Agents for the controller and the target, a sequencer for each, and an environment that connects them.
- **I²C verification agents.** One agent drives the bus at the transaction level, and a monitor reconstructs the transactions from the pins.
- **Bus functional models (BFMs).** Pin-accurate models of a target or controller, used when a full UVM environment is too heavy.
- **Protocol monitors.** Check every START, STOP, ACK, and timing rule on the pins.
- **Transaction scoreboards.** Compare what the controller sent with what the reference model expects.
- **Reference models.** A simple model of the target's register behavior, written separately from the DUT.
- **Functional coverage.** Cover address types, R/W, lengths, speeds, stretch, arbitration, and error cases.
- **Code coverage.** Line, branch, toggle, and FSM coverage on the RTL.
- **Assertion-based verification.** Assertions for protocol rules on the pins, such as "SDA changes only while SCL is LOW, except for START and STOP."
- **Randomized testing and constrained-random testing.** Randomize addresses, lengths, and gaps, with constraints that keep the traffic legal.
- **Error injection.** Inject NACK, a stuck line, a stretch timeout, and an arbitration loss, and check the recovery.
- **Regression testing.** Run the full suite after each change, with seeds recorded so failures reproduce.

### A verified reference model

A simple way to check an input filter is a cycle-level model. The model below is a two-flop synchronizer followed by a 3-sample majority filter. The test checks that a one-cycle LOW glitch does not reach the output, and that a sustained LOW does.

```python
class SpikeFilter:
    def __init__(self, depth=3):
        self.depth = depth
        self.s1 = self.s2 = 1
        self.window = [1] * depth
        self.out = 1

    def clock(self, pin):
        self.s2, self.s1 = self.s1, pin
        self.window = self.window[1:] + [self.s2]
        ones = sum(self.window)
        if ones * 2 > self.depth:
            self.out = 1
        elif ones * 2 < self.depth:
            self.out = 0
        return self.out

f = SpikeFilter(depth=3)
outs = [f.clock(p) for p in [1, 1, 1, 1, 0, 1, 1, 1, 1, 1, 1, 1]]
assert 0 not in outs                     # the glitch never reaches the output

f2 = SpikeFilter(depth=3)
outs2 = [f2.clock(p) for p in [1]*4 + [0]*8]
print(outs2)                             # [1, 1, 1, 1, 1, 1, 0, 0, 0, 0, 0, 0]
```

In this model, a sustained LOW reaches the output two clocks after the input falls. The model's output shows that delay directly. Use the model as the golden reference for the RTL testbench, and compare cycle by cycle.

## 32. Protocol compliance verification

*Each rule in the specification becomes a check, and coverage closes when every rule has a passing test.*

| Check | What it proves |
|---|---|
| START-condition checks | SDA falls while SCL is HIGH, with the required setup |
| STOP-condition checks | SDA rises while SCL is HIGH, after the required setup |
| Repeated START checks | A repeated START is legal only after a SCL-LOW period |
| Data setup and hold | SDA is stable for tSU;DAT before SCL rises, and held for tHD;DAT |
| Clock HIGH and LOW time | tHIGH and tLOW meet the mode minimums |
| ACK/NACK | The ninth bit is driven correctly for each byte |
| Arbitration | The loser releases the bus, and the winner's data is intact |
| Clock stretch | The controller waits for SCL to rise, and the target's stretch is respected |
| Seven-bit and ten-bit addressing | Each address form is legal and decoded |
| Reserved address handling | The IP does not respond to reserved addresses unless configured to |
| High-speed mode checks | Entry sequence, current-source pull-up use, and exit to Fm |
| Bus clear | Nine SCL pulses release a stuck SDA |
| Reset behavior | Reset releases both lines and returns the FSMs to idle |
| Illegal sequence testing | Illegal transitions are detected and reported |
| Protocol coverage closure | Every rule above has a coverage bin that is hit |

### Coverage closure

Coverage closes when the coverage report shows every bin hit, and every bin that was excluded has a written reason. An excluded bin without a reason is a gap.

## 33. Silicon implementation

*The RTL becomes a netlist, the netlist is placed and routed, and the result is checked for timing, layout, and power.*

### Synthesis and timing

- **RTL synthesis.** Map the RTL to library cells, under the target clock period.
- **Timing constraints.** Define the clocks, the generated SCL timing paths, and the false paths between clock domains.
- **Static timing analysis (STA).** Check setup and hold on every path, at every corner.
- **Input-delay and output-delay constraints.** Set them from the external bus timing, including the pad delay.

### Pads and physical design

- **IO pad selection.** Choose an open-drain pad with the right drive strength and slew for the mode.
- **Open-drain pad integration.** The pad releases the line when its output is HIGH. Check the pad's pull-down current and the tolerance for the external pull-up voltage.
- **Pad capacitance.** The pad adds to the bus capacitance budget, so include it in the electrical model.
- **Physical design.** Place the I²C logic near its pads, and keep the sampling flops close to the input buffers.
- **Routing parasitics.** Extract the RC for the sampled inputs, and rerun timing with extracted delays.
- **Clock-tree considerations.** The I²C timing clock is usually slow, so the clock tree matters less than for the core logic. Still check skew between the timing clock and the bus clock.
- **Power optimization.** Clock-gate the idle logic and reduce switching in the shift register.

### Verification after layout

- **Physical verification.** Design rule checking (DRC) and layout-versus-schematic (LVS) checks on the pad and core layout.
- **Post-layout simulation.** Rerun the regression on the extracted netlist.
- **Process-voltage-temperature (PVT) corners.** Check timing and function at the slow, typical, and fast corners, at low and high voltage and temperature.
- **Silicon bring-up.** Start with a scan of the register map, then a single write and read, then the full suite. The Level 6 page covers post-silicon characterization in detail.

## 34. Reliability engineering

*Reliability work lists the ways a bus can fail, adds a detection or recovery path for each, and tests every one.*

### Failure modes

- **Bus lock-up.** A device holds a line LOW indefinitely.
- **SDA stuck LOW.** The usual cause is a target in the middle of a byte when the controller reset. The fix is bus clear.
- **SCL stuck LOW.** A target stretches forever, or a short holds the clock.
- **Missing acknowledgment.** A target that is busy, absent, or in the wrong state.
- **Unexpected reset.** A reset in the middle of a transaction, from a brownout or watchdog.
- **Power sequencing faults.** A device powers up while the bus is driven, and latches up or drives a line.
- **Hot-plug failures.** An insertion causes a glitch or a stuck line.
- **Intermittent connectivity.** A marginal connector or a cold solder joint.
- **EMI-induced errors.** Noise on SDA or SCL causes false edges.
- **ESD effects.** A strike damages the pad or leaves a leaky clamp.
- **Brownout recovery.** The device resumes in an unknown state after a voltage dip.

### Recovery escalation

```mermaid
flowchart TD
    A[Transaction fails] --> B{SDA or SCL held LOW?}
    B -- No --> C[Retry with bounded backoff]
    B -- Yes --> D[Send up to nine SCL pulses]
    D --> E{Both lines released?}
    E -- Yes --> F[Send STOP, then retry]
    E -- No --> G[Reset the target]
    G --> H{Bus free now?}
    H -- Yes --> F
    H -- No --> I[Reset the controller, then power-cycle the device]
```

### Mitigations

- **Fault logging.** Record the type and time of each error, so field failures can be analyzed.
- **Watchdog integration.** A watchdog resets a stuck driver. It must not reset in the middle of a legal long stretch.
- **Recovery state machines.** Escalate from bus clear, to target reset, to controller reset, to power cycle (section 54).
- **Reliability stress testing.** Run long transaction loops with temperature, voltage, and noise stress.
- **Long-duration validation.** Run the bus for days, and count errors per million transactions.

## Worked example: filter RTL, simulated

The filter above also exists as synthesizable RTL. This version is written in Amaranth, a Python hardware description language with a built-in simulator. It was tested with Amaranth 0.5.10. The output is combinational from the registers, which gives the same two-clock latency as the Python model.

```python
from amaranth import Module, Signal, Elaboratable
from amaranth.sim import Simulator

class SpikeFilter(Elaboratable):
    """Two-flop synchronizer, then a combinational 3-sample majority vote."""
    def __init__(self):
        self.pin = Signal(reset=1)
        self.out = Signal(reset=1)

    def elaborate(self, platform):
        m = Module()
        s1 = Signal(reset=1)
        s2 = Signal(reset=1)
        w1 = Signal(reset=1)
        w2 = Signal(reset=1)
        m.d.sync += [s1.eq(self.pin), s2.eq(s1), w1.eq(s2), w2.eq(w1)]
        m.d.comb += self.out.eq((s2 + w1 + w2) >= 2)
        return m

def run(pin_levels):
    dut = SpikeFilter()
    sim = Simulator(dut)
    sim.add_clock(1e-8)
    trace = []
    async def bench(ctx):
        for level in pin_levels:
            ctx.set(dut.pin, level)
            await ctx.tick()
            trace.append(ctx.get(dut.out))
    sim.add_testbench(bench)
    sim.run()
    return trace

glitch = [1, 1, 1, 1, 0, 1, 1, 1, 1, 1, 1, 1]
assert 0 not in run(glitch)                     # one-cycle glitch is rejected

sustained = [1, 1, 1, 1] + [0] * 8
out = run(sustained)
assert out.index(0) - 4 == 2                    # output falls two clocks after the input
```

Simulation results: the glitch output stays at 1 for all twelve cycles. The sustained LOW reaches the output at index 6, which is two clocks after the input falls at index 4.

!!! note "Verilog export"
    Amaranth can export Verilog through Yosys. On this Windows setup, Yosys found the Amaranth export path but rejected its RTLIL input, so no Verilog file was generated. The Amaranth source and its simulation are verified. A full controller needs the same treatment before it can be called verified RTL.

## Additional Level 5 topics

### 53. Digital filter and noise rejection

- **Digital deglitch filters.** A synchronizer and a majority or consecutive-sample filter (the Python model above).
- **Analog spike suppression.** A spike filter on the pad input, before the digital logic. Fast-mode and Fast-mode Plus require suppression of spikes up to 50 ns.
- **Oversampling and sampling frequency.** Sample at a rate high enough to see the spike, but not so high that the filter latency breaks the timing budget.
- **Filter effects on START and STOP detection.** The filter delays START and STOP detection, which can move the target's edge check.
- **Clock-stretch detection latency.** The controller sees a release of SCL only after the filter delay.
- **Asymmetric filtering.** A filter can use different thresholds for rising and falling edges.
- **Metastability and timing margin.** Covered in section 41.
- **Filter verification.** Use the reference model and inject glitches at each width.

### 54. State-machine recovery and robustness

- **Recovery from incomplete transactions.** Reset the FSM to idle, release SDA and SCL, and report the error.
- **Invalid state transitions.** Detect an impossible state, and reset to the safe state.
- **Controller-reset and target-reset recovery.** Each reset path must leave the bus in a known state.
- **Bus-clear state machine.** Send up to nine SCL pulses, check SDA after each pulse, and send STOP when SDA is released.
- **Clock-pulse recovery.** Use the controller's clock to free a target stuck in a byte.
- **Timeout-based recovery.** Use the stretch and bus timeouts as triggers.
- **Recovery after arbitration loss.** The loser waits for a free bus, then retries.
- **Watchdog supervision and power interruption.** Covered in section 34.
- **Recovery escalation policy.** Try the least disruptive fix first.
- **Error-state logging and recoverability verification.** Log each error, and test each recovery path with an injected fault.
- **Post-reset synchronization.** Wait for the target to be ready before the first transaction.

### 55–60. Dedicated system and silicon chapters

**55. Behavioral modeling.** Transaction-level models for system simulation, analog behavioral models for the electrical view, co-simulation between the two, reference models for verification, and virtual prototypes for software development before silicon.

**56. Bridge architecture.** I²C-to-SPI, I²C-to-UART, I²C-to-USB, APB-to-I²C, address translation, and buffered bridging. A bridge must preserve transaction order and report errors upstream.

**57. Hot-plug engineering.** Live insertion, precharge of the connector pins before signals connect, staggered connection order, bus isolation, inrush control, and power sequencing across the connector.

**58. Interoperability.** Cross-vendor validation with several device families, timing tolerance tests, interoperability matrices, and mixed-speed compatibility.

**59. Design for test (DFT).** Scan integration for the digital logic, boundary scan (JTAG) access to the pads, at-speed tests that run I²C at full speed on the tester, ATE development, and production screening.

**60. Post-silicon validation.** Silicon bring-up, characterization across PVT, failure analysis, errata management, and silicon revisions. Section 60 of the Level 6 page covers post-silicon characterization in more depth.

---

## Complete topic checklist

### 28. I²C Controller RTL Architecture

- **Hardware architecture:** The partitioning into register interface, sequencer, byte engine, and bit engine.
- **Controller RTL specification:** Written requirements, including modes, registers, interrupts, and reset behavior.
- **Verilog implementation:** RTL in the Verilog-2001 subset.
- **SystemVerilog implementation:** RTL and verification code in SystemVerilog.
- **FSM architecture:** State encoding, error states, and transitions.
- **Clock-generation logic:** Produces SCL phases from the divided clock.
- **START-generation logic:** SDA falls while SCL is HIGH, with setup and hold.
- **STOP-generation logic:** SDA rises while SCL is HIGH, then the bus is idle.
- **Address-generation logic:** Builds the address byte with R/W.
- **ACK/NACK detection:** Samples SDA in the ninth clock.
- **Data-shift registers:** Shift bits on the correct SCL phase.
- **Input sampling:** Samples SDA and SCL after synchronizers and filters.
- **Output control:** Drives open-drain outputs as pull LOW or release.
- **Arbitration detection:** Compares driven and sampled values while HIGH.
- **Clock-stretch handling:** Waits for SCL to rise before the HIGH timer starts.
- **Timeout detection:** Aborts on a stretch or bus timeout.
- **Interrupt generation:** Separate interrupt sources and status bits.
- **Configuration registers:** Hold dividers and timing, locked during transfers.
- **Reset architecture:** Reset to idle with both lines released.
- **Low-power operation:** Clock gating and a wake path.

### 29. I²C Target RTL Architecture

- **Address matching:** Compares the address with the configured address and general call.
- **START detection:** Detects START on the sampled lines.
- **STOP detection:** Detects STOP on the sampled lines.
- **Receive datapath:** Shifts in data and handles ACK.
- **Transmit datapath:** Shifts out data and samples the controller's ACK.
- **ACK generation:** ACKs only when the address matches or data is accepted.
- **Read/write state machines:** Separate paths for read and write transactions.
- **Clock stretching:** Holds SCL LOW while the device is not ready.
- **Register interface:** Exposes registers on a local bus, with a defined read-during-write policy.
- **FIFO architecture:** Depth set from the worst burst and the software response time.
- **Buffer management:** Overflow behavior, by NACK or stretch.
- **General Call support:** Responds to 0x00 and handles the second byte.
- **Ten-bit addressing:** Decodes the prefix and second byte.
- **Target reset behavior:** Resets the FSM, flushes FIFOs, and releases SDA.
- **Timing closure:** Meets setup, hold, and output timing.

### 30. I²C IP Integration

- **APB-connected I²C controllers:** Simple register access for peripherals.
- **AHB integration:** Burst-capable bus connection, useful with DMA.
- **AXI-Lite integration:** Common in FPGA and SoC designs, with an ordered response path.
- **Register-map architecture:** One source of truth, generated for hardware and software.
- **Interrupt interfaces:** Interrupt lines to the interrupt controller.
- **DMA interfaces:** Request and acknowledge signals matched to FIFO thresholds.
- **Clock-domain crossing:** Crossings between the bus clock and the timing clock.
- **Reset-domain crossing:** Reset release synchronized to each clock domain.
- **FIFO implementation:** Asynchronous FIFOs across clock domains.
- **Clock gating:** Gate the clock when idle.
- **Power gating:** Switch off the block with isolation and retention.
- **Pin multiplexing:** I²C shares pads with GPIO, and the default state releases the lines.
- **Multi-instance IP integration:** Unique base addresses, interrupts, and clock leaves per instance.
- **SoC subsystem integration:** Connects to the pad ring with open-drain cells and ESD protection.

### 31. I²C Verification Methodology

- **RTL simulation:** Runs the design with test stimulus.
- **SystemVerilog testbenches:** Drivers, monitors, and scoreboards around the DUT.
- **UVM architecture:** Agents, sequencers, environments, and phases.
- **I²C verification agents:** Drive and monitor the bus at transaction level.
- **Bus functional models:** Pin-accurate models of a controller or target.
- **Protocol monitors:** Check each rule on the pins.
- **Transaction scoreboards:** Compare actual and expected transactions.
- **Reference models:** Independent models of target behavior.
- **Functional coverage:** Bins for address types, lengths, speeds, stretch, arbitration, and errors.
- **Code coverage:** Line, branch, toggle, and FSM coverage.
- **Assertion-based verification:** Assertions on protocol rules.
- **Randomized testing:** Random legal stimulus.
- **Constrained-random testing:** Random stimulus within legality constraints.
- **Error injection:** Deliberate NACK, stuck line, timeout, and arbitration loss.
- **Regression testing:** Repeated runs after each change, with recorded seeds.

### 32. Protocol Compliance Verification

- **START-condition checks:** SDA falls while SCL is HIGH.
- **STOP-condition checks:** SDA rises while SCL is HIGH.
- **Repeated START checks:** Legal only after a SCL-LOW period.
- **Data setup verification:** tSU;DAT met before SCL rises.
- **Data hold verification:** tHD;DAT met after SCL falls.
- **Clock HIGH-time checks:** tHIGH meets the mode minimum.
- **Clock LOW-time checks:** tLOW meets the mode minimum.
- **ACK/NACK verification:** The ninth bit is correct for each byte.
- **Arbitration verification:** The loser releases, and the winner's data is intact.
- **Clock-stretch verification:** The controller waits, and the target's stretch is respected.
- **Seven-bit addressing:** Legal and decoded.
- **Ten-bit addressing:** Legal and decoded.
- **Reserved address handling:** The IP ignores reserved addresses unless configured otherwise.
- **High-speed mode checks:** Entry, data, and exit.
- **Bus-clear verification:** Nine SCL pulses release a stuck SDA.
- **Reset behavior:** Reset releases both lines and returns to idle.
- **Illegal sequence testing:** Illegal transitions are detected and reported.
- **Protocol coverage closure:** Every rule has a coverage bin hit, or a written exclusion.

### 33. Silicon Implementation

- **RTL synthesis:** Maps the RTL to library cells.
- **Timing constraints:** Clocks, generated paths, and false paths.
- **Static timing analysis:** Setup and hold checks on all paths and corners.
- **Input-delay constraints:** External input timing, including pad delay.
- **Output-delay constraints:** External output timing requirements.
- **IO pad selection:** Open-drain pad with the right drive and slew.
- **Open-drain pad integration:** The pad releases on HIGH and pulls LOW.
- **Pad capacitance:** Adds to the bus budget.
- **Physical design:** Place and route, with sampling flops near the input buffers.
- **Routing parasitics:** RC extraction, then timing with extracted delays.
- **Clock-tree considerations:** Skew between the timing clock and the bus clock.
- **Power optimization:** Clock gating and reduced switching in the shift register.
- **Physical verification:** DRC and LVS on the layout.
- **Design rule checking:** Layout rules from the foundry.
- **Layout-versus-schematic verification:** The layout matches the netlist.
- **Post-layout simulation:** Regression on the extracted netlist.
- **Process-voltage-temperature corners:** Timing and function at slow, typical, and fast corners.
- **Silicon bring-up:** Power, clock, register scan, single transaction, then full traffic.

### 34. Reliability Engineering

- **Bus lock-up:** A line held LOW indefinitely.
- **SDA stuck LOW:** Usually a target mid-byte at controller reset. Fix with bus clear.
- **SCL stuck LOW:** A target stretching forever, or a short.
- **Missing acknowledgment:** A target that is busy, absent, or in the wrong state.
- **Unexpected reset:** A reset mid-transaction from a brownout or watchdog.
- **Power sequencing faults:** A device powers up while the bus is driven.
- **Hot-plug failures:** A glitch or stuck line on insertion.
- **Intermittent connectivity:** A marginal connector or cold joint.
- **EMI-induced errors:** False edges from noise.
- **ESD effects:** Damaged pads or leaky clamps.
- **Brownout recovery:** Resuming in an unknown state after a voltage dip.
- **Fault logging:** Record the type and time of each error.
- **Watchdog integration:** Reset a stuck driver without cutting off legal long stretches.
- **Recovery state machines:** Escalate from bus clear to reset to power cycle.
- **Reliability stress testing:** Long transaction loops at temperature, voltage, and noise stress.
- **Long-duration validation:** Days of traffic, with errors counted per million transactions.

### 53. Digital Filter and Noise Rejection Design

- **Digital deglitch filters:** Synchronizer and majority or consecutive-sample logic.
- **Analog spike suppression:** Suppresses spikes up to 50 ns in Fast-mode and Fast-mode Plus.
- **Majority-voting filters:** Output changes when most recent samples agree.
- **Consecutive-sample filters:** Output changes after N equal samples in a row.
- **Programmable filter thresholds:** Filter depth or threshold set by register.
- **Oversampling:** Sampling faster than SCL to see short spikes.
- **Sampling frequency selection:** High enough to catch spikes, low enough to keep latency in budget.
- **Filter-induced propagation delays:** Added to the timing budget.
- **Filter effects on START detection:** Delayed START detection.
- **Filter effects on STOP detection:** Delayed STOP detection.
- **Clock-stretch detection latency:** Delay between SCL release and the sampled rise.
- **Asymmetric filtering:** Different thresholds for rising and falling edges.
- **Metastability interactions:** Covered with the synchronizer (Level 6, section 41).
- **Timing margin degradation:** Lost setup or hold margin from filter delay.
- **RTL filter implementation:** The filter in synthesizable RTL.
- **Filter verification:** Check against the reference model with glitches at each width.
- **PVT effects on analog filters:** Spike width varies with process, voltage, and temperature.
- **Hardware characterization:** Measure the filter on silicon.

### 54. State-Machine Recovery and Robustness

- **Recovery from incomplete transactions:** Reset to idle, release lines, report.
- **Invalid state transitions:** Detect impossible states and return to a safe state.
- **Controller-reset recovery:** The bus is left in a known state after reset.
- **Target-reset recovery:** The controller detects the reset and restarts cleanly.
- **Bus-clear state machine:** Clock, check SDA, then STOP.
- **Clock-pulse recovery mechanisms:** Clock the stuck device through the current byte.
- **Timeout-based recovery:** Stretch and bus timeouts trigger recovery.
- **Recovery after arbitration loss:** Wait for the bus and retry.
- **Watchdog supervision:** A supervisor resets a hung driver.
- **Recovery after power interruption:** Restore state after a power dip.
- **Persistent-bus-fault handling:** Escalate when recovery fails repeatedly.
- **Recovery escalation policies:** Try the least disruptive action first.
- **Error-state logging:** Keep each error with context.
- **Recoverability verification:** Inject each fault and check the recovery.
- **Post-reset synchronization:** Wait for the device to be ready before the first transaction.

### 55. Behavioral Modeling

- **Transaction-level models:** Models at the level of transactions, for system simulation.
- **Analog behavioral models:** Voltage and timing models of pads and buses.
- **Co-simulation:** Digital and analog simulators run together.
- **Reference models:** Models used as the golden reference in verification.
- **Virtual prototypes:** Software-runnable models of the hardware before silicon.

### 56. Bridge Architecture

- **I²C-to-SPI:** A bridge that turns I²C commands into SPI transfers.
- **I²C-to-UART:** A bridge that carries serial data over I²C.
- **I²C-to-USB:** A USB device exposing an I²C controller to a host.
- **APB-to-I²C:** A bus bridge from the SoC bus to an I²C controller.
- **Address translation:** Maps bridge addresses to downstream addresses.
- **Buffered bridging:** Buffers requests and responses, with a defined ordering rule.

### 57. Hot-Plug Engineering

- **Live insertion:** Connecting a device while the system runs.
- **Precharge:** Connecting ground and power first, so signals do not glitch.
- **Staggered connections:** Connector pins engage in a defined order.
- **Bus isolation:** Switches keep an inserting device off the bus until it is ready.
- **Inrush effects:** Current surge when a device's capacitors charge.
- **Power sequencing:** Rail order during insertion.

### 58. Interoperability

- **Cross-vendor validation:** Test with devices from several vendors.
- **Timing tolerance:** Check that a device works at the edges of the timing limits.
- **Interoperability matrices:** A table of device pairs and results.
- **Mixed-speed compatibility:** Fm and Hs or Fm+ devices on one bus.

### 59. Design for Test

- **Scan integration:** Scan chains that let the digital logic be tested.
- **Boundary scan:** JTAG cells on the pads, for board-level tests.
- **JTAG access:** The test access port to the I²C block.
- **At-speed tests:** Testing at the functional clock rate.
- **ATE development:** Automatic test equipment programs for production.
- **Production screening:** Tests that screen out defective parts.

### 60. Post-Silicon Validation

- **Silicon bring-up:** The first power-up and functional checks.
- **Characterization:** Measuring limits across PVT.
- **PVT testing:** Testing at corners of process, voltage, and temperature.
- **Failure analysis:** Finding the physical or logical cause of a failure.
- **Errata management:** Documenting and tracking known silicon issues.
- **Silicon revisions:** Each revision retested against the errata.

## Self-check

1. Why does a two-flop synchronizer reduce metastability failures?

    ??? success "Answer"
        The first flop may go metastable. The second flop samples it one full clock later, which gives the first flop time to resolve.

2. In the three-sample filter model, how many clocks after the input falls does the output fall?

    ??? success "Answer"
        Two clocks. The synchronizer adds one, and the majority vote over the window adds one more.

3. What does bus clear do, and when do you stop?

    ??? success "Answer"
        It sends up to nine SCL pulses so a target stuck mid-byte can finish its byte and release SDA. Then the controller sends STOP. If SDA stays LOW after nine pulses, escalate to a target reset.

4. What must a coverage report show for an excluded bin?

    ??? success "Answer"
        A written reason for the exclusion. An excluded bin with no reason is a gap in the verification.

## Level 5 outcome

You can design an I²C controller or target from the specification, verify it against the protocol rules with coverage, and take it through synthesis and bring-up with a documented reliability plan.

**Previous:** [Level 4](level-4-systems.md) · **Next:** [Level 6, Architect and Research Mastery](level-6-architect.md)
