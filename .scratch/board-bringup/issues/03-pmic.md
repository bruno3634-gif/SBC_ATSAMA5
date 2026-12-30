# 03 · Audit the power source and PMIC

Status: ready-for-agent

State: resolved

Owner: opencode

Type: research

Blocked by: -

Scope: Read POWER, the U3 library and downstream loads

## Outcome

What does each output of the populated MCP16502 variant deliver?

## Work

Trace USB-C input through protection and U3. Check configuration pins, start-up defaults, inductors, feedback, output limits, load assumptions, shutdown and enable timing against the exact suffix.

Read the [spec](../spec.md) and [verification guide](../../../docs/agents/verification.md). This ticket can start independently. Write findings only in this ticket.

## Acceptance

- [x] Produce a source-to-load table and sequence diagram or timing table. Separate known loads from estimates and identify any missing evidence.
- [x] Cite the reviewed revision, evidence locations and unresolved questions.

## Answer

Reviewed on 2026-12-29 at commit `e3b2f2f2910254846dedfe3799b306055e60749e` against `SBC/POWER.kicad_sch`, `SBC/network.kicad_sch`, `SBC/gpio_usb.kicad_sch`, `SBC/MPU.kicad_sch`, `libs/MCP16502TAC-E_S8B/MCP16502TAC-E_S8B.kicad_sym`, `libs/365710M1R5T/`, and the ticket-01 baseline netlist `ticket01-baseline/board.net`. No schematic files were edited.

**Bottom line**

- **As wired, U3 cannot start or stay in a valid power state.** `nSTRT` (pin 24), `PWRHLD` (pin 8), `LPM` (pin 22) and `HPM` (pin 23) are unconnected; `U1.SHDN` is not wired to `PWRHLD`; `nRSTO` (pin 2) and `U1.NRST` (T7) are both unconnected. There is no start event, no power-hold path, no reset path, and no defined `LPM` level. All PMIC outputs therefore deliver 0 V in the present wiring.
- **If a valid start is supplied and the SELV pins remain as wired (High-Z/float), the populated AC variant defaults are:** Buck1 **3.3 V**, Buck2 **1.35 V** (despite net label `+1V2`), Buck3 **1.25 V**, Buck4 **1.8 V**, LDO1 **2.5 V** (net `VLOUT1`), LDO2 **off** (net `VLOUT2`). Only `+3V3` currently has populated downstream loads; `+1V2`, `+1V25`, `+1V8`, `VLOUT1` and `VLOUT2` are unloaded.
- **DDR2 mismatch resolution (decision now recorded):** at the audited AC baseline, SELV2 High-Z produced 1.35 V and the DDR2 SiP required 1.8 V; AC-specific guidance therefore blocked using Buck2 for DDR2. Ticket 04 resolved this by selecting `MCP16502TAA-E/S8B`, strapping SELV2 High for 1.8 V, assigning Buck2 to a distinct `+1V8_DDR` rail, and explicitly isolating the old Buck4 `+1V8` path as an unused net. Ticket 05 may implement only this separation and the other net changes permitted by ADR-0003; never tie both buck outputs together.

### Exact part, revisions and evidence locations

- **U3 exact part:** `MCP16502TAC-E/S8B` (library MPN `MCP16502TAC-E/S8B`; symbol `MCP16502TAC-E_S8B`, package footprint `MCP16502TAC-E_S8B:IC_MCP16502TAC-E_S8B`). Ordering code decode: `T` tape-and-reel, `AC` option, `E` -40 to +125 °C, `S8B` 32-lead 5 × 5 mm VQFN.
- **PMIC data sheet:** Microchip **DS20006275B**, Revision B, November 2019 (revision history p. 83, product identification p. 85). Key evidence: AC/DC characteristics pp. 5–10; pin table pp. 16–17; options/defaults pp. 18–23; start-up/power-down timing pp. 23–28; sequence and soft-start bits pp. 31–34; device-variant register table pp. 66–67; I²C p. 68; application components pp. 72–78. Local review copy: `C:\Users\pedro\AppData\Local\Temp\opencode\mcp16502.pdf` / `mcp16502.txt`.
- **U3 library metadata:** `PARTREV` `D`, manufacturer Microchip, description “Buck Regulator Positive Output Step-Down I2C DC-DC Controller IC 32-VQFN (5x5)”. Library symbol pin numbers/names match DS20006275B Table 3-1.
- **Downstream-part documents reviewed:** ATWILC3000-MR110CA **DS70005327A**, 2017 (§5.2 Table 5-1 pp. 23–24; revision history p. 58); LAN8742A/LAN8742Ai **DS00001989A**, 2013–2015 (§3.7.3–3.7.4 pp. 31–32; §5.4 Table 5-5 pp. 104–105); USB251xB/xBi **DS00001692E**, 2023 (§3.3 Table 3-2 pp. 12–13; Table 5-1 p. 19; §5.4 p. 35; §6.1 Tables 6-2–6-7 pp. 41–42). Inductor drawing: TE customer drawing **2176797 rev BA (17JUL2025)**; only ordering/mechanical data were available, not an electrical data sheet.
- **Magjack constraint:** `HFJ11-x2450ERL` per [ADR-0002](../../../docs/adr/0002-magjack.md); no magjack electrical data sheet was present in the reviewed evidence.

### USB-C input and protection path

- `J1` is a TE `2345986-1` USB Type-C connector. Its VBUS pins A4/A9/B4/B9 connect directly to `VIN`; CC1 (A5) and CC2 (B5) have separate 5.1 kΩ pull-downs `R4`/`R3` to `GND`. There is no USB-PD controller; the board is a default 5 V USB-C sink only and does not negotiate higher voltage/current.
- `VIN` (18 nodes) connects to U3 `SVIN` pin 4, `PVIN1` pin 10, `PVIN2` pin 15, `PVIN3` pin 26, `PVIN4` pin 31 and `LVIN` pin 20, plus six 4.7 µF capacitors `C2`–`C7`, `J1` VBUS pins, `U10` VBUS pin 5 and `F1.1`.
- `U10` (`USBLC6-2SC6`) provides shunt USB ESD protection with its VBUS pin on `VIN`; there is **no series fuse, eFuse, reverse-polarity or overvoltage disconnect upstream of U3**. The 1.5 A polyfuse `F1` is between `VIN` and `+5V`, so it protects only the downstream `+5V` branch, not the PMIC input path.
- `+5V` (9 nodes) supplies `F1.2`, `C19` 100 µF, `C20` 10 µF, `C21` 0.1 µF, `J4` pins 2/4, USB power switches `U7`/`U8` (`MIC2025-1YM`) VIN pin 7, and `U9` (`USBLC6-4SC6`) VBUS pin 5. It is not a PMIC output.
- U3 input limits: `SVIN/PVINx/LVIN` operating **2.7–5.5 V** (absolute maximum SVIN/PVINx −0.3 to +6 V; `PVINx` to `SVIN` ±0.3 V); UVLO turn-on 2.4/2.55/2.7 V min/typ/max with 125 mV hysteresis (DS20006275B pp. 5, 8–9).
- U3 grounds: `PGND1` pin 12, `PGND2` pin 13, `PGND3` pin 28, `PGND4` pin 29, `SGND` pin 3 and exposed pad pin 33 are all on `GND`.

### U3 output topology and source-to-load table

All four buck channels use `SWx` to drive an external inductor and use `OUTx` as the output-voltage sense/feedback input; there are no external feedback dividers. `L1`–`L4` are all `365710M1R5T` (TE 3657 series, 1.5 µH), each followed by a 22 µF output capacitor.

| U3 output | Pins and output network | AC default with current SELV wiring | U3 capability | Populated downstream loads / evidence |
| --- | --- | --- | --- | --- |
| **Buck1 / VOUT1** | SW1 pin 11 → `L1` → `+3V3`; OUT1 pin 9 senses `+3V3`; `C10` 22 µF on `+3V3` | **3.3 V** (`OUT1-A 0xF7`, `OUT1-LPM 0xB7`, no SELV dependence) | 1.2–3.7 V, 1 A, 50 mV steps, ±2%; HS peak current limit 1.2/1.8/2.4 A typ | `U2` VDDIO/VBAT, `U4` VDDIO, `U5` all 3.3 V supplies + VBUS_DET, `FB1`→`+3V3A`, `J4` pins 1/17, pull-ups `R10/R12/R13/R16/R17/R18/R19/R21`, decoupling `C22`–`C28`/`C39`. **Only loaded PMIC rail; current budget below.** |
| **Buck2 / VOUT2** | SW2 pin 14 → `L2` → `+1V2`; OUT2 pin 16 senses `+1V2`; `C11` 22 µF on `+1V2` | **1.35 V**, not 1.2 V: `SELV2` pin 17 is unconnected = High-Z (`OUT2-A 0xEB`, `OUT2-LPM/HIB 0xAB`). `SELV2` Low = 1.2 V (`0xE5`/`0xA5`); High = 1.8 V (`0xFD`/`0xBD`) | 0.6–1.85 V, 1 A, 25 mV steps, ±1% in 0.9–1.3 V / ±1.5% outside; HS peak limit 1.2/1.8/2.4 A typ | **No downstream load.** Only `U3.16`, `L2.2`, `C11.2` on net. Net name `+1V2` does not match the High-Z default voltage. |
| **Buck3 / VOUT3** | SW3 pin 27 → `L3` → `+1V25`; OUT3 pin 25 senses `+1V25`; `C12` 22 µF on `+1V25` | **1.25 V** (`OUT3-A 0xE7`, `OUT3-LPM 0xA7`, `OUT3-HIB 0x27`) | 0.6–1.85 V, 1 A, 25 mV steps, ±1% in 0.9–1.3 V / ±1.5% outside; HS peak limit 1.2/1.8/2.4 A typ | **No downstream load.** Only `U3.25`, `L3.2`, `C12.2` on net. |
| **Buck4 / VOUT4** | SW4 pin 30 → `L4` → `+1V8`; OUT4 pin 32 senses `+1V8`; `C13` 22 µF on `+1V8` | **1.8 V** (`OUT4-A 0xFD`, `OUT4-LPM/HIB 0xBD`) | 0.6–1.85 V, 1 A, 25 mV steps, ±1% in 0.9–1.3 V / ±1.5% outside; HS peak limit 1.2/1.8/2.4 A typ | **No downstream load.** Only `U3.32`, `L4.2`, `C13.2` on net. |
| **LDO1 / VLOUT1** | LOUT1 pin 19 → `VLOUT1`; `C8` 4.7 µF to GND | **2.5 V**: `SELVL1` pin 18 is unconnected = High-Z (`LDO1-A/LPM/HPM 0xA7`, `LDO1-HIB 0x27`). Low = 1.8 V (`0x99`, HIB `0x19`); High = 3.3 V (`0xB7`, HIB `0x37`) | 1.2–3.7 V, 300 mA; ±3%; dropout 170 mV typ / 500 mV max at 300 mA; current limit 310/420/550 mA; stable cap 2.2–20 µF ≤150 mA or 4.7–20 µF ≤300 mA | **No downstream load.** Only `U3.19` and `C8.2` on net. |
| **LDO2 / VLOUT2** | LOUT2 pin 21 → `VLOUT2`; `C9` 4.7 µF to GND | **Off** in all default power states: `LDO2-A/LPM/HIB/HPM 0x37`, EN=0; `LDO2-SEQ 0x01`, SEQEN=0 | 1.2–3.7 V, 300 mA when enabled by I²C; same dropout/current-limit/cap limits as LDO1 | **No downstream load.** Only `U3.21` and `C9.2` on net. Requires I²C enable; not part of start-up sequence. |

Notes on the table:

- `OUTx` sense pins are connected to the regulated nets (`+3V3`, `+1V2`, `+1V25`, `+1V8`); the `VOUT1` net is a separate isolated net containing only `R1.1` and `R2.1` (I²C pull-ups), not Buck1 output.
- Output capacitors present: `C10`–`C13` = 22 µF each on the four buck outputs; `C8`/`C9` = 4.7 µF on LDO1/LDO2. These satisfy the data sheet’s recommended 22 µF buck value (Table 5-1 p. 72; §5.6 p. 77) and the 4.7 µF/≤300 mA LDO requirement (p. 9). Capacitor voltage ratings, MPNs and DC-bias derating are not recorded in the schematic/library.
- `L1`–`L4` value 1.5 µH is within the MCP16502 recommended 1.5–2.2 µH application range (Table 5-1 p. 72). The symbol metadata states ±20%, Isat 4.8 A, Irms 3.4 A, DCR max 54 mΩ, but the TE electrical data sheet was not available; these ratings remain **unverified**.
- **Buck2/DDR2 voltage check:** current High-Z = 1.35 V; SELV2 Low = 1.2 V; SELV2 High = 1.8 V. The DDR2 SiP requires 1.8 V for `VDDIODDR`/DDRM, and DS20006275B p. 18 restricts AC Buck2 to 1.2 V for its intended LPDDR2 application. This was unresolved at the audited AC baseline; ticket 04 subsequently resolved it in ADR-0003 by selecting AA and assigning Buck2 exclusively to `+1V8_DDR`.
- Input decoupling: `C2`–`C7` = six 4.7 µF capacitors on `VIN`. `SVIN` requires ≥1 µF, `LVIN` ≥2.2 µF, and each `PVINx` requires local ceramic decoupling to its `PGNDx` (DS20006275B Table 3-1 pp. 16–17). All six share the `VIN` net in the schematic, so the exact SVIN/PVIN/LVIN assignment and physical placement must be checked in layout (tickets 05/06/15).

### Downstream loads: known, estimated and missing

**Known populated loads**

- **`+3V3`:** `U2` (`ATWILC3000-MR110CA`) VDDIO pin J12 and VBAT pin J18; `U4` (`LAN8742AI-CZ-TR`) VDDIO pin 9; `U5` (`USB2514B-I/M2`) VDD33/VDDA33 pins 5, 10, 15, 23, 29, 36 and VBUS_DET pin 27; `FB1` pin 1 feeding `+3V3A`; `J4` pins 1 and 17; pull-ups `R10` 10 kΩ (HUB_RESET_N), `R12` 10 kΩ (HUB_PRTDIS3_M), `R13` 10 kΩ (HUB_PRTDIS3_P), `R16` 100 kΩ (USB_PWR1_FLG), `R17` 100 kΩ (USB_PWR2_FLG), `R18` 10 kΩ (HUB_PRTDIS4_M), `R19` 10 kΩ (HUB_PRTDIS4_P), `R21` 10 kΩ (ETH_nRST); decoupling `C22`–`C28` and `C39`.
- **`+3V3A` (through `FB1`):** `U4` VDD1A pin 19 and VDD2A pin 1; `J5` magjack center taps TCT pin 4 / RCT pin 5; 49.9 Ω termination resistors `R24`–`R27` to the MDI pairs; decoupling `C33` 22 nF, `C40`/`C41` 100 nF, `C42` 10 µF. `FB1` is a 0603 ferrite bead with no MPN, current rating or DCR specified.
- **`+5V` branch (not a PMIC output):** `J4` pins 2/4, `U7`/`U8` VIN pin 7, `U9` VBUS pin 5, `C19` 100 µF, `C20` 10 µF, `C21` 0.1 µF, fed from `VIN` through `F1` 1.5 A polyfuse. `U7`/`U8` feed downstream USB VBUS outputs `USB_VBUS1`/`USB_VBUS2`; their current limits and the external header loads are not yet budgeted.

**Estimated / datasheet typical values**

- **`U2` ATWILC3000-MR110CA:** DS70005327A Table 5-1 (pp. 23–24, conditions VBAT = VDDIO = 3.3 V, 25 °C) lists these as **typical** currents, not guaranteed maxima:
  - Highest listed Wi-Fi transmit state: 802.11g 6 Mbps, `IVBAT` 281 mA + `IVDDIO` 23.9 mA = **304.9 mA** total from `+3V3`. Other Wi-Fi transmit modes are 229–280 mA VBAT + 23.9 mA VDDIO.
  - Wi-Fi receive: 60.5–60.6 mA VBAT + 23.6 mA VDDIO ≈ 84.1–84.2 mA.
  - Bluetooth transmit 98.6 mA + 2.5 mA ≈ 101.1 mA; receive 69.1 + 2.5 ≈ 71.6 mA.
  - Doze 1.4 mA total; power-down 1.25 µA total.
  - The data sheet states traces must handle peak transmit current but does not give a numeric peak transient or maximum over PVT in the reviewed revision. Both VDDIO and VBAT connect directly to `+3V3`.
- **`U4` LAN8742AI-CZ-TR + `J5`:**
  - Straps resolved from schematic: `R23` 10 kΩ pulls `LED2/nINT/nPME/nINTSEL` pin 2 low → **REF_CLK Out Mode** (nINTSEL = 0; pin 14 drives `ETH_REF_CLK` to U1.A6; DS00001989A §3.7.4 pp. 31–32). `R22` 10 kΩ pulls `LED1/nINT/nPME/REGOFF` pin 3 low → **internal 1.2 V regulator enabled** (VDDCR pin 6 is supplied by the on-chip regulator from VDD2A; local `C36` 1 µF and `C37` 470 pF on `/Network/ETH_VDDCR`; §3.7.3 pp. 31–32).
  - Therefore the applicable power table is **Table 5-5, REF_CLK OUT, regulator enabled** (p. 105), at nominal 3.3 V supplies. Typical device current (= total from 3.3 V, including the internal 1.2 V rail): nRESET 31 mA; 100BASE-TX with traffic **59 mA**; 10BASE-T with traffic 34 mA; energy-detect power-down 6.5 mA; general power-down 3.2 mA. The “Device Current w/ Magnetics” column lists **102 mA** for 100BASE-TX with traffic (and 139 mA for 10BASE-T) under those test conditions.
  - `U4` VDDIO pin 9 is on `+3V3`; VDD1A pin 19, VDD2A pin 1 and the `J5` center taps/terminations are on `+3V3A`. The data sheet does not specify a per-pin/per-rail split or a maximum current, so the exact split between `+3V3` and `+3V3A` is an estimate/missing evidence. The magjack center-tap current is state-dependent and not separately specified in the reviewed data.
- **`U5` USB2514B-I/M2:**
  - Straps resolved from schematic: `R7`/`R8` 100 kΩ pull `CFG_SEL0`/`CFG_SEL1` (pins 24/25) low → `CFG_SEL[1:0] = 00`: **default configuration with strap options enabled**, self-powered operation, individual power switching and over-current sensing (DS00001692E Table 5-1 p. 19). `R6`/`R9` 100 kΩ pull `NON_REM1`/`NON_REM0` low → `NON_REM[1:0] = 00`, all ports removable. `R12`/`R13` and `R18`/`R19` pull both `PRT_DIS_M3/P3` and `PRT_DIS_M4/P4` high to `+3V3` → downstream ports 3 and 4 are **strapped disabled**; ports 1 and 2 are the active downstream ports connected to `J2` (DS00001692E Table 3-2 p. 12, Table 5-1 p. 19).
  - USB251xB/xBi Table 6-4 (p. 41), configured Hi-Speed Host: USB2514B base current for one downstream port is **70 mA typ / 80 mA max**, plus **25 mA typ/max per additional downstream port**. With two enabled ports this gives an estimate of **95 mA typ / 105 mA max**; if the data sheet test condition counts all four ports, the four-port bound is 145 mA typ / 155 mA max. Unconfigured Hi-Speed Host is 45 mA typ / 50 mA max (Table 6-2); Full-Speed configured is 50 typ / 60 max base +8 mA per additional port (Table 6-5). Suspend is 550 µA typ / 1200 µA max and reset 750 µA typ / 1400 µA max (Tables 6-6/6-7), all supplies combined. The data sheet does not explicitly say whether disabled ports count in the per-port current adder; treat the two-port value as an estimate and the four-port value as a conservative upper bound. Also the hub has internal 1.2 V core/PLL regulators; no external 1.2 V rail is required from U3.
- **Partial `+3V3` budget estimate:** `U2` 304.9 mA + `U5` 95 mA + `R10`–`R21` pull-ups (sub-milliampere to ≈2 mA if all asserted) + `U4`/`J5` combined 59–102 mA typical = **≈0.46–0.50 A typical** at the data sheet conditions, before any `J4` external load, `U2` peak transients, tolerance/derating or thermal margin. Buck1’s 1 A rating looks plausible for typical operation but **cannot be signed off as a worst-case budget**: `U2` has no maximum/peak limit in the reviewed table, `U4` has no maximum/per-rail split, and `J4` has no load budget. The current estimate also assumes the `U2` and `U4` typical states occur simultaneously.
- **Other PMIC outputs:** external load estimate is **0 mA** on `+1V2`, `+1V25`, `+1V8`, `VLOUT1` and `VLOUT2` because no downstream components are connected. The unloaded rails only charge their own output capacitors and U3 quiescent current; U3 Active-mode quiescent current is 16 mA typ, Low-Power 290 µA typ, Hibernate 120–165 µA typ, and shutdown 7 µA typ / 11 µA max (DS20006275B pp. 5–6).

**Missing evidence / limitations**

- No system current budget or load table for the expansion header `J4`; its `+3V3`, `+5V` and I²C pins have unknown external loads.
- No guaranteed maximum or peak-current data for `U2`; no maximum or per-rail split for `U4`; no separate center-tap/magnetics current specification for the `HFJ11-x2450ERL`; no magjack electrical data sheet reviewed.
- No upload of U3 current demand from `U1`: ticket 02 established that no `U1` supply rail connects to a PMIC output. `3.3V` (U1/J3) is still unsourced and distinct from `+3V3`. Therefore the real MPU load distribution cannot be evaluated until ticket 04 approves the rail map and ticket 05 implements it.
- No pre-PMIC fuse/eFuse/OVP; `F1` protects only the `+5V` branch. USB-C sink advertises default 5 V only; source current capability and cable/charger behavior are not specified.
- No thermal analysis for U3, `L1`–`L4`, `FB1`, U4/U5/U2 or U7/U8; PCB is still a placeholder. `FB1` part/current rating/voltage drop unknown; `C8`–`C13`/`C22`–`C42` voltage ratings and DC-bias derating not recorded.
- `L1`–`L4` electrical ratings (Isat/Irms/DCR) are only symbol metadata, not verified against a TE electrical data sheet.

### Register defaults and sequencing timing (exact AC variant)

Decoded from DS20006275B Table 4-15 pp. 66–67, Tables 4-2–4-12 and register maps. Relevant factory defaults for `MCP16502TAC-E/S8B`:

- `SYS-ADR 0x00 = 0xDB`, `SYS-ID 0x01 = 0x30` (AC), `SYS-TMG 0x02 = 0x54`, `SYS-CFG 0x03 = 0xC0`.
- `SYS-TMG 0x54`: `PBTO[7:6]=01` → push-button timeout **4 s**; `PBINTTO[5:4]=01` → interrupt assertion timeout **0.5 s**; `RSTDLY[2:0]=100` → `nRSTO` deassertion delay **16 ms**.
- `SYS-CFG 0xC0`: thermal shutdown and thermal warning interrupts masked, `HPMPEN=0` (HPM pin internally masked until I²C sets the bit), `AWKPDIS=0`, `FSD=00`, `B1HCEN=0`. Data sheet §5.3 p. 73 also says an unused `HPM` pin should be connected to ground.
- Output power-state registers (`-A`, `-LPM`, `-HIB`, `-HPM`):
  - OUT1: `0xF7` / `0xB7` / `0x37` / `0xF7` → EN=1 in Active/Low-Power/High-Performance, FPWM in Active, Auto-PFM in Low-Power, 3.3 V; Hibernate off.
  - OUT2: High-Z (`0xEB` / `0xAB` / `0xAB` / `0xEB`) → 1.35 V, EN=1 in Active/Low-Power/Hibernate/High-Performance; Low (`0xE5` / `0xA5` / `0xA5` / `0xE5`) = 1.2 V; High (`0xFD` / `0xBD` / `0xBD` / `0xFD`) = 1.8 V.
  - OUT3: `0xE7` / `0xA7` / `0x27` / `0xE7` → 1.25 V; EN=1 in Active/Low-Power/High-Performance, Hibernate off.
  - OUT4: `0xFD` / `0xBD` / `0xBD` / `0xFD` → EN=1 in Active/Low-Power/Hibernate/High-Performance, Auto-PFM in Low-Power/Hibernate; 1.8 V.
  - LDO1: High-Z (`0xA7` / `0xA7` / `0x27` / `0xA7`) → 2.5 V, EN=1 in Active/Low-Power/High-Performance, Hibernate off; Low (`0x99` active/LPM/HPM, `0x19` HIB) = 1.8 V; High (`0xB7` active/LPM/HPM, `0x37` HIB) = 3.3 V.
  - LDO2: `0x37` in all four states → EN=0 (off) and 3.3 V setting; not enabled until I²C writes it.
- Since `SELV2` and `SELVL1` are unconnected (High-Z), their snapshots at `SVIN > UVLO` select **1.35 V** on Buck2 and **2.5 V** on LDO1. These are valid documented High-Z states, not undefined values, but they do not match the net names `+1V2` / expected 1.2 V LPDDR2 or 1.8 V LDO1 defaults.

**Actual AC start-up sequence** (DS20006275B §4.4.1–4.4.2 pp. 23–26, Table 4-15 pp. 66–67, Tables 4-9–4-12 pp. 32–33):

| Step / time | Sequence register evidence | Regulators starting in this AC configuration | Notes |
| --- | --- | --- | --- |
| Start event | `nSTRT` low for t1, or `PWRHLD` low-to-high (backup-supply case) | none yet | `PWRHLD` must be high before `nRSTO`; otherwise MCP16502 turns off at end of start-up. Current board has neither start source wired. |
| **Step 1 / t1** | OUT1-SEQ `0x09`, LDO1-SEQ `0x09`: SSR=00, SEQ=00, SEQEN=1, DELAY=001 = **0.5 ms** | **Buck1 (3.3 V)** and **LDO1 (2.5 V with SELVL1 High-Z)** | Both start at 0.5 ms + device wake-up time (~100 µs) after a valid start event. Soft-start SSR=00 uses 16 2 MHz clock cycles per DAC step (8 µs/step; Table 4-10 p. 33). |
| **Step 2 / t2** | OUT4-SEQ `0x1C`: SSR=00, SEQ=01, SEQEN=1, DELAY=100 = **4 ms**; OUT2-SEQ `0x1D`: SSR=00, SEQ=01, SEQEN=1, DELAY=101 = **8 ms** | **Buck4 (1.8 V)** at 4 ms after Step 1 completion; **Buck2 (1.35 V High-Z)** at 8 ms after Step 1 completion | Both are in Step 2 but have different DELAY values; Step 2 is complete only when both are POK. This differs from the generic Figure 4-4 label, which shows only VOUT2 in Step 2 and VOUT4 in Step 3. |
| **Step 3 / t3** | OUT3-SEQ `0x2C`: SSR=00, SEQ=10, SEQEN=1, DELAY=100 = **4 ms** | **Buck3 (1.25 V)** | Starts 4 ms after all Step 2 regulators are POK. |
| **Reset release / t4** | `SYS-TMG 0x54` RSTDLY=100 = **16 ms** | none | After all start-up-enabled regulators (OUT1, LDO1, OUT2, OUT4, OUT3) are POK, wait 16 ms then release `nRSTO` to High-Z. LDO2 has SEQEN=0 and is excluded from the sequence and `nRSTO` check. |
| LDO2 | LDO2-SEQ `0x01`: SEQ=00 but **SEQEN=0**; power-state regs all EN=0 | **LDO2 off** | Not started automatically; must be enabled by I²C after start-up. |
| Start-up failure | §4.4.2 p. 25 | abort | If a sequence regulator fails to reach POK, sequencer waits **32 ms**, then aborts and returns to OFF. |

- `nRSTO` and `nSTRTO`/`nINTO` are open-drain outputs; `nRSTO` released High-Z still requires an external pull-up to an approved rail, and `U1.NRST` (T7) has no internal pull-up and is currently unconnected. The PMIC default t4=16 ms is longer than the SAMA5D2 requirement `tRSTPU ≥ 1 ms` in ticket 02, but the pull-up domain and reset connection must be approved in tickets 04/05.
- **Power states after a successful sequence** (Table 4-2 p. 21; FSM Figure 4-2 p. 22): with `PWRHLD=1, LPM=0, HPM=0` (Active) all four bucks run FPWM at defaults, LDO1 on, LDO2 off, `nRSTO` High-Z. Low-Power (`1,1,0`) runs all bucks Auto-PFM; Hibernate (`0,1,0`) keeps Buck2 and Buck4 on in Auto-PFM and turns off Buck1/Buck3/LDO1/LDO2. `PWRHLD=0, LPM=0, HPM=0` is OFF. HPM=1 is masked while `HPMPEN=0`.
- **Power-down/shutdown timing** (DS20006275B §4.4.4 pp. 27–28): deasserting `PWRHLD` with LPM low asserts `nRSTO` within 0–10 µs (t6) and turns off rails within 0–10 µs after `nRSTO` (t7); no controlled power-down is available on this board because `PWRHLD`/`LPM` are unconnected. Long-press `nSTRT` for 4 s asserts `nINTO`; if the interrupt is not serviced within 0.5 s, the PMIC shuts down. That path is also unwired.

### Unresolved questions and handoff

1. **Start/hold/reset/control wiring:** fix `nSTRT` (button or start capacitor per §5.7 p. 78), `PWRHLD`, `LPM`, `HPM` (tie low per p. 16/73 if unused), `nRSTO`→`U1.NRST`, and decide whether `nINTO`/`nSTRTO` need to connect to the MPU. Without these, the PMIC remains off regardless of rail loads.
2. **SELV2/SELVL1 and Buck2/DDR2 decision (resolved by ADR-0003):** the AC-baseline measurements/defaults remain documented above. Ticket 04 selected the AA variant, SELV2 High at 1.8 V for DDR2 on `+1V8_DDR`, and SELVL1 Low at 1.8 V with LDO1 unused. The existing Buck4 `+1V8` path must remain on its own unused net and must not connect to DDR. Ticket 05 may implement this exact separation.
3. **MPU rail assignment (resolved by ADR-0003):** source mapping, 3.3 V merge, VDDBU assignment, rail limits and sequencing are recorded there. Ticket 05 may implement the bounded changes; the baseline netlist still has no U1 supply connections.
4. **I²C pull-up supply:** `R1` and `R2` are 4.7 kΩ to `I2C_SDA`/`I2C_SCL`, but both pin 1s are on isolated net `VOUT1` with no supply (only `R1.1`/`R2.1`). The PMIC I²C interface is a 3.3 V nominal interface referenced to VDDIO (DS20006275B §4.8 p. 68) and must not be pulled up to SVIN; connect the pull-ups to the approved 3.3 V bus/pull-up source. The bus also reaches `U1` PD20/L2 and PD21/P1 and `J4` pins 3/5.
5. **Input protection and source capability:** no series fuse/OVP/eFuse before U3; `F1` only protects `+5V`. USB-C is a 5 V default sink with 5.1 kΩ Rd and no PD negotiation; define the source current limit and add appropriate upstream protection if required. `+5V` branch loads (`J4`, `U7`/`U8`, `U9`) and `F1` coordination need ticket 08/13 review.
6. **Load and passive evidence:** produce a system rail budget including `J4`, `U2` peak/max, `U4` per-rail/max and `J5` center-tap current; verify `L1`–`L4` saturation/DCR against a TE electrical data sheet; choose/verify `FB1` current rating and drop; record capacitor voltage ratings/DC-bias derating and U3 thermal/layout requirements.
7. **PMIC protection/thermal and reset pull-up:** open-drain `nRSTO` needs an approved pull-up and reset network compatible with SAMA5D2 `VDDBU`/NRST constraints; verify thermal vias/exposed-pad grounding and current-limit/soft-start behavior once the real MPU and peripheral loads are attached (tickets 05/06/14–16).

## Comments

- 2026-12-29 · Claimed and completed the PMIC power-source audit at `e3b2f2f`: verified exact U3 `MCP16502TAC-E/S8B` (DS20006275B rev B), decoded AC defaults/sequencing, identified unconnected start/hold/reset/I²C pull-up and SELV strapping defects, traced `+3V3`/`+3V3A`/`+5V` loads, and documented known vs estimated vs missing current evidence. [Return to the map](../map.md)
- 2026-12-29 · Review clarification: made the Buck2/DDR2 decision explicit in the bottom line, source table and handoff. High-Z SELV2 gives 1.35 V, Low gives 1.2 V, and the DDR2 SiP requires 1.8 V; SELV2 High gives 1.8 V but conflicts with the AC variant's LPDDR2-specific Buck2 constraint (DS20006275B p. 18). Buck2 is unloaded, so ticket 04 must resolve strap/repurposing/variant choice before rails are connected. [Return to the map](../map.md)
- 2026-12-29 · Integration update: ticket 04 resolved the variant/rail conflict in [ADR-0003](../../../docs/adr/0003-rail-assignment.md). Buck2 is assigned exclusively to `+1V8_DDR`; Buck4 remains off by AA default on a separate unused net. The PMIC start/control wiring, load budget, input protection and component ratings remain open implementation evidence. [Return to the map](../map.md)
