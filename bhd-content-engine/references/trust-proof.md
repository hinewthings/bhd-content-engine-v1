# Trust, Proof, and Claim Handling

Trust is not a mandatory ornament. Select proof that reduces the audience's
main uncertainty and is valid for the actual offer and market.

## Proof sources

Classify every evidence item as one of these:

```text
observed       measured or captured by the project system
provider       supplied by a platform or approved data provider
user_provided  supplied by the user or business
inferred       an analysis or hypothesis derived from evidence
generated      created by the agent; never treat as proof
```

For observed, provider, and user-provided evidence, preserve when available:

```text
source_id
source_label
captured_at
source_last_synced_at
freshness_status
scope
permission_or_usage_status
```

## Trust signal catalogue

| Signal | Use when | Required condition |
| --- | --- | --- |
| Consistency and familiarity | The audience needs recognition over time | Keep promise, voice, and experience consistent |
| Review/feedback/testimonial | The audience needs outcome evidence | Use permission, context, and a real source |
| Authority by association | A relevant customer or expert is genuinely involved | Do not imply endorsement beyond the evidence |
| Certificate/award | Qualification or compliance matters | Name issuer, scope, validity, and relevance |
| Data/statistics | A quantified pattern changes the decision | Cite source, date, sample, and limits |
| KOL/KOC/influencer proof | The person has a real, disclosed experience | Do not invent preference or hide commercial context |
| Press/media | Independent coverage reduces uncertainty | Link or record the original source and context |
| Crisis integrity | The audience evaluates accountability | State what happened, what changed, and what remains |
| Skin in the game | First-hand use is relevant | Describe actual use; avoid universalizing one experience |
| Micro-proof | Small observable details make a process believable | Protect personal data and do not over-edit evidence |
| Risk reversal | Purchase risk is the main objection | Use only a real, published policy with conditions |

## Proof grade

Use the highest grade supported by the available evidence:

- **Grade A** — primary source, clear scope, recent, permissioned, reproducible.
- **Grade B** — credible source with minor gaps in scope or freshness.
- **Grade C** — user-provided or indirect evidence that is plausible but limited.
- **Grade D** — unverified claim, anonymous assertion, or unclear provenance.

Allowed language:

```text
A: specific factual claim with source and scope
B: qualified factual claim with context and limitation
C: directional language, observation, or illustrative example
D: do not present as evidence; request proof or remove the claim
```

Never manufacture a testimonial, statistic, screenshot, review, certification,
customer name, revenue number, media mention, or before/after result.

## Claim safety

Flag claims involving:

- absolute or superiority language: “tốt nhất”, “duy nhất”, “số một”;
- guaranteed financial, health, beauty, education, or business outcomes;
- market-wide comparisons or precise performance numbers;
- before/after transformations;
- testimonials and endorsements;
- legal, regulatory, certification, or platform-policy statements;
- copyrighted quotations, translated material, screenshots, or media assets.

If proof is insufficient, soften the language, use a process or demo proof,
or state what evidence is needed. The skill does not provide legal approval.
