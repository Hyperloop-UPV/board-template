# Design review

## Repository setup

Grant `@Hyperloop-UPV/ecad-reviewers` write access so GitHub recognizes
the owners of `/.github/`. Run the **Board parts** workflow on an initial
PR. Protect `main` with required PRs, one independent approval, code-owner
review, dismissal of stale approvals, up-to-date branches and the required
**Verified parts** check from GitHub Actions. Disable bypasses and allow
merge commits. Confirm the rules on each generated repository.

Follow the [library's board guide](https://github.com/Hyperloop-UPV/ecad-library/blob/main/docs/boards.md)
for pin changes, draft parts and validation of the check. The workflow pins
its trusted verifier separately from the design dependency. Review changes
to either pin explicitly. Every referenced part must be published and
approved, including DNP, BOM-excluded, PCB-only and hand-installed items.

## Review a stable snapshot

1. The primary designer pushes work in progress to `develop`. Coordinate a
   handoff before another designer edits the PCB. Keep the submodule at a
   release. During development `hw library add` records independent draft
   commits in `design/drafts.json`. Share the corresponding library branches
   before handing off and run `hw library sync` in the receiving checkout.
   A commit hash alone cannot transfer unpublished work.
2. After publication, run `hw library update <tag>` and review the staged
   pin and removal of the draft list. Resolve any differences in KiCad.
   Main rejects outstanding draft lists, even for unused parts.
   Once the dependency is published and pinned, branch `review/<topic>` at
   the commit to review. Open its PR into `main`. Continue on `develop`.
3. Put requested corrections on the review branch. Merge the reviewed work
   into `main` with a merge commit, then merge `main` back into `develop`.
   Keep independent review snapshots in order.

## Electrical and layout checks

The included GitHub workflow verifies parts. Save in KiCad and run `hw check`
from the repository root for ERC, DRC and schematic–PCB parity. To run these
checks directly with KiCad 10, substitute the project name:

```sh
mkdir -p build
kicad-cli sch erc --format json -o build/erc.json design/Board.kicad_sch
kicad-cli pcb drc --refill-zones --schematic-parity --format json -o build/drc.json design/Board.kicad_pcb
```

Inspect the reports. During development, identify unfinished layout work
explicitly in the PR. Resolve electrical conflicts and explain each individual
exclusion with evidence for review. Before fabrication, require a valid
outline, complete routing, schematic–PCB parity, resolved errors, reviewed
warnings and exclusions, and confirmed manufacturing limits. Add
`--severity-error --exit-code-violations` to fail either command on errors.
