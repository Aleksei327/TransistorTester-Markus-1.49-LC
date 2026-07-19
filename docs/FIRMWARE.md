# Firmware variants and modifications

## Preserved variants

| Variant | Purpose | Flash SHA-256 | EEPROM SHA-256 |
|---|---|---|---|
| With LC meter | Transistor LC oscillator connected to D4/T0 | `80d76278741d243fee2e9565cf3444239bc0e99e8f8c2e8baa243e9b1bff204c` | `b028da18247e201b3d8f0503931471a0419b13ca430db0d229dce79ab440ca52` |
| Without LC meter | Standard menu and more optional tools | `a48b6b56e3301e1ca80402574b7c63bbb0da570765e3cb3abc07c1a88f596d9f` | `c0a970f90dfc09bb77bad4ad0348be60765a1507f72139318c9498a92b2c8d94` |

The prebuilt files were taken from the public OSHWLab attachments. Identical named copies were found in the Google Drive archives.

## Source-tree comparison

The two clean source trees contain 149 files each. Only three files differ:

```text
config.h
config_328.h
tools_LC_Meter.c
```

All other source, display driver, bitmap, translation, Makefile, README, and license files are byte-identical.

## LC build configuration

The LC variant enables:

- `HW_FREQ_COUNTER_BASIC`;
- `HW_LC_METER`;
- `LC_METER_SHOW_FREQ`;
- `LC_METER_C_REF 1011`.

It disables or removes from the menu:

- simple PWM generator and duration display;
- standard main-menu inductor measurement;
- ESR tool;
- square-wave generator;
- UJT detection;
- Schottky-clamped BJT detection;
- capacitor leakage tool;
- hFE test current display;
- R, C, L, RCL, and RL monitor modes;
- Zener UI item;
- dedicated ring-tester pin declaration.

Some comments in `config.h` also contain Russian notes estimating Flash usage. These comments are preserved exactly from the source archive.

## Active-high reference capacitor

The unmodified Markus LC logic describes `C_p` as active-low/Hi-Z. This hardware branch uses a relay that enables `C_p` with +5 V. The changes:

- update the `LC_CTRL_CP` polarity comment;
- configure PC0 as an output;
- set PC0 high to enable the reference capacitor;
- set PC0 low to disable it.

This change must match the external relay circuit. Using the LC firmware with incompatible active-low hardware will invert the calibration sequence.

## LC calculation changes

The LC branch adds:

```c
uint16_t f_n = 140;
```

The base frequency is stored as `LC_Freq - f_n`, and the capacitance calculation uses `f_i + f_n`. In the author's hardware, 140 Hz shifted the initial inductance indication by roughly 80 nH.

It also changes the reference-capacitor expression from:

```c
LC_METER_C_REF
```

to:

```c
LC_METER_C_REF * 10
```

With the configured value `1011`, the effective reference is approximately 1011 pF.

## MCU build configuration

Both source trees currently specify:

```make
MCU = atmega328
PARTNO = m328p
FREQ = 16
OSCILLATOR = Crystal
PROGRAMMER = usbasp
PORT = usb
OPTIONS = -B 20
```

This targets ATmega328P, not ATmega328PB. Do not change only `PARTNO`; compiler MCU selection, device headers, fuse definitions, and the physical Nano must all agree.

The hardware author confirms the working fuse set as `LF=0xF7`, `HF=0xD9`, `EF=0xFD`. The preserved generic ATmega328P Makefile still contains `EF=0xFC`; this is not the value used in the proven hardware. Do not invoke `make fuses` unchanged. Use the reviewed project-specific command in `FLASHING.md`.

## Reproducibility status

The source archive contains two LC Flash images:

- named public image dated 2023-05-03, SHA-256 `80d762…`;
- later generic `ComponentTester.hex` dated 2023-05-10, SHA-256 `4f4068…`.

Their EEPROM images are identical, but their Flash images are not. The reason cannot be established from the archive alone; it may be a later rebuild or a configuration/toolchain difference.

This repository treats the explicitly named public image as the canonical prebuilt release and preserves the source separately. No claim of reproducible binary output is made until the source is built with a documented AVR toolchain and compared.
