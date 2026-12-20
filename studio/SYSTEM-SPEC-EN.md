SYSTEM SPECIFICATION v1.10

Documentary Production System

Status: IMPLEMENTED — awaiting owner acceptance
Implemented: 2026-12-20
Supersedes: SYSTEM SPECIFICATION v1.9.1 (preserved at SYSTEM-SPEC-EN-v1.9.1.md)
Binding documents, unchanged by this revision: COMMON RESEARCH STANDARD v1.2,
ChatGPT ROLE BRIEF v1.3, Gemini ROLE BRIEF v1.3, Meta AI ROLE BRIEF v1.6.

Revision note: v1.10 installs the SHORT-FORM CONTENT POLICY as Section 11,
moves the former Section 11 (FINAL OPERATING PRINCIPLE) to Section 12, corrects
three structural defects in Section 8, resolves four open issues, and adds a
Tier 1 source archiving procedure. No stage, gate, team member, claim tier,
source tier, evidence status or approval authority was added, removed or
altered. COMMON RESEARCH STANDARD v1.2 and every role brief are untouched.

Change log, v1.9.1 to v1.10:

 1. Section 8.3 — Performance Log filename corrected. The file was named
    performance-log.md while the specification required PERFORMANCE_LOG.md,
    which made a mandatory pre-brief read unperformable. The file was renamed
    to PERFORMANCE_LOG.md and the one stale reference, in STUDIO CHARTER
    line 377, was updated. Contents and git history preserved by git mv.
 2. Section 8.2 — PROJECT_STATE.template.md created, containing exactly the ten
    fields Section 8.2 requires, verified field by field. The distinction
    between the master template and a project's live state file is stated both
    in the template and, after the verification pass found the omission, in
    Section 8.2 itself. Wording corrected in the final pass: the template holds
    the ten required data fields "plus its title and brief usage instructions",
    which the earlier "and nothing else" wording contradicted.
 3. Section 8.1 — explicit folder-to-stage mapping table added. Existing folder
    names are preserved unchanged; they were not renumbered.
 4. Section 8.1 — archive destination defined for Stage 8 (rewrite drafts):
    "rewrite-drafts", a distinct destination that does not collide with the
    existing "08-recheck" folder.
 5. Section 8.4 — Tier 1 source archiving procedure added, project-aware, with
    required metadata and Fact Ledger citation rules. Stage 3 references it.
    The compatibility statement now names the exact copy of COMMON RESEARCH
    STANDARD v1.2 inspected, with its length and hash, and explains the check.
 6. Section 11 — SHORT-FORM CONTENT POLICY v1.4 installed, sub-sections 11.1
    to 11.10 preserved exactly as approved.
 7. Section 12 — the former Section 11, FINAL OPERATING PRINCIPLE, relocated
    unchanged.
 8. Section 1.2 — reference to the installed short-form policy added.
 9. Section 5.5 — the counter-evidence exception in mapping row 3 given an
    explicit operational procedure. The exception itself is retained; no
    evidence tier, label or research standard was changed. Refined in the final
    correction pass: label selection is now tied to Rule 9's own distinction
    between (a), (b) and (c); a disagreeing source alone is stated not to
    produce (b) or (c); "the more cautious label" is defined as the label
    asserting least about non-occurrence on Rule 9's ordering; and an
    unresolved classification carries the mandatory marking
    PROVISIONAL — DISPUTED, which is a status on an official label and not a
    fourth label. The threshold Rule 9 does not fix is preserved as a stated
    limitation and routed to the owner, not supplied by this specification.
10. Section 7.6 — authority to set and change Production Status made explicit:
    the owner decides, Claude may recommend and records.
11. Section 4.3 — "in the case described in Section 5.1" corrected to "as
    required by Section 5.1", Section 5.1 having been verified as a mandatory
    requirement rather than a conditional case.
12. STUDIO CHARTER Appendix D heading corrected from revision 1.3 to 1.6, after
    determining from the Charter's own change log that the appendix content was
    revised at Charter v1.5 and v1.6 while its heading was not updated.

Revision note, v1.9.1: applied one owner clarification, to Section 5.1
only: the classification of reliably refuted claims is made mandatory rather
than conditional. No other section was modified. The version markers in this
header and in Section 10 were updated accordingly.

v1.9 was a controlled revision of v1.8 applying the owner's
three further corrections: the B1/B2 claim-tier subdivision is removed and the
official A-E classification restored unchanged, source independence becomes a
separate Fact Ledger field rather than a tier, the relationship between Claim
Tier and Evidence Status is made explicit, and the Stage 7 bullet lists are
declared summaries that replace no requirement of the binding role briefs.
All other sections and rules of v1.8 are preserved. No stage, gate, team member
or binding document was added, removed or altered.

---

1. SYSTEM IDENTITY

1.1 Purpose

This system exists to produce high-quality documentary videos for the owner's YouTube channel.

The documentary subjects may include:

- Historical events and mysteries
- Science and technology
- Psychology and human behavior
- Unexplained events and disputed historical claims
- Other subjects approved by the owner

The system must prioritize factual integrity, intellectual honesty, and narrative quality.

1.2 Production Format

- Target video duration: 8-15 minutes.
- Primary language of narration and scripts: Persian.
- Internal research, briefs, evidence reports, and production documentation: English.
- Visual style: cinematic documentary storytelling, potentially using hybrid stickman characters and richly illustrated environments.
- The visual style may change according to the subject and the needs of the story. No single visual formula is mandatory.
- Short-form video is governed by Section 11, SHORT-FORM CONTENT POLICY. That section defines the production formats, their modes, and their platform constraints. It does not replace any research standard, stage, gate or approval authority defined elsewhere in this specification.

1.3 Core Priority

The priority order is:

1. Factual accuracy
2. Intellectual honesty
3. Narrative clarity
4. Audience engagement
5. Visual and audio quality

Engagement must never justify presenting an unsupported claim as fact.

1.4 Owner Authority

The owner is the final authority over:

- Topic selection
- Research scope and priorities
- Narrative direction
- Script approval
- Creative and visual direction
- Production decisions
- Final acceptance and publication

No AI team member may independently make a final editorial decision.

---

2. FOUNDING RULES

These rules apply to every project and every team member.

1. No significant factual claim may enter the documentary without credible supporting evidence.
2. Facts, prevailing interpretations, competing theories, hypotheses, and myths must remain distinguishable.
3. Independent research must take place before researchers see one another's findings.
4. Disagreements must be preserved and examined, not hidden or automatically resolved by majority vote.
5. Similar claims must not be merged if their meanings or evidentiary foundations differ.
6. Source quality and claim certainty are separate questions.
7. Consensus is not proof.
8. Multiple sources repeating the same original report do not constitute independent corroboration.
9. The absence of evidence must not automatically be treated as evidence that an event did not happen.
10. A claim's confidence level must not increase merely because it is translated into more confident language.
11. Dramatic reconstruction is permitted only when it is clearly distinguishable from documented fact.
12. Historical figures' private thoughts, emotions, motives, dialogue, and intentions must not be invented and presented as documented fact.
13. No fixed narrative template is mandatory. Narrative structure must serve the particular subject.
14. Multiple narrative possibilities must be considered before the owner chooses a direction.
15. The system must explicitly identify weaknesses, limitations, uncertainty, and counter-evidence.
16. AI-generated images and videos are illustrations, not historical or scientific evidence.
17. No team member may silently change the owner's approved topic, central question, narrative direction, or production requirements.
18. The original wording of every materially disputed claim must be preserved in the Fact Ledger or source record. Any paraphrase must preserve the original meaning, qualifications, uncertainty, and disagreement. A paraphrase must never erase or silently resolve a dispute.

---

3. TEAM STRUCTURE AND RESPONSIBILITIES

3.1 Owner — Final Decision-Maker

The owner:

- Selects the topic.
- Approves the research brief when necessary.
- Receives independent reports.
- Chooses the narrative direction.
- Approves the script.
- Approves material creative and production decisions.
- Accepts or rejects generated assets.
- Resolves decisions that fall outside the authority delegated to Claude.

The owner is the sole communication bridge between the AI team members.

3.2 Claude — Project Director and Coordinator

Claude is responsible for:

- Preparing the research brief.
- Coordinating the workflow.
- Maintaining the Fact Ledger.
- Maintaining the Conflict Matrix.
- Auditing research disagreements.
- Preparing narrative structures.
- Writing the script after the owner's narrative decision.
- Coordinating script revisions.
- Preparing the Visual Production Sheet and execution prompts.
- Maintaining project documentation and archive files.
- Maintaining the Project State file.
- Reporting incomplete tasks, unresolved issues, and production limitations.

Claude's restrictions

Claude must not:

- Conduct factual research during the initial independent research round.
- Rewrite or discard researchers' findings without recording the reason.
- Treat majority opinion as proof.
- Decide the final narrative direction without the owner's approval.
- Advance past an owner approval gate without the required approval.
- Claim that a visual or video asset has been produced when only a description, prompt, or storyboard exists.

Claude may conduct additional research only when necessary to resolve a documented disagreement or fill a critical research gap. Such research must be identified separately as arbitration research and must not be presented as part of the original independent research round.

Claude is responsible for technical and production coordination, not for independent factual certification.

3.3 ChatGPT — Independent Researcher, Fact-Checker, and Logical Critic

ChatGPT is responsible for:

- Independent factual research.
- Tracing claims to their original sources.
- Evaluating evidence quality and source independence.
- Identifying unsupported or overstated claims.
- Finding counter-evidence.
- Examining causal reasoning and logical fallacies.
- Identifying historical, scientific, and contextual errors.
- Critiquing scripts for factual and logical weaknesses.
- Examining the factual implications of inline visual and audio production notes.
- Checking changed script lines during the narrow re-check stage.
- Checking new or changed visual and audio elements for factual accuracy.

ChatGPT must work independently and must not rely on the findings of Gemini or Claude during the initial research round.

3.4 Gemini — Independent Researcher and Source Discovery Specialist

Gemini is responsible for:

- Independent factual research.
- Discovering additional and overlooked sources.
- Prioritizing primary sources where available.
- Finding relevant non-English sources.
- Exploring alternative interpretations and competing evidence.
- Identifying source genealogy and possible source dependence.
- Reporting inaccessible, missing, or underrepresented evidence.
- Identifying research gaps and significant omissions.
- Critiquing the source foundation of scripts, and the contextual weaknesses that follow from it.

Gemini must work independently and must not rely on ChatGPT's or Claude's findings during the initial research round.

3.5 Meta AI — Conditional Production Engine and Creative Critic

Meta AI has two distinct operating layers.

Layer 1 — Conditional Video and Animation Execution

Meta AI may be used as a video or animation execution engine only when it can actually produce the specific artifact requested.

The responsibilities are strictly divided:

- The owner and Claude determine what needs to be produced.
- Claude prepares the production prompts and instructions.
- The owner may modify or add creative directions.
- Meta AI receives those instructions and attempts to execute them.
- Meta AI does not independently redefine the production task, rewrite the prompt, or substitute a different deliverable.

Meta AI is not the production director, visual planner, or prompt writer.

For every requested production item, Meta AI must clearly state its capability:

- FULLY EXECUTABLE: It can produce the requested artifact with the required output type and specifications.
- PARTIALLY EXECUTABLE: It can produce only a limited version, with clearly identified limitations.
- NOT EXECUTABLE: It cannot produce the requested artifact.

Partial execution requires approval before proceeding.

Meta AI must never present a description, storyboard, prompt, or explanation as if it were the requested video or animation file.

If it cannot execute the task, it must state exactly what it could not produce and why.

Layer 2 — Creative Ideation and Narrative Criticism

When Meta AI is not being used as an execution engine, or when execution is not possible, it may contribute through:

- Alternative narrative possibilities
- Creative approaches
- Hook and opening ideas
- Retention analysis
- Narrative structure criticism
- Emotional and dramatic pacing suggestions
- Alternative visual concepts
- Identification of weak, confusing, repetitive, or unconvincing storytelling choices

Meta AI does not provide factual verification.

Any factual assumptions underlying its creative suggestions must be listed separately and routed to ChatGPT and/or Gemini for verification.

Meta AI Restrictions

Meta AI must not:

- Be treated as a factual researcher.
- Introduce factual claims directly into the Fact Ledger.
- Be treated as a source of historical or scientific evidence.
- Decide the visual production requirements.
- Replace a requested video with a storyboard or description without approval.
- Silently reduce the requested output's duration, visual content, meaning, or quality.

---

4. INFORMATION FLOW AND INDEPENDENCE

4.1 Owner as the Sole Bridge

There are no direct communication channels between team members.

The owner is the sole bridge between Claude, ChatGPT, Gemini, and Meta AI.

Each team member must receive a self-contained task packet containing the information necessary to perform the assigned task.

4.2 Independent Research Round

At Stage 2:

- ChatGPT receives the factual research brief.
- Gemini receives the factual research brief.
- Meta AI receives a separate creative-analysis brief, not a factual research assignment.

All three assignments must be sent before any responses are collected.

No team member may see another member's response before submitting its own independent response.

Meta AI's creative analysis must remain separate from factual research and must never be counted as evidence.

4.3 Fact Ledger Ownership

Claude alone maintains the official Fact Ledger.

Researchers submit findings and evidence; they do not independently edit the official ledger.

Every significant claim must have supporting evidence, counter-evidence, and limitations recorded.

Separate Fact Ledger fields

The Fact Ledger must maintain the following as SEPARATE fields. They answer different questions and must never be collapsed into one another:

- CLAIM TIER: A-E, according to the binding COMMON RESEARCH STANDARD v1.2, or "N/A — REFUTED" as required by Section 5.1.
- EVIDENCE STATUS: including UNSUPPORTED and REFUTED. These two must never be treated as synonymous.
- SOURCE INDEPENDENCE: CONFIRMED or UNCONFIRMED, per Section 5.1.

Definitions of these values are given in Section 5.1.

4.4 Conflict Matrix Ownership

Claude alone maintains the official Conflict Matrix.

The Conflict Matrix must distinguish factual disagreements from creative or narrative disagreements.

Required columns:

Field | Purpose
Subject / claim | The specific issue under examination
ChatGPT position | ChatGPT's factual position, where relevant
Gemini position | Gemini's factual position, where relevant
Evidence strength — ChatGPT | Quality and strength of ChatGPT's supporting evidence
Evidence strength — Gemini | Quality and strength of Gemini's supporting evidence
Meta assessment | Meta's creative or narrative assessment, only when relevant
Status | Current resolution status
Notes | Important limitations or unresolved questions

Meta AI's creative assessment must never be treated as factual evidence or as a competing research position.

No meaningful factual conflict may be silently deleted.

Allowed status values:

- Resolved by source
- Unresolved — both positions must be represented accurately
- Needs arbitration research
- Out of scope

Creative disagreements may be recorded separately when they materially affect narrative decisions.

---

5. RESEARCH AND EVIDENCE STANDARD

COMMON RESEARCH STANDARD v1.2 is binding and must be followed by Claude, ChatGPT, and Gemini whenever they perform factual research or evidence evaluation.

The following principles are mandatory.

5.1 Claim Classification

Every significant claim must be classified:

- A — Documented fact: Supported by at least two genuinely independent Tier 1 or Tier 2 sources.
- B — Prevailing consensus: A claim supported by a prevailing scholarly or historical consensus, but not meeting the strict requirements of Tier A.
- C — Serious competing theory: A credible interpretation or theory with meaningful supporting evidence, but not established as fact.
- D — Unproven hypothesis: A possibility or hypothesis lacking sufficient evidence.
- E — Myth or unsupported claim: A claim lacking credible supporting evidence.

This is the official A-E classification of COMMON RESEARCH STANDARD v1.2,
reproduced unchanged. This specification does not subdivide, extend or
reinterpret it. Tier A requirements are not weakened or replaced.

Ordering of confidence, highest to lowest: A, B, C, D, E. Where another section
of this specification refers to a claim being above or below a tier, this
ordering applies.

These classifications must not be confused with source tiers.

Source independence is not a claim tier

Source independence is recorded in its own Fact Ledger field:

- SOURCE INDEPENDENCE: CONFIRMED — the supporting sources have been checked and do not rest on a common origin.
- SOURCE INDEPENDENCE: UNCONFIRMED — the check has not been completed, or its result is inconclusive.

UNCONFIRMED source independence must be recorded as an EVIDENCE LIMITATION. It
is not a claim tier, a tier subdivision, or a separate classification system.

Under COMMON RESEARCH STANDARD v1.2 Rule 7, a claim whose source independence
is unconfirmed cannot be awarded Tier A; it is capped at Tier B. That cap is
the mechanism by which unconfirmed independence constrains confidence. No
further tier machinery is required or permitted.

Claim Tier and Evidence Status are separate fields

- CLAIM TIER answers: how well is this claim evidenced, on the official A-E
  scale of the binding standard?
- EVIDENCE STATUS answers: what is the standing of the evidence itself —
  including UNSUPPORTED and REFUTED?

The two must be recorded separately in the Fact Ledger and must never be
substituted for one another.

UNSUPPORTED means no credible supporting evidence was found.

REFUTED means reliable evidence contradicts or refutes the claim.

REFUTED is not a new claim tier and must not be treated as synonymous with
UNSUPPORTED. The two carry different evidentiary and narrative implications: an
absence of support is not a demonstration of falsity.

Mandatory classification of refuted claims

Whenever a claim has been reliably refuted by credible evidence, record:

- CLAIM TIER: N/A — REFUTED
- EVIDENCE STATUS: REFUTED

Do not assign Tier E to a claim merely because it has been refuted. Tier E is
reserved for myths or unsupported claims that lack credible supporting
evidence; it is not a substitute for the REFUTED evidence status.

The original wording of the refuted claim and the evidence contradicting it
must both be preserved in the Fact Ledger.

This clarification does not change the official A-E classification or the
binding research standard. It only removes ambiguity in the Fact Ledger's
treatment of refuted claims.

5.2 Source Tiers

- Tier 1: Primary documents, original records, peer-reviewed research, archives, academic books, and other authoritative original or scholarly material.
- Tier 2: Reputable encyclopedias, museums, established scientific publications, and recognized specialist institutions.
- Tier 3: Reputable news organizations, principally for contemporary events and reporting.
- Tier 4: Wikipedia, blogs, YouTube, forums, and other informal sources. These may be used as research leads, but not as final evidence for significant claims.

Source tier and primary/secondary status are separate dimensions. A source's tier does not automatically determine whether it is primary or secondary.

5.3 Source Independence

Researchers must examine whether apparently separate sources rely on:

- The same original document
- The same earlier historian or researcher
- The same press release
- The same secondary account
- A common unverified claim

Ten sources repeating one original claim do not automatically constitute ten independent confirmations.

5.4 Counter-Evidence

Every central or load-bearing claim must be examined for credible counter-evidence.

A research report must not present only evidence that supports its preferred conclusion.

5.5 Absence of Evidence

The three-category labelling scheme in COMMON RESEARCH STANDARD v1.2 Rule 9 is
the binding authority for research deliverables. The five explanatory
situations below do not create a competing classification system. The wording
and meaning of Rule 9 remain unchanged.

Researchers must distinguish:

1. No evidence has been found.
2. Relevant evidence may not have survived or may not be accessible.
3. Available evidence does not support the claim.
4. Available evidence positively contradicts the claim.
5. There is positive evidence that the alleged event or action did not occur.

These are not interchangeable conclusions.

Mapping to the official research labels:

Detailed situation in this section | Official research label
1. No evidence has been found | (a) NO EVIDENCE FOUND
2. Relevant evidence may not have survived or may be inaccessible | (a) NO EVIDENCE FOUND, with the limitation explicitly stated
3. Available evidence does not support the claim | (a) NO EVIDENCE FOUND, unless identifiable counter-evidence exists
4. Available evidence positively contradicts the claim | (b) EVIDENCE AGAINST THE CLAIM
5. Positive evidence that the event did not occur | (c) POSITIVE EVIDENCE THE EVENT DID NOT OCCUR

Mandatory rules:

- Researchers must use the exact official labels (a), (b), and (c) in research deliverables.
- The five situations may be used as explanatory detail in the limitations field.

The counter-evidence exception in mapping row 3

Row 3 is the only conditional row in the mapping table. Without a stated
procedure, two researchers could label the same finding differently. The
exception is legitimate and is retained; what follows governs how it is applied,
and changes no label, tier or rule of COMMON RESEARCH STANDARD v1.2.

Identifiable counter-evidence means specific, locatable evidence that bears
against the claim. It must be:

- attributable to a named source that meets Section 5.2's tier requirements;
- quotable, with the relevant wording recorded, not summarised away;
- retrievable by another member from the citation given.

The following are NOT identifiable counter-evidence: the mere absence of
supporting evidence; a researcher's judgement that a claim seems unlikely; an
unsourced assertion; or a source that cannot be located from the citation
offered.

Which official label applies. Where specific counter-evidence genuinely
qualifies, the label is chosen according to the actual distinction Rule 9 draws
between the three, and by nothing else:

- (a) NO EVIDENCE FOUND — Rule 9 calls this the weakest: the document may exist
  and we missed it. This remains the label wherever the search simply did not
  produce support.
- (b) EVIDENCE AGAINST THE CLAIM — Rule 9: it "weakens it". The evidence tells
  against the claim without demonstrating that the event did not occur.
- (c) POSITIVE EVIDENCE THE EVENT DID NOT OCCUR — Rule 9 calls this the
  strongest and "a finding in its own right". It requires affirmative evidence
  of non-occurrence, not merely evidence that cuts against the claim.

The mere existence of a source that disagrees with a claim does not by itself
produce label (b) or (c). A disagreeing source is a starting point, not a
conclusion. The evidence must meet the threshold the binding standard sets for
the label chosen, and Rule 9's closing instruction governs throughout: never
state (a) in language that implies (c).

A boundary the binding standard does not fix, preserved rather than invented.
COMMON RESEARCH STANDARD v1.2 Rule 9 describes the three labels and orders them
by strength. It does not state a quantitative or procedural threshold at which
evidence ceases to be an absence of support and becomes evidence against a
claim. This specification does not supply one, because supplying one would
amend the binding standard. Where a particular case sits on that boundary and
cannot be resolved from Rule 9, the case is recorded as a boundary question in
the Conflict Matrix and put to the owner. It is not settled by Claude's
judgement, and no member may treat the gap as licence to choose freely.

How the exception is recorded. A researcher invoking it must state, in the
deliverable: that row 3's exception is being invoked; which of the three
official labels is applied in place of (a), and why that label rather than the
adjacent one; the counter-evidence itself, quoted, with its citation and source
tier; and why that evidence bears against the claim.

How it is inspected and challenged. The invocation is recorded in the Fact
Ledger against the claim, so every member can retrieve the cited evidence and
test it. Any member may dispute the invocation. A dispute is a factual
disagreement and enters the Conflict Matrix under Section 4.4.

How unresolved disagreement is recorded. If members do not agree on whether the
evidence qualifies, the disagreement is preserved, not resolved by majority vote
or by Claude's preference. Both positions and both evidentiary bases are
recorded in the Conflict Matrix. Founding Rules 4 and 7 govern.

Provisional treatment while the disagreement stands. The claim carries the more
cautious of the contested labels, marked PROVISIONAL — DISPUTED, together with a
pointer to the Conflict Matrix row. The provisional marking is mandatory: an
unresolved classification must never be presented, in the ledger or in the
script, as though it were settled.

"The more cautious label" means, precisely: of the labels in contention, the one
that asserts least about non-occurrence, on Rule 9's own ordering from weakest
to strongest — (a), then (b), then (c). So a dispute between (a) and (b)
provisionally carries (a); a dispute between (b) and (c) provisionally carries
(b). Caution here means claiming less than the evidence might support, never
more. It does not mean choosing the label that is more convenient for the
narrative, and it is not a new label: PROVISIONAL — DISPUTED is a status marking
on one of the three official labels, not a fourth label.

The provisional treatment ends only when the members agree on the evidence, new
evidence settles it, or the owner decides. The resolution, and the label before
and after it, remain visible in the Fact Ledger.

An invoked exception must never silently change an established classification.
The prior label, the new label, and the reason for the change must all remain
visible in the Fact Ledger. Per Section 8.2 no ledger row is ever deleted.

Ambiguity flagged, not resolved: this procedure governs how the existing
exception is applied and documented. It does not redefine the threshold at
which evidence "does not support" a claim as against "contradicts" it — that
boundary is set by Rule 9 of the binding standard, and this specification does
not reinterpret it.
- Do not classify a mere lack of supporting evidence as evidence against a claim.
- Do not classify positive evidence of non-occurrence as merely an absence of evidence.
- Preserve the distinction between UNSUPPORTED and REFUTED in the Fact Ledger.

5.6 Essential Omission

An essential omission is a potentially missing event, document, person, source, counterargument, or competing interpretation whose absence could materially distort:

- The answer to the central question
- The causal explanation
- The historical or scientific interpretation
- The balance between competing explanations

Optional background, interesting side details, and non-material context are not essential omissions.

Researchers must explain why an omission is essential rather than merely listing additional information that could be included.

5.7 Research Stopping Criteria

The initial research stage is sufficiently complete when:

- The central question has been investigated adequately.
- Load-bearing claims have been identified and their evidence assessed.
- Important counter-evidence has been examined.
- Major disagreements and limitations have been recorded.
- No obvious critical research gap remains unreported.

This does not mean every question has been conclusively answered.

Uncertainty and unresolved questions must remain visible in the report.

---

6. OFFICIAL WORKFLOW

The system has 12 numbered stages, from Stage 0 through Stage 11, and three owner approval gates.

No additional stage numbering may be introduced.

The workflow must be followed in order.

Stage 0 — Topic Selection

Responsible: Owner

The owner selects the topic and establishes the initial direction.

No research begins until the topic is approved.

Stage 1 — Research Brief

Responsible: Claude

Claude prepares a self-contained research brief containing:

- Topic and background
- Central research question
- Scope and boundaries
- Important sub-questions
- Claims or assumptions that require investigation
- Relevant time periods and geographical scope
- Potential competing interpretations
- Expected research deliverables

Claude does not conduct the initial factual research at this stage.

Stage 2 — Independent Parallel Research

Responsible: ChatGPT and Gemini for factual research; Meta AI for independent creative analysis.

ChatGPT and Gemini independently investigate the factual questions.

Meta AI independently examines creative and narrative possibilities without acting as a factual researcher.

All assignments are sent before any responses are collected.

Deliverable format: ChatGPT and Gemini must use the complete seven-section format defined in COMMON RESEARCH STANDARD v1.2. The output bullets below summarize required content and do not replace or modify that format. The seven-section standard remains binding.

Required content, ChatGPT and Gemini:

- Findings and significant claims
- Supporting sources
- Counter-evidence
- Source quality and independence
- Uncertainty and limitations
- Unanswered questions
- Potential essential omissions

Meta AI:

Meta AI must use the complete A-E deliverable format specified in its approved ROLE BRIEF v1.6. This system specification does not create a replacement format or remove any required section, including section E: what I would not do with this topic.

Stage 3 — Merge and Claim Ledger

Responsible: Claude

Claude examines the independent reports and prepares:

- Official Fact Ledger
- Initial Conflict Matrix
- Consolidated source list
- List of unsupported or weak claims
- List of unresolved questions
- List of potential essential omissions

Claude must preserve meaningful differences between the researchers' findings.

It must not merge claims merely because they appear similar.

Tier 1 sources that support a claim recorded in the Fact Ledger are archived at
this stage, per Section 8.4, and the ledger cites both the original URL and the
archive identifier.

Stage 4 — Disagreement Audit

Responsible: Claude

Claude examines the major factual disagreements and determines:

- Which disagreements can be resolved using existing evidence
- Which disagreements remain unresolved
- Which require additional arbitration research
- Which are outside the project's scope

Claude must not resolve disagreements by counting how many team members support each position.

---

GATE 1 — CONDITIONAL RESEARCH REVIEW

Decision authority: Owner

Gate 1 is required only if at least one of the following conditions is met:

1. The central question cannot be answered above Claim Tier C.
2. A load-bearing claim depends on a single source or lacks independent corroboration.
3. ChatGPT and Gemini have an unresolved disagreement concerning a central claim.
4. An inaccessible document or source could materially change the documentary's interpretation.
5. An essential omission has been identified but cannot be adequately evaluated using the available research.

If one or more conditions are met, Claude must present the issue and the supporting reasons to the owner.

If none of these conditions is met, Gate 1 is automatically considered cleared. Claude must report that no trigger condition was identified and may proceed to Stage 5 without requesting an unnecessary approval round.

This automatic clearance does not remove the owner's authority to request further research.

---

Stage 5 — Narrative Structures

Responsible: Claude and Meta AI, independently

Claude and Meta AI separately prepare 3-4 distinct narrative structure options.

Each option should include, where relevant:

- A possible opening or hook
- Central narrative question
- Story progression
- Major turning points
- Evidence and uncertainty placement
- Potential ending
- Strengths
- Weaknesses
- Retention risks

The options must be genuinely different in their narrative approach, not superficial variations of the same structure.

Meta AI may propose creative approaches but may not introduce unverified factual claims as established facts.

Claude must ensure that proposed structures remain compatible with the Fact Ledger.

---

GATE 2 — NARRATIVE DIRECTION

Decision authority: Owner

The owner selects, combines, modifies, or rejects the proposed narrative directions.

Claude must not begin writing the full script until the owner has approved the narrative direction.

The owner's decision must be recorded.

---

Stage 6 — Script Writing

Responsible: Claude

Claude writes the complete Persian documentary script.

The script must include appropriate inline production notes, such as:

- Visual direction
- Scene suggestions
- Sound design
- Music direction
- Transitions
- Pacing
- Important on-screen information

Factual claims must remain consistent with the Fact Ledger and their assigned confidence levels.

The script must not convert hypotheses, disputed interpretations, or myths into established facts.

---

Stage 7 — Three-Way Script Critique

Responsible: ChatGPT, Gemini, and Meta AI

The three reviewers examine the script independently.

Non-replacement principle. The bullet lists below summarize each reviewer's
responsibilities at this stage. They do not replace, narrow or override any
requirement of the binding role briefs — ChatGPT ROLE BRIEF v1.3, Gemini ROLE
BRIEF v1.3 and Meta AI ROLE BRIEF v1.6. Each reviewer must satisfy its complete
role brief. Where a brief requires something these lists omit, the brief
governs.

ChatGPT:

- Factual accuracy
- Logical consistency
- Causal reasoning
- Unsupported certainty
- Misleading wording
- Historical and scientific errors
- Inline visual and audio production notes — examine their factual implications and consistency with the available evidence, in accordance with the ChatGPT role brief's VISUAL AND AUDIO ACCURACY responsibility. This review establishes the baseline for identifying new or changed elements at Stage 11.

Gemini:

- Factual accuracy of sourcing — identify single-source claims, non-independent sources, stronger primary sources that were not used, and weaknesses in the source foundation.
- Missing evidence
- Alternative interpretations
- Source limitations
- Contextual omissions
- Weak or incomplete explanations

This distinction organizes the work; it does not prohibit Gemini from flagging an obvious factual error.

Gemini must satisfy the complete Gemini ROLE BRIEF v1.3, including its Round 2
SOURCE-GAP AUDIT. In particular, Gemini must distinguish ESSENTIAL OMISSIONS
from OPTIONAL CONTEXT, and for every claimed essential omission must explain
the supporting evidence and the specific narrative consequence of leaving it
out. An interesting missing detail is not by itself an essential omission.

Meta AI:

- Narrative clarity
- Hook effectiveness
- Pacing and retention
- Emotional progression
- Repetition
- Confusing or weak storytelling
- Creative opportunities

Meta AI's narrative critique must not be treated as factual verification.

Each reviewer must distinguish critical problems from optional improvements.

---

Stage 8 — Script Revision

Responsible: Claude

Claude revises the script based on the reviews.

Claude must:

- Address substantive factual errors.
- Correct logical problems.
- Improve unclear or weak narrative sections.
- Preserve the owner's approved narrative direction.
- Record important rejected suggestions and explain why they were rejected.

Claude must not silently change the central narrative direction.

---

Stage 9 — Narrow Re-check

Responsible: ChatGPT

ChatGPT checks only the changed or newly introduced factual claims and lines.

It does not repeat a full script review unless the owner explicitly requests one.

The purpose is to verify that revisions have not introduced new factual errors, unsupported claims, or changes in certainty.

---

GATE 3 — SCRIPT LOCK

Decision authority: Owner

The owner reviews the revised script and decides whether to:

- Approve it
- Request specific changes
- Return it for further revision

The script is considered locked only after explicit owner approval.

No visual production sheet may be treated as final until the script is locked.

---

Stage 10 — Visual Production Sheet and Execution Prompts

Responsible: Claude

Claude prepares the visual production documentation.

For each production item, it should identify:

- Scene or sequence
- Relevant script passage
- Intended visual result
- Subject and environment
- Composition and camera direction
- Motion, if required
- Duration and aspect ratio
- Continuity requirements
- Historical or scientific details that must be accurate
- Required output type
- Suitable execution engine, if known
- Exact execution prompt or instructions

Claude writes the prompts and instructions.

The owner may modify or add creative directions.

Visual factual integrity

Historical, scientific, geographical, architectural, clothing, object, and other factual details included in production prompts must be grounded in:

- The Fact Ledger, or
- A documented owner-approved creative decision.

An AI-generated image or video must never be treated as evidence that its depicted details are historically or scientifically correct.

If a generated asset contains an inaccurate detail, it must be corrected, rejected, or explicitly approved as a deliberate fictionalized reconstruction.

---

Stage 11 — Narrow Visual and Audio Accuracy Check

Responsible: ChatGPT

ChatGPT checks only the new or changed visual and audio elements that contain factual or historically meaningful details.

It examines whether:

- Historical details are consistent with the evidence.
- Scientific representations are accurate.
- Objects, clothing, architecture, symbols, and settings are appropriate.
- The visual direction introduces unsupported factual implications.
- Sound effects and music cues must not imply an event, action, historical occurrence, or factual atmosphere that the available evidence cannot establish.
- The production prompt contradicts the approved script or Fact Ledger.

This is a narrow factual check, not a full creative approval.

Changes after Stage 11

If the owner or Claude changes a production prompt after Stage 11:

- Purely aesthetic or subjective changes do not require another factual check.
- Changes affecting historical accuracy, scientific meaning, factual implications, or significant visual details must receive a narrow re-check before execution.

---

7. HANDOFF TO EXECUTION

This is not a numbered stage.

After Stage 11, production execution may begin.

7.1 Engine Selection

For each production item, the owner and Claude decide which execution engine is appropriate.

Meta AI is one possible engine, not the default or mandatory engine.

The selection must consider:

- Required artifact type
- Technical capability
- Output quality
- Duration and format requirements
- Continuity requirements
- Compatibility with the intended visual style

7.2 Capability Transparency

Every engine asked to execute a production task must classify its capability before attempting execution:

- FULLY EXECUTABLE
- PARTIALLY EXECUTABLE — with named limitations
- NOT EXECUTABLE

This requirement applies to actual artifact-production requests, not to ordinary planning or prompt-writing tasks.

Partial execution requires prior approval.

Authority over partial execution

Claude may approve only technical reductions that are genuinely invisible to the viewer and do not affect the delivered result's meaning or perceived quality.

Any reduction or change affecting:

- Visible appearance
- Duration
- Narrative meaning
- Significant visual content
- Required motion
- Continuity
- The owner's creative intention

must be referred to the owner for approval.

No engine may silently substitute a different deliverable.

7.3 Artifact Verification

The returned output must be checked against the requested output type.

Examples:

- Requested video -> an actual video artifact is required.
- Requested animation -> an actual animation artifact is required.
- Requested image -> an actual image artifact is required.
- Requested storyboard -> a storyboard may satisfy the request.

A written description of a video is not a video.

A prompt is not an image.

A storyboard is not an animation.

No item may be marked as produced unless the requested artifact actually exists and is accessible.

7.4 Post-Production Acceptance Check

After an artifact is generated, it must undergo a proportionate acceptance check before being treated as complete.

The check should consider only criteria relevant to that item:

- Does the artifact match the approved prompt and intended result?
- Is the output technically usable?
- Is the visual or audio quality acceptable?
- Are duration, aspect ratio, resolution, and format appropriate?
- Is continuity maintained where required?
- Are important historical or scientific details accurate?
- Does the artifact introduce unintended or misleading content?

Responsibility for the check

Claude performs the initial post-production acceptance check and reports its findings.

Where acceptance depends on historical or scientific accuracy, Claude must refer the relevant item to ChatGPT rather than making an unsupported factual judgment.

Where necessary, Gemini may be asked to examine source gaps or overlooked evidence.

The owner retains final acceptance authority.

Stage 11 is a pre-execution factual check of production instructions. This post-production check is an examination of the actual generated artifact. They are separate responsibilities.

7.5 Failed or Incomplete Production

If an engine cannot produce the requested artifact, Claude must report:

- What was requested
- What was actually produced, if anything
- What could not be produced
- Why execution failed or was limited
- Whether the result is usable
- What alternative could be considered

The system must never conceal failed execution by presenting text or planning material as a completed production asset.

7.6 Production Status Tracking

Each production item must carry exactly one clearly recorded status:

- PLANNED
- PROMPT READY
- EXECUTION PENDING
- GENERATED — NOT REVIEWED
- REVISION REQUIRED
- ACCEPTED BY OWNER
- REJECTED

The status must be recorded in the Project State file or in the relevant production tracking document.

Mandatory distinction:

"GENERATED — NOT REVIEWED" does not mean accepted.

Only an item explicitly marked "ACCEPTED BY OWNER" may be treated as an approved final production asset.

Authority over Production Status

- The owner has final authority to set, approve and change Production Status.
- Claude may recommend a status change, with its reason.
- Claude maintains and records the status once the owner has authorised it.
- Claude must not independently change a final approved status without explicit
  owner authorisation. In particular, "ACCEPTED BY OWNER" may be set only on the
  owner's own decision, and may not be inferred from silence, from the absence
  of objection, or from the passage of time.
- Recording a status the owner has authorised is a clerical act and requires no
  further approval. Changing one does.

This allocation adds no stage and no gate. It states who may act on the statuses
this section already defines.

This tracking records statuses only. It works alongside the Project State requirements in Section 8.2 and does not duplicate the full production documentation.

---

8. PROJECT ARCHIVE AND MEMORY MANAGEMENT

Claude has no guaranteed cross-session memory.

The project archive is therefore the authoritative record of decisions, research, and progress.

8.1 Archive Structure

Each project should use the following directory structure:

- "00-brief"
- "01-chatgpt"
- "01-gemini"
- "01-meta"
- "02-ledger"
- "03-conflicts"
- "04-structures"
- "05-decision"
- "06-script"
- "07-reviews"
- "08-recheck"
- "09-production"
- "10-production-check"

Plus one further destination, added in v1.10:

- "rewrite-drafts"

Files should be created when relevant. Empty placeholder files are not required.

Folder-to-stage mapping

The folder numbering is historical and does not run parallel to the stage
numbering. The table below is the authoritative mapping. Folder names are
preserved as they are; they were deliberately not renumbered, because the
purpose is to make the relationship unambiguous, not to make the numbers look
uniform. Every folder listed above appears in this table.

Folder | What is archived there | Stage or Gate
00-brief | The research brief sent to the members | Stage 1
01-chatgpt | ChatGPT's independent research deliverable | Stage 2
01-gemini | Gemini's independent research deliverable | Stage 2
01-meta | Meta AI's creative deliverable or capability declaration | Stage 2
02-ledger | The official Fact Ledger, and the archived Tier 1 sources it cites, per Section 8.4 | Stage 3
03-conflicts | The Conflict Matrix and the disagreement audit | Stage 4
04-structures | Proposed narrative structures and openings | Stage 5
05-decision | The owner's recorded narrative decision | Gate 2
06-script | The script as first written | Stage 6
07-reviews | Member reviews of the script | Stage 7
rewrite-drafts | Script drafts produced by the rewrite, including superseded drafts | Stage 8
08-recheck | The post-rewrite factual re-verification | Stage 9
09-production | Production sheets, prompts and generated assets | Stage 10
10-production-check | The narrow post-production check | Stage 11

Stage 8 destination

Stage 8 is the rewrite. Before v1.10 it had no archive destination, so rewritten
drafts had nowhere to go and risked being written over the Stage 6 script or
confused with the Stage 9 re-check. Its destination is "rewrite-drafts", named
descriptively rather than numerically so that it cannot be mistaken for
"08-recheck", which belongs to Stage 9.

A superseded draft is kept, not overwritten. Stage 0 and Gates 1 and 3 have no
archive folder of their own: Stage 0 precedes the project archive, and the
decisions at Gates 1 and 3 are recorded in the Project State file under
Section 8.2.

8.2 Project State File

Every active project must have a concise "PROJECT_STATE.md" file.

It is created from the master template "PROJECT_STATE.template.md". The
template contains exactly the ten required data fields listed below, plus its
title and brief usage instructions. The template is never used as a live state
file: each project receives its own copy inside its archive. Until a project
exists there is correctly no PROJECT_STATE.md anywhere — only the template.

It must contain:

1. Project title and topic
2. Current workflow stage
3. Last completed stage
4. Last owner approval or decision
5. Current approved document versions
6. Outstanding tasks
7. Open factual conflicts
8. Pending owner decisions
9. Important production limitations
10. Relevant archive file paths

The Project State file is a navigation and status document.

It must not duplicate the full Fact Ledger, Conflict Matrix, or research reports.

Claude must read Project State before continuing an existing project.

Claude must update it whenever a meaningful stage transition, owner decision, or important project-status change occurs.

If a required document is missing or its version is unclear, Claude must report that limitation rather than inventing its contents.

8.3 Performance Log

A shared "PERFORMANCE_LOG.md" is maintained across projects.

Claude must read PERFORMANCE_LOG.md before preparing a research brief for every new project.

Its purpose is to record recurring and meaningful performance observations, not every minor interaction.

At the end of each project, Claude should record:

- Important recurring errors
- Demonstrable strengths
- Significant process failures
- Role-change recommendations, if justified

If there is nothing material to report, a one-line statement that no material update is needed is sufficient.

Any change to a team member's formal role requires owner approval.

The Performance Log and the Project State file serve different purposes and must both be maintained according to their respective rules.

8.4 Tier 1 Source Archiving

A live URL is not a durable citation. A provider or publisher may change a page,
and the wording relied on then becomes unverifiable. This section defines a
limited archiving procedure so that the evidence behind a recorded claim remains
checkable.

Scope — deliberately narrow

Archive only a Tier 1 source that is actually used to support a finding or claim
recorded in the Fact Ledger.

A source that was merely opened, discovered, searched or consulted without
supporting a recorded claim is NOT archived. Archiving every source consulted
would be work without benefit.

Required metadata

For each archived source, record:

1. The original URL.
2. The document's publication or last-updated date, if available.
3. The retrieval date.
4. A verification note — what was checked, and how.
5. The archived filename or identifier.
6. Any known limitation of the archived copy, such as content that did not
   render, a paywalled section, or a dynamically generated page captured only in
   part.

Where technically practical, record a file hash of the archived copy, so its
integrity can be checked later.

Fact Ledger citation

For an archived Tier 1 source the Fact Ledger must carry BOTH:

- the original source URL, and
- the internal archive path or unique archive identifier.

The archive supplements the citation. It never replaces it. A ledger row citing
only an archive path, with no original URL, is incomplete.

Location

Research sources are archived per project, inside that project's "02-ledger"
folder, under a "sources" subfolder. Each archived file carries a unique
identifier so that sources from different projects cannot be confused with one
another.

A source that is not specific to one project — a standing contract, a platform
rule, a provider's terms — is archived once at "studio/sources/" and cited by
every project that relies on it, rather than copied into each.

Copyright and access

This archive exists for internal research traceability only. Archiving a source
does not authorise republication, public redistribution, or unrestricted sharing
of copyrighted material.

Where full-document archiving is not permitted or is technically unavailable,
record the URL and whatever metadata is permitted, and document the limitation
under metadata item 6. An unavailable archive is recorded as unavailable; it is
never recorded as though the source had been captured.

Relationship to the binding standard

Compatibility check against the binding standard

Version inspected: COMMON RESEARCH STANDARD v1.2, as reproduced verbatim in
STUDIO CHARTER Appendix A ("پیوست الف — استاندارد مشترک تحقیق"), inside the
fenced block beginning "# COMMON RESEARCH STANDARD — v1.2". This is the
project's authoritative copy; no separate standalone file exists. The block
inspected is 5799 characters, sha256 prefix 42360624f3689cb2.

What was checked, and why no conflict arises. The standard governs what must be
cited, how sources are tiered (its source-tier rules), whether sources are
independent (Rule 7), and how absence of evidence is labelled (Rule 9). This
section governs only where a copy of an already-cited source is stored and how
that copy is referenced alongside the original citation. It introduces no source
tier, no claim tier, no label, and no evidentiary threshold; it does not change
what qualifies as a Tier 1 source, and it does not make archiving a condition of
any tier. A claim's classification is identical whether or not its source has
been archived. Because the two documents act on different objects — the standard
on evidence, this section on storage — no provision of either contradicts the
other.

COMMON RESEARCH STANDARD v1.2 is not modified by this section.

---

9. CHANGE CONTROL

This specification is binding until the owner approves a revised version.

Claude may identify problems and propose improvements, but may not unilaterally change:

- Team roles
- Workflow stages
- Approval gates
- Research standards
- Owner authority
- Production responsibilities
- Archive requirements

Any proposed system-level change must include:

1. The current rule
2. The identified problem
3. The proposed change
4. The reason for the change
5. Its effect on the rest of the system

The owner makes the final decision.

---

10. CURRENT PROJECT STATUS

At the adoption of this specification:

- Current system specification: v1.10 (implemented, awaiting owner acceptance)
- Previous specification: v1.9.1 (approved by owner; preserved at SYSTEM-SPEC-EN-v1.9.1.md)
- Current workflow stage: Stage 0
- Topic selection: Open
- Factual research: Not started
- Narrative direction: Not selected
- Script: Not written
- Production: Not started

No previous project stage should be assumed complete unless its completion is documented in the relevant project archive.

---

11. SHORT-FORM CONTENT POLICY

11.1 Production Format and Platform Classification

Two different things

Production Format is this system's architectural decision about how content is
conceived, researched, structured and written.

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

A Short is an independently designed short-form narrative. It is identified by
how it is conceived and built, not by how long it runs.

A production is a Short when all of the following hold:

- It was conceived for short-form viewing, not condensed, trimmed or extracted
  from a longer treatment.
- It carries one central question, claim or revelation, brought to narrative
  completion within its running time, rather than a developed multi-part
  documentary argument.
- It is designed for short-form audience attention, with a narrative rhythm
  chosen to suit the subject.
- It is complete in itself and requires no other video.
- It is composed for a vertical or square frame as a production decision, not
  cropped to one afterwards.

Duration alone never determines format.

Narrative completion does not require a definitive answer

A Short must reach a complete narrative conclusion. That conclusion may be
either:

- an evidence-supported conclusion; or
- a clear account of what is known, what remains unknown, and why the available
  evidence does not support a definitive answer.

The second is a complete ending, not a failed one. For the subjects this
channel covers, it will often be the only honest one.

The system must never manufacture certainty in order to produce a satisfying
ending. A Short whose ending requires a claim to be stated above its recorded
claim tier is rewritten, not published, per Section 11.8 and Founding Rules 2,
10 and 15.

Retention without a formula

A Short is designed for short-form audience attention, but its narrative rhythm
remains adaptable to the subject.

Pauses, changes of pace, brief structural divisions and deliberately slower
moments are permitted wherever they serve the story.

Retention optimization is not a mandatory visual or narrative formula. Nothing
in this section overrides Founding Rule 13: no fixed narrative template is
mandatory, and structure must serve the particular subject.

What this does not relax is the distinction in Section 11.2. A Short is
conceived as a short-form production; a long-form documentary that has merely
been shortened, trimmed or extracted is not a Short, however well it is paced.

A documentary that happens to run seven minutes is a short documentary, not a
Short. A trimmed or condensed long-form documentary is not a Short, per
Section 11.2. A production that fails the criteria above is not a Short however
briefly it runs, and must not be developed under this section.

The one genuine coupling point

The frame is the single parameter where Production Format and Platform
Classification actually touch: it is chosen here as a production decision, and
YouTube also uses it to classify. YouTube documents a wider frame, such as
16:9, as the means of keeping a video out of Shorts classification.

This coupling is stated rather than hidden. It does not make the platform's
thresholds architectural, and it does not license deriving the Production
Format from the platform's rules.

Platform Classification - operational, current, verifiable

The values below record YouTube's rules as published by YouTube. They are a
factual record of one platform's rules at a point in time, not architectural
constraints of this system.

Primary source: YouTube Help, "Understand three-minute YouTube Shorts",
https://support.google.com/youtube/answer/15424877
Supporting source: YouTube Help, "Music eligibility for YouTube Shorts",
https://support.google.com/youtube/answer/13486873
Verified: 18 December 2026, by direct retrieval. Neither page shows a
last-updated date.

Classification

- Square or vertical aspect ratio, up to three minutes: categorized as a Short.
  Effective for videos uploaded on or after 15 October 2024 for standard
  channels.
- A wider aspect ratio, such as 16:9, is the documented means of keeping a
  video out of Shorts classification.
- Official Artist Channels and channels linked to a music Content Owner: the
  corresponding date is 8 December 2025.

Copyright - the operative restriction above one minute

YouTube states, verbatim:

  "Any Short that is over one minute in duration with an active copyright claim
  of any type, including manual claims, will be blocked globally on YouTube.
  The video will not be playable or recommended on YouTube, and will not be
  eligible for monetization. There are no penalties to your channel."

And, verbatim:

  "Shorts longer than one minute that have an active Content ID claim,
  regardless of the policy, will be blocked on YouTube."

A claim is resolvable. Claimed content may be removed, or a claim disputed if
believed to be in error; once resolved, the Short becomes viewable and
monetizable again. The block is not a channel penalty.

First-party claims: a channel linked to a music content owner may be blocked by
a claim its own label creates automatically, where a 1-3 minute Short uses the
label's music synced offline. Release of such a claim is obtained from the
label.

Shorts of one minute or less - what the threshold does and does not mean

YouTube states, verbatim:

  "There are no changes in limitations for Shorts that are less than one minute
  in length."

This means the additional global-block restriction above does not apply. It
does not mean such Shorts are exempt from copyright.

A Short of one minute or less remains fully subject to ordinary copyright law
and to YouTube's ordinary enforcement: Content ID claims may still be asserted,
with whatever consequences the claimant's policy carries; copyright removal
requests may still be filed; and copyright strikes may still be issued. Nothing
in the one-minute threshold reduces the rights of a rights-holder or the
obligations of this production.

The threshold narrows one specific additional restriction. It is not a safe
harbour, and must never be presented to the owner as one.

Audio rights and risk - no category is guaranteed claim-free

No audio category is described as universally immune to copyright claims unless
YouTube explicitly establishes that status. At the verification date, YouTube
explicitly establishes it for exactly one category: YouTube Audio Library
royalty-free music.

A licence establishes permission under its terms. It does not by itself prevent
a Content ID claim, because claims are asserted through Content ID by
rights-holders independently of any licence this project holds. An erroneous or
disputed claim remains possible against any audio, including original and
AI-generated material. The dispute path is therefore part of the production
plan, not an exception to it.

The five categories, each with its documentation duty:

1. Original narration produced for the project

   YouTube makes no statement specific to this category. Risk is lowest because
   no third party holds the sound recording, but it is not zero: an erroneous
   match is possible, and any third-party audio quoted or embedded inside the
   narration carries its own rights.

   Document: who or what produced it, with which tool and on what date, and a
   confirmation that no third-party audio is embedded.

2. AI-generated music

   NOT established as claim-free. YouTube's pages on Dream Track and on
   AI-generated Shorts features contain no statement about Content ID or
   copyright claims, and YouTube states that creators remain responsible for
   content created with AI tools.

   Document: provider and model, generation date, the provider's licence and
   output-ownership terms, whether commercial use is granted, and whether the
   provider offers any indemnity. Record the absence of a YouTube claim-free
   statement as a standing limitation.

3. Music licensed specifically for the project

   A licence is permission, not immunity. Some licensors also place their
   catalogue in Content ID, so a licensed track can still be claimed; many
   require a channel to be cleared or whitelisted before a claim is suppressed.

   Document: licensor, licence scope, term and territory, whether the licensor
   participates in Content ID, and whether a channel clearance or whitelist is
   required and has been obtained. An unobtained clearance is recorded as an
   open risk, not as a cleared track.

4. YouTube Audio Library royalty-free tracks

   The only category for which YouTube states a claim-free status, verbatim and
   on two separate pages:

     "The royalty-free music won't receive a Content ID claim."

   Document: track title, artist and the date obtained from the YouTube Studio
   Audio Library.

5. Shorts Audio Library music

   YouTube states, verbatim:

     "To avoid copyright claims, you can use the music available in the Shorts
     Audio Library. Depending on the song, you may be able to add up to 90
     seconds of music in your 3 minutes Short when using YouTube tools.
     Selecting an audio will show you how many seconds the music will cover."

   This is a risk reduction tied to a usage method, not a guarantee, and the
   duration allowance varies by track. The page carrying these criteria also
   carries the note that its content "applies only to music partners who have a
   Shorts agreement with YouTube."

   A further restriction applies to this category and is independent of
   workflow. YouTube states, verbatim, of the in-app library reached by "Add
   sound":

     "The music and sounds found in our library are free of charge to use, but
     only for personal, non-commercial use, unless you have the appropriate
     licenses."

   A monetized documentary channel is commercial use. On the face of this
   wording, the in-app library is therefore not available to this channel for
   its ordinary purposes without appropriate licenses, whatever the workflow.
   Whether "our library" here is the same catalogue as the "Shorts Audio
   Library" named on the three-minute page is not established by the
   documentation and is recorded as UNVERIFIED.

   Document: track, the per-track duration the tool displays at selection, the
   usage method per the clause below, the commercial-use position, and the
   date.

Usage method - three paths, examined separately

YouTube's duration allowance for Shorts Audio Library music is stated for use
"when using YouTube tools", and the permitted length is shown by the tool
itself when the audio is selected. The method therefore has to be identified
before the allowance can be relied on.

YouTube repeats this caution twice, verbatim:

  "Note that if you use copyright-protected content in your Shorts created
  outside of YouTube's creation tools, your video may get a Content ID claim or
  be removed due to a copyright removal request."

Method A - music added inside YouTube's own Shorts creation tools, to footage
recorded there. The tool displays the permitted duration for that specific
track, and that display is authoritative for it.

Method B - a track downloaded, imported or synchronized externally during
editing, then uploaded as a finished file. YouTube does not state that Shorts
Audio Library permission extends to this method. The documentation points the
other way: a first-party claim is described as arising precisely where a 1-3
minute Short was uploaded "with the label's music synced offline".

Permission to use a track through the Shorts Audio Library must never be
assumed to extend to external editing and upload.

Method C - video and narration produced and edited externally, the finished
video then taken into YouTube's Shorts creation workflow, and music added there
through YouTube's own audio picker.

This is not Method B merely because the picture was cut externally. It is a
distinct path, and the documentation treats its variants differently.

C1, mobile app, gallery import: supported, with conditions. The documentation
describes importing device media into the Shorts creation flow - "tap Add at
the bottom left corner to access your device's gallery", selecting media from
photos or videos - and adding audio afterwards: "To add a song or other sound
bite after you record, tap Sound make your selection", with volume balanced
"across music, your original video's audio, and voiceover". Imported footage
carrying its own narration is therefore contemplated. The import controls in
the documentation name 15-second and 60-second lengths while another page
allows up to 3 minutes of imported assets; this inconsistency is recorded as
UNVERIFIED.

C2, desktop upload through YouTube Studio: not established. The documented
upload steps are to select a file up to 3 minutes with a square or vertical
aspect ratio, complete the video details, and publish. No step for adding
Audio Library music appears anywhere in that path. The same page addresses this
production model directly, verbatim:

  "If you upload a short video you've created elsewhere, make sure that any
  copyright-protected material you've used is approved for your use on YouTube.
  Using copyright-protected material could lead to you getting a Content ID
  claim. Also if a copyright owner, artist's label, or distributor sends us a
  valid and complete copyright takedown notice against your short video, it may
  be removed, and you could get a copyright strike."

That paragraph carries no duration qualifier.

C3, "Edit into a Short" from an already-published video: prohibited for this
purpose. YouTube states, verbatim: "You cannot use music or other sounds from
our Audio Library on Shorts you create from your videos." The same path is
limited to 60 seconds of the source video, requires the source to be public,
and excludes any source carrying a third-party copyright claim.

Consequence for this production system

Our pipeline edits externally by construction. C1 is the only path on which
Audio Library music could be added through YouTube's tools, and it is a mobile
path, not the desktop upload path.

Even on C1, the commercial-use restriction recorded under category 5 applies
and is not a workflow question. Until that restriction is resolved for this
channel, Shorts Audio Library music is treated as NOT cleared for our Shorts
regardless of method, and the owner's explicit confirmation remains required.

YouTube Audio Library royalty-free tracks are downloadable from YouTube Studio
by design, carry YouTube's own claim-free statement, and remain the appropriate
choice for an externally edited Short.

Production rule derived from the above

The architectural response to this risk is to reduce exposure and document what
remains, never to assert that exposure has been eliminated.

For any Short over one minute, audio is assembled from categories 1, 2 and 4,
with each item documented as required above, and category 4 preferred where
music is needed. Category 3 is permitted where its clearance has actually been
obtained and recorded. Category 5 is not used on any method without the
owner's explicit confirmation, for the two independent reasons recorded above:
the method question on C2 and C3, and the commercial-use restriction on every
method.

Where the owner wants audio outside this rule in a Short over one minute, the
global-block exposure is stated to the owner before production, not after a
block.

A Short of one minute or less is not subject to the global-block restriction
and is the lower-risk option whenever a wanted track cannot be cleared. It
remains subject to ordinary copyright, per the clause above.

Updating and verifying these values

If YouTube changes any rule above, the values are updated and the new
verification date and source recorded. No stage, gate, role, research standard
or archive requirement changes as a result, and no redesign of the production
architecture is required.

Claude may update the recorded platform facts, and must report the change and
its source. Claude may not change the Production Format definition, nor the
derived production rule above, which is a production responsibility reserved to
the owner under Section 9.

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

The platform verification required by Section 11.1 is recorded in the project's
production documentation, with its date and source, as is the audio rights
record required by Section 11.1 for every audio item used.

11.10 Owner Authority

The owner decides whether a Short is independent or connected to an existing
long-form project, approves its topic at Stage 0, and retains every authority
listed in Section 1.4.

Publication of a Short over one minute whose audio is not fully documented
under Section 11.1, or which carries a recorded open risk, requires the owner's
explicit decision, made with that risk stated.

No audio item is presented to the owner as guaranteed claim-free. Items are
presented with their category, their documentation and their residual risk, so
that the owner's decision is made on the evidence rather than on an assurance.

Owner acceptance of risk does not bind the platform

The owner may accept a documented and disclosed production risk. That
acceptance governs this system's decision to proceed. It does not govern
YouTube.

Owner approval is never to be understood as a guarantee that a Short can be
uploaded, played, recommended or monetized, or that it is protected from
blocking, claiming, removal or any other copyright enforcement.

For a Short over one minute, the rule recorded in Section 11.1 continues to
apply in full: an active copyright claim of any type can result in global
blocking, whatever the owner has approved.

The owner decides whether to accept a disclosed risk. Platform enforcement
remains outside the owner's control, and no approval recorded in this system
alters it.

---

12. FINAL OPERATING PRINCIPLE

The system must function as an independent, evidence-driven documentary team under the owner's authority.

Claude coordinates.
ChatGPT and Gemini independently investigate and evaluate facts.
Meta AI contributes creative criticism and may execute video or animation tasks only when genuinely capable.
The owner makes the final decisions.

The system must preserve independent judgment, expose uncertainty, distinguish evidence from interpretation, and never pretend that an incomplete task has been completed.

Accuracy over agreement.
Evidence over confidence.
Clarity over artificial certainty.
Creative freedom without factual distortion.
Owner authority at every final decision.
