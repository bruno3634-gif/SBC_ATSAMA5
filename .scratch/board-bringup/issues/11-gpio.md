# 11 · Audit the expansion header

Status: ready-for-agent

State: resolved

Owner: antigravity

Type: task

Blocked by: 08, 09

Scope: Exclusive GPIO_USB and MPU writer

## Outcome

Confirm the 40-pin header has no unsafe or conflicting assignments.

## Work

Map J4 to U1 and supplies. Check mux collisions, I²C pull-ups, reserved pins, startup levels and current limits. Treat mechanical compatibility and HAT compatibility separately.

Read the [spec](../spec.md) and [verification guide](../../../docs/agents/verification.md). Read prerequisite answers from [08](08-usb.md#answer), [09](09-radio.md#answer).

## Acceptance

- [x] Deliver a numbered header table with direction, rail and constraints. Document any affected firmware configuration and verify no PIO receives 5 V.
- [x] Record the reviewed revision, evidence, changes and checks. Explain each intentional electrical difference.

## Answer

**Resolved** (`SBC_ATSAMA5@e3b2f2f` + unstaged Tickets 05–11; KiCad `10.0.8`; final export `C:\Users\pedro\AppData\Local\Temp\sbc-t11-final-b24a5dfe-7f16-4f8c-bc2f-41dbc583c757\`).

### Approved Hardware Corrections Applied on `SBC/MPU.kicad_sch` (`DS60001484B` Table 6-2 pp. 29–33)
1. **I²C (`TWI0` IOSET4)**: `I2C_SDA` (`J4.3`, `R2.2`, `U3.5`) moved `U1.L2 (PD20)` → **`U1.P1 (PD21, TWD0)`**; `I2C_SCL` (`J4.5`, `R1.2`, `U3.6`) moved `U1.P1 (PD21)` → **`U1.L6 (PD22, TWCK0)`**; `U1.L2 (PD20)` freed.
2. **UART1 (`IOSET1`)**: `HDR_GPIO14` (`J4.8`, `J8.3`) moved `U1.D8 (PD2)` → **`U1.J1 (PD3, UTXD1)`**; `HDR_GPIO15` (`J4.10`, `J8.2`) moved `U1.C9 (PD1)` → **`U1.D8 (PD2, URXD1)`**; `U1.C9 (PD1)` freed. Merged obsolete `/MPU/DBGU_TXD` into `HDR_GPIO14`.
3. **SPI1 (`IOSET3`)**: Remapped 1-pin-shifted block onto `PD25–PD29`: `HDR_GPIO11` (`J4.23`, `SCLK`) → **`U1.L5 (PD25)`**, `HDR_GPIO10` (`J4.19`, `MOSI`) → **`U1.R1 (PD26)`**, `HDR_GPIO9` (`J4.21`, `MISO`) → **`U1.L7 (PD27)`**, `HDR_GPIO8` (`J4.24`, `CE0_N`) → **`U1.L3 (PD28)`**, `HDR_GPIO7` (`J4.26`, `CE1_N`) → **`U1.M2 (PD29)`**; `U1.L4 (PD24)` freed.

### Numbered 40-Pin Header Table (`J4`, `PinHeader_2x20_P2.54mm_Vertical`)
All 28 `J4` PIOs reset to `PIO, I, PU, ST` (`3.3 V`, non-5 V-tolerant, Abs Max `4.0 V`, `DS60001476E` Table 67-1/67-2).

| Pin | Net | `U1` Ball / Rail | PIO / Mux | Bank | Constraint / Status |
| ---: | --- | --- | --- | --- | --- |
| 1, 17 | `+3V3` | `U3.9` Buck1 | Power | `+3V3` | Shared 1 A rail (`~300–450 mA` headroom) |
| 2, 4 | `/GPIO_USB/J4_5V` | `U13.6` (`LM66100DCK`) | Power | `5 V` | Reverse-blocking isolated; **`1.5 A` max** (`U13`, no internal current limit) |
| 6, 9, 14, 20, 25, 30, 34, 39 | `GND` | `GND` | Ground | — | OK |
| 3 | `I2C_SDA` | `U1.P1` (+`U3.5`, `R2.2`) | `PD21` `TWD0(IO4)` | `VDDANA` | **FIXED** (`4.7k` PU; shared w/ PMIC `0x5B` — caution w/ HATs) |
| 5 | `I2C_SCL` | `U1.L6` (+`U3.6`, `R1.2`) | `PD22` `TWCK0(IO4)` | `VDDANA` | **FIXED** (`4.7k` PU; shared w/ PMIC `0x5B`) |
| 7 | `HDR_GPIO4` | `U1.N10` | `PC0` | `VDDIOP1` | GPIO OK (no `GPCLK0`) |
| 8 | `HDR_GPIO14` | `U1.J1` (+`J8.3`) | `PD3` `UTXD1(IO1)` | `VDDANA` | **FIXED** — single-use contention w/ `J8.3` |
| 10 | `HDR_GPIO15` | `U1.D8` (+`J8.2`) | `PD2` `URXD1(IO1)` | `VDDIOP2` | **FIXED** — ROM SAM-BA RX; single-use contention w/ `J8.2` |
| 11 | `HDR_GPIO17` | `U1.N11` | `PC1` | `VDDIOP1` | GPIO OK |
| 12 | `HDR_GPIO18` | `U1.R13` | `PA30` `PWMH0` | `VDDIOP1` | DT: keep `sdmmc1` `non-removable;` (Func E = `SDMMC1_CD`) |
| 13, 15, 16, 18, 22 | `HDR_GPIO27/22/23/24/25` | `U1.N9,M10,N15,M16,L11` | `PC2–PC6` | `VDDIOP1` | GPIO OK |
| 19 | `HDR_GPIO10` | `U1.R1` | `PD26` `SPI1_MOSI(IO3)` | `VDDANA` | **FIXED** (no `FLEXCOM2` on J4 — collides w/ BT UART) |
| 21 | `HDR_GPIO9` | `U1.L7` | `PD27` `SPI1_MISO(IO3)` | `VDDANA` | **FIXED** (do not enable `JTAG_IOSET3`) |
| 23 | `HDR_GPIO11` | `U1.L5` | `PD25` `SPI1_SPCK(IO3)` | `VDDANA` | **FIXED** |
| 24 | `HDR_GPIO8` | `U1.L3` | `PD28` `SPI1_NPCS0(IO3)` | `VDDANA` | **FIXED** |
| 26 | `HDR_GPIO7` | `U1.M2` | `PD29` `SPI1_NPCS1(IO3)` | `VDDANA` | **FIXED** |
| 27, 28 | `HDR_GPIO0/1` | `U1.M15, M13` | `PC7, PC8` | `VDDIOP1` | Mechanical only; **not** RPi HAT ID EEPROM I²C0 |
| 29, 31, 32 | `HDR_GPIO5/6/12` | `U1.B2, G4, A2` | `PC9–PC11` | `VDDISC` | GPIO OK (`PC11` has no PWM; no `GMAC` IOSET1) |
| 33 | `HDR_GPIO13` | `U1.F5` | `PB0` `PWMH1` | `VDDIOP0` | GPIO / PWM1 OK |
| 35, 36, 37, 38, 40 | `HDR_GPIO19/16/26/20/21` | `U1.A1,B1,G5,G2,G6` | `PC12–PC16` | `VDDISC` | GPIO OK (no `GMAC` IOSET1; SSC0 pin order differs from RPi PCM) |

### Safety, HAT Compatibility & Audit
- **5 V isolation verified**: **Zero** `U1` balls touch any 5 V rail (`VBUS_USBC`, `VIN`, `+5V`, `/GPIO_USB/J4_5V`, `USB_VBUS1/2`).
- **Mechanical vs HAT compatibility**: Mechanically 2×20 2.54 mm RPi-style with working hardware `TWI0` (I²C), `UART1`, and `SPI1`. **Not** full RPi HAT compliant (no dedicated HAT ID EEPROM `I2C0` on pins 27/28, `I2C` shared with PMIC `U3`, `4.7k` vs `1.8k` PU, `J4_5V` limited to `1.5 A`).
- `verify-board.cjs` (with updated `I2C_SDA`/`I2C_SCL` protected endpoints): **exit 0, OVERALL: PASS** (`203` comps, `252` nets, `89` ERC [`+1` expected `pin_not_connected` from `PD1/PD20/PD24` freed vs `PD22/PD29` connected], `0` fatal issues, `31/31` protected signals PASS).
- **Independent Flash audit (`1d196aaf`)**: **PASS (5/5)**.

## Comments

- 2026-12-29 · Claimed by `antigravity`. Fixing the three critical `J4` pin-mux defects on `SBC/MPU.kicad_sch`: `I2C` (`TWI0` IOSET4 `PD21/PD22`), `UART1` (`IOSET1` `PD3/PD2` aligned with `J8`), and `SPI1` (`IOSET3` `PD25–PD29`).
- 2026-12-29 · Exported (`sbc-t11-final`), verified PASS (`203` comps, `252` nets, `89` ERC), independent Flash audit **PASS (5/5)**. Resolved.

[Return to the map](../map.md)
