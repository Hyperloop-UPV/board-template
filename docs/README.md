# Design notes

Explain the board's purpose, constraints and interfaces here. Record
acceptance limits in [Board requirements](requirements.md). Link to the
relevant sheet, drawing or procedure wherever it already owns a fact. For
a consequential choice, record the problem, options considered, decision,
consequences and evidence in a short note under `decisions/`. Update it in
the same PR as the design.

## Engineering calculations

When a calculation informs a design choice, record the inputs and units,
assumptions, source or tool, result, and decision in the design notes.
Use KiCad's PCB Calculator or an existing calculator when it fits. Keep
the inputs and result with the board so the calculation can be reviewed
without reopening the tool. KiCad owns the selected component values;
link to the circuit rather than maintaining a second list.

## Identity

Use the next available ID within the family for a design that needs its
own maintenance history. For example, `LCU-02` identifies a design;
`CONTROL-3.1` describes a shared platform that several designs may adopt.
Document platform compatibility and exceptions with the affected revision.
Seasons belong to system integration.

| Change after release | Record |
|---|---|
| New fabrication definition, including copper or outline changes | Next PCB revision (`A`, `B`, …) |
| New assembly definition for the same bare board | Next assembly revision (`01`, `02`, …) |
| Repeatable population option | KiCad variant |
| Another order of the same fabrication files | Manufacturing batch |
| Rework on one prototype | That unit's history |

Place `${DESIGN_ID} REV ${PCB_REV}` on durable visible PCB artwork. Check
the resolved text in the fabrication plots. Mark connector functions, pin 1,
polarity and hazards where applicable. Reserve room for a legible unit
serial. The logo, development season and “Shaping the future” are optional.

## Schematic

- Use English, a 50 mil connection grid and sequential annotation. Preserve
  existing references after fabrication.
- A simple board can fit on one sheet. For larger designs, show the functional
  hierarchy on the root and put child files in `design/sheets/`, e.g.
  `input-protection.kicad_sch`. Use explicit hierarchical connections across
  blocks, including independent supplies and returns.
- Use `SPI1_MOSI`, `RESET_N`, `CAN1_H` / `CAN1_L` and `USB_D_P` / `USB_D_N`
  as naming examples. Check pair recognition before differential routing.
- Name rails `+3V3`, `+24V` and `GND`. Add a domain or stage when needed:
  `+5V_MASTER`, `+5V_SLAVE`, `+24V_PROTECTED`. Use separate ground names
  only for electrically distinct returns. Global power symbols connect
  across repeated sheets.

## Before layout

Choose **2, 4 or 6 copper layers**. Start by considering two for passive
adapters and simple electronics, four for embedded controllers. For power
electronics, choose based on the specific current paths, isolation and
thermal requirements. The template's two layers, 1.6 mm thickness and
0.20 mm minimum track width and clearance are starting values only.

Confirm the fabricator's service, capability document revision and stackup.
Set the physical stackup and fabrication limits in Board Setup. Use net
classes for routing defaults and the project's `.kicad_dru` for additional
enforced constraints such as rail-specific minimum widths. Record the
engineering basis for those constraints. A net class's preferred track width
alone does not enforce a minimum.

When switching suppliers, compare capabilities, retain electrical limits and
recheck clearance, via geometry, reference planes, impedance, thermal paths
and reused layouts. Check new or substantially changed rule conditions once
on representative geometry. Run DRC on the actual board after changes.
