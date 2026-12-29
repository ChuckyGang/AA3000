# AA3000 (A3000+ prototype) – searchable KiCad schematic

> ## ⚠️ WARNING: this schematic is NOT 100% verified
> It was redrawn from a scan of Commodore's 1991 drawing by Claude, an AI, with help from John where OCR did not work. Parts of the scan are hard to read, so there can be wrong pin numbers, names, values or connections.
> **Check against the [original scans](scans/) or a real board before you trust it for a repair or a design.** Found an error? Please open an issue.

![CPU sheet](pictures/sheet.png)

The AA3000, also known as the A3000+, was Commodore's prototype of an Amiga 3000 with the AA chipset and an AT&T DSP3210. The original drawings are from October 1991, drawn by Dave Haynie and Greg Berlin. Scans cannot be searched. This version can be: all 14 circuit sheets are redrawn in KiCad, with their song lyrics kept.

This is a schematic only. There is no board layout here.

## Files

| File | What it is |
|---|---|
| `kicad/` | the project: open `AA3000.kicad_pro` (KiCad 9 or 10) |
| `AA3000_schematic.pdf` | all sheets as a searchable PDF |
| `AA3000_parts.csv` | part list |
| `netlist/AA3000.net` | netlist |
| `scans/` | the original Commodore sheets as pictures, 3 to 16, to compare with |

## Oddities in Commodore's drawing

These are in the original. They are kept as drawn and noted on the sheets:

- The DSP's `RW` (U122 pin 4, U700 pin 49) is not joined to `R_W`.
- The DSP's VDD pins have no +5V, and the + side of C734 is at GND.
- `BSYNC` (CN621 pin 26) has no source.
- `SOG`, `_DSSYNC` and `_EBG4` go nowhere.

One thing was added: `SCSI_CONT` was only a bus name on sheet 15, so it got a port to reach sheet 9.

## Credits

Circuit and original drawings: Commodore, Dave Haynie and Greg Berlin, 1991.
KiCad version: the conversion from scan to KiCad was done by Claude (Anthropic's AI). John "Chucky" Hertell helped by reading the parts of the scan where OCR did not work. A hobby project with no warranty.
