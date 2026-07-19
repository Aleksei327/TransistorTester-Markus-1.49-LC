# Credits and project lineage

## Original firmware

**Markus Reschke** is the author and maintainer associated with the Component Tester firmware line used here. This repository preserves version 1.49m and its original EUPL v1.2 license file.

Upstream and archival references:

- <https://github.com/madires/Transistortester-Warehouse>
- <https://github.com/kubi48/TransistorTester-source/tree/master/Markus>
- <https://github.com/Mikrocontroller-net/transistortester/tree/master/Software/Markus>

## This derivative hardware branch

**Aleksei / [Aleksei327](https://github.com/Aleksei327) / 995uet** is credited for:

- the Arduino Nano implementation represented by this repository;
- integration of the 1.77-inch ST7735S display and rotary encoder;
- the modified 15–45 V Zener-test converter;
- the transistor-based LC oscillator and its active-high reference-capacitor control;
- the corresponding changes in `tools_LC_Meter.c`, `config.h`, and `config_328.h`;
- the EasyEDA schematic and PCB project;
- assembly photographs and demonstration material;
- consolidation and documentation of this repository.

Original hardware project page:

- <https://oshwlab.com/995uet/transistortester_1-48_arduini_nano>

## Relationship to upstream

This repository is an independent, hardware-specific derivative branch of the Markus Reschke Component Tester project. It is not an official release, support channel, or replacement for the upstream repositories.

The repository name, README, and file organization intentionally preserve both levels of authorship: Markus Reschke for the original firmware project and Aleksei327/995uet for this particular hardware adaptation.
