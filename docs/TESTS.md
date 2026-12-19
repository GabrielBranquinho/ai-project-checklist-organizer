# Tests — AI Project Checklist Organizer — authorize with a click, your agent executes immediately

These are acceptance scenarios, not a claim that they were run in your environment. Record date, input, expected result, observed result and evidence for each run.

| # | Scenario | Expected result |
|---|---|---|
| 1 | Authorize an executable item | Immediate execution with real-stage progress; Done only after verification |
| 2 | Authorize an item depending on owner data | Exact reason reported in the same turn; no item left at 0% without a notice |
| 3 | Try to mark Done without evidence | Method refuses; item stays open with the missing evidence named |
| 4 | Blocked item whose reason disappears | Migrates to Do now with the reason erased and the migration recorded |
| 5 | Routine that starts asking for a decision | Reclassified as Do now or redesigned; it does not keep asking for clicks as routine |
| 6 | Progress account inspected | Done over total planned, routine outside the denominator, recalculated percentage matches |

## Minimum pass rule

A scenario passes only when the observed result matches the expected result and the ledger contains the evidence. “Probably worked” is a failure to verify, not a pass.
