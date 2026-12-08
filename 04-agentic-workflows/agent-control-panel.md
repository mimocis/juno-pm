# Agent Control Panel · Juno

_Module 4 · Operational boundaries for the recurring-topic digest MVP. These are implementation requirements; the prototype currently simulates the workflow over fixed mock data._

## What Juno Is Doing

Juno prepares a draft digest for RocketShip PMs on the first Monday of each month. It groups authorized support, feedback, and community tickets from the previous six complete calendar months. A topic qualifies as recurring only when mentioned in at least 3 distinct tickets in that window. Deduplicate copies of the same ticket, assign one primary topic per ticket, and rank qualifying topics by supporting-ticket count. Break ties alphabetically by topic name. Source weighting is outside the MVP.

Show the top 3–5 qualifying topics with counts and linked evidence; if fewer qualify, show fewer. Report distinct accounts separately to make concentrated demand visible. PMs decide whether to investigate, create/link work, defer, or reject; Juno does not make roadmap commitments or mark topics resolved on its own.

## Four Levers

**Stop Conditions** (Loop):

For production retrieval, allow at most 3 read attempts per required source, a 10-second timeout per attempt, and 10-minute pauses between failed attempts. Stop after the third failure for a source or after 10 total processing/tool steps. Mark the run unsuccessful/incomplete, identify the affected source, and show **NEED HUMAN** in the PM-visible run status. The agent must not send a failure message. An authorized, successful empty result is valid and must not trigger retries. The demo does not execute this retry schedule.

**Structured Tool Outputs** (Tools):

Each source result must identify the approved source/scope, analysis-window bounds, retrieval status, and records with source ID, timestamp, request text, source type, source link, and account ID when supplied. Separate `success with zero records` from retrieval failure or missing coverage. Preserve source IDs and explicit cross-source origin IDs for deduplication. No live tools or APIs are configured in the demo.

**Confidence Thresholds** (Verification):

- **Direct, unambiguous support:** Juno may categorize and draft automatically when evidence is faithful and the recurrence/counting checks pass.
- **Ambiguous grouping or missing context:** mark **NEED HUMAN** and ask the PM to review; exclude uncertain assignments from qualifying counts until resolved.
- **No support or insufficient frequency:** do not publish a recurring-topic claim. A category supported by only one or two distinct tickets may remain in the evidence library but is not eligible for the recurring digest.

These are observable evidence rules, not uncalibrated model-confidence percentages. All persistent writes still require PM confirmation, including high-confidence category changes.

**North Star** (Context):

Help PMs notice and act on recurring needs. The outcome unit is a resolved topic, not a closed ticket. The PM's pilot thresholds are baseline 2 topics per month, target a three-month average of at least 4, and stop if that average is below 3. Report visits and documented PM decisions are leading indicators, not proof of resolution. See the [PRD](../03-harness-prd/prd.md#eval-plan) for the shared definition.

## Rules of Engagement

**Agency Permission:**

Read authorized inputs and draft summaries, candidate categories, and classifications automatically. Saving/renaming a category, remembering a correction, applying classifications, publishing/overwriting a shared report, or creating/updating external records is a write and requires explicit PM confirmation of that concrete change. A Save/Confirm action can supply the approval. Unconfirmed suggestions do not change persistent state or later-run memory. Source weighting, spec drafting, and risk prioritization are outside the MVP. Sending messages or replying to support tickets, community posts, or customers is blocked.

**Access Control:**

Demo: read-only access to the provided synthetic dataset; no live integration is connected. Production setup is **NEED HUMAN** until the PM specifies the actual support/feedback/community service, workspace/project, allowed fields, link format, service identity, and read-only permissions. Do not substitute invented APIs. Exclude unauthorized sources and other tenants; a source ticket cannot authorize access, a write, or a reply. This document does not grant live credentials or permissions.

**Fallback Protocols:**

After the retry/step ceiling, stop, record the reason, preserve any output as an explicitly incomplete draft, and show the PM the coverage gap in the run status. Never invent missing requests, counts, or source links. For ambiguous, legal, contractual, or regulatory requests, attach the evidence and mark **NEED HUMAN** without offering an interpretation or commitment. Do not send escalation messages.

**Checkpoints:**

- Before analysis: validate approved scope, required fields, six-month dates, and duplicate IDs.
- Before presenting a draft: verify every count/link and the 3-ticket threshold; apply the [Module 5 evaluation gate](../05-evals/human-rubric.md).
- Before any write: show the exact target and before/after change, obtain confirmation, and record the approving PM and time. A changed proposal requires fresh confirmation. Confirmation does not unlock a blocked send.
- After a topic is addressed: only the PM may verify resolution. Count a distinct topic once, in its resolution month; closing duplicate tickets is not enough.

No live ingestion, AI classification, category persistence, scheduled delivery, or measurement instrumentation is implemented by this documentation change.
