# SDR-Preselector

A receive-only filtering front end for wideband SDRs, 0.1 MHz to 2.5 GHz, on two stacked boards.

- **HF board** (220 × 90.4 mm): switched band filters and a narrow clock-tuned stage for
  0.1 to 30 MHz, with a straight-through output for HF-capable SDRs and a frequency-shifted
  output for SDRs that cannot tune HF. It works on its own. An RP2040 on this board controls
  both boards over USB.
- **Converter board** (100 × 90.4 mm): band filters for 30 MHz to 2.5 GHz, up-conversion to a
  3.5 GHz first IF, then down onto a fixed SAW filter (433.92, 915 or 1575.42 MHz) or a
  straight-through path. It plugs onto the HF board on 11 mm standoffs.

All RF connectors of both boards are on one edge.

## Status

Both boards are routed (four layers) and pass KiCad's rule and connection checks. **Nothing
has been built or tested.** The design is taken from datasheets, with no prototype. Some
footprints were drawn from package drawings that give no recommended land pattern; check them
against the manufacturers' drawings before ordering boards. Part numbers in the bills of
materials have not been checked for availability.

No firmware or control software is included yet.

## Contents

| Folder | What is in it |
|---|---|
| `hw/hf-board` | KiCad 10 project: schematic, routed board, libraries, bill of materials |
| `hw/converter-board` | The same for the converter board |
| `docs/schematics` | Schematics as PDF |
| `docs/layout` | Pictures of the routed boards |
| `enclosures` | A 3D-printed and a sheet-metal enclosure for the stacked pair, with board models and a build guide |
