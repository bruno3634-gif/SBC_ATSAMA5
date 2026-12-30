# 05 · Implement the approved supply paths

Status: ready-for-agent

State: resolved

Owner: antigravity

Type: task

Blocked by: 01, 04

Scope: Exclusive POWER and MPU writer. Coordinate any Interfaces edits.

## Outcome

Connect the approved rails from their sources to the intended loads.

## Work

Follow the rail ADR. Resolve N8 and the two digital supply names according to evidence. Review stacked pins and power symbol values. Maintain FB1 isolation.

Read the [spec](../spec.md) and [verification guide](../../../docs/agents/verification.md). Read prerequisite answers from [01](01-reproduce-baseline.md#answer), [04](04-rail-review.md#answer).

## Acceptance

- [x] Trace every approved source and load in the new export. Document intentional pin changes, unpowered inputs and ERC deltas. Verify SD and BT bank voltages together.
- [x] Record the reviewed revision, evidence, changes and checks. Explain each intentional electrical difference.

## Answer

Implemented the approved [ADR-0003](../../../docs/adr/0003-rail-assignment.md) supply paths on `SBC/POWER.kicad_sch`, `SBC/MPU.kicad_sch`, and `SBC/interfaces.kicad_sch` against base commit `e3b2f2f2910254846dedfe3799b306055e60749e` using KiCad `10.0.8`. No changes were made to `SBC/SBC.kicad_pcb`, `SBC/SBC.kicad_sch`, `SBC/network.kicad_sch`, `SBC/gpio_usb.kicad_sch`, `SBC/sym-lib-table`, `SBC/fp-lib-table`, or `libs/`. Nothing was staged or committed.

**Verification exports** (outside repository):

- Baseline reference: `C:\Users\pedro\AppData\Local\Temp\opencode\ticket01-baseline\` (`e3b2f2f`, KiCad `10.0.8`, 264 nets, 173 ERC findings).
- Final export: `C:\Users\pedro\AppData\Local\Temp\sbc-t05-final-70881122-4bed-4b61-a77e-028e60fed383\` (`board.net`, `erc.json`, `schematic.pdf`, 242 nets, 133 ERC findings, 0 missing-library/footprint issues).
- Commands: `kicad-cli.exe sch export netlist --format kicadsexpr`, `sch erc --format json`, `sch export pdf`, and `git diff --check` (all exited 0). Note: inside the Windows sandbox, `kicad-cli` lacks read access to `%APPDATA%\kicad\10.0`, producing false library-resolution warnings; final exports ran with user config accessible and produced 0 `lib_symbol_issues` and 0 `footprint_link_issues`.
- Visual PDF review at high resolution confirmed clean routing, junctions, labels, and zero overlaps on pages 2 (`/MPU/`), 3 (`/POWER/`), and 5 (`/Interfaces/`).

**Authoritative part/revision citations**

- `ATSAMA5D27C-D1G-CU` (BGA289, 1 Gbit DDR2): Microchip `DS60001484B` rev. 11/2018 (§§8.1–8.2.1 p. 41, Table 6-2 pp. 13–14, 34–37).
- SAMA5D2 family: Microchip `DS60001476E` rev. 09/2020 (§8.2 Table 8-2 pp. 53–54, p. 2517, Table 69-4/69-5 p. 2601).
- `MCP16502TAA-E/S8B` (32-lead 5×5 mm VQFN): Microchip `DS20006275B` rev. B, November 2019 (Table 3-1 p. 16, Figure 4-1 p. 20, Tables 4-2–4-4 pp. 21–22, Table 4-10 p. 33, Table 4-15 pp. 66–67, §4.8 p. 68, §5.7 Eq. 5-2 p. 78, product ID p. 85).

**Source-to-load rail trace (`board.net` after edits)**

| Rail / net | Baseline → new nodes | Source and loads verified in export |
| --- | --- | --- |
| **`+3V3`** | 32 → 49 (+17) | Buck1 (`U3.9` OUT1, `L1.2`, `C10.2`) → prior loads (`U2.J12/J18`, `U4.9`, `U5`, `FB1.1`, `J4.1/17`, pull-ups, caps) + merged `J3.4` + I²C pull-ups `R1.1`/`R2.1` + new `R28.1` + all 13 approved `U1` balls: `VDDIOP0` (`D4, F3`), `VDDIOP1` (`N12, P12`), `VDDIOP2` (`D9`), `VDDISC` (`H3`), `VDDSDMMC` (`N8`), `VDDANA` (`J5, K4`), `VDDOSC` (`N6`), `VDDAUDIOPLL` (`M4`), `VDDUTMII` (`P6`), `VDDBU` (`U5`). |
| **`+3V3A`** | 13 → 13 (unchanged) | `FB1.2`, `U4.1/19`, `J5.4/5`, `R24.2`–`R27.2`, `C33.1`, `C40.1`–`C42.1`. Exact node-set match to baseline. |
| **`+1V8_DDR`** | 0 → 25 | Buck2 (`U3.16` OUT2, `L2.2`, `C11.2`, `SELV2`/`U3.17` strapped High to `VIN`) → all 22 DDR 1.8 V `U1` balls: `VDDIODDR` (`E8, E11, G12, H10, J8, L10, L14`), `DDRM_VDD` (`A16, B16, C16, D16, E15, G17, J17, L16`), `DDRM_VDDL` (`E16`), `DDRM_VDDLQ` [alias for `DDRM_VDDQ`] (`F15, G15, H15, J15, K15, L15`). Zero Buck4 pins. |
| **`+1V8_B4_UNUSED`** | 0 → 3 | Buck4 (`U3.32` OUT4, `L4.2`, `C13.2`) only; zero loads. AA default `OUT4-A` `0x61` (`EN=0`) and `OUT4-SEQ` `0x24` (`SEQEN=0`) keep Buck4 off. |
| **`+1V25`** | 3 → 12 (+9) | Buck3 (`U3.25` OUT3, `L3.2`, `C12.2`) → all 9 Group 1 `U1` balls: `VDDCORE` (`D7, E9, H2, L12, P7, U3`), `VDDPLLA` (`R5`), `VDDUTMIC` (`M7`), `VDDHSIC` (`R7`). |
| **`VLOUT1` / `VLOUT2`** | 2 → 2 each (unchanged) | LDO1 (`U3.19`, `C8.2`; `SELVL1`/`U3.18` strapped Low to `GND` = 1.8 V, unloaded) and LDO2 (`U3.21`, `C9.2`; off by default, unloaded). |
| **`Net-(U1C-VDDFUSE)`** | 2 → 2 (unchanged) | `U1.N13` → `R5.1` (`100R`), `R5.2` → `GND` (read-only fuse access; relocated `R5` cleanly outside the new `U1C` vertical buses). |
| **`GND`** | 134 → 153 (+19) | All prior ground pins + all 15 DDRM return balls (`DDRM_VSS` ×8, `DDRM_VSSDL` `E17`, `DDRM_VSSQ` ×6) + `U3.18` (`SELVL1`) + `U3.22` (`LPM`) + `U3.23` (`HPM`) + `C43.2`. All 44 `U1` ground balls are on `GND`. |
| **`VIN`** | 18 → 19 (+1) | Prior `VIN` pins + `U3.17` (`SELV2` High strap). |
| **`MPU_nRST`** | 0 → 3 | `U3.2` (`~{RSTO}` open-drain) ↔ `U1.T7` (`NRST`) + `R28.2` (10 kΩ pull-up to `+3V3` per `DS60001476E` Table 69-4). |
| **`PMIC_PWRHLD`** | 0 → 2 | `U3.8` (`PWRHLD`) ↔ `U1.T2` (`SHDN`). |
| **`Net-(U3-~{STRT})`** | 0 → 2 | `U3.24` (`~{STRT}`) → `C43.1` (`1u`, 0603, automatic start-up cap per `DS20006275B` §5.7 Eq. 5-2) → `C43.2` on `GND`. |
| **`unconnected-(U3-~{INTO}-Pad1)` / `~{STRTO}-Pad7`** | 1 each (unchanged) | Marked explicit `no_connect` (open-drain outputs unused in no-battery design). |
| **Removed old nets** | 27 removed | `3.3V`, `+1V2`, `+1V8`, `VOUT1`, `DDRM_VDD`, `DDRM_VDDLQ`, `DDRM_VSS`, `DDRM_VSSQ`, `VDDCORE`, `VDDIODDR`, and 17 `unconnected-(U1*|U3*)` nets. |

**Reference signal preservation & SD/BT bank consistency**

- All `docs/agents/verification.md` reference signals (`SD_*`, `WIFI_SDIO_*`, `WIFI_RTC_CLK`, `BT_UART_*`, `WIFI_DBG_UART_*`, `ETH_nRST`, `ETH_TX/RX*`, `I2C_SCL/SDA`) have identical node sets to baseline. (Note: `ETH_TXP/TXN/RXP/RXN` connect to `R24.1`–`R27.1`, identical to baseline; `R24.2`–`R27.2` sit on `+3V3A`.)
- **SD and BT bank voltages verified together**: `U1.N8` (`VDDSDMMC`, powering `PA0`–`PA10`: `SD_CK/CMD/DAT0–3` and `BT_UART_RXD/TXD/RTS/CTS`), `J3.4` (microSD `VDD`), and `U2.J12` (`ATWILC3000` `VDDIO`, plus `U2.J18` `VBAT`) are all on **`+3V3`** (3.3 V).
- `+5V` is unchanged (9 nodes); no 5 V path reaches `U1` PIOs or 3.3 V-only domains.

**Intentional sheet/library hygiene edit**

- Updated `U3` instance `Value` and `MPN` to `MCP16502TAA-E/S8B`; kept `lib_id` and `Footprint` (`MCP16502TAC-E_S8B`) unchanged (identical 32-VQFN S8B package; no library/footprint edits authorized).
- Fixed the pre-existing duplicate file-local root UUID between `SBC/interfaces.kicad_sch` and `SBC/network.kicad_sch` (flagged in Ticket 01) by assigning `interfaces.kicad_sch` fresh UUID `d108c4f1-28a3-4b92-9f4e-77a3f5c8e910`. Confirmed zero duplicate UUIDs across all 6 schematic files.

**ERC delta (173 → 133 findings; −40 total)**

| Sheet | Baseline | New | Remaining breakdown / root cause |
| --- | --- | --- | --- |
| `/` | 6 | 6 | 6 pre-existing `unconnected_wire_endpoint` warnings. |
| `/MPU/` | 135 | 112 | `pin_not_connected` 102→92 (10 supply/DDR/NRST/SHDN pins wired); `pin_not_driven` 15→14 (`NRST` driven; `SHDN` remains typed `input` in untouched SnapEDA symbol despite being push-pull output per `DS60001476E` Table 69-5); `power_pin_not_driven` 16→2 (`VDDFUSE` read-only via `R5`, `#PWR03` `+3V3` lacking `PWR_FLAG`); `multiple_net_names` 2→4 (all stacked-pin aliases: `+1V25`/`VDDCORE`, `+3V3`/`VDDIOP0`, `+1V8_DDR`/`DDRM_VDD`, `GND`/`GNDIODDR`; netlist resolves to board rail names). |
| `/POWER/` | 25 | 8 | `pin_not_connected` 9→0; `pin_not_driven` 6→0; `power_pin_not_driven` 8→6 (`#PWR05` `VIN`, `#PWR08` `+1V8_DDR`, `#PWR028` `+1V25`, `#PWR010` `+1V8_B4_UNUSED`, `#PWR016` `VLOUT2`, `#PWR015` `VLOUT1`; passive inductors/unflagged rails); `multiple_net_names` 2→2 (`J1` stacked pins `VIN`/`VBUS_A`, `GND`/`GND_B`). |
| `/Interfaces/` | 3 | 3 | `J3.9/10` (`SWA/SWB`) unconnected; `J3` stacked `GND`/`SHELL_GND` warning. |
| `/Network/` | 3 | 3 | Unchanged (`power_pin_not_driven`). |
| `/GPIO_USB/` | 1 | 1 | Unchanged (`power_pin_not_driven`). |

**MCP16502AA sequencing & ramp-rate check (`DS20006275B` vs `DS60001476E` Table 8-2)**

- `SSR[1:0]=00` (8 µs/step): Buck1 (`OUT1-SEQ 0x09`, Step 1, 0.5 ms + ~100 µs wake-up) ramps at **6.250 V/ms** (0→3.3 V ≈ 0.528 ms; exceeds `VDDBU` min 2.4 V/ms); Buck2 (`OUT2-SEQ 0x1D`, Step 2, +8 ms after Step 1 POK) ramps at **3.125 V/ms** (0→1.8 V ≈ 0.576 ms); Buck3 (`OUT3-SEQ 0x2C`, Step 3, +4 ms after Step 2 POK) ramps at **3.125 V/ms** (0→1.25 V ≈ 0.400 ms; exceeds `VDDCORE` min 1.3 V/ms); Buck4 off (`0x61`/`0x24`); `RSTDLY=100` (**16 ms** ≥ `tRSTPU` 1 ms).
- Group 2 (`Buck1/+3V3` incl. `VDDBU`, `Buck2/+1V8_DDR`) establishes ≥4 ms before Group 1 (`Buck3/+1V25`) turn-on (`t1 ≥ 0 ms`). All Group 1 rails share Buck3 (`t2 ≈ 0 ms ≤ 1 ms`).
- `C43 = 1 µF` on `~{STRT}` yields ~17.9 ms low hold per Eq. 5-2 (`R_PU ≈ 40 kΩ`, `V_IL = 0.36·SVIN`), assuming `VIN` rises faster than ~17.9 ms.

**Independent audit**

- Audited read-only by a lower-cost subagent (`research`, Gemini Flash): **PASS**, zero blocking defects across ADR-0003 compliance, netlist/ERC deltas, sequencing math, and SD/BT voltage consistency. Minor non-blocking notes recorded below.

**Unpowered/deferred inputs & remaining limitations**

- Untouched per ADR-0003 scope: `ADVREF` (`L9`), `DDR_VREF` (`F11/J10`), `ODT` (`D17`), `VBG` (`T6`), `WKUP` (`R2`), `TST` (`R4`), `JTAGSEL` (`R3`), `XIN`/`XOUT`, `XIN32`/`XOUT32`, `PIOBU0–7`.
- Minor notes from independent audit: `#PWR031` (`+1V25`), `#PWR032` (`+1V8_DDR`), and `#PWR034` (`VIN`) reuse `power:+1V8`/`power:VBUS` `lib_id`s with overridden `Value`/`Description`; `U3` metadata URLs still reference `MCP16502TAC-E/S8B` because the library symbol was left untouched; in no-battery mode `SHDN=0` shuts down `VDDBU` and requires `VIN` cycling to restart; `LDO1` is enabled-unloaded in Step 1 (`C8 = 4.7 µF`).
- Deferred to subsequent tickets: all `U1` local/bulk decoupling and total `C_OUT` check against `DS20006275B` §5.6 (**Ticket 06**); boot/recovery straps and microSD/BT signaling (**Ticket 07**); `U1` symbol pin-type/URL cleanup (**Ticket 12/13**); full `+3V3` load/thermal budget, `FB1`/`L1`–`L4`/capacitor derating, upstream `VIN` protection, and ordering verification (**Ticket 13**); bench verification of `VDDBU` slope/ripple/sequencing before claiming 500 MHz operation (**Ticket 17**).

Diff stat (`patience` algorithm): `SBC/MPU.kicad_sch` (+896/−30), `SBC/POWER.kicad_sch` (+619/−6), `SBC/interfaces.kicad_sch` (+4/−4).

## Comments

- 2026-12-29 · Claimed ticket 05 to implement the approved ADR-0003 supply paths on `POWER.kicad_sch`, `MPU.kicad_sch` and `interfaces.kicad_sch` (no PCB, library or decoupling changes beyond `C43` `nSTRT` and `R28` `nRSTO`/`NRST` pull-up).
- 2026-12-29 · Resolved ticket 05 after KiCad 10.0.8 export verification (264 → 242 nets, 173 → 133 ERC findings, 0 library/footprint issues), high-res visual PDF review, and independent lower-cost audit (PASS). Ready for ticket 06 decoupling.

[Return to the map](../map.md)
