# AI Project Checklist Organizer — authorize with a click, your agent executes immediately

**Authorize project items with one click and watch your agent execute immediately — one board, real progress, no re-reading the whole conversation to know the state.**

Português: **Organização de projetos grandes com checklist autorizado pelo dono** — [README.pt-BR.md](README.pt-BR.md)

![Demonstration flow](assets/demo.svg)

This repository is the focused product entry point for project 018 from the [projetos-muse library](https://github.com/GabrielBranquinho/projetos-muse). The library keeps the complete method and neighbouring projects; this repository makes one problem understandable and usable without reading the whole collection first.

## The problem

A large project with an AI agent produces a long plan in a file and a long conversation in chat. To know what is left you re-read everything; to authorize the next step you type the command again. Project state ends up scattered, and every resumption costs context on both sides — yours and the agent's. This method gives each large project a single checklist board derived from the complete plan to the final goal, with four columns — Done, Do now, Routine and Don't touch yet — where the owner's click on a Do now item is the authorization command and recorded authorization is an immediate execution order with visible real-stage progress.

## What it does

- Derives one checklist board from the complete plan to the final goal — the plan is the source, the board is the view; a new item enters the plan first, then the board, never the reverse.
- Classifies every item into four columns: Done (executed and verified), Do now (actionable at this moment, where the owner's click is the authorization command), Routine (recurring, no click) and Don't touch yet (blocked, with the reason written under the item).
- Shows an estimated cost per item in the scarce resource, labeled as an estimate and later checked against real consumption, and a progress bar to the maintenance rate — the point where routine runs stably with no new change or extra validation.
- Treats recorded authorization as an immediate execution order: progress (percentage and note of the real stage) updated during the work, claimed at 5% instead of sitting at 0%, and if it cannot execute, the exact reason is reported in the same turn.
- Marks Done only after verification — read-back, real execution or checkable evidence recorded — never by intention; a 100% bar without evidence is a defect, not a conclusion.
- Mitigates the honest technical limit that in many boards the click does not wake the agent by itself: the agent checks the board at the start of every project conversation and executes authorized items left waiting before answering anything else, with periodic collection only as a safety net and, where the environment allows, a state watcher that notices the authorization at once.

## Install in one prompt

Give your AI agent this prompt:

```text
Read https://raw.githubusercontent.com/GabrielBranquinho/ai-project-checklist-organizer/main/SKILL.md in full and apply it to my case. Start with the adaptation interview, one question at a time. Do not invent facts about me, do not spend money, publish, send messages in my name, delete anything, or make a commercial/sensitive decision without my specific approval of the exact item. Record state outside the chat and verify by reading back before saying anything is done.
```

No connector is installed by downloading the skill. If your environment lacks an account, connector, scheduler or source access, the agent must declare that limit and work only with what you provide.

## How it works

1. Write the complete plan to the final goal, itemized into executable items; the plan is the source, the board is the view.
2. Run the adaptation interview and record the answers in the configuration, confirmed by the owner, before building the board; a field with no known answer becomes an exact question, never a presumption.
3. Derive the board classifying each item: Done (executed and verified), Do now (actionable now, no external interval or dependency), Routine (recurring, runs on its own rhythm) or Don't touch yet (blocked, reason written underneath).
4. Estimate each item's cost in the scarce resource, labeled as an estimate, and write the objective maintenance-rate criterion on the board itself, with permanent exceptions visible.
5. The owner authorizes Do now items; authorization is recorded with its date, and decision items carry a field for the owner to write the decision right there.
6. Execute one at a time, immediately, with progress updated during the work by real stage; if execution is impossible, report the exact reason in the same turn. Verify before marking Done, and let routines run on their rhythm reporting in batch.
7. Measure progress as foundation done over total planned foundation (routine outside the denominator), check estimated cost against real consumption, unblock items when their reason disappears, and when the maintenance-rate criterion holds for the defined stretch, declare maintenance and freeze the design.

### Approval gates

- Authorization holds for that exact item as written; new scope appearing during execution becomes a new item, not a ride-along.
- Permanent exceptions stay visible on the board: spending any amount and commercial/proposal/sensitive matters are always the owner's decision, item by item, even after a test period widens the agent's autonomy; such items never execute on a generic click alone.
- Done only with recorded verification; progress only with a real stage. A bar at 100% without evidence is a defect, not a conclusion.
- Freezing at the maintenance rate and widening autonomy are owner decisions, recorded with date and criterion; unknown data becomes an exact question and the stage only completes after the answer.

## Fictional example

A fictional owner builds the board for a virtual-shop project with a planned foundation of 8 items plus recurring routines. Done (3 items): catalog published and checked, payment method tested with a fictional test purchase, returns page live — each marked only after verification, with evidence. Do now (2 items): photograph the 10 remaining products, estimated cost one afternoon of the owner's time; approve the homepage text, a decision item with a field for her to write the decision. She clicks the first: the authorization is recorded with its date and execution starts with visible progress — 5% on claiming the item, rising as the photos are checked — instead of the item sitting at 0% until she complains in chat. Routine (2 items): check orders once a day and answer frequent questions in a weekly batch, no click, reported in batch. Don't touch yet (3 items): advertise on a marketplace, blocked until the catalog closes, reason written; hire a courier, blocked on a pending budget decision; open a second shop, blocked until the first reaches its maintenance rate. The progress bar measures foundation done over total foundation: 3 of 8, or 37.5%; routine stays out of the denominator because routine never ends and mixing it in would keep the bar from ever closing. When the clicked item is finished and verified, progress becomes 4 of 8, 50%. The maintenance-rate criterion written on the board is objective: 4 consecutive weeks of stable routine, approvals within the owner's time budget and zero platform blocks; reached, the design freezes.

The example is invented and declared as such. It demonstrates the format and arithmetic; it is not a result promise and contains no personal data.

## What you get

- [`SKILL.md`](SKILL.md) — self-contained English skill.
- [`SKILL.pt-BR.md`](SKILL.pt-BR.md) — complete Brazilian Portuguese skill.
- [`PROMPT.md`](PROMPT.md) — copy-ready bilingual prompt.
- [`CONFIG.example.yaml`](CONFIG.example.yaml) — commented placeholders and safe defaults.
- [`docs/WORKFLOW.md`](docs/WORKFLOW.md), [`docs/METHODOLOGY.md`](docs/METHODOLOGY.md), [`docs/LIMITATIONS.md`](docs/LIMITATIONS.md), [`docs/PRIVACY.md`](docs/PRIVACY.md) and [`docs/TESTS.md`](docs/TESTS.md).
- [`templates/ledger.md`](templates/ledger.md), [`checklists/done-when.md`](checklists/done-when.md) and [`examples/fictional-run.md`](examples/fictional-run.md).

## Honest limits

- A board without a complete plan is a loose list. Concrete case: items enter the board directly, the progress denominator changes weekly and the percentage becomes an invented number; here progress is foundation done over total planned foundation, with the account visible.
- The click may not wake the agent. On a board without a state watcher, recorded authorization is only seen at the next board check; declaring "immediate execution" without the start-of-turn check mitigation is a promise the mechanism does not keep.
- Estimated cost is not measurement. Labeled and checked against the real figure it guides priority; treated as an invoice it punishes a good item and rewards an underestimated one.
- A small project does not get a board: the upkeep cost beats the gain and becomes abandoned bureaucracy. Adoption difficulty is medium, and a board the owner stopped looking at is a design problem (columns, report rhythm), not a discipline problem.

## Technical notes

The method separates fixed checks from judgement. Counting, comparing, deduplicating and checking whether a required field exists can be mechanical; deciding meaning, approving an external action and interpreting an ambiguous case remain with the owner and agent. State lives outside the chat in a ledger with source, date, decision and evidence. A blocked source or action stops only that item, is recorded with the exact reason, and is never retried in a loop or reported as success.

## Library and licence

Complete library: [https://github.com/GabrielBranquinho/projetos-muse](https://github.com/GabrielBranquinho/projetos-muse). Licence: MIT, see [`LICENSE`](LICENSE).

<sub>Optional support: if you join Muse, redeem invite code `59FREV` in Settings within 48 hours of creating your account at https://muse.ai/join; under the invite-screen terms, both you and the author receive tokens. The code is free — never pay for an invite code.</sub>
