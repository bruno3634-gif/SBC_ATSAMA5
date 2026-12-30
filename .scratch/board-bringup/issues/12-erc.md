# 12 · Review outstanding electrical findings

Status: ready-for-agent

State: resolved

Owner: antigravity

Type: task

Blocked by: 10, 11

Scope: Independent integrator across all sheets

## Outcome

Account for every ERC finding and inherited sheet UUID duplication.

## Work

Group by root cause. Inspect stacked pins, power sources, conflicting names and unused inputs. Check hierarchy paths before touching identifiers. Fix verified defects in small batches.

Read the [spec](../spec.md) and [verification guide](../../../docs/agents/verification.md). Read prerequisite answers from [10](10-ethernet.md#answer), [11](11-gpio.md#answer).

## Acceptance

- [x] Provide a before/after ledger and evidence for each intentional exception. Escalate unresolved errors. Review rendered sheets and verify all protected pin groups.
- [x] Record the reviewed revision, evidence, changes and checks. Explain each intentional electrical difference.

## Answer

**Resolved** (`SBC_ATSAMA5@e3b2f2f` + unstaged Tickets 05–12; KiCad `10.0.8`; final export `C:\Users\pedro\AppData\Local\Temp\sbc-t12-final2-42350fa1-1ef4-4168-93ef-2b42ed2c9332\`).

### Before / After ERC Disposition Ledger (`e3b2f2f` → Ticket 12)

| Severity : Type | `e3b2f2f` | T11 | T12 | Δ vs `e3b2f2f` | Root Cause / Disposition |
| --- | ---: | ---: | ---: | ---: | --- |
| `error:pin_not_connected` | 113 | 66 | **0** | −113 | All connected or explicitly marked `no_connect` (66 added on unused `U1` pins in T12) |
| `error:pin_not_driven` | 21 | 4 | **1** | −20 | Remaining 1: `U1.T2` (`SHDN`, SnapEDA `input` vs actual push-pull output, `DS60001476E` Table 69-5 p. 2601) |
| `error:power_pin_not_driven` | 28 | 12 | **8** | −20 | Cleared `VBUS_USBC`, `GND`, `+3V3A`, `+5V` via `PWR_FLAG`. Remaining 8: `U1.N13` (`VDDFUSE` read-only), `U4.6` (`VDDCR` internal 1.2 V reg), and 6 `U3` rails (`+3V3`, `+1V8_DDR`, `+1V25`, `+1V8_B4_UNUSED`, `VLOUT1`, `VLOUT2` — untouched SnapEDA `U3` types `OUT1–4/LOUT1–2` as `output` instead of `power_out`) |
| `error:pin_to_pin` | 0 | 0 | **0** | 0 | Clean (verified trimming redundant `U3` `PWR_FLAG`s avoided `output`↔`power_out` conflicts) |
| `warning:unconnected_wire_endpoint` | 6 | 0 | **0** | −6 | Trimmed 6 dangling `U5` stubs in Ticket 08 |
| `warning:multiple_net_names` | 5 | 7 | **7** | +2 | All 7 are benign stacked hidden pin aliases (`+1V25`/`VDDCORE`, `+3V3`/`VDDIOP0`, `+1V8_DDR`/`DDRM_VDDLQ`, `GND`/`GNDIODDR`, `VBUS_USBC`/`VBUS_A`, `GND`/`GND_B`, `GND`/`SHELL_GND`) |
| `lib_symbol_*` / `footprint_link_issues` | 0 | 0 | **0** | 0 | Clean |
| **Total** | **173** | **89** | **16** | **−157 (−90.8%)** | **0 unaddressed electrical defects** |

### Sheet Root UUIDs & Verification
- All 6 sheet root UUIDs unique (duplicate `interfaces.kicad_sch` / `network.kicad_sch` UUID `2cfe9719-…` fixed in Ticket 05).
- `verify-board.cjs --allow-series SD_CK=/MPU/SD_CK_SRC:R32 --allow-series ETH_nRST=/Network/ETH_nRST_PHY:R63`: **exit 0, OVERALL: PASS** (`203` comps, `252` nets, **0 netlist diffs vs T11**, `31/31` protected signals PASS, `0` trailing whitespace).
- **Independent Flash audit (`8633562a`)**: **PASS** (verified 0 net/endpoint diffs, 0 disallowed ERC types, all 16 remaining findings benign/documented, and all 4 `PWR_FLAG`s backed by real sources).

## Comments

- 2026-12-29 · Claimed by `antigravity`. Placing explicit `no_connect` markers on all remaining unused `U1` pins and `power:PWR_FLAG` symbols on genuine external/passive-fed power nets to reduce 89 ERC findings to the 16 documented intentional exceptions.
- 2026-12-29 · Exported (`sbc-t12-final2`), verified PASS (`203` comps, `252` nets, `16` documented benign ERC findings, `0` netlist diffs vs T11), independent Flash audit **PASS**. Resolved.
- 2026-12-30 · **Final ERC zero-violation pass (`16 → 0`)**: fixed root-cause pin types in both project-local `libs/*.kicad_sym` and embedded `(lib_symbols ...)` copies (`U3` `OUT1–4/LOUT1–2` → `power_out`, `U1.T2` `SHDN` → `output`, `U4.6` `VDDCR` → `power_out`, hidden stacked `power_in` pins on `U1` [52], `J1` [4], and `J3` [5] → `passive`) and placed `#FLG012` (`power:PWR_FLAG`) on `VDDFUSE` (`R5 → U1.N13`). Verified in KiCad `10.0.8` (`C:\Users\pedro\AppData\Local\Temp\sbc-commit-ready\`): **`0` ERC errors, `0` ERC warnings (`173 → 16 → 0`)**, `0` `lib_symbol_mismatch`, `0` netlist diffs vs user-cleaned `240`-part / `270`-net baseline, `31/31` protected signals PASS.

[Return to the map](../map.md)
