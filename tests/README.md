# Bring-up and acceptance

Keep repeatable procedures and testbenches here. For acceptance tests,
link to each [requirement](../docs/requirements.md) the procedure verifies.
Use the linked requirement for the acceptance limit; the procedure owns
the setup, test points and test steps. Bring-up and diagnostic checks can
stand on their own.

## What goes in a procedure

- **Covers and applies to:** Link to the requirement IDs, and specify the
  applicable PCB revisions and assembly variants.
- **Setup:** List equipment, fixtures, initial conditions and safe limits.
  If firmware is used, link to the exact versioned binary and its flashing
  instructions in the firmware repository. Name the build or configuration
  to use and the commands or output the operator needs. Use the intended
  application build when verifying application behavior; diagnostic firmware
  can verify the hardware path.
- **Steps and observations:** Give ordered steps, points to measure,
  observations to record, stop conditions and shutdown steps. Refer to
  probe points by their native KiCad references and net names, e.g.
  `TP7 (SNS_OUT)` relative to `TP8 (AGND)`. For connector access, name the
  connector and pin. Update the procedure in the same PR if access changes.
- **Evaluation:** Say how to compare the observations with the linked
  requirement. For example, compare reported and reference temperatures
  at each test condition before evaluating `SNS-001`.

An ordinary probe point does not need a requirement ID or a custom field.
If access itself must be guaranteed, such as probing the assembled board
or fitting a production fixture, state the access requirement and link to
the fixture interface for any fixed pad positions or tolerances.

## Simulation

Keep the files needed to rerun verification simulations with the board.
Use KiCad's built-in simulator where practical, or keep a standalone
ngspice testbench here. For each verification simulation, link to the
requirement, identify the design or model and operating conditions, and
state what output to compare with the acceptance limit. Document how to
open or run it directly in the simulator, including any models it needs.

## Record the result

Record measurements, evidence, failures and retests against the board
release or physical serial as appropriate. For a unit test, identify the
PCB revision and assembly variant as tested. Include the exact procedure
revision, firmware build actually used, and the result for each covered
requirement. Keep execution records with the test evidence for the unit
or release; the procedure file remains reusable.
