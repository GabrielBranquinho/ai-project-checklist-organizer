# Methodology — AI Project Checklist Organizer — authorize with a click, your agent executes immediately

## Mechanism

The mechanism is **a single external state with recorded authorization and real-stage progress**. Three pieces: (1) the complete plan as source of truth — the board never contains an item the plan does not contain; (2) classification into four mutually exclusive states, where Do now holds only what is executable now (what waits on a platform interval, a date or a dependency lives in Don't touch yet with the reason written, so the owner does not authorize what cannot move and a blocked item is neither touched nor forgotten); (3) the dated authorization record as the execution trigger, with progress written at each real stage completed — never a bar that fills by itself. Routine never asks for a click; if a routine starts requiring a decision every time, it becomes a Do now item or is redesigned. The common technical limitation is declared: in many boards the click does not wake the agent by itself, so the agent checks the board at the start of every project turn and executes authorized items left waiting before answering anything else, periodic collection serving only as a safety net. Where the environment allows, a state watcher (a local script that observes the board's file or page and wakes the agent on change) cuts the latency — but a watcher detects state change, not intent: deciding what the change means remains the agent reading the board.

## What is mechanical and what is judgement

Mechanical checks count, compare, deduplicate, validate required fields and detect change against a declared source of truth. Judgement interprets ambiguous meaning, chooses among legitimate options and approves external consequences. A script or checklist may collect and compare; it must not decide meaning or publish by itself.

## Measurement

- Progress as foundation done over total planned foundation, routine outside the denominator, recalculated and shown with its account.
- Authorized items executed immediately versus left waiting, with the exact reason for each wait — the number that exposes a broken wake-up path.
- Estimated cost per item against real consumption in the periodic report; a large divergence corrects the next items' estimates.
- Weeks of stable routine against the written maintenance-rate criterion, including platform blocks and approval time.

Every rate names its denominator and date. A small sample is reported as a small sample, not as a forecast. Missing measurement is “not measured”, never zero.

## Verification

The person or agent that performs the work does not verify it alone. Verification reads the source back, checks each done criterion, and records confirmed, divergent or not verifiable item by item.
