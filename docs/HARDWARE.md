# Hardware and wiring

## System blocks

The project consists of three PCB blocks shown together in the original drawings:

1. main Component Tester board with Arduino Nano, display, encoder, probe network, and protection components;
2. 15–45 V DC/DC converter for Zener testing;
3. external transistor LC oscillator with two relays.

Approximate dimensions printed on the original PCB drawing:

| Board | Size |
|---|---:|
| Main tester | 85.979 × 86.868 mm |
| DC/DC converter | 60.579 × 30.353 mm |
| LC meter V1 | 62.230 × 32.512 mm |

The PCB drawing is titled `TransistorTester_1.48`, while the schematic and firmware are identified as 1.49m. This is a historical naming mismatch, not a claim that the firmware is version 1.48.

## Build-proven PCB artwork

The hardware author confirms that the EasyEDA PCB image and the exported PDF copper artwork are correct. The physical board was made and soldered from this artwork and operates in the documented tester.

This is direct build evidence for the manual/printed copper pattern. It is separate from the status of an automatically generated fabrication package: logical net completion and DRC metadata can still prevent a Gerber ZIP from being considered factory-ready even when the visible copper artwork was used successfully for a hand-made board.

## Arduino Nano changes

The original project notes require the following modifications:

1. Use ISP/SPI programming, typically with USBasp.
2. Remove the capacitor connected to MCU pin 20 as indicated in the schematic.
3. Disconnect the onboard `L` LED, or remove its series resistor, from MCU pin 17.
4. Keep D4 / PD4 / T0 available for the LC oscillator frequency input.

Do not perform the pin-20 modification by board position alone. Nano clones differ. Trace the actual circuit and confirm the MCU package pin before removing a component.

The project description says ATmega328PB, while the included build configuration targets ATmega328P. Inspect the chip marking and its datasheet before applying modifications or fuse values.

## LC-meter connections

| Signal | Arduino / MCU | Purpose |
|---|---|---|
| `f_out` | D4 / PD4 / T0 | LC oscillator frequency input |
| `C_p` control | A0 / PC0 | reference capacitor relay, active-high in this adaptation |
| L/C select | A1 / PC1 | selects capacitance or inductance mode |
| `DUT1` | tester pin 1 | device under test |
| `DUT2` | tester pin 2 | device under test |
| LC supply | +9…15 V and +5 V | oscillator and relay/control supplies |

The schematic requires a switch to open PC0 and PC1 from their normal tester connections when the LC meter is in use.

Expected oscillator frequencies:

| State | Expected frequency |
|---|---:|
| Base oscillator | 550–650 kHz |
| Reference capacitor `C_p` enabled | 400–440 kHz |
| Firmware lower frequency limit | about 10 kHz |

The reference capacitor is nominally 1 nF. The LC source uses `LC_METER_C_REF = 1011` and multiplies it by 10 in the calculation, corresponding to approximately 1011 pF.

The source drawing lists practical ranges of approximately 1 nH–150 mH and 10 fF–33 nF. Treat these as design targets, not calibrated accuracy specifications.

## LC-meter revisions

### V1 — primary design

V1 uses a transistor oscillator and two relays. It is the version integrated into the combined schematic and PCB drawing. The project author later commented that V1 works more stably and better than V2 and V3.

Files: `hardware/lc-meter/v1/`

### V2 and V3 — experimental archive

V2 uses an M5218A op-amp. V3 uses an RC4580N. They are retained for comparison but are not the recommended build for this repository.

Files: `hardware/lc-meter/archive/`

## Zener-test converter

The DC/DC block raises the 15 V supply to approximately 35–45 V. The schematic notes:

- Zener measurement range: approximately 1–47 V;
- external source: no more than 50 V;
- connect the Zener diode to the marked contacts and start the test;
- a Schottky diode with roughly 0.2–0.3 V forward drop is required for correct DC/DC operation.

This section can expose voltages significantly above the logic supply. Enclose it, insulate exposed conductors, and discharge output capacitors before handling.

## Automatically generated Gerber status

The EasyEDA PCB source was exported successfully, and a Gerber archive was generated. EasyEDA reported **28 DRC errors**:

- 16 incomplete connections;
- 6 track-to-pad clearance errors;
- 1 track-to-hole clearance error;
- 2 pad-to-copper clearance errors;
- 3 solid-region-to-hole clearance errors.

Incomplete nets shown by EasyEDA:

- `GND` (4);
- `LED1_1` (2);
- `Q1_1`;
- `Q2_2`;
- `R34_2`;
- `R35_2`;
- `U1_19`;
- `U1_2`;
- `U1_20`;
- `U1_27`;
- `U1_30`;
- `U1_7`.

The archive is retained only as a diagnostic snapshot. Before using a PCB fabrication service, reconcile the reported logical nets with the build-proven copper artwork, resolve or formally review every DRC item, inspect all three board blocks, and regenerate the manufacturing files.
