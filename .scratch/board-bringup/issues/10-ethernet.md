# 10 · Validate the complete Ethernet path

Status: ready-for-agent

State: resolved

Owner: antigravity

Type: task

Blocked by: 07

Scope: Exclusive Network and Interfaces writer

## Outcome

Verify U1 through U4 to J5 under ADR-0002.

## Work

Review REFCLKO mode, reset straps, crystal load, RBIAS, supply filtering, MDI termination, center taps, shield and actual connector pads against manufacturer documents.

Read the [spec](../spec.md) and [verification guide](../../../docs/agents/verification.md). Read prerequisite answers from [07](07-boot.md#answer).

## Acceptance

- [x] Record pin mapping, computed crystal load, bead requirements and exact connector candidates. Verify four MDI pairs of endpoints and every support connection.
- [x] Record the reviewed revision, evidence, changes and checks. Explain each intentional electrical difference.

## Answer

**Resolved** (`SBC_ATSAMA5@e3b2f2f` + unstaged Tickets 05–10; KiCad `10.0.8`; export `C:\Users\pedro\AppData\Local\Temp\sbc-t10-final-ad0486f5-a37a-4e71-bdc6-b005a5a93540\`, plus final label polish re-exported cleanly in Ticket 11).

### Complete Ethernet Path Verification (`U1` → `U4` `LAN8742AI-CZ-TR` → `J5` `HFJ11-E2450HRL`)
- **GMAC RMII & MDIO (`U1` `DS60001484B` Table 6-2 pp. 20–22, Func F `IOSET3`, `VDDIOP0 = +3V3`)**:
  - `ETH_REF_CLK`: `U1.A6` (`PB14` `GTXCK` In) ← `U4.14` (`REFCLKO`, `50 MHz` Out, `nINTSEL=0` via `R23` `10k` PD).
  - `ETH_RMII_TXEN/TXD0/TXD1`: `U1.E4, A4, D3` (`PB15, PB20, PB21`) → `U4.16, 17, 18`.
  - `ETH_RMII_RXD0/RXD1/CRS_DV`: `U4.8, 7, 11` → `U1.A5, B4, B5` (`PB18, PB19, PB16`, `MODE[2:0] = 111b` all-capable auto-neg).
  - `ETH_RXER` (`PHYAD0`): `U4.10` ↔ `U1.C4` (`PB17`) + added **`R62` `4.7k` PD to `GND`** (`≤ 0.379 V < V_ILT min 0.64 V`, overriding `U1` `40 kΩ` min reset PU; locks `PHYAD0 = 0`, `DS00001989A` Table 2-1/5-7).
  - `ETH_MDC`: `U1.C3` (`PB22`) → `U4.13`. `ETH_MDIO`: `U1.B3` (`PB23`) ↔ `U4.12` + added **`R64` `2.2k` PU to `+3V3`** (IEEE 802.3 Clause 22).
  - `ETH_nRST`: `U1.E2` (`PB24`) → added **`R63` `220R`** → `/Network/ETH_nRST_PHY` (`U4.15`, `R21` `10k` PU, **`C38` upgraded `100nF → 4.7uF`**): `t_POR ≈ 26–28 ms` (`≥ 25 ms` `t_purstd` ideal; specify `≥16 V` low-derating part in Ticket 13), discharge surge capped at `15 mA`, `V_nRST_PHY ≤ 0.494 V < V_ILT min`.
- **Clock, Bias, Analog Supply & Filtering**:
  - `Y2` (`25.000 MHz ±30 ppm` / `≤±50 ppm` total, `CL = 20 pF`, `≥300 µW`, `ESR ≤ 50 Ω`, `DS00001989A` Table 5-16 p. 113): **`C34/C35` upgraded `18pF → 33pF`** (`16.5 pF` series + `1.5 pF` pin + `~2 pF` stray = `20.0 pF`; no `500 Ω` `R_S` required).
  - `R20` (`ETH_RBIAS`): labeled **`12.1k 1%`** (`DS00001989A` Table 2-6 p. 12).
  - `FB1`: replaced generic placeholder with **`BLM18PG121SN1D`** (`120 Ω @ 100 MHz, 2 A, 0.05 Ω DCR`, `14.4×` current margin over `139 mA` 10BASE-T typ, `~7 mV` drop).
- **MDI Differential Pairs & Active HALO Magjack (`ADR-0002`, `halo.pdf` pp. 1–3)**:
  - Upgraded **`J5`** from NRND `HFJ11-x2450ERL` (Footprint B) → active industrial **`HFJ11-E2450HRL`** (`-40..+85 °C`, no LEDs, `Connector_RJ:RJ45_HALO_HFJ11-x2450HRL_Horizontal`, Footprint A w/ pin 7 `NC`).
  - `ETH_TXP/TXN/RXP/RXN`: `U4.21, 20, 23, 22` ↔ `J5.1, 2, 3, 6` with **`R24–R27` labeled `49.9R 1%`** to `+3V3A`; `J5.4/5` (`TCT/RCT`) → `+3V3A` + `C33` (`22nF`); `J5.8` (internal `1000 pF/2 kV` Bob Smith return) & `J5.SH` → `GND`.

### Verification & Independent Audit
- `verify-board.cjs --allow-series SD_CK=/MPU/SD_CK_SRC:R32 --allow-series ETH_nRST=/Network/ETH_nRST_PHY:R63`: **exit 0, OVERALL: PASS**.
- Components: `200 → 203 (+3: R62–R64)`; Nets: `251 → 252 (+1: /Network/ETH_nRST_PHY)`; ERC: **`88 → 88 (0 new)`**; `0` fatal lib/fp issues; **`31/31` protected signals PASS**.
- **Independent Flash audit (`2883b9a4`)**: **PASS** (verified `PHYAD0`, `POR`, `C_L`, `FB1`, `MDIO`, `R20/R24–27`, and `J5` Footprint A pads). Cosmetic `PHY reset` / `U2 Power-Up PDs` label nudges already applied to `network.kicad_sch`.

### Follow-ups Carried to Tickets 13, 15 & 17
- **TX RMII timing (`REF_CLK Out` mode, Tickets 15/17)**: `U1` `EMAC21/22` max `16 ns` + `U4` `t_su = 7.5 ns` = `23.5 ns` worst-case corner (`-3.5 ns` vs `20 ns` period; RX has `+9 ns` setup / `+1 ns` hold). Keep `ETH_REF_CLK/TXD[1:0]/TXEN` short/matched, configure Med/High drive on `PB14–21`, and measure TX margins on bench (Ticket 17).
- **`C38` (`4.7uF`) DC-bias derating (Tickets 13/17)**: Specify `≥16 V / 25 V` low-derating cap in Ticket 13 and ensure firmware issues `≥25 ms` reset pulse on `PB24` during probe.
- **`U4` exposed pad (`pin 25 VSS`, Ticket 15)**: Add thermal/ground via array under QFN-25 EP.

## Comments

- 2026-12-29 · Claimed by `antigravity`. Implementing `R62` (`4.7k` `PHYAD0` PD), `C38` → `4.7uF` + `R63` (`220R` series on `ETH_nRST`), `C34/C35` → `33pF` (`Y2` `CL=20pF >=300uW`), `FB1` → `BLM18PG121SN1D`, `R64` (`2.2k` `ETH_MDIO` PU), `R20/R24–27` `1%`, `J5` → active `HFJ11-E2450HRL` (`ADR-0002`), plus shifting T09's 3 `U2` blocks down cleanly on `network.kicad_sch`.
- 2026-12-29 · Exported (`sbc-t10-final`), verified PASS (`203` comps, `252` nets, `88` ERC), independent Flash audit **PASS**. Cosmetic label nudges applied to `network.kicad_sch` (included in next export). Resolved.

[Return to the map](../map.md)
