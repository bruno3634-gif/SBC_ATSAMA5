# 08 · Validate USB power and data

Status: ready-for-agent

State: resolved

Owner: antigravity

Type: task

Blocked by: 07

Scope: Exclusive POWER, MPU, Interfaces and GPIO_USB writer

## Outcome

Validate device operation and both host paths under ADR-0001.

## Work

Trace CC and data orientation, input protection, hub upstream and downstream pairs, disabled ports, port switches, overcurrent feedback and backfeed risks.

Read the [spec](../spec.md) and [verification guide](../../../docs/agents/verification.md). Read prerequisite answers from [07](07-boot.md#answer).

## Acceptance

- [x] Record connector-to-controller pin paths, worst-case current budget and protection checks for each port. Verify unrelated nets remain unchanged.
- [x] Record the reviewed revision, evidence, changes and checks. Explain each intentional electrical difference.

## Answer

**Resolved** (`SBC_ATSAMA5@e3b2f2f` + unstaged Tickets 05–08; KiCad `10.0.8`; final export `C:\Users\pedro\AppData\Local\Temp\sbc-t08-final-ef7aa839-7403-400e-a4ed-b019fc6f5543\`).

### Connector-to-Controller Paths & Protection (ADR-0001)
- **USB-C Device / Power Input (`J1`, TE `2345986-1`)**:
  - `J1.A4, A9, B4, B9` (`VBUS`) → `VBUS_USBC` → `D1` (`SMF5V0A`, `Diode_SMD:D_SMF`, **Pin 1 K → `VBUS_USBC`, Pin 2 A → `GND`**) + `C103` (`1uF` 0603) + `C104` (`100nF` 0402) (**`1.1 µF ≤ 10 µF` USB-C max** `C_RPB`) + `U10.5` (`USBLC6-2SC6`) → **`U12` (`TPS259251DRCR` eFuse)** (`VIN` 3/4/5) → `OUT` (6/7/8) → **`VIN`** (`U3` PMIC & `F1`).
  - `U12` config (`SLVSCQ3`): `EN/UVLO` `R51=100k 1%` / `R52=47k 1%` (`V_UV = 4.38 V`); `ILIM` `R53=82.5k 1%` (`I_OL ≈ 3.18 A ±15%`); `dV/dT` `C105=1nF` (`T_dVdT ≈ 5.0 ms` inrush control).
  - `CC1/CC2`: `J1.A5` → `R4` (`5.1k 1%`), `J1.B5` → `R3` (`5.1k 1%`) to `GND` (default 5 V sink).
  - Data: `J1.A6/B6` → `USB_DP` → `U10.1/6` → `U1.U10` (`HHSDPA`); `J1.A7/B7` → `USB_DM` → `U10.3/4` → `U1.T10` (`HHSDMA`).
  - **`U1.T6` (`VBG`)**: `R50` = **`5.62k 1%`** (`R_0402_1005Metric`) to `GND` (`DS60001476E` §69.3 p. 2599, §69.10 p. 2604, Fig. 41-2 p. 1139). Unused HSIC `U1.T12` / `U1.U12` marked `no_connect`.
  - **`UDPHS` `VBUS_DET` omission**: Documented intentional omission because `ADR-0001` makes `J1` the sole power input (`VIN` always present when powered), avoiding `17.9 ms` back-power into an unpowered 3.3 V PIO during `C43` `~{STRT}` delay.
- **USB2514B Hub (`U5`, `USB2514B-I/M2`)**:
  - Upstream: `U1.U11/T11` (`HHSDPB/MB`) ↔ `U5.31/30` (`USBDP/DM_UP`); `R11` (`12.0k 1%`), `Y1` (`24 MHz`, `C17/C18` `22pF`), `CFG_SEL/NON_REM = 00` (`R6–R9` `100k`), `R10`/`C14` (`RESET_N`), `VBUS_DET` → `+3V3`.
  - Downstream Ports 3–4 disabled (`R12/13/18/19` `10k` PU to `+3V3`; `PRTPWR3/4`, `OCS_N3/4` `no_connect`).
  - Trimmed all 6 dangling wire stubs on `U5` (`unconnected_wire_endpoint` `6 → 0`).
- **USB-A Host Ports 1–2 (`J2`, TE `1903815-1`)**:
  - Power: `VIN` → `F1` (**upgraded `1.5A → 3A`**) → `+5V` → `U7`/`U8` (`MIC2025-1YM`, active-high `EN`, `OCS_N1/2` `100k` PU `R16/R17`) → `USB_VBUS1/2` (`J2.5/1`), with **`C29/C31` upgraded `100uF → 150uF`** (`CP_EIA-3528-21_Kemet-B`, ≤150 µF/port, Pad 1 `+` to `USB_VBUS1/2`, Pad 2 `-` to `GND`).
  - Data & ESD: `U5.1/2` ↔ `U9.3/1` ↔ `J2.6/7`; `U5.3/4` ↔ `U9.6/4` ↔ `J2.2/3`; added **`C107` (`100nF`)** at `U9.5` (`+5V`).
- **`J4.2/4` (`+5V` Expansion Header Backfeed Isolation)**:
  - Added **`U13` (`LM66100DCK`, SC-70-6, 1.5 A ideal diode)** from `+5V` (`U13.1`) to **`/GPIO_USB/J4_5V`** (`U13.6`, `C106` `10uF`) feeding `J4.2/4`, with **`U13.3` (`~{CE}`) tied to `J4_5V` (`VOUT`)** per TI `SLVSEZ8` for active reverse-current blocking!
- **Worst-Case 5 V Current Budget**:
  - System (`U3` PMIC at ~85–90% eff): `~0.85–1.20 A` on `VIN` + `2 × 500 mA` USB-A (`1.00 A` nom / `~1.4 A` limit) = **`~1.85–2.20 A` nominal (~2.6 A peak)** before `J4_5V` (**requires 3 A USB-C source**; `J4_5V` limited by `LM66100DCK` **`1.5 A` continuous max**).

### Verification & Independent Audit
- Command: `kicad-cli` (`10.0.8`) + `verify-board.cjs --before ...sbc-t07-final4... --after ...sbc-t08-final... --allow-series SD_CK=/MPU/SD_CK_SRC:R32` (**exit 0, OVERALL: PASS**).
- Components: `177 → 189 (+12)`; Nets: `243 → 251 (+8)`; ERC: **`98 → 88 (−10)`** (`unconnected_wire_endpoint` `6 → 0`, `pin_not_connected` `68 → 65`, `pin_not_driven` `5 → 4`, `0` new errors).
- Fatal checks: `lib_symbol_issues: 0`, `footprint_link_issues: 0`, `lib_symbol_mismatch: 0`. Protected signals: **`31 PASS, 0 FAIL`**. Markdown whitespace: 0 issues across 31 files.
- **Independent Flash audit (`0917c63a`)**: Caught two critical defects in the draft — `D1` (`SMF5V0A`) reverse polarity (Pin 1 K was on `GND`) and `U13.3` (`~{CE}`) tied to `GND` instead of `VOUT` (`J4_5V`) — both fixed, re-exported (`sbc-t08-final`), verified in `board.net` (`D1.1=VBUS_USBC`, `D1.2=GND`, `U13.3/6=J4_5V`), and visually verified clean on high-res PDF pages 3 (`POWER`) and 6 (`GPIO_USB`).

### Open Flags Carried to Tickets 11 & 13
- **`U12` `OVC` clamp vs `U3` Abs Max**: `TPS259251` clamps overvoltage to `6.1 V typ / 6.75 V max` (`5.5 V min`) whereas `MCP16502` Abs Max is `6.0 V` — evaluate OVLO disconnect eFuse (e.g., `NCP349MNAE` / `TPS2596` family) in **Ticket 13** if >5.5 V USB-C fault tolerance is required.
- **`U13` `1.5 A` max rating**: `J4_5V` HAT load must stay `≤ 1.5 A` (no internal current limit on `LM66100DCK`; document in **Ticket 11** & **13**).
- **`C29/C31` symbol polarity**: Use `Device:C_Polarized` symbol in **Ticket 12/13** to match polarized `CP_EIA-3528-21_Kemet-B` footprint.

## Comments

- 2026-12-29 · Claimed by `antigravity`. Implementing `VBG` bias (`R50`), `HHSDPDATC/MSTRC` `no_connect`, USB-C input protection (`D1` `SMF5V0A`, `U12` `TPS259251DRCR`, `1.1 µF` on `VBUS_USBC`), `U13` (`LM66100DCK`) `J4_5V` backfeed isolation, `F1` → `3A`, `C29/C31` → `150uF`, `U9` `C107` decoupling, and trimming 6 dangling `U5` wire stubs.
- 2026-12-29 · Independent Flash audit caught reversed `D1` (`SMF5V0A`) polarity and `U13.3` (`~{CE}`) tied to `GND` instead of `J4_5V` (`VOUT`). Fixed both, re-exported (`sbc-t08-final`), verified PASS (`88` ERC, `0` dangling wires). Resolved.

[Return to the map](../map.md)
