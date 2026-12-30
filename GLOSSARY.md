# Board glossary

| Term | Meaning in this project |
| --- | --- |
| SiP / MPU | U1, ATSAMA5D27C-D1G-CU processor with integrated memory. Use the SiP package pin table. |
| PMIC | U3, MCP16502TAC-E/S8B power management IC. Verify the suffix against the library and ordering data. |
| Ball / PIO / mux | A package pad, its programmable I/O name and the alternate peripheral function. Check all three together. |
| Rail | A supply network. `3.3V`, `+3V3` and `+3V3A` are distinct KiCad names. The analog rail uses FB1. |
| VDDSDMMC | U1.N8, the supply for the SDMMC0 I/O bank, including pins reused by Bluetooth. |
| SDMMC0 / SDMMC1 | The microSD path to J3 and the SDIO path to radio U2, respectively. |
| QSPI Flash | U11, SST26VF064BT-104I/MF (64-Mbit / 8 MB) on QSPI1_IOSET2 (PB5–PB10), isolated via J6 BOOT_DIS. |
| Radio | U2, ATWILC3000-MR110CA. UART labels use the module's perspective. Module TX goes to host RX. |
| PHY / RMII / MDI | U4 LAN8742A Ethernet transceiver, digital link to U1 and differential link to J5, respectively. |
| Magjack | RJ45 connector with integrated magnetics. J5 uses the HALO family. |
| Local / global label | A name shared within one sheet or across sheets. A power symbol can also connect sheets. |
| ERC / DRC | KiCad schematic electrical checks and PCB design-rule checks. Neither establishes working hardware. |
| BOM / MPN | Bill of materials and manufacturer part number. A family wildcard does not identify a purchasable part. |

[Decisions](docs/adr/README.md) · [Roadmap](ROADMAP.md)
