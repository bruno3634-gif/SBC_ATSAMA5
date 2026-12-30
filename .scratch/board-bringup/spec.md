# Board bring-up specification

## Outcome

Take the ATSAMA5D27 board from the Phase 1 schematic checkpoint to a reviewed design and measured prototype. The [map](map.md) defines the sequence. Use [the glossary](../../GLOSSARY.md) and [accepted decisions](../../docs/adr/README.md).

## Starting evidence

At `SBC_ATSAMA5@e3b2f2f` the reviewed export showed U1.N8 unconnected and J3.4 on `3.3V` with U1 input pins. The PMIC output path belonged to `+3V3`. FB1 connected the latter to `+3V3A`. Establish the intended supply for each domain before changing connectivity.

Preserve the six microSD paths, radio SDIO, crossed UARTs, U4 reset, MDI paths and I²C unless a ticket documents an approved correction. Check actual package tables. An earlier text extraction misaligned pin functions. The corrected Wi-Fi clock path was U1.B10 (PC27/PCK1) to U2.J20.

## Boundaries

Keep the USB and magjack decisions. Treat both Draw.io diagrams as historical concepts. Their optional HDMI, EEPROM and other proposed blocks do not establish requirements. Defer feature additions to their own specifications. No ticket authorizes external publication, ordering or fabrication.

## Completion evidence

Each ticket must deliver the evidence in its checklist. Electrical changes need a before/after pin comparison, ERC differences by root cause and visual review. Layout needs an approved stackup and mechanical constraints. Bench claims require measurements. Carry unresolved questions into the map with their blocking ticket numbers.
