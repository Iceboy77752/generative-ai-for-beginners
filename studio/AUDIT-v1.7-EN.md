# CONSISTENCY AUDIT — SYSTEM SPECIFICATION v1.7
# Auditor: Claude (Project Director)
# Reference documents: COMMON RESEARCH STANDARD v1.2 · ROLE BRIEFS for ChatGPT
#   and Gemini (v1.3) and Meta AI (v1.6) — all binding and unchanged by owner
#   instruction.
# Method: v1.7 was installed verbatim. NOTHING was modified. Each finding gives
#   its exact section and a proposed correction.

VERDICT: The architecture is sound. Stages, gates, the authority chain and
Meta AI's conditional execution role are internally consistent. FOUR MATERIAL
CONFLICTS remain; two of them must be settled before the first project begins,
because they will otherwise produce divergent output from the two researchers.

================================================================
## A — MATERIAL CONFLICTS

### A1 · §5.1, Tier E — internal contradiction with §2 rule 9 and §5.5

TEXT: "E — Myth or unsupported claim: A claim lacking credible support OR
CONTRADICTED BY RELIABLE EVIDENCE."

PROBLEM: A claim refuted by reliable evidence is not the same as a claim with
no support. §2 rule 9 and the whole of §5.5 exist to preserve exactly that
distinction. Tier E collapses both into one bucket. A writer working from tiers
alone loses the distinction and will narrate "no record exists" the way
"the record shows it did not happen" should be narrated — precisely what the
owner's third epistemic principle forbids.

PROPOSED CORRECTION: Remove "or contradicted by reliable evidence" from the
definition of E and add:
"A claim contradicted or refuted by reliable evidence is also tier E for the
purpose of exclusion from assertion, but must be recorded in the Fact Ledger
as REFUTED rather than UNSUPPORTED, because the two carry different narrative
obligations."

### A2 · §5.5 — direct conflict with the three-category scheme in the binding
###      role briefs  [MOST OPERATIONALLY DAMAGING]

TEXT: §5.5 defines FIVE categories.

PROBLEM: COMMON RESEARCH STANDARD v1.2 Rule 9, and the COUNTER-EVIDENCE field
in both researcher role briefs, mandate THREE categories with the exact labels
(a) / (b) / (c). The owner has stated that the common standard and the role
briefs remain binding and unchanged. A researcher therefore holds two
conflicting documents: one demands three labels, the other five.
CERTAIN CONSEQUENCE: ChatGPT and Gemini will report under two different
labelling schemes and the Fact Ledger will be inconsistent.

PROPOSED CORRECTION: Append a mapping table to §5.5, touching no role brief:
"Mapping to the three-category scheme in COMMON RESEARCH STANDARD v1.2 Rule 9,
which remains the labelling authority in research deliverables:
   v1.7 categories 1 and 2  ->  (a) no evidence found
   v1.7 categories 3 and 4  ->  (b) evidence against the claim
   v1.7 category 5          ->  (c) positive evidence the event did not occur
Researchers label with (a)/(b)/(c). The five categories are a finer
description to be given in the limitations field, not a competing label set."

### A3 · §6 Stage 7 — destroys the basis for Stage 11's narrowness

TEXT: ChatGPT's Stage 7 list has six items and makes NO mention of the inline
visual and audio production notes, even though Stage 6 explicitly states the
script carries them.

PROBLEM: Stage 11 checks only elements that are "new or changed". Changed
relative to what? The answer must be the notes cleared at Stage 7. If Stage 7
never inspects them, then at Stage 11 EVERYTHING IS NEW, and the "narrow"
check becomes a full one — the exact cost that narrowing was introduced to
avoid. The ChatGPT role brief (VISUAL AND AUDIO ACCURACY) does cover this, but
§6 implies the opposite.

PROPOSED CORRECTION: Add to ChatGPT's Stage 7 list:
"Inline visual and audio production notes — factual implications (per the
ChatGPT role brief, VISUAL AND AUDIO ACCURACY). This establishes the cleared
baseline against which Stage 11 measures 'new or changed'."

### A4 · §6 Stage 11 — audio dropped

TEXT: The heading and all five sub-points address visual elements only.

PROBLEM: The ChatGPT role brief explicitly includes sound effects and music
cues in the accuracy audit, and Stage 6 lists Sound design and Music direction
among the inline production notes. As written, a sound effect or music cue
implying an event that cannot be established escapes the audit entirely.

PROPOSED CORRECTION: Retitle to "Narrow Visual and Audio Accuracy Check" and
add a sub-point: "Sound effects and music cues do not imply an event, action or
atmosphere that the evidence cannot establish."

================================================================
## B — AMBIGUITIES THAT WILL PRODUCE DIVERGENT INTERPRETATION

### B1 · §6 Stage 2 — seven output bullets vs the seven-section deliverable
The "Required outputs" list for ChatGPT and Gemini has seven items; the
COMMON RESEARCH STANDARD v1.2 deliverable format also has seven sections, with
different names. The matching count is hazardous: a researcher may read the
list as a REPLACEMENT format rather than a summary of the real one.
CORRECTION: "Deliverable format: the seven-section format defined in COMMON
RESEARCH STANDARD v1.2, in full. The bullets below summarise its content; they
are not a substitute format."

### B2 · §6 Stage 2 — Meta's output list does not match sections A-E of its brief
The five listed items do not correspond to the A-E deliverable format in the
Meta AI role brief; section E ("what I would not do with this topic") has no
counterpart at all.
CORRECTION: Reference the Meta AI role brief deliverable format (sections A-E)
instead of giving a parallel list.

### B3 · §6 Stage 7 — "Factual accuracy" assigned to Gemini as well
This overlaps ChatGPT's mandate and diverges from Gemini's own Round 2
(SOURCE-GAP AUDIT, four specific items).
CORRECTION: Change Gemini's first item to "Factual accuracy OF SOURCING —
single-source claims, non-independent sources, stronger primary sources not
used", keeping the boundary with ChatGPT clear.

### B4 · §5.1 Tier B — definition widened relative to v1.2
"a strong body of evidence OR accepted consensus, but not meeting the strict
requirements of Tier A" admits two readings. v1.2 defined B as prevailing
consensus. The widening interacts badly with Rule 7, under which B is already
the parking tier for claims whose source independence is unconfirmed. B now
holds three different situations at once.
CORRECTION: "B covers two distinct situations, which must be stated in the
ledger: (i) prevailing consensus; (ii) a claim whose evidence is strong but
whose source independence has not yet been confirmed under Rule 7."

### B5 · §7.4 — no party named for the acceptance check
The section assigns final acceptance authority to the owner but never says who
PERFORMS the check, and one of its criteria is factual accuracy of historical
or scientific detail, which elsewhere is ChatGPT's responsibility.
CORRECTION: "Claude performs the acceptance check and reports its result.
Where the check turns on a historical or scientific detail, Claude routes that
item to ChatGPT rather than ruling on it. The owner retains final acceptance
authority."

================================================================
## C — PROTECTIONS DROPPED IN THE MOVE FROM v1.6

### C1 · "Disputed claims keep their original wording"
Absent from the seventeen rules of §2. Rule 5 covers only non-merging; §4.4
covers only non-deletion. Paraphrasing a contested claim erases the dispute
without merging or deleting anything.
CORRECTION: Add rule 18: "A disputed claim must be recorded in its original
wording. Paraphrasing a contested claim erases the dispute."

### C2 · §8.3 — the performance log became optional and the duty to read it was lost
"may be maintained", with no obligation to read it before a new brief. §8.2
mandates reading PROJECT_STATE, which is the status of ONE project, not
cross-project performance memory. Without a reading duty this file gets
written and never read.
CORRECTION: "Claude must read PERFORMANCE_LOG.md before preparing a research
brief for a new project."

================================================================
## D — CONFIRMED CORRECT

- Twelve stages 0-11 and three gates after stages 4, 5 and 9: internally
  consistent, no parallel numbering. OK
- Conditional Gate 1: five trip conditions, automatic clearance, owner
  authority preserved. Logically complete. OK
- Meta AI's conditional execution role: §3.5, §7.1, §7.2 and §7.3 agree. The
  three-way capability classification, the ban on substituting deliverables,
  and "Meta is not the default engine" are stated consistently in all four. OK
- Authority chain: no member is anywhere given final editorial decision power.
  The limit on Claude's partial-execution approval (§7.2) is precise. OK
- Genuinely valuable new sections: §5.7 research stopping criteria, §8.2
  Project State, §7.4 post-production acceptance, §9 change control. §8.2
  solves the cross-session memory problem better than any earlier version.

================================================================
## E — RULING

v1.7 IS NOT YET READY TO OPERATE until at least A1 and A2 are settled. Both are
direct conflicts with documents the owner has declared binding and unchanged,
and A2 will certainly drive the two researchers onto incompatible labelling
schemes.

  - Before Stage 0:  A1, A2
  - Before Stage 7:  A3, A4
  - Preferably before Stage 1, but not blocking: all of B and C

No correction has been applied. The owner decides.

================================================================
## WHAT WE WANT FROM YOU

For each of the eleven findings (A1-A4, B1-B5, C1-C2), state one of:
  AGREE — the proposed correction is sound, or
  AGREE WITH DIFFERENT FIX — give the alternative wording, or
  DISAGREE — explain why the finding is not a real problem.

Constraints:
  - Do NOT rewrite v1.7. Respond finding by finding.
  - Do NOT propose changes to the COMMON RESEARCH STANDARD or the role briefs;
    the owner has fixed them.
  - If you believe a finding is wrong, say so plainly. Agreement for its own
    sake is worth nothing here.
  - If you see a material conflict this audit MISSED, add it as a new finding
    with its section reference.
