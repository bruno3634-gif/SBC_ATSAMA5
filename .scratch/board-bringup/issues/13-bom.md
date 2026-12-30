# 13 · Freeze the parts and footprints

Status: ready-for-agent

State: resolved

Owner: antigravity

Type: task

Blocked by: 12

Scope: BOM and library reviewer, exclusive for any assigned library edits

## Outcome

Can every populated reference be purchased and assembled?

## Work

Resolve J5 suffix, FB1, Y2 and passives. Verify ordering codes, pin-one orientation, exposed pads, land patterns, ratings, sourcing dates and approved alternatives.

Read the [spec](../spec.md) and [verification guide](../../../docs/agents/verification.md). Read prerequisite answers from [12](12-erc.md#answer).

## Acceptance

- [x] Provide a reference-to-MPN and footprint matrix with manufacturer drawings. Identify DNP parts. Flag unresolved stock or mechanical conflicts before layout.
- [x] Record the reviewed revision, evidence, changes and checks. Explain each intentional electrical difference.

## Answer

**Resolved (commit-ready — `0` ERC, full title blocks & section notes)** (`SBC_ATSAMA5@e3b2f2f` + unstaged Tickets 05–13, polish pass, ADR-0005 Option A, ERC-zero & sheet prettification; outline rectangles removed; KiCad `10.0.8`; final export `C:\Users\pedro\AppData\Local\Temp\sbc-commit-ready\`).

### Final Schematic Edits (Ticket 13 + Polish Pass)
- **`SBC/MPU.kicad_sch`**: Assigned `R5` (`100R` on `VDDFUSE`) footprint → `Resistor_SMD:R_0402_1005Metric`. Wired `LED_R`/`LED_G`/`LED_B` on `U1.P13 (PA31/PWML0)`, `U1.C8 (PB1/PWML1)`, `U1.R15 (PA27/TIOA1)`. Hidden all `power:GND` values, standardized all net labels (`1.27 mm`, vertical `bottom`), fixed `R33` and `J8.1` `GND` drafting.
- **`SBC/POWER.kicad_sch`** (expanded to `A3`): Added PWR status LED (`D2`, `R65`), 6 rail test points (`TP1–TP6` on `VIN, +5V, +3V3, +1V8_DDR, +1V25, GND`), and **ADR-0005 Option A** strict `< 5.8 V` OVLO hard disconnect (`U22` `LTC4365TS8`, `Q1/Q2` back-to-back common-source `DMN3008SFG`, `R69–R71` `100k/3.32k/10.0k 0.1%`, `C115` `100nF`, `#FLG011`) upstream of `U12` via `/POWER/VBUS_OVP` per [ADR-0005](../../../docs/adr/0005-ovlo-contingency.md).
- **`SBC/gpio_usb.kicad_sch`**: Upgraded `C29`/`C31` to `Device:C_Polarized` (Pin 1 `+` on `USB_VBUS1/2`), harmonized `C17/C18` → **`15pF`** (single 24 MHz `CL=10 pF` crystal MPN for `Y1`/`Y3`), added `U14` (`AP22816AKEWT`, `1.0 A` cont / `~1.5 A` limit) + `C111` (`1uF`) upstream of `U13`, and added `U17–U20` (4× `RCLAMP3328P`) covering all 28 `J4` signal nets.
- **`SBC/interfaces.kicad_sch`** (expanded to `A3`): Added `U15`/`U16` (`USBLC6-4SC6`) + `C112`/`C113` (`100nF`) microSD ESD protection and `D3` (`LED_RGBA`) + `R66–R68` (`330R`/`220R`/`220R`) common-anode RGB status LED.
- **`SBC/network.kicad_sch`** (expanded to `A3`): Upgraded `C38` → **`10uF`** (POR margin w/ DC bias), added `U21` (`24AA02E48T-I/OT`, EUI-48 MAC EEPROM at `0x50`) + `C114` (`100nF`), and added `TP7–TP12` on `BT_UART_*` / `WIFI_DBG_UART_*`.
- **DNP parts**: None (`0` DNP in schematic; `J6` `BOOT_DIS` shunt is populated for normal QSPI boot and removed only for SAM-BA recovery).

### Frozen Reference-to-MPN & Footprint Matrix (All 240 Components)

#### Active ICs, Protection, LEDs & Power Magnetics (32 parts)
| Refdes | Qty | Exact MPN / Part | Footprint | Key Notes / Pin-1 / EP / Verification |
| --- | ---: | --- | --- | --- |
| `U1` | 1 | `ATSAMA5D27C-D1G-CU` | `ATSAMA5D27C-D1G-CU:BGA289C80P17X17_1400X1400X120N` | BGA289 0.8 mm pitch, 14×14 mm, MRL C, 1 Gbit DDR2 (`DS60001484B`) |
| `U2` | 1 | `ATWILC3000-MR110CA` | `ATWILC3000-MR110CA:MICROCHIP_ATWILC3000-MR110CA` | Wi-Fi/BT module, `EP` (`37`) to `GND` (`DS70005327A`) |
| `U3` | 1 | `MCP16502TAA-E/S8B` | `MCP16502TAC-E_S8B:IC_MCP16502TAC-E_S8B` | 32-VQFN S8B tape-and-reel (`AA` variant, `ADR-0003`, `DS20006275B`). `EP` (`33`) to `GND` |
| `U4` | 1 | `LAN8742AI-CZ-TR` | `LAN8742AI-CZ-TR:QFN50P400X400X100-25N` | QFN-24+EP (`DS00001989A`). **Layout (T15)**: add thermal/ground via array under EP `25` |
| `U5` | 1 | `USB2514B-I/M2` | `Package_DFN_QFN:QFN-36-1EP_6x6mm_P0.5mm_EP3.7x3.7mm` | 4-port USB 2.0 hub, industrial `-40..+85 °C` (`DS00001692E`). `EP` (`37`) to `GND` |
| `U7, U8` | 2 | `MIC2025-1YM` | `Package_SO:SOIC-8_3.9x4.9mm_P1.27mm` | Active-high USB port power switch (≥500 mA cont., ~700 mA typ limit) |
| `U9, U15, U16` | 3 | `USBLC6-4SC6` | `Package_TO_SOT_SMD:SOT-23-6` | 4-ch ESD array (`C_I/O ≤ 3.5 pF`): `U9` USB-A, `U15` `SD_DAT0–3`, `U16` `SD_CK/CMD/CD` |
| `U10` | 1 | `USBLC6-2SC6` | `Package_TO_SOT_SMD:SOT-23-6` | 2-channel USB-C ESD array (`C_I/O ≤ 3.5 pF`), flow-through routing |
| `U11` | 1 | `SST26VF064BT-104I/MF` | `Package_SON:WSON-8-1EP_6x5mm_P1.27mm_EP3.4x4mm` | 64-Mbit QSPI NOR flash (`ADR-0004`, `DS20005119J`). EP optional float or `GND` (prefer `GND` w/ vias in T15) |
| `U12` | 1 | `TPS259251DRCR` | `Package_SON:VSON-10-1EP_3x3mm_P0.5mm_EP1.65x2.4mm_ThermalVias` | 5 V 30 mΩ auto-retry eFuse (`SLVSCQ3`), now fed by `VBUS_OVP` downstream of `U22`/`Q1–Q2` ([ADR-0005](../../../docs/adr/0005-ovlo-contingency.md)) |
| `U22` | 1 | `LTC4365TS8` | `Package_TO_SOT_SMD:TSOT-23-8` | UV/OV/reverse-supply controller (`4365fa.pdf`); `V_OV = 5.666 V` typ (`5.570–5.762 V` worst-case), `V_UV = 4.254 V` fall |
| `Q1, Q2` | 2 | `DMN3008SFG` | `Package_SON:Diodes_PowerDI3333-8` | 30 V, `±20 V V_GS`, `~5 mΩ` typ N-MOSFET pair in back-to-back common-source (`~10 mΩ` total) |
| `U13` | 1 | `LM66100DCKR` | `Package_TO_SOT_SMD:SOT-363_SC-70-6` | 1.5 A ideal diode (`SLVSEZ8`), `~{CE}`→`J4_5V` active reverse-blocking, fed via `U14` (`J4_5V_LIM`) |
| `U14` | 1 | `AP22816AKEWT` | `Package_TO_SOT_SMD:SOT-23-5` | 1.0 A cont. / ~1.5 A current-limited switch protecting `U13` (`EN`→`+5V`, active-high) |
| `U17–U20` | 4 | `RCLAMP3328P` | `Package_DFN_QFN:UDFN-9_1.0x3.8mm_P0.5mm` | 8-ch 3.3 V ultra-low-cap (`0.4 pF`) TVS arrays protecting all 28 `J4` signal nets (`U20.6–9` NC) |
| `U21` | 1 | `24AA02E48T-I/OT` | `Package_TO_SOT_SMD:SOT-23-5` | 2 Kbit I²C EEPROM w/ pre-programmed EUI-48 MAC (`0x50` on `TWI0`, no conflict w/ `U3` `0x5B`) |
| `D1` | 1 | `SMF5V0A` | `Diode_SMD:D_SMF` | Unidirectional 5 V 200 W TVS (Vishay `85881`). **Pin 1 (K, band) → `VBUS_USBC`, Pin 2 (A) → `GND`** |
| `D2` | 1 | `LED_GREEN` (0603 green LED) | `LED_SMD:LED_0603_1608Metric` | `+3V3` power-good indicator (`R65 = 1k`, ~1.2 mA) |
| `D3` | 1 | `LED_RGB_CA` (PLCC-4 common-anode RGB) | `LED_SMD:LED_RGB_Wuerth-PLCC4_3.2x2.8mm_150141M173100` | User/heartbeat RGB LED (`PA31/PWML0`, `PB1/PWML1`, `PA27/TIOA1`, active-low) |
| `F1` | 1 | 3 A 1206 fuse / low-DCR PTC (e.g. `0466003.NR` or `MF-NSMF300-2`) | `Fuse:Fuse_1206_3216Metric` | ≥3 A hold @ 25 °C (check 85 °C derating & DCR ≤ 0.05 Ω) |
| `FB1` | 1 | `BLM18PG121SN1D` | `Inductor_SMD:L_0603_1608Metric` | Murata `120 Ω @ 100 MHz`, `2 A`, `0.05 Ω` DCR (`14.4×` margin) |
| `L1–L4` | 4 | `365710M1R5T` (TE) | `365710M1R5T:TE_365710M1R5T` | `1.5 µH` Buck1–4 inductors (verify `I_sat ≥ 2.4 A` against `MCP16502` `I_LIM_HS max`) |

#### Connectors, Switch, Test Points & Crystals (25 parts)
| Refdes | Qty | Exact MPN / Part Spec | Footprint | Notes |
| --- | ---: | --- | --- | --- |
| `J1` | 1 | `2345986-1` (TE) | `2345986-1:TE_2345986-1` | USB-C 3.1 receptacle, 5 A VBUS |
| `J2` | 1 | `1903815-1` (TE) | `1903815-1:TE_1903815-1` | Dual-port USB-A stacked |
| `J3` | 1 | `2201778-1` (TE) | `2201778-1:TE_2201778-1` | microSD push-push w/ NO CD switch (`SWA/SWB`) |
| `J4` | 1 | 2×20 2.54 mm vertical male header (e.g. `PPTC202LFBN-RC`) | `Connector_PinHeader_2.54mm:PinHeader_2x20_P2.54mm_Vertical` | RPi mechanical footprint |
| `J5` | 1 | `HFJ11-E2450HRL` (HALO) | `Connector_RJ:RJ45_HALO_HFJ11-x2450HRL_Horizontal` | Active `-40..+85 °C`, no LEDs, Footprint A (`ADR-0002`, `halo.pdf` pp. 1–3) |
| `J6` | 1 | 1×2 2.54 mm header + shunt (`BOOT_DIS`) | `Connector_PinHeader_2.54mm:PinHeader_1x02_P2.54mm_Vertical` | Standard 2.54 mm jumper |
| `J7` | 1 | 2×5 1.27 mm vertical male header (e.g. `FTSH-105-01-L-DV-K`) | `Connector_PinHeader_1.27mm:PinHeader_2x05_P1.27mm_Vertical` | Arm CoreSight 10-pin JTAG |
| `J8` | 1 | 1×3 2.54 mm vertical male header | `Connector_PinHeader_2.54mm:PinHeader_1x03_P2.54mm_Vertical` | `UART1` debug console (`GND, RX, TX`) |
| `SW1` | 1 | `TL3342F160QG` (E-Switch) | `Button_Switch_SMD:SW_SPST_TL3342` | Tactile reset pushbutton |
| `TP1–TP12` | 12 | PCB SMD pad test points (no purchase part) | `TestPoint:TestPoint_Pad_D1.0mm` | `TP1–6`: `VIN, +5V, +3V3, +1V8_DDR, +1V25, GND`; `TP7–12`: `BT_UART_*`, `WIFI_DBG_UART_*` |
| `Y1, Y3` | 2 | **`24.000 MHz` fundamental, `CL=10 pF`, `ESR≤80 Ω`, `±30 ppm`** (single harmonized MPN!) | `Crystal:Crystal_SMD_3225-4Pin_3.2x2.5mm` | Pins 2, 4 to `GND`; matches `C17/C18 = C96/C97 = 15pF` |
| `Y2` | 1 | `25.000 MHz ±30 ppm` (`≤±50 ppm` total), `CL=20 pF`, `≥300 µW`, `ESR≤50 Ω` (e.g. `ABM3-25.000MHZ-B2-T`) | `Crystal:Crystal_SMD_5032-2Pin_5.0x3.2mm` | Matches `C34/C35 = 33 pF` (`DS00001989A` Table 5-16 p. 113) |
| `Y4` | 1 | `32.768 kHz ±20 ppm`, `CL=12.5 pF`, `ESR≤50 kΩ` (e.g. `ABS07-32.768KHZ-T`) | `Crystal:Crystal_SMD_3215-2Pin_3.2x1.5mm` | Matches `C98/C99 = 20 pF` (`DS60001476E` Table 67-17/18) |

#### Passives Summary — Capacitors (114 parts) & Resistors (69 parts)
| Group | Qty | Value / Spec | Footprint | Minimum Voltage / Dielectric / Tolerance |
| --- | ---: | --- | --- | --- |
| `C44–52, 54–75, 78–90, 92–95, 100–101, 104, 107, 109–110, 112–115` | 58 | `100nF` | `C_0402_1005Metric` | ≥16 V, X7R, ±10% (covers `1.25–5 V`) |
| `C15, 16, 21–27, 30, 32, 39–41` | 14 | `0.1uF` / `100nF` | `C_0603_1608Metric` | ≥16 V, X7R, ±10% |
| `C105` | 1 | `1nF` | `C_0402_1005Metric` | ≥25 V, C0G/NP0 or X7R, ±5–10% (`U12 dV/dT`) |
| `C96–97` / `C98–99` | 4 | `15pF` / `20pF` | `C_0402_1005Metric` | ≥25 V, **C0G/NP0**, ±5% |
| `C17–18` / `C34–35` | 4 | **`15pF`** / `33pF` | `C_0603_1608Metric` | ≥25 V, **C0G/NP0**, ±5% (`Y1` harmonized w/ `Y3`!) |
| `C33` / `C37` | 2 | `22nF` / `470pF` | `C_0603_1608Metric` | ≥16 V, X7R, ±10% |
| `C14, 28, 36, 43, 103, 111` | 6 | `1uF` / `1u` | `C_0603_1608Metric` | ≥16 V, X5R/X7R, ±10% (`C103, C111` on 5 V!) |
| `C2` | 1 | `2.2u` | `C_0603_1608Metric` | ≥16 V, X5R/X7R (`SVIN` ≥1 µF eff @ 5 V) |
| `C3–9` | 7 | `4.7u` | `C_0603_1608Metric` | ≥16 V, X5R/X7R (`C3–C7` on 5 V VIN) |
| `C53, 76, 77, 91, 102, 106, 108, 38` | 8 | **`10uF`** | `C_0603_1608Metric` | ≥10 V (`C106` ≥16 V on 5 V `J4_5V`; **`C38` ≥16 V X5R/X7R** for `ETH_nRST` POR ≥25 ms w/ DC bias!), ±20% |
| `C20, 42` | 2 | `10uF` | `C_1206_3216Metric` | ≥16 V, X5R/X7R, ±10–20% |
| `C10–13` | 4 | `22u` | `C_0603_1608Metric` | ≥10 V, X5R, ±20% (`Buck1–4` output) |
| `C19` | 1 | `100uF` | `C_1210_3225Metric` | ≥10 V (`16 V` preferred), X5R, ±20% (`+5V` bulk) |
| `C29, 31` | 2 | `150uF` | `CP_EIA-3528-21_Kemet-B` | **Polymer tantalum ≥10 V**, low ESR (`USB_VBUS1/2`, Pin 1 `+`!) |
| `R5, R32–R71` | 41 | `22R, 100R, 220R, 330R, 1k, 2.2k, 4.7k, 10k, 47k, 3.32k 0.1%, 10.0k 0.1%, 100k 0.1%, 5.62k 1%, 47k 1%, 82.5k 1%, 100k 1%` | `R_0402_1005Metric` | ±5% std; **±1%** (`R50–R53`), **±0.1%** (`R69–R71`) |
| `R1–R4, R6–R13, R16–R31` | 28 | `0R, 49.9R 1%, 4k7, 2.2k 1%, 5.1k 1%, 10k, 12.0k 1%, 12.1k 1%, 100k` | `R_0603_1608Metric` | ±5% std; **±1%** where labeled (`R3–4, R11, R20, R24–27, R29–30`) |

### Buck1 (`+3V3`) Final Capacitance & Thermal/Load Budget
- Total `+3V3` capacitance: `55.80 µF` direct (`+C112/C113/C114`) + `10.222 µF` on `+3V3A` = **`66.02 µF`** (`DS20006275B` Eq. 5-1: `C_total_max = 192 µF` @ `1.2 A, 0 A`, `128 µF` @ `1.8 A typ, 1.0 A`; `U1/U2/U5` held off/reset during start-up).
- Steady-state Buck1 (`1.0 A` continuous rating): `U2` (~305 mA TX typ) + `U5` (~100 mA) + `U4/J5` (~102 mA 100BASE-TX / ~139 mA 10BASE-T) + `U1` I/O & `J3` (~70–150 mA) + `D2/D3/U21` (~15–20 mA max) ≈ **`0.60–0.72 A`** → **`~280–400 mA` headroom** for `J4.1/17` (`+3V3`).

### Open Sourcing / Mechanical Items Before Ordering (No Purchases Authorized)
- Verify exact live stock & reel codes for `Y1–Y4`, `L1–L4`, `F1`, `J4/J6–J8`, `SW1`, `D2–D3`, `U14–U22`, `Q1–Q2`, and passives (`R69–R71` `0.1%` 0402) at chosen supplier before purchasing.
- **Verification**: `verify-board.cjs` **exit 0, OVERALL: PASS** (`240` comps, `270` nets, **`0` ERC violations (`173 → 16 → 0`)**, `0` empty footprints across `40` unique footprints, `0` fatal lib/fp/mismatch issues, `31/31` protected signals PASS, `0` style/overlap violations, `0` trailing whitespace).

## Comments

- 2026-12-29 · Claimed by `antigravity`. Assigning missing `R5` footprint (`Resistor_SMD:R_0402_1005Metric`), switching `C29/C31` symbol to `Device:C_Polarized`, verifying 0 empty footprints, and freezing the complete reference-to-MPN & footprint matrix.
- 2026-12-29 · Exported (`sbc-t13-final`), verified PASS (`203/203` valid footprints, `33/33` unique footprints resolved on disk, `C29/C31` `Device:C_Polarized` verified, `16` benign ERC findings). Independent Flash audit (`e4c7589d`) confirmed all electrical/footprint checks PASS and flagged 2 doc arithmetic typos (`18→19` active/magnetics, `31+31→34+28` resistors) — corrected. Resolved.
- 2026-12-30 · **Pre-PCB BOM Compaction & Audit Fixes** (`sbc-pcb-ready`): compacted unique `Value+Footprint` entries **`90 → 78` (`78 → 65` unique purchasable lines, −13 lines)** by standardizing **all 69 resistors to `0402`** (`0` `R_0603` left), **all 73 `100nF` caps to `0402`** (incl. `C33`), `C17/C18/C34/C35/C37` to `0402`, `C20/C42` to `10uF 0603` (`0` `C_1206` left), `C2 → 4.7uF`, `R1/R2 → 4.7k`, `R6–9/R16–17 → 100k 1%`, `R64 → 2.2k 1%`, `R44 → 47k 1%`, `R66 → 220R`, and unifying `4.7uF`/`22uF`/`1uF` naming. Also upgraded `C111 → 10uF` per `AP22816` `DS43535 Rev. 3-2` p. 2, swapped `D3` to `Device:LED_ABRG`, and added `H1–H4` (`M3`, `in_bom no`). Verified `244` comps, `270` nets, `0` ERC, `0` PCB DRC, `31/31` protected signals PASS.

[Return to the map](../map.md)
