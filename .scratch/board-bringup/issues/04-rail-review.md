# 04 · Approve the rail assignment

Status: ready-for-human

State: resolved

Owner: opencode

Type: grilling

Blocked by: 02, 03

Scope: Owner and integrator, decision record only

## Outcome

Which supply feeds each domain and which nets must remain isolated?

## Work

Reconcile both audits. Cover 3.3V, +3V3, +3V3A, VDDSDMMC, J3, Bluetooth I/O, core, DDR and backup. Identify any switching or filtering required.

Read the [spec](../spec.md) and [verification guide](../../../docs/agents/verification.md). Read prerequisite answers from [02](02-sip-rails.md#answer), [03](03-pmic.md#answer).

## Acceptance

- [x] Record an approved numbered ADR with per-domain source, limits, sequencing, protection and explicit permitted net changes. Leave disputed rows unresolved.
- [x] Record the human decision or measurements, date and remaining limitations.

## Answer

Reopened and corrected on 2026-12-29 after senior review. ADR-0003 now records:

- `MCP16502TAA-E/S8B`, replacing AC for the DDR2/500 MHz design.
- At 500 MHz, VDDCORE is **1.20–1.32 V**, 1.25 V typical. Other core-group rails retain their individual limits.
- Buck2 SELV2 High is the sole DDR 1.8 V source, on `+1V8_DDR`; the existing Buck4 `+1V8` output is explicitly isolated as `+1V8_B4_UNUSED`, has no loads, and remains off by AA default.
- Buck3 at 1.25 V supplies the core group.
- Buck1 `+3V3` supplies the approved 3.3 V domains, the explicitly merged former `3.3V` microSD branch, and VDDBU.
- With no backup battery, VDDBU is a Group 2 supply; it must meet voltage/slope/ripple requirements and be established before Group 1 turn-on. AA startup sequencing and NRST timing are recorded in the ADR.
- SELVL1 Low selects 1.8 V LDO1, which remains unloaded in normal operation. VDDFUSE remains read-only at 100 Ω to ground.
- Ticket 05 has bounded schematic authorization only for the ADR-listed net changes. It does not authorize PCB/footprint changes, purchasing, fabrication or power-up.

Remaining limitations: load/thermal measurements, passive ratings/filter values, upstream input protection, reset implementation, DDR reference/ODT and USB bias network remain for later tickets/evidence. No schematic or PCB changes were made here.

Evidence: [ADR-0003](../../../docs/adr/0003-rail-assignment.md).

## Comments

- 2026-12-29 · Claimed and completed ticket 04 as a human decision record. The owner/integrator approved AA, 500 MHz operation, Buck2 SELV2 High, SELVL1 Low, 3.3 V rail merge, no active backup battery, fuse-reading-only VDDFUSE, reset/control sequencing and the permitted net changes. Recorded [ADR-0003](../../../docs/adr/0003-rail-assignment.md); no schematic or PCB edit was made.
- 2026-12-29 · Reopened after senior review found the 500 MHz VDDCORE minimum incorrect, Buck2/Buck4 output ownership ambiguous, VDDBU source/sequence unspecified, contradictory schematic authorization, and ineffective whitespace verification of untracked docs. Corrected the VDDCORE range; assigned Buck2 to a unique `+1V8_DDR` net and isolated Buck4 as unused; assigned VDDBU to Buck1/+3V3 under the no-battery Group 2 sequence; reconciled the implementation authorization. Ticket 05 remains unclaimed and was not started.
- 2026-12-29 · Re-resolved after updating ADR-0003 and the 02/03 handoffs. Ticket 05 is now unblocked for the explicitly scoped schematic work, but has not been claimed or started in this session.

[Return to the map](../map.md)
