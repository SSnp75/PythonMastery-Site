---
title: "I²C Level 6: Architect and Research"
description: Electrical modeling, signal integrity, timing analysis, formal verification, transistor-level design, CDC, performance modeling, fault tolerance, security, I3C, and research topics
---

# I²C Level 6: Architect and Research <span class="pm-badge pm-badge-expert">Level 6</span>

<div class="pm-topic-header">
  <strong>🔌 I²C Mastery</strong>
  <div class="pm-topic-meta">
    <span>Stage: Research / Architect</span>
    <span>📚 Prerequisites: <a href="../level-5-ip-verification/">Level 5</a>, circuits and digital design</span>
  </div>
</div>

---

!!! info "Goal"
    Understand, design, validate, and optimize the entire communication system, from the electrical waveform to the silicon and the system architecture. Level 6 goes beyond using I²C.

## Mandatory Level 6 track

These five topics are mandatory because they determine whether an I²C design works in silicon and in the field:

1. Protocol corner cases (section 50)
2. Digital glitch filters and clock-domain crossing (sections 41 and 53)
3. Controller microarchitecture (section 52)
4. Formal verification (section 39)
5. Post-silicon characterization (section 60)

## What you'll learn

- [x] Model an open-drain bus as an RC network and predict its waveforms
- [x] Build a timing budget and a worst-case corner analysis
- [x] Prove a protocol property exhaustively for a finite address space
- [x] Compute the synchronizer MTBF and choose its depth
- [x] Derive an analytical throughput model with clock stretching
- [x] Compare I²C and I3C on the dimensions that matter for a migration

---

## 35. Advanced I²C electrical modeling

*A bus is a distributed RC network with nonlinear drivers. Lumped models predict the edge; distributed models predict the ringing and skew.*

### Lumped and distributed models

- **Lumped capacitance.** One capacitor at the line. Good for short buses with a few devices. This is the model behind 0.8473 Rp Cb.
- **Distributed RC.** Trace resistance and capacitance spread along the line. The far end of a long bus rises later than the near end.
- **Voltage-dependent capacitance.** Device input and junction capacitance changes with the voltage across it, so the effective Cb changes during the edge.

### Nonlinear drivers

- **Open-drain driver impedance.** An NMOS on-resistance depends on VGS and VDS. The output is not a fixed resistor.
- **Driver saturation.** At high sink current the driver leaves the linear region, so VOL rises faster than a resistor model predicts.
- **MOSFET threshold variation.** Process and temperature shift VTH, which moves the sink current and the input thresholds.
- **Temperature-dependent resistance.** Pull-up and driver resistance change with temperature, which moves the rise time.
- **Hysteresis and Schmitt triggers.** Input buffers with hysteresis reject noise. The threshold depends on the direction of the edge.

### Sensitivity and propagation

Rise-time sensitivity tells you which parameter to control. For a lumped bus, tr is proportional to Rp and Cb, so a 10% change in either moves tr by 10%. Use the sensitivity to decide which tolerance to tighten.

Signal propagation modeling captures the time a wave takes along a trace. For a board-level bus, the propagation delay is a small fraction of the edge, but it matters on cables and long backplanes.

### Noise and power integrity

- **Common-mode interference and differential noise sensitivity.** A single-ended I²C bus rejects differential noise poorly. Route it over a solid reference plane.
- **Supply-induced jitter.** Supply noise moves the threshold and the edge timing.
- **Ground bounce modeling.** A simultaneous switching event shifts the ground reference of each device.
- **Power-integrity interactions.** Decoupling capacitors and the pull-up rail share the supply noise budget.

!!! tip "Mastery challenge: electrical model"
    Develop an electrical model that predicts the SDA and SCL waveforms under different pull-up resistances, capacitive loads, supply voltages, and device operating conditions. Compare the prediction with a scope capture at three operating points. A lumped RC model is the first step, and a distributed model is the second.

### A starting model

For a single lumped RC with a step input, the waveform is V(t) = VDD(1 − e^(−t/RpCb)). The code below tabulates the 30% to 70% rise time for a few pull-up values, so you can see the sensitivity directly.

```python
import math

def rise_30_70(rp, c_bus):
    return 0.8473 * rp * c_bus

def v_rise(t, vdd, rp, c_bus):
    return vdd * (1 - math.exp(-t / (rp * c_bus)))

for rp in (1000, 2200, 4700):
    tr = rise_30_70(rp, 200e-12)
    print(f"Rp={rp:5d} ohm  tr={tr*1e9:6.0f} ns  v(tr)={v_rise(tr, 3.3, rp, 200e-12):.2f} V")
```

A lumped model misses the reflections and ringing that a distributed model predicts on long lines. Use the lumped result as the first check, then compare with the distributed result on a board.

## 36. Signal integrity and EMC

*Fast edges on long wires behave like transmission lines. Reflections, crosstalk, and noise shape the margin.*

### Transmission-line effects

- **Reflections from fast transitions.** When the line is long compared with the edge, the wave reflects off the far end. The edge rate and the stub length decide the severity.
- **Ringing and overshoot or undershoot.** An underdamped line rings at a frequency set by its inductance and capacitance.
- **Distributed interconnect modeling.** Model the trace as a series of RLC sections for accuracy.
- **Buffer propagation delay.** A repeater adds delay that the timing budget must include.

### Coupling and EMC

- **Crosstalk coupling.** Capacitive coupling from a fast net injects noise on SDA or SCL. Inductive coupling from a current loop does the same.
- **Ground-reference differences.** Two devices with different ground potentials see a shifted threshold.
- **EMI susceptibility and radiated and conducted emissions.** A bus that is quiet at its nominal edge rate can still couple into a sensitive analog input.
- **Slew-rate optimization.** A slower edge reduces emissions but costs timing margin. Pick the slowest edge that still meets the rise-time limit.
- **Bus segmentation.** Shorter segments reduce reflections and capacitance.
- **Cable impedance effects.** A cable has its own capacitance and impedance. Treat a long cable as a transmission line.
- **ESD protection parasitics.** The protection diode adds capacitance and a leakage path.
- **Surge protection and common-mode filtering.** Filter the lines at the connector without slowing the signal past its limit.
- **Laboratory EMC validation.** Run radiated and conducted emissions tests and immunity tests on the finished product.

## 37. Advanced timing analysis

*The timing budget is a sum of every delay, and a worst-case analysis adds each one at its limit.*

### Timing budget

- **Complete timing-budget construction.** List every delay: controller output skew, pad delay, cable delay, rise time, input filter delay, and target sample offset.
- **Setup-time margin.** The time between the data settling and the SCL rising, minus tSU;DAT.
- **Hold-time margin.** The time between SCL falling and the data changing, minus tHD;DAT.
- **Rise-time and fall-time variation.** Measure over temperature, voltage, and device corners.
- **Clock duty-cycle distortion.** The SCL high and low times shift when edges are asymmetric.
- **Propagation-delay modeling.** Add the propagation delay of each buffer and translator.
- **Timing uncertainty and clock synchronization effects.** Clock stretching and multi-controller clock synchronization add uncertainty that must be bounded.
- **Arbitration timing analysis.** The time to detect a lost arbitration sets how soon a controller stops driving.
- **Clock-stretch timing analysis.** The worst-case stretch, times the number of stretches, sets the transaction time.
- **Timing across voltage domains.** Translators shift edges differently at each voltage.
- **Buffer-induced timing changes.** A buffer's edge delay and rise time both change the budget.

### Corners and statistics

- **Worst-case corner analysis.** Combine each delay at its slowest value.
- **PVT sensitivity.** Find which corner dominates.
- **Timing failure probability.** When delays are random, the failure probability is the tail of their distribution. Use a Monte Carlo run or a root-sum-square estimate.
- **Statistical timing analysis.** Replace the worst-case sum with a statistical sum when the margin is tight and the parts are independent.
- **Timing compliance automation.** Extract the timing from the waveform, compare it with the spec table, and report pass or fail (section 65).
- **Timing characterization and timing-margin optimization.** Measure the margin across the operating range, then adjust the design where the margin is smallest.

## 38. Advanced multi-controller arbitration

*Arbitration is a race that the bus resolves bit by bit. Formal reasoning shows that it always picks a winner and never corrupts it.*

### Models

- **Mathematical arbitration modeling.** Model the wired-AND bus as the AND of the controllers' outputs at each bit. A controller loses at the first bit where it sends 1 and reads 0.
- **Wired-AND behavior.** The bus value at each bit is the minimum of the driven values.
- **Competing START conditions and address transmissions.** Two START conditions merge into one. The first differing address bit decides.
- **Concurrent data transmissions.** After the address, data bits arbitrate in the same way, so a winner keeps its data intact.
- **Arbitration-loss corner cases.** Loss during the ACK bit, loss at the STOP, and loss during a repeated START.
- **Clock synchronization under contention.** Each controller releases SCL and waits for the bus to rise.

### Fairness and liveness

- **Controller starvation analysis.** A fixed-priority rule can starve the controller with the higher address.
- **Fairness algorithms and backoff policies.** Rotate priority, or use random exponential backoff after a loss.
- **Retry scheduling.** Schedule retries in slots, or with random delays bounded by a limit.
- **Transaction ordering.** A retried transaction can arrive after a later one, so order must be enforced in software.
- **Liveness and deadlock analysis.** Show that every pending transaction completes in finite time. A deadlock occurs when two controllers each wait for the other to release the bus.
- **Recovery from arbitration faults.** A controller that loses repeatedly should back off and report the fault.
- **Bus ownership modeling.** Track which controller owns the bus at each instant, and which one has a pending request.

### Exhaustive check

Arbitration on a 7-bit address is a finite problem. The code below checks every pair of distinct addresses and confirms that exactly one controller loses, and that the lower address wins.

```python
def arbitrate(addr_a, addr_b, bits=7):
    active = {"A": addr_a, "B": addr_b}
    lost = {}
    for i in range(bits - 1, -1, -1):
        sent = {k: (v >> i) & 1 for k, v in active.items() if k not in lost}
        bus = 0 if 0 in sent.values() else 1          # wired-AND
        for k, bit in sent.items():
            if bit == 1 and bus == 0:
                lost[k] = bits - 1 - i
    remaining = [k for k in active if k not in lost]
    return (remaining[0] if len(remaining) == 1 else None), lost

violations = 0
for a in range(128):
    for b in range(128):
        if a == b:
            continue
        winner, lost = arbitrate(a, b)
        expected = "A" if a < b else "B"
        if winner != expected or len(lost) != 1:
            violations += 1
print(violations)     # 0 for all 16,256 ordered pairs
```

The result is 0 violations across 16,256 ordered pairs. This is a complete proof for two controllers with 7-bit addresses, because the input space is finite. It does not cover three or more controllers, or the ACK and STOP cases. Section 39 covers the symbolic methods that extend the argument.

### Performance characterization

Measure the arbitration rate, the retry count, and the latency tail under contention. Report percentiles, not only the mean.

## 39. Formal verification of I²C

*Formal methods prove a property for every reachable state, or find a counterexample.*

### Specification and abstraction

- **Formal specification of I²C behavior.** Write each rule as a property over the pins and the internal state.
- **Finite-state-machine abstraction.** Reduce the controller and target to their state machines, and ignore data values where the property does not depend on them.
- **Environmental assumptions.** Define what the environment may do: legal START and STOP, legal timing, and no more than one controller stretching at once.

### Properties

- **Safety properties.** Something bad never happens. Example: a controller never drives SDA LOW while it has lost arbitration.
- **Liveness properties.** Something good eventually happens. Example: every started transaction eventually completes or times out.
- **Protocol invariants.** SDA changes only while SCL is LOW, except for START and STOP.
- **Arbitration correctness proofs.** Exactly one winner, and the winner's bits reach the bus unchanged.
- **ACK/NACK, START/STOP, address-matching, repeated START, and clock-stretch correctness.** Each one is a set of properties on the FSM.
- **Illegal-state detection.** The FSM never reaches an unreachable state.

### Methods

- **Property-based verification.** Write the property, then let the tool search for a violation.
- **SystemVerilog Assertions (SVA).** Write the properties in the RTL testbench or as a formal property file, and run them with a formal engine.
- **Bounded model checking.** Explore all behaviors up to a fixed depth. Finds bugs fast, but proves nothing beyond the bound.
- **Inductive proofs.** Prove the property for all depths by showing it holds initially and is preserved by each step.
- **Reachability analysis.** Find every reachable state, and check that the error states are reachable only through error inputs.
- **Deadlock detection.** Find a cycle of states where no progress is possible.
- **Formal equivalence checking.** Show that an optimized netlist matches the RTL.
- **Formal coverage.** Measure which parts of the RTL the proof exercises.
- **Counterexample analysis.** Read the trace the tool produces, and decide whether the bug is in the RTL or in an unrealistic assumption.
- **Proof convergence.** A proof may not finish. Add helper assertions, or reduce the state space by abstraction.
- **Formal sign-off methodology.** Define which properties must be proven, which may be bounded, and which are covered by simulation.

## 40. Transistor-level I²C IP design

*The pad and its input buffer decide the electrical limits of the entire bus.*

### Output stage

- **Open-drain output transistor design.** An NMOS with enough width to sink IOL at VOL max, and enough margin across temperature.
- **NMOS sizing.** Width sets the on-resistance and the sink current. Larger width means more capacitance and more switching energy.
- **Drain-current characterization.** Measure the I-V curve at each corner, and check that VOL meets the spec at the worst-case current.
- **Pad-driver architecture.** Pre-driver, output transistor, and slew control. A slew-limited driver reduces emissions and ringing.
- **ESD protection integration.** The ESD clamp adds leakage and capacitance. Verify it against the Cb budget.
- **IO voltage tolerance.** The pad must tolerate the external pull-up voltage, even when the core is powered down.

### Input stage

- **Input-buffer design.** Threshold of 0.3 VDD for LOW and 0.7 VDD for HIGH, with the hysteresis the spec requires.
- **Schmitt-trigger circuit design.** Two thresholds, one for each edge direction, to reject noise near the threshold.
- **Glitch-filter circuits.** An analog filter removes spikes before the digital logic.
- **Analog input threshold design.** Threshold variation over process and temperature limits the noise margin.
- **Metastability considerations.** Any input that samples a clock domain needs a synchronizer (section 41).
- **Asynchronous START and STOP detection.** Detection on the raw pin is asynchronous to the core clock, so it needs a synchronizer before use.
- **Digital filtering.** Section 53 covers the digital side.

### Power and reliability

- **Dynamic power consumption.** Charging the bus capacitance at each edge costs C × VDD² per transition on the pad driver.
- **Leakage power.** Static leakage in the input buffers and clamps matters for battery designs.
- **Multi-voltage IO architecture.** Level translation inside the pad, or a separate domain.
- **Process variation and transistor aging.** Hot-carrier and bias-temperature aging shift VTH over life, and the output drive weakens over years.
- **Electromigration.** The output driver carries high current in short bursts. Size the metal for the RMS and peak currents.
- **Reliability characterization.** Accelerated aging tests at high temperature and voltage, extrapolated with an Arrhenius model.
- **Mixed-signal simulation and post-silicon transistor-level validation.** Simulate the pad with an analog simulator, and measure the same waveform on silicon.

## 41. Clock-domain crossing and metastability

*SDA and SCL are asynchronous to the core clock. Every crossing needs a synchronizer, and the synchronizer has a measurable failure rate.*

### Metastability

A flop samples a signal that changes near its clock edge. If the input changes within the setup-and-hold window, the output can settle at an intermediate level for a while before it resolves. That time is the resolution time. If the output is read before it resolves, the logic sees a bad value.

### Synchronizers

- **Two-flop synchronizers.** The standard structure. The first flop may go metastable, and the second has a full clock period to resolve.
- **Synchronizer architectures.** Use two flops for slow signals, and more flops for high-frequency clocks.
- **Synchronizer MTBF.** The mean time between failures for a synchronizer is:

```
  MTBF = e^(tr / tau) / (T0 × fclk × fdata)
```

Here tr is the resolution time the design gives the synchronizer, tau is the flop's metastability time constant, T0 is a device constant, fclk is the sampling clock, and fdata is the average rate of asynchronous transitions.

### Worked example

Take tau = 50 ps, T0 = 0.1 ns, fclk = 100 MHz, and fdata = 1 MHz. A two-flop design gives tr ≈ one clock period, 10 ns. The MTBF is e^(10 ns / 50 ps) / (0.1 ns × 100 MHz × 1 MHz) in seconds. The denominator is 0.1 ns × 100 MHz × 1 MHz = 10⁴ per second, so the MTBF is about e²⁰⁰ / 10⁴ seconds. That is far beyond the age of the universe, so the two-flop design is adequate for this case.

Now run the same design with a 1 GHz clock and 10 MHz data. The resolution time falls to 1 ns, so the exponent becomes e^(1 ns / 50 ps) = e²⁰. The denominator becomes 0.1 ns × 1 GHz × 10 MHz = 10⁷ per second. The MTBF is about 4.85 × 10⁸ / 10⁷ ≈ 49 seconds, which is unacceptable for a product. Adding a third flop, or lowering the clock, restores the margin. Recalculate for each design, and include the worst-case corner for tau.

### CDC topics

- **Asynchronous SDA and SCL sampling.** Both lines need a synchronizer before the logic uses them.
- **Edge-detection reliability.** Detect the edge after the synchronizer, and make sure the detected edge is not a metastable artifact.
- **Glitch rejection and sampling latency.** The filter and the synchronizer both add latency. Include both in the budget.
- **START and STOP detection correctness.** A START detected late can be missed if the next SDA edge arrives first.
- **Fast and slow input transitions.** A slow edge spends more time in the metastable region, which raises the failure rate.
- **Synchronization versus timing margins.** Extra synchronizer stages add latency that can break tHD;DAT on a target that samples directly.
- **Reset-domain crossing and CDC static analysis.** Tools check each crossing for missing synchronizers, and for multi-bit crossings that are unsafe.
- **Metastability stress testing.** Apply asynchronous inputs at random phases, and count the failures.
- **Hardware synchronization trade-offs.** Latency, area, and the MTBF target decide the synchronizer depth.

## 42. I²C performance modeling

*A performance model predicts throughput before the hardware exists, and tells you which parameter to change.*

### Overhead model

A write with N data bytes sends one address byte and N data bytes. Each byte uses nine SCL clock periods, eight data bits and one ACK. START and STOP add about two clock periods. The payload is 8N bits.

```
  clocks = 9 × (N + 1) + 2 + stretch_clocks
  throughput = 8N × fSCL / clocks
```

This model counts each address and ACK as overhead. Repeated START and clock stretching add more overhead.

### Verified model

The code below implements the model and prints the throughput for 1, 8, and 32 bytes at 400 kHz.

```python
def effective_throughput(n_data_bytes, f_scl, stretch_clocks=0.0):
    clocks = 9 * (n_data_bytes + 1) + 2 + stretch_clocks
    return 8 * n_data_bytes * f_scl / clocks

for n in (1, 8, 32):
    print(n, "bytes:", round(effective_throughput(n, 400e3) / 1e3, 1), "kbit/s")
```

Output: 1 byte gives 160.0 kbit/s, 8 bytes gives 308.4 kbit/s, and 32 bytes gives 342.5 kbit/s. Short transactions are dominated by address overhead, and long bursts approach the ideal of 8/9 of the bit rate, which is 355.6 kbit/s at 400 kHz.

!!! tip "Mastery challenge: analytical throughput model"
    Build a model that predicts effective throughput for various transaction sizes, clock rates, and stretching behaviors. Check it against a bench measurement of a real device at three transaction sizes. Report where the model and the measurement disagree, and why.

### Latency and queueing

- **Worst-case latency.** Sum the longest transaction, the longest stretch, and the longest wait for the bus.
- **Queueing models.** A bus with several requesters behaves like a single-server queue. Use an M/D/1 or M/G/1 model for an estimate of the wait.
- **Controller scheduling and multi-controller contention.** Priority scheduling and arbitration both add latency that the queue model must include.
- **Buffering strategies, interrupt overhead, and DMA performance.** Each one changes the CPU time per byte and the latency of the first byte.
- **Firmware processing overhead and transaction batching.** Batching reduces address overhead by combining reads or writes. Reads that share a register pointer batch well.
- **Performance measurement and optimization.** Measure the transaction time at the pins, then change the largest term first.

## 43. Fault-tolerant I²C architecture

*Faults are classified by how long they last and where they come from. Each class has a different recovery.*

### Fault taxonomy

- **Transient faults.** A noise spike or a single bad byte. Retry solves it.
- **Permanent faults.** A broken device or a short. Retry does not solve it. Isolate the device.
- **Intermittent faults.** A fault that comes and goes, such as a cold solder joint. Log it, and track the rate.

### Stuck-bus analysis

- **SDA stuck LOW.** A device is in the middle of a byte. Bus clear with up to nine SCL pulses releases most cases.
- **SCL stuck LOW.** A target stretches forever, or a line is shorted. Reset the target. If the reset fails, the device needs a power cycle.
- **Bus-clear mechanisms.** Clock the lines, then send STOP, then check both lines.

### Recovery

- **Device reset orchestration.** Reset one device at a time, so the bus stays usable for the others.
- **Power-cycle recovery.** Cut the device's power through a switch on its supply. Use this when the device ignores a reset.
- **Controller reset.** Reset the controller's FSM and release both lines.
- **Retry algorithms.** Use bounded retry with backoff, and do not retry non-idempotent writes without a check.
- **Watchdog integration and transaction-state recovery.** Read the device state after a failure before the retry.

### Containment and redundancy

- **Fault containment and bus isolation.** A switch on each branch limits the damage from a stuck device.
- **Redundant I²C buses.** A second bus, with the same devices or a backup set, lets the system keep running while the primary is repaired.
- **Error detection and logging.** Count errors per device and per transaction type.

### Analysis

- **Reliability modeling.** Model the failure rate of each device and each connector, and combine them.
- **Failure mode and effects analysis (FMEA).** List each part, each failure mode, its effect, and its detection method.
- **Fault-tree analysis.** Model the system failure as a combination of component failures.
- **Recovery verification and automated fault injection.** Inject each fault in a test rig, and confirm that recovery restores the bus. Automate the injections, and run them in regression.

## 44. Advanced I²C system security

*A bus has no authentication, so security depends on physical access control, device identity, and monitoring.*

### Threat model

- **Physical bus access.** Anyone who can touch the lines can read or write them.
- **Unauthorized device insertion.** A rogue device on the bus can respond to an address and feed false data.
- **Device impersonation and address spoofing.** A device can claim another device's address. The address alone identifies nothing.
- **Bus monitoring and information exposure.** Anyone on the bus reads every register value, including keys or configuration.
- **Malicious clock stretching.** A device can hold the bus indefinitely, which is a denial of service.
- **Denial-of-service conditions and bus lock-up exploitation.** A device that holds SDA LOW blocks the whole bus.
- **Side-channel considerations.** Power and timing of bus traffic can leak data about the values sent.

### Controls

- **Secure device provisioning.** Set addresses and keys during manufacturing, and lock the configuration.
- **Register-access authorization.** Gate sensitive registers behind a password or a state change.
- **Trusted controller architectures.** Only a trusted controller may write configuration registers.
- **Secure boot dependency risks.** Boot code that reads an unauthenticated EEPROM can load untrusted configuration.
- **Hardware access controls.** Put the bus inside the enclosure, and use tamper-evident connectors.
- **Sensor data integrity.** Add a checksum or a MAC to sensor data that matters, or read it through a trusted path.
- **Defensive bus monitoring.** A monitor that flags unknown addresses, unexpected writes, and long stretches.
- **Threat modeling, security validation, and secure system architecture.** Document the threat model, test each control, and review the architecture against it.

## 45. Advanced power and energy optimization

*Bus power has a static part from the pull-ups and a dynamic part from charging the capacitance.*

### Power terms

- **Static bus power.** When a line is LOW, the pull-up dissipates VDD² / Rp. Raising Rp lowers the power and slows the edge.
- **Pull-up resistor dissipation.** The optimizer in section 15 chooses the largest Rp that still meets the rise-time limit, which gives the lowest static power.
- **Dynamic bus power.** Each rising edge charges Cb from 0 to VDD. The energy drawn from the supply is about Cb × VDD² per transition, and half of it is dissipated in the pull-up.
- **Clock frequency versus energy.** Higher SCL rates cost more switching energy per second, and the energy per bit depends on the number of transitions.
- **Capacitive switching energy.** Lower Cb reduces the energy, so short traces and fewer devices save power.

### Strategies

- **Bus activity reduction.** Batch transactions, and avoid polling a device faster than its data changes.
- **Clock-gating and power-gating strategies.** Gate the controller when idle, and power-gate devices that are off for long periods.
- **Sleep-state integration and wake-up mechanisms.** A target that sleeps needs a wake path, such as an interrupt or a bus wake pattern.
- **Low-power controller design.** Clock the controller at the lowest speed that meets the deadline.
- **Target power management.** Put the target into its low-power state when no transactions are pending.
- **Transaction scheduling for energy efficiency.** Group transactions so the bus idles for longer.
- **Multi-voltage bus tradeoffs.** A lower VDD cuts power as VDD², but it reduces noise margin.
- **Power sequencing architecture.** Power each domain in order, so no device back-powers through its clamps.
- **Leakage optimization and active-current optimization.** Choose low-leakage parts for sleep, and low-current parts for active work.
- **Energy-per-bit modeling and PVT-dependent power analysis.** Compute energy per payload bit at each corner.
- **System energy optimization.** Measure the whole system, not only the bus.

## 46. Advanced verification and compliance engineering

*Compliance proves the product meets the specification, with a traceable matrix from each requirement to each test.*

### Planning

- **Complete compliance test planning.** Start from the requirements list, and map each requirement to a test.
- **Protocol conformance matrix.** One row per protocol rule, with the test that covers it.
- **Electrical compliance matrix.** One row per electrical limit, such as VOL, tr, tf, and Cb.
- **Timing compliance matrix.** One row per timing parameter, with measured and limit values.

### Environments

- **Automated verification environments and regression infrastructure.** Run the suite on every change, with recorded seeds.
- **Functional coverage closure and assertion-coverage closure.** Close each coverage model, and document exclusions.
- **Randomized fault injection, analog fault injection, timing fault injection, and glitch injection.** Inject each fault class at a controlled rate, and check the recovery.
- **Clock-stretching stress tests and multi-controller stress tests.** Run the worst-case stretch and contention patterns.
- **Long-duration endurance testing.** Run the bus for days, and report errors per million transactions.
- **Hardware-in-the-loop testing and FPGA prototyping.** Run the design on an FPGA with a real bus, before silicon.
- **Silicon validation and cross-vendor interoperability.** Test against devices from several vendors.
- **Production test development.** Define the production screen that catches the defects the lab found.
- **Failure reproduction, root-cause analysis, and specification traceability.** Reproduce each failure, find its cause, and link the fix back to the requirement.
- **Sign-off reports.** A single report that lists each requirement, its test, its result, and any waiver.

## 47. Next-generation two-wire interfaces: I3C and I²C migration

*I3C keeps the two-wire idea and adds faster push-pull signaling, dynamic addresses, and in-band interrupts, while still allowing I²C devices on the same bus.*

### Why I3C

Conventional I²C has limits in speed, in addressing, and in interrupt handling. Polling many sensors wastes bus time. MIPI describes I3C as the successor to I²C, supporting legacy-device coexistence, dynamic addressing, and in-band interrupts. [mipi.org](https://www.mipi.org)

### Architecture

- **I3C architecture.** A controller, targets, and optional secondary controllers on a two-wire bus.
- **Push-pull versus open-drain operation.** I3C uses push-pull for its fast phases, which removes the pull-up time constant from the data path. I²C devices on the same bus keep open-drain behavior.
- **Legacy I²C compatibility.** I²C devices stay on the bus. I3C traffic is structured so that legacy devices do not respond to it, and they keep their state. Check the specification for the exact rules before you mix devices.
- **Dynamic address assignment.** The controller assigns addresses at start-up, which removes address conflicts.
- **In-band interrupts and Hot-Join.** A target signals an interrupt on the bus without a separate line. Hot-Join lets a target attach after the bus is running.
- **Common Command Codes.** Standard commands that every I3C device understands.
- **High-data-rate operation and power-management improvements.** Faster transfer modes and better power states than I²C.
- **Multi-controller operation.** I3C supports more than one controller, with a defined ownership handoff.

### Migration

- **I2C/I3C mixed-bus design.** Keep the I²C devices at the lower speed, and protect them from the I3C traffic.
- **Interoperability considerations.** Check that each legacy device tolerates the I3C start-up sequence.
- **Migration strategies.** Start with new devices on I3C, keep legacy devices on a separate I²C segment, and move them over as they are replaced.
- **I3C verification and I3C system optimization.** Verify the new modes, and optimize the bus for its real traffic.
- **Future interface architecture research.** Track each new revision of the MIPI and JEDEC specifications.

### Migration exercise

Project 15 on the [projects page](projects.md) asks you to evaluate an I²C-to-I3C migration. Include the device inventory, the legacy coexistence rules, the interrupt plan, and the risks.

## 48. Research-level I²C architecture

*These are research directions rather than specification features. Each one needs a measurable goal and a baseline.*

- **Automated I²C topology optimization** and **intelligent bus segmentation.** Choose the segments from the traffic and the capacitance.
- **Adaptive transaction scheduling** and **statistical arbitration optimization.** Adjust scheduling to the measured contention.
- **Predictive fault detection** and **machine-learning-assisted signal analysis.** Detect a degrading edge before it fails, using a trained model on waveform features. Measure the false-alarm rate.
- **Automated timing diagnostics** and **model-based fault localization.** Locate the fault by comparing the measured waveform with a model.
- **Reliability-aware controller design** and **system-level reliability modeling.** Design the controller for a failure budget.
- **Ultra-low-power bus design.** Minimize the energy per bit under a latency constraint.
- **Custom I²C-compatible controller architectures.** Designs that keep the protocol and change the internals.
- **Advanced analog and digital co-design.** Put the filter, pad, and synchronizer together in one design loop.
- **Formal protocol refinement.** Refine an abstract protocol specification into an implementation, and prove each step.
- **High-reliability sensor networks** and **adaptive bus recovery.** Recover automatically from a stuck device, and measure the recovery time.
- **Performance and power co-optimization.** Optimize the two together, since they trade against each other.
- **Security-aware bus architecture** and **automated compliance testing.** Build the security and compliance checks into the design flow.
- **Design-space exploration.** Sweep the design parameters, and report the Pareto front of cost, speed, and power.

---

## 49. Ultra Fast-mode (UFm) architecture

*UFm runs at 5 Mbit/s in one direction, with push-pull drivers and no acknowledgment.*

- **USDA and USCL signaling.** Serial data and clock signals in UFm are push-pull, not open-drain.
- **Push-pull output architecture.** The driver drives both HIGH and LOW. Pull-up resistors are not used on the data path.
- **Unidirectional data transfer.** Data flows from the controller to the target only. A target cannot send data back in UFm.
- **Differences from open-drain I²C.** No wired-AND arbitration, no clock stretching, and no acknowledgment.
- **UFm START and STOP signaling.** Defined by the UFm sequence, which differs from the bidirectional mode.
- **Data and address formats.** Defined for UFm, with the address and data bits in the UFm frame.
- **Absence of conventional acknowledgment.** A transmitter cannot know that a byte was accepted, so UFm designs need an application-level check.
- **UFm device reset mechanisms.** Reset is defined separately, because the normal bus-clear does not apply.
- **UFm timing requirements, transmitter design, and receiver design.** The transmitter drives strong edges, and the receiver samples them at the UFm timing.
- **UFm electrical compliance and signal integrity.** Push-pull edges are fast, so the line behaves like a transmission line on a long run.
- **UFm RTL implementation and verification methodology.** The RTL is separate from the bidirectional controller, with its own checks for the unidirectional rules.

NXP documents UFm separately from the conventional bidirectional modes. [nxp.com](https://www.nxp.com/docs/en/user-guide/UM10204.pdf)

## 50. Protocol corner cases and undefined conditions

*Corner cases are where implementations disagree. Separate what the specification defines from what the implementation chooses.*

| Case | What to check |
|---|---|
| Simultaneous START generation | Both controllers see one START, and the loser arbitrates |
| START and STOP interactions | A STOP that arrives during a START is an error |
| STOP during arbitration | The loser must not drive STOP |
| Unexpected repeated START | A target resets its address phase, not its registers |
| Incomplete address transmission | The target must not respond to a partial address |
| Controller reset mid-transaction | Release both lines, then wait a bus-free time |
| Target reset mid-transaction | Controller sees NACK or a stuck line, and recovers |
| SCL stuck LOW | Stretch timeout, then reset |
| SDA stuck LOW | Bus clear with up to nine clocks |
| Unexpected NACK | Classify as target busy, absent, or wrong state |
| Missing ninth clock | The controller must clock the ACK bit even when it does not care |
| Arbitration during repeated START | The loser releases the bus after the repeated START |
| Illegal signal transitions | SDA changing while SCL is HIGH, outside START or STOP, is an error |
| Incomplete ten-bit addressing | Target waits for the second byte before deciding |
| Data corruption during clock stretching | Controller must not sample before SCL rises |
| Loss of synchronization | Recover by sending STOP, then START |
| Recovery after malformed transactions | Reset the FSM to idle and report |

**Separate defined from implementation-specific behavior.** The specification defines the bus signals and the timing. It does not define every recovery sequence, retry count, or timeout. Document each choice your design makes, and test it.

## 51. Software-implemented I²C (bit-banging)

*A bit-banged controller uses GPIO and software timing. It works on any MCU, but the timing depends on the operating system and interrupts.*

- **GPIO-based controller implementation.** Set each pin to input (released) or output LOW (driven). Never drive HIGH.
- **Open-drain emulation.** Write LOW to drive, and set to input to release. The pull-up does the rest.
- **START and STOP generation.** SDA falls while SCL is HIGH, and rises while SCL is HIGH.
- **Bit-level transmission and reception.** Set SDA while SCL is LOW, and sample while SCL is HIGH.
- **ACK sampling and repeated START generation.** Sample SDA during the ninth clock, and generate a START without a STOP.
- **Clock-stretch detection.** After releasing SCL, read it back until it goes HIGH, with a timeout.
- **Arbitration detection.** Read SDA while driving HIGH.
- **Interrupt interference.** An interrupt in the middle of a bit stretches the bit time, which violates tLOW or tHIGH. Disable interrupts for each byte, or use a timer-driven state machine.
- **Timing calibration.** Measure each GPIO write and read time, and set the delay loops to meet the mode's limits.
- **RTOS scheduling effects.** A task switch in the middle of a byte breaks the timing. Use a critical section or a hardware timer.
- **Deterministic versus nondeterministic execution.** A cache miss or a higher-priority interrupt changes the execution time. Measure the jitter.
- **Software-based bus recovery.** Send nine SCL pulses, then STOP.
- **Hardware versus software controller performance.** A software controller uses CPU time for every bit. A hardware controller uses it for every byte or transaction.

## 52. I²C controller microarchitecture

*The microarchitecture decides throughput, latency, power, and how the controller recovers. It is the most common source of silicon bugs in controller IP.*

### Partitioning

- **Bit-level engine versus byte-level engine.** The bit engine generates timing, and the byte engine handles the shift register and ACK.
- **Protocol engine partitioning.** Split the protocol into the bit engine, byte engine, and command sequencer, with clear interfaces between them.
- **Command sequencers.** A small command set (write, read, STOP, repeated START) and a program counter for each transaction.
- **Timing generator architecture and digital clock-divider design.** The divider sets the SCL period. Use a counter with a programmable reload, and check that duty cycle stays symmetric.
- **Programmable timing registers.** Store tLOW, tHIGH, and tSU;DAT as register values, with reset defaults for each mode.

### Data path

- **Data-path width optimization.** An 8-bit shift register matches the protocol. A wider FIFO path improves throughput.
- **Register file design and TX/RX FIFO architecture.** One FIFO per direction, sized for the worst burst.
- **FIFO overflow and underflow handling.** Stop the transaction with an error, and never silently drop data.
- **FIFO flush behavior.** Flush on reset and on a controlled abort. Document what remains in the FIFO after an abort.

### Control and status

- **Interrupt aggregation.** Combine sources into one interrupt, with a status register that identifies each one.
- **DMA request generation.** Request when the FIFO passes a threshold, and deassert when the request is served.
- **Bus-busy detection.** Track the bus state from START and STOP, and do not start a transaction when the bus is busy.
- **Controller disable sequencing.** Finish or abort the current transaction, send STOP if the bus is owned, then disable.

### Reliability

- **Reset-safe state machines.** Every state must return to idle on reset, and the outputs must be released.
- **Clock-gating interactions.** The gated clock must not stop in the middle of a SCL phase.
- **Low-power retention.** Retain the timing registers across a low-power state, or restore them on wake.
- **Hardware error-status preservation.** Keep the last error after the interrupt is cleared, so software can read it later.
- **Microarchitecture performance trade-offs.** A deeper pipeline raises the clock limit, but it adds latency to the ACK decision.

## 53. Digital filter and noise rejection (design depth)

Section 53 is covered on the Level 5 page, with the verified reference model. For Level 6, add the following:

- **Filter effects on START and STOP detection.** Quantify the delay in the timing budget.
- **Asymmetric filtering and metastability interactions.** Choose thresholds for each edge, and check the synchronizer depth.
- **Timing margin degradation.** Measure the margin with the filter in place, not only in simulation.
- **PVT effects on analog filters and hardware characterization.** Measure the spike width that passes at each corner.

## 60. Post-silicon validation

*Silicon validation proves that the first silicon meets the specification and the margins the design assumed.*

- **Silicon bring-up.** Start with power and clock, then the register map, then a single transaction, then full traffic.
- **Characterization across PVT.** Measure tr, tf, VOL, and the timing limits at each corner. Compare with simulation.
- **Failure analysis.** Reproduce the failure on the bench, isolate it to one block, and find the root cause.
- **Errata management.** Record each defect, its workaround, and the silicon revision it applies to.
- **Silicon revisions.** Each revision is retested against the errata and the characterization data.
- **Post-silicon characterization.** Build a characterization plan that covers each electrical and timing parameter, measured at the limits, with a pass or fail result for each corner.

## 64. Electrical fault mechanisms

- **Back-powering through protection structures.** A powered line can feed current into an unpowered device through its clamp diodes.
- **Unpowered-device leakage.** An unpowered device can leak current from the bus, which lowers the HIGH level.
- **Bus voltage contention.** Two devices on different rails drive the same line.
- **Leakage across voltage domains and floating supply domains.** A domain that is off can float a line.
- **Pull-up misconfiguration.** Too many pull-ups, or a pull-up to the wrong rail, causes overcurrent or a level error.
- **Excessive sink current.** A driver that sinks more than its rated current heats up and may fail.
- **Transient-induced false START conditions.** A glitch on SDA while SCL is HIGH looks like a START.
- **Clamp-current effects and latch-up susceptibility.** A clamp conducts when a pin is driven beyond the rails, and the resulting current can latch the device.

## 65. Compliance automation

- **Automated timing extraction.** Measure the timing from captured waveforms, with a script.
- **Waveform-based protocol checking.** Decode the captured waveform and check each rule.
- **Specification-driven test generation.** Generate the test cases from a machine-readable version of the rules.
- **Programmable fault injection.** Inject the fault classes from section 43 on demand.
- **Automated pass/fail reporting, PVT compliance matrices, and regression dashboards.** Report each result against its limit.
- **Traceability between requirements and tests.** Link each requirement to its test and result.

## 72. Advanced I²C diagnostic instrumentation

- **Protocol-aware triggering.** The scope or analyzer triggers on a specific address, command, or error.
- **High-resolution waveform capture.** Capture enough samples per bit to see the edge, the glitch, and the ringing.
- **Cross-layer trace correlation.** Match the software log, the protocol trace, and the waveform by time.
- **Automated root-cause classification.** Classify each failure by its signature, and rank the causes by frequency.

---

## Level 6 outcome

You can take an I²C requirement from the electrical model to the silicon, verify it with formal and simulation methods, measure it on the bench, and decide whether the system should stay on I²C or move to I3C.

**Previous:** [Level 5](level-5-ip-verification.md) · **Next:** [Projects and final assessment](projects.md)
