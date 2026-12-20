---
title: "I²C Level 4: Systems and Architecture"
description: Multi-controller buses, high-speed mode, network topologies, SMBus, PMBus, DDC and SPD, device discovery, and the Linux I²C subsystem
---

# I²C Level 4: Systems and Architecture <span class="pm-badge pm-badge-proficient">Level 4</span>

<div class="pm-topic-header">
  <strong>🔌 I²C Mastery</strong>
  <div class="pm-topic-meta">
    <span>Stage: Expert</span>
    <span>📚 Prerequisites: <a href="../level-3-electrical-firmware/">Level 3</a></span>
  </div>
</div>

---

!!! info "Goal"
    Understand sophisticated bus architectures and interoperability. Architect complex I²C systems that involve multiple controllers, devices, and software layers.

## What you'll learn

- [x] Explain arbitration, clock synchronization, and fairness with several active controllers
- [x] Describe the High-speed mode entry sequence and its current-source pull-ups
- [x] Choose a mux, switch, buffer, or repeater for a large bus
- [x] Decode SMBus transactions and check PEC
- [x] Decode PMBus LINEAR11 and DIRECT values
- [x] Write and load a Linux I²C client driver with a Device Tree entry

---

## 21. Multi-controller I²C

*More than one controller can share the bus, so the protocol must handle simultaneous starts, lost arbitration, and retries.*

### Concepts

- **Multiple active controllers.** Each controller watches the bus before it starts. A START is only legal when the bus is idle, which means SDA and SCL have been HIGH for tBUF.
- **Concurrent START conditions.** Two controllers can start in the same clock window. Both pull SDA LOW. The bus shows one START. Each controller then checks its own bits, and the one that loses releases the bus (Level 2, arbitration).
- **Arbitration priority.** Priority comes from the bits themselves, so a controller with a lower address or lower data value always wins. Priority is fixed by the message content, not by which controller is more important.
- **Clock synchronization.** When two controllers drive SCL, the bus follows the slowest, because each controller holds SCL LOW until it has finished its own LOW phase. Controllers with different clock rates still interoperate, but the bus runs at the slowest.
- **Arbitration recovery.** A controller that loses must not drive STOP. It waits for the bus to become idle, then retries.
- **Transaction retry mechanisms.** Retry after a random delay. A fixed delay can cause the same collision to repeat.

### Fairness, starvation, and determinism

With fixed-priority arbitration, a controller that always sends a low-address message can starve a controller with a high address. Solutions include:

- Rotating the priority in software.
- Limiting the burst length of each controller so the others get a turn.
- Scheduling transactions in a fixed slot, for deterministic access.

### Validation

Test multi-controller behavior with two or more controllers that start at the same time, using random offsets. Check that exactly one message completes on every collision, that the loser retries, and that no target sees a corrupted message.

## 22. High-speed I²C (Hs-mode)

*Hs-mode reaches 3.4 Mbit/s by using a dedicated start-up sequence and a stronger current-source pull-up on SCL.*

### Architecture

Hs-mode runs at up to 3.4 Mbit/s. It starts in a slower mode and switches to high speed for the data phase. A target that supports only Fm will ignore the high-speed sequence and keep the bus at Fm speed.

### Entry sequence

1. The controller sends a START and the **Hs-mode controller code**, `0000 1xx` (the low three bits are unique to the controller). No target acknowledges this code.
2. The controller sends a repeated START, then the target address and the data phase at high speed.
3. Each subsequent repeated START keeps the bus in high-speed mode until a STOP returns it to the slower mode.

The controller code is a reserved address. Level 1 listed `0000 1xx` as reserved, and this is the reason.

### Switching between modes

- The bus switches down to Fm by sending a STOP. The next START is at the slower rate unless the controller repeats the Hs sequence.
- A device that understands only Fm will ignore the Hs-mode controller code and keep the old speed.

### Current-source pull-ups

At 3.4 MHz, a passive resistor pull-up is too slow on any realistic bus capacitance. Hs-mode uses a current-source pull-up on SCL during the high-speed phase. The current source charges the line quickly, then turns off once the line reaches the high level, which cuts the static current.

### Output stages and clock timing

- High-speed output stages have a faster fall time and a smaller tolerated Cb.
- The Hs-mode clock timing (tLOW and tHIGH) is much shorter than Fm. Check each value in the spec table for Hs-mode.

### Bus capacitance limits

Hs-mode has tighter limits on Cb than the slower modes, because rise and fall times at 3.4 MHz are a large fraction of the clock period.

### Mixed-speed operation

A bus can carry Fm and Hs devices at once. The Hs controller uses the entry sequence, and Fm-only targets stay quiet during the high-speed phase. Check that every target tolerates the bus state after the sequence.

### High-speed target design

A High-speed target must:

- Recognize the Hs-mode controller code.
- Operate its input filter and output stage at the higher rate.
- Keep the same address and register behavior as at lower speeds.

### Signal integrity and verification

At high speed, the bus behaves more like a transmission line (Level 6). Verify with edge measurements and a protocol test that uses the full range of traffic, not one test pattern.

## 23. Advanced network topologies

*Large buses split into segments, and muxes, switches, and buffers keep capacitance and address conflicts under control.*

### Building blocks

| Device | What it does | When to use it |
|---|---|---|
| Bus multiplexer | Selects one of several downstream channels, and isolates the rest | Two devices with the same address on separate channels |
| Bus switch | Connects or isolates a channel, with no protocol processing | Isolating a long or noisy branch |
| Bus buffer | Re-drives SDA and SCL, with its own pull-ups | Long cables and large capacitance |
| Bus repeater or extender | Buffers and regenerates the bus over distance | Separating a bus across a board or cable |
| Address translator | Maps one address to another | Two identical targets that cannot be moved |

### Topology concepts

- **Multiple bus segments.** Split a bus into segments, each with its own pull-ups and capacitance. Each segment is then smaller and faster.
- **Isolated I²C buses.** Isolation barriers, such as digital isolators, separate grounds or high voltages. Each side gets its own pull-ups.
- **Cascaded multiplexers.** Mux trees add capacitance and routing complexity. Linux describes mux trees and locking rules (see Linux below).
- **Segmented capacitance management.** Keep each segment under its Cb limit.
- **Fault containment.** A stuck device on one segment should not stop the rest. Put a switch or buffer in front of each branch.
- **Redundant communication paths.** For critical sensors, a second bus with a switch lets the system move a device to a healthy path.
- **Hot-swap interfaces.** A removable board needs connectors and power sequencing that keep the bus from fault-latching during insertion (Level 5 and the hot-plug topic).
- **Large multi-device systems.** Plan the address map before the layout. Two devices with fixed identical addresses cannot share a segment.

### Address translators and conflicts

If two devices must share an address, use a mux or a translator. Do not rely on the bus to sort them out, because both respond and the result is corrupted data.

## 24. SMBus architecture

*SMBus is a stricter subset of I²C with standard transaction formats, timeouts, and an error-checking byte.*

### I²C versus SMBus

| Property | I²C | SMBus |
|---|---|---|
| Clock range | Up to 3.4 MHz on the modes above | 10 kHz to 100 kHz |
| Clock-low timeout | Not required | Required, about 25 to 35 ms |
| Transaction format | Defined by the device | Defined by standard command types |
| Error check | Device defined | Optional PEC (CRC-8) |
| Alerts | Device defined | SMBALERT# line and Alert Response Address |

The SMBus specification adds standardized transaction formats and requirements to the underlying two-wire concepts. [smbus.org](https://smbus.org)

### Electrical and timing requirements

SMBus uses the same open-drain electrical model. Its timing limits are tighter on the high and low phases and require a clock-low timeout.

### Clock-low timeout

A device that holds SCL LOW for longer than about 25 to 35 ms must be reset by the host or by a timeout. The host must give up on a transaction that stretches longer than the timeout.

### Transaction types

| Type | Structure | Use |
|---|---|---|
| Quick Command | Address, R/W bit | Single-bit command |
| Send Byte | Address, command | Write one command byte |
| Receive Byte | Address, data | Read one byte without a command |
| Write Byte | Address, command, data | Write one byte to a command |
| Read Byte | Address, command, Sr, data | Read one byte from a command |
| Write Word | Address, command, low byte, high byte | Write a 16-bit value |
| Read Word | Address, command, Sr, low byte, high byte | Read a 16-bit value |
| Block Write | Address, command, count, data | Variable-length write |
| Block Read | Address, command, Sr, count, data | Variable-length read |
| Process Call | Write word, then read word | Combined request and response |

### Packet Error Checking (PEC)

PEC appends a CRC-8 byte to each transaction. The polynomial is x⁸ + x² + x + 1 (0x07), with initial value 0. The CRC covers every byte on the wire, including the address bytes.

The check value for the ASCII string `123456789` is `0xF4`. The verified implementation below prints that value.

```python
def crc8_smbus(data: bytes, poly: int = 0x07, init: int = 0x00) -> int:
    crc = init
    for byte in data:
        crc ^= byte
        for _ in range(8):
            crc = ((crc << 1) ^ poly) & 0xFF if crc & 0x80 else (crc << 1) & 0xFF
    return crc

print(hex(crc8_smbus(b"123456789")))   # 0xf4
```

For a read with PEC, the CRC covers the write address, the command, the repeated-START read address, and the data bytes. A PEC mismatch means the data was corrupted, or a device computed the CRC over different bytes.

### SMBALERT# and Alert Response Address

A device pulls SMBALERT# LOW to ask the host for attention. The host then reads the **Alert Response Address** (`0001100`, which is `0x0C` in 7-bit form). The device that asserted the alert answers with its own address, which identifies it.

### Host Notify

A device can send a message to the host's **Host Notify** address (`0001000`, which is `0x08`). It is a write from the device to the host.

### Address Resolution Protocol

ARP lets a host assign unique addresses to SMBus devices that share a default address. A device reports a 128-bit unique identifier, and the host assigns the next address. I3C dynamic addressing (Level 6) generalizes this idea.

## 25. PMBus architecture

*PMBus is an SMBus-based command set for power converters, with standardized data formats for voltage, current, temperature, and faults.*

### Structure

PMBus uses SMBus transactions and defines the command codes, status bits, and numeric formats. Each command returns a value in a known format, such as LINEAR11 or LINEAR16.

### Command areas

- **Voltage, current, and temperature monitoring.** Read-only telemetry commands.
- **Power-supply configuration.** Output voltage, sequencing, margining, and switching-frequency setup.
- **Fault reporting.** Status words and fault limits that tell the host what went wrong.
- **Telemetry acquisition.** Periodic polling of the telemetry commands, or fault-driven reads.
- **Power sequencing and digital power conversion control.** Turn rails on and off in order and adjust them.
- **Device discovery.** PMBus devices identify themselves through standard commands and the device's address.
- **Security.** Write-protection and password commands prevent accidental changes to power-supply configuration.

### Numeric formats

**LINEAR11** packs a value in 16 bits. The top five bits are a signed exponent N, and the low eleven bits are a signed mantissa Y. The value is Y × 2ᴺ.

**LINEAR16** is used for output voltage. The exponent comes from the VOUT_MODE command, and the mantissa is an unsigned 16-bit value.

**DIRECT** uses coefficients m, b, and R that the device defines. The real value is X = (Y × 10⁻ᴿ − b) / m.

```python
def _signed(value, bits):
    return value - (1 << bits) if value & (1 << (bits - 1)) else value

def linear11_decode(raw: int) -> float:
    exponent = _signed((raw >> 11) & 0x1F, 5)
    mantissa = _signed(raw & 0x7FF, 11)
    return mantissa * 2.0 ** exponent

def linear11_encode(value: float) -> int:
    for exp in range(-16, 16):
        mant = round(value / 2.0 ** exp)
        if -1024 <= mant <= 1023:
            return ((exp & 0x1F) << 11) | (mant & 0x7FF)
    raise ValueError("out of range")

assert linear11_decode(linear11_encode(12.0)) == 12.0
```

The round trip for 12.0 V encodes to `0xD300` and decodes back to 12.0. Always check which format a command uses before you decode it. The same bit pattern gives different values under LINEAR11 and DIRECT.

### Faults and telemetry

Use the status commands to read a summary, then the detail commands for each fault. Poll telemetry at a rate that fits the bus budget, and log faults with a timestamp.

### System validation

Test every command's format against the device datasheet. Check the limits, the fault response, and what the device does when the host sends a value outside its range.

## 26. I²C applications in larger systems

*Each application has its own bus layout, address map, and failure modes.*

| System | Typical I²C use |
|---|---|
| Server management | Baseboard management controller (BMC) reads sensors and fans, and manages the system |
| Data-center hardware monitoring | Temperature, voltage, and current telemetry |
| CPU board management | VRM control and identification |
| FPGA configuration | Config device and sensor readout |
| System EEPROMs | Board identity, MAC addresses, configuration |
| DIMM SPD access | Memory module identification (section 71) |
| Power-management ICs | PMBus control of rails |
| Battery-management systems | Cell voltage and fuel gauge |
| Automotive sensor networks | Sensor and ECU communication, with strict EMC requirements |
| Industrial monitoring | Long runs, isolated segments, and noisy environments |
| Medical device electronics | Isolation and strict safety requirements |
| Consumer electronics | Touch controllers, cameras, and sensors |
| Embedded Linux platforms | Drivers that expose devices to user space |

## 27. Linux I²C subsystem

*The Linux kernel separates controller drivers (adapters) from device drivers (clients), and exposes the bus to user space through `/dev/i2c-N`.*

### Architecture

- **Adapter drivers.** Drive the controller hardware and implement the bus transfer function.
- **Client drivers.** Bind to a device by address and compatible string, and implement the device's behavior.
- **Multiplexers.** Create child buses behind a mux. The subsystem handles locking across the mux tree.

The Linux kernel documents adapter drivers, client drivers, multiplexers, userspace interfaces, and fault handling. [docs.kernel.org](https://docs.kernel.org/driver-api/i2c.html)

### Kernel APIs

- `i2c_transfer()` sends a list of messages in one call.
- `i2c_smbus_read_byte_data()` and related calls implement SMBus operations.
- `i2c_add_driver()` registers a client driver.
- `i2c_mux_alloc()` and related calls create child adapters behind a mux.

### Device Tree and ACPI

On ARM and many embedded boards, the Device Tree describes each device under its controller node, with a `compatible` string and a `reg` address. The kernel matches the string to a driver.

On x86 and some server platforms, ACPI tables provide the same match through an `_HID` or `_CID` entry.

### Probing

Driver probing runs when the kernel finds a matching device. The probe function reads an identification register, configures the device, and returns an error if the device does not respond.

### User space

- `/dev/i2c-N` exposes each adapter as a character device.
- The `i2c-dev` module provides the `ioctl` interface.
- `i2c-tools` provides `i2cdetect`, `i2cget`, `i2cset`, and `i2ctransfer`.

```bash
# Scan bus 1 and read one byte from a sensor at address 0x48, register 0x00.
sudo i2cdetect -y 1
sudo i2cget -y 1 0x48 0x00
```

### Runtime power management

Clients can use runtime PM to suspend the device when idle, and resume it before a transfer. Make sure the suspend path leaves the device in a known state.

### Kernel debugging

Enable dynamic debug for the I²C core and driver, and read the kernel log for `NACK` and `arbitration lost` messages. The `i2c-stub` and `i2c-dev` interfaces help test client code without hardware.

### Driver fault injection

Test error paths by making the transfer function return an error on purpose. Check that the probe function unwinds its allocations and that the device is not left in a half-configured state.

## Additional Level 4 topics

### 61. Advanced driver architecture

- Asynchronous transaction scheduling, so the caller does not block.
- Queue cancellation, and timeout propagation from the caller down to the bus.
- Driver concurrency with per-device locks, and a single owner for the bus.
- DMA descriptor management and interrupt latency analysis.
- Bus ownership and error-code classification.
- Runtime power management and recovery after a controller reset.

### 62. Device-specific protocol extensions

- EEPROM addressing conventions, including two-byte addresses and page size.
- Register bank switching and the internal address pointer.
- Write protection and checksums.
- Sensor conversion timing, and command completion polling.
- Manufacturer-specific extensions, documented in the datasheet, not the specification.

### 63. Transaction atomicity

- Combined transactions with repeated START keep the register pointer and the data together.
- Read-modify-write needs a lock, because another task can change the register between the read and the write.
- Idempotent operations can be retried safely. Non-idempotent writes, such as incrementing a counter, cannot.
- After a partial transaction, read the device state before retrying.

### 66. Boot and initialization

- Early boot may need I²C before the OS loads, for example to read a memory SPD or a board ID.
- Power rails and clocks must be stable before the first transaction.
- Some devices need a reset delay before they respond to their address.
- Recovery after an interrupted initialization must return the device to a known state.
- Secure boot can restrict which devices the boot code may talk to.

### 67. Device discovery and inventory

- **Safe probing.** A bus scan writes to nothing. Use a zero-byte read or a device-ID read, and skip addresses that are reserved or known to cause side effects.
- **Address conflicts.** Record every address on every segment, and check for duplicates before a scan.
- **Inventory databases.** Store device type, address, segment, and firmware version, so a field engineer can match a scan result to the design.
- **Non-discoverable targets.** Many devices do not answer identification commands. Use the design's address map as the source of truth.

### 68. SMBus PEC and error detection

- CRC-8 with polynomial 0x07, covering all bytes on the wire.
- PEC coverage differs by transaction type. Confirm which bytes the device includes.
- Error injection: flip a bit in a test transaction and confirm the PEC check fails.
- Timeout semantics: a device that holds the clock longer than 35 ms must be reset.
- Retry policies: retry a PEC failure a small number of times, then report it.

### 69. PMBus data formats and command semantics

- LINEAR11, LINEAR16, and DIRECT formats, as shown above.
- PAGE handling: some devices have several outputs, selected with the PAGE command before each access.
- Telemetry and faults: read status first, then the detailed fault commands.
- Command interpretation: the same command number can mean different things on different devices. Use the device's command table.

### 70. Display DDC, E-DDC, and EDID

- **DDC2B** uses I²C at 100 kHz. The monitor's EDID EEPROM is at address `0x50`.
- **E-DDC** extends EDID past the first 256-byte block with a segment pointer at address `0x30`.
- **DDC/CI** uses address `0x37` for display configuration commands.
- **Hot-plug coordination.** The display signals hot-plug through a separate pin. The host should reread EDID after hot-plug.

[VESA](https://vesa.org) defines the E-DDC and EDID standards.

### 71. DDR memory SPD and sideband buses

- **SPD EEPROM.** Each DIMM carries an EEPROM on I²C or SMBus that describes its timing and geometry. Addresses are in the `0x50` to `0x57` range, with a page-select mechanism for the upper block.
- **DDR5 SPD hubs.** DDR5 modules place a hub between the host and the SPD EEPROM, and a separate sideband bus connects them.
- **JEDEC SidebandBus.** A standard for sideband access to memory modules, with I²C and I3C coexistence on the same physical lines.

Check the JEDEC standard for the exact address map and page-select rules for the generation you design for.

### 72. Diagnostics

Diagnostics for this level begin with the basics from earlier pages: decode the protocol, read the status, and log each error with a timestamp. The Level 6 page covers automated root-cause classification.

---

## Level 4 outcome

You can architect an I²C system with several controllers, a segmented topology, and both SMBus and PMBus devices, and you can explain its software path from the kernel driver to the device.

**Previous:** [Level 3](level-3-electrical-firmware.md) · **Next:** [Level 5, Professional I²C IP Design and Verification](level-5-ip-verification.md)
