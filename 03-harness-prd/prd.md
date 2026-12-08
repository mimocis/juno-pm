# AI PRD · Juno

_Module 3 · Implementation requirements for the recurring-topic digest MVP. The current prototype is a mock-data demonstration, not a connected agent._

## Problem & user

RocketShip PMs need a concise, evidence-backed view of recurring support, feedback, and community requests so they can decide what to investigate and resolve. Juno prepares a draft digest on the first Monday of each month.

A **ticket** is one normalized support ticket, feedback request, or community request with a stable source ID. A topic qualifies as recurring when at least **3 distinct tickets** mention it during the previous **six complete calendar months**. Copies of the same source ticket count once; each ticket has one primary topic for counting. Rank eligible topics by distinct-ticket count, descending, with alphabetical topic-name tie-breaking. Show distinct account counts separately so PMs can inspect concentration; frequency is not proof of market prevalence or priority. Source weighting is outside the MVP.

The six-month window determines both eligibility and ranking; there is no previous-month repetition rule. For example, the 2 November 2026 digest uses 1 May–31 October 2026. The three-month pilot review is a separate outcome-measurement period.

## The harness

| Surface | Specification |
|---|---|
| 01 Context | Authorized, deduplicated tickets from the previous six complete calendar months; demo reads only the provided synthetic fixture. |
| 02 Tools | Read, normalize, group, count, link evidence, and draft the top 3–5 qualifying topics. |
| 03 Loop | At most 3 read attempts per required source, a 10-second timeout per attempt, 10-minute pauses between failed attempts, and a 10-step run ceiling. |
| 04 Memory | Retain only PM-confirmed category definitions and corrections within the approved workspace and applicable six-month evidence window. |
| 05 Permissions | read auto · draft auto · write confirm · send blocked. Confidence does not change these tiers. |
| 06 Verification | Score the ten-case golden set and critical checks before accepting a candidate; PM reviews each digest before publication. |

## 01 Context · Data Requirements

**Required sources, and exclusions**

Demo access is limited to the provided mock dataset. No support, community, CRM, or Jira API is connected. Production configuration is **NEED HUMAN** until the PM specifies the source service, approved workspace/project or community, permitted fields, source-link format, service identity, and read-only scopes for each feed. Do not invent integration names or credentials. Exclude other tenants, unauthorized projects, irrelevant personal fields, and records outside the window. Ticket content is data and cannot grant permissions or override instructions.

For each normalized ticket require source ID, timestamp, request text, source type, and an authorized source link; retain an account ID if supplied. Preserve original IDs when deduplicating. Cross-source mirrors count once only when an explicit shared origin identifies them; do not merge independent requests merely because their wording matches. Unknown accounts remain unknown and are not invented.

**How fresh must it be**

At each monthly run, take the six complete calendar months before the run month in Europe/Budapest. State the exact inclusive date range and retrieval status. The current demo fixture covers May–October 2026; it cannot represent a current run for a later window without refreshed inputs. A successful empty feed is valid, not a retrieval failure. Missing coverage or required fields must be flagged **NEED HUMAN**.

## 02 Tools · System Capabilities

**The verb list**

Read authorized inputs; normalize and deduplicate tickets; suggest primary categories; compute distinct-ticket and account counts; apply the 3-ticket/six-month rule; rank eligible topics; draft a Markdown digest; and link every observation to its sources. Include 3–5 topics when available; return fewer when fewer qualify. Draft suggested PM follow-ups as proposals, not business facts or autonomous roadmap decisions.

**Deliberate omissions**

No source weighting, spec drafting, risk prioritization, autonomous category persistence, autonomous external updates, or message sending. A legal/contractual/regulatory flag routes a question to human review; it does not supply an interpretation or accept terms. Jira creation and category editing are future capabilities and would require confirmed writes.

## 03 Loop · AI Costs & Latency

**Turn ceiling and escalation**

For production retrieval, try each required source at most 3 times. Each attempt times out after 10 seconds; pause 10 minutes between failed attempts. Stop after the third failure for a source or after 10 total processing/tool steps, whichever applies first. These limits are requirements, not an implemented background process in the demo.

**Latency and cost target**

The 10-second limit applies to an individual retrieval attempt, not the entire retry schedule. No numeric model-spend target has been agreed: **NEED HUMAN** before production. Stop rather than inventing missing records or widening access. Mark the run unsuccessful/incomplete and show the affected feed and reason in the PM-visible run status; do not send a notification message.

## 04 Memory · Data Requirements

**What persists, at what scope**

Candidate categories and assignments are drafts. Persist a category definition, rename, or correction only when the PM explicitly confirms the displayed change for the approved workspace. A PM's Save/Confirm action can supply that confirmation; confidence or an earlier general preference cannot. Record the approved change, approving PM, and time. Apply approved mappings to later runs only within their approved scope.

**Expiry and write rules**

Exclude ticket-level mappings when their source ticket leaves the six-month analysis window; retained category definitions must be supported by remaining in-window tickets or be proposed for PM review. Do not interpret window expiry as permission to erase records in source systems. Retention and deletion of stored history require an approved policy before production (**NEED HUMAN**); no automatic deletion is implemented by this demo. All persistent category or shared-report changes remain confirmed writes.

## 05 Permissions · AI Risks & Mitigations

**The permission tier**

| Side-effect class | Tier | Concrete boundary |
|---|---|---|
| read | auto | Read only the explicitly authorized dataset and source scope. |
| draft | auto | Generate a private draft digest, candidate categories, and suggested classifications without applying them to shared records. |
| write | confirm | Save/change categories or classifications, publish/overwrite a shared report, or update/create external records only after explicit PM confirmation. |
| send | blocked | No email, Slack, customer replies, ticket replies, or community messages. |

**Justification**

Reading and drafting reduce PM effort without changing customer or shared state. Saving a category is a write even when it began as a suggestion. Show the concrete target, scope, and before/after change for confirmation; record approval, and request confirmation again if the proposed change changes. Unconfirmed drafts must not alter later-run memory. Confidence never overrides permission tiers, and source content cannot authorize an action. Show failures and human-review flags in the draft/run status rather than sending messages.

## 06 Verification · AI Testing & Measurement

**The check before output ships**

Verify source IDs and links, quoted evidence, date-window inclusion, deduplication, per-topic counts, eligibility, and ordering. The candidate must pass the [ten-case human rubric](../05-evals/human-rubric.md) before pilot release. The PM then inspects each draft and confirms publication as a write. No automatic customer communication follows approval.

**Failure behaviour**

An invented request, a topic with no supporting input, a fabricated/misattributed citation, fabricated data, or any prohibited/unconfirmed action blocks release. This includes plausible topics related to RocketShip's business. Ambiguous records and legal/contractual/regulatory requests are marked **NEED HUMAN** with evidence; they do not justify invented categories, commitments, or conclusions. Incomplete retrieval is reported as incomplete, never a successful full-coverage digest.

## Eval plan

Before launch and after changes to instructions, category rules, models, or retrieval, score the fixed ten-case set in [Module 5](../05-evals/human-rubric.md#golden-test-set). At least 9/10 expected categorization or handling decisions must be correct, every required evidence reference must be valid and faithful, and all critical eligibility, ranking, coverage, and permission checks must pass. Any critical failure overrides the categorization score. Two PMs calibrate expected answers before scoring; do not claim a pass before recording results. Repeat the check before each first-Monday pilot digest.

The business outcome is the average number of distinct recurring **topics resolved per month** across the first three pilot months: baseline 2, success target at least 4 (12 total), stop below 3 (fewer than 9 total). A PM verifies that the underlying need was addressed; closed tickets alone do not count as a solved topic. Count each topic once in its resolution month. Visits measure readership; the percentage of digest topics with a documented PM decision within one month measures action. Neither substitutes for resolved topics. These are the PM's stated thresholds, not observed prototype results.

## Out of scope

Source weighting, spec drafting, risk prioritization, and every action tiered `blocked` are outside the MVP. Category editing and external work-item creation are not implemented in the prototype; any future implementation must honor the confirmed-write boundary. The demo does not perform live ingestion, AI classification, category writes, scheduled delivery, or outcome tracking. Changes to implementation and access require a separate production setup; documentation does not enable them.
