# Prototype · Juno

> Module 2 · A mock-data prototype of a source-linked recurring-topic digest.

## Prototype link

https://dreamy-jalebi-676369.netlify.app/

This is the temporary Netlify preview published on 8 December 2026. Availability depends on claiming the preview; the owner supplies access details separately. No preview password, claim token, or API credential is stored in this repository. A prototype link is not evidence that the site remains live.

## What it demonstrates

A RocketShip PM can open a compact digest, select a theme, inspect its underlying source records, and search or filter the complete feedback library. The fixed November 2026 snapshot contains 150 explicitly synthetic feedback records from May–October 2026. Counts and source references describe that fixture, not real customer findings.

The production MVP is defined in the [PRD](../03-harness-prd/prd.md): a topic must appear in at least 3 distinct tickets during the previous six months; rank qualifying topics by supporting-ticket count. Each normalized support, feedback, or community request is a ticket, and duplicate copies of a request count once.

The current UI uses authored categories and synthesis. Its Run demo action recomputes counts for the existing snapshot; it does not call an AI model, recategorize records, fetch live data, create Jira issues, enable a schedule, or send messages. Illustrative source-weight points remain visible in the prototype, but source weighting is outside the agreed MVP and does not determine the specified ranking. The [evaluation fixture](../05-evals/human-rubric.md#golden-test-set) defines threshold and edge-case expectations; the prototype is not a completed implementation of those checks.

## Debrief

- **What worked:** The overview makes recurring themes easy to scan, and source drill-down lets a PM inspect the tickets behind a topic. Search, filters, source dialogs, and Markdown exports make the evidence reviewable.
- **What broke / felt like a toy:** Categorization and narrative are authored. PMs cannot change categories, there is no live ingestion or active delivery, and report visits or resolved topics are not instrumented. The prototype alone cannot establish decision quality or business impact.
- **What I'd change next pass:** Implement the 3-ticket/six-month eligibility rule and the scored evaluation gate. Add a category-edit proposal with explicit PM confirmation before persistence. Add PM dispositions and linked work-item references, then measure visits and human-verified topic resolutions. Creating external work items would remain a confirmed write; sending messages remains blocked.

The pilot outcome is resolved **topics**, not closed tickets: baseline 2 per month, success target a three-month average of at least 4, and stop if that average is below 3. These are the PM's stated baseline and decision thresholds, not results measured by this demo.
