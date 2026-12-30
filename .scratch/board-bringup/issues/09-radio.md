# 09 · Verify radio timing and UART direction

Status: ready-for-agent

State: resolved

Owner: antigravity

Type: task

Blocked by: 07

Scope: Exclusive Network and MPU writer

## Outcome

Validate SDIO, Bluetooth and Wi-Fi debug interfaces at U2.

## Work

Verify the exact SiP pin table, direction, reset defaults, configuration strap, clock frequency and firmware assignments. Cross-check PC27/B10 PCK1, FLEXCOM2 and PB26/27.

Read the [spec](../spec.md) and [verification guide](../../../docs/agents/verification.md). Read prerequisite answers from [07](07-boot.md#answer).

## Acceptance

- [x] Record module pin, host ball, mux, direction, power bank and reset state per signal. Prove TX/RX and RTS/CTS crossover and attach the checked net delta.
- [x] Record the reviewed revision, evidence, changes and checks. Explain each intentional electrical difference.

## Answer

**Resolved** (`SBC_ATSAMA5@e3b2f2f` + unstaged Tickets 05–09; KiCad `10.0.8`; final export `C:\Users\pedro\AppData\Local\Temp\sbc-t09-final-6a3704e8-913d-4bf1-9784-6162d8242171\`).

### Key Pin, Mux, Crossover & Power Bank Verification (`U2` `ATWILC3000-MR110CA`)
All `U1` balls cited from `DS60001484B` rev. 11/2018 Table 6-2 (pp. 13–30); `U2` from `DS70005327A` rev. B (pp. 8–11, 24–27, 39). All connected `U1` PIOs reset to `PIO, I, PU, ST` (`40–130 kΩ` PU, `DS60001476E` Table 67-2 p. 2518).

| `U2` Pad / Signal | Net | `U1` Ball / PIO / Mux | Dir (`U2`→`U1`) | Bank | Changes / Notes |
| --- | --- | --- | --- | --- | --- |
| `J19` `CHIP_EN` | `WIFI_CHIP_EN` | `T14` (`PA23`, GPIO) | In ← Out | `VDDIOP1` (`+3V3`) | Added **`R54` `4.7k` PD** to `GND` (`≤0.395 V < V_IL 0.65 V`, enforces `tC ≥ 5 ms`, Table 5-2 p. 25) |
| `J7` `~{RESETN}` | `WIFI_nRST` | `R16` (`PA25`, GPIO) | In ← Out | `VDDIOP1` (`+3V3`) | Added **`R55` `4.7k` PD** to `GND` (`≤0.395 V < V_IL 0.65 V`) |
| `J18` `VBAT` / `J12` `VDDIO` | `+3V3` | — | Power | `+3V3` | Added **`C108` `10uF`**, **`C109` `100nF`**, **`C110` `100nF`** (`281 mA` TX bursts) |
| `J2` `SDIO/SPI_CFG` | `GND` | — | Strap | — | SDIO mode enabled |
| `J20` `RTC_CLK` | `WIFI_RTC_CLK` | `B10` (`PC27`, Func C `PCK1`) | In ← Out | `VDDIOP2` (`+3V3`) | Backed by `Y4` (`32.768 kHz`) from Ticket 07 (`±500 ppm` met) |
| `J22` `SD_CLK` | `WIFI_SDIO_CLK` | `T17` (`PA22`, Func E `SDMMC1_CK`) | In ← Out | `VDDIOP1` (`+3V3`) | **No pull-up** |
| `J23–J27` `CMD, D0–D3` | `WIFI_SDIO_CMD/D0–3` | `R14,T16,T15,P9,P10` (`PA28,18–21`, Func E) | I/O ↔ I/O | `VDDIOP1` (`+3V3`) | Added **`R56–R60` `10k` PU** to `+3V3` (§10.9 p. 39) |
| `J33` `IRQN` | `WIFI_IRQN` | `R17` (`PA24`, GPIO) | Out → In | `VDDIOP1` (`+3V3`) | Added **`R61` `10k` PU** to `+3V3` |
| `J8` `BT_TXD` | `BT_UART_TXD` | `R11` (`PA7`, Func E `FLEXCOM2_IO1` `RXD`) | Out → In | `VDDSDMMC` (`+3V3`) | **CROSSED PASS** (fixed 3.3 V shared bank w/ `J3`) |
| `J9` `BT_RXD` | `BT_UART_RXD` | `U17` (`PA6`, Func E `FLEXCOM2_IO0` `TXD`) | In ← Out | `VDDSDMMC` (`+3V3`) | **CROSSED PASS** |
| `J10` `BT_RTS` | `BT_UART_RTS` | `P8` (`PA9`, Func E `FLEXCOM2_IO3` `CTS`) | Out → In | `VDDSDMMC` (`+3V3`) | **CROSSED PASS** (I2C def until BT FW enables HWFC) |
| `J11` `BT_CTS` | `BT_UART_CTS` | `R10` (`PA10`, Func E `FLEXCOM2_IO4` `RTS`) | In ← Out | `VDDSDMMC` (`+3V3`) | **CROSSED PASS** |
| `J16` `UART_TXD` | `WIFI_DBG_UART_TXD` | `G3` (`PB26`, Func C `URXD0`) | Out → In | `VDDIOP0` (`+3V3`) | **CROSSED PASS** |
| `J17` `UART_RXD` | `WIFI_DBG_UART_RXD` | `F4` (`PB27`, Func C `UTXD0`) | In ← Out | `VDDIOP0` (`+3V3`) | **CROSSED PASS** |

### Buck1 Soft-Start Delta & Firmware Notes
- `+3V3` capacitance increased `+10.20 µF` (`C108 10u + C109 0.1u + C110 0.1u`) → `55.50 µF` direct / **`65.72 µF` incl. `+3V3A`** (`DS20006275B` Eq. 5-1: `C_total_max = 192 µF` at `1.2 A, 0 A, 2.0 MHz`, `128 µF` at `1.8 A typ, 1.0 A`; `CHIP_EN` held low keeps `U2` start-up draw `~1.25 µA`).
- Firmware/DT notes: set `PA28` (`SDMMC1_CMD`) drive Med/High for 50 MHz SDIO; configure `sdmmc1` as `non-removable;` (keep `PA30`/`J4.12` off Func E); keep `VDDSDMMC` fixed at 3.3 V; keep `PCK1` enabled during Wi-Fi sleep; keep `U2` internal PUs disabled in sleep.

### Verification & Independent Audit
- `verify-board.cjs --before ...sbc-t08-final... --after ...sbc-t09-final... --allow-series SD_CK=/MPU/SD_CK_SRC:R32`: **exit 0, OVERALL: PASS**.
- Components: `189 → 200 (+11)`; Nets: `251 → 251 (+0)`; ERC: **`88 → 88 (0 new)`**; `0` fatal lib/fp issues; **`31/31` protected signals PASS**.
- **Independent Flash audit (`c392a686`)**: **PASS** (verified `< V_IL` worst-case `0.395 V`, all crossovers, `PCK1`/`Y4`, and Buck1 Eq. 5-1 margin).
- Visual polish for the 3 `U2` block labels kissing `C34/C35` `GND` is bundled directly into Ticket 10's `network.kicad_sch` edit. Voltage/dielectric/MPN specs for `C108–C110`/`R54–R61` carried to **Ticket 13**.

## Comments

- 2026-12-29 · Claimed by `antigravity`. Implementing `U2` power-up pull-downs (`R54/R55` `4.7k`), local decoupling (`C108` `10uF` + `C109/C110` `100nF`), and SDIO/IRQN pull-ups (`R56–R61` `10k`).
- 2026-12-29 · Exported (`sbc-t09-final`), verified PASS (`200` comps, `251` nets, `88` ERC), independent Flash audit **PASS**. Resolved.

[Return to the map](../map.md)
