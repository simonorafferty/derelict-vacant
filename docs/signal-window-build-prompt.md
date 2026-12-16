# Build prompt: "The Signal Window" — a multi-role prototype for the rolling 12-month dwelling classifier

Use this prompt to generate a working prototype in Claude (artifact), v0, or Figma Make. It is self-contained — paste it whole into a fresh session.

---

## PROMPT

Build a single-page interactive prototype called **"The Signal Window"** that visualises how a rolling 12-month, multi-signal classifier determines whether an Irish dwelling is occupied, vacant, derelict, or a holiday home — and shows that same classification through three different role-based lenses. This is a policy/civic-tech prototype, not a production system: prioritise clarity and interactivity over real data integration.

### Core concept to visualise

The system classifies every dwelling continuously, not on a single snapshot. For each of 12 trailing months, four independent signals are tracked:

- **Meter activity** (ESB Networks) — electricity consumption, on/off
- **Postal delivery** (GeoDirectory/An Post) — mail delivered, on/off
- **Tenancy record** (RTB) — registered tenancy present/absent (often "n/a" — known incomplete)
- **Declared status** (Revenue/LPT) — what the owner self-declared (primary residence / vacant — exemption claimed / uninhabitable / not declared)

No single signal is trusted alone. The classifier looks for **sustained, corroborated agreement across signals over time** and outputs one of five states:

1. **Occupied** — sustained positive signal, no flag
2. **Transient vacancy** — temporary gap (sale, probate, renovation) that doesn't accumulate to 12 months
3. **Long-term recoverable vacant** — no signal across the full window, habitable, no exemption — the policy target
4. **Derelict / uninhabitable** — structurally unsound or self-declared uninhabitable
5. **Holiday / second home** — seasonal signal pattern, no tenancy, consistent non-PPR declaration

### Required screens / modes

Build this as **one app with a role switcher** at the top (tabs or segmented control): **Council Officer**, **Revenue**, **CSO/Planner**, **Property Owner**, **Public**. Switching role changes what data is visible and how it's framed — this *is* the point of the prototype: same underlying signals, different access and granularity per role, enforced visibly in the UI (not just narratively).

**1. Shared component: The Signal Timeline (build this first, reuse everywhere)**
A 12-month horizontal grid per dwelling. Four rows (Meter / Post / Tenancy / Declared), 12 cells each (Jan–Dec or a rolling trailing-12 label). Cells colour-coded: green = signal active, red/pink = dormant, grey = no data/n-a. Hovering or tapping a cell shows what it means in plain language. Below the grid, show the derived state as a coloured badge, recalculated live if the user edits the signal grid (make at least the Owner and Council views editable/interactive — let the user toggle cells and watch the classification change in real time. This is the single most important interaction in the whole prototype: people should be able to *break* a dwelling from "occupied" to "flagged" by toggling cells and see exactly which combination tips it.).

Include a small "why this state?" explanation panel that updates with the grid — e.g. "Flagged: long-term recoverable vacant — meter dormant 11+ months, no deliveries 9+ months, no tenancy on file, no exemption declared." This panel should name the actual rule that fired, in plain language, every time.

**2. Council Officer view**
A case list (5–6 mock derelict/vacant candidate properties with Irish addresses/Eircodes) sorted by flag confidence. Selecting one shows: the Signal Timeline, the registered owner (from a mock "folio" record — name, address for service, burdens list), a confidence score with its components shown ("4 of 4 signals agree, 14 months persistence = high confidence"), and an explicit "Land Register match: ✓ registered / ✗ unregistered — manual resolution required" state for at least one property, to show the honest limit of the system. Include a button "Serve notice" that does nothing functionally but reinforces the workflow.

**3. Revenue view**
Same property list, framed around liability rather than enforcement: declared status vs derived status side by side, with mismatches highlighted (e.g. "Declared: primary residence. Derived: long-term vacant. → Flagged for VHT review"). Show exemption claims as a distinct state that can be "tested" — toggle an exemption (e.g. add a probate-grant signal) and watch a flagged property clear.

**4. CSO/Planner view**
No named properties at all — enforce this visibly (e.g. a banner: "Statistical gateway — aggregated data only, no addresses shown"). Show a simple bar or donut chart of the five-state breakdown across a mock set of ~50–100 dwellings, and let the user filter by small-area/county. Include a toggle that shows what the *old* single-snapshot census method would have counted as "vacant" vs what the 12-month method counts — visualise the gap (e.g. 8% naive vs 3.2% reconciled) to make the methodological point concrete.

**5. Property Owner view**
A single dwelling (the user's own, framed as "your property"). Show the Signal Timeline, the derived state, and — critically — a **dispute flow**: a button "This isn't right" that opens a short form (reason: probate / illness / renovation / other + free text), and submitting it visibly changes the state to "Under review" and greys out any enforcement action. Add a simple **query log** list below: "Who has looked at this record" with mock entries (date, body, stated purpose) — this is the transparency mechanism and should feel reassuring, not surveillance-y.

**6. Public view**
Map or grid showing only **aggregate, small-area statistics** (no addresses) plus a link/button to "View the Derelict Sites Register" (mock list of addresses already legally public, clearly distinguished from the private signal data — label this distinction explicitly in the UI, e.g. "Already public by law" vs "Never shown at individual level").

### Design direction

- Clean, civic/government-adjacent aesthetic — think UK GDS or Ireland's gov.ie design system: plenty of white space, one accent colour, clear hierarchy, accessible contrast, sans-serif throughout.
- The colour-coded signal grid is the visual signature of the whole app — make it satisfying to interact with.
- Use real-feeling but clearly fictional Irish data: Eircode-style codes, folio numbers, plausible Irish placenames — label everything as illustrative/mock data in a footer note.
- Mobile-responsive is nice-to-have, not required — optimise for desktop/tablet first.

### What NOT to build

- No real backend, no real data fetching, no auth — everything is mock/in-memory state.
- Don't try to model all six source registries in depth — the four signals above are sufficient; mention Land Register/CRO only as flat text fields on the council case record.
- Don't over-build the public map — a simple aggregate chart/table is enough; this is not the focus.

### Deliverable

A single working interactive prototype (one HTML/React file is fine) that a non-technical reviewer — a council official, a TD's staffer, a journalist — could click through in under five minutes and come away understanding: (1) how the 12-month multi-signal logic works, (2) that the same underlying data is deliberately shown differently to different roles, and (3) where the system's honest limits are (unregistered title, disputed flags, statistical-only access for the public).

---

## Notes for whoever runs this prompt

- If targeting **Claude (artifact)**: this will render fastest as a single React artifact using useState for all mock data; no external APIs needed.
- If targeting **v0**: works well as-is; v0 will likely scaffold the role tabs and timeline grid cleanly from this description.
- If targeting **Figma Make**: drop the "What NOT to build" constraints and instead ask for static screens per role plus one interactive prototype flow (the signal-grid toggle on the Council view), since Figma Make is better suited to a smaller interactive slice than a fully working multi-role app.
- The single highest-value interaction to insist on, regardless of tool, is the **live-editable signal grid that recalculates the state** — this is what makes the abstract "12-month rolling window" concept actually click for a non-technical audience. If the generated prototype produces everything else but not this, ask for it specifically before accepting the result.
