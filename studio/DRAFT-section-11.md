# DRAFT — SECTION 11, SHORT-FORM CONTENT POLICY v1.1

**STATUS: PROPOSAL. NOT INSTALLED.**

This file is a working draft. It is NOT part of the governing specification.
SYSTEM SPECIFICATION v1.9.1 remains the operational governing document and
contains no Section 11 of this kind; its Section 11 is FINAL OPERATING
PRINCIPLE.

If the owner approves this draft, installing it produces SYSTEM SPECIFICATION
v1.10, in which:

- this text becomes Section 11,
- the present Section 11 (FINAL OPERATING PRINCIPLE) is renumbered Section 12,
- one line is added to Section 1.2 pointing to Section 11.

No other section changes. No internal cross-reference breaks: the specification
references only Sections 5.1, 8.2 and 10.

Origin: short-form policy drafted by ChatGPT, audited by Claude, then revised
by three owner corrections (platform definition, proportional workload, parent
ledger revalidation).

---

```text
11. SHORT-FORM CONTENT POLICY v1.1

11.1 Definition and Format

Architectural definition - permanent

A Short is an independent short-form video, produced in a vertical or square
frame, substantially shorter than the 8-15 minute documentary format of
Section 1.2, and built for short-form viewing rather than adapted to it.

This architectural definition does not change when a platform changes its
rules.

Current platform definition - subject to change

The following values record YouTube's current Shorts eligibility rules. They
are a factual record of one platform's rules at a point in time, not an
architectural constraint of this system.

- Maximum duration: 3 minutes.
- Aspect ratio: square or vertical.
- Last verified: 17 December 2026, against YouTube Help, "Understand
  three-minute YouTube Shorts", which records these rules as effective from
  15 October 2024.

Updating these values

If YouTube changes its Shorts eligibility rules, the values above are updated
and the new verification date and source recorded. No stage, gate, role,
research standard or archive requirement changes as a result, and no redesign
of the production architecture is required.

A platform parameter is not one of the system-level items reserved to the owner
under Section 9. Claude may update it, and must report the change and its
source. The architectural definition above may not be changed this way.

Verification

The platform definition must be verified, and its verification date recorded,
at Stage 0 of every short-form project.

For the purpose of Section 5.2, a platform's own published documentation is a
primary document about that platform's own rules, and is therefore a Tier 1
source for them. Articles, blog posts and videos reporting a platform rule are
not, and must not be cited for it.

Priorities and language

All priorities of Section 1.3 apply unchanged. A short running time is never a
reason to lower a factual standard.

Narration language: Persian. Research and documentation: English, per
Section 1.2.

11.2 Primary Purpose

Shorts are primarily independent productions, not shortened versions or
promotional extracts of long-form documentaries.

11.3 Mode 1 - Independent Short (default)

- Developed specifically for short-form viewing.
- Has its own topic, research, narrative and project archive.
- Must deliver a complete and satisfying standalone experience.
- Must not depend on the viewer having watched another video.
- Opening hook: first 3 seconds.

11.4 Mode 2 - Long-form Companion Short (conditional)

- Created only when a long-form documentary offers a genuine opportunity for
  short-form companion content.
- May explore a fascinating detail, unanswered question, overlooked event or
  related angle from the long-form documentary.
- May direct viewers toward the full documentary when genuinely relevant.
- Must still provide independent informational and narrative value.
- Must not be reduced to a trailer, a summary or an advertisement.

11.5 Mode Selection

The owner selects the mode at Stage 0, before the research brief is written.

Claude may recommend a Companion Short when justified, but must not create one
automatically after a long-form release.

Independent Shorts are the default. Companion Shorts are optional and
opportunity-based.

11.6 Workflow and Proportional Workload

A Short follows the same 12 stages and the same three approval gates, in the
same order, as every other project. There is no separate short-form workflow.

What scales

The depth of research, the volume of documentation and the execution effort at
each stage scale proportionally to the complexity and the factual demands of
the subject. A subject with four load-bearing claims does not require the
documentation of a subject with forty.

What does not scale

Proportional scaling must never:

- Remove, merge, reorder or renumber a stage.
- Reduce a mandatory research deliverable.
- Weaken an evidence standard.
- Bypass an approval gate.
- Relax any factual verification requirement.

The required sections are fixed; the amount of content within them is not

The seven-section deliverable format of COMMON RESEARCH STANDARD v1.2 is
mandatory for both researchers on every project, short or long. Every section
is present in every report.

What scales is how much each section contains. A report whose seven sections
are each brief because the subject is small is a complete deliverable. A report
that omits a section, or merges two, is not, however short the video.

The number of required participants does not scale

Proportional scaling applies to the depth of each contribution, never to how
many members must contribute.

Stage 2 requires both ChatGPT and Gemini, independently, together with Meta
AI's separate creative analysis. Stage 7 requires all three reviewers. A short
running time is not a reason to ask one researcher instead of two, or one
reviewer instead of three.

Gates

Gate 1 operates under its existing five trip conditions, unchanged. A Short
whose central question cannot be answered above Claim Tier C trips Gate 1
exactly as a long-form project would. Gates 2 and 3 apply in full.

11.7 Parent Fact Ledger - reuse and revalidation

A claim already recorded in a parent project's Fact Ledger may be reused in a
Companion Short, but only after its current recorded status has been checked.

The records check - mandatory, always

Before reuse, Claude checks the parent Fact Ledger as it stands now, and
records, with the date of the check:

- The claim's current claim tier.
- Its current evidence status.
- Its current source-independence field.
- Any correction, contradiction, limitation or tier change entered since the
  claim was first recorded.

If the recorded status has changed, the updated status governs. The earlier
status is not carried forward, and the change is recorded in the Short's own
Fact Ledger.

If the recorded status is unchanged, the claim may be reused with a clear
reference to the parent project and to its Fact Ledger entry.

What the records check does and does not establish

The records check establishes what the parent Fact Ledger currently records. It
does not establish that no new evidence exists in the world. Claude cannot know
that from a records check and must not report it as though it did.

Accordingly:

- A completed records check is reported as a records check, never as a
  statement that the claim remains true.
- Where the owner, a researcher, or the records check itself gives reason to
  believe that new evidence, a correction or a contradiction exists outside the
  parent ledger, the claim returns to Stage 2 as new research.
- A reused claim carries the date of its revalidation, because a claim tier is
  a judgment made at a point in time.

Claims outside the parent project's research scope

A claim not already recorded in the parent Fact Ledger is a new claim. It
enters Stage 2 research as new work and receives its own evidence,
counter-evidence, claim tier, evidence status and source-independence record.

This applies with particular force to the material a Companion Short is most
likely to use. A fascinating detail, an unanswered question or an overlooked
event is, by definition, material the long-form project most probably excluded
from its scope, and therefore the material least likely to have been
researched.

A claim excluded from the parent project's research scope carries none of that
project's credibility. Proximity to verified research is not verification.

11.8 The Three-Second Hook

The opening hook is bound by the Fact Ledger exactly as every other line is.

A hook must not state a claim at a higher confidence than its recorded claim
tier, and must not imply that a question is resolved when the evidence leaves
it open.

Where a hook works only by overstating certainty, the hook is rejected and
replaced. It is not approved and then softened afterwards.

11.9 Archive

An independent Short is a project in its own right, with its own archive
structure and its own PROJECT_STATE file, per Section 8.

A Companion Short is recorded as a sub-project of its parent, in its own
directory, with its own PROJECT_STATE file, which must name the parent project
and the parent Fact Ledger entries it draws on, together with the date of the
records check required by Section 11.7.

11.10 Owner Authority

The owner decides whether a Short is independent or connected to an existing
long-form project, approves its topic at Stage 0, and retains every authority
listed in Section 1.4.
```
