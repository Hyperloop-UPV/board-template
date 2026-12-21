# Board requirements

Record the conditions that determine whether this board is acceptable for
its intended use. A good test: if the board could meet its existing
requirements and still be rejected for this reason, state the missing
obligation. Link to limits already owned by a system interface, datasheet,
or manufacturing input. Keep implementation choices in the design notes
and test setup in the [verification procedures](../tests/README.md).

Use a stable ID unique within this board, such as `SNS-001`. Use the ID as
the heading so other files can link to `#sns-001` even if the title changes.
Keep the ID when refining the same obligation. Never reuse a retired ID
for a different requirement.

State the required behavior, relevant operating conditions and measurable
acceptance limit. Add **Verification** with the procedure link, or name
the method if the procedure is still planned. Add **Source** for allocated
or shared requirements and **Applies to** for variant-specific requirements.
Record results separately against the exact release or unit being verified.

## Requirements

Use the following example as a pattern. Its limits are illustrative.

```markdown
### SNS-001

**Board temperature accuracy.** At thermal equilibrium, the board shall
report the temperature at the sensor location within ±2 °C over the range
0–60 °C.

**Verification:** [Temperature accuracy bench test](../tests/temperature-accuracy.md)
```
