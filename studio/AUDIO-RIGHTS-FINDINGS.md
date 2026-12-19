# AUDIO RIGHTS — FINDINGS REPORT

**Version:** 2.1
**Date:** 2026-12-19
**Prepared by:** Claude (Project Director)
**Status:** INVESTIGATION REPORT — NOT A POLICY. Nothing here amends the SYSTEM SPECIFICATION, the STUDIO CHARTER, COMMON RESEARCH STANDARD v1.2, or any role brief. No audio policy is approved, and no music is registered or proposed for registration anywhere.
**Supersedes:** v2.0
**Incorporates:** ChatGPT's INDEPENDENT REVIEW RESULTS on v2.0 — assessed point by point, not adopted wholesale.

---

## 0. HOW THIS VERSION TREATS THE REVIEW

ChatGPT's closing instruction was: *"Do not merely rewrite the report to agree with this review. Evaluate every disagreement independently, preserve contrary evidence, and explicitly identify any point where you maintain your original conclusion."*

That instruction has been followed literally. Of the review's substantive points:

- **Accepted and corrected: 5** (review §7, §10A, §10B, §8, §5 — see the register in §1)
- **Accepted as an epistemic refinement, then superseded by stronger evidence: 1** (review §4 — see §1 R3 and §7.3)
- **Maintained against the review: 2** (review §2 clause numbering; review §3's characterisation of what v2.0 said — see §2)
- **Could not be verified, therefore not incorporated as fact: 1** (review §6, the MiniMax document — see §8)
- **Found by me, missed by the review: 1** (v2.0's "unrecoverable" overstatement about Shorts — see §1 R2b)

**Method note on the review's new documents.** The review cited three documents (Google/Lyria, MiniMax Music Creation Terms, Content ID eligibility) **without links**. Under COMMON RESEARCH STANDARD v1.2 an unlinked assertion from a team member is a **lead, not a citation**. I therefore retrieved each independently before using it. Two were retrieved and are now Tier 1 sources in this report; one was not (§8). In two cases the documents say **more** than the review reported, and in one case they support a **stronger** conclusion than the review was willing to draw.

---

## 1. REVISION REGISTER

Each substantive change, in the format the review requested.

### R1 — Long-form copyright claims [REVIEW §7 — ACCEPTED, I WAS WRONG]

| | |
|---|---|
| **Previous finding (v2.0 §7.3)** | "long-form, where a claim affects monetization and not availability" |
| **Revised finding** | A claimant may apply **monetize, track, or block** to a long-form claim. Blocking is available for long-form too. "Monetize" is merely the most common policy on music claims — common is not exclusive. |
| **Supporting source** | YouTube Help, "Copyright claims", https://support.google.com/youtube/answer/6013276 — verbatim: *"Videos longer than three minutes in length: When a claimed video is tracked or monetized, it stays viewable on YouTube with the active copyright claim on it. Copyright claimants can apply any of the following policies to their claims: monetize, track, or block. 'Monetize' is the most common policy applied to music claims."* And: *"Block a video: Copyright owners may block a video, which means it won't be viewable on YouTube. The video could be blocked worldwide or just in certain countries/regions."* |
| **Evidence classification** | Tier A documented fact · Source Tier 1 |
| **Remaining uncertainty** | None on the rule. What a given claimant would choose is unknowable in advance. |

The review was right and v2.0 was wrong. The error mattered: it understated long-form exposure by presenting revenue loss as the ceiling.

### R2 — Shorts: the one-minute boundary, restated precisely [REVIEW §7 — ACCEPTED, with my own further correction]

| | |
|---|---|
| **Previous finding (v2.0 §7)** | Correct on the blocking rule, but framed the contrast as long-form = revenue vs Short = availability. |
| **Revised finding** | Three distinct regimes, not two. **(A) Long-form:** monetize, track **or block**, at the claimant's choice. **(B) Short of one minute or less:** ordinary claim handling; a claim is fully possible. **(C) Short over one minute:** blocked **regardless of the claimant's policy choice** — the claimant's discretion is removed. |
| **Supporting source** | Same page, verbatim: *"Shorts 1-3 minutes in length: Claimed videos will be blocked if there is an active claim applied, regardless of policy."* And: *"Shorts longer than one minute that have an active copyright claim, regardless of the policy, will be blocked on YouTube."* Plus answer/13486873: *"There are no changes in limitations for Shorts that are less than one minute in length."* |
| **Evidence classification** | Tier A documented fact · Source Tier 1 |
| **Remaining uncertainty** | None. |

**The precise distinction**, which v2.0 blurred: in (A) blocking *may* happen if the claimant chooses it; in (C) blocking *will* happen whatever the claimant would have chosen. That is the real content of the one-minute rule.

### R2b — "Unrecoverable" — my own overstatement, which the review did not catch

| | |
|---|---|
| **Previous finding (v2.0 §7.2)** | A claim on a 70-second Short is "an unrecoverable" problem. |
| **Revised finding** | **Withdrawn.** Blocking is not permanent. Documented remedies exist and restore the video. |
| **Supporting source** | Same page, verbatim: *"If a claim is found when you upload a 1–3-minute Short, you'll get a notification. You may remove claimed content from your videos. If you believe that the claim was made in error, you can file a dispute. Once the claim has been resolved, your Short will be viewable."* Remedies named: *"Erase song"*, *"Trim out segment"*, *"Replace song"*. Also: *"You will not receive a copyright strike for videos that contain active claims."* |
| **Evidence classification** | Tier A documented fact · Source Tier 1 |
| **Remaining uncertainty** | How long resolution takes, and whether a dispute succeeds. Not documented. |

I record this because it is the same fault the review flagged elsewhere — overstated certainty — appearing in a place the review did not look. The accurate statement is: a claim on a Short over one minute causes **immediate global blocking until resolved**, and resolution requires editing the audio out or winning a dispute. Severe, but reversible.

### R3 — The Google/vidIQ chain of rights [REVIEW §4 — refinement accepted, then superseded by stronger evidence]

| | |
|---|---|
| **Previous finding (v2.0 §6.3)** | "the chain of rights has a gap… There is no documented path by which Google's indemnity reaches this project." |
| **Review's position** | Do not state the absence has been conclusively proven; say no documented route was established *in the materials reviewed*, and note the vidIQ–Google arrangement is unverified. |
| **Revised finding** | **The review's epistemic refinement is accepted and applied** — I cannot prove a negative about a private commercial arrangement. **But new primary evidence makes the point moot for Lyria specifically**: Google's indemnity, by its own terms, applies only to a Service *"listed at"* Google's published indemnified-services page, in a *"generally available"* version. **Lyria appears nowhere on that list, and Lyria 3 is a Preview model.** So the Generated Output indemnity does not cover Lyria 3 Pro output **even for Google's own direct customer**. There is therefore no protection at the top of the chain to transfer, regardless of what vidIQ's private arrangement with Google says. |
| **Supporting source** | (a) Google Cloud, "Generative AI Indemnified Services", https://cloud.google.com/terms/generative-ai-indemnified-services, **last modified 11 December 2026** — retrieved in full. Covered foundation models listed: **Codey, Gemini, Imagen, PaLM, Veo**. A search of the entire page for "Lyria" and for "music" returns **no matches**. Qualifier in the list itself: *"used with generally available versions of these foundation models"*. (b) Google Cloud Service Specific Terms §20(i)(i), verbatim: *"'Generative AI Indemnified Service' means a Service or feature listed at https://cloud.google.com/terms/generative-ai-indemnified-services, where the use of such Service or feature is not provided to Customer free of charge."* (c) Google Cloud documentation, "Generate music with Lyria", https://docs.cloud.google.com/gemini/platform/models/music/generate-music — **Lyria 3 is listed under the navigation heading "Preview models"** (Lyria 2 sits in the generally-available list), and the model identifiers are literally **`lyria-3-pro-preview`** and `lyria-3-clip-preview`. |
| **Evidence classification** | Tier A documented fact (the list's contents and Lyria's absence from it; the Preview designation) · Source Tier 1 · **two independent conditions each independently defeat coverage** |
| **Remaining uncertainty** | The actual vidIQ–Google contractual and technical route remains **unverified** — I accept the review's point and do not claim to have established it. Also unverified: whether vidIQ uses Lyria 3 Pro at all for a given track, or some other model or version (see R6). |

**Net effect:** v2.0's conclusion stands, but it now rests on a firmer footing and a narrower claim. Rather than *"no route was documented"* (an absence), the finding is *"the indemnity's own scope provision excludes Lyria"* (a presence). I note that this is **stronger** than the review's position, which said only that the list "does not establish that Lyria is covered."

### R4 — Content ID eligibility [REVIEW §8 — ACCEPTED, and the source says more]

| | |
|---|---|
| **Previous finding (v2.0 §8 row 5)** | "UNVERIFIED — not investigated." |
| **Revised finding** | Now investigated. The eligibility framework is documented, and **its first requirement is one this project does not meet** for self-generated audio. |
| **Supporting source** | YouTube Help, "Content eligible for Content ID", https://support.google.com/youtube/answer/2605065 — retrieved in full. Verbatim: *"The features described in this article are available only to partners who use YouTube's Content ID matching system."* · *"You must have exclusive rights to the material in the reference file for the territories where you claim ownership."* · Expressly ineligible: *"Content licensed non-exclusively from a third party"* · *"All reference content must be sufficiently distinct"*, with *"Sound effects, soundbeds, or production loops"* expressly ineligible · *"Content that is sold or licensed at scale for incorporation into other works must be routed for review"*, the example given being *"So-called 'royalty free' production music libraries typically licensed for use in game, film, TV or other soundtracks."* |
| **Evidence classification** | Tier A documented fact (the criteria) · Source Tier 1 |
| **Remaining uncertainty** | Whether any specific AI-generated track satisfies "sufficiently distinct" — **UNVERIFIED**, and not determinable from these criteria alone. Nothing in the page addresses AI-generated audio by name. |

**Three separate obstacles**, each sufficient on its own, and the review identified only the first: (1) **access is gated** — the system is available only to partners who use it; (2) **exclusive rights are required**, and we do not have exclusive rights (§3 row 2 below) — "content licensed non-exclusively from a third party" is the named ineligible example, which is close to our actual position; (3) **the distinctness and at-scale rules** sit awkwardly with generated music, which is produced by a service to many users and is nearer to the "production music library" category than to a distinct original recording.

I draw **no conclusion** that registration is impossible. I conclude only that the first requirement is not currently met, and that the project has no present basis to pursue registration.

### R5 — The five-concept table [REVIEW §9, §10B — ACCEPTED, rewritten] → see §3

### R6 — Model identity and version [REVIEW §5 — ACCEPTED, and extended]

| | |
|---|---|
| **Previous finding (v2.0 §6.1)** | vidIQ's product surface lists "Lyria 3 Pro (Google DeepMind)" and "MiniMax Music 2.6 (MiniMax)"; the contract names no vendor. |
| **Revised finding** | Unchanged, plus the review's caution is adopted: **do not infer that every vidIQ music generation uses the same model, version, or contractual pathway.** A further discrepancy is now documented: MiniMax's own site lists its current music model as **"MiniMax Music 3.0"**, while vidIQ's surface exposes **"MiniMax Music 2.6"**. |
| **Supporting source** | vidIQ MCP `vidiq_generation_models_list` (Source Tier 4 — product surface, not a contract) · MiniMax, https://www.minimax.io/ — site footer lists "MiniMax Music 3.0" among current models (retrieved 2026-12-19, rendered). |
| **Evidence classification** | Tier A for what each surface displays · **Tier D (unproven) for any inference about which contract governs which version** |
| **Remaining uncertainty** | Which model and version actually produces a given vidIQ track; whether a version difference changes the applicable terms. Both **UNVERIFIED**. |

### R7 — ElevenLabs free-to-paid transition [REVIEW §2 — AGREED, remains unresolved]

Unchanged from v2.0 §4.7 and expressly **kept unresolved**, as the review required. The terms contain no provision on the status of Output generated under a free plan after an upgrade. The paid status of the account is recorded and bears on practical risk, but **does not retroactively settle** earlier free-plan output. **Classification: UNVERIFIED / REQUIRES PROVIDER CONFIRMATION.** Neither the review nor I located a governing clause, and I have not contacted ElevenLabs.

### R8 — "All risk rests with the user" [REVIEW §10A — ACCEPTED]

| | |
|---|---|
| **Previous finding (v2.0 §9.3)** | "We bear the risk entirely." |
| **Revised finding** | Narrowed to the contractual allocation: **as between us and each provider, the contracts allocate the risk of third-party infringement claims to us** — by disclaiming non-infringement warranties, placing the indemnity on us, and capping liability. Whether applicable mandatory law leaves a provider with any non-waivable responsibility is **outside the scope of a contract review** and is not asserted either way. |
| **Supporting source** | ElevenLabs cll. 9, 10, 11(a), 11(b); vidIQ §14 and §167 (all quoted in §4–§5). |
| **Evidence classification** | Tier A for the contractual allocation · **not assessed** for mandatory law |
| **Remaining uncertainty** | Which jurisdiction's mandatory law applies to the owner. **Not investigated, not assumed.** |

---

## 2. WHERE I MAINTAIN MY CONCLUSION AGAINST THE REVIEW

Per the review's own final instruction, these are stated rather than quietly absorbed.

### D1 — The review's clause numbering is incorrect, and review task 1 was the item that asked for exactly this check

Review §2 attributes provisions as follows. Set against the retrieved text, three of five attributions are wrong:

| Review §2 says | Retrieved text shows |
|---|---|
| "Section 4(a): Commercial use is available under the applicable paid-plan conditions" | Commercial use is **4(c)**: *"If you are on a free Service plan, you may only use the Output for non-commercial purposes. If you are on a paid Service plan, you may use the Output for commercial purposes."* **4(a)(ii)** is the retained-rights clause. |
| "Section 4(d): The user retains the contractual ownership interest in Output" | Retained rights is **4(a)(ii)**: *"as between you and ElevenLabs, you retain all rights in and to your Output."* **4(d) runs the opposite way** — it is the licence granted **by us to ElevenLabs**. |
| "Section 4(k): ElevenLabs retains a perpetual, irrevocable licence covering applicable Input and Output" | The perpetual licence is **4(d)**. **4(k)** is our obligation to **review Output before use**. |

**I maintain v2.0's attributions.** They were taken verbatim from the retrieved contract and the quotations are reproduced in §4 below for re-checking.

**Why this matters beyond pedantry:** review task 1 asked specifically for verification of clause numbers and quotations. On that task the review introduced errors rather than finding them. The practical consequence is that **review §2 cannot be read as independent confirmation of my clause 4(d) analysis** — it confirms a proposition while attaching it to the wrong clause number, and simultaneously attaches the *right* substance of 4(d) to 4(k). Anyone relying on review §2 to locate these provisions would not find them.

This is reported, not resolved. If ChatGPT is working from a differently numbered version of the ElevenLabs terms, that would itself be a material finding and should be stated with its effective date.

### D2 — v2.0 did not say "vidIQ grants no licence whatsoever"

Review §3 cautions against summarising the position that way, and proposes a formulation distinguishing the absence of an IP grant from the presence of a use permission.

**That distinction is correct, and v2.0 already drew it explicitly and prominently.** v2.0 §6.4 opens: *"No — and this needs to be stated carefully, because 'no' here does not mean 'we may not use the music.'"* It then separates *"What vidIQ's published terms do establish"* (permission to use, including in monetized content, without attribution or a continuing subscription) from what they do not.

I **accept** sharpening the wording in §5.3 so the distinction is visible there too, and have done so. I **do not accept** the implication that v2.0 collapsed the two, and I decline to restate the report as though it had. The review's proposed formulation and v2.0 §6.4 say the same thing.

### D3 — On non-exclusivity, a partial disagreement

Review §2(3) and §10B warn against turning the absence of an exclusivity guarantee into proof that any particular track is shared. **Accepted, and applied** — §3 row 3 now says exactly what the sources say and no more.

**But the review's framing understates one documented item.** ElevenLabs clause 4(d) is not an *absence* of a guarantee; it is an *affirmative grant* by us of a perpetual, irrevocable, worldwide, multi-tier sub-licensable licence over our Output. The review's point — that this does not prove any specific track was distributed — is correct about **distribution**. It should not be used to soften the existence of **the grant**, which is documented, unconditional, and permanent. Both statements are true together, and v2.1 keeps both.

---

## 3. THE FIVE CONCEPTS — REWRITTEN [REVIEW §9]

The review asked that these not be collapsed into one "ownership" category, and that the four implications it listed be reflected. Rewritten accordingly. **Rows 1–3 are documented; rows 4–5 are documented as to the framework and unverified as to application.**

| # | Concept | Precise meaning | Our documented position |
|---|---|---|---|
| **1** | **Contractual permission for commercial use** | The provider will not treat our monetized use as a breach of **its own** terms. A statement about that provider's conduct, binding only between us and it. | **Established.** ElevenLabs 4(c), paid plan. vidIQ §14, *"including in monetized and promotional content"*. This is genuine and sufficient for us to use the audio. |
| **2** | **Contractual ownership interest** | What the provider's agreement says about rights **as between us and the provider**. | **Established as against ElevenLabs only**, and expressly so limited: *"as between you and ElevenLabs"* (4(a)(ii)). **Not established against anyone else.** vidIQ grants no IP right in the artifact at all and says so; §10 carves artifacts out of its licensed Materials. |
| **3** | **Exclusivity** | Whether we can be sure no one else holds or receives the same material. | **No exclusivity guarantee exists, and two primary sources expressly negate one**: ElevenLabs cl. 10, *"the Output generated by you using the Services may not be unique across users"*; Google §20(b), *"a Generative AI Service may, in some scenarios, produce the same or similar Generated Output for multiple customers."* **This is the absence of a guarantee, not proof that any particular track has been shared** — the distinction the review correctly insisted on. Separately and additionally, ElevenLabs 4(d) grants ElevenLabs a perpetual, irrevocable, multi-tier sub-licensable licence over our Output, which is a documented grant rather than an absence. |
| **4** | **Copyright protection / copyrightability** | Whether the work attracts copyright at all, under which law, and with what degree of human authorship required. | **UNVERIFIED, and not determinable from any provider contract.** A clause saying "you retain all rights in your Output" presupposes rights; it does not create them, and it cannot bind a national court. Copyrightability of AI-generated material varies by jurisdiction and turns on human authorship. **No provider document can settle this, and I do not assert an answer in either direction.** |
| **5** | **Content ID eligibility and access** | A separate YouTube programme, with its own gating, its own rights requirement, and its own content rules. | **Framework documented (R4); application UNVERIFIED.** Three independent obstacles: access is limited to partners who use the system; **exclusive rights in the relevant territories are required**, which row 3 shows we do not have; and the distinctness / at-scale rules sit awkwardly with generated music. |

**The four non-implications the review asked to be made explicit, stated directly:**

1. Non-exclusive permission (1) **does not** establish that a specific work has actually been shared with anyone.
2. Ownership language in a platform contract (2) **does not** establish copyright protection (4) under any national law.
3. Commercial permission (1) **does not** establish Content ID eligibility (5).
4. Content ID eligibility (5) **does not** establish that a claimant holds exclusive rights in every territory — the criteria require the claimant to hold them, which is a condition to be satisfied, not a consequence of eligibility.

**And the conclusion that follows from the table as a whole:** the project has (1). It does not have (2) except against ElevenLabs, does not have (3), has no answer on (4), and does not presently meet the first requirement of (5). **That is an adequate basis for using this audio in monetized videos. It is not a basis for saying the music is "ours" or "safe," and no retrieved document supports the stronger statement.**

---

## 4. PATH A — ELEVENLABS (DOCUMENTED, UNCHANGED FROM v2.0 EXCEPT WHERE MARKED)

Source: ElevenLabs Terms of Service, https://elevenlabs.io/terms-of-use — "Last Updated: 09 October 2026" (Source Tier 1). Quotations reproduced so the clause numbering in D1 can be re-checked.

- **4(a)(ii)** — *"as between you and ElevenLabs, you retain all rights in and to your Output."* Limited by its own wording to that relationship.
- **4(c)** — *"If you are on a free Service plan, you may only use the Output for non-commercial purposes. If you are on a paid Service plan, you may use the Output for commercial purposes."* The owner has confirmed the project account is **paid**; that is an owner statement, recorded as such, not verified by me against the account.
- **4(d)** — the licence **we grant to ElevenLabs** over "your Content" (defined to include **Input and Output**): *"perpetual and irrevocable (which means this license cannot be withdrawn), nonexclusive…, royalty-free and fully paid…, worldwide…, and sub-licensable, through multiple tiers (which means we can make it available to others)"*, for providing and improving the Services and developing new products.
- **4(i)** — a training opt-out *"does not affect any uses of (or materials resulting from uses of) your Content prior to that date."* Forward-only.
- **4(k)** — we must **review Output before use**.
- **9** — indemnity runs **from us to ElevenLabs**.
- **10** — *"as is"*, all warranties disclaimed **including non-infringement**; *"the Output generated by you using the Services may not be unique across users."*
- **11(a)** — no indirect or consequential damages.
- **11(b)** — *"The total liability of ElevenLabs for any claim arising out of or relating to these Terms or our Services, regardless of the form of the action, is limited to the greater of: (i) One Hundred United States Dollars ($100 USD); and (ii) the amount paid by you to use our Services in the 12 months preceding the claim."*
- **14** — *"You are responsible for exporting any Content you wish to retain before your access to a Service ends."*

**Stated explicitly, as the owner required:** ElevenLabs gives **no warranty** that Output is non-infringing and **no indemnity** to us. Per R8 this is the contractual allocation; no view is offered on mandatory law.

**On 4(d), the practical implication for this channel** (assessment, flagged as such): it is not a claims risk. It is a permanent, irrevocable, worldwide, sub-licensable grant over our own narration and music that cannot be undone by cancelling, deleting, or opting out (4(i) being forward-only). If the owner's intention is that the channel's voice and music remain the channel's alone, this clause is inconsistent with that intention, and nothing available to us after generation changes it.

---

## 5. PATH B — vidIQ (DOCUMENTED; §5.3 WORDING SHARPENED PER D2)

Source: vidIQ Terms of Service, https://vidiq.com/terms/ — "Effective date: October 19, 2026" (Source Tier 1).

**5.1 — Scope.** §14 defines **"Content Artifacts"** to include generated music.

**5.2 — What vidIQ does give.** Express **contractual permission** for personal or commercial use, verbatim *"including in monetized and promotional content"*, with **no attribution** required and **no active subscription** required for continued use of artifacts already generated. This last point is the express temporal provision the ElevenLabs terms lack (R7).

**5.3 — What vidIQ does not give.** Stated as two separate propositions, so the distinction the review asked for is visible here and not only in §6.4:

> **vidIQ provides a contractual permission to use the artifact, including commercially. It does not provide a general ownership or intellectual-property guarantee in that artifact.**

Specifically: vidIQ grants **no IP licence or right** in a Content Artifact; states we **may not rely on vidIQ to clear rights**; makes **no representation or warranty** that output is free from infringement claims; places the **indemnity on us**; and in §10 expressly provides *"Materials do not include Content Artifacts."* Liability cap, §167: *"IN ANY EVENT, THE AGGREGATE LIABILITY OF US AND OUR SERVICE PROVIDERS UNDER THESE TERMS OF SERVICE SHALL NOT EXCEED FIVE HUNDRED DOLLARS ($500.00)."*

**5.4 — A documented discrepancy between vidIQ's own surfaces.** The music tool's product description calls its output an *"original, royalty-free music track."* §14 **disclaims any such warranty**. These conflict. **The contract governs.** Recorded rather than resolved in the project's favour.

---

## 6. THE CHAIN OF RIGHTS IN PATH B — REVISED

**6.1 — vidIQ's contract names no vendor.** A search of the full vidIQ Terms of Service returns **no occurrence of "Lyria" and none of "MiniMax."** No vendor is named anywhere. Model identities come **only** from the vidIQ product surface (Source Tier 4), which is not a contract and establishes nothing about rights. Per R6, no inference is drawn that every vidIQ music generation uses the same model, version, or pathway.

**6.2 — Google's terms, as retrieved** (Google Cloud Service Specific Terms §20, https://cloud.google.com/terms/service-terms, Source Tier 1): §20(a) Generated Output is Customer Data and *"As between Customer and Google, Google does not assert any ownership rights in any new intellectual property created in the Generated Output."* · §20(b) same or similar output for multiple customers · §20(i)(i) the Generated Output indemnity, with its five exclusions and its "Generative AI Indemnified Service" definition · §20(i)(ii) the training-data indemnity · §19(b) Google disclaims indemnification for *"any Third-Party Service through which Customer accesses any AI/ML Service."* Full §20(i) text is quoted in v2.0 §6.2 and is unchanged.

**6.3 — "Customer" means Google's customer.** In the path we use, Google's customer would be vidIQ, not us; we have no agreement with Google. So §20(a)'s non-assertion and §20(i)'s indemnity run in vidIQ's favour, and vidIQ passes nothing on (§5.3). Per R3, I **accept the review's refinement**: I cannot prove that no contractual route exists, because the vidIQ–Google arrangement is private and **unverified**. The accurate statement is: **no documented contractual route transferring Google's indemnity to the end user has been established in the materials reviewed, and the actual vidIQ–Google arrangement remains unverified.**

**6.4 — But for Lyria the question does not arise [NEW, STRONGER THAN v2.0]**

The indemnity applies only to a *"Service or feature listed at"* Google's published indemnified-services page, in a **"generally available"** version. Two retrieved facts:

1. The list (last modified **11 December 2026**) names **Codey, Gemini, Imagen, PaLM, Veo**. **"Lyria" does not appear on it. Neither does "music."**
2. Google's own documentation places **Lyria 3 under "Preview models"** — Lyria 2 is in the generally-available list — and the model identifiers are **`lyria-3-pro-preview`** and `lyria-3-clip-preview`.

**Either fact alone defeats coverage.** Therefore the Generated Output indemnity does not cover Lyria 3 Pro output **even for Google's own direct customer**. There is no protection at the top of this chain to transfer. This is a finding about the indemnity's own stated scope — a presence in the document, not an absence of evidence — and it is **stronger** than the review's formulation that the list "does not establish that Lyria is covered."

Two further limits, retained from v2.0: the indemnity covers only an **"unmodified"** Generated Output, and our workflow modifies music as a matter of course (trimming, mixing under narration, level-matching); and exclusion (4) removes trademark-related allegations arising from use *"in trade or commerce,"* which is what a monetized channel is.

**6.5 — A Tier A fact from two independent sources.** ElevenLabs cl. 10 and Google §20(b) each independently state that output may not be unique across users. These are genuinely independent providers, so this meets the two-independent-source test. Per the review and D3, this establishes **the absence of any uniqueness guarantee**, not that any particular track has been shared.

---

## 7. SHORTS AND LONG-FORM — CORRECTED (see R1, R2, R2b)

| Regime | Rule | Verbatim source |
|---|---|---|
| **Long-form (over 3 min)** | Claimant chooses **monetize, track, or block**. Monetize is most common on music claims, not guaranteed. Video stays viewable only if tracked or monetized. | answer/6013276 |
| **Short ≤ 1 min** | Ordinary claim handling. **A claim is fully possible — there is no immunity.** | answer/13486873: *"There are no changes in limitations for Shorts that are less than one minute in length."* |
| **Short > 1 min (to 3 min)** | **Blocked regardless of the claimant's policy choice.** | answer/6013276: *"Claimed videos will be blocked if there is an active claim applied, regardless of policy."* |
| **Remedies (all regimes)** | Erase song · Trim out segment · Replace song · dispute. *"Once the claim has been resolved, your Short will be viewable."* No copyright strike from a claim alone. | answer/6013276 |
| **Shorts threshold** | Square/vertical up to 3 minutes is a Short (from 15 Oct 2024; 8 Dec 2025 for Official Artist Channels / music Content Owner-linked channels). | answer/6013276, answer/15424877 |

**Applied to self-generated audio:** no provider prevents a claim from being asserted (§4, §5.3), so self-generated audio is **not claim-proof** — it is audio for which **no provider has promised anything**. The sharpest asymmetry is that a claim on a Short over one minute removes the claimant's discretion and blocks globally until resolved, whereas the same claim on long-form leaves the outcome to the claimant's policy.

**7.1 — A documented near-miss, retained.** A web search reported that the Shorts blocking rule changed on 24 September 2026 and was withdrawn on 3 October 2026. **Direct retrieval of the Tier 1 page showed no trace of any such change, and the blocking rule stated twice.** The search result was wrong. Retained because it is why every rule in this section is quoted from the page itself.

---

## 8. MINIMAX — THE REVIEW'S DOCUMENT COULD NOT BE VERIFIED

Review §6 cites *"MiniMax Audio Music Creation Terms of Use,"* dated **19 June 2025**, and summarises four provisions. **No link was given.**

**What I did:** attempted retrieval at `www.minimaxi.com`, `platform.minimaxi.com`, and `www.minimax.io`, including the path `www.minimax.io/protocol/music-creation-terms-of-use` and four variants. A redirect chain initially resolved toward that exact path, which is consistent with the document existing there; however every request returns the **site homepage**, byte-identical across all paths, because the site is client-rendered. Rendering it in a headless browser returned the homepage content, not a terms document.

**Result: NOT RETRIEVED.** I have not read this document and therefore record **none** of its four summarised provisions as findings. They remain ChatGPT's unverified assertions.

**What I did establish:** MiniMax's own site lists its current music model as **"MiniMax Music 3.0"**, while vidIQ exposes **"MiniMax Music 2.6"** (R6).

**I agree with the review's own limitation, and it is decisive here:** even if the document were retrieved, it has **not** been established that MiniMax's direct-service terms govern MiniMax Music 2.6 **when accessed through vidIQ**. The route is unverified. **Classification: DOCUMENT NOT RETRIEVED / ROUTE UNVERIFIED.**

**Request to ChatGPT:** supply the direct URL and the retrieval date. Without them this cannot enter the evidence register as a source.

---

## 9. ASSESSMENT — RESIDUAL RISK (MY VIEW, CLEARLY SEPARATED FROM §4–§8)

1. **The practical likelihood of a Content ID claim on self-generated music appears low, but nothing retrieved bounds it, and I will not invent a figure.** The documented mechanisms that could produce one are the absence of any uniqueness guarantee (§6.5) and the possibility that another party registers similar material.
2. **The most severe exposure in this project is a Short over one minute** — not because a claim is likelier, but because the claimant's discretion is removed and the video is blocked globally until resolved (§7). Per R2b this is reversible, not fatal.
3. **Both contracts allocate third-party claim risk to us** (R8), with caps of $100/12-month spend and $500. No view is offered on mandatory law.
4. **ElevenLabs 4(d) is the quietest item in this report and the one I would most want the owner to read.** See §4.
5. **The per-item record is what makes any of this manageable.** The chain-of-rights gap (§6), the free/paid ambiguity (R7) and the model-version ambiguity (R6) are all **per-item** questions. Without a record of service, model and date for each file, none can be answered later for a specific track. The AUDIO RIGHTS RECORD template already carries those fields.
6. **One thing is now clearer than in v2.0 and is worth stating plainly:** the project has no present basis to seek Content ID registration of its own music, because the first documented requirement — exclusive rights in the relevant territories — is not met. This removes a possible future course of action rather than creating a risk.

---

## 10. UNRESOLVED REGISTER — NOTHING HERE IS RESOLVED

| # | Question | Status | What blocks it |
|---|---|---|---|
| 1 | Does ElevenLabs Output generated on a **free** plan become commercially usable after upgrading? | **UNVERIFIED / REQUIRES PROVIDER CONFIRMATION** | No clause found by me or by the review. Two readings available; neither chosen. Provider confirmation in writing would settle it. |
| 2 | What are MiniMax's own music terms? | **DOCUMENT NOT RETRIEVED** | Client-rendered site returns the homepage at every candidate path (§8). ChatGPT supplied no link. |
| 3 | Do those terms govern MiniMax Music 2.6 **via vidIQ**? | **ROUTE UNVERIFIED** | Not established, and the review agrees it must not be assumed. |
| 4 | Which model and version produces a given vidIQ track? | **UNVERIFIED** | Product surface only (Tier 4); version discrepancy documented in R6. |
| 5 | Is there a private vidIQ–Google/MiniMax agreement passing vendor protection to end users? | **UNVERIFIED — cannot be proven either way** | Private commercial arrangement, not public. Largely moot for Lyria per §6.4, but not disproven. |
| 6 | Would a specific AI-generated track satisfy Content ID's "sufficiently distinct" test? | **UNVERIFIED** | Criteria documented; application to AI-generated audio not addressed anywhere on the page. |
| 7 | Does self-generated music attract copyright, and under which law? | **OUT OF SCOPE OF A CONTRACT REVIEW** | A question of law. No provider document can answer it (§3 row 4). |
| 8 | Does mandatory law leave a provider any non-waivable responsibility despite the disclaimers? | **NOT INVESTIGATED** | Depends on the governing jurisdiction, which I have not been told and will not assume (R8). |
| 9 | ElevenLabs plan tier, start date, and whether any existing project file predates it | **ACCOUNT-SPECIFIC — owner-asserted only** | Only the account's billing record shows this. I have not inspected the account. |
| 10 | Has training opt-out been enabled, and from what date? | **ACCOUNT-SPECIFIC — not asked, not assumed** | Only the account settings show this. Relevant because 4(i) is forward-only. |

**10.1 — Account-specific items (9, 10) cannot be resolved by public documentation by their nature.** They are resolvable only from the ElevenLabs billing history and the account's data-control settings. I have inspected neither and assume nothing about either.

---

## 11. SOURCE REGISTER

| # | Document | URL | Date on document | Tier | Retrieved |
|---|---|---|---|---|---|
| 1 | ElevenLabs Terms of Service | https://elevenlabs.io/terms-of-use | Last Updated 09 Oct 2026 | 1 | Yes |
| 2 | vidIQ Terms of Service | https://vidiq.com/terms/ | Effective 19 Oct 2026 | 1 | Yes |
| 3 | Google Cloud Service Specific Terms (§19, §20) | https://cloud.google.com/terms/service-terms | — | 1 | Yes |
| 4 | **Google Generative AI Indemnified Services** | https://cloud.google.com/terms/generative-ai-indemnified-services | Last modified 11 Dec 2026 | 1 | **Yes — NEW in v2.1** |
| 5 | **Google Cloud docs — Generate music with Lyria** | https://docs.cloud.google.com/gemini/platform/models/music/generate-music | — | 1 | **Yes — NEW in v2.1** |
| 6 | **YouTube Help — Content eligible for Content ID** | https://support.google.com/youtube/answer/2605065 | — | 1 | **Yes — NEW in v2.1** |
| 7 | **YouTube Help — Copyright claims** | https://support.google.com/youtube/answer/6013276 | — | 1 | **Yes — NEW in v2.1** |
| 8 | YouTube Help — Shorts music eligibility | https://support.google.com/youtube/answer/13486873 | — | 1 | Yes |
| 9 | YouTube Help — three-minute Shorts | https://support.google.com/youtube/answer/15424877 | — | 1 | Yes |
| 10 | Google DeepMind — Lyria (SynthID watermarking) | deepmind.google | — | 1 | Yes |
| 11 | vidIQ MCP model listing | product surface | — | **4** | Yes — identification only |
| 12 | MiniMax site (model list) | https://www.minimax.io/ | retrieved 19 Dec 2026 | 2 | Yes |
| 13 | *MiniMax Audio Music Creation Terms of Use* | **no link supplied** | asserted 19 Jun 2025 | — | **NO — not retrieved (§8)** |

**A documented negative, recorded because it is easily mistaken for an answer:** Google's AI feature pages contain **no statement whatsoever** about Content ID or copyright claims (searched: "Content ID", "copyright claim", "claim" — no matches). Silence is silence: neither permission nor warning. One verbatim item does exist: *"All of our tracks are imperceptibly watermarked with SynthID technology."*

---

## 12. FOR THE SECOND REVIEW

1. **Resolve D1.** Either confirm the clause numbers in §4 against the live document, or state which version of the ElevenLabs terms produced review §2's numbering, with its effective date.
2. **Supply the MiniMax URL** and retrieval date (§8), or withdraw the citation.
3. **Test §6.4.** It is the strongest new claim in v2.1: that Lyria's absence from the indemnified-services list, plus its Preview status, defeats the indemnity at source. Check both facts and say whether the reasoning holds.
4. **Challenge R4's three obstacles** to Content ID eligibility. Is the "exclusive rights" obstacle as decisive as I have stated?
5. **Check R2b.** I corrected my own "unrecoverable" overstatement using a source the review did not cite. Confirm or dispute.
6. **Check for both faults.** Overstated certainty, and its opposite: anything marked UNVERIFIED that the documents in fact settle.
7. **Do not resolve disagreements by preference.** Where we disagree, state the disagreement and its basis. Per Founding Rule 7 and COMMON RESEARCH STANDARD v1.2, conflicts are reported, not reconciled, and facts are not decided by majority. §2 of this report is written in that spirit and expects the same in return.

**Standing limits, restated:** this report draws no policy conclusion, recommends no rule, authorises no change to the production system, and proposes no Content ID registration. The owner holds the decision.
