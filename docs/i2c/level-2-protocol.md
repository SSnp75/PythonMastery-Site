---
title: "I²C Level 2: Protocol Engineering"
description: Transaction structure, timing budgets, controller and target state machines, clock stretching, and arbitration
---

# I²C Level 2: Protocol Engineering <span class="pm-badge pm-badge-competent">Level 2</span>

<div class="pm-topic-header">
  <strong>🔌 I²C Mastery</strong>
  <div class="pm-topic-meta">
    <span>Stage: Intermediate</span>
    <span>📚 Prerequisites: <a href="../level-1-fundamentals/">Level 1</a></span>
  </div>
</div>

---

!!! info "Goal"
    Understand protocol behavior, timing relationships, and controller operation. Analyze complete transactions and diagnose protocol-level problems.

## What you'll learn

- [x] Build and decode complete read and write transactions, including repeated START
- [x] Compute the timing budget for a given SCL frequency
- [x] Describe the controller and target state machines
- [x] Explain clock stretching and its failure modes
- [x] Explain how wired-AND arbitration picks one winner
- [x] Diagnose protocol faults from a protocol-analyzer trace

---

## 7. Complete transaction structure

*A transaction is a sequence of START, address, data, and STOP phases that the controller drives.*

### The sequence

| Step | Who drives SDA | What happens |
|---|---|---|
| START generation | Controller | SDA falls while SCL is HIGH |
| Address transmission | Controller | Seven address bits plus R/W |
| Address recognition | Target | Matching target pulls SDA LOW for ACK |
| ACK generation | Receiver | Pulls SDA LOW during the ninth clock |
| Data byte | Transmitter | Eight bits, MSB first |
| Repeated START | Controller | START without a prior STOP, to change direction |
| STOP generation | Controller | SDA rises while SCL is HIGH |

### Common transaction patterns

```
 Write one byte:      S addr+W  ACK  reg  ACK  data  ACK  P
 Read one byte:       S addr+W  ACK  reg  ACK  Sr addr+R  ACK  data  NACK  P
 Sequential read:     S addr+R  ACK  d0   ACK  d1  ACK ... dN  NACK  P
 Sequential write:    S addr+W  ACK  reg  ACK  d0  ACK  d1  ACK ... P
```

**Register pointer.** Many devices hold an internal pointer. A write with the register number moves the pointer, and later reads start there. A device may increment the pointer after each byte (auto-increment) or keep it fixed (FIFO-style data registers).

**Combined transactions.** A repeated START lets the controller write the register number and read the value without releasing the bus. Another controller cannot insert a STOP and change the pointer in between.

**Sequential and burst transfers.** One transaction can move many bytes. Burst length is limited by the target's buffer and by the controller's transfer size.

**Random-access memory.** An EEPROM read uses the same write-then-read pattern, with a two-byte address for larger parts.

## 8. Detailed timing

*Timing limits set the maximum speed, and the hold and setup margins set how reliably each bit is sampled.*

### Parameters to know

| Parameter | Meaning | Standard (100 kHz) | Fast (400 kHz) | Fast-mode Plus (1 MHz) |
|---|---|---|---|---|
| tLOW | SCL LOW time, minimum | 4.7 µs | 1.3 µs | 0.5 µs |
| tHIGH | SCL HIGH time, minimum | 4.0 µs | 0.6 µs | 0.26 µs |
| tSU;DAT | SDA setup before SCL rises, minimum | 250 ns | 100 ns | 50 ns |
| tHD;DAT | SDA hold after SCL falls | 0 ns, minimum | 0 ns, minimum | 0 ns, minimum |
| tSU;STA | Repeated START setup, minimum | 4.7 µs | 0.6 µs | 0.26 µs |
| tHD;STA | START hold, minimum | 4.0 µs | 0.6 µs | 0.26 µs |
| tSU;STO | STOP setup, minimum | 4.0 µs | 0.6 µs | 0.26 µs |
| tBUF | Bus free time between STOP and START | 4.7 µs | 1.3 µs | 0.5 µs |

!!! note "Verification status"
    Standard-mode and Fast-mode values match published Microchip timing tables, which list 600 ns for Fast-mode tSU;STA, tHD;STA, and tSU;STO. One TI table lists 0.9 µs for Fast-mode tSU;STA, which this page does not follow. Fast-mode Plus tLOW (0.5 µs), tHIGH (0.26 µs), and the 120 ns rise and fall limits match Microchip 1 MHz-mode tables. Fast-mode Plus tSU;DAT (50 ns) and tSU;STA (0.26 µs) are not confirmed in this review. Check those two values against UM10204 before using them in a design.

!!! note "Clock period is the sum"
    `fSCL = 1 / (tLOW + tHIGH + rise + fall)` approximately. Rise and fall time take time from the period. At 400 kHz the period is 2.5 µs, and rise time at a heavy bus can take up a large part of it. Level 3 covers rise and fall.

### Timing budget

For a target that sets tHD;DAT, the hold margin is the time between SCL falling and the target's internal sample. The controller must keep SDA stable through that window. Tight designs break when a controller's output skew exceeds the hold margin.

### Noise-spike suppression

Fast-mode and Fast-mode Plus devices must suppress spikes up to 50 ns. The filter delays SDA and SCL slightly, which matters for timing margins. Level 3 covers filter design, and Level 5 covers the RTL.

## 9. Controller and target state machines

*A controller and a target each run a small state machine, and the protocol is correct only when both agree on the state.*

### Controller states

```
 IDLE ──START──► ADDRESS ──ACK──► DATA_TX ─┬─► ACK_CHECK ──► DATA_TX ...
                    │                     └─► DATA_RX ──► ACK_SEND ...
                    └──NACK──► STOP/RESTART (error path)
```

- **Controller transmit.** Sends address or data bits and reads the ACK.
- **Controller receive.** Reads data bits and drives ACK or NACK.
- **Transaction completion.** Generates STOP, or a repeated START to continue.
- **Error state.** Triggered by a NACK, arbitration loss, a timeout, or a stuck line. The controller must clear it before the next transaction.

### Target states

- **Idle.** Watches for START, then the address byte.
- **Address match.** Compares the received address to its own address and ACKs on a match.
- **Receive.** Samples data bits and ACKs each byte.
- **Transmit.** Drives data bits and waits for the controller's ACK or NACK.
- **Stop detection.** Returns to idle. A target must detect STOP and repeated START reliably, or the next transaction starts in the wrong state.

!!! tip "Design the error path first"
    Most protocol bugs live in the transitions for NACK, lost arbitration, and stuck lines. Write those transitions before the happy path.

### Repeated START processing

A target sees START while it is already in a transaction. It treats that START as a repeated START and starts a new address phase. It must not reset the internal register pointer unless the datasheet says so.

## 10. Clock stretching

*A target can hold SCL LOW to ask the controller to wait.*

### How it works

The target pulls SCL LOW after the controller releases it. The controller monitors SCL, so it does not move on until SCL rises. In a correct controller, the SCL-high phase starts only after SCL actually goes high.

```
 Controller releases SCL ──► target holds SCL LOW ──► target releases ──► controller continues
```

### Where stretching happens

- **During a read.** The target stretches while it prepares the next byte.
- **During a write.** The target stretches while it stores the byte or handles a slow internal operation.
- **Slow target behavior.** A sensor that needs time to convert a reading may stretch SCL until the result is ready.

### Controller compatibility

Not every controller supports clock stretching. A controller that ignores SCL can send SCL high too early and corrupt the transfer. Check the controller's documentation before connecting a stretching target.

### Stretch timeouts

An unbounded stretch hangs the bus. Good designs set a stretch timeout: the controller gives up after a fixed time, sends STOP, and reports an error. SMBus fixes the limit at about 25 to 35 ms (Level 4).

### Limitations

- A controller may have a maximum stretch time in hardware.
- Clock synchronization means every controller on the bus follows the stretched SCL, so one slow target slows the whole bus.

## 11. Arbitration

*When two controllers start at once, wired-AND logic lets one win without corrupting the winner's message.*

### Wired-AND behavior

Each controller reads back SDA while it drives it. When a controller sends a HIGH bit but reads LOW, another device is pulling the line low. That controller has lost arbitration.

```
 Bit position            1     2     3
 Controller A sends      1     0     1
 Controller B sends      1     1     0
 Bus (wired-AND)         1     0     1
```

- Bit 1: both send 1 and read 1. Both continue.
- Bit 2: A sends 0 and B sends 1. The bus reads 0, so B reads a LOW it did not drive. B loses and releases SDA.
- Bit 3: only A is still driving. The bus carries A's bits without corruption.

When two messages differ, the first position where one sends 0 and the other sends 1 decides the winner. The controller that sent the 0 keeps the bus. For addresses, that means the lower address wins.

### Arbitration during addressing

Arbitration happens during the address and data bits. If two controllers address different targets, the one with the lower address bits wins. If two controllers address the same target, the one with the lower data bits wins later.

### Arbitration-loss detection

The losing controller releases SDA, stops driving, and waits for the bus to become free. It must not drive a STOP on a bus it does not own.

### Retry mechanisms

After losing, a controller retries after a bus-free period. Random backoff prevents two controllers from colliding on every retry. Level 4 covers fairness and starvation.

### Corner cases

- Arbitration during repeated START.
- A controller that starts a START and collides with another controller's START.
- A controller that loses while sending the ACK bit. This rarely happens, but a correct design still handles it.

## 12. Addressing and special commands

*The reserved address space carries general call, START byte, device ID, and bus-clear commands.*

### Ten-bit addressing

A ten-bit address uses the reserved prefix `11110`. The first byte is `11110 A9 A8 R/W`, and the second byte is `A7` to `A0`. For a read, the controller sends the first byte as a write, then sends a repeated START with the same prefix and R/W = 1.

### General call

Address `0x00` with the second byte `0x06` resets or initializes every device that supports the general call. Use it with care: every device on the bus responds.

### Software reset

The general call reset sequence is an example of a broadcast command. Some devices use a dedicated reset sequence.

### START byte

The START byte `0x01` is sent after START to let a high-speed controller wake up. It is not an address, so no target ACKs it.

### Device ID

Some devices answer a device-ID read that reports manufacturer, part number, and revision. Use it to confirm the part you think you are talking to.

### Bus clear

A target stuck holding SDA LOW can be released by sending up to nine clock pulses. Level 3 and Level 4 cover recovery.

### Address assignment

Fixed addresses are the default. Some systems set addresses with pins, EEPROM, or fuses. Level 4 covers dynamic assignment with I3C.

## 13. Intermediate debugging

*A protocol analyzer decodes the trace, and the engineer finds the first event that does not match the specification.*

### Checklist

| Symptom | Likely cause | First check |
|---|---|---|
| No ACK on the address | Wrong address, no power, or no pull-up | Address byte on the trace |
| ACK on address, NACK on data | Target rejects the register or data | Register number and target state |
| Extra START or missing STOP | Controller state error | Sequence of START and STOP events |
| Bus stuck LOW | Target or controller holding a line | Which line stays low, and during which phase |
| Data changes on SCL HIGH | Timing violation or glitch | Edge placement against SCL |
| Intermittent failure | Marginal timing or noise | Rise time and glitch count |

### Measuring clock stretching

Compare the SCL-LOW duration with the nominal tLOW. A long low phase on a target-driven line is a stretch. Measure it on every transaction type. A stretch that appears only on writes points at the target's write-cycle handling.

### Transaction failure analysis

Record the first event that differs from the expected sequence, not the last one. An error at the end often has its cause earlier, such as a missed ACK that changed the target's state.

---

## A write, a repeated START, and a read

```mermaid
sequenceDiagram
    participant C as Controller
    participant T as Target 0x48
    C->>T: START, address 0x48 + W
    T-->>C: ACK
    C->>T: Register pointer 0x00
    T-->>C: ACK
    C->>T: Repeated START, address 0x48 + R
    T-->>C: ACK
    T->>C: Data byte
    C-->>T: NACK (last byte)
    C->>T: STOP
```

## Worked example: decoding a captured trace

A logic analyzer gives you samples of SCL and SDA. The decoder below turns them into protocol events. It uses three rules:

- A START is SDA falling while SCL is HIGH. If a transaction is already open, the event is a repeated START.
- A STOP is SDA rising while SCL is HIGH.
- Each SCL rising edge samples one bit. Every ninth bit is the ACK: 0 means ACK, 1 means NACK.

```python
def decode(samples):
    """samples: list of (scl, sda) levels in time order."""
    events, bits, in_tx = [], [], False
    prev = (1, 1)
    for scl, sda in samples:
        p_scl, p_sda = prev
        if p_scl == 1 and scl == 1 and p_sda == 1 and sda == 0:
            events.append("RSTART" if in_tx else "START")
            in_tx, bits = True, []
        elif p_scl == 1 and scl == 1 and p_sda == 0 and sda == 1:
            events.append("STOP")
            in_tx, bits = False, []
        elif p_scl == 0 and scl == 1 and in_tx:
            bits.append(sda)
            if len(bits) == 9:
                value = int("".join(map(str, bits[:8])), 2)
                events.append(("BYTE", value, "ACK" if bits[8] == 0 else "NACK"))
                bits = []
        prev = (scl, sda)
    return events
```

The decoder was tested on two generated waveforms. The first is a write of `0x1A` to register `0x00` of device `0x48`, and it decodes to `START`, `0x90` ACK, `0x00` ACK, `0x1A` ACK, `STOP`. The second is a write, a repeated START, and a read that the target NACKs. It decodes to `START`, `0x90` ACK, `0x00` ACK, `RSTART`, `0x91` ACK, `0x5F` NACK, `STOP`.

!!! note "What this decoder does not handle"
    It has no timing checks and no glitch filter. It also assumes clean, sampled levels. Real captures need the sample rate high enough to see every edge, and a real analyzer adds timing and error checks on top of this logic.

## Complete topic checklist

### 7. Complete I²C Transaction Structure

- **START generation:** The controller pulls SDA LOW while SCL is HIGH, then pulls SCL LOW to begin the first bit.
- **Address transmission:** The controller sends seven address bits and R/W.
- **Address recognition:** Each target compares the received address with its own.
- **Read/write bit processing:** The R/W bit selects whether the target transmits or receives the next bytes.
- **ACK generation:** The receiver pulls SDA LOW during the ninth clock.
- **Data-byte transmission:** The sender shifts eight bits out, MSB first.
- **Data-byte reception:** The receiver samples eight bits, then sends ACK or NACK.
- **Repeated START:** A new START without a STOP, which changes direction or address without releasing the bus.
- **STOP generation:** SDA rises while SCL is HIGH, which releases the bus.
- **Combined transactions:** A write of the register pointer, a repeated START, then a read in one transfer.
- **Sequential reads:** Read consecutive bytes, with the controller ACKing each byte except the last.
- **Sequential writes:** Write consecutive bytes after one address and register pointer.
- **Register-pointer operations:** The device keeps an internal pointer, set by a write, that selects the next register.
- **Random-access memory operations:** Set an address pointer, then read or write at that location.
- **Burst transfers:** One transaction moves many bytes, limited by the target's buffer.

### 8. Detailed I²C Timing

- **SCL clock frequency:** The bus clock rate, set by the controller's divider.
- **Clock HIGH time:** tHIGH. The minimum time SCL stays HIGH.
- **Clock LOW time:** tLOW. The minimum time SCL stays LOW.
- **SDA setup time:** tSU;DAT. SDA must settle before SCL rises.
- **SDA hold time:** tHD;DAT. SDA must hold after SCL falls.
- **START setup time:** tSU;STA. Time from SCL HIGH to the falling SDA edge of a repeated START.
- **START hold time:** tHD;STA. Time from the START edge to the first SCL fall.
- **STOP setup time:** tSU;STO. Time from SCL HIGH to the rising SDA edge of STOP.
- **Bus free time:** tBUF. Minimum idle time between a STOP and the next START.
- **Rise time:** tr. The 30% to 70% rise, set by the pull-up and capacitance.
- **Fall time:** tf. The 70% to 30% fall, set by the driver.
- **Data-valid timing:** tVD;DAT. Maximum time for valid data after SCL falls.
- **Noise-spike suppression:** Filters remove spikes shorter than the spec limit, typically 50 ns in Fast-mode and Fast-mode Plus.
- **Timing constraints for different modes:** Each mode has its own table of limits. Use the table for the mode you run.

### 9. Controller and Target State Machines

- **Controller transmit state:** Sends address or data bits and checks the ACK.
- **Controller receive state:** Reads data bits and sends ACK or NACK.
- **Target transmit state:** Drives data bits after an address match on a read.
- **Target receive state:** Samples data bits after an address match on a write.
- **Address-match detection:** The target compares the address byte with its own.
- **ACK state:** The ninth clock, when the receiver drives SDA.
- **NACK state:** SDA stays HIGH in the ninth clock.
- **START detection:** The target watches for SDA falling while SCL is HIGH.
- **STOP detection:** The target watches for SDA rising while SCL is HIGH.
- **Repeated START processing:** The target treats a START inside a transaction as a new address phase.
- **Transaction completion:** The state machine returns to idle after STOP.
- **Error-state handling:** The machine enters an error state on NACK, arbitration loss, or timeout, and recovers before the next transaction.

### 10. Clock Stretching

- **Clock-stretching fundamentals:** A target holds SCL LOW to pause the controller.
- **Target-controlled stretching:** The target decides when to release SCL.
- **SCL monitoring:** The controller reads SCL and waits for it to go HIGH.
- **Stretching during read operations:** The target stretches while it prepares the next byte.
- **Stretching during write operations:** The target stretches while it stores a byte or runs an internal operation.
- **Slow target behavior:** A device that needs time to convert or store data.
- **Clock synchronization:** Several controllers follow the slowest SCL.
- **Clock-stretching limitations:** Controllers without stretch support can corrupt the transfer, and long stretches stall the bus.
- **Controller compatibility:** Check the controller before connecting a stretching target.
- **Stretch timeout policies:** Abort and report after a fixed time.

### 11. I²C Arbitration

- **Multi-controller architecture:** More than one controller can start a transaction on a shared bus.
- **Arbitration fundamentals:** The first bit where one controller sends 0 and another sends 1 decides the winner.
- **Wired-AND behavior:** The bus carries the AND of all driven values, so a LOW from any device wins.
- **Arbitration during addressing:** The address bits decide the winner.
- **Arbitration during data transmission:** Data bits decide the winner after a shared address.
- **Arbitration-loss detection:** The controller reads SDA as HIGH when it sent HIGH and sees LOW.
- **Controller release behavior:** The loser releases SDA and SCL, and does not drive STOP.
- **Retry mechanisms:** The loser retries after the bus is free, with a delay that avoids repeated collisions.
- **Clock synchronization:** Each controller waits for SCL to rise before it times its LOW phase.
- **Arbitration corner cases:** Collisions during START, ACK, and repeated START need explicit handling.

### 12. Addressing and Special Commands

- **Seven-bit addressing implementation:** Decode the address byte and compare it with the device address.
- **Ten-bit address sequences:** Write with the 11110 prefix, then the second byte. For a read, a repeated START and the prefix with R/W = 1.
- **General Call:** Address 0x00 with the second byte 0x06 resets every device that supports it.
- **Software reset:** A broadcast or device-specific reset sequence.
- **START byte:** The byte 0x01 after START, used to signal high-speed mode. No target acknowledges it.
- **Device ID:** A standard read that returns manufacturer, part, and revision.
- **Reserved address ranges:** Addresses reserved for special functions. Do not assign them to ordinary devices.
- **Bus clear:** Up to nine SCL pulses to release a target holding SDA LOW.
- **Address assignment strategies:** Fixed addresses, address pins, EEPROM or fuse configuration, and dynamic assignment.
- **Target identification:** Use the device ID or a known register to confirm the part.

### 13. Intermediate Debugging

- **Protocol analyzer decoding:** Decode START, address, data, ACK, and STOP from captured waveforms.
- **START/STOP identification:** Find the edges that occur while SCL is HIGH.
- **ACK/NACK analysis:** Check the ninth bit of each byte, and find which byte lost its ACK.
- **Repeated START debugging:** Check that the target handles a START inside a transaction.
- **Clock-stretching measurements:** Measure how long SCL stays LOW on each transaction type.
- **Timing violations:** Compare measured tLOW, tHIGH, and setup and hold times with the limits.
- **Address conflicts:** Two devices respond to one address, which the trace shows as overlapping ACKs or corrupted data.
- **Unexpected STOP conditions:** A STOP that appears where the target expected more data.
- **Bus timeout detection:** A timer that catches a transaction that stops progressing.
- **Transaction failure analysis:** Find the first event that differs from the expected sequence.

## Self-check

1. Two controllers start together and send addresses `0x50` and `0x48`. Which one wins arbitration?

    ??? success "Answer"
        `0x48`. The two addresses first differ at bit 4 (value 0x10), where `0x50` sends 1 and `0x48` sends 0. The 0 wins the wired-AND bus.

2. A target holds SCL LOW for 3 ms. What should the controller do?

    ??? success "Answer"
        Wait for SCL to release, as long as the stretch stays within the timeout policy. If the stretch goes past the limit, abort, send STOP, and report the error.

3. Why does a repeated START keep the bus in one transaction?

    ??? success "Answer"
        It does not send STOP, so the bus is never released. No other controller can start, and the register pointer set by the first write is still in place.

4. A trace shows two ACKs on the address byte, followed by corrupted data. What is the likely cause?

    ??? success "Answer"
        Two targets share one address, so both ACK and their data collides. Check the address map, or use an address translator or mux.

## Level 2 outcome

You can analyze complete I²C transactions on a trace, identify the first protocol violation, and explain the cause in terms of the state machines and timing limits.

**Previous:** [Level 1](level-1-fundamentals.md) · **Next:** [Level 3, Advanced Electrical Design and Firmware](level-3-electrical-firmware.md)
