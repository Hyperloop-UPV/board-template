# Assembly

Document repeatable assembly steps, orientation checks, tooling, special
processes and inspection criteria here. Identify affected revisions and
variants. Link to the release BOM and placement drawings.

Define the bill of materials, population variants and DNP in KiCad.
Every item needed in the BOM gets a shared-library schematic symbol.
For a separately fitted item without a PCB placement, select **Exclude
from board** and leave **Exclude from bill of materials** and **Do not
populate** off. Keep the approved component fields intact. For a
replaceable fuse, place the holder on the PCB and use the approved
schematic-only fuse symbol for the fuse itself.

Use the **HLUPV Assembly** BOM preset in the schematic editor or run
`hw export`. For a named variant, use `hw export --variant Lab`.
Review the matching BOM and placement file together. A component fitted
by hand can appear in the BOM without a placement row.

Apply a human-readable serial to each unit. Record actual fitted parts,
substitutions, deviations and repairs against that serial in the portal.
