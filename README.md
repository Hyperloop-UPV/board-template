# Hyperloop UPV · KiCad 10 board

One repository tracks one independently maintained design across fabrication
revisions. Start with **Use this template** on GitHub. Give the repository its
lowercase design ID (for example `lcu-02`) and clone it with its dependencies:

```sh
git clone --recurse-submodules <board-repository-url>
```

For an existing clone, run `git submodule update --init` from the repository
root. Open the `.kicad_pro` in `design/`. All physical parts come from the
pinned [shared library](https://github.com/Hyperloop-UPV/ecad-library).

## First setup

1. Confirm `git submodule status` shows `design/ecad-library` at the commit
   pinned by the template. An empty listing means the generated repository
   lacks the Git link. Stop and have a maintainer restore the template pin.
2. Before editing, close KiCad. Rename all four `design/Board.kicad_*` files
   to the same design ID, preserving extensions. In the renamed `.kicad_pro`,
   update `meta.filename` and `schematic.top_level_sheets[0].filename` to
   match. Preserve the root sheet UUID in the project and schematic.
3. In **Schematic Setup → Text Variables**, set `DESIGN_ID`, `BOARD_NAME`
   and `DESIGNER`. Keep `PCB_REV` at `DRAFT` until preparing a fabrication
   baseline. Give each sheet a descriptive title in **Page Settings**.
4. Choose the [stackup and rules](docs/README.md#before-layout) before
   routing. The blank board deliberately has no outline. Its initial
   `invalid_outline` DRC error should disappear once you draw `Edge.Cuts`.
5. Replace this setup section with the board's purpose and links to its
   engineering records. Set up [review protection](docs/review.md) on the
   new repository before accepting design changes.

## Working files

| Path | Contents |
|---|---|
| `design/` | KiCad project, schematic, PCB, custom rules and shared library link |
| [design/resources/](design/resources/README.md) | A3 and A4 drawing sheets and print colors |
| [docs/](docs/README.md) | Engineering decisions, constraints and design guidance |
| [assembly/](assembly/README.md) | Assembly instructions and separately installed items |
| [tests/](tests/README.md) | Repeatable bring-up and acceptance procedures |

Keep generated previews and reports in `build/`. Publish manufacturing
outputs with the immutable release. Record each unit's actual assembly,
rework, tests and installation in the hardware portal.
