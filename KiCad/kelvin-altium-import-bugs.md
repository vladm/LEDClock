# Kelvin: Altium import breaks connectivity and library links

- **Kelvin version:** 0.3.5, Windows 11 (`C:\Tools\Kelvin\app-0.3.5\bin\kelvin.exe`)
- **Sample design:** `Altium/`, kept locally and not in this repository (`Wall_Clock.PrjPcb`, `.SchDoc`, `.PcbDoc`, `.SchLib`, `.PcbLib`)
- **SHA-256:** SchDoc `1204591809b276aa2d9d6558de933e82ade8c2943dec1b51ff1b3097df8e0e7a`, PcbDoc `7310b0e5babd9957b506dcfd43014e30a2a77cc7146437ff3db110cf16fb56a1`

All bugs below were reproduced with `kelvin import` on a copy of the sample. Bug 1 gives the same result in the project open in the app. The Kelvin source was not read, so every cause marked "hypothesis" needs confirming.

| # | Severity | Bug |
|---|---|---|
| 1 | Critical | Junctions between two wire ends and a pin are dropped, which silently splits nets |
| 2 | High | Footprint links point to footprints missing from `<project>-import-fps` |
| 3 | High | Symbol libraries do not resolve after import |
| 4 | Medium | The board beside a `.SchDoc` is not found |
| 5 | Medium | CLI parity check fails because the schematic is not named after the project |
| 6 | Medium | `.PrjPcb` parameters are not imported as text variables |
| 7 | Low | Power symbols are left as `#PWR?` |
| 8 | Low | Four Altium layer kinds are unmapped |

## Setup

Work on a copy; never import into the sample folder. Run in Git Bash from an empty folder:

```bash
K=/c/Tools/Kelvin/app-0.3.5/bin/kelvin.exe
mkdir src && cp /path/to/LEDClock/Altium/Wall_Clock.{PrjPcb,SchDoc,PcbDoc,SchLib,PcbLib} src/
"$K" import src/Wall_Clock.SchDoc --to outB/B.kicad_pro --json   # schematic only
"$K" import src/Wall_Clock.PrjPcb --to outC/C.kicad_pro --json   # whole project
```

Both exit 0. Nothing in `notes` mentions bugs 1, 3, 5, 6 or 7.

## 1. Critical: junctions with two wire ends and a pin are dropped

**Actual.** The SchDoc has 61 junction records (`RECORD=29`); the output has 58. These three are missing:

| Altium X, Y | KiCad mm | What meets there | Result |
|---|---|---|---|
| 1630, 1000 | 414.02, 177.80 | 2 collinear wire ends + `+5` power port | `+5` port disconnected |
| 1650, 1000 | 419.10, 177.80 | 2 collinear wire ends + C1 pin 2 | C1 pin 2 disconnected |
| 1650, 950 | 419.10, 190.50 | 2 perpendicular wire ends + `GND` power port | Still connected, because the wires end there |

Altium has separate wires ending at each point: 1510→1630, 1630→1650 and 1650→1700 at Y=1000. The output has one merged wire, `(383.54 177.8) (431.8 177.8)`, which passes the two pins mid-segment with no junction. KiCad does not connect a pin there.

One Altium net becomes three:

- `+5`: everything except the pins below
- `Net-(M1-POS)`: C2.2, M1.4, M2.4, M3.4, M4.4, M5.4, M6.4, M7.4, MD6.4, MD7.4
- `unconnected-(C1-Pad2)`: C1.2

`Wall_Clock.PcbDoc` has all of these pins on `+5`. That is the ground truth.

**Expected.** Same connectivity as the source: pins on a junction stay connected.

**Pattern.** Every junction that survived has at least three wire ends. Every dropped one has exactly two wire ends plus a pin.

**Hypothesis.** A cleanup step after import counts only wires when deciding whether a junction is needed, perhaps because symbol pins are not placed or resolved yet. It removes the junction, then merges the collinear wires.

**Suggested fix.** Keep every imported junction that touches a pin, and never merge collinear wires across a pin. Or run the cleanup only after symbols and power ports are in place.

**Also worth adding.** When a board is imported too, compare pin groups per net between the schematic and the board, and put any split or merge in `notes`. Compare groups, not net names: Altium `NetH1_1` is KiCad `Net-(H1-IN)`. This would have caught the bug on this sample.

## 2. High: footprint links point to missing footprints

**Actual**, `.PrjPcb` import. `notes` says `Re-linked 43 imported footprint assignment(s) to library 'C-import-fps'`, but `C-import-fps.pretty` holds only three footprints:

```
0805 RESISTOR - MAXIMUM(MOST).kicad_mod
LED STRIP.kicad_mod
USB_C_ADAPTER.kicad_mod
```

- **Missing (9 symbols):** `C-import-fps:0805` (4), `CAPM3216X18N_1206` (2), `DIP14` (1), `MODULE_ESP32-C5` (1), `RTC PCF8563T` (1). After the rename in bug 5, ERC reports `Footprint '0805' not found in library 'C-import-fps'`. Before it, all 43 links report the library itself as missing. The imported board correctly uses `Wall_Clock:0805` and so on, from the copied `.PcbLib`.
- **Wrong case (34 symbols):** the schematic says `LED Strip`, `USB_C_adapter` and `0805 Resistor - Maximum(Most)`; the files and the board use upper case. Parity reports `footprint_symbol_mismatch`. On a case-sensitive file system these links would probably fail outright (not tested).

**Expected.** Each symbol has the same footprint ID as its part on the board, and that ID resolves.

**Suggested fix.** Take the ID from the matching board footprint instead of rewriting every link to `<project>-import-fps`. Match names case-insensitively and write one canonical case.

## 3. High: symbol libraries do not resolve

After a `.PrjPcb` import, ERC gives `lib_symbol_issues` for all 58 symbols. To see these messages, rename the schematic first (bug 5), or the CLI ignores the library tables. There are three separate faults:

1. **Power symbols (15).** They use `C-altium-import:+5_BAR` and `C-altium-import:GND_POWER_GROUND`. No such library is written or listed in `sym-lib-table`.
2. **`Wall_Clock` (43).** ERC says the library `was not found at '.../Wall_Clock.SchLib'`. The file is there, is identical to the source, and is listed with type `Altium`. `kelvin sym upgrade -o up.kicad_sym Wall_Clock.SchLib` converts it without errors (11 symbols).
3. **Names with `/` (6).** With the converted library in the table, `RES 0 OHM JUMPER 1/8W 0805` (4) and `RES 470 OHM 1% 1/4W 1206` (2) are still not found. The library converter writes `1_8W` and `1_4W`; the schematic keeps `1/8W` and `1/4W`.

With the converted library, the other 37 symbols resolve but report `lib_symbol_mismatch`. Cause not investigated.

**Expected.** Every imported symbol resolves to a library in the project.

**Suggested fix.** Write native `.kicad_sym` libraries on import, including one for the generated power symbols. Use the same name escaping in the schematic and library importers.

**Related.** A `.SchDoc` import writes no library tables at all, even with the `.SchLib` and `.PcbLib` beside it. Footprint fields are then bare names with no library, such as `0805`, and nothing in `notes` says so.

## 4. Medium: board beside the schematic is not found

Importing `src/Wall_Clock.SchDoc` with `src/Wall_Clock.PcbDoc` in the same folder gives:

```
No board was found beside the input; the project has a schematic only
```

The `kelvin.import` help says: "file is the schematic or the board; the other one is found beside it". The reverse works: importing `Wall_Clock.PcbDoc` also brings in the schematic.

**Expected.** Import the board too, or correct the help text and the note.

## 5. Medium: schematic file name does not match the project

`--to outC/C.kicad_pro` writes `C.kicad_pcb` but `Wall_Clock.kicad_sch`. The name is listed under `schematic.top_level_sheets` in `C.kicad_pro`, but the CLI does not follow it:

```bash
"$K" pcb drc --severity-all --schematic-parity -o C.drc outC/C.kicad_pcb
# Failed to fetch schematic netlist for parity tests.
```

Copying the schematic to `C.kicad_sch` makes parity run. Likewise, `kelvin sch erc Wall_Clock.kicad_sch` reports the project's libraries as missing from the configuration until the file is renamed.

**Expected.** Name the root schematic after the project, or make the CLI use `top_level_sheets`.

## 6. Medium: project parameters are lost

`Wall_Clock.PrjPcb` defines the title-block values as `[ParameterN]` entries, for example `PROJ_Title=WALL_CLOCK_ESP32-C5`, `SCH_Rev=B002` and `SCH_NumPages=2`. The imported `.kicad_pro` has `"text_variables": {}`, so ERC reports 8 `unresolved_variable` errors. DRC reports 121 more on the board, for `${PROJ_TITLE}`, `${PCB_REV}` and others. Some board variables, such as `${PCB_FILE_NAME_NO_PATH}`, are not project parameters and need separate handling.

The schematic uses upper case (`${PROJ_TITLE}`) while the project file uses mixed case (`PROJ_Title`), so names must be matched without regard to case. `DRAFT` is defined but empty and should resolve to an empty string.

**Expected.** Import the parameters into `text_variables`, using the names the schematic uses.

## 7. Low: power symbols are not annotated

All 15 power symbols have the reference `#PWR?`. ERC in the app reports 14 `duplicate_reference` errors and 1 `unannotated`.

**Expected.** Number them `#PWR01`, `#PWR02` and so on.

## 8. Low: unmapped layer kinds

`notes` contains four of these, for `TentingTop`, `TentingBottom`, `CoveringTop` and `CoveringBottom`:

```
Error: Unknown mapping of the Altium layer kind 'TentingTop'.
```

The effect on the board was not checked. Map the layers, or say in the note what was left out.

## Regression check for bug 1

Run after the setup above. It fails on 0.3.5.

```bash
"$K" sch export netlist -o outB/B.net outB/B.kicad_sch
python - outB/B.net <<'E'
import re, sys
text = open(sys.argv[1], encoding="utf8").read()
net = {}
for block in re.split(r'\(net\s*\(code', text)[1:]:
    name = re.search(r'\(name "([^"]*)"', block)[1]
    for ref, pin in re.findall(r'\(ref "([^"]*)"\)\s*\(pin "([^"]*)"', block):
        net[ref + "." + pin] = name
pins = ["C1.2", "C2.2", "MD6.4", "MD7.4"] + [f"M{i}.4" for i in range(1, 8)]
bad = {p: net.get(p) for p in pins if net.get(p) != "+5"}
print("FAIL" if bad else "PASS", bad)
sys.exit(bool(bad))
E
```

## Done when

- The regression check passes, and a small automated test covers a pin on a junction between two collinear wires, for both a power port and a component pin.
- After a `.PrjPcb` import, ERC has no `lib_symbol_issues` or `footprint_link_issues`, and neither ERC nor DRC has an `unresolved_variable` for a parameter defined in the project.
- `kelvin pcb drc --schematic-parity` runs on the imported project without renaming files, and no `+5` pad has a `net_conflict`.

## Not bugs

Parity also reports `net_conflict` for names that differ only in style (`DATA` and `/DATA`, `NetH1_1` and `Net-(H1-IN)`) and for unconnected pins. C4 is missing from the source board too, so its `missing_footprint` is correct. Other DRC results on the imported board were not triaged.
