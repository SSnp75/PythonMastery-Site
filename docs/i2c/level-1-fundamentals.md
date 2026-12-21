---
title: "I²C Level 1: Fundamentals"
description: Bus architecture, START and STOP, ACK, addressing, speed modes, and basic transactions
---

# I²C Level 1: Fundamentals <span class="pm-badge pm-badge-beginner">Level 1</span>

<div class="pm-topic-header">
  <strong>🔌 I²C Mastery</strong>
  <div class="pm-topic-meta">
    <span>Stage: Foundation</span>
    <span>📚 Prerequisites: none beyond basic digital logic</span>
  </div>
</div>

---

!!! info "Goal"
    Understand I²C communication and implement basic read and write transactions.

## What you'll learn

- [x] Describe the two-wire bus and why it uses open-drain outputs
- [x] Identify START, STOP, ACK, and NACK on a waveform
- [x] Build a 7-bit address byte and decode the read/write bit
- [x] Name the speed modes and their nominal rates
- [x] Run a basic register read and write on a real device

---

## 1. Introduction to I²C

*I²C is a short-distance, multi-device serial bus that uses two shared wires.*

I²C (Inter-Integrated Circuit, pronounced "I-squared-C") was developed by Philips, now NXP, in the early 1980s. It connects a microcontroller to sensors, EEPROMs, real-time clocks, ADCs, GPIO expanders, and displays on one board.

| Property | I²C | SPI | UART | 1-Wire |
|---|---|---|---|---|
| Wires | 2 (plus ground) | 4+ (SCK, MOSI, MISO, CS per device) | 2 (TX, RX) | 1 (plus ground) |
| Clocking | Synchronous, shared SCL | Synchronous, shared SCK | Asynchronous, agreed baud rate | Timing-based |
| Devices per bus | Many, by address | Many, one chip-select each | Usually two | Many, by ROM ID |
| Duplex | Half-duplex | Full-duplex | Full-duplex | Half-duplex |
| Typical speed | 100 kbit/s to 3.4 Mbit/s | Tens of Mbit/s and up | 9600 to a few Mbit/s | About 16 kbit/s |
| Strength | Few wires, addressing, ACK | Fast, simple, full-duplex | Simple, point-to-point | Very few wires |
| Weakness | Slower, pull-up sensitive | Pin-hungry for many devices | No addressing | Slow, strict timing |

**Serial versus parallel.** I²C sends one bit at a time on each wire. Parallel buses send several bits per clock, which needs more pins.

**Synchronous versus asynchronous.** I²C is synchronous. The controller drives a clock on SCL, so every receiver samples on a known edge. UART has no shared clock, so both ends must agree on a baud rate in advance.

**Half-duplex.** SDA carries data in both directions, but only one device drives it at a time.

**Advantages.** Two wires, many devices, built-in addressing, and a per-byte acknowledgment.

**Limitations.** Limited speed compared with SPI, capacitance-limited bus length, and failures that can lock the bus if one device holds a line low.

## 2. Physical architecture

*Two wires, open-drain drivers, and pull-up resistors form a shared bus.*

```
              VDD                     VDD
               │                       │
              Rp                      Rp
               │                       │
   SCL ────────┴──── SCL ─────┬──────── SCL ───────
                              │
   SDA ────────┴──── SDA ─────┴──────── SDA ───────
              ┌──┐                  ┌──┐
              │ C│ controller       │ T│ target (sensor)
              └──┘                  └──┘
```

- **SDA** (serial data) carries address and data bits.
- **SCL** (serial clock) is driven by the controller. Targets may hold it low to stretch the clock (Level 2).
- **Controller** starts and stops transactions and generates SCL. **Target** responds when addressed. Older texts call these "master" and "slave."
- **Open-drain outputs.** A device can pull a line LOW through an NMOS transistor. Nothing actively drives it HIGH. A pull-up resistor to VDD does that job.
- **Bus idle.** Both lines are HIGH when the bus is free.
- **Logic levels.** A LOW is a voltage near ground that the output transistor pulls down to. A HIGH is whatever the pull-up raises the line to. Input thresholds are fractions of VDD, not fixed voltages.

Because devices can only pull lines low, wired-AND logic results. The line reads LOW if any device pulls it low.

!!! note "Why open-drain"
    Open-drain lets several devices share a line without contention. Two devices that both try to drive HIGH never fight, because no device drives HIGH. Level 3 covers how the pull-up value sets speed and power.

## 3. Communication fundamentals

*START and STOP frame the transaction. Each byte is eight data bits and one ACK bit.*

### START and STOP

- **START:** SDA falls while SCL is HIGH.
- **STOP:** SDA rises while SCL is HIGH.
- **Repeated START (Sr):** another START without a STOP first. Level 2 covers it.

SDA changes only while SCL is LOW, except for START and STOP. This rule is what lets a receiver tell data bits from control conditions.

### Data bits and ACK

- Each byte has eight data bits, sent **most significant bit first**.
- The transmitter changes SDA while SCL is LOW. The receiver samples while SCL is HIGH.
- A ninth clock pulse follows each byte. The receiver drives the ninth bit.
  - **ACK:** the receiver pulls SDA LOW during the ninth clock.
  - **NACK:** SDA stays HIGH. A NACK from a target usually means "not present" or "not ready," or it signals the end of a read.

### Basic transaction structure

```
 S | address + R/W | ACK | data byte | ACK | data byte | NACK | P
```

`S` is START. `P` is STOP. The controller sends the address byte, and the addressed target acknowledges. For a write, the controller sends data bytes. For a read, the target sends data bytes and the controller acknowledges each one, except the last, which it NACKs.

## 4. Addressing

*Every target has an address. The first byte of a transaction selects the target and the direction.*

### Seven-bit addressing

The address byte holds a 7-bit address and a read/write bit:

```
  bit 7 6 5 4 3 2 1 0
      A6 A5 A4 A3 A2 A1 A0 R/W
```

- `R/W = 0` means write (controller to target).
- `R/W = 1` means read (target to controller).

A device with 7-bit address `0x48` (binary `1001000`) uses address byte `0x90` for a write and `0x91` for a read.

!!! warning "Address conventions in datasheets"
    Datasheets show addresses in three ways: the 7-bit value (`0x48`), the 8-bit write address (`0x90`), and the 8-bit read address (`0x91`). Check which one the datasheet uses before you write code. Most Linux and Python libraries take the 7-bit value.

### Ten-bit addressing

Ten-bit addressing sends two address bytes. The first is `11110 A9 A8 R/W`, and the second carries `A7` to `A0`. It extends the address space and is rare in practice. Level 2 covers the sequence.

### Reserved addresses

Addresses `0x00` to `0x07` and `0x78` to `0x7F` are reserved. The general call address `0x00` and the START byte are used for broadcasts and special commands. Do not assign them to ordinary devices.

### Address selection pins

Many sensors and EEPROMs have address pins (A0, A1, A2, or ADDR) that set the lower bits. Tie them to GND or VDD to choose between several identical devices on one bus.

### Address scanning

Writing a zero-byte transaction to every address and noting which ones ACK is the basic bus scan. Scans can disturb some devices, so run them only on a bus you control.

### Address conflicts

Two devices with the same address on one bus will both respond. The result is garbled data, not a clean error. A bus scan finds the conflict, and the datasheet tells you whether the address is fixed or configurable.

## 5. Operating modes

*Speed modes trade bus speed against pull-up strength and capacitance.*

| Mode | Nominal rate | Direction | Notes |
|---|---|---|---|
| Standard-mode (Sm) | 100 kbit/s | Bidirectional | Lowest speed, most tolerant of capacitance |
| Fast-mode (Fm) | 400 kbit/s | Bidirectional | Most common general-purpose mode |
| Fast-mode Plus (Fm+) | 1 Mbit/s | Bidirectional | Stronger output drivers needed |
| High-speed mode (Hs) | 3.4 Mbit/s | Bidirectional | Separate start-up sequence (Level 4) |
| Ultra Fast-mode (UFm) | 5 Mbit/s | Unidirectional | Push-pull, no ACK (Level 6) |

These are the nominal maximum rates in NXP's specification. [nxp.com](https://www.nxp.com/docs/en/user-guide/UM10204.pdf)

**Speed-mode compatibility.** A slower device can share a bus with faster devices, and the bus runs at the speed of the slowest mode that is active. Some devices cannot tolerate a faster clock than they were designed for, so check each datasheet.

**Basic electrical differences.** Faster modes need lower pull-up values, stronger drivers, and tighter rise and fall times. Level 3 derives these limits.

## 6. Introductory practical applications

*Level 1 practice uses common parts that expose the basic transaction types.*

| Device type | Typical address range | What to read or write |
|---|---|---|
| Temperature sensor | `0x48` to `0x4B` | Read a 2-byte temperature register |
| EEPROM | `0x50` to `0x57` | Write a page, then read it back |
| Real-time clock | Often `0x68` | Read seconds, minutes, hours registers |
| ADC | Set by address pin | Write a configuration register, then read a conversion |
| GPIO expander | `0x20` to `0x27` | Write an output register, read an input register |
| OLED display | `0x3C` or `0x3D` | Send command and data bytes |

### Reading a register

Most I²C devices use a register-pointer model. The controller writes the register number, then reads the data. A repeated START joins the two steps (Level 2).

```python
# Register read on Linux with smbus2 (pip install smbus2).
# Address 0x48, register 0x00 (temperature on a common sensor).
from smbus2 import SMBus

with SMBus(1) as bus:                        # /dev/i2c-1
    raw = bus.read_word_data(0x48, 0x00)     # returns a 16-bit value, byte-swapped
    value = ((raw & 0xFF) << 8 | raw >> 8)   # swap to big-endian
```

!!! note "Byte order"
    `read_word_data` returns the two bytes in the order the device sends them, reversed by the library. Many sensors send the most significant byte first. Check the datasheet before you trust a value.

### Troubleshooting a missing ACK

When a target never acknowledges, the cause is almost always one of these:

1. The address is wrong, or the address is configured by a pin you did not set.
2. The device has no power, or its reset line is held.
3. SDA or SCL has no pull-up, or the pull-up is missing from one side.
4. The bus is stuck, and one device is holding a line LOW (see Level 3).
5. Two targets share an address.

A logic analyzer shows which case applies in a few seconds. Without one, start with the address and the pull-ups.

!!! note "Basic logic-analyzer use"
    Set the analyzer to I²C decode on SDA and SCL with the right pull-up level. Confirm START and STOP, check that the address byte matches, and read the ACK bit after each byte.

---

## Complete topic checklist

Every roadmap item for this level appears below, with a short definition. Sections above cover the main ideas in depth.

### 1. Introduction to I²C

- **History and evolution of I²C:** Philips introduced I²C in the early 1980s for TV receiver circuits. NXP maintains the specification, and later revisions added faster modes.
- **Inter-Integrated Circuit communication:** A synchronous serial bus for chips on the same board or within one device.
- **I²C applications:** Sensors, EEPROMs, real-time clocks, ADCs, GPIO expanders, displays, and power-management ICs.
- **Advantages and limitations:** Few pins and built-in addressing, against lower speed, capacitance limits, and exposure to bus lock-up.
- **I²C versus SPI:** I²C shares two wires and addresses devices in software. SPI uses one chip-select per device and is faster and full-duplex.
- **I²C versus UART:** UART is point-to-point and asynchronous. I²C is a multi-device, clocked bus.
- **I²C versus 1-Wire:** 1-Wire uses one data wire with timing-based signaling. I²C has a separate clock and a per-byte acknowledgment.
- **Synchronous versus asynchronous communication:** I²C shares a clock on SCL. UART agrees on a baud rate in advance.
- **Serial versus parallel communication:** I²C sends one bit per clock on SDA. Parallel buses send several bits per clock.
- **Half-duplex communication:** Data moves in one direction at a time on SDA.

### 2. I²C Physical Architecture

- **Two-wire bus architecture:** SDA and SCL, plus a common ground.
- **Serial Data (SDA):** The bidirectional data line.
- **Serial Clock (SCL):** The clock line, driven by the controller.
- **Controller and target devices:** The controller starts transactions and generates SCL. Targets respond to their addresses. Older texts say "master" and "slave."
- **Multi-device communication:** Many targets share one pair of wires and answer by address.
- **Shared bus architecture:** All devices connect to the same lines, so only one can drive at a time.
- **Open-drain output architecture:** Each device can only pull a line LOW. Pull-up resistors raise it.
- **Pull-up resistors:** They set the rise time and the current a driver must sink.
- **Bus idle conditions:** Both lines are HIGH when no transaction is active. The bus must stay idle for tBUF before a new START.
- **Logic HIGH and LOW levels:** LOW is pulled to near ground. Input thresholds are fractions of VDD, typically 0.3 VDD (LOW) and 0.7 VDD (HIGH).

### 3. I²C Communication Fundamentals

- **START condition:** SDA falls while SCL is HIGH.
- **STOP condition:** SDA rises while SCL is HIGH.
- **Data transmission:** The sender changes SDA while SCL is LOW.
- **Data reception:** The receiver samples SDA while SCL is HIGH.
- **Eight-bit data format:** Each byte is eight bits plus one ACK or NACK bit.
- **Acknowledgment (ACK):** The receiver pulls SDA LOW in the ninth clock.
- **Negative acknowledgment (NACK):** SDA stays HIGH in the ninth clock. It signals absence, busy state, or the end of a read.
- **Most significant bit first:** Bit 7 is sent first.
- **Clock-controlled transfers:** The controller generates every clock pulse, so no bit moves without SCL.
- **Basic transaction structure:** START, address with R/W, ACK, data bytes with ACK, then STOP.

### 4. I²C Addressing

- **Seven-bit addressing:** The usual form. Six or seven address bits plus R/W in one byte.
- **Ten-bit addressing:** A reserved prefix (11110) plus two address bytes. Level 2 covers the sequence.
- **Address byte structure:** Seven address bits in bits 7 to 1, with R/W in bit 0.
- **Read/write direction bit:** 0 for write, 1 for read.
- **Address acknowledgment:** The matching target pulls SDA LOW in the ninth clock.
- **Reserved addresses:** 0x00 to 0x07 and 0x78 to 0x7F, for general call, START byte, and special functions.
- **Address conflicts:** Two devices with one address both respond, which corrupts data.
- **Address selection pins:** Hardware pins that set the lower address bits.
- **Address scanning:** A probe of each address to see which ones ACK.
- **Address representation conventions:** Datasheets may list the 7-bit address, the 8-bit write address, or the 8-bit read address. Libraries usually take the 7-bit value.

### 5. Basic I²C Operating Modes

- **Standard-mode: 100 kbit/s:** The original rate, most tolerant of capacitance.
- **Fast-mode: 400 kbit/s:** The most common general-purpose rate.
- **Fast-mode Plus: 1 Mbit/s:** Needs stronger drivers and a lower pull-up.
- **High-speed mode: 3.4 Mbit/s:** Uses a special entry sequence. Level 4 covers it.
- **Ultra Fast-mode: 5 Mbit/s, unidirectional:** Push-pull, no acknowledgment. Level 6 covers it.
- **Speed-mode compatibility:** Slower devices can share a bus with faster ones, but the bus runs at the slowest active mode.
- **Basic electrical differences between modes:** Faster modes need lower pull-up values, higher sink current, and tighter rise times.

### 6. Introductory Practical Applications

- **Reading temperature sensors:** Write a register pointer, then read two bytes.
- **Interfacing EEPROMs:** Write data inside one page, wait for the write cycle, then read it back.
- **Reading real-time clocks:** Read seconds, minutes, and hours registers, usually in BCD.
- **Communicating with ADCs:** Write a configuration register, then read the conversion register.
- **Controlling GPIO expanders:** Write output registers and read input registers.
- **Working with I²C displays:** Send command and data bytes. Many OLED controllers use a control byte to select command or data mode.
- **MCU-to-sensor communication:** A microcontroller acts as the controller for sensors on the board.
- **Using I²C libraries:** Use the platform's I²C API, such as the Arduino Wire library or Linux `i2c-dev` with `smbus2`.
- **Basic logic analyzer measurements:** Decode the bus, confirm START and STOP, and check each ACK.
- **Troubleshooting missing ACK signals:** Check the address, power, pull-ups, bus state, and address conflicts, in that order.

## Self-check

1. A target never ACKs its address. What three things do you check first?

    ??? success "Answer"
        The address and any address pins, then power and reset, then the pull-ups. See "Troubleshooting a missing ACK".

2. Why must SDA stay stable while SCL is HIGH, except during START and STOP?

    ??? success "Answer"
        A change on SDA while SCL is HIGH is read as a START or STOP condition.

3. A datasheet lists the write address as `0x90`. What is the 7-bit address?

    ??? success "Answer"
        `0x48`. Shift the write address right by one bit, because bit 0 is the R/W bit.

4. Why do I²C devices use open-drain outputs?

    ??? success "Answer"
        A device can only pull a line LOW, and the pull-up raises it. Two devices can never fight over HIGH, and the bus behaves as a wired-AND.

## Level 1 outcome

You can implement reliable basic I²C read and write transactions and explain what the bus is doing on each clock edge.

**Next:** [Level 2, Intermediate I²C Protocol Engineering](level-2-protocol.md)
