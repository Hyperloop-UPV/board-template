# Manufacturing a board

## Preview locally

Save in KiCad, run `hw check`, then run `hw package`. Open the fabrication ZIP
in a Gerber viewer. Check the outline, copper, mask, silkscreen, drill
plating and alignment, and the permanent board ID and PCB revision in the
artwork. The ZIP is under `build/fabrication/`. PDFs, BOM and positions
are in `build/` for the base design and `build/variants/<name>/` for each
named KiCad variant. Previews do not require a selected fabricator.

The bare-board ZIP uses Gerber X2 and separate metric Excellon files with
KiCad's absolute origin. It contains neither stencil files nor assembly data.
Confirm the formats, process options, stackup and finish with the fabricator.
Confirm units, origin, rotations, bottom-side convention and which parts
need manual fitting with the assembler. Native position files are not a
supplier-specific placement format.

## Set up release approval

On each generated board repository:

1. Configure [protected `main` and its two required checks](review.md#repository-setup).
2. Enable **Immutable releases** under repository settings or inherit it
   from the organization.
3. Create the `manufacturing-release` GitHub Actions environment. Restrict
   it to `main`, add designated engineering reviewers, enable **Prevent
   self-review**. Use a repository plan
   that supports required environment reviewers.
4. In that environment, set `MANUFACTURING_SETTINGS_TOKEN` to a
   fine-grained token scoped to this repository with **Administration:
   Read-only**. The workflow uses it only to confirm immutability before
   publication; the job's `GITHUB_TOKEN` publishes the assets. Rotate the
   settings token when it expires.

## Stage and release from `main`

1. Adopt the actual fabricator's reviewed schema 3 profile (`hw profile apply`
   or the corresponding native settings). Record `qualification: qualified`
   only after checking the cited service and construction evidence. Commit
   it with the board requirements. Set the KiCad `PCB_REV` project variable
   and confirm the PCB title block uses `${PCB_REV}`. Record any limits
   on prototype use in the board's design notes.
2. Merge through design review. Wait for **Verified parts** and **Board
   review / KiCad checks** to pass on `main`.
3. In **Actions → Manufacturing release → Run workflow**, select `main`
   and enter the two-digit assembly revision. Leave **Publish** off for a
   staging-only run. Turn it on to request independent approval. Review the
   artifacts from the same run you intend to approve.
4. Download the candidate. Verify the fabrication ZIP and manufacturing
    assumptions, and review BOM, placement, drawings, build/test procedures,
    warnings and exclusions for the intended build. Verify the recorded
    supplier configuration (material, finish, copper, mask, panelization and
    any impedance options) against the intended order. Review the
   [board requirements](requirements.md) and available verification evidence.
   Identify tests that need built hardware and record any limits on
   prototype use while they are pending. In GitHub Actions, approve the
   `manufacturing-release` deployment only after reviewing these files.
   The publish job uploads the staged bytes without re-exporting.

The release holds the fabricator's ZIP, a dossier with the reviewed exports,
reports, manufacturing inputs and exact board and library sources, and a
manifest identifying the commits and file digests. Share only the appropriate
files and process instructions with each supplier. For a failed or rejected
publication, use a fresh dispatch and a fresh approval. If an upload failed
after creating a draft GitHub Release, have a maintainer resolve the draft
before retrying. Do not edit or replace a published release.
Candidate staging is all-or-nothing: a failed export does not leave a partial
`release-candidate/` directory. Dispatch a fresh run to retry; an existing
candidate path is never overwritten.

Staging checks the exact three caller workflows against the pinned tooling,
the effective required checks, and successful main push runs at the selected
commit. Keep the two reusable workflow SHAs aligned. Review any caller edits
in tooling as well. The manifest records the policy digest, workflow runs
and source identities. Publication adds `approval.json`, binding independent
environment approval to the staged manifest digest.

`requirements-bom.json` contains one row per populated BOM reference for
each variant, including off-board items and any record `purchase_spec`.
DNP and non-purchasable artifacts are omitted. Positions must be unique and
refer to populated, mounted items. Review `mounted_without_position`; staging
requires explicit native position exclusions for manual fits. The JSON is
`preview` locally and `staged` inside the dossier. Only the entire approved
immutable release authorizes use. Grouping and orders belong in the portal.

## Revisions and reorders

| Release | Meaning |
|---|---|
| `LCU-02-A-01` | First release of PCB revision A and all assembly variants |
| `LCU-02-A-02` | Revised assembly instructions or population; the same bare PCB |
| `LCU-02-B-01` | New PCB revision; its assembly numbering starts at `01` |

Start at A-01. Increment the latest assembly by one or the PCB by one and
restart at 01. The base and all named variants share one assembly revision. Changing one
variant advances that revision for the package. An assembly-only revision
compares the new native fabrication plots and construction to the preceding
release, ignoring export timestamps, and reuses the originally published
fabrication ZIP byte for byte. If the plots or construction differ, review the
change and use the next PCB revision. Reorder by downloading the already
published release and record the new manufacturing batch separately.
