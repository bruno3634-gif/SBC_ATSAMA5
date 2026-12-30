# ADR-0005 · USB-C 5 V Overvoltage Lockout (OVLO) Contingency Plan

- **Status:** Accepted & Implemented (Option A on `SBC/POWER.kicad_sch`)
- **Date:** 2026-12-29
- **Scope:** Schematic protection decision for `VBUS_USBC` → `VBUS_OVP` → `VIN` feeding `U12` (`TPS259251DRCR`) and `U3` (`MCP16502TAA-E/S8B`). Does **not** authorize PCB edits, purchasing, or fabrication.

## Context

`U12` (`TPS259251DRCR`, TI `SLVSCQ3`) provides 5 V eFuse current limiting (`3.18 A`), inrush `dV/dT` control (`C105 = 1 nF`), and an internal overvoltage clamp (`OVC`) rated at **`6.1 V typ / 6.75 V max`**. The downstream PMIC `U3` (`MCP16502TAA-E/S8B`, Microchip `DS20006275B`) specifies a **`6.0 V` Absolute Maximum** rating on `SVIN`/`PVIN1–4`/`LVIN`.

With compliant 5 V USB-C sources (≤ 5.5 V), `U12` and `D1` (`SMF5V0A`) operate normally with zero clamp events. However, if the board may encounter misbehaving fast-charge/PD wall adapters, hot-plug inductive overshoot, or bench faults between `5.5 V` and `6.75 V`, `U12`'s clamp alone can allow `VIN` to exceed `U3`'s `6.0 V` absolute maximum.

## Decision

**Option A implemented on `SBC/POWER.kicad_sch`** (user-approved 2026-12-29): place `U22` (`LTC4365TS8`, `TSOT-23-8`) driving dual back-to-back **common-source** `DMN3008SFG` N-MOSFETs (`Q1`, `Q2`, `Diodes_PowerDI3333-8`) upstream of `U12` (`TPS259251DRCR`) to hard-disconnect `VBUS_OVP` before `VIN` can approach `U3`'s `6.0 V` Absolute Maximum.

### Implemented Option A Circuit (`SBC/POWER.kicad_sch`, Analog Devices `4365fa.pdf`)
- **`U22`** (`LTC4365TS8`, `Package_TO_SOT_SMD:TSOT-23-8`): `1 (Vin)` → `VBUS_USBC`, `2 (UV)` → `R69/R70`, `3 (OV)` → `R70/R71`, `4 (GND)` → `GND`, `5 (~{SHDN})` → `VBUS_USBC`, `6 (~{FAULT})` → NC, `7 (Vout)` → `VBUS_OVP`, `8 (GATE)` → `Q1.4 & Q2.4`.
- **`Q1`, `Q2`** (`DMN3008SFG`, `Package_SON:Diodes_PowerDI3333-8`, `30 V`, `±20 V V_GS`, `~5 mΩ` typ each → `~10 mΩ` total / `~30 mV` drop @ `3 A`): back-to-back **common-source** (`Q1.5(D) = VBUS_USBC`, `Q1.1–3(S) = Q2.1–3(S)`, `Q2.5(D) = VBUS_OVP`, `Q1.4(G) = Q2.4(G) = U22.8`).
- **Precision 0.1% divider ladder** (`I_div ≈ 44.1 µA @ 5 V >> 10 nA` pin leakage):
  - `R69 = 100k 0.1%` (`VBUS_USBC → UV`), `R70 = 3.32k 0.1%` (`UV → OV`), `R71 = 10.0k 0.1%` (`OV → GND`).
  - **`V_OV` rising trip**: `0.500 × 113.32 / 10.0 =` **`5.666 V` typ** (`5.570 V min` > `5.50 V` USB-C max, **`5.762 V max` < `5.80 V`** < `6.00 V` `U3` Abs Max, incl. `±1.5%` IC + `±0.1%` R tolerance).
  - **`V_UV` falling / rising**: `0.500 × 113.32 / 13.32 =` **`4.254 V` fall / `4.466 V` rise** (`< 4.75 V`).
- **`VBUS_OVP` downstream rail**: feeds `U12.3/4/5 (VIN)` and `R51.1` (`100k 1%`), with `C115` (`100nF` 0402 X7R ≥16 V) bypass and `#FLG011` (`PWR_FLAG`). Upstream `VBUS_USBC` retains only `D1` (`SMF5V0A`), `C103` (`1uF`), and `C104` (`100nF`) = `1.1 µF ≤ 10 µF` USB-C sink compliance.

## Trigger Conditions (Historical)

Switch from `U12`-only to one of the options below if any of the following applies:
- Target deployment uses untrusted or multi-voltage (USB-PD / QC) USB-C adapters without guaranteed 5.5 V max output.
- Production compliance requires surviving sustained `> 5.8 V` DC faults without stressing `U3` (`6.0 V` Abs Max).
- Bench waveform capture (Ticket 17) shows `VBUS_USBC` plug-in overshoot `> 5.8 V` downstream of `D1`/`U12`.

## Preset Upgrade Options

| Option | Part(s) | KiCad 10 Built-in? | OVLO / Clamp Spec | Current Rating | Placement | Trade-offs |
| --- | --- | --- | --- | --- | --- | --- |
| **A · Recommended strict `< 5.8 V` hard disconnect** | `LTC4365TS8` (`TSOT-23-8`) + dual back-to-back N-MOSFETs (`V_DS ≥ 30 V`, `R_DS(on) ≤ 25 mΩ`) | **Yes** (`Power_Management:LTC4365TS8`) | Adjustable via external 1% resistor divider (`±1.5%` comparator accuracy); tune to **`5.60 V` nominal (`< 5.75 V` worst-case)** | **≥ 3 A** (MOSFET-limited) | Upstream of `U12` on `VBUS_USBC` | Highest accuracy, true bidirectional hard disconnect, smallest overshoot risk. Slightly higher BOM count (+1 IC, +2 MOSFETs, +3–4 R). |
| **B · Compact single-IC OVP** | `NCP349MNAE` (`DFN-6-1EP_2x1.6mm_P0.5mm_EP1.15x1.3mm`) | **Yes** (`Power_Protection:NCP349MNAE`) | Fixed factory preset **`5.70 V` typ** (`5.53 V min – 6.00 V max`) | `3 A` integrated NMOS | Upstream of `U12` on `VBUS_USBC` | Minimal PCB area and BOM (+1 IC). Upper tolerance (`6.00 V`) touches `U3` Abs Max. |
| **C · Direct `U12` replacement** | `TPS259530` (fixed clamp) or `TPS259571` (adjustable OVLO) | **No** (custom symbol/footprint import required) | `TPS259530`: **`5.7 V` typ / `5.9 V` max** fast clamp (`5 µs`); `TPS259571`: adjustable OVLO cutoff | `4 A` integrated FET | Replaces `U12` directly | Lowest part count and preserves single-eFuse architecture; requires importing/verifying a custom KiCad symbol and re-tuning `ILIM`/`dV/dT`. |

## Verification Status

1. **Implemented** on `SBC/POWER.kicad_sch` (2026-12-29), verified in KiCad `10.0.8` (`C:\Users\pedro\AppData\Local\Temp\sbc-ovlo-final\`): `240` components, `270` nets, `16` benign ERC findings (`+0`), `0` fatal lib/fp/mismatch errors, `31/31` protected signals PASS, `0` style/overlap hits.
2. **Bench test (Ticket 17)**: Sweep `VBUS_USBC` from `3.5 V` → `6.5 V` (and plug-in transient) to confirm `VBUS_OVP` cuts off cleanly between `5.57 V` and `5.76 V` and recovers smoothly below `~5.38 V` with `~25 mV` OV comparator hysteresis.

## Related Documents

- [ADR-0001 · USB power and data roles](0001-usb-roles.md)
- [ADR-0003 · Power rail assignment and DDR2/backup strategy](0003-rail-assignment.md)
- [Ticket 13 · Freeze the parts and footprints](../../.scratch/board-bringup/issues/13-bom.md)
