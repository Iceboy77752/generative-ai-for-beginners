# DRAFT — SECTION 11, SHORT-FORM CONTENT POLICY v1.2

**STATUS: PROPOSAL. NOT INSTALLED.**

SYSTEM SPECIFICATION v1.9.1 remains the operational governing document and
contains no Section 11 of this kind; its Section 11 is FINAL OPERATING
PRINCIPLE.

If approved, installing this produces v1.10, in which this text becomes
Section 11, the present Section 11 is renumbered Section 12, and one line is
added to Section 1.2. No other section changes. No cross-reference breaks: the
specification references only Sections 5.1, 8.2 and 10.

Sub-numbering 11.1-11.10 is deliberately unchanged from v1.1 so the owner's
review references stay valid. New material from the owner's second review is
placed inside 11.1 as labelled blocks rather than as new sub-sections.

Platform values in 11.1 were verified against the Tier 1 source on
18 December 2026 by direct retrieval of the page. The quoted sentences are
verbatim.

---

```text
11. SHORT-FORM CONTENT POLICY v1.2

11.1 Production Format and Platform Classification

Two different things

Production Format is this system's architectural decision about how content is
developed, researched, structured and written.

Platform Classification is YouTube's decision about how an uploaded file is
categorized.

They are related but not identical, and the dependency runs in one direction
only.

- Platform Classification informs publication decisions: duration ceilings,
  copyright handling, music eligibility, monetization and distribution.
- Platform Classification does not define, constrain or redesign the Production
  Format. A change to YouTube's classification thresholds changes what is
  published and how. It never changes how a subject is researched, verified,
  structured or written.

Where the two diverge - a production built as short-form that the platform would
classify as long-form, or the reverse - the divergence is reported to the owner
as a publication decision under Section 1.4. It is never resolved by silently
restructuring the production, and never by publishing under a classification
the owner has not approved.

Production Format - architectural, permanent

A Short is an independent short-form video, substantially shorter than the
8-15 minute documentary format of Section 1.2, and built for short-form
viewing rather than adapted to it.

This definition does not change when a platform changes its rules.

Platform Classification - operational, current, verifiable

The values below record YouTube's rules as published by YouTube. They are a
factual record of one platform's rules at a point in time, not architectural
constraints of this system.

Source: YouTube Help, "Understand three-minute YouTube Shorts",
https://support.google.com/youtube/answer/15424877
Verified: 18 December 2026, by direct retrieval. The page shows no
last-updated date.

Classification

- Square or vertical aspect ratio, up to three minutes: categorized as a Short.
  Effective for videos uploaded on or after 15 October 2024 for standard
  channels.
- A wider aspect ratio, such as 16:9, is the documented means of keeping a
  video out of Shorts classification.
- Official Artist Channels and channels linked to a music Content Owner: the
  corresponding date is 8 December 2025. Videos with these parameters uploaded
  before that date remain long-form; those uploaded on or after it are
  classified as Shorts.

Copyright - the operative restriction above one minute

YouTube states, verbatim:

  "Any Short that is over one minute in duration with an active copyright claim
  of any type, including manual claims, will be blocked globally on YouTube.
  The video will not be playable or recommended on YouTube, and will not be
  eligible for monetization. There are no penalties to your channel."

And, in the same page's FAQ, verbatim:

  "Shorts longer than one minute that have an active Content ID claim,
  regardless of the policy, will be blocked on YouTube."

The page also states, verbatim:

  "There are no changes in limitations for Shorts that are less than one minute
  in length."

A claim is resolvable. Claimed content may be removed, or a claim disputed if
believed to be in error; once resolved, the Short becomes viewable and
monetizable again. The block is not a channel penalty.

First-party claims: a channel linked to a music content owner may be blocked by
a claim its own label creates automatically, where a 1-3 minute Short uses the
label's music synced offline. Release of such a claim is obtained from the
label.

Music - duration limits

YouTube states, verbatim:

  "You can use any song available in the Shorts Audio Library. You can use most
  songs for up to 90 seconds in a 3 minute Short. However, some tracks may be
  limited to 60 or 30 seconds. You may also use royalty-free music from the
  YouTube Audio Library. The royalty-free music won't receive a Content ID
  claim."

Production rule derived from the above

These restrictions are platform-specific operational rules, not architectural
constraints. The architectural response is to remove the exposure rather than
to estimate it.

For any Short over one minute, the audio must consist only of material that
cannot attract a Content ID claim: narration produced for this project,
generated or licensed music held for this project, or YouTube Audio Library
royalty-free tracks, which YouTube states do not receive a Content ID claim.

Where the owner wants catalog music in a Short over one minute, the exposure
must be stated to the owner before production, not after a block.

A Short of one minute or less is not subject to the above restriction and is
the lower-risk option whenever catalog music is wanted.

Updating and verifying these values

If YouTube changes any rule above, the values are updated and the new
verification date and source recorded. No stage, gate, role, research standard
or archive requirement changes as a result, and no redesign of the production
architecture is required.

A platform parameter is not one of the system-level items reserved to the owner
under Section 9. Claude may update it, and must report the change and its
source. The Production Format definition above may not be changed this way.

The platform values must be re-verified, and the verification date recorded, at
Stage 0 of every short-form project, and again before publication of any Short
over one minute.

For the purpose of Section 5.2, a platform's own published documentation is a
primary document about that platform's own rules, and is therefore a Tier 1
source for them. Articles, blog posts and videos reporting a platform rule are
not, and must not be cited for it. Where third-party reports conflict with the
platform's own page, the page governs, and the conflict is recorded rather than
averaged.

A platform-rule verification is production-configuration research, not
subject-matter research. It is recorded in the project's production
documentation and never in the Fact Ledger, and it is not the arbitration
research described in Section 3.2.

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

Two separate tracks, not three researchers

Stage 2 has two separate tracks, and they are never merged:

- Factual research: ChatGPT and Gemini, independently. Both are required on
  every project, short or long.
- Creative analysis: Meta AI, on a separate creative-analysis brief, per
  Section 4.2. This is not a factual research assignment, and its output is
  never counted as evidence.

Stage 7 preserves the same separation. ChatGPT and Gemini examine the script
factually; Meta AI examines it creatively. Meta AI's critique is not factual
verification, per Section 3.5 and Meta AI ROLE BRIEF v1.6.

Nothing in this section makes Meta AI a factual researcher or a factual
verifier, and nothing in it alters Meta AI's role as defined in Section 3.5 and
its role brief.

Assignment is mandatory; a delivered response is required only where Meta AI
can produce one

Every assignment is sent before any response is collected, per Section 4.2.
Sending Meta AI's brief is mandatory on every project.

Where Meta AI cannot perform a requested task, it must report its execution
status and limitations explicitly, per Section 7.2 and its role brief. That
declaration is itself the stage deliverable, and it is recorded.

Meta AI's inability to perform a task, its unavailability, or a NOT EXECUTABLE
declaration does not invalidate, delay or reduce the independent work of
ChatGPT or Gemini. The factual research round and the factual script review
stand on their own.

What is never permitted is proceeding as though Meta AI had been asked when it
was not, or recording an absent creative analysis as though it had been
delivered.

No member substitutes for another

A gap in creative analysis is not filled by a researcher, and a gap in factual
research is not filled by Meta AI. A gap is recorded as a gap.

The number of required participants does not scale

Proportional scaling applies to the depth of each contribution, never to how
many members must be asked.

A short running time is not a reason to ask one researcher instead of two, or
to omit a reviewer. Stage 2 requires both researchers' independent reports;
Stage 7 requires both researchers' factual reviews. Meta AI's participation is
governed by the clauses above.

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

The boundary between a records check and new research

A records check establishes only what the parent Fact Ledger currently records.

A records check alone is never presented as proof that a claim remains
factually correct. It does not establish that no new evidence exists in the
world. Claude cannot know that from a records check and must not report it as
though it did. A completed check is reported as a records check, and never as a
statement that the claim remains true.

Where a credible indication exists that new evidence, a correction or a
contradiction has emerged, the claim returns to Stage 2 as new research.

A credible indication is a specific, identifiable reason: a correction or
contradiction entered in the parent ledger, a point raised by the owner or a
researcher, a dated source that postdates the original research, or a known
development in the subject. The general possibility that new evidence might
exist somewhere is not a credible indication. If it were, every reused claim
would return to Stage 2 and the distinction would collapse.

A reused claim carries the date of its revalidation, because a claim tier is a
judgment made at a point in time.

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

The platform verification required by Section 11.1 is recorded in the
project's production documentation, with its date and source.

11.10 Owner Authority

The owner decides whether a Short is independent or connected to an existing
long-form project, approves its topic at Stage 0, and retains every authority
listed in Section 1.4.

Publication of a Short over one minute whose audio is not claim-free under
Section 11.1 requires the owner's explicit decision, made with the global-block
exposure stated.
```
