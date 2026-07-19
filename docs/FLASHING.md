# Build and flashing guide

## Read this first

The documented hardware is internally inconsistent about the exact MCU:

- assembly notes: ATmega328PB;
- source `Makefile`: ATmega328P / `m328p`;
- typical Arduino Nano: ATmega328P, but clones vary.

Read the marking on the physical MCU. The commands below show `m328p` only because that is what the supplied Makefile uses.

Use ISP/SPI and a programmer such as USBasp. The original project explicitly recommends this method for the modified Nano. Serial bootloader flashing cannot read or safely manage all fuse and hardware assumptions, and the LC build is close to the available Flash capacity.

## Required tools

- AVR-GCC toolchain (`avr-gcc`, `avr-objcopy`, `avr-objdump`, `avr-size`);
- GNU Make;
- AVRDUDE;
- USBasp or another supported ISP programmer;
- a correctly wired six-pin ISP connection.

The old local Russian note describes WinAVR 20100110 plus a replacement AVR toolchain. It is retained only as historical context outside this clean repository. The source itself uses a normal GNU Make workflow and is not tied to Programmer's Notepad.

## 1. Identify the MCU

For ATmega328P:

```text
Compiler MCU: atmega328
AVRDUDE part: m328p
```

For ATmega328PB, do not reuse those values blindly. Select the PB device in both the compiler and AVRDUDE and review the PB-specific fuse block in the Makefile.

## 2. Back up the existing device

With an ATmega328P and USBasp:

```powershell
avrdude -c usbasp -p m328p -B 20 -U flash:r:backup-flash.hex:i -U eeprom:r:backup-eeprom.hex:i
avrdude -c usbasp -p m328p -B 20 -U lfuse:r:lfuse.txt:h -U hfuse:r:hfuse.txt:h -U efuse:r:efuse.txt:h
```

Keep these files together with a photograph of the MCU marking and board wiring.

If AVRDUDE reports a signature mismatch, stop. Do not use `-F` to force a different device.

## 3. Select a firmware pair

LC build:

```text
firmware/prebuilt/with-lc/ComponentTester-1.49m-ST7735-Nano-LC.hex
firmware/prebuilt/with-lc/ComponentTester-1.49m-ST7735-Nano-LC.eep
```

Non-LC build:

```text
firmware/prebuilt/without-lc/ComponentTester-1.49m-ST7735-Nano.hex
firmware/prebuilt/without-lc/ComponentTester-1.49m-ST7735-Nano.eep
```

For a fresh installation, write both Flash and EEPROM:

```powershell
avrdude -c usbasp -p m328p -B 20 -U flash:w:firmware/prebuilt/with-lc/ComponentTester-1.49m-ST7735-Nano-LC.hex:i -U eeprom:w:firmware/prebuilt/with-lc/ComponentTester-1.49m-ST7735-Nano-LC.eep:i
```

AVRDUDE verifies written data by default. Do not disable verification.

## 4. Confirmed fuse values

The OSHWLab project page gives, and the hardware author confirms as used in the working tester:

| Fuse | Confirmed value |
|---|---:|
| Low | `0xF7` |
| High | `0xD9` |
| Extended | `0xFD` |

The preserved generic ATmega328P Makefile contains:

| Fuse | Makefile value |
|---|---:|
| Low | `0xF7` |
| High | `0xD9` |
| Extended | `0xFC` |

That `0xFC` value is not the one used by this hardware build. Do not run the archived `make fuses` target unchanged. For ATmega328P, the low three bits `101` in the confirmed `0xFD` select a typical 2.7 V brown-out threshold.

Reference: [Microchip ATmega328P datasheet, Extended Fuse Byte and BODLEVEL tables](https://ww1.microchip.com/downloads/en/DeviceDoc/Atmel-7810-Automotive-Microcontrollers-ATmega328P_Datasheet.pdf).

For a positively identified ATmega328P, the confirmed values can be written with:

```powershell
avrdude -c usbasp -p m328p -B 20 -U lfuse:w:0xf7:m -U hfuse:w:0xd9:m -U efuse:w:0xfd:m
```

Still observe these safeguards:

1. do not rewrite fuses during an ordinary firmware update when the board already works;
2. preserve the values read from the board before changing them;
3. do not run the `m328p` command on an ATmega328PB or on an unidentified clone;
4. verify the 16 MHz external clock circuit before selecting `LF=0xF7`;
5. remember that an incorrect clock fuse can make the MCU appear inaccessible to ISP.

## 5. Build from source

Choose one source tree:

```powershell
cd firmware/source/with-lc
make
```

or:

```powershell
cd firmware/source/without-lc
make
```

Expected outputs:

```text
ComponentTester.hex
ComponentTester.eep
ComponentTester.lss
ComponentTester.map
```

Check the `avr-size` result and ensure Flash use does not exceed the MCU capacity.

Before building, review:

- `Makefile`: MCU, frequency, oscillator, programmer;
- `config.h`: features and LC options;
- `config_328.h`: display and pin assignments;
- `tools_LC_Meter.c`: active-high `C_p` logic and `f_n`.

## 6. Post-flash checks

1. Confirm that the display starts and the encoder operates.
2. Run the normal tester self-adjustment with the required calibration parts.
3. In LC mode, confirm a base frequency of roughly 550–650 kHz.
4. Enable `C_p` and confirm roughly 400–440 kHz.
5. Check zero indication before measuring precision parts.
6. Verify the Zener converter separately with current limiting before attaching it to the tester.

If the LC frequencies are outside the stated windows, correct the oscillator hardware before changing constants in firmware.
