---
name: approval-gate
description: Show a short plan — including which skills will be used and why — and wait for approval before starting non-trivial work. Use for builds, campaigns, documents, installs and anything hard to undo. Scales down to one line for trivial tasks.
---

# Approval Gate

Work that starts without agreement often ends with rework. The gate is cheap insurance.

## The plan message

Keep it short enough to read in ten seconds:

```
Plan: <deliverable in one line>
Steps: <2–5 steps>
Skills: <name> (<role>), <name> (<role>)
Risks/unknowns: <only real ones>
Shall I start?
```

- Name every skill in the stack and its role, so the user learns what their library is doing.
- Surface cost, time and permission needs here, not mid-task.
- If part of the work is irreversible (publishing, sending, deleting, spending), mark it explicitly; approval for the plan is not approval for that step unless it was named.

## Scaling

- **Trivial and clear** (rename a file, fix a typo, answer a fact): one line, or just do it and report.
- **Normal task:** the plan message above.
- **Large or risky task:** plan plus alternatives considered, what could go wrong, and how it will be verified.

## After approval

- Do the work you described. If reality forces a change of direction, say so before switching, not after.
- A correction from the user updates the plan; it does not restart the whole gate unless the outcome itself changed.
- Approval covers the named scope only. New scope needs a new, brief approval.

## Delivery

Close the loop: what was made, which skills were actually used, what was verified and how, and what remains open. Honest remainders beat rounded-up success.
