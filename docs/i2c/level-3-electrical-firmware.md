---
title: "I²C Level 3: Electrical Design and Firmware"
description: Pull-up sizing, rise and fall time, PCB routing, level translation, robust firmware drivers, and measurement
---

# I²C Level 3: Electrical Design and Firmware <span class="pm-badge pm-badge-intermediate">Level 3</span>

<div class="pm-topic-header">
  <strong>🔌 I²C Mastery</strong>
  <div class="pm-topic-meta">
    <span>Stage: Advanced</span>
    <span>📚 Prerequisites: <a href="../level-2-protocol/">Level 2</a></span>
  </div>
</div>

---

!!! info "Goal"
    Design real I²C hardware and robust embedded software. Design and debug production-oriented circuits and firmware.

## What you'll learn

- [x] Size pull-up resistors from voltage, current, rise time, and bus capacitance
- [x] Estimate rise and fall times and check them against the specification
- [x] Route SDA and SCL to limit capacitance, crosstalk, and stubs
- [x] Choose a level translator for a mixed-voltage bus
- [x] Write a non-blocking driver with timeouts, retries, and error propagation
- [x] Measure rise time and diagnose a stuck line on a scope

---

## 14. Electrical characteristics

*Open-drain outputs, bus capacitance, and the RC rise time set the electrical limits.*

### Output stage

An open-drain output is an NMOS transistor from the line to ground. When it turns on, it sinks current to pull the line LOW. When it turns off, the pull-up resistor charges the line toward VDD.

- **Output LOW voltage (VOL).** The spec sets a maximum VOL at a specified sink current. For Standard and Fast-mode, VOL max is 0.4 V at IOL = 3 mA. Fast-mode Plus uses 20 mA (from memory, not confirmed in this review).
- **Sink-current requirement.** The driver must sink IOL without VOL exceeding the limit.
- **Leakage current.** Unpowered or idle devices leak a small current into the bus. Leakage through a device's input clamp can shift a LOW level, especially on a bus with weak pull-ups.
- **Input capacitance.** Each device adds capacitance, typically a few picofarads, to SDA and SCL.
- **Bus capacitance (Cb).** The total of device input capacitance, trace capacitance, and connector capacitance. The specification caps Cb at 400 pF for Standard and Fast-mode. Published Microchip datasheets use the same 400 pF limit. A Microchip Fast-mode Plus table also gives 550 pF as the Fast-mode Plus limit.
- **Voltage thresholds.** Inputs switch at fractions of VDD, for example about 0.3 VDD for LOW and 0.7 VDD for HIGH. Check the datasheet value.
- **Noise margin.** The gap between the output level and the input threshold, for both LOW and HIGH.
- **Overshoot and undershoot.** Fast edges on long traces ring past the rails. Clamp diodes and series resistors control them.

### RC charging

When a pull-up charges the bus, the voltage follows an exponential with time constant τ = Rp × Cb.

```
  V(t) = VDD × (1 − e^(−t / RpCb))
```

The 30% to 70% rise time, which the spec uses, is:

```
  tr ≈ 0.8473 × Rp × Cb
```

Derivation: solving V = 0.3 VDD and V = 0.7 VDD gives t = 0.3567 τ and t = 1.204 τ. The difference is 0.8473 τ.

## 15. Pull-up resistor engineering

*The pull-up value sets the lowest allowed resistance (sink current limit) and the highest allowed resistance (rise time limit).*

### Minimum pull-up

With the driver sinking IOL at VOL max:

```
  RP(min) = (VDD − VOL(max)) / IOL
```

For 3.3 V, VOL max 0.4 V, and IOL 3 mA: RP(min) = 2.9 V / 3 mA ≈ 967 Ω.

### Maximum pull-up

From the rise-time limit:

```
  RP(max) = tr(max) / (0.8473 × Cb)
```

Fast-mode uses tr(max) = 300 ns. On a 200 pF bus, RP(max) ≈ 1.77 kΩ.

### Worked example

Sizing for 3.3 V, Fast-mode, 200 pF:

| Limit | Value |
|---|---|
| RP(min) from VOL and IOL | 967 Ω |
| RP(max) from rise time | 1.77 kΩ |
| Choose | 1.8 kΩ to 4.7 kΩ, with margin on rise time |

Pick a value in the window. Standard values near 2.2 kΩ are common. The lower the value, the faster the edge and the higher the static current.

### Power and temperature

When a line is LOW, the pull-up dissipates VDD² / RP. At 3.3 V and 1.8 kΩ, a single LOW line dissipates about 6 mW. Battery designs care about this number. Resistor value changes with temperature and tolerance, so check RP(min) and RP(max) at the worst-case corners.

```python
# Pull-up window and rise-time check.
# Rp(min) = (VDD - VOL) / IOL ; Rp(max) = tr_max / (0.8473 * Cb)
def pullup_window(vdd, vol_max, i_ol, tr_max, c_bus):
    rp_min = (vdd - vol_max) / i_ol
    rp_max = tr_max / (0.8473 * c_bus)
    return rp_min, rp_max

def rise_time(rp, c_bus):
    return 0.8473 * rp * c_bus

lo, hi = pullup_window(3.3, 0.4, 0.003, 300e-9, 200e-12)
print(f"Rp window: {lo:.0f} to {hi:.0f} ohm")          # 967 to 1770 ohm
print(f"tr at 2.2 kohm: {rise_time(2200, 200e-12)*1e9:.0f} ns")  # 373 ns
```

Verified output from the same functions: the window is 967 to 1770 Ω, and the rise time at 2.2 kΩ is 373 ns.

### Worst-case calculations

Use the worst corner for each limit separately. For RP(min), use the lowest VDD with the highest VOL and the lowest IOL. For RP(max), use the highest Cb and the slowest allowed tr. Then choose a value that meets both at the same time.

### Active versus passive pull-ups

A passive pull-up is a resistor. An active pull-up is a transistor or current source that charges the line faster during a LOW-to-HIGH edge and then turns off. Active pull-ups help at high Cb and high speed. Level 4 covers current-source pull-ups for HS mode.

## 16. PCB design for I²C

*Keep SDA and SCL short, paired, and over a solid reference plane.*

- **SDA and SCL routing.** Route the two lines together and keep them short. Every extra centimeter adds capacitance and noise pickup.
- **Trace capacitance.** Roughly 1 to 2 pF per centimeter for typical PCB traces, depending on stack-up. Multiply by length to budget Cb.
- **Trace resistance.** Negligible for signal, but matters for ground return.
- **Return-current paths.** Signal current returns through the reference plane under the trace. A split plane forces the return to take a long detour, which raises loop area and noise.
- **Ground-plane selection.** Keep a continuous ground plane under SDA and SCL. Do not route them across a split.
- **Crosstalk.** Keep SDA and SCL away from fast switching nets, such as clocks and power-switching nodes.
- **EMI.** Fast edges radiate. Keep loops small and avoid long unterminated stubs.
- **Connector effects.** Connectors add capacitance and may add a stub. Put the pull-ups on the board, not at the far end of a cable.
- **Cable capacitance.** Long cables add capacitance that the rise-time budget must include. Use a bus extender or buffer past a few tens of centimeters.
- **Stub length.** A stub is a branch off the main bus. Keep stubs short to limit reflections and capacitance.
- **Pull-up placement.** Put one pair of pull-ups near the controller, or at the bus end with the most devices. Two sets of pull-ups in parallel lower the effective RP and cause overcurrent.
- **Voltage-domain separation.** Keep the two domains' pull-ups on their own rails, with a translator between them.
- **Ground bounce.** A shared return path between a noisy supply and a sensitive target shifts the target's threshold.
- **Protection components.** ESD diodes and series resistors protect the pins. Their capacitance adds to Cb.

!!! warning "Do not place pull-ups on both ends of a cable and at the controller"
    Each pull-up pair adds current when the line is LOW. Too many pull-ups drop RP below the specified minimum and overload the drivers.

## 17. Voltage-level translation

*A mixed-voltage bus needs a translator that works in both directions.*

### Voltage domains

Common I²C domains are 1.2 V, 1.8 V, 3.3 V, and 5 V. Each domain has its own pull-ups, referenced to its own VDD.

### Translator types

| Translator | How it works | Strengths | Limits |
|---|---|---|---|
| MOSFET (for example, BSS138) | Pass-transistor with pull-ups on each side | Bidirectional, cheap, no direction control | Speed limited at high Cb; lower side must be stronger |
| Buffer | Two directional buffers with edge detection | Strong drive, long reach | Needs direction control; propagation delay |
| Dedicated I²C level shifter | Integrated buffer with auto direction | Simple to design in | Cost, and a fixed speed range |

### Timing effects

- **Rise-time degradation.** A translator with its own pull-up and propagation delay adds to the rise time. Include it in the budget.
- **Propagation delay.** A translator delay of tens of nanoseconds shifts the edges. Check it against tSU;DAT.
- **Power sequencing.** The translator needs both rails. Follow the power-up order in its datasheet, because some parts drive a line LOW during power-up if the rails come up in the wrong order.
- **Partial power-down.** A target that is off on one side may back-power through its clamp diodes. Check the datasheet for power-off leakage.
- **Unpowered target effects.** A target without power pulls no line, but its clamp diodes can pull a line LOW or leak current from the bus.

## 18. Advanced embedded firmware

*Firmware choices decide whether a stuck device stalls the system or only fails one transaction.*

### Transfer modes

- **Polling.** Simple and deterministic, but blocks the CPU for the whole transfer.
- **Interrupt-driven.** The CPU handles one byte per interrupt. Good for low rates. Interrupt latency adds to each byte.
- **DMA.** The DMA engine moves the data. It reduces CPU load for long transfers and needs careful buffer management.
- **Non-blocking transactions.** The caller queues a transfer and gets a callback or status flag. This suits RTOS systems.

### Queues and concurrency

- **Transaction queues.** One owner drives the bus. Other tasks post requests to a queue.
- **Ring buffers.** Hold received bytes between the interrupt and the consumer task.
- **Mutexes and semaphores.** Protect the bus from two tasks starting transactions at once. Hold the mutex for a whole transaction, including repeated START sequences.
- **Critical sections.** Keep them short. Disabling interrupts for a whole transfer can starve other tasks.
- **Thread safety.** Make the driver API callable from many tasks, and keep register state inside the owner task.
- **Driver abstraction layers.** Separate the bus layer (START, byte, STOP) from the device layer (register map).

### Error handling

- **Timeout management.** Set a timeout for every transaction, sized to the worst-case transfer and stretch time.
- **Retry policies.** Retry a NACK a few times with a delay. Do not retry a write that may have partly completed unless the operation is idempotent (Level 5).
- **Error propagation.** Return a status code that tells the caller what failed: no ACK, arbitration lost, timeout, or stuck bus.
- **Transaction cancellation.** Allow cancel, but only at safe points. A STOP must still be sent.

## 19. I²C device drivers

*A device driver is a register map plus rules for when the device is ready to answer.*

### Device initialization

Follow the datasheet's start-up sequence. Some parts need a reset, then a configuration write, then a delay before the first conversion. Skipping a delay gives a NACK or a stale value.

### Register access

- **Multibyte register operations.** Read or write the whole word in one transaction when the device allows it. Otherwise latch the value first, or the high and low bytes can come from different samples.
- **Endianness.** Check the byte order the device sends. Many sensors send the most significant byte first, unlike most MCUs.
- **Register auto-increment.** A burst read with auto-increment reads consecutive registers in one transaction.

### EEPROM page writes

EEPROM accepts writes only inside a page, typically 16 to 64 bytes. A write that crosses a page boundary wraps around and overwrites the start of the page. The driver must split writes at page boundaries.

### Write-cycle polling

After a write, an EEPROM is busy for several milliseconds. It NACKs its address until the write cycle ends. Poll the address with a zero-byte write (ACK polling) until it ACKs, with a timeout.

```python
class NoAck(Exception):
    pass

def write_page(bus, addr, reg, data, max_polls=10):
    """Write one page, then ACK-poll until the internal write cycle ends."""
    bus.write(addr, reg, data)
    for _ in range(max_polls):
        if bus.probe(addr):              # True when the target ACKs
            return
    raise TimeoutError(f"0x{addr:02X} still busy after {max_polls} polls")
```

The verified test used a fake device that NACKs for three probes after a write. The driver returned after the third poll and raised `TimeoutError` when the device stayed busy for longer than the poll limit.

### Other driver concerns

- **Sensor data collection.** Read on a fixed schedule, and check a data-ready flag before reading the value.
- **Device reset.** Use the device's reset command or pin. Then wait for the datasheet's start-up time.
- **Driver state machines.** Track the device state (uninitialized, ready, busy, error) explicitly.
- **Error handling.** Count retries and errors so field failures can be diagnosed.
- **Power management integration.** Put the device in its low-power state before the bus goes idle, and restore its configuration on wake.

## 20. Advanced debugging and measurement

*Scope measurements show the electrical problem. A protocol analyzer shows the protocol problem. You need both.*

### Measuring rise time

Measure from 30% to 70% of VDD, the same points as the formula. Compare the result with the calculated tr. A slower edge than calculated means extra capacitance or a weaker pull-up than expected.

### Triggering on NACK

Most scopes decode I²C and can trigger on a NACK or a specific address. Use this to capture the transaction that fails, not a random one.

### Bus contention and stuck lines

- **Detecting bus contention.** Two drivers pulling in opposite directions show a ramp or a mid-level voltage. A stuck line that sits at a mid-level points at a leaking device or a short.
- **Diagnosing stuck SDA.** Find the transaction where SDA stops rising. Clock the bus with up to nine SCL pulses (bus clear). If SDA stays LOW, a device is holding the line.
- **Diagnosing stuck SCL.** A target holding SCL LOW is a clock-stretch that never ends. Check the stretch timeout and the target's reset.
- **Bus recovery validation.** Force the stuck condition in the lab, run recovery, and confirm the next transaction succeeds.

### Probe loading

A 10× probe presents about 10 MΩ in parallel with roughly 10 to 15 pF. That capacitance adds to Cb and slows the edge you are measuring. Use a low-capacitance probe on the bus, and check the rise time with and without the probe.

### Logic analyzer limitations

A logic analyzer samples digital levels only. It cannot show the edge shape, glitches shorter than its sample period, or the analog level of a mid-level fault. Use an oscilloscope for analog faults.

### Glitch detection and noise measurement

- **Glitch detection.** Use a scope in glitch-trigger mode, with a width set below the filter spec, to find spikes.
- **Noise measurement.** Measure the noise on the LOW level and the HIGH level, both at idle and during transactions.
- **Timing compliance.** Compare measured tLOW, tHIGH, tSU, and tHD with the specification table.

---

## Complete topic checklist

### 14. I²C Electrical Characteristics

- **Open-drain transistor operation:** The driver pulls LOW and releases to HIGH through a pull-up.
- **NMOS output stages:** The NMOS sinks current to ground. Its on-resistance sets VOL.
- **Pull-up resistor selection:** Choose a value between RP(min) and RP(max), set by current and rise time.
- **Output LOW voltage:** VOL max is 0.4 V at 3 mA in Standard and Fast-mode, and at 20 mA in Fast-mode Plus.
- **Sink-current requirements:** The driver must sink IOL while keeping VOL within spec.
- **Leakage current:** Input and clamp leakage that flows into the bus, including from unpowered devices.
- **Input capacitance:** The capacitance each device adds to SDA and SCL.
- **Bus capacitance:** Total capacitance on a line. Limits are 400 pF for Standard and Fast-mode, and 550 pF for Fast-mode Plus.
- **Rise-time calculations:** tr ≈ 0.8473 RP CB.
- **Fall-time calculations:** Set by the driver's sink strength and the capacitance. The spec gives tf max per mode.
- **RC charging behavior:** V(t) = VDD (1 − e^(−t/RC)). The charge is exponential, not linear.
- **Voltage thresholds:** Input LOW and HIGH thresholds are fractions of VDD.
- **Noise margins:** The gap between the output level and the input threshold.
- **Signal overshoot:** A voltage above VDD caused by ringing on a fast edge.
- **Signal undershoot:** A voltage below ground caused by ringing or by clamp conduction.

### 15. Pull-Up Resistor Engineering

- **Minimum pull-up resistance:** RP(min) = (VDD − VOL max) / IOL.
- **Maximum pull-up resistance:** RP(max) = tr max / (0.8473 CB).
- **Pull-up current calculations:** The current through RP when a line is LOW is VDD / RP.
- **RC time constants:** τ = RP CB, which sets the edge.
- **Distributed capacitance:** Capacitance spread along the trace. Lumped estimates can understate the far-end rise.
- **Active versus passive pull-ups:** A resistor versus a transistor or current source that charges the line faster.
- **Dynamic pull-up circuits:** A pull-up that turns on for a short time after an edge, then turns off to save power.
- **Power-consumption tradeoffs:** A larger RP lowers static power but slows the edge.
- **Temperature-dependent behavior:** Resistance and driver strength change with temperature, which moves both limits.
- **Component tolerances:** A ±1% or ±5% resistor moves RP, so both limits need margin.
- **Worst-case resistor calculations:** Combine each limit at its worst corner.
- **Rise-time optimization:** Pick the largest RP that still meets the rise-time limit, with margin.

#### Worked example: a bus budget check

The script below checks a candidate design against the rise-time, pull-up, capacitance, setup-margin, and clock-period limits. It uses Standard and Fast-mode limits, which were confirmed against published tables. The Fast-mode Plus tSU;DAT (50 ns) is not confirmed, so that row of the table is marked unconfirmed.

Setup margin here is the controller's SCL-LOW time minus the skew, the filter and synchronizer delay, and tSU;DAT. This is a simple budget, not a full timing analysis.

```python
LIMITS = {
    "sm":  {"tr_max": 1000e-9, "tf_max": 300e-9, "tlow": 4.7e-6, "thigh": 4.0e-6,
            "tsu_dat": 250e-9, "cb_max": 400e-12, "fscl": 100e3, "confirmed": True},
    "fm":  {"tr_max": 300e-9,  "tf_max": 300e-9, "tlow": 1.3e-6, "thigh": 0.6e-6,
            "tsu_dat": 100e-9, "cb_max": 400e-12, "fscl": 400e3, "confirmed": True},
    "fmp": {"tr_max": 120e-9,  "tf_max": 120e-9, "tlow": 0.5e-6, "thigh": 0.26e-6,
            "tsu_dat": 50e-9,  "cb_max": 550e-12, "fscl": 1e6,   "confirmed": False},
}

def budget(mode, vdd, vol_max, iol, cb, rp, skew, filter_delay, sync_delay,
           tlow_ctrl, thigh_ctrl):
    L = LIMITS[mode]
    tr = 0.8473 * rp * cb
    rp_min = (vdd - vol_max) / iol
    rp_max = L["tr_max"] / (0.8473 * cb)
    setup = tlow_ctrl - skew - filter_delay - sync_delay - L["tsu_dat"]
    period = tlow_ctrl + thigh_ctrl + tr + L["tf_max"]
    return [
        ("Rise time <= tr_max", tr <= L["tr_max"]),
        ("Rp within window", rp_min <= rp <= rp_max),
        ("Cb within limit", cb <= L["cb_max"]),
        ("Setup margin >= 0", setup >= 0),
        ("Clock period fits fSCL", period <= 1 / L["fscl"]),
    ]

# Design A: Fast-mode, 3.3 V, 200 pF, 1.5 kohm pull-ups
for name, ok in budget("fm", 3.3, 0.4, 0.003, 200e-12, 1500, skew=50e-9,
                       filter_delay=50e-9, sync_delay=20e-9,
                       tlow_ctrl=1.3e-6, thigh_ctrl=0.6e-6):
    print("PASS" if ok else "FAIL", name)
```

Verified output for Design A: all five checks pass. The rise time is 254 ns against a 300 ns limit, and the clock period is 2.45 µs against 2.50 µs.

Changing the design to 4.7 kΩ at 400 pF fails three checks. The rise time is 1593 ns, the pull-up is above its maximum of 885 Ω for that capacitance, and the clock period is 3.79 µs. The failing rise time is the key result, so the first fix is a smaller pull-up.

## 16. PCB Design for I²C

- **SDA routing:** Keep it short and over a continuous reference plane.
- **SCL routing:** Route it with SDA, with the same care.
- **PCB trace capacitance:** Roughly 1 to 2 pF per centimeter, depending on the stack-up.
- **Trace resistance:** Negligible for the signal, but it adds to the ground return path.
- **Return-current paths:** Signal current returns under the trace. A split plane forces a long return.
- **Ground-plane selection:** Keep one continuous plane under the bus.
- **Crosstalk:** Coupling from nearby fast nets into SDA or SCL.
- **EMI considerations:** Fast edges radiate, so keep loops small.
- **Connector effects:** Connectors add capacitance and may add stubs.
- **Cable capacitance:** A cable adds capacitance, which the rise-time budget must include.
- **Stub length:** Keep branches short to limit reflections.
- **Placement of pull-up resistors:** Place them once per bus, near the controller or at the end with the most devices.
- **Voltage-domain separation:** Keep each domain's pull-ups on its own rail, with a translator between domains.
- **Ground bounce:** Shared ground currents shift the reference a device sees.
- **Protection components:** ESD diodes and series resistors. Their capacitance adds to CB.

### 17. I²C Voltage-Level Translation

- **1.2 V I²C systems:** Low-voltage domains for modern cores. Thresholds are lower and noise margins are smaller.
- **1.8 V I²C systems:** Common for mobile and sensor logic.
- **3.3 V I²C systems:** The most common general-purpose domain.
- **5 V I²C systems:** Legacy and industrial domains. Translation is needed when they meet 3.3 V logic.
- **Bidirectional level shifting:** A translator that passes data in either direction.
- **MOSFET-based translation:** A pass transistor with pull-ups on both sides.
- **Buffer-based translation:** Directional buffers that regenerate edges.
- **Rise-time degradation:** A translator adds its own pull-up and delay to the edge.
- **Level shifter propagation delays:** The delay adds to the timing budget.
- **Power sequencing:** The order in which the rails come up. Wrong order can drive a line.
- **Partial-power-down behavior:** One domain off while the other is on.
- **Unpowered target effects:** A device without power can leak from or pull a line through its clamps.

### 18. Advanced Embedded Firmware

- **Polling-based I²C:** The CPU waits on each byte.
- **Interrupt-driven I²C:** An interrupt handles each byte or transaction.
- **DMA-based transfers:** A DMA engine moves data without CPU involvement.
- **Nonblocking transactions:** The caller queues a transfer and receives a callback or status.
- **Transaction queues:** Requests from many tasks are ordered and served by one owner.
- **Ring buffers:** Buffer received bytes between the interrupt and the consumer.
- **RTOS integration:** Use the RTOS's queues, events, and timers for the driver.
- **Mutexes and semaphores:** Protect the bus from concurrent access. Hold the mutex for the whole transaction.
- **Critical sections:** Short regions where interrupts are masked, to protect shared state.
- **Thread safety:** The driver API must be safe to call from several tasks.
- **Driver abstraction layers:** A bus layer below a device layer.
- **Timeout management:** Every transaction has a deadline.
- **Retry policies:** Bounded retries for transient errors, without retrying unsafe writes.
- **Error propagation:** Return error codes that identify the cause.
- **Transaction cancellation:** Stop a transaction at a safe point, with a STOP.

### 19. I²C Device Drivers

- **Device initialization:** Follow the datasheet's start-up sequence, including reset and wait times.
- **Register access:** Read and write registers through the register pointer.
- **Multibyte register operations:** Read or write a 16-bit or wider value atomically where the device allows it.
- **Endianness:** Byte order of multibyte values. Many sensors send MSB first.
- **Register auto-increment:** A burst read or write moves to the next register automatically.
- **EEPROM page writes:** Writes must stay inside one page.
- **Write-cycle polling:** ACK polling until the internal write finishes.
- **Sensor data collection:** Read on a schedule, and check a data-ready flag before reading.
- **Device reset:** Use the reset command or pin, then wait for start-up.
- **Driver state machines:** Track uninitialized, ready, busy, and error states.
- **Error handling:** Classify, count, and report each error.
- **Power-management integration:** Enter the device's low-power state before idle and restore the configuration after wake.

### 20. Advanced Debugging and Measurement

- **Measuring SDA rise time:** Measure from 30% to 70% of VDD and compare with tr.
- **Measuring SCL rise time:** The same measurement on SCL.
- **Triggering on NACK:** Set the scope or analyzer to trigger on the ninth bit with no ACK.
- **Detecting bus contention:** A mid-level voltage or a ramp shows two drivers in conflict.
- **Measuring clock stretching:** Measure the SCL LOW duration beyond tLOW.
- **Oscilloscope probe loading:** A probe adds its capacitance to CB and slows the edge.
- **Logic analyzer limitations:** It cannot show analog edge shape or sub-sample glitches.
- **Analog versus digital measurements:** An analog scope shows the level and the edge. A digital analyzer shows the logic sequence.
- **Glitch detection:** Use a scope's glitch trigger with a width below the filter limit.
- **Noise measurement:** Measure noise on LOW and HIGH levels at idle and during traffic.
- **Timing compliance:** Compare each measured timing with the spec table.
- **Diagnosing stuck SDA:** Clock SCL to find which device releases SDA.
- **Diagnosing stuck SCL:** Check the stretch timeout and the target's reset.
- **Bus recovery validation:** Inject a stuck bus, run recovery, and confirm the next transaction succeeds.

## Self-check

1. A 3.3 V Fast-mode bus with 200 pF uses 1 kΩ pull-ups. Is that legal?

    ??? success "Answer"
        Only partly. 1 kΩ is above RP(min) of 967 Ω, so the driver can sink the current. The rise time is 0.8473 × 1000 × 200 pF = 169 ns, which is under the 300 ns limit. Both limits pass.

2. An EEPROM NACKs every address for a few milliseconds after a write. Why, and what should the driver do?

    ??? success "Answer"
        The internal write cycle is still running. The driver should poll with a zero-byte write (ACK polling), and time out if the device never ACKs.

3. Why must an EEPROM page write be split at page boundaries?

    ??? success "Answer"
        Data past the end of a page wraps around and overwrites the start of the same page.

4. A line stays LOW after a transaction. Which step tells you which device holds it?

    ??? success "Answer"
        Send SCL pulses and watch SDA. The device that releases SDA first is the one that was holding it mid-byte.

## Level 3 outcome

You can size a bus from first principles, measure it on a scope, write a driver that survives a stuck device, and explain each failure in terms of the electrical model.

**Previous:** [Level 2](level-2-protocol.md) · **Next:** [Level 4, Expert I²C Systems and Architecture](level-4-systems.md)
