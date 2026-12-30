# SBC ATSAMA5 work plan

**Start with [the ticket map](.scratch/board-bringup/map.md).** At `e3b2f2f`, the KiCad project had 264 nets and 173 ERC findings. The PCB was a placeholder. The first release blocker is the supply design. This plan authorizes planning and tracking only. Physical production and purchases require separate approval.

| Milestone | Tickets | Evidence to advance |
| --- | --- | --- |
| 1 · Connectivity checkpoint | [Baseline](docs/agents/verification.md) | Reproduce Phase 1 before comparing changes. |
| 2 · Power and boot | 01–07 | Approved rail matrix, traced supplies, decoupling and boot checklist |
| 3 · Peripherals | 08–12 | USB, wireless, Ethernet and header reviews plus an ERC disposition for every finding |
| 4 · Sourcing | 13 | Verified ordering codes and footprint drawings |
| 5 · PCB | 14–16 | Approved constraints, placement review, routing checks and fabrication review |
| 6 · Bench | 17 | Measured results on an identified board revision |

## First handoff

Dispatch 01, 02 and 03 to separate read-only agents. Each writes only its own ticket. An integrator reconciles evidence into 04 with the owner. Never bridge the two digital supply names based on spelling. Later tickets may be logically independent and still need serialized sheet edits.

Use the [spec](.scratch/board-bringup/spec.md) for scope, [AGENTS.md](AGENTS.md) for conventions and the [verification guide](docs/agents/verification.md) for checks. Record progress in the tickets so this roadmap can stay stable.
