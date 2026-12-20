# Drawing sheets

The schematic and PCB use `HLUPV-A3.kicad_wks` by default (landscape,
A–D / 1–8). For A4 (A–D / 1–6), change the paper size in Page Settings
and select `${KIPRJMOD}/resources/HLUPV-A4.kicad_wks` as the drawing sheet
in the corresponding editor. Keep the same size across schematic sheets:
the drawing sheet selection applies to the whole schematic.

KiCad supplies the sheet title, number, total and paper size. The project
text variables supply the board identity, designer and PCB revision.
Keep `CHECKED_BY` and `DOCUMENT_DATE` at their draft defaults in source.
For an issued PDF, supply the independent reviewer's name and the ISO issue
date as export overrides. The GitHub review is the approval record.

The embedded stacked logo comes from Hyperloop UPV's identity artwork,
artboard 14. The print theme uses corporate navy `#20274C`, orange `#E65E0D`
and grey `#EDEEF0`. The lettering uses KiCad's stroke font.

Run `hw export` to generate both review drawings using an isolated copy
of the print theme. For a manual schematic export with the print colors,
run from the repository root in a POSIX shell. Adjust the project name after
initialization.

```sh
(
  export KICAD_CONFIG_HOME="$PWD/build/print-config"
  mkdir -p "$KICAD_CONFIG_HOME/10.0/colors"
  cp design/resources/HLUPV-Print.json "$KICAD_CONFIG_HOME/10.0/colors/"
  kicad-cli sch export pdf --theme HLUPV-Print -o build/schematic.pdf design/Board.kicad_sch
)
```

For monochrome output, use `--black-and-white`. PCB PDF exports need
`--include-border-title` to show the frame. Leave drawing frames out of
fabrication layers.
