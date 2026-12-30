# ADR-0003 · Power rail assignment and DDR2/backup strategy

Accepted on 2026-12-29 by the owner/integrator. Reopened and corrected on 2026-12-29 after senior review, before ticket 05 may start.

## Context

Ticket 02 mapped the ATSAMA5D27C-D1G-CU BGA289 DDR2 SiP supply and ground balls. Ticket 03 found the populated `MCP16502TAC-E/S8B` to be AC/LPDDR2-targeted: its Buck2 guidance does not permit the DDR2 1.8 V assignment, while this DDR2 SiP requires 1.8 V on VDDIODDR and all DDRM supply balls.

At the baseline, Buck2/L2 output is named `+1V2`; Buck4/L4 output and OUT4 sense are named `+1V8`. Both are unloaded. The AA variant defaults Buck4 off. The baseline also has unsourced U1 supplies, disconnected reset/control pins, isolated `3.3V` and `+3V3` nets, and no I²C pull-up source.

## Decision

1. Replace the populated PMIC variant with **MCP16502TAA-E/S8B**. Use the AA ordering form `MCP16502TAA-E/S8B`, not the current AC variant.
2. Target up to **500 MHz** processor operation. At this target, VDDCORE is **1.20–1.32 V**, 1.25 V typical. The Buck3 setpoint is 1.25 V. Apply the separate data-sheet limits for VDDPLLA, VDDUTMIC and VDDHSIC; they are not all interchangeable with the VDDCORE limit. VDDCORE ripple is at most 15 mVrms and its minimum slope is 1.3 V/ms.
3. Set **SELV2 High** for Buck2 at 1.8 V. Buck2 is the sole source for VDDIODDR and all DDRM_VDD/DDRM_VDDL/DDRM_VDDQ balls. Assign its output a distinct net name, **`+1V8_DDR`**. Migrate the existing Buck2 output path from `+1V2` to `+1V8_DDR` when implementing this decision.
4. **Keep Buck4 electrically isolated from the DDR supply.** The existing `+1V8` net belongs to Buck4 (SW4 → L4 → `+1V8`, with OUT4 sensing `+1V8`). Rename/contain that output on a separate unused net such as **`+1V8_B4_UNUSED`**, including its OUT4 sense, L4 and C13 network. Do not connect this net to `+1V8_DDR`, VDDIODDR, any DDRM supply, or any other load. The AA variant's OUT4 is off by default; preserve that default. Do not leave ambiguous `+1V8` labels that could join the outputs.
5. Set **SEVL1 Low** for LDO1 at 1.8 V, but leave LDO1 unloaded and unused in normal operation. It is not the VDDBU source and does not power VDDFUSE.
6. Buck3 supplies the core Group 1 rails:
   - VDDCORE
   - VDDPLLA
   - VDDUTMIC
   - VDDHSIC

   Set Buck3 to 1.25 V. Verify each rail against its own range, ripple and ramp limits.
7. Buck1 is the 3.3 V source for `+3V3`. Merge the unsourced `3.3V` net into `+3V3`; after merging, it may feed microSD J3.4 and the associated PIO bank. Implement the merge as an explicit electrical connection, not only a symbol rename.
8. Use Buck1/+3V3 for VDDBU at 3.3 V. There is no backup battery in this design. Under SAMA5D2 `DS60001476E` §8.2, when no battery is present VDDBU is part of Group 2, whose supplies have no specific order/timing requirement among themselves; all Group 2 supplies must be established before Group 1 turn-on. This resolves the Table 69-1 “must be established first” note for this no-battery configuration as a Group 2-before-Group 1 requirement. Confirm in implementation/bench evidence that VDDBU reaches 90% before Group 1 turn-on, meets its 1.65–3.6 V range, 2.4 V/ms minimum slope and 30 mVrms maximum ripple. If it does not, stop and return the source/sequence design to ticket 04 rather than proceeding with an out-of-spec rail.
9. Optional future backup may be considered only by a new decision. No battery/header connection may directly parallel or back-feed the active Buck1-derived VDDBU/+3V3 source; isolation and source switchover must be decided first. This ADR does not authorize an active backup path.
10. Keep FB1 as the filtered Ethernet branch `+3V3A`. Permitted 3.3 V-domain sources are:
    - Buck1/+3V3 for VDDIOP0, VDDIOP1, VDDIOP2, VDDISC and VDDSDMMC
    - Buck1/+3V3 for VDDANA, VDDOSC and VDDAUDIOPLL
    - Buck1/+3V3 for VDDUTMII
    - Buck1/+3V3 for VDDBU and microSD J3.4
    - FB1/+3V3A for Ethernet LAN8742A and its approved loads

    Exact analog filtering remains ticket 05/06 implementation work; this ADR approves retaining FB1 but does not approve a ferrite/bead value or additional filter topology.
11. VDDFUSE remains read-only with R5 at 100 Ω to ground. It is not an active 2.5 V supply. Any fuse-programming or Secure-mode supply requires a later decision for a switched, sequenced 2.5 V source.
12. Tie DDRM_VDD, DDRM_VDDL and DDRM_VDDQ/DDRM_VDDLQ to VDDIODDR at 1.8 V. Tie DDRM_VSS, DDRM_VSSDL and DDRM_VSSQ to the system ground plane.
13. AA default startup sequence is Buck1 at step 1 (`OUT1-SEQ 0x09`, 0.5 ms start delay), Buck2 at step 2 (`OUT2-SEQ 0x1D`, 8 ms after step 1 completion), and Buck3 at step 3 (`OUT3-SEQ 0x2C`, 4 ms after step 2 completion); Buck4 is disabled by default. LDO1 is enabled by default in step 1 but remains unloaded under this decision. Preserve and verify the PMIC sequence against the SAMA5D2 requirements: all Group 2 rails, including Buck2 DDR and VDDBU, reach established state (90% of final) before Buck3/Group 1 turn-on; first-to-last Group 1 established points are no more than 1 ms apart; NRST goes high no earlier than 1 ms after the last established rail. Account for rail ramp times, not just PMIC sequence-step delays.
14. Connect NRST, PWRHLD, nRSTO and nSTRT according to the verified PMIC/MPU pin functions before the PMIC is considered operable. PMIC I²C pull-ups connect to the approved 3.3 V bus, not SVIN or an isolated net. The PMIC open-drain reset and MPU reset pull-up implementation must preserve the NRST timing requirement.
15. Protection/limits: no 5 V may reach SAMA5D2 PIOs or any 3.3 V-only domain. PMIC buck channels are 1 A rated and LDO1/LDO2 are 300 mA rated; these ratings do not replace the missing board load/thermal budget. Preserve the PMIC's specified input range and local input/output decoupling. Upstream input fuse/overvoltage protection, load margin, thermal performance and exact passive ratings remain unresolved; do not infer their adequacy from this ADR.

## Consequences

- The `MCP16502AC-E/S8B` ordering part must be replaced with `MCP16502TAA-E/S8B`.
- The DDR2 rail is sourced only by Buck2, named `+1V8_DDR`. The existing Buck4 `+1V8` path must be renamed/contained as an unused, separate Buck4 output network. Never join the two nets.
- Ticket 05 is authorized to make only the schematic changes listed in “Permitted net changes for ticket 05” below. This is not authorization for PCB/footprint changes, parts purchasing, fabrication or board power-up.
- VDDBU is sourced from Buck1/+3V3 with no battery, and is treated as Group 2. No optional battery or direct backup-header connection is authorized.
- LDO1 remains set to 1.8 V by SELVL1 Low but has no normal-operation load. VDDFUSE remains read-only at 100 Ω to ground.
- The DDR2 memory supply and returns become explicit 1.8 V/system-GND domains.
- All U1 core, PLL, USB, I/O, analog, oscillator, backup and DDR supply balls remain required unless separately resolved; VDDFUSE alone may remain unpowered for read-only behavior.
- A 500 MHz-capable claim is conditional on measured rails meeting the VDDCORE 1.20 V minimum/1.25 V typical target, each other rail's individual limits and all required timing/ripple/slope limits.

## Remaining limits

- Actual rail load current, PMIC switching loadability and thermal behavior require the ticket 05/06 rail budget and measurements.
- L1–L4 ratings, FB1 rating, capacitor voltage/DC-bias derating and upstream USB input protection remain unresolved.
- Exact reset pull-up value/domain, nRSTO network and PMIC control topology require schematic pin verification before implementation.
- The ADC `ADVREF`, DDR_VREF divider, ODT strap and USB VBG network remain implementation details from ticket 02/06; this ADR does not invent values for them.
- Whether to add an isolated future backup connector/source, and its isolation and switchover circuitry, is unresolved and requires a new decision.

## Evidence

- Ticket 02: SiP BGA289 supply/ground map and sequencing constraints; `DS60001476E` §§8.1–8.3, Table 8-2 and Table 69-1.
- Ticket 03: exact PMIC audit; Microchip `DS20006275B` rev B, especially §§4.3.5–4.3.6, Table 4-15 pp. 66–67, application sequencing defaults and product identification p. 85 (`T` tape-and-reel, `AA` option, `E` temperature grade, `S8B` package). Ordering availability remains for ticket 13 to verify.
- DDR2 SiP: `DS60001484B` §8.2.1, p. 41.
- SAMA5D2 500 MHz core/VDDBU electrical characteristics: `DS60001476E` p. 2517.
- SAMA5D2 no-battery Group 2 treatment and sequencing: `DS60001476E` §8.2 and Table 8-2, pp. 53–54.
- Owner/integrator decision and senior-review correction: ticket 04, 2026-12-29.

## Permitted net changes for ticket 05

- Replace U3 exact PMIC variant/ordering assignment with `MCP16502TAA-E/S8B`.
- Rename/migrate the existing Buck2 output path from `+1V2` to `+1V8_DDR`; connect only approved VDDIODDR/DDRM supply loads to that Buck2 net.
- Rename/contain Buck4 SW4/L4/OUT4/C13 output as `+1V8_B4_UNUSED` (or an equivalently unique unused net name); do not connect it to DDR or any load, and preserve AA OUT4-off-by-default behavior.
- Merge `3.3V` into `+3V3` from the Buck1 source only, with no 5 V exposure to PIO pins.
- Connect approved Buck1/Buck2/Buck3 loads, including VDDBU on Buck1/+3V3 and Group 2/Group 1 assignments above.
- Keep `+3V3A` as the FB1 Ethernet branch unless a later accepted decision supersedes it.
- Connect all DDRM return balls to system ground.
- Add/reset/start/hold/I²C connections consistent with the timing and pin-function requirements above.
- Do not connect a battery or backup header directly to VDDBU/+3V3; do not activate VDDFUSE.
- Preserve U1, radio, microSD, Ethernet, USB and existing I²C signal names unless separately approved.
