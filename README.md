# Hyperloop UPV · KiCad 10 board

One repository tracks one independently maintained design across fabrication
revisions. Install [Hardware Tools](https://github.com/Hyperloop-UPV/hardware-tooling#get-started)
and KiCad 10. Clone the board, switch to the branch you need and run these
commands from the board root with KiCad closed:

```sh
hw doctor
hw library sync
hw board status
```

For an existing design, confirm `state: matched` and open the `.kicad_pro`
shown under `project`. Repeat `hw library sync` after switching branches or
pulling changes. All physical parts come from the pinned
[shared library](https://github.com/Hyperloop-UPV/ecad-library).
Use **HLUPV_Blocks** in KiCad's Design Blocks panel for
[shared schematics and layouts](https://github.com/Hyperloop-UPV/ecad-library/blob/main/docs/design-blocks.md).
For component authoring or shared drafts, run
[`hw setup`](https://github.com/Hyperloop-UPV/hardware-tooling#work-on-components)
once before syncing. A release-only board can also use
`git submodule update --init`.
The [native workflow guide](https://github.com/Hyperloop-UPV/hardware-tooling/blob/main/docs/native-workflows.md)
covers fresh-clone recovery, offline handoff and review without requiring `hw`.

## First setup

For a **new design only**, use **Use this template** on GitHub, name the
repository after the lowercase assigned ID (e.g. `lcu-02`) and clone it.
Before opening KiCad, substitute the actual ID, name and designer below:

```sh
hw board init DEMO-01 --name "Example Controller" --designer "A. Designer" --dry-run
hw board init DEMO-01 --name "Example Controller" --designer "A. Designer"
git diff --cached
```

1. Review and commit the four staged project files on `develop`. Initialization
   restores the library and stages the project identity without pushing.
   If the library link is missing, have a maintainer restore the template pin.
2. Open the renamed `.kicad_pro`. Keep `PCB_REV` at `DRAFT` until preparing a
   fabrication baseline. Give each sheet a descriptive title in **Page Settings**.
3. Record the [board requirements](docs/requirements.md) and choose the
   [stackup and rules](docs/README.md#before-layout) before routing.
   The blank board deliberately has no outline. Its initial
   `invalid_outline` DRC error should disappear once you draw `Edge.Cuts`.
   Run `hw check` and `hw export` to check and preview the saved design.
4. Replace this setup section with the board's purpose and links to its
   engineering records. Set up [review protection](docs/review.md) on the
   new repository before accepting design changes.

## Working files

| Path | Contents |
|---|---|
| `design/` | KiCad project, schematic, PCB, custom rules and shared library link |
| [design/resources/](design/resources/README.md) | A3 and A4 drawing sheets and print colors |
| [docs/](docs/README.md) | [Board requirements](docs/requirements.md), engineering decisions and design guidance |
| [assembly/](assembly/README.md) | Assembly instructions and inspection criteria |
| [tests/](tests/README.md) | Repeatable bring-up and acceptance procedures |

Keep generated previews and reports in `build/`. The [review workflow](docs/review.md)
also provides downloadable PDFs and reports for each review snapshot and
PR. No manufacturer selection is required for design review. Use the
[manufacturing guide](docs/manufacturing.md) to preview and release a board.
Record each unit's actual assembly, rework, tests and installation in the
hardware portal.
