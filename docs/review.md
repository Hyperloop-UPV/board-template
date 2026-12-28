# Design review

## Repository setup

Grant `@Hyperloop-UPV/ecad-reviewers` write access so GitHub recognizes
the owners of `/.github/`. Run **Board parts** and **Board review** on an initial
PR. Protect `main` with required PRs, one independent approval, code-owner
review, dismissal of stale approvals, up-to-date branches and both required
GitHub Actions checks: **Verified parts** and **Board review / KiCad checks**.
Select the check names reported by the first PR. Keep required checks active and allow
merge commits. Import [`../.github/rulesets/main.json`](../.github/rulesets/main.json)
and confirm the effective rules on each generated repository; a template file
does not provision organization or repository settings.

Follow the [library's board guide](https://github.com/Hyperloop-UPV/ecad-library/blob/main/docs/boards.md)
for pin changes, draft parts and validation of the check. The workflow pins
its trusted verifier separately from the design dependency. Review changes
to either pin explicitly. Every referenced part must be published and
approved, including DNP, BOM-excluded, PCB-only and schematic-only parts.

The development baseline requires a schema 2 ECAD release manifest.
Before distributing a template, run `hw library update <approved-tag>`
and commit the attested gitlink. The old v0.2.0 pin cannot pass this gate.
Keep board review and manufacturing on the same reviewed tooling SHA.
Run `uv run --locked python -m ci.native_smoke ../board-template ../ecad-library`
from that exact tooling checkout against the committed template. This local
test exercises the caller contract; **Verified parts** separately verifies
the release and its attestation online.

## Review a stable snapshot

1. Use ordinary short-lived Git branches that suit the team. `develop` and
   `review/*` are optional collaboration conventions, not required branches.
   Coordinate before concurrent PCB edits. Keep the submodule at a release.
   During development `hw library add` copies draft assets into tracked
   board-local `design/drafts/` files. Commit and share those files; no
   authoring-library branch or submodule overlay is needed by reviewers.
2. WIP pull requests targeting non-main branches and pushes to `review/*`
   validate tracked `design/drafts/` assets as provisional. A PR targeting
   `main`, merge queue or main push is strict. After publication,
   run `hw library update <tag>` and review the staged pin. Promote each
   released part individually in KiCad, keeping pending snapshots intact;
   remove a local snapshot only after its schematic and PCB use the released
   library identity. Pull requests targeting `main`, merge queues and pushes
   to `main` are strict and reject every remaining draft snapshot.
   Once the dependency is published and pinned, open the PR to `main` from the
   branch containing the exact review snapshot. A separate frozen review branch
   is optional.
3. Put requested corrections on the PR branch and rerun checks. Merge through
   the protected `main` rules. If a separate development branch is used,
   merge `main` back according to the team's ordinary Git workflow.

When a change affects acceptance, review the affected
[requirement IDs](requirements.md) and their verification procedures in the
same PR. Check that the procedure can distinguish a pass from a failure
under the stated conditions.

## Inspect a review artifact

Push a `review/*` branch to run **Board review** on that snapshot. The
workflow runs again on the proposed merge commit for a PR, on merge queue
entries and on `main`. You can also run it from Actions. Check `review.json`
for the exact board, tooling and library commits before commenting.

Open the workflow run and download `board-review-<commit>-<attempt>` within
14 days. The artifact includes `schematic.pdf`, `pcb.pdf`, `bom.csv`,
`requirements-bom.json`, `positions.csv`, `erc.json`, `drc.json` and
`review.json`. The requirements BOM preserves one component per reference,
including custom schematic requirements; it is a preview, not an order.
Mechanical, graphical and electrical catalogue artifacts are excluded from the requirements BOM and
placement positions.
The root contains
the base design. Each named KiCad variant has its own PDFs and CSVs under
`variants/<name>/`. The PCB pages
show copper layers from top to bottom, then front and back silkscreen and
fabrication layers. `Edge.Cuts` appears on each page. The drawings are
review previews; never send this artifact as an order.

Design errors fail the check and still produce review files when KiCad
can read the project. Warnings and exclusions are counted for review.
Provisional draft parts are named in the WIP `review.json`; approval remains
unverified until the part is published and the board passes the strict check.
Only the unassigned upstream template may pass with its missing outline.
On a new board draw the outline before requesting a passing review.
No supplier is required. If a manufacturing profile was adopted, the job
also checks that the board inputs and managed KiCad settings still agree.

The [caller](../.github/workflows/board-review.yml) pins the reusable
workflow and its CLI together. Review a proposed pin update in a PR.
Keep the independent parts verifier enabled.

## Electrical and layout checks

Save in KiCad and run `hw check` from the repository root for ERC, DRC and
schematic–PCB parity. `hw export` generates PDFs, CSVs and
`requirements-bom.json` in `build/`.
`hw export --variant Lab` writes the selected set to `build/variants/Lab/`.
Local work can include restored component drafts. The shared job requires
the clean library at the committed pin. To run the electrical checks
directly with KiCad 10, substitute the project name:

```sh
mkdir -p build
kicad-cli sch erc --severity-all --format json -o build/erc.json design/Board.kicad_sch
kicad-cli pcb drc --refill-zones --schematic-parity --severity-all --format json -o build/drc.json design/Board.kicad_pcb
```

Inspect the reports. During development, identify unfinished layout work
explicitly in the PR. Resolve electrical conflicts and explain each individual
exclusion with evidence for review. Before fabrication, require a valid
outline, complete routing, schematic–PCB parity, resolved errors, reviewed
warnings and exclusions, and confirmed manufacturing limits. Replace
`--severity-all` with `--severity-error --exit-code-violations` to fail on errors.
