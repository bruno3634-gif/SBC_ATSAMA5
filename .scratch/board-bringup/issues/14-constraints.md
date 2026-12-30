# 14 · Approve the PCB constraints

Status: ready-for-human

State: resolved

Owner: antigravity

Type: grilling

Blocked by: 13

Scope: Board owner and layout reviewer

## Outcome

Which fabrication and enclosure constraints govern layout?

## Work

Decide dimensions, mounting, connector positions, antenna clearance, layer stack, impedance targets, fabrication limits, assembly and test access with the chosen manufacturer.

Read the [spec](../spec.md) and [verification guide](../../../docs/agents/verification.md). Read prerequisite answers from [13](13-bom.md#answer).

## Acceptance

- [x] Record approved constraints and a schematic release decision. Block placement if electrical, sourcing or mechanical questions remain.
- [x] Record the human decision or measurements, date and remaining limitations.

## Answer

**Resolved (2026-12-30)** — Schematic released to PCB layout (`SBC/SBC.kicad_pcb` initialized, `0` ERC, `0` PCB DRC, `244` components / `270` nets, export `C:\Users\pedro\AppData\Local\Temp\sbc-pcb-ready\`).

### Approved Fabrication & Stackup Constraints
- **Manufacturer / Finish**: JLCPCB **4-layer**, `1.6 mm` nominal thickness, **ENIG** copper finish (for `U1` 0.8 mm BGA and 0.5 mm QFNs).
- **Stackup**: **`JLC04161H-3313`** (`$0` extra stackup surcharge; no paid impedance test coupon unless needed):
  - `F.Cu` (`1 oz` / `0.035 mm`): high-speed signals + local power pours (`U1`, USB, RMII, QSPI, PMIC)
  - `In1.Cu` (`0.5 oz` / `0.0152 mm`): solid unbroken `GND` plane (`0.0994 mm` `3313` prepreg, `εr=4.1`)
  - `In2.Cu` (`0.5 oz` / `0.0152 mm`): `GND` everywhere + local power polygons (`1.265 mm` core, `εr=4.6`)
  - `B.Cu` (`1 oz` / `0.035 mm`): BGA decoupling (`C44–C91`), microSD (`J3`), low-speed routing (`0.0994 mm` `3313` prepreg, `εr=4.1`)
- **DRC Floor (`SBC/SBC.kicad_pro`)**: `0.10 mm` min trace/space, `0.20 mm` min drill / `0.40 mm` min via pad (`0.45 mm` default, tented dogbone vias — avoid POFV), `0.30 mm` copper-to-edge, `0.25 mm` hole clearance, `0.15 mm` silk clearance.
- **Impedance Targets** *(verify exact widths in JLCPCB online calculator before routing)*:
  - `USB_90R`: `0.13 mm` trace / `0.13 mm` gap (`90 Ω` diff)
  - `ETH_100R`: `0.115 mm` trace / `0.15 mm` gap (`100 Ω` diff)
  - `SE_50R`: `0.16 mm` trace (`50 Ω` single-ended: `QSPI1_*`, `SD_*`, `ETH_REFCLK`, `ETH_TXD*`, `ETH_TXEN`, `ETH_RXD*`, `ETH_CRS_DV`, `WIFI_SDIO_*`)
  - `PWR`: `0.50 mm` default track / `0.30/0.60 mm` via

### Mechanical Form Factor & Clustering Layout
- **No RPi case compatibility required**: custom **`90.0 × 65.0 mm`** rectangle with `R = 3.0 mm` corners (stays inside JLCPCB `100 × 100 mm` tier).
- **Mounting Holes (`H1–H4` on `SBC.kicad_sch`)**: 4× non-plated `M3` (`Ø 3.2 mm`, `MountingHole:MountingHole_3.2mm_M3`) on an **`82.0 × 57.0 mm`** symmetric grid (`4.0 mm` inset) at `(104, 74)`, `(186, 74)`, `(104, 131)`, `(186, 131)` for stackable cluster standoffs.
- **Clustering Edge Allocation** (annotated on `Cmts.User` in `SBC/SBC.kicad_pcb`):
  - Back/cable edge (`y = 70`): `J1` (USB-C), `J5` (RJ45), `J2` (dual USB-A)
  - Front/dev edge (`y = 135`): `J3` (microSD on `B.Cu`), `SW1`, `D2`/`D3` LEDs, `J8` (`UART1`), `J7` (`JTAG`), `J6` (`BOOT_DIS`)
  - Side edge (`x = 190`): `J4` (40-pin 3.3 V sensor/expansion header)
  - Opposite corner (`x = 100`): `U2` (`ATWILC3000`) with full 4-layer antenna keepout

### Pre-PCB Blocker Resolutions (2026-12-30)
- `U1` (`BGA289C80P17X17_1400X1400X120N`): 289 pads `0.39 → 0.35 mm` NSMD, `solder_mask_margin 0.102 → 0.05 mm`.
- `U4` (`QFN50P400X400X100-25N`): 25 pads `solder_mask_margin → 0.045 mm` (`0.15 mm` web), EP paste segmented 2×2.
- `U3` (`IC_MCP16502TAC-E_S8B`): thermal vias `34–49 → 33` (`GND`), EP paste segmented 2×2.
- `J1` (`TE_2345986-1`): 28 pads `solder_mask_margin → 0.05 mm` (`0.10 mm` web), `None → ""` NPTHs, removed 18 `Edge.Cuts` slots & 4 mask polys, replaced `SH1`/`SH2` w/ plated oval slots (`1.3×1.8 mm` drill).
- `D3` (`interfaces.kicad_sch`): `Device:LED_RGBA → Device:LED_ABRG` matching Würth `150141M173100` (`1=A, 2=BK, 3=RK, 4=GK`).
- `U14` (`AP22816AKEWT`): pinout verified on `DS43535 Rev. 3-2` pp. 1–2 (`1=OUT, 2=GND, 3=FLG, 4=EN, 5=IN`); `C111` upgraded `1uF → 10uF` per p. 2 VIN spike note.
- Remaining limitation: verify exact `USB_90R`/`ETH_100R`/`SE_50R` trace widths in JLCPCB's live calculator before routing (Ticket 16), and verify `U11` EP (`Pad 9`) float vs `GND` decision before adding vias under `U11`.

## Comments

- 2026-12-30 · User approved `JLC04161H-3313` 4-layer ENIG, no RPi case compatibility, custom cluster/dev form factor (`90 × 65 mm R3`, 4× M3), `U1` BGA fix, and BOM compaction. Pre-PCB readiness audit caught 4 blockers (`D3`, `U3`, `J1`, `U4`) — all fixed and verified (`0` ERC, `0` PCB DRC, `244` comps, `270` nets, `65` purchasable BOM lines). Resolved.

[Return to the map](../map.md)
