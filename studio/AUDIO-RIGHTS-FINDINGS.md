# AUDIO RIGHTS FINDINGS — music and voice generated for this project

Prepared by Claude for independent review by ChatGPT.
Date of investigation: 19 December 2026.
Status: FINDINGS FOR REVIEW. Not an approved part of any binding document.

---

## 1. Question investigated

For audio we generate ourselves for this channel's documentary and short-form
videos - not stock music from the YouTube Audio Library or the Shorts Audio
Library - establish:

- which service actually generates it;
- whether its terms permit use in our YouTube videos and monetization;
- who holds rights in the output, and whether we may use it commercially,
  edit it, publish it and reuse it;
- whether a paid plan or separate licence is required;
- whether the provider gives any warranty or indemnity against copyright and
  Content ID claims;
- whether terms differ between Shorts and long-form videos.

## 2. Method

Each document was retrieved directly and read in full, not summarized from
search results or from memory. Verbatim quotations below are from those
retrievals.

| Document | URL | Version in force |
|---|---|---|
| vidIQ Terms of Service | https://vidiq.com/terms/ | Effective date: October 19, 2026 |
| ElevenLabs Terms of Use | https://elevenlabs.io/terms-of-use | Last Updated: 09 October 2026 |
| Google DeepMind, Lyria | https://deepmind.google/models/lyria/ | no date shown |
| YouTube Help, three-minute Shorts | https://support.google.com/youtube/answer/15424877 | no date shown |

Both contracts carry effective dates earlier than the date of investigation, so
each is the current published version. Whether the published version is the
version actually in force for our specific account is a separate question and
is listed as UNVERIFIED in section 7.

Under COMMON RESEARCH STANDARD v1.2, a contract is a primary document about its
own terms and is a Tier 1 source for them.

## 3. The generation chain - documented

Claude does not generate music. The chain has three links:

    Claude  ->  vidIQ (the service we contract with)  ->  underlying model

vidIQ's own model listing returns two music models:

| Model | Provider | Length | Price |
|---|---|---|---|
| Lyria 3 Pro | Google DeepMind | 10-180 seconds | 25 credits |
| MiniMax Music 2.6 | MiniMax | set by prompt | 40 credits |

Narration comes through a separate service, ElevenLabs, under its own separate
terms.

Noted discrepancy: vidIQ's tool description calls the output an "original,
royalty-free music track", while section 14 of vidIQ's own Terms of Service
disclaims any warranty that the output is free from infringement claims. The
contract governs; the tool description does not.

## 4. Findings, with verbatim quotations

### 4.1 Commercial use and monetization - PERMITTED

vidIQ Terms of Service, section 14, defines "Content Artifacts" as "any content
you upload, import, generate, modify, or otherwise create through the Services,
including text, images, audio, video, voice, music, or other media", and states:

> "As between you and vidIQ, you may use Content Artifacts you create through
> the Services for personal or commercial purposes, including in monetized and
> promotional content, subject to these Terms of Service, third-party rights,
> and applicable platform and vendor terms."

vidIQ Terms of Service, section 9, separately grants a right to use the
Services for "business purposes, including creating and monetizing your own
content".

ElevenLabs Terms of Use, section 4(c):

> "(i) if you access or use our Services free of charge (such a user, a 'Free
> User'), you may only use the Services for non-commercial purposes; (ii) if
> you access or use our Services through a paid subscription plan (such a user,
> a 'Paid User'), you may use the Services for commercial purposes"

Consequence: commercial use of generated narration depends on our ElevenLabs
plan being a paid one. Our plan tier has not been confirmed.

### 4.2 Rights in the output - the two services differ

ElevenLabs Terms of Use, section 4(a)(ii):

> "Except as expressly set forth herein, as between you and ElevenLabs, you
> retain all rights in and to your Output."

vidIQ Terms of Service, section 14:

> "Except for any rights expressly granted to you in these Terms of Service,
> vidIQ grants you no license or other right in or to any Content Artifact, and
> you may not rely on vidIQ to clear, license, or obtain rights in any Content
> Artifact on your behalf."

These are different positions. ElevenLabs affirms that we retain rights in the
Output. vidIQ neither claims the artifact nor grants us any right in it; our
permission to use it commercially comes from the use clause quoted at 4.1, not
from any transfer of ownership.

vidIQ section 10 confirms that generated artifacts are carved out of vidIQ's
own property: "Materials do not include Content Artifacts."

### 4.3 Paid plan and continued use

vidIQ Terms of Service, section 14:

> "vidIQ does not require attribution or an active subscription for continued
> use of Content Artifacts already generated."

Credits are consumed to generate. Nothing further is required to keep using a
track already generated, and no credit or attribution is required.

ElevenLabs: a paid subscription is a condition of commercial use itself, not
merely of generation. See 4.1.

### 4.4 Warranty and indemnity - NONE, and the indemnity runs the other way

This is the most consequential finding.

vidIQ Terms of Service, section 14:

> "vidIQ makes no representation or warranty that any Content Artifact
> generated through the Services is free from claims of infringement,
> misappropriation, or other violation of third-party rights."

The same section places the indemnity on us:

> "you specifically agree to indemnify, defend, and hold harmless vidIQ ... from
> and against any claim, demand, action, proceeding, loss, damage, liability,
> settlement, judgment, or expense (including reasonable attorneys' fees)
> arising out of or relating to: ... (c) any claim by a third party that a
> Content Artifact infringes, misappropriates, or otherwise violates such third
> party's rights."

vidIQ also warns, in the same section, that output:

> "may reflect, incorporate, or resemble pre-existing works, voices, likenesses,
> or other protected material"

and that:

> "you are responsible for reviewing each such Content Artifact before any use,
> publication, or distribution"

ElevenLabs Terms of Use, section 10, disclaims all warranties including
non-infringement, and section 9 likewise places the indemnity on us, covering
"your violation, misappropriation, or infringement of any rights of another
(including intellectual property rights ...)".

Neither provider gives any warranty or indemnity in our favour. Both receive
one from us.

### 4.5 A documented mechanism for Content ID exposure

ElevenLabs Terms of Use, section 10:

> "Due to the nature of machine learning, the Output generated by you using the
> Services may not be unique across users, as the Services may produce the same
> or similar Output for you and a third party."

This is the provider's own statement that output may not be unique. A third
party receiving substantially the same output could register it in Content ID,
against which our item could then be matched. This is not a speculative concern
raised by us; it is stated by the provider.

### 4.6 Watermarking

Google DeepMind, Lyria:

> "All of our tracks are imperceptibly watermarked with SynthID technology,
> allowing you to detect whether music has been created or edited using AI."

SynthID identifies a track as AI-generated. It is not a rights clearance and
must never be recorded as one. It is relevant to AI-disclosure obligations;
vidIQ section 14 places responsibility for such disclosures on us.

### 4.7 Shorts versus long-form

No provider document distinguishes short-form from long-form. The licence is
the same.

The practical consequence differs sharply, and the difference originates with
YouTube, not with the providers. YouTube Help states:

> "Any Short that is over one minute in duration with an active copyright claim
> of any type, including manual claims, will be blocked globally on YouTube."

The same claim on a long-form video ordinarily affects monetization rather than
availability. Identical audio under an identical licence therefore carries
materially greater consequence in a Short over one minute.

## 5. Conclusions

1. We may use self-generated music and narration in monetized YouTube videos,
   both Shorts and long-form. This is documented.
2. For narration, that permission is conditional on our ElevenLabs plan being
   a paid plan. Unconfirmed.
3. No provider warrants that the output is free of third-party rights, and both
   require us to indemnify them. Any claim that arises is ours to carry.
4. Output may not be unique across users, by the provider's own statement, which
   is a concrete route to a Content ID match.
5. The exposure is materially worse in a Short over one minute, where a claim
   of any type results in global blocking.
6. Keeping a Short at one minute or less removes the severe-consequence case
   entirely and reduces the remainder to ordinary channel risk.

## 6. Separation of documented facts from Claude's assessment

Documented, quoted above: permission for commercial and monetized use; no
attribution or active subscription required by vidIQ for continued use; paid-
plan condition at ElevenLabs; "you retain all rights" at ElevenLabs; vidIQ
granting no right and clearing nothing; absence of any warranty; direction of
the indemnities; possible non-uniqueness of output; SynthID watermarking;
global blocking of claimed Shorts over one minute.

Claude's assessment, NOT established by these documents:

- That a monetized channel constitutes "commercial use" within the meaning of
  these clauses. This reading is straightforward but is an interpretation.
- That purely AI-generated output may not attract copyright protection at all,
  on the US Copyright Office's human-authorship position, so that we may hold a
  right to use without holding an exclusive right to exclude others. This is
  Claude's assessment and requires a lawyer, not a contract reading.
- That the practical risk is materially greater for Shorts. This follows from
  the YouTube rule but the comparison is Claude's.

## 7. UNVERIFIED

1. Whether, and on what terms, Google's or MiniMax's own model terms flow down
   to us through vidIQ. We have no contractual relationship with either, and
   vidIQ's grant is expressly "subject to ... applicable platform and vendor
   terms" - terms we cannot read.
2. Whether our ElevenLabs account is a paid plan. Commercial use depends on it.
3. Whether our vidIQ plan carries terms differing from the public Terms of
   Service.
4. Whether the published version of either contract is the version actually in
   force for our account, as opposed to a version accepted earlier.
5. Whether any provider offers an indemnity under a separate enterprise
   agreement. Not examined.

## 8. What ChatGPT is asked to review

Per the ChatGPT role brief, as an independent fact-checker and logical critic,
not as a drafter:

1. Verify the quotations against the live documents. Report any misquotation,
   omitted qualifier, or clause read out of context.
2. Identify any clause bearing on these questions that this analysis missed,
   in either contract.
3. Examine whether any conclusion in section 5 overstates what the quoted text
   supports, and whether the documented/assessment split in section 6 is drawn
   correctly.
4. Identify any additional UNVERIFIED item, and any item listed as UNVERIFIED
   that is in fact resolvable from public documentation.
5. Do not resolve a conflict unilaterally and do not redraft. Report findings
   to the owner.

Note for the reviewer: this is a reading of contracts, not legal advice.
