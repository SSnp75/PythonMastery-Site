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

#### Worked example: Read Byte with PEC

Read one byte from device `0x58`, command `0x8B`, which returns `0x12`. The bytes that PEC covers, in wire order, are:

| Step | Byte | Meaning |
|---|---|---|
| 1 | `0xB0` | Address `0x58` with R/W = 0 (write) |
| 2 | `0x8B` | Command code |
| 3 | `0xB1` | Address `0x58` with R/W = 1 (read), after the repeated START |
| 4 | `0x12` | Data byte |
| 5 | `0x5B` | PEC byte, the CRC-8 of steps 1 to 4 |

The receiver runs the CRC over steps 1 to 5. A result of `0x00` means the transaction is intact. The check below confirms that a single changed data bit makes the result nonzero.

```python
def crc8(data, poly=0x07, init=0x00):
    crc = init
    for byte in data:
        crc ^= byte
        for _ in range(8):
            crc = ((crc << 1) ^ poly) & 0xFF if crc & 0x80 else (crc << 1) & 0xFF
    return crc

addr, cmd, data = 0x58, 0x8B, [0x12]
wire = [(addr << 1) | 0, cmd, (addr << 1) | 1] + data
pec = crc8(wire)                              # 0x5B
assert crc8(wire + [pec]) == 0                # intact transaction
assert crc8(wire[:-1] + [0x13, pec]) != 0     # one flipped bit is caught
```

Verified output: the PEC byte is `0x5B`, and the corrupted check returns a nonzero value.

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

#### Worked example: LINEAR16 output voltage

Suppose `VOUT_MODE` returns `0x17`. Its low five bits, `10111`, are a signed exponent of −9. A `READ_VOUT` that returns `0x1A00` (6656) then gives:

```
  VOUT = Y × 2^N = 6656 × 2^(−9) = 6656 / 512 = 13.0 V
```

```python
def signed5(v):
    return v - 32 if v & 0x10 else v

def linear16_vout(y, vout_mode):
    return y * 2.0 ** signed5(vout_mode & 0x1F)

assert linear16_vout(0x1A00, 0x17) == 13.0
```

Note that the mantissa is unsigned. Only the exponent carries a sign.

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

#### Worked example: parsing a 128-byte EDID base block

The base block starts with a fixed 8-byte header. Its 128 bytes must sum to 0 modulo 256, because the last byte is a checksum. The manufacturer ID is two bytes, big-endian, with three 5-bit letters where 1 means `A`.

```python
HEADER = bytes([0x00, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0x00])

def parse_edid(b):
    assert len(b) == 128
    assert bytes(b[0:8]) == HEADER, "bad header"
    assert sum(b) % 256 == 0, "bad checksum"
    m = (b[8] << 8) | b[9]
    letters = "".join(chr(((m >> s) & 0x1F) + 64) for s in (10, 5, 0))
    return {
        "manufacturer": letters,
        "product": int.from_bytes(b[10:12], "little"),
        "version": f"{b[18]}.{b[19]}",
        "screen_cm": (b[21], b[22]),
    }

# Build a sample block: manufacturer "SAM", product 0x1234, EDID 1.4, 60 x 34 cm
blk = bytearray(128)
blk[0:8] = HEADER
mfg = (19 << 10) | (1 << 5) | 13          # S=19, A=1, M=13
blk[8], blk[9] = mfg >> 8, mfg & 0xFF
blk[10:12] = (0x1234).to_bytes(2, "little")
blk[18], blk[19] = 1, 4
blk[21], blk[22] = 60, 34
blk[127] = (-sum(blk[:127])) & 0xFF

print(parse_edid(blk))    # {'manufacturer': 'SAM', 'product': 4660, 'version': '1.4', 'screen_cm': (60, 34)}
```

Flipping any byte, such as byte 30, makes `parse_edid` fail its checksum assertion. A host should reject the block and read it again.

### 71. DDR memory SPD and sideband buses

- **SPD EEPROM.** Each DIMM carries an EEPROM on I²C or SMBus that describes its timing and geometry. Addresses are in the `0x50` to `0x57` range, with a page-select mechanism for the upper block.
- **DDR5 SPD hubs.** DDR5 modules place a hub between the host and the SPD EEPROM, and a separate sideband bus connects them.
- **JEDEC SidebandBus.** A standard for sideband access to memory modules, with I²C and I3C coexistence on the same physical lines.

Check the JEDEC standard for the exact address map and page-select rules for the generation you design for.

### 72. Diagnostics

Diagnostics for this level begin with the basics from earlier pages: decode the protocol, read the status, and log each error with a timestamp. The Level 6 page covers automated root-cause classification.

---

## Complete topic checklist

### 21. Multi-Controller I²C

- **Multiple active controllers:** Several controllers share the bus and must check it is idle before starting.
- **Concurrent START conditions:** Two controllers start in the same window. Arbitration picks one.
- **Arbitration priority:** Set by the message bits, so the lower address or lower data value wins.
- **Clock synchronization:** Every controller follows the slowest SCL.
- **Simultaneous communication attempts:** Collisions that end in one winner and one retry.
- **Arbitration recovery:** The loser releases the bus and waits before retrying.
- **Transaction retry mechanisms:** Retry with a delay that differs for each controller.
- **Controller fairness:** Priority rotation or time slots so no controller is always last.
- **Controller starvation:** A fixed-priority scheme can block a controller indefinitely.
- **Deterministic access considerations:** Scheduled slots bound the wait time.
- **Multi-controller validation:** Test with random start offsets and check that each message completes once.

### 22. High-Speed I²C

- **High-speed mode architecture:** Up to 3.4 Mbit/s, with a special entry sequence and a current-source pull-up on SCL.
- **High-speed controller codes:** Reserved codes 0000 1xx sent after START to enter Hs-mode.
- **High-speed entry sequences:** START, Hs-mode code, repeated START, then high-speed data.
- **Switching between speed modes:** A STOP returns the bus to a slower mode.
- **Current-source pull-ups:** The controller drives SCL HIGH with a current source for a short time.
- **High-speed output stages:** Stronger, faster drivers with tight rise and fall limits.
- **Clock timing:** Hs-mode tLOW and tHIGH are much shorter than Fm.
- **Bus capacitance limitations:** Tighter Cb limits, because edges are a large fraction of the period.
- **Mixed-speed operation:** Fm and Hs devices on one bus, with Fm devices staying quiet during the Hs phase.
- **High-speed target design:** Recognize the Hs code and run the input filter at Hs speed.
- **High-speed signal integrity:** The bus behaves as a transmission line at these edge rates.
- **High-speed mode verification:** Test the entry, data, exit, and mixed-speed traffic.

### 23. Advanced I²C Network Topologies

- **Bus multiplexers:** Select one of several downstream channels.
- **Bus switches:** Connect or isolate a channel without protocol processing.
- **Bus buffers:** Re-drive SDA and SCL with their own pull-ups.
- **Bus repeaters:** Regenerate the bus over distance.
- **Address translators:** Map one address to another, so identical devices can coexist.
- **Multiple bus segments:** Split one bus into smaller segments.
- **Isolated I²C buses:** Electrical isolation across a barrier, with separate pull-ups on each side.
- **Hot-swap interfaces:** Connectors and control that let a device be inserted safely.
- **Distributed sensors:** Sensors spread across a board or system, on segments or a shared bus.
- **Large multi-device systems:** Address planning and segmentation for many devices.
- **Cascaded multiplexers:** Mux trees with added capacitance and locking rules.
- **Segmented capacitance management:** Keep each segment under its Cb limit.
- **Fault containment:** A switch on each branch limits the effect of a stuck device.
- **Redundant communication paths:** A second bus or route that carries traffic when the first fails.

### 24. SMBus Architecture

- **I²C versus SMBus:** SMBus is a stricter subset with standard transactions, timeouts, and PEC.
- **SMBus electrical requirements:** The same open-drain model with SMBus voltage and leakage limits.
- **SMBus timing requirements:** Clock range 10 to 100 kHz, plus the clock-low timeout.
- **Clock-low timeout:** A device that holds SCL low for about 25 to 35 ms is reset.
- **SMBus transaction types:** The command formats listed below.
- **Quick Command:** Address and R/W only, for a single bit of command.
- **Send Byte:** Address and command byte.
- **Receive Byte:** Read one byte with no command byte.
- **Read Byte:** Command, then read one byte.
- **Write Byte:** Command and one data byte.
- **Read Word:** Command, then read two bytes.
- **Write Word:** Command and two data bytes.
- **Block Read:** Count byte, then data.
- **Block Write:** Count byte, then data.
- **Process Call:** Write a word and read a word in one transaction.
- **Packet Error Checking (PEC):** CRC-8 over all bytes on the wire.
- **SMBALERT#:** A line a device pulls LOW to request host attention.
- **Alert Response Address:** The address the host uses to find which device asserted SMBALERT#.
- **Host Notify:** A device writes to the host's notify address to report an event.
- **Address Resolution Protocol:** Dynamic address assignment using a 128-bit unique ID.

### 25. PMBus Architecture

- **Introduction to PMBus:** A command set for power converters built on SMBus.
- **Power-management communication:** Read telemetry and write configuration over SMBus.
- **PMBus command structure:** Command code, then data in a defined format.
- **Voltage monitoring:** Read output and input voltage.
- **Current monitoring:** Read output current.
- **Temperature monitoring:** Read device temperature.
- **Power-supply configuration:** Set output voltage, limits, and sequencing.
- **Fault reporting:** Status words and fault limits.
- **Telemetry acquisition:** Periodic or event-driven reads of measured values.
- **Power sequencing:** Turn rails on and off in a defined order.
- **Digital power conversion control:** Adjust converter behavior from the host.
- **PMBus device discovery:** Identify devices by address and identification commands.
- **PMBus security considerations:** Write protection and access control on configuration commands.
- **PMBus system validation:** Test each command against its format and limits.

### 26. I²C Applications in Larger Systems

- **Server management:** A management controller reads sensors and manages the platform.
- **Baseboard management controllers:** A BMC uses I²C to reach sensors, fans, and power devices.
- **Data-center hardware monitoring:** Temperature, voltage, and current telemetry across many boards.
- **CPU board management:** Processor power and identification.
- **FPGA configuration:** Read configuration or sensors from the FPGA board.
- **System EEPROMs:** Store board identity and configuration.
- **DIMM SPD access:** Read the memory module's SPD EEPROM (section 71).
- **Power-management ICs:** Configure and monitor regulators.
- **Battery-management systems:** Read cell voltages and fuel-gauge data.
- **Automotive sensor networks:** Sensors and ECUs with strict EMC and temperature requirements.
- **Industrial monitoring:** Long runs and noisy environments.
- **Medical device electronics:** Isolation and safety requirements.
- **Consumer electronics:** Touch controllers, cameras, and sensors.
- **Embedded Linux platforms:** Drivers that expose devices to user space.

### 27. Linux I²C Subsystem

- **Linux I²C architecture:** Adapters for controllers and clients for devices, connected through the core.
- **I²C adapter drivers:** Drive controller hardware and implement the transfer function.
- **I²C client drivers:** Bind to a device and implement its behavior.
- **Kernel I²C APIs:** Functions such as `i2c_transfer` and the SMBus helpers.
- **Device Tree integration:** Describe devices and their compatible strings in the DT.
- **ACPI integration:** Match devices through ACPI identifiers on platforms that use ACPI.
- **/dev/i2c-* interfaces:** One character device per adapter.
- **i2c-dev:** The kernel module that provides the `/dev` interface.
- **i2c-tools:** `i2cdetect`, `i2cget`, `i2cset`, and `i2ctransfer`.
- **SMBus operations:** Kernel and user-space calls for SMBus transactions.
- **Combined I²C transfers:** Several messages with a repeated START in one call.
- **I²C bus multiplexers:** Child buses behind a mux, with locking across the tree.
- **Fault and error reporting:** Kernel messages and error codes for failed transfers.
- **Driver probing:** The kernel matches a driver to a device and runs its probe function.
- **Runtime power management:** Suspend and resume devices when idle.
- **Kernel debugging:** Dynamic debug and log messages for the I²C core and drivers.
- **Driver fault injection:** Make transfers fail on purpose to test error paths.

### 61. Advanced Driver Architecture

- **Asynchronous transaction scheduling:** Callers queue work and continue.
- **Queue cancellation:** Remove or stop a queued or in-flight transaction.
- **Timeout propagation:** A caller's deadline passes down to the bus layer.
- **Driver concurrency:** Locks and queues that keep access safe.
- **DMA descriptor management:** Descriptors that describe each transfer buffer.
- **Interrupt latency analysis:** The delay from the bus event to the handler.
- **Bus ownership:** One owner at a time, tracked by the driver.
- **Error-code classification:** Map raw errors to retryable and fatal classes.
- **Runtime power management:** Power the controller only while transfers run.
- **Driver recovery after controller reset:** Restore the configuration and in-flight state after a reset.

### 62. Device-Specific Protocol Extensions

- **EEPROM addressing conventions:** One-byte or two-byte addresses, and block select bits.
- **Register bank switching:** A bank register selects which register set is visible.
- **Device-specific command structures:** Commands with device-defined formats.
- **Internal address pointer behavior:** Where the pointer goes after a read or write.
- **Write protection:** Hardware or register locks that block writes.
- **Device-specific checksums:** Checksums that the device computes over its data.
- **Multi-byte data formatting:** Byte order and packing of multibyte values.
- **Sensor conversion timing:** The time from a start command to a valid result.
- **Command completion polling:** Read a busy flag until the command finishes.
- **Manufacturer-specific extensions:** Behavior documented only in the vendor's datasheet.

### 63. Transaction Atomicity

- **Repeated START and combined transactions:** A pointer write and read that stay together.
- **Transaction ordering:** Requests complete in the order the driver issues them.
- **Preventing interleaved access:** One owner, or a lock, for each device.
- **Register read-modify-write consistency:** Lock the register between the read and the write.
- **Shared-device concurrency:** Several tasks or controllers using one device.
- **Cache consistency for device registers:** A cached value can go stale when the device changes it.
- **Recovery from partially completed transactions:** Read device state before retrying.
- **Idempotent versus non-idempotent retries:** Safe to repeat a read or a set, unsafe to repeat an increment.

### 66. Boot and Initialization

- **Early boot I²C:** Bus access before the OS runs, for SPD or board ID.
- **Bootloader versus OS ownership:** Who owns the controller at each stage, and the handoff.
- **Firmware handoff:** Pass device state from firmware to the OS.
- **Device initialization dependencies:** Some devices need power or clocks before they respond.
- **Power rail sequencing:** Rails must come up in order before the bus is used.
- **Clock availability:** The controller clock must run before the first transaction.
- **Device response timing:** Some devices need a delay after reset before they ACK.
- **Recovery after interrupted initialization:** Return the device to a known state.
- **Secure boot interactions:** Boot code may only trust devices and data it can verify.
- **Platform reset coordination:** Device resets in step with the platform reset.

### 67. Device Discovery and Inventory

- **Safe probing:** Use reads or zero-byte probes that cause no side effects.
- **Address conflicts:** Detect duplicate addresses before a scan.
- **Inventory databases:** Record device type, address, segment, and firmware.
- **Device identification:** Use device-ID registers where available.
- **Non-discoverable targets:** Devices that do not answer identification commands. Use the design's address map.

### 68. SMBus PEC and Error Detection

- **CRC-8 implementation:** Polynomial 0x07, initial value 0. The check value for "123456789" is 0xF4.
- **PEC coverage:** Which bytes the CRC covers, including the address bytes on a read.
- **Error injection:** Flip a bit and confirm the PEC check fails.
- **Timeout semantics:** A clock-low timeout ends the transaction.
- **Retry policies:** Retry a small number of times, then report.

### 69. PMBus Data Formats and Command Semantics

- **LINEAR11 format:** A 5-bit signed exponent and 11-bit signed mantissa.
- **LINEAR16 format:** An unsigned 16-bit mantissa, with the exponent from VOUT_MODE.
- **DIRECT format:** X = (Y × 10⁻ᴿ − b) / m, with device-defined m, b, and R.
- **PAGE handling:** Select an output page before each access.
- **Telemetry:** Measured values read in the defined formats.
- **Faults:** Read the status summary first, then the detailed fault commands.
- **Command interpretation:** The same command number can mean different things on different devices.

### 70. Display DDC, E-DDC, and EDID

- **DDC2B:** I²C at 100 kHz, with the EDID EEPROM at address 0x50.
- **EDID:** The 128-byte block that describes display capabilities.
- **E-DDC segment addressing:** A segment pointer at address 0x30 selects EDID blocks past the first 256 bytes.
- **Display configuration:** DDC/CI commands at address 0x37 change display settings.
- **Hot-plug coordination:** A separate hot-plug signal tells the host to read EDID again.

### 71. DDR Memory SPD and Sideband Buses

- **SPD EEPROM:** Memory module identification data at 0x50 to 0x57, with page select for upper blocks.
- **DDR5 SPD hubs:** A hub between the host and the SPD EEPROM.
- **JEDEC SidebandBus:** A standard sideband interface for memory modules.
- **I²C/I3C coexistence:** Legacy I²C devices and I3C devices on the same lines.

## Self-check

1. Which bytes does the PEC cover in a Read Byte transaction?

    ??? success "Answer"
        Every byte on the wire: the write address, the command, the repeated-START read address, and the data byte. The PEC byte itself is not covered.

2. In a LINEAR11 value, which bits hold the exponent and which hold the mantissa?

    ??? success "Answer"
        Bits 15 to 11 hold a signed 5-bit exponent. Bits 10 to 0 hold a signed 11-bit mantissa. The value is mantissa × 2^exponent.

3. What does an SMBus clock-low timeout protect against?

    ??? success "Answer"
        A device that holds SCL LOW forever. SMBus limits this to about 25 to 35 ms, after which the transaction is abandoned and the device is reset.

4. A display EDID block fails its checksum. What should the host do?

    ??? success "Answer"
        Reject the block and read it again. The checksum makes the 128 bytes sum to 0 modulo 256.

## Level 4 outcome

You can architect an I²C system with several controllers, a segmented topology, and both SMBus and PMBus devices, and you can explain its software path from the kernel driver to the device.

**Previous:** [Level 3](level-3-electrical-firmware.md) · **Next:** [Level 5, Professional I²C IP Design and Verification](level-5-ip-verification.md)
