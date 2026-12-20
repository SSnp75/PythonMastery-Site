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

Values are typical minimums from UM10204. Confirm them against the revision you cite, because the specification has changed between versions.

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

## Level 2 outcome

You can analyze complete I²C transactions on a trace, identify the first protocol violation, and explain the cause in terms of the state machines and timing limits.

**Previous:** [Level 1](level-1-fundamentals.md) · **Next:** [Level 3, Advanced Electrical Design and Firmware](level-3-electrical-firmware.md)
