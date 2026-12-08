# Hardware

## Examined unit

These observations come from the owner's teardown photographs, not a schematic or electrical measurement.

| Marking/component | Observation |
|---|---|
| Carrier PCB | `NTS Radio Player_V0.61_2026/04/22` |
| Radio/processor module | `Model: Stream210`, `Vers: 2A2` |
| Product-level regulatory IDs | FCC `2AJYB-S210`; IC `20504-S210` |
| Analogue IC marking | `DRV632`, with Texas Instruments logo |
| Connectors | USB-C `USB1`; 3.5 mm jack `CN1` |
| Controls | Rotary component `ENC1`; switches `SW2` and `SW3` |
| Antennas | Two coaxial leads connected to the shielded module |

The PCB date is a **silkscreen marking**, not an independently verified manufacture date. `settings:/wac/hardwareRevision` reports `L2`; `settings:/system/boardName` reports `AtonemoStream210L2`.

### Component side

![Component-side PCB with unique identifiers and QR codes redacted](../images/board-component-side.png)

### Underside

![PCB underside and numbered test points](../images/board-underside.png)

These are cropped, resized derivatives of two owner-supplied photographs. Black rectangles remove unique module/board identifiers, QR codes and handwritten markings. The originals remain private. The published PNGs contain image data only, without EXIF, GPS or embedded thumbnails.

## Module specifications versus measured hardware

[StreamUnlimited's Stream210 page](https://www.streamunlimited.com/stream210/) specifies:

- Realtek RTL8730E; dual-core ARM Cortex-A32 at 1.3 GHz, with embedded MCU.
- 256 MB RAM and 256 MB NAND flash.
- Dual-band Wi-Fi 6 and Bluetooth capabilities.
- USB 2.0 host/device, UART, SPI, I²C and other multiplexed interfaces.
- A Yocto-based Linux BSP and development/update facilities.

These are **manufacturer specifications for the module family**, not measurements of this unit. The shield was not removed, the NAND was not dumped and usable RAM was not measured. Module capabilities do not establish which interfaces or services Atonemo enables in production. In particular, vendor references to secure boot, SSH and USB updates do not prove this radio's security configuration, accessible shell or recovery support.

### Audio output path and DAC

**Inference, not traced:** there is probably no discrete DAC. Conversion most likely happens in the Stream210 module's integrated codec, and `DRV632` buffers the analogue result for the 3.5 mm jack.

- `DRV632` (Texas Instruments) is a 2 Vrms line driver with an analogue input, not a DAC. The adjacent 4.7 µF / 25 V capacitors fit an analogue output stage.
- StreamUnlimited specifies the Stream210 with a built-in **24-bit ADC/DAC** and **4× analogue in/out**, provided by the RTL8730E.
- No other legible package near the module or jack looks like a DAC. `U3`, `U4` and `U5` sit near USB-C, `ENC1` and `CN1`; their markings are unreadable in these photos.

Likely path: RTL8730E codec → module analogue output pads → `DRV632` → `CN1`.

To confirm: read the `U3`/`U4`/`U5` markings under magnification; with power disconnected, check continuity from the `DRV632` inputs to the module pads. A chip connected by I²S traces (bit clock, frame clock, data) that feeds the `DRV632` would instead be the DAC.

Atonemo advertises 24-bit / 192 kHz playback. Realtek does not publish this codec's sample-rate limits, so whether analogue output actually runs at 192 kHz is unverified.

[Atonemo's product page](https://atonemo.com/products/nts) describes 3.5 mm AUX output and USB-C **power, 5 V / 1 A**. Do not transfer optical-output claims from the separate Atonemo Streamplayer product to this NTS unit.

## USB observations

The original macOS inspection found a device called “USB Keyboard” with VIA Labs VID/PID **`2109:d101`**, beneath a VIA USB 2 hub (`2109:2813`, with USB 3 companion `2109:0813`). It claimed a boot-keyboard interface but advertised Generic Desktop usage `0x09`, not keyboard usage `0x06`.

After the hub was removed, `system_profiler SPUSBHostDataType` and `ioreg -p IOUSB` showed **no radio USB device** in those snapshots.

Corrections and limits:

- `2109:d101` is **not an established USB identity for the Atonemo**.
- The earlier suggestion that it was a hidden hub firmware/KVM endpoint was an inference, not an identification.
- The snapshots and the manufacturer's “power” label do not prove disconnected USB data lines, absence of a boot mode, or impossibility of recovery.
- No successful radio USB enumeration or recovery session was recorded.

To inspect a future connection on macOS without changing device state:

```sh
system_profiler SPUSBHostDataType
ioreg -p IOUSB
```

Review the output before sharing: it can identify unrelated attached devices. On the research Mac, `SPUSBDataType` alone did not provide the useful tree.

## Test pads: candidate UART mapping, not yet verified

Readable labels include `TP8`–`TP21` and `TP23`–`TP25`. A contributor, [Maximilian Rest](https://maximilian.rest), supplied annotated board photographs that identify `TP12` as `UART_LOG_RXD` and `TP13` as `UART_LOG_TXD`. This is a visual annotation, not a continuity, voltage or signal measurement. The underside photograph is mirrored; do not infer physical left/right from it.

Sanitized evidence: [Stream210 reference](../images/stream210-uart-debug-reference.png), [Atonemo overlay](../images/atonemo-uart-pads-overlay.png) and [Atonemo underside annotation](../images/atonemo-uart-pads-underside-annotated.png).

The candidate mapping still requires ground/continuity mapping with power disconnected, followed by powered voltage and signal measurements. If those checks confirm the annotation, use a USB-UART adapter with genuine 3.3 V I/O, such as an FT232R/FT231X or CP2102N board. A board labelled “3.3 V” may describe its supply rather than its signal levels; if the pads measure 1.8 V, use a matching adapter or proper level shifter.

For the first receive-only test: connect adapter GND to confirmed board GND and adapter RX to the suspected board TXD at `TP13`; leave adapter TX and VCC disconnected. Never use RS-232/RS-485 voltage levels, a 5 V TTL adapter, or bridge unknown pads. Do not publish this as a pinout until continuity, logic voltage, signal direction and receive-only boot output are documented.

See the [investigation plan](investigation.md) for the required evidence before publishing a pinout.
