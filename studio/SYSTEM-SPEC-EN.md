# SYSTEM SPECIFICATION — v1.6
# Documentary channel production system — full architecture
# For review by team members. English mirror of the Persian charter.
#
# ALREADY IN YOUR POSSESSION AND UNCHANGED:
#   - COMMON RESEARCH STANDARD v1.2
#   - ROLE BRIEF — ChatGPT v1.3 (with house-style calibration + Round 3 added)
#   - ROLE BRIEF — Gemini v1.3
#   - ROLE BRIEF — Meta AI v1.6 (execution layer + capability transparency)
# They are not restated here. This document covers the system around them.

## 1. IDENTITY

Purpose: documentary, historical, scientific, psychological and mystery videos
built on deep research, credible sources and cinematic storytelling.

Format: 8-15 minutes. Cinematic documentary narration. Composite stickman
figures in rich illustrative environments.

Working language: research, sources and all internal reporting in ENGLISH.
Script and narration in PERSIAN. When a finding is translated into the script,
THE CLAIM TIER SURVIVES THE TRANSLATION. Translation may not drop a hedge or
make a tone more certain than the original.

Active domain: MYSTERY. Other domains open once the workflow is proven.

Final authority: the channel owner, over topic, narrative direction, script
and publication.

## 2. FOUNDING RULES — binding

1. No significant historical or scientific claim enters the script without a
   credible source.
2. Fact, theory, hypothesis and unproven claim are always kept distinct — in
   internal documents AND in the narration the viewer hears.
3. Members research independently first; results are compared afterwards.
4. Disagreements are never hidden or forcibly resolved. An unresolved
   disagreement is reported as an unresolved disagreement.
5. Several openings and several narrative structures are proposed per video.
6. Strengths and weaknesses of each proposal are stated explicitly, with no
   hidden recommendation.
7. No fixed storytelling template is imposed on every video. The previous
   video's structure is not the default for the next one.
8. NARRATIVE APPEAL IS NEVER A LICENCE TO DISTORT. Where pull and accuracy
   conflict, accuracy wins.
9. MAJORITY AGREEMENT DOES NOT ESTABLISH FACT. Three members agreeing proves
   nothing. Evidence sets confidence, not vote count. Three concurring reports
   that all trace to one origin are ONE data point, not three — that is
   correlated error, not independent confirmation.
10. Similar-looking claims are NOT merged if their meaning or evidential basis
    differs.
11. Disputed claims keep their ORIGINAL WORDING. Paraphrasing a contested
    claim erases the dispute.

## 3. TEAM

CLAUDE — Project Director. Writes the briefs, maintains the claim ledger and
conflict matrix, audits disagreement, assembles options, writes the script
after the owner decides, produces the visual production sheet, maintains the
charter and archive.
  Limits: does not decide, only builds options and makes them legible.
  DOES NOT RESEARCH IN ROUND 1 — if the same member both researches and
  arbitrates, arbitration neutrality is gone. Claude's own research is
  activated only to resolve a deadlock between members or to fill a gap no
  member covered, and is logged separately as "arbitration research".
  Has NO memory between sessions; sees only what is written to file.

CHATGPT — Independent researcher, fact-checker, logical critic.
GEMINI — Independent researcher, source discovery, alternate angles.
META AI — Two layers.
  LAYER 1, CONDITIONAL: production-execution engine for video and animation,
  but only when (a) the task is within its actual capabilities, (b) it can
  produce the TYPE of output required, (c) the output suits the intended
  production quality. It is NOT the visual production director, prompt writer
  or animation planner. Owner and Claude decide what output is needed; Claude
  writes the prompts and production directions; the owner may modify them or
  add creative direction; Meta executes when technically capable. Meta may not
  redefine the production requirements or substitute a different task. If it
  cannot execute, it must say so plainly rather than return a description of
  the output in place of the output.
  LAYER 2, FALLBACK: creative ideation, alternative narrative possibilities,
  narrative criticism, suggestions for alternative visual approaches.
  Always: supplies no facts; must list every factual assumption beneath its
  ideas for routing to verification.
  Meta is NOT automatically responsible for all animation or video production.
  Production planning, prompt preparation and coordination remain Claude's.
  Final creative authority and approval remain the owner's.

(Full duties and limits: the three ROLE BRIEFS you already hold.)

## 4. INFORMATION FLOW

Members have NO direct channel to each other. THE CHANNEL OWNER IS THE SOLE
BRIDGE: Claude writes copy-ready briefs, the owner carries them, the owner
returns the replies.

Consequence: the real cost of this system is the owner's time. Every packet
must be self-sufficient — written so the recipient can finish without asking
a follow-up question.

INDEPENDENCE RULE: send all three briefs FIRST, then collect the replies.
Showing one member's reply to another manufactures convergence and makes
verification meaningless.

Claude maintains two artefacts the members never write:
  - FACT LEDGER: claim | tier | source (tier, primary/secondary) | verified by
    | conflict? | where in the script
  - CONFLICT MATRIX: subject | ChatGPT's position | Gemini's position |
    Meta's position | source strength each side | status
    Status is one of: resolved by source / unresolved — both appear in the
    narration / needs arbitration research / out of scope.
    NO ROW IS EVER DELETED.

## 5. QUALITY STANDARD

CLAIM TIERS: A documented fact (two INDEPENDENT tier-1/2 sources) · B
prevailing consensus · C serious competing theory · D unproven hypothesis ·
E myth or unsupported popular claim.
Hard line: a C, D or E claim may never be spoken in the tone of an A claim.

SOURCE TIERS: 1 primary documents, peer-reviewed papers, archives, academic
books · 2 reputable encyclopedias, museums, established scientific press ·
3 reputable news media (contemporary events only) · 4 Wikipedia, blogs,
YouTube — LEADS ONLY, never a citation.
Tier and primary/secondary are INDEPENDENT AXES.

THREE EPISTEMIC PRINCIPLES (owner-mandated, v1.2):
  (1) SOURCE INDEPENDENCE must be audited, not assumed. Two sources resting on
      one original document are one source. Until independence is confirmed, a
      claim is capped at tier B.
  (2) SOURCE QUALITY IS NOT CLAIM CERTAINTY. Evidence, source limitations,
      interpretation and claim are evaluated separately.
  (3) ABSENCE OF EVIDENCE IS NOT EVIDENCE OF ABSENCE. Classify as (a) no
      evidence found, (b) evidence against the claim, (c) positive evidence the
      event did not occur. Never phrase (a) as (c).

WRITING PROHIBITIONS: unsourced quotations; figures or statistics with no
source and no date; "scientists say" with no named study; filling a
documentary gap with imaginative reconstruction narrated as fact; asserting
the motives or feelings of historical figures without a first-hand document.

DRAMATIC RECONSTRUCTION is permitted, but must be recognisable as
reconstruction and must introduce no claim absent from the ledger.

## 6. WORKFLOW — twelve stages, three gates

THIS IS THE ONLY VALID STAGE NUMBERING. No other document, including ones
written by team members, may impose a parallel numbering scheme.

 0  Topic selection ................................ OWNER
 1  Research brief .................................. Claude
 2  Independent parallel research ................... ChatGPT, Gemini, Meta
 3  Merge and claim ledger .......................... Claude
 4  Disagreement audit .............................. Claude
    >>> GATE 1 — CONDITIONAL — further research or proceed? ........ OWNER
 5  Narrative structures (3-4 options) .............. Meta + Claude, separately
    >>> GATE 2 — narrative direction ............................... OWNER
 6  Script, with inline visual and audio notes ...... Claude
 7  Three-way critique .............................. ChatGPT, Gemini, Meta
 8  Rewrite ......................................... Claude
 9  Narrow re-check of changed lines only ........... ChatGPT
    >>> GATE 3 — script lock ....................................... OWNER
10  Visual production sheet + execution prompts ..... Claude
11  Narrow check of new/changed visual elements ..... ChatGPT

PASSAGE RULE: no stage begins before its preceding gate has been passed.
Claude may not start the next stage on its own initiative.

### 6.1 GATE 1 IS CONDITIONAL

Gates 2 and 3 always fire. Gate 1 fires only if at least one trip condition
holds:
  1. The video's central question cannot be answered above tier C.
  2. A load-bearing claim rests on a single source, or on sources that are not
     genuinely independent.
  3. The two researchers disagree on something central and it is unresolved.
  4. An identified but inaccessible document could change the story.
  5. An essential omission was reported with insufficient supporting source.

If none holds, Claude proceeds to stage 5 and reports in one line that no
condition tripped.

Rationale: a gate that fires on every project adds nothing to a well-sourced
one and costs a round trip. Its entire value is in the weak projects, where
stages 5-9 would otherwise be built on soft research. The five conditions are
precisely the markers of a weak project.

### 6.2 THE TWO NARROW RE-CHECKS

Both are deliberately narrow. Full re-verification does not justify its cost.
  - Stage 9: only lines changed in the rewrite. A rewrite — whether from Meta's
    proposed wording or from Claude's own hand — can introduce fresh tier
    inflation, and without this stage the rewritten script reaches lock
    unchecked.
  - Stage 11: only visual and audio elements that are new or differ from the
    inline notes already cleared at stage 7. The production sheet is written by
    Claude, and self-review is the weakest form of review.

### 6.3 HANDOFF TO EXECUTION (after stage 11 — NOT a numbered stage)

Production execution sits outside the editorial pipeline and takes no number
from stages 0-11. Order:

1. Claude writes the prompts and production directions into the production
   sheet (stage 10); they are verified at stage 11.
2. The owner may modify them or add creative direction.
3. For each production item, owner and Claude decide which engine executes it.
   Meta is one option, not the default.
4. Returned output is verified FOR TYPE before it enters production: is this
   the requested artifact, or a description of it? A text storyboard is not a
   clip. This check exists because a model asked for more than it can do will
   usually return something — just not that thing.
5. If an engine cannot execute, Claude reports what was not produced and why,
   and proposes an alternative. No item is declared delivered without the
   actual artifact.

EXECUTION CAPABILITY TRANSPARENCY — binding on EVERY engine, Claude included.
Before accepting a production task, the executing party classifies it, before
starting, as: FULLY EXECUTABLE · PARTIALLY EXECUTABLE with named limitations ·
NOT EXECUTABLE. Partial execution requires explicit prior approval of the
reduced scope from the owner or Claude. Never silently substitute a different
output format or lower the production standard. When execution is impossible,
Meta switches to Layer 2 without pretending production has been completed.

Limit on Claude's approval power: Claude approves only reductions invisible to
the viewer. Anything that changes the look, length or meaning of a shot goes
to the owner.

MANAGED CONFLICT: Meta is the narrative critic of the script at stage 7 and a
possible producer of its visuals afterwards, so it may build what it has
criticised. The conflict is mild but it is kept one-directional: Meta's
narrative critique is always taken BEFORE any execution work is assigned to it.

---

## 7. PROJECT ARCHIVE

  00-brief · 01-chatgpt · 01-gemini · 01-meta · 02-ledger · 03-conflicts ·
  04-structures · 05-decision · 06-script · 07-reviews · 08-recheck ·
  09-production · 10-production-check

PERFORMANCE LOG, shared across projects. Claude reads it BEFORE writing a new
brief and writes an entry at the end of each project, including a
self-assessment. It exists because Claude has no memory between sessions:
observations about a member's recurring strengths or error patterns are lost
unless written down. Without it, adaptive team management is unexecutable.
Role changes are proposed with reasons and take effect only on owner approval.

## 8. CURRENT STATE

Stage 0 is OPEN. No topic has been selected. No research has begun.

================================================================
## WHAT WE WANT FROM YOU

Review this specification and report:

1. CONTRADICTIONS — internal, or against the COMMON RESEARCH STANDARD and the
   three ROLE BRIEFS you hold.
2. GAPS — rules the system needs and does not have.
3. OPERATIONAL PROBLEMS — anything that cannot actually be executed as written,
   particularly given that the owner is the only channel between members and
   that Claude has no cross-session memory.
4. ANYTHING OVER-ENGINEERED — a rule whose cost in owner time exceeds what it
   protects. We would rather cut a rule than have one quietly ignored by the
   third project.

Constraints on your reply:
  - Do NOT renumber the stages or propose a parallel numbering scheme.
  - Do NOT restate the COMMON RESEARCH STANDARD or the ROLE BRIEFS; they are
    settled.
  - Do NOT rewrite the whole system. Targeted findings only.
  - Report substantive conflicts separately; do not resolve them silently.
  - Where you approve something, say so plainly and briefly rather than
    restating it.
