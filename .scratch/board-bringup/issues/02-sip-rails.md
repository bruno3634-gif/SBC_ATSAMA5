# 02 · Map the SiP supply pins

Status: ready-for-agent

State: resolved

Owner: opencode

Type: research

Blocked by: -

Scope: Read MPU, Interfaces and the U1 library

## Outcome

Which voltage and sequencing constraints apply to every U1 power ball?

## Work

Use the exact SiP package table and electrical characteristics. Trace U1.N8, PA0–10, J3.4, analog, core, memory, oscillator and backup supplies. Include stacked pins.

Read the [spec](../spec.md) and [verification guide](../../../docs/agents/verification.md). This ticket can start independently. Write findings only in this ticket.

## Acceptance

- [x] Provide one row per supply group with balls, present net, required limits, source citation, decoupling and open questions. Flag inputs with no source.
- [x] Cite the reviewed revision, evidence locations and unresolved questions.

## Answer

Reviewed on 2026-12-29 at commit `e3b2f2f2910254846dedfe3799b306055e60749e` against `SBC/MPU.kicad_sch`, `SBC/interfaces.kicad_sch`, `SBC/POWER.kicad_sch`, `libs/ATSAMA5D27C-D1G-CU/ATSAMA5D27C-D1G-CU.kicad_sym` and the ticket-01 baseline netlist `ticket01-baseline/board.net`. No schematic files were edited.

**Exact part and reviewed revisions**

- Device: `ATSAMA5D27C-D1G-CU` is **BGA289 (TFBGA289)** with 1 Gbit DDR2 (Winbond W971GG6SB25I), not 196-ball. Ordering information: Microchip **DS60001484B**, rev. 11/2018, Table 10-1 p. 51 and Table 7-1 p. 40. The 289-ball column of Table 6-2 (pp. 13–14, 34–37) is therefore authoritative.
- SiP electrical/package document: Microchip **DS60001484B**, rev. 11/2018 (revision history p. 52); §8.1 p. 41, §8.2.1 p. 41, Table 6-2 pp. 34–37.
- SAMA5D2 document: Microchip **DS60001476E**, rev. 09/2020 (revision history p. 2611); Table 8-1 p. 53, §8.2–8.3 pp. 53–55, Table 69-1 pp. 2594–2597, Table 35-2 p. 514, Figure 35-3 p. 515, §36.1 p. 522.
- Ball-number check: the U1 library pin numbers for all supply/ground/reference balls match the 289-ball column of Table 6-2. Two library pin **names** differ from the SiP table and must not be used to infer connectivity: `GNDTMIC` (ball R6, table `GNDUTMIC`) and `DDRM_VDDLQ` (balls F15, G15, H15, J15, K15, L15, table `DDRM_VDDQ`). The 289-ball package has no separate `GNDFUSE` ball.

**Key findings**

- All 45 supply balls and 44 ground balls are accounted for below. `VDDFUSE` is the only supply that the MPU allows to be unpowered during operation, and only if the Customer Fuse Matrix is not written (`DS60001476E` §8.2 p. 53). Every other supply ball must be powered, including HSIC/UTMI rails even if HSIC is unused.
- `3.3V` is an **unsourced** net containing only J3.4 (microSD VDD, TE 2201778-1) and ten U1 balls: VDDIOP0 D4/F3, VDDIOP1 N12/P12, VDDIOP2 D9, VDDISC H3, VDDANA J5/K4, VDDAUDIOPLL M4 and VDDOSC N6. It is **not** connected to the PMIC `+3V3` net (`POWER.kicad_sch`/baseline netlist). Do not bridge `3.3V` and `+3V3` by name.
- `VDDSDMMC` ball U1.N8 is unconnected. That rail powers PA0–PA10: PA0–PA5 carry the six microSD paths and PA6/PA7/PA9/PA10 carry the BT UART signals (PA8 is spare). The microSD card supply J3.4 and all of those I/O banks currently have no source.
- The remaining core, memory, USB and backup supply balls are either on isolated U1-only nets or unconnected: `VDDCORE`, `VDDIODDR`, `DDRM_VDD`, `DDRM_VDDLQ`, plus unconnected VDDHSIC R7, VDDUTMIC M7, VDDUTMII P6, VDDPLLA R5, VDDBU U5 and DDRM_VDDL E16. None of these nets connects to a PMIC output.
- **No U1 supply net has decoupling capacitance** in the baseline netlist; no capacitor is connected to any of the supply nets in the tables below. The capacitors on the `GND` net belong to other (PMIC/other-sheet) nets.
- DDR2 memory returns are also not grounded: `DDRM_VSS` (8 balls) and `DDRM_VSSQ` (6 balls) are isolated U1-only nets, and `DDRM_VSSDL` E17 is unconnected. The DDRM supply rails must be tied to the 1.8 V VDDIODDR rail (`DS60001484B` §8.2.1 p. 41).
- Tying VDDFUSE to ground through R5 (100 Ω) is the permitted **fuse-reading-only** connection (`DS60001476E` Table 8-1 p. 53); it is not a usable fuse-programming/Secure-mode supply. R5 is present as `100R` from U1.N13 to GND and has no local decoupling.

**PIO bank power mapping from Table 6-2 (289-ball column, pp. 13–14)**

| Supply | 289-ball PIO balls |
| --- | --- |
| VDDSDMMC | PA0–PA10 (11 balls) |
| VDDIOP1 | PA11–PA31 and PC0–PC8 (30 balls) |
| VDDIOP0 | PB0–PB31 (32 balls) |
| VDDISC | PC9–PC25 (17 balls) |
| VDDIOP2 | PC26–PC31 and PD0–PD2 (9 balls) |
| VDDANA | PD3–PD31 (29 balls) |

`VDDBU` also supplies the backup-domain signal pins (PIOBU0–7, XIN32/XOUT32, WKUP, SHDN, NRST, JTAGSEL, TST, COMPP/N); all are currently unconnected in the baseline.

### Supply-group matrix

“No source” means the only nodes are U1 power balls (and, where noted, J3.4 or a passive to ground), with no regulator or PMIC connection in the baseline netlist. Decoupling column: `SIP 8.1` requires **100 nF minimum per power supply pin**, as close as possible to the device (`DS60001484B` p. 41); the MPU table adds the listed values (`DS60001476E` Table 69-1). “None” means none present at `e3b2f2f`.

#### Group 1 (core) supplies

| Supply group (289-ball pins) | Present net; source status | Required limits and sequencing | Source citation | Decoupling required / present | Open questions |
| --- | --- | --- | --- | --- | --- |
| VDDCORE (D7, E9, H2, L12, P7, U3) | `VDDCORE`; no source at baseline | For approved 500 MHz target: 1.20–1.32 V, 1.25 V typ; Group 1 core | `DS60001484B` p. 34; `DS60001476E` p. 2517 and §8.2 p. 53 | 100 nF min/ball (SIP 8.1); MPU 10 µF + 100 nF, ripple ≤15 mVrms; **none present** | Source is assigned to Buck3 at 1.25 V by ADR-0003; ticket 05 implements it and ticket 06 adds/validates decoupling. |
| VDDPLLA (R5) | `unconnected-(U1C-VDDPLLA-PadR5)`; no source | 1.10–1.32 V, 1.20 V nom; Group 1; noise-sensitive, ripple ≤20 mVrms | `DS60001484B` p. 35; `DS60001476E` p. 53, Table 69-1 p. 2595 | 100 nF min/ball (SIP 8.1); MPU 100 nF; **none present** | Must be powered and routed as noise-sensitive PLL supply. |
| VDDUTMIC (M7) | `unconnected-(U1C-VDDUTMIC-PadM7)`; no source | 1.10–1.32 V, 1.20 V nom; Group 1; USB UTMI+ core | `DS60001484B` p. 35; `DS60001476E` p. 53, Table 69-1 p. 2595 | 100 nF min/ball (SIP 8.1); MPU 100 nF; **none present** | USB is used per ADR-0001; must be powered. |
| VDDHSIC (R7) | `unconnected-(U1C-VDDHSIC-PadR7)`; no source | 1.10–1.30 V, 1.20 V nom; Group 1; USB HSIC | `DS60001484B` p. 35; `DS60001476E` p. 53, Table 69-1 p. 2595 | 100 nF min/ball (SIP 8.1); MPU 100 nF; **none present** | Only VDDFUSE may be left unpowered during operation (§8.2 p. 53); power even if HSIC function is unused. |

#### Group 2 (periphery) supplies

| Supply group (289-ball pins) | Present net; source status | Required limits and sequencing | Source citation | Decoupling required / present | Open questions |
| --- | --- | --- | --- | --- | --- |
| VDDIODDR (E8, E11, G12, H10, J8, L10, L14) | `VDDIODDR`; no source (U1 only) | DDR2 mode 1.70–1.90 V, 1.80 V nom; Group 2 for this DDR2 SIP | `DS60001484B` p. 34, §8.2.1 p. 41; `DS60001476E` Table 8-1 p. 53, §8.2 p. 54 | 100 nF min/ball (SIP 8.1); MPU 10 µF + 100 nF; **none present** | Source the 1.8 V rail and tie DDRM rails to it; provide DDR_VREF. |
| VDDIOP0 (D4, F3) | `3.3V`; **no source** (shared with J3.4 and other U1 pins) | 1.65–3.60 V; Group 2; PB0–PB31 bank | `DS60001484B` p. 34; `DS60001476E` p. 53, Table 69-1 p. 2595 | 100 nF min/ball (SIP 8.1); MPU 100 nF; **none present** | Add a real 3.3 V source; current `3.3V` net is isolated from `+3V3`. |
| VDDIOP1 (N12, P12) | `3.3V`; **no source** | 1.65–3.60 V; Group 2; PA11–PA31/PC0–PC8 bank | `DS60001484B` p. 34; `DS60001476E` p. 53, Table 69-1 p. 2595 | 100 nF min/ball (SIP 8.1); MPU 100 nF; **none present** | Same source/escalation as VDDIOP0. |
| VDDIOP2 (D9) | `3.3V`; **no source** | 1.65–3.60 V; Group 2; PC26–PC31/PD0–PD2 bank | `DS60001484B` p. 34; `DS60001476E` p. 53, Table 69-1 p. 2595 | 100 nF min/ball (SIP 8.1); MPU 100 nF; **none present** | Same source/escalation as VDDIOP0. |
| VDDISC (H3) | `3.3V`; **no source** | 1.65–3.60 V; Group 2; PC9–PC25 ISC bank | `DS60001484B` p. 35; `DS60001476E` p. 53, Table 69-1 p. 2595 | 100 nF min/ball (SIP 8.1); MPU 100 nF; **none present** | Same source/escalation as VDDIOP0. |
| VDDSDMMC (N8) | `unconnected-(U1C-VDDSDMMC-PadN8)`; no source at baseline | 1.65–3.60 V; Group 2; PA0–PA10 bank | `DS60001484B` pp. 13–14, p. 34; `DS60001476E` p. 53, Table 69-1 p. 2596 | 100 nF min/ball (SIP 8.1); MPU 100 nF; **none present** | ADR-0003 assigns N8 and PA0–PA10 to 3.3 V; ticket 05 implements it and ticket 07 validates microSD/BT signaling. |
| VDDUTMII (P6) | `unconnected-(U1C-VDDUTMII-PadP6)`; no source | 3.00–3.60 V, 3.30 V; Group 2; USB UTMI+ interface | `DS60001484B` p. 35; `DS60001476E` p. 53, Table 69-1 p. 2595 | 100 nF min/ball (SIP 8.1); MPU 100 nF; **none present** | USB is used per ADR-0001; must be powered. |
| VDDOSC (N6) | `3.3V`; **no source** | 1.65–3.60 V, restricted to **3.00–3.60 V if PLL UTMI or USB is used**; Group 2; noise-sensitive, ripple ≤30 mVrms | `DS60001484B` p. 35; `DS60001476E` p. 53, Table 69-1 p. 2595 | 100 nF min/ball (SIP 8.1); MPU recommends RLC filtering; **none present** | USB is used, so VDDOSC must be 3.0–3.6 V. Main oscillator XIN U9/XOUT U8 are unconnected in baseline; reconcile clock implementation with USB/interface tickets. |
| VDDAUDIOPLL (M4) | `3.3V`; **no source** | 3.00–3.60 V, 3.30 V; Group 2; Audio PLL | `DS60001484B` p. 35; `DS60001476E` p. 53, Table 69-1 p. 2596 | 100 nF min/ball (SIP 8.1); MPU 100 nF; **none present** | Source/escalation as VDDIOP0. |
| VDDANA (J5, K4) | `3.3V`; **no source** | 1.65–3.60 V, 3.30 V nom; Group 2; analog and PD3–PD31 bank | `DS60001484B` p. 34; `DS60001476E` p. 53, Table 69-1 p. 2596 | 100 nF min/ball (SIP 8.1); MPU 100 nF; **none present** | Source/escalation as VDDIOP0; also resolve ADVREF below. |
| VDDBU (U5) | `unconnected-(U1C-VDDBU-PadU5)`; no source | 1.65–3.60 V; Group 2 if no backup battery, otherwise always-on; **“Must be established first”**; ripple ≤30 mVrms | `DS60001484B` p. 36; `DS60001476E` pp. 53–54, Table 69-1 p. 2595 | 100 nF min/ball (SIP 8.1); MPU 100 nF; **none present** | No supply/battery decision. VDDBU powers backup-domain pins; confirm whether a backup battery is required and how the PMIC establishes VDDBU before VDDFUSE. |
| VDDFUSE (N13) | `Net-(U1C-VDDFUSE)` → R5.1; R5 100 Ω to GND; no supply | 2.25–2.75 V, 2.50 V; may be unpowered only if no Customer Fuse Matrix write; 100 Ω to GND allowed for fuse reading only; if powered, t3 from VDDBU established ≥1 ms and remove before other supplies | `DS60001484B` p. 35; `DS60001476E` Table 8-1 p. 53, §8.2 pp. 53–54, §8.3 p. 55, Table 69-1 p. 2596 | 100 nF min/ball (SIP 8.1); MPU 100 nF, must not be left floating; **none present** | Decide whether fuse programming/Secure mode is required. If yes, replace the read-only 100 Ω ground strap with a switched 2.5 V supply and add decoupling/sequencing. |

#### DDR2 memory supply rails (`DS60001484B` §8.2.1 p. 41)

All three supply groups must be tied to the **same 1.8 V `VDDIODDR` rail** on the PCB. The LPDDR2-specific sequencing note in §8.2.2 does **not** apply to this DDR2 SIP; §8.2.1 directs the designer to the SAMA5D2 power-up/down sections.

| Supply group (289-ball pins) | Present net; source status | Required limits and sequencing | Source citation | Decoupling required / present | Open questions |
| --- | --- | --- | --- | --- | --- |
| DDRM_VDD (A16, B16, C16, D16, E15, G17, J17, L16) | `DDRM_VDD`; no source (U1 only) | 1.8 V ±0.1 V; must connect to VDDIODDR 1.8 V; inherits Group 2 | `DS60001484B` §2 p. 8, Table 6-2 p. 36, Note 2 p. 39, §8.2.1 p. 41 | 100 nF min/ball (SIP 8.1); **none present** | Tie to the sourced 1.8 V VDDIODDR net and return to GND. |
| DDRM_VDDL (E16) | `unconnected-(U1C-DDRM_VDDL-PadE16)`; no source | 1.8 V ±0.1 V; must connect to VDDIODDR 1.8 V | `DS60001484B` p. 36, p. 39, §8.2.1 p. 41 | 100 nF min/ball (SIP 8.1); **none present** | Connect E16 to 1.8 V and decouple. |
| DDRM_VDDQ (F15, G15, H15, J15, K15, L15); symbol name `DDRM_VDDLQ` | `DDRM_VDDLQ`; no source (U1 only) | 1.8 V ±0.1 V; must connect to VDDIODDR 1.8 V | `DS60001484B` p. 36, p. 39, §8.2.1 p. 41 | 100 nF min/ball (SIP 8.1); **none present** | Connect six balls to 1.8 V and decouple; symbol pin name `DDRM_VDDLQ` differs from table `DDRM_VDDQ`. |

### Ground-ball matrix

`DS60001476E` Table 69-1 (pp. 2596–2597) requires ground pins to be connected as shortly as possible to the system ground plane. All 29 non-DDR return balls are currently on `GND`; none of the 15 DDRM return balls is on `GND`.

| Ground group (289-ball pins) | Present net | Required connection / open question |
| --- | --- | --- |
| GNDANA (J6, M1) | `GND` | System ground plane; Table 69-1 p. 2596. |
| GNDCORE (E12, F12, J11, K6, K7, K11) | `GND` | System ground plane; Table 69-1 p. 2596. |
| GNDIODDR (E10, F8, G10, H12, J9, K10, M14) | `GND` | System ground plane; Table 69-1 p. 2596. |
| GNDIOP0 (E3, F2), GNDIOP1 (M12, P11), GNDIOP2 (D6) | `GND` | System ground plane; Table 69-1 p. 2596. |
| GNDISC (H5), GNDSDMMC (R8) | `GND` | System ground plane; Table 69-1 p. 2596. |
| GNDPLLA (T5), GNDDPLL (T3), GNDAUDIOPLL (T4) | `GND` | System ground plane; Table 69-1 p. 2596. |
| GNDOSC (P5) | `GND` | System ground plane; Table 69-1 p. 2597. |
| GNDUTMII (M6), GNDUTMIC (R6; symbol `GNDTMIC`) | `GND` | System ground plane; Table 69-1 p. 2596. Table 8-1 associates VDDUTMIC/VDDHSIC with GNDUTMII and VDDUTMII with GNDUTMII; both ground balls are on GND in the baseline. |
| GNDBU (U4) | `GND` | System ground plane; Table 69-1 p. 2596. |
| DDRM_VSS (A17, B17, C17, D15, E14, F17, H17, L17) | **`DDRM_VSS` isolated** | Must connect to system GND; `DS60001484B` Table 6-2 p. 37. No return currently. |
| DDRM_VSSDL (E17) | **unconnected** | Must connect to system GND; `DS60001484B` Table 6-2 p. 37. |
| DDRM_VSSQ (F16, G16, H16, J16, K16, K17) | **`DDRM_VSSQ` isolated** | Must connect to system GND; `DS60001484B` Table 6-2 p. 37. No return currently. |

### Reference and sequencing-related pins

| Pin(s) | Present connection | Requirement and evidence | Open question |
| --- | --- | --- | --- |
| ADVREF (L9) | unconnected | VDDANA rail (`DS60001484B` p. 34); if ADC is unused, connect to GNDANA; otherwise 3.3 V to VDDANA with application-dependent decoupling/filtering (`DS60001476E` Table 69-7 p. 2602). | Confirm whether the ADC is used; core baseline has no connection. |
| DDR_VREF (F11, J10) | only tied to each other on `Net-(U1B-DDR_VREF-PadF11)`; no divider/source | Must be VDDIODDR/2 for DDR2 mode (`DS60001476E` Table 35-2 p. 514); 16-bit DDR2 reference example shows the divider/filtering network (Figure 35-3 p. 515). | Add a real VDDIODDR/2 reference and decoupling; do not leave the pair floating. |
| ODT (D17) | unconnected | Rail DDRM_VDDQ (`DS60001484B` p. 36); MPDDRC says ODT mode is not supported (`DS60001476E` §36.1 p. 522); the 16-bit DDR2 reference configuration ties ODT to GND through a 0 Ω resistor (Figure 35-3 p. 515). | Confirm the strap; current floating state is inconsistent with the reference example. |
| VBG (T6) | unconnected | USB bias reference, 0.9–1.1 V; 5.62 kΩ 1% to GNDUTMII with an optional 10 pF DNP capacitor; may be left unconnected only if USB is not used (`DS60001476E` Table 69-2 p. 2599). | Board uses USB per ADR-0001; add/confirm bias network. |
| NRST (T7) | unconnected | No internal pull-up; application-dependent reset input (`DS60001476E` Table 69-4 p. 2601). Power-up requires NRST high ≥1 ms after the last supply is established; power-down requires NRST low before supply removal (§8.2–8.3 pp. 54–55). Pin rail is VDDBU (`DS60001484B` p. 36). | Add reset source/pull-up and wire sequencing; note Table 69-4's restriction on using VDDBU as pull-up in battery-backed designs. |

### Sequencing constraints (SAMA5D2 DS60001476E, rev. 09/2020)

- **“Established” definition and ramp distinction:** DS60001476E Table 8-2 note 1 (p. 54) defines an **established** supply as one that has reached **90% of its final value**. “Turn-on” is the start of a supply ramp, not the 90% point. Consequently, ramp times must be accounted for when mapping t1/t2 to actual rail waveforms: t1 constrains when Group 1 starts ramping, while t2 is measured between 90% points.
- **Group 1 (core):** VDDCORE, VDDUTMIC, VDDHSIC, VDDPLLA. Delay from the first Group 1 established supply (first Group 1 rail to reach 90% of final) to the last Group 1 established supply **t2 ≤ 1 ms** (Table 8-2 p. 54).
- **Group 2 (periphery):** all other supplies except VDDFUSE, including VDDANA, VDDOSC, VDDUTMII, VDDAUDIOPLL, VDDIOP0/1/2, VDDISC, VDDSDMMC, VDDIODDR (DDR2 case) and VDDBU when no backup battery is present. No specific order or timing among Group 2 supplies; delay from the last Group 2 **established** supply (90% of final) to the **first Group 1 supply turn-on** (start of ramp, not first Group 1 established supply) **t1 ≥ 0 ms** (Table 8-2 p. 54). Thus the last Group 2 supply must reach 90% before any Group 1 rail begins to rise; the Group 1 ramp time then runs until that rail reaches its 90% established point and contributes to the t2 window.
- **VDDBU / VDDFUSE:** if VDDFUSE is powered, turn-on delay from VDDBU established to VDDFUSE **t3 ≥ 1 ms**; on power-down, VDDFUSE must be removed before any other supply (before or after asserting NRST). Table 69-1 says VDDBU “Must be established first” (p. 2595), while §8.2 explicitly classifies VDDBU as Group 2 when there is no backup battery and permits no specific order among Group 2 supplies. ADR-0003 resolves this no-battery case by sourcing VDDBU from Buck1/+3V3 and requiring it established before Group 1 turn-on; ticket 05/bench evidence must verify that timing and the VDDBU slope/ripple limits. If verification fails, halt and reopen the source/sequence decision.
- **Power-up reset:** NRST must go high **tRSTPU ≥ 1 ms** after the last established supply (Table 8-2 p. 54). Current NRST is unconnected.
- **Power-down:** assert NRST low; after NRST assertion the supplies may be removed in any order with no specific timing (Table 8-3 p. 55), subject to the VDDFUSE rule above.
- **DDR2 applicability:** `DS60001484B` §8.2.1 p. 41 explicitly points this DDR2 SIP to the SAMA5D2 power-up/down sections. The “Important: supersedes …” note in §8.2.2 applies only to the LPDDR2 SIP.
- **Interrupted/unpowered rails:** because only VDDFUSE may be left unpowered during operation (§8.2 p. 53), leaving VDDHSIC, VDDUTMIC, VDDUTMII, VDDPLLA, VDDBU, VDDSDMMC or any DDRM supply unpowered is not an approved omission.

### Handoff status after ADR-0003

1. **Source and rail assignment:** the human source decisions are recorded in [ADR-0003](../../../docs/adr/0003-rail-assignment.md). Ticket 05 may implement them; the baseline schematic remains unchanged until then.
2. **`3.3V` vs `+3V3`:** ticket 04 approved an explicit electrical merge from Buck1 `+3V3`, including microSD J3.4 and the associated U1 3.3 V domains. This is not permission to rely on symbol spelling alone.
3. **VDDSDMMC / PA0–PA10:** ticket 04 selected 3.3 V operation from Buck1 for VDDSDMMC, PA0–PA10 and microSD J3.4. Ticket 07 must still verify microSD/BT signaling behavior and the boot path.
4. **DDR2 support:** tie all DDRM_VDD/VDDL/VDDQ balls to VDDIODDR 1.8 V, ground all DDRM_VSS/VSSDL/VSSQ balls, add per-ball decoupling, and provide DDR_VREF = VDDIODDR/2. Confirm ODT tie and symbol-name aliases.
5. **USB/analog references:** VBG (USB bias), VDDUTMIC/VDDUTMII/VDDHSIC power, VDDOSC 3.0–3.6 V requirement (USB in use), ADVREF (ADC used or tie to GNDANA), and NRST reset pull-up/sequencing all remain open.
6. **Fuse/secure mode and backup:** ticket 04 selected fuse-reading-only VDDFUSE through 100 Ω to ground and no active backup battery. VDDBU is assigned to Buck1/+3V3 as Group 2 under the no-battery sequencing case; implementation must verify its limits and Group 2 establishment before Group 1 turn-on. Any future battery or fuse-programming supply needs a new decision.
7. **Decoupling:** every U1 supply ball lacks local decoupling at `e3b2f2f`; `DS60001484B` §8.1 requires 100 nF minimum on each supply ball, with the MPU's additional bulk/filter values. This is handed to ticket 06 after ticket 05 implements the approved supply paths.

Tickets 03 and 04 are resolved. Ticket 05 is the next gate for the approved connectivity changes; no connectivity or footprint changes were made in this ticket.

## Comments

- 2026-12-29 · Claimed and completed the SiP supply-pin map at `e3b2f2f` (2026-12-29). Corrected package to BGA289, mapped all 45 supply and 44 ground balls, documented missing sources (`3.3V`, VDDCORE, VDDIODDR, DDRM rails), unpowered USB/core/backup rails, missing decoupling, and sequencing constraints. [Return to the map](../map.md)
- 2026-12-29 · Review correction: clarified DS60001476E Table 8-2 (p. 54) definitions. `t1` is measured from the last Group 2 established supply (90% of final) to first Group 1 supply turn-on, not to first Group 1 established supply; `t2` is first-to-last Group 1 established supply. Ramp times therefore count between turn-on and 90% points. [Return to the map](../map.md)
- 2026-12-29 · Integration update: source assignments, VDDBU’s no-battery Group 2 treatment, DDR2/Buck2, Buck4 isolation and permitted net changes are now recorded in [ADR-0003](../../../docs/adr/0003-rail-assignment.md). Ticket 05 implements these paths; ticket 06 remains responsible for decoupling. [Return to the map](../map.md)
