# ADR-0004 · On-board Microchip QSPI NOR flash

Accepted on 2026-12-29 from the owner's direction to populate the Microchip flash on the board during bring-up.

## Context

The historical architecture diagram noted a proposed Microchip `SST26VF064B` QSPI flash, and the `SAMA5D27-SOM1` reference module (`DS60001521E` §5.6 p. 24, Table 7-1 p. 33) ships `SST26VF064BT-104I/MF` on `QSPI1_IOSET2`. On `SBC_ATSAMA5` (`ATSAMA5D27C-D1G-CU`, 289-ball TFBGA, `DS60001484B` rev. 11/2018 Table 6-2), an exhaustive audit of all six ROM-supported QSPI IOSETs (`DS60001476E` rev. 09/2020 Table 17-5 pp. 159–162) against the Ticket 06 netlist showed:

| IOSET | ROM `BCW` Setting | `U1` Pins / Balls | Netlist Status | Verdict |
| --- | --- | --- | --- | --- |
| `QSPI0_IOSET1` | `QSPI_0=00` | `PA0(U13), PA1(N7), PA2(U14), PA3(T13), PA4(U15), PA5(U16)` | All 6 used (`SDMMC0` / `J3`) | Conflict |
| `QSPI0_IOSET2` | `QSPI_0=01` | `PA14(M17), PA15(N16), PA16(M11), PA17(N14), PA18(T16), PA19(T15)` | `PA18, PA19` used (`WIFI_SDIO_D0/D1`) | Conflict |
| `QSPI0_IOSET3` | `QSPI_0=10` | `PA22(T17), PA23(T14), PA24(R17), PA25(R16), PA26(P17), PA27(R15)` | `PA22–PA25` used (`WIFI_SDIO_CLK`, control) | Conflict |
| `QSPI1_IOSET1` | `QSPI_1=00` | `PA6(U17), PA7(R11), PA8(R9), PA9(P8), PA10(R10), PA11(P15)` | `PA6, PA7, PA9, PA10` used (`BT_UART_*`) | Conflict |
| `QSPI1_IOSET2` | `QSPI_1=01` | `PB5(A10), PB6(A9), PB7(D5), PB8(E5), PB9(C6), PB10(A8)` | All 6 free (`VDDIOP0 = +3V3`) | Selected |
| `QSPI1_IOSET3` | `QSPI_1=10` | `PB14(A6), PB15(E4), PB16(B5), PB17(C4), PB18(A5), PB19(B4)` | All 6 used (`GMAC RMII`) | Conflict |

## Decision

1. Populate Microchip **`SST26VF064BT-104I/MF`** (64-Mbit / 8 MB, 2.7–3.6 V / 2.5 V min family, Serial Quad I/O NOR Flash, 8-lead WDFN 6×5 mm `-MF`, industrial `-40..+85 °C`, `DS20005119J`) as **`U11`** on **`SBC/MPU.kicad_sch`**.
2. Connect `U11` to **`QSPI1_IOSET2`** (`VDDIOP0 = +3V3`):
   - `U1.A10` (`PB5 / QSPI1_SCK`) → `R33` (`22R`) → `U11.6` (`SCK`)
   - `U1.A9` (`PB6 / QSPI1_CS`) → `J6` (`BOOT_DIS` 2-pin header) → `U11.1` (`~{CS}`), with `R34` (`10k`) pull-up to `+3V3` on the flash side (`DS60001476E` §17.5.7.6.2 p. 157)
   - `U1.D5` (`PB7 / QSPI1_IO0`) → `U11.5` (`SI/IO0`)
   - `U1.E5` (`PB8 / QSPI1_IO1`) → `U11.2` (`SO/IO1`)
   - `U1.C6` (`PB9 / QSPI1_IO2`) → `U11.3` (`~{WP}/IO2`), with `R35` (`10k`) pull-up to `+3V3` (`DS60001476E` §69.12.6 p. 2607)
   - `U1.A8` (`PB10 / QSPI1_IO3`) → `U11.7` (`~{HOLD}/IO3`), with `R36` (`10k`) pull-up to `+3V3` (`DS60001476E` §69.12.6 p. 2607)
   - `U11.8` (`VCC`) → `+3V3` with local `C100` (`100nF`) to `GND`; `U11.4` (`GND`) → `GND`.
3. Use KiCad 10 standard symbol `Memory_Flash:SST26VF064Bxx-xxxx-MF` (flattened from its `AT25SF081-XMHD-X` parent inside `MPU.kicad_sch`) and standard footprint `Package_SON:WSON-8-1EP_6x5mm_P1.27mm_EP3.4x4mm` without modifying `libs/`. Per `DS20005119J`, the WDFN-8 exposed pad may be left floating or tied to `VSS`; the standard 8-pin symbol leaves it unconnected for schematic capture and may be tied to `GND` with thermal vias during layout review (Ticket 13/15).

## Consequences

- `QSPI1_IOSET2` is supported by the `ATSAMA5D27C-D1G-CU` MRL C boot ROM (`DS60001476E` Table 17-3 p. 156, JESD216 SFDP §17.5.7.6.3 p. 157) once `BCW` enables `EXT_MEM_BOOT_ENABLE = 1` and `QSPI_1 = 01` (e.g., via `BUREG0–3` or fuses).
- By default (`BCW = 0x0000_0000`), `SDMMC0` (`J3`) always takes boot priority over `QSPI1` (`DS60001476E` Fig. 17-4 p. 144). Removing the shunt on `J6` (`BOOT_DIS`) holds `U11.~{CS}` high via `R34` for SAM-BA recovery without requiring a microSD card.
- Adds 1 × `100 nF` decoupling cap on `+3V3` (`+0.1 µF` for `U11` itself; Ticket 07 adds `+10.2 µF` total on `+3V3` including `J3.4` decoupling) and negligible standby/read current relative to Buck1's 1.0 A rating.
- Does not authorize PCB layout changes, purchasing, or fabrication.

## Evidence

- Microchip `DS60001484B` rev. 11/2018 (BGA289 Table 6-2)
- Microchip `DS60001476E` rev. 09/2020 (Fig. 17-4 p. 144, Table 17-3 p. 156, §17.5.7.6.2 p. 157, Table 17-5 pp. 159–162, §69.12.6 p. 2607)
- Microchip `DS60001521E` (`SAMA5D27-SOM1`, §5.6 p. 24, Table 7-1 p. 33)
- Microchip `DS20005119J` (`SST26VF064B`)
- Implemented and verified in [Ticket 07](../../.scratch/board-bringup/issues/07-boot.md)
