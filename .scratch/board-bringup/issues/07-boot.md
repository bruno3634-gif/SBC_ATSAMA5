# 07 · Verify the microSD boot path

Status: ready-for-agent

State: resolved

Owner: antigravity

Type: task

Blocked by: 06

Scope: Exclusive MPU and Interfaces writer

## Outcome

Can U1 reach a documented microSD boot configuration?

## Work

Check oscillator, RTC, reset timing, boot selection, debug access, SDMMC0 pin mux, pull-ups, card supply and detect behavior. Record the expected boot mode.

Read the [spec](../spec.md) and [verification guide](../../../docs/agents/verification.md). Read prerequisite answers from [06](06-decoupling.md#answer).

## Acceptance

- [x] Deliver a cited boot checklist and pin table for the six SD signals, required resets and clocks. Verify electrical paths and identify tests that require hardware.
- [x] Record the reviewed revision, evidence, changes and checks. Explain each intentional electrical difference.

## Answer

**Resolved** (`SBC_ATSAMA5@e3b2f2f` + unstaged Tickets 05–07; KiCad `10.0.8`; final export `C:\Users\pedro\AppData\Local\Temp\sbc-t07-final4-bbfa9ea1-75a2-4649-833e-e76847a861d6\`).

### Expected Boot Mode & ROM Search Order
- `ATSAMA5D27C-D1G-CU` is **MRL C** (`DS60001484B` rev. 11/2018, Table 5-1 p. 11, Table 10-1 p. 51). Default unfused Boot Configuration Word (BCW) is `0x0000_0000` (`DS60001476E` rev. 09/2020, §17.5.1–17.5.4 pp. 137–142).
- MRL C ROM search order (`DS60001476E` Fig. 17-4 p. 144): `SDMMC_1` (`PA18–22, PA27–30`) → **`SDMMC_0` (`J3`, `PA0–PA5 + PA13 CD`)** → (if `EXT_MEM_BOOT_ENABLE = 1`: `NFC` → `SPI_0` → `SPI_1` → `QSPI_0` → **`QSPI_1` `U11` on `IOSET2`**) → **SAM-BA Monitor** (USB HS CDC `03EB:6124` + `UART1 IOSET1` `PD2/PD3` at 115200 8N1).
- Default boot loads FAT12/16/32 `boot.bin` (≤64 KB, `§17.5.6.2` p. 147) from **`J3` (`SDMMC0`)**. To boot from on-board **`U11` (`SST26VF064BT-104I/MF`)** per [ADR-0004](../../../docs/adr/0004-qspi-flash.md), set `BCW`: `EXT_MEM_BOOT_ENABLE = 1`, `QSPI_1[1:0] = 01` (`QSPI1_IOSET2`, e.g., via `BUREG0–3` or fuses). Removing the shunt on `J6` (`BOOT_DIS`) holds `U11.~{CS}` high via `R34` for SAM-BA recovery without a microSD card.

### Cited Pin Table — SDMMC0, QSPI1, Clocks, Reset, Debug & Console

| Subsystem | `U1` Ball / PIO (`DS60001484B` Table 6-2) | Net | Connected Endpoints | Notes & Citation |
| --- | --- | --- | --- | --- |
| `SDMMC0_CK` | `U13` (`PA0`, Func A, IOSET1) | `/MPU/SD_CK_SRC` → `SD_CK` | `R32` (`22R`) → `J3.5` (`CLK`) | Intentional series damping (`DS60001476E` §69.12 p. 2605); **no PU** on clock |
| `SDMMC0_CMD` | `N7` (`PA1`, Func A, IOSET1) | `SD_CMD` | `J3.3` (`CMD`), `R45` (`10k` PU to `+3V3`) | Shared `VDDSDMMC` (`+3V3`, fixed 3.3 V) |
| `SDMMC0_DAT0` | `U14` (`PA2`, Func A, IOSET1) | `SD_DAT0` | `J3.7` (`DAT0`), `R46` (`10k` PU to `+3V3`) | |
| `SDMMC0_DAT1` | `T13` (`PA3`, Func A, IOSET1) | `SD_DAT1` | `J3.8` (`DAT1`), `R47` (`10k` PU to `+3V3`) | |
| `SDMMC0_DAT2` | `U15` (`PA4`, Func A, IOSET1) | `SD_DAT2` | `J3.1` (`DAT2`), `R48` (`10k` PU to `+3V3`) | |
| `SDMMC0_DAT3` | `U16` (`PA5`, Func A, IOSET1) | `SD_DAT3` | `J3.2` (`CD/DAT3`), `R49` (`10k` PU to `+3V3`) | |
| `SDMMC0_CD` | `P16` (`PA13`, Func A, IOSET1) | `SD_CD` | `J3.10` (`SWB`), `R44` (`47k` PU to `+3V3`); `J3.9` (`SWA`) → `GND` | **Required for ROM SD boot** (`DS60001476E` §17.5.7.3 p. 151); NO switch closes to GND on insert |
| `J3` supply | — | `+3V3` / `GND` | `J3.4`, `C101` (`100nF`), `C102` (`10uF`) | Local decoupling handed off from Ticket 06 |
| `QSPI1_SCK` | `A10` (`PB5`, IOSET2) | `/MPU/QSPI1_SCK` → `Net-(U11-SCK)` | `R33` (`22R`) → `U11.6` (`SCK`) | [ADR-0004](../../../docs/adr/0004-qspi-flash.md), `DS20005119J` |
| `QSPI1_CS` | `A9` (`PB6`, IOSET2) | `/MPU/QSPI1_CS` → `/MPU/QSPI1_CS_FLASH` | `J6` (`BOOT_DIS`) → `U11.1` (`~{CS}`), `R34` (`10k` PU) | Mandatory PU (`DS60001476E` §17.5.7.6.2 p. 157) |
| `QSPI1_IO0–3` | `D5, E5, C6, A8` (`PB7–10`) | `/MPU/QSPI1_IO0–3` | `U11.5, 2, 3, 7`; `R35/R36` (`10k` PU on `IO2/IO3`) | `DS60001476E` §69.12.6 p. 2607; `C100` (`100nF`) on `U11.8` (`+3V3`) |
| Main Osc | `U9` (`XIN`), `U8` (`XOUT`) | `/MPU/MPU_XIN`, `/MPU/MPU_XOUT` | `Y3` (`24MHz`, `CL=10pF`, `ESR<=80R`), `C96/C97` (`15pF`) | USB HS & SAM-BA USB (`DS60001476E` §17.6.4.1 p. 166, §20.3.5 `FREQ=10`, Table 67-13/14) |
| Slow Osc | `U2` (`XIN32`), `U1` (`XOUT32`) | `/MPU/MPU_XIN32`, `/MPU/MPU_XOUT32` | `Y4` (`32.768kHz`, `CL=12.5pF`), `C98/C99` (`20pF`) | Required for `WIFI_RTC_CLK` (`PCK1`) `±500 ppm` (`DS70005327A` §6.1 p. 27, `DS60001476E` Table 67-17/18) |
| `NRST` / `SHDN` | `T7` / `T2` (`VDDBU`) | `MPU_nRST` / `PMIC_PWRHLD` | `U3.2` + `R28` (`10k` PU) + `J7.10` + `SW1` (to `GND`) / `U3.8` | `tRSTPU ≥ 1 ms` met by `RSTDLY=16 ms` (`DS60001484B` Table 8-1 p. 42) |
| `TST` / `JTAGSEL` / `WKUP` | `R4`, `R3`, `R2` (`VDDBU`) | `/MPU/MPU_TST`, `MPU_JTAGSEL`, `MPU_WKUP` | `R37` (`10k`), `R38` (`1k`), `R39` (`10k`) PD to `GND` | Normal/EmbeddedICE/no-battery (`DS60001476E` §16.6, Table 69-3/4/5 pp. 2600–2601) |
| `RXD` (BU) | `N2` (`VDDBU`) | `unconnected` (`no_connect`) | — | Keep `SFRBU_RXLPPUCR.RXDPUCTRL=0` (internal PU enabled) |
| `JTAG_IOSET1` | `K5` (`PD14` `TCK`), `K8` (`PD15` `TDI`), `L1` (`PD16` `TDO`), `K1` (`PD17` `TMS`), `J7` (`PD18` `NTRST`) | `/MPU/JTAG_*` | `J7` (`CORTEX_DEBUG_10P`: 1=`+3V3`, 2=`TMS`, 3/5/9=`GND`, 4=`TCK`, 6=`TDO`, 7=KEY NC, 8=`TDI`, 10=`MPU_nRST`); `R40–R43` (`10k` PU on `TMS/TCK/TDI/NTRST`) | `DS60001484B` Table 6-2 p. 31, `DS60001476E` Table 69-3 p. 2600 |
| `UART1_IOSET1` | `D8` (`PD2` `URXD1`), `J1` (`PD3` `UTXD1`) | `HDR_GPIO14`, `/MPU/DBGU_TXD` | `J8` (`DBGU_UART1`: 1=`GND`, 2=`HDR_GPIO14`, 3=`DBGU_TXD`) | Default ROM SAM-BA UART (`DS60001476E` Table 17-5 p. 162); `J4.8` shares `HDR_GPIO14` (carried to Ticket 11) |

### Intentional Electrical Differences vs Ticket 06
- Added `R32` (`22R`) in series on `SD_CK` (`U1.U13` ↔ `/MPU/SD_CK_SRC` ↔ `R32` ↔ `SD_CK` ↔ `J3.5`).
- Added `U11` (`SST26VF064BT-104I/MF`) on `QSPI1_IOSET2`, `J6` (`BOOT_DIS`), `J7` (`CORTEX_DEBUG_10P`), `J8` (`DBGU_UART1`), `SW1`, `Y3` (`24 MHz`), `Y4` (`32.768 kHz`), `C96–C102`, `R32–R49`.
- **Buck1 (`+3V3`) capacitance delta (`DS20006275B` Eq. 5-1)**: `+10.20 µF` (`C100 0.1 µF + C101 0.1 µF + C102 10 µF`) → `45.30 µF` direct / `55.52 µF` incl. `+3V3A`. `C_total_max` is `192 µF` at `I_LIM_HS min = 1.2 A, I_OUT = 0` (`174.5 µF` at `2.2 MHz`), `128 µF` at `1.8 A typ, 1.0 A`. At the `1.2 A` min corner, simultaneous start-up load `I_OUT` must remain `≤ 0.85 A` (`≤ 0.82 A` at `2.2 MHz`).

### Verification & Audit Evidence
- Command: `C:\Program Files\KiCad\10.0\bin\kicad-cli.exe` (`10.0.8`) netlist/ERC/PDF export + `node C:\Users\pedro\AppData\Local\Temp\sbc-tools\verify-board.cjs --before ...sbc-t06-final... --after ...sbc-t07-final4... --allow-series SD_CK=/MPU/SD_CK_SRC:R32` (**exit 0, OVERALL: PASS**).
- Components: `145 → 177 (+32)`; Nets: `241 → 243 (+2)`; ERC: **`127 → 98 (−29)`** (`pin_not_connected` `91 → 68`, `pin_not_driven` `11 → 5`, `power_pin_not_driven` `12 → 12`, `multiple_net_names` `7 → 7`, `unconnected_wire_endpoint` `6 → 6`; **0 new errors**).
- Fatal checks: `lib_symbol_issues: 0`, `footprint_link_issues: 0`, `lib_symbol_mismatch: 0`.
- Protected signals: **`31 PASS, 0 FAIL`** (`SD_CK` verified via series `R32`).
- Sheet root UUIDs: all 6 unique. Markdown trailing whitespace: 0 across 31 files. `git diff --check`: clean.
- Visual review: high-res PDF pages 2 (`/MPU/`) and 5 (`/Interfaces/`) inspected; overlaps fixed (`R32`/`SD_CK_SRC`, `J8` `DBGU_TXD`, `U11`/`C100`, `Y3`/`Y4`).
- **Independent Flash audit (`d334ae61`)**: Caught scrambled `JTAG_IOSET1` (`PD14–PD17`) labels on `U1A` and recommended `Table 69-3` pull-up on `TCK` (`R41`) plus `R32`/`J8` visual polish. All four were fixed, re-exported (`sbc-t07-final4`), visually re-checked, and verified clean in `verify-board.cjs`.

### Hardware Tests Required (Ticket 17)
- Verify `Y3` (`24 MHz`) and `Y4` (`32.768 kHz`) startup time, frequency accuracy, and swing (`tSTART ≤ 6 ms` / `≤ 1200 ms`).
- Confirm `SDMMC_1` (`ATWILC3000` on `U2`) falls through cleanly to `SDMMC_0` (`J3`) during ROM boot without stalling.
- Verify cold boot from FAT32 `boot.bin` on `J3`, `SD_CD` detection (`PA13` low on insert), `J6` `BOOT_DIS` SAM-BA fallback over USB HS (`03EB:6124`) and `J8` (`UART1`), and JTAG attachment via `J7`.
- Confirm `U11` (`SST26VF064BT-104I/MF`) SFDP probe and quad read/write in U-Boot/Linux before setting `BCW` for QSPI boot.
- Verify Buck1 start-up waveform with `+55.52 µF` total `+3V3` capacitance.

### Follow-ups Carried Forward
- `J4.8` (`HDR_GPIO14`) shares `U1.D8` (`PD2`/`URXD1`) with `J8.2` (`DBGU_UART1`); `J4.10` (`HDR_GPIO15`) is wired to `PD1` instead of `PD3`; `I2C_SDA`/`SCL` and `SPI1` bugs also flagged for **Ticket 11**.
- Exact MPNs/ratings for `Y3`, `Y4`, `SW1`, `J6–J8`, and `U11` exposed pad tie decision carried to **Ticket 13/15**.

## Comments

- 2026-12-29 · Claimed by `antigravity`. Incorporates owner direction to populate the Microchip QSPI NOR flash (`SST26VF064BT-104I/MF`) on `QSPI1_IOSET2` (`PB5–PB10`) per [ADR-0004](../../../docs/adr/0004-qspi-flash.md).
- 2026-12-29 · Independent Flash audit caught scrambled `JTAG_IOSET1` (`PD14–PD17`) labels on `U1A` (`K5=TCK, K8=TDI, L1=TDO, K1=TMS`) plus `R32`/`J8` visual overlaps; fixed labels, flipped `R41` (`TCK`) to `+3V3` pull-up per `DS60001476E` Table 69-3, polished layout, re-exported (`sbc-t07-final4`), and verified PASS. Resolved.

[Return to the map](../map.md)
