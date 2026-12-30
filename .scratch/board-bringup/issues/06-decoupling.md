# 06 · Complete supply decoupling

Status: ready-for-agent

State: resolved

Owner: antigravity

Type: task

Blocked by: 05

Scope: Exclusive MPU and POWER writer

## Outcome

Give each domain its documented local and bulk capacitance.

## Work

Check existing parts against the approved rail matrix. Derive values, voltage rating, bias derating, ESR and placement requirements from primary documents.

Read the [spec](../spec.md) and [verification guide](../../../docs/agents/verification.md). Read prerequisite answers from [05](05-power-path.md#answer).

## Acceptance

- [x] Map every added or retained part to a rail and target pin group. Verify polarity, footprints, net membership and layout notes.
- [x] Record the reviewed revision, evidence, changes and checks. Explain each intentional electrical difference.

## Answer

Completed `U1` supply decoupling (`C44`–`C91`), `DDR_VREF` divider and bypass (`R29`, `R30`, `C92`–`C94`), `ODT` pull-down strap (`R31`), and `ADVREF` tie/bypass (`C95`) on `SBC/MPU.kicad_sch` (expanded `A4 → A3`), and upgraded `C2` (`SVIN`) from `1u → 2.2u` on `SBC/POWER.kicad_sch`. Base commit `e3b2f2f2910254846dedfe3799b306055e60749e`, KiCad `10.0.8`. No changes were made to `SBC/SBC.kicad_pcb`, `SBC/SBC.kicad_sch`, `SBC/interfaces.kicad_sch`, `SBC/network.kicad_sch`, `SBC/gpio_usb.kicad_sch`, `SBC/sym-lib-table`, `SBC/fp-lib-table`, or `libs/`. Nothing was staged or committed.

**Verification exports** (outside repository):

- Ticket 05 comparison baseline: `C:\Users\pedro\AppData\Local\Temp\sbc-t05-final-70881122-4bed-4b61-a77e-028e60fed383\` (90 components, 242 nets, 133 ERC findings).
- Ticket 06 final export: `C:\Users\pedro\AppData\Local\Temp\sbc-t06-final-b73eaa8d-02a5-4a0d-8e19-b2986fecaaa3\` (`board.net`, `erc.json`, `schematic.pdf`; 145 components, 241 nets, 127 ERC findings, 0 `lib_symbol_issues`, 0 `footprint_link_issues`).
- Visual PDF review at high resolution confirmed clean, zero-overlap layout on page 2 (`/MPU/`, A3) and page 3 (`/POWER/`, A4).

**Primary document citations**

- `ATSAMA5D27C-D1G-CU` (BGA289 DDR2 SiP): Microchip `DS60001484B` rev. 11/2018 (§8.1 p. 41: ≥100 nF per power supply pin, as close as possible to the device; §8.2.1 p. 41).
- SAMA5D2 family: Microchip `DS60001476E` rev. 09/2020 (Table 69-1 pp. 2594–2596, Table 35-2 p. 514, Fig. 35-3 p. 515, §36.1 p. 522, Table 69-7 p. 2602).
- `MCP16502TAA-E/S8B`: Microchip `DS20006275B` rev. B, November 2019 (Table 3-1 p. 16, Table 4-10 p. 33, Table 5-1 p. 72, §5.6 Eq. 5-1 p. 77).

**Added & retained capacitor / power-reference map**

All capacitors are unpolarized ceramic MLCCs (`Device:C`, no polarity constraint). Required dielectric, voltage rating, DC-bias derating, and ESR are design requirements for Ticket 13 MPN selection.

| Refs (qty) | Status | Rail (pin 1 / pin 2) | Target pin group | Value | Min rating / dielectric / ESR requirement | Footprint | Layout / placement note |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `C2` (1) | **Modified** (`1u → 2.2u`) | `VIN` / `GND` | `U3.4` (`SVIN`) | `2.2u` | ≥16 V X5R/X7R (≥1 µF effective at 5 V DC bias; low ESR) | `C_0603_1608Metric` | Immediately adjacent to `U3.4` `SVIN` and `U3.3` `SGND` (`DS20006275B` Table 3-1/5-1). |
| `C3`–`C6` (4) | Retained | `VIN` / `GND` | `U3.10,15,26,31` (`PVIN1–4`) | `4.7u` | ≥16 V X5R/X7R (verify ≥5 V bias derating in Ticket 13; low ESR) | `C_0603_1608Metric` | One per `PVINx` directly to its paired `PGNDx` loop. |
| `C7` (1) | Retained | `VIN` / `GND` | `U3.20` (`LVIN`) | `4.7u` | ≥16 V X5R/X7R (≥2.2 µF min effective at 5 V) | `C_0603_1608Metric` | Close to `U3.20` `LVIN` to ground plane. |
| `C8`–`C9` (2) | Retained | `VLOUT1`/`VLOUT2` / `GND` | `U3.19`/`U3.21` (LDO1/2) | `4.7u` | ≥10 V X5R/X7R (2.2–20 µF; 4.7 µF min for 300 mA) | `C_0603_1608Metric` | Close to `LOUT1`/`LOUT2`; low-ESR ceramic. |
| `C10`–`C13` (4) | Retained | `+3V3`, `+1V8_DDR`, `+1V25`, `+1V8_B4_UNUSED` / `GND` | Buck1–4 outputs (`L1`–`L4`) | `22u` | ≥10 V (6.3 V min for Buck2–4; ≥10 V preferred for Buck1 3.3 V bias derating), X5R, low ESR | `C_0603_1608Metric` | Close to each `Lx.2` and `PGNDx`; Buck4 (`C13`) may be DNP if unused. |
| `C43` (1) | Retained | `Net-(U3-~{STRT})` / `GND` | `U3.24` (`~{STRT}`) | `1u` | ≥16 V X7R/X5R (auto-start timing cap, `τ ≈ 40 ms`) | `C_0603_1608Metric` | Close to `U3.24` (`DS20006275B` §5.7). |
| `C44`–`C49` (6) | **Added** | `+1V25` / `GND` | `U1` `VDDCORE` (`D7, E9, H2, L12, P7, U3`) | `100nF` | ≥10 V X7R/X5R, low ESL/ESR | `C_0402_1005Metric` | One per ball on bottom/adjacent via field to `GNDCORE`. |
| `C50` (1) | **Added** | `+1V25` / `GND` | `U1.R5` (`VDDPLLA`) | `100nF` | ≥10 V X7R, low ESR (ripple ≤20 mVrms) | `C_0402_1005Metric` | Place directly adjacent to `R5`/`T5` (`GNDPLLA`); noise-sensitive. |
| `C51` (1) | **Added** | `+1V25` / `GND` | `U1.M7` (`VDDUTMIC`) | `100nF` | ≥10 V X7R | `C_0402_1005Metric` | Place next to `M7`/`R6` (`GNDUTMIC`). |
| `C52` (1) | **Added** | `+1V25` / `GND` | `U1.R7` (`VDDHSIC`) | `100nF` | ≥10 V X7R | `C_0402_1005Metric` | Place next to `R7`/`R6` (`GNDUTMIC`). |
| `C53` (1) | **Added** | `+1V25` / `GND` | `U1` `VDDCORE` domain bulk | `10uF` | ≥10 V X5R, low ESR (ripple ≤15 mVrms) | `C_0603_1608Metric` | Near `U1` core cluster (`DS60001476E` T69-1). |
| `C54`–`C60` (7) | **Added** | `+1V8_DDR` / `GND` | `U1` `VDDIODDR` (`E8, E11, G12, H10, J8, L10, L14`) | `100nF` | ≥10 V X7R, low ESL/ESR | `C_0402_1005Metric` | One per ball to `GNDIODDR`. |
| `C61`–`C68` (8) | **Added** | `+1V8_DDR` / `GND` | `U1` `DDRM_VDD` (`A16, B16, C16, D16, E15, G17, J17, L16`) | `100nF` | ≥10 V X7R, low ESL/ESR | `C_0402_1005Metric` | One per ball to `DDRM_VSS`. |
| `C69` (1) | **Added** | `+1V8_DDR` / `GND` | `U1.E16` (`DDRM_VDDL`) | `100nF` | ≥10 V X7R | `C_0402_1005Metric` | Place next to `E16`/`E17` (`DDRM_VSSDL`). |
| `C70`–`C75` (6) | **Added** | `+1V8_DDR` / `GND` | `U1` `DDRM_VDDQ` [alias `DDRM_VDDLQ`] (`F15, G15, H15, J15, K15, L15`) | `100nF` | ≥10 V X7R | `C_0402_1005Metric` | One per ball to `DDRM_VSSQ`. |
| `C76`–`C77` (2) | **Added** | `+1V8_DDR` / `GND` | `U1` `VDDIODDR` / `DDRM_VDD/Q` bulk | `10uF` | ≥10 V X5R, low ESR | `C_0603_1608Metric` | Place near `VDDIODDR` and DDR2 ball array (`DS60001476E` T69-1). |
| `C78`–`C79` (2) | **Added** | `+3V3` / `GND` | `U1` `VDDIOP0` (`D4, F3`) | `100nF` | ≥10 V X7R | `C_0402_1005Metric` | One per ball to `GNDIOP0` (`E3, F2`). |
| `C80`–`C81` (2) | **Added** | `+3V3` / `GND` | `U1` `VDDIOP1` (`N12, P12`) | `100nF` | ≥10 V X7R | `C_0402_1005Metric` | One per ball to `GNDIOP1` (`M12, P11`). |
| `C82` (1) | **Added** | `+3V3` / `GND` | `U1.D9` (`VDDIOP2`) | `100nF` | ≥10 V X7R | `C_0402_1005Metric` | Close to `D9`/`D6` (`GNDIOP2`). |
| `C83` (1) | **Added** | `+3V3` / `GND` | `U1.H3` (`VDDISC`) | `100nF` | ≥10 V X7R | `C_0402_1005Metric` | Close to `H3`/`H5` (`GNDISC`). |
| `C84` (1) | **Added** | `+3V3` / `GND` | `U1.N8` (`VDDSDMMC`) | `100nF` | ≥10 V X7R | `C_0402_1005Metric` | Close to `N8`/`R8` (`GNDSDMMC`). |
| `C85` (1) | **Added** | `+3V3` / `GND` | `U1.P6` (`VDDUTMII`) | `100nF` | ≥10 V X7R | `C_0402_1005Metric` | Close to `P6`/`M6` (`GNDUTMII`). |
| `C86` (1) | **Added** | `+3V3` / `GND` | `U1.N6` (`VDDOSC`) | `100nF` | ≥10 V X7R (ripple ≤30 mVrms) | `C_0402_1005Metric` | Close to `N6`/`P5` (`GNDOSC`); noise-sensitive. |
| `C87` (1) | **Added** | `+3V3` / `GND` | `U1.M4` (`VDDAUDIOPLL`) | `100nF` | ≥10 V X7R | `C_0402_1005Metric` | Close to `M4`/`T4` (`GNDAUDIOPLL`). |
| `C88`–`C89` (2) | **Added** | `+3V3` / `GND` | `U1` `VDDANA` (`J5, K4`) | `100nF` | ≥10 V X7R | `C_0402_1005Metric` | One per ball to `GNDANA` (`J6, M1`). |
| `C90` (1) | **Added** | `+3V3` / `GND` | `U1.U5` (`VDDBU`) | `100nF` | ≥10 V X7R (ripple ≤30 mVrms) | `C_0402_1005Metric` | Close to `U5`/`U4` (`GNDBU`). |
| `C91` (1) | **Added** | `+3V3` / `GND` | `U1` `+3V3` periphery bulk | `10uF` | ≥10 V X5R, low ESR | `C_0603_1608Metric` | Near `U1` 3.3 V supply entry. |
| `R29`–`R30` (2) | **Added** | `+1V8_DDR`→`DDR_VREF`→`GND` | `U1.F11/J10` (`DDR_VREF`) | `2.2k 1%` | 1% matched pair, low TCR (`DS60001476E` Fig. 35-3) | `R_0603_1608Metric` | Sets `DDR_VREF = VDDIODDR/2 = 0.90 V` (`~0.41 mA`). |
| `C92` (1) | **Added** | `+1V8_DDR` / `DDR_VREF` | `DDR_VREF` upper tracking | `100nF` | ≥10 V X7R | `C_0402_1005Metric` | Tracks `+1V8_DDR` variations (`DS60001476E` Fig. 35-3). |
| `C93`–`C94` (2) | **Added** | `DDR_VREF` / `GND` | `U1.F11` & `U1.J10` (`DDR_VREF`) | `100nF` | ≥10 V X7R | `C_0402_1005Metric` | One close to divider/`F11`, one close to `J10`. |
| `R31` (1) | **Added** | `Net-(U1B-ODT)` / `GND` | `U1.D17` (`ODT`) | `0R` | Jumper strap (MPDDRC ODT unsupported, §36.1) | `R_0603_1608Metric` | Close to `U1.D17` (`DS60001476E` Fig. 35-3). |
| `C95` (1) | **Added** | `+3V3` / `GND` | `U1.L9` (`ADVREF`) | `100nF` | ≥10 V X7R (`ADVREF` tied to `+3V3`/`VDDANA`) | `C_0402_1005Metric` | Close to `U1.L9`/`GNDANA` (`DS60001476E` T69-7). |

Total `U1` local decoupling: **44 powered supply balls → 44 × `100nF` + 4 × `10uF` bulk**. `VDDFUSE` (`U1.N13`) remains read-only through `R5` (`100R`) to `GND`. Existing peripheral capacitors (`C14`–`C42`) on `GPIO_USB`/`Network`/`Interfaces` were retained unchanged.

**MCP16502AA soft-start capacitance check (`DS20006275B` §5.6 Eq. 5-1, p. 77)**

Using `SSR=00` (`f_sw = 2 MHz`, `16 cycles/step`), `r ≈ 1`, `I_LIM_HS min = 1.2 A / typ = 1.8 A`:

| Channel | Nominal `C_total` | `I_C,ss` | `C_total_max` (`I_LIM=1.2 A, I_OUT=0`) | `C_total_max` (`I_LIM=1.8 A, I_OUT=1.0 A`) | Assessment |
| --- | --- | --- | --- | --- | --- |
| Buck1 (`+3V3`, 6.25 V/ms) | **35.10 µF** direct (**45.32 µF** incl. `+3V3A`) | 219 mA (283 mA) | 192 µF | 128 µF | **PASS**; margin is tight only if simultaneous start-up load ≥0.90 A at `I_LIM_HS min = 1.2 A` (`C_total_max = 48.0 µF` at 0.90 A; verify in Ticket 13/17). |
| Buck2 (`+1V8_DDR`, 3.125 V/ms) | **44.30 µF** | 138 mA | 384 µF | 256 µF | **PASS** (large margin; `64 µF` even at 1.0 A & `I_LIM_HS min`). |
| Buck3 (`+1V25`, 3.125 V/ms) | **32.90 µF** | 103 mA | 384 µF | 256 µF | **PASS** (large margin). |
| Buck4 (`+1V8_B4_UNUSED`) | **22.00 µF** | 69 mA | 384 µF | — | **PASS** (disabled by default). |

**Netlist & ERC delta (Ticket 05 → Ticket 06)**

- **Components**: `90 → 145` (`+55`: `C44`–`C95` [52], `R29`–`R31` [3]; `C2` updated `1u → 2.2u`).
- **Nets**: `242 → 241` (−1). Removed `Net-(U1B-DDR_VREF-PadF11)`, `unconnected-(U1B-ADVREF-PadL9)`, `unconnected-(U1B-ODT-PadD17)`; added `/MPU/DDR_VREF` (7 nodes) and `Net-(U1B-ODT)` (2 nodes). Updated `+1V25` (12→22), `+1V8_DDR` (25→51), `+3V3` (49→65), `GND` (153→206).
- **Protected reference signals**: All 28 `docs/agents/verification.md` signals (`SD_*`, `WIFI_*`, `BT_*`, `ETH_*`, `I2C_*`, `+3V3A`, `+5V`) remain identical to `e3b2f2f`.
- **ERC**: `133 → 127` (−6 errors: removed `pin_not_connected` and `pin_not_driven` for `DDR_VREF`, `ADVREF`, and `ODT`). 0 new errors, 0 `unconnected_wire_endpoint` added, 0 duplicate UUIDs across all 6 sheets.

**Independent audit**

- Audited read-only by a lower-cost subagent (`research`, Gemini Flash): **PASS**, zero genuine electrical defects or scope violations.

**Deferred items & handoffs**

- **Ticket 07 (boot)**: `XIN`/`XOUT`, `XIN32`/`XOUT32`, `WKUP`, `TST`, `JTAGSEL`, and `J3` microSD local decoupling.
- **Ticket 08 (USB)**: `U1.T6` (`VBG` 5.62 kΩ 1% bias to `GNDUTMII`) and upstream `VIN` eFuse/inrush/bulk-cap decision.
- **Ticket 09 (radio)**: `U2` ATWILC3000 local decoupling.
- **Ticket 12/13 (ERC/BOM)**: exact MLCC MPNs/voltage/DC-bias curves/ESR, `R5` empty `Footprint` field inherited from `e3b2f2f`, and Buck1 worst-case start-up load budget (flag if `I_OUT ≥ 0.90 A` during soft start).
- **Ticket 17 (bench)**: measure `VDDCORE` (≤15 mVrms), `VDDPLLA` (≤20 mVrms), `VDDOSC`/`VDDBU` (≤30 mVrms) ripple and slopes (confirm optional RLC/bead filtering on `VDDOSC`/`VDDPLLA` is unnecessary or add in a rev B).

## Comments

- 2026-12-29 · Claimed ticket 06 to complete `U1` supply decoupling (`C44`–`C91`), `DDR_VREF` divider (`R29`/`R30`/`C92`–`C94`), `ODT` strap (`R31`), `ADVREF` (`C95`) on `MPU.kicad_sch`, and upgrade `C2` (`SVIN`) to `2.2u` on `POWER.kicad_sch`.
- 2026-12-29 · Resolved ticket 06 after KiCad 10.0.8 export verification (90 → 145 components, 242 → 241 nets, 133 → 127 ERC findings, 0 library/footprint issues), high-res visual PDF review, and independent Flash audit (PASS). Ready for ticket 07.

[Return to the map](../map.md)
