# KiCad verification

Use KiCad 10 and the root project [SBC.kicad_pro](../../SBC/SBC.kicad_pro). Run from the repository root with the installed standard libraries and project-relative `libs/` available. A project opened in the editor may have unsaved changes. Coordinate with its owner.

## Repeatable export

Run once before editing and again after saving. Keep each printed output directory. With PowerShell and `kicad-cli` on PATH, or an explicit path to the executable, use the following commands.

```powershell
$cli = 'kicad-cli'
$out = Join-Path ([IO.Path]::GetTempPath()) ('sbc-' + [guid]::NewGuid())
New-Item -ItemType Directory -Path $out | Out-Null
Write-Output $out
git rev-parse HEAD
git status --short
& $cli version
& $cli sch export netlist --format kicadsexpr -o "$out/board.net" SBC/SBC.kicad_sch
if ($LASTEXITCODE) { throw 'Netlist export failed' }
& $cli sch erc --format json -o "$out/erc.json" SBC/SBC.kicad_sch
if ($LASTEXITCODE) { throw 'ERC export failed' }
(Get-Content "$out/erc.json" -Raw | ConvertFrom-Json).sheets.violations |
  Group-Object severity,type | Select-Object Name,Count
& $cli sch export pdf -o "$out/schematic.pdf" SBC/SBC.kicad_sch
if ($LASTEXITCODE) { throw 'PDF export failed' }
git diff --check
```

## Review the result

1. Compare each net name and sorted set of reference and pin pairs. Ignore export timestamps and net codes. Record added, removed and moved pins. Inspect splits and merges even when counts match.
2. Compare ERC by sheet, type, affected object and location. A successful export only means a report was written. Resolve library access failures before comparing counts. Investigate every new finding and distinguish stacked pin aliases.
3. Review the rendered pages at readable scale for labels, junctions, fields, connector polarity and title block collisions. Check the diff and retain only intended source changes.
4. Cite commands, tool version, revision and differences in the ticket. Keep portable findings there even when temporary files expire.

## Reference at e3b2f2f

KiCad 10.0.8 recorded 264 nets. The 162 errors comprised 113 unconnected pins, 28 undriven power pins and 21 other undriven pins. The 11 warnings covered six wire endpoints and five multiple-name findings. Interfaces and Network also inherited a duplicate sheet root UUID. These are comparison data, not release thresholds.

| Signal | Expected endpoints at the checkpoint |
| --- | --- |
| SD clock, command, DAT0–3 | U1 U13, N7, U14, T13, U15, U16 to J3 5, 3, 7, 8, 1, 2 respectively |
| Wi-Fi SDIO clock, command, D0–3 | U1 T17, R14, T16, T15, P9, P10 to U2 J22–J27 respectively |
| Wi-Fi RTC clock | U1 B10 to U2 J20 |
| Bluetooth TX, RX, RTS, CTS from module perspective | U2 J8–J11 to U1 R11, U17, P8, R10 respectively |
| Wi-Fi debug TX, RX from module perspective | U2 J16, J17 to U1 G3, F4 |
| PHY reset | U1 E2, U4 15, R21 and C38 |
| TX+, TX−, RX+, RX− | U4 21, 20, 23, 22 to J5 1, 2, 3, 6 with R24–R27 respectively |
| PHY analog supply | FB1 output, U4 1 and 19, J5 4 and 5, C33, C40–42 and R24–27 |
| I²C SCL / SDA | J4.5, R1.2, U1.P1, U3.6 / J4.3, R2.2, U1.L2, U3.5 |

The Network sheet uses local labels for ETH_RBIAS, ETH_VDDCR, ETH_XTAL1 and ETH_XTAL2. Resolve them under `/Network/` in the exported netlist. Check the rest of the inter-sheet signals through the root design.
