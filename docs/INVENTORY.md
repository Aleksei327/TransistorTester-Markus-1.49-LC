# Local and cloud inventory

Inventory performed on 2026-07-19.

## Google Drive comparison

The public Google Drive folder `Component_Tester` contained 12 items. Files were compared with the pre-existing local workspace by file size and SHA-256, excluding this newly created project folder.

Only two Drive files already had exact local copies:

- `README.EN`
- `README.RU`

The other ten Drive items were not present locally as exact files:

- `BOM_PCB_TransistorTester_1.48_arduini_nano_2023-05-13.csv`
- `Component_Tester_Markus_V1.49m.pdf`
- `ComponentTester_hex_eep_v1.49m + st7735 + arduino NANO + LCMetr.rar`
- `ComponentTester_hex_eep_v1.49m + st7735 + arduino NANO + NOT_LCMetr.rar`
- `ComponentTester_hex_eep_v1.49m+LC-Metr.rar`
- `ComponentTester-1.49m+LC-metr.rar`
- `LC-Metr_for_Component_Tester_Markus_V1.49m.pdf`
- `PCB_TransistorTester_1.48_arduini_nano_2023-05-13 (2).pdf`
- `PCB_TransistorTester_1.49_arduini_nano_2023-05-13.pdf`
- `TrTester_LCMetr.mp4`

All 12 items were downloaded to the local acquisition folder. The four RAR archives were successfully extracted.

## Source archives

Two full source trees were found:

- one LC-enabled tree, 246 archive files;
- one non-LC tree, 245 archive files.

After removing compiled objects and generated build files, both clean trees contain 149 files. Only `config.h`, `config_328.h`, and `tools_LC_Meter.c` differ.

Two additional RAR files contain only prebuilt HEX/EEPROM pairs.

## OSHWLab acquisition

Downloaded public materials:

- 11 project attachments;
- 3 original high-resolution construction photographs;
- schematic preview;
- PCB preview;
- native EasyEDA schematic JSON export;
- native EasyEDA PCB JSON export;
- generated Gerber archive.

Both EasyEDA JSON files parse successfully. The hardware author confirms that the visible EasyEDA PCB artwork/PDF is correct and was used for the working hand-made board. The Gerber ZIP opens and contains copper, mask, silkscreen, outline, mechanical, document, and drill files, but its automatic DRC/connectivity report is not clean, so that ZIP is not production-ready.

## Pre-existing local material

The original workspace already contained:

- Russian and English project descriptions;
- a historical WinAVR compilation note;
- updated 2025 PDF exports of the combined schematic;
- LC-meter schematics V1, V2, and V3;
- main-board assembly and copper PDFs;
- two V3 LC-board PDF variants;
- multiple upstream firmware/document archives for other Component Tester releases.

The clean repository includes only the files relevant to this 1.49m Nano + LC build. Original downloads remain in `sources/` locally for auditability.

## Files intentionally excluded from Git

The local `sources/` folder is ignored because it contains:

- duplicate archives;
- extracted build artifacts;
- raw website previews and attachments already curated elsewhere;
- a 434,893,450-byte MP4.

The MP4 exceeds GitHub's 100 MiB regular-object limit. It remains available through Google Drive, while the YouTube links and thumbnails are included in the repository.
