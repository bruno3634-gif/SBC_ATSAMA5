# 01 · Reproduce KiCad checks

Status: ready-for-agent

State: resolved

Owner: opencode

Type: research

Blocked by: -

Scope: Read-only across SBC and libs

## Outcome

Can a clean checkout reproduce the electrical baseline?

## Work

Run the verification guide at the recorded revision. Check library resolution, duplicate identifiers and sheet paths. Record commands and any environmental differences.

Read the [spec](../spec.md) and [verification guide](../../../docs/agents/verification.md). This ticket can start independently. Write findings only in this ticket.

## Acceptance

- [x] Record net count, ERC categories, KiCad version and baseline commit. Explain discrepancies before using the results as a comparison.
- [x] Cite the reviewed revision, evidence locations and unresolved questions.

## Answer

Reproduced the electrical baseline from a clean tracked tree at `e3b2f2f2910254846dedfe3799b306055e60749e` with KiCad `10.0.8` on 2026-12-29.

- **Commands**: followed [verification guide](../../../docs/agents/verification.md) from the repo root; outputs kept in `C:\Users\pedro\AppData\Local\Temp\opencode\ticket01-baseline\` (`board.net`, `erc.json`, `schematic.pdf`). Netlist, ERC and PDF exports all exited 0; `git diff --check` clean.
- **Netlist**: 264 nets, 264 unique names, no duplicate net names. Exported sheet paths are `/MPU/`, `/Interfaces/`, `/POWER/`, `/Network/`, `/GPIO_USB/` under the root sheet.
- **ERC**: 173 violations = 162 errors + 11 warnings.
  - Errors: `pin_not_connected` 113, `power_pin_not_driven` 28, `pin_not_driven` 21.
  - Warnings: `unconnected_wire_endpoint` 6, `multiple_net_names` 5.
  - By sheet path: `/` 6, `/MPU/` 135, `/POWER/` 25, `/Network/` 3, `/Interfaces/` 3, `/GPIO_USB/` 1.
  - Counts and categories match the reference at `e3b2f2f` (264 nets; 162 errors; 11 warnings).
- **Library resolution**: all 28 `lib_id`s referenced by the schematics resolve (8 project custom libraries under `libs/` plus standard KiCad libraries); no missing-symbol/library failure in export or ERC.
- **Identifiers and sheet paths**: no duplicate UUIDs inside any sheet file and no duplicate net names. However, `interfaces.kicad_sch` and `network.kicad_sch` share the same file-local root UUID `2cfe9719-fc3a-483c-9c9a-8e42517a752c`; root sheet instance UUIDs are distinct, so exported paths remain separate. The duplicate root UUID is a pre-existing hygiene issue to track rather than a netlist failure.
- **Reference endpoint spot-check**: all rows of the guide's expected-endpoint table matched, including six `SD_*` pairs, SDIO `WIFI_SDIO_*`, `WIFI_RTC_CLK` U1.B10↔U2.J20, module-perspective BT/debug UART pairs, `ETH_nRST` U1.E2/U4.15/R21/C38, MDI U4↔J5 1/2/3/6, `+3V3A` FB1/U4/J5/decoupling, and I²C SCL/SDA. Confirmed the spec's starting evidence: U1.N8 is unconnected (`unconnected-(U1C-VDDSDMMC-PadN8)`) and J3.4 sits on `3.3V` with U1 input pins. `/Network/ETH_RBIAS` (U4.24+R20.1), `ETH_VDDCR`, `ETH_XTAL1` and `ETH_XTAL2` are local labels under `/Network/` as documented.
- **Environment/limitations**: tracked `SBC/` and `libs/` tree was unchanged at `e3b2f2f`; untracked planning files (`.scratch/`, `docs/`, `AGENTS.md`, `ROADMAP.md`, `GLOSSARY.md`) were present but do not affect the export. PDF is 6 A4 pages. No electrical or physical validation is claimed.
- **Open questions**: fix the duplicated Interfaces/Network sheet root UUID when a ticket next edits those files; use this revision/evidence as the comparison baseline for tickets 05+.

## Comments

- 2026-12-29 · Claimed and reproduced baseline at `e3b2f2f`; 264 nets, 173 ERC findings, KiCad 10.0.8. Found one hygiene issue: Interfaces/Network share file-local root UUID `2cfe9719-…`. [Return to the map](../map.md)
