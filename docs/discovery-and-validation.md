# Discovery and validation

## Purpose

This document records questions and proposed validation expectations that remain open for the AgeWellCompass product concept. It is not an approved execution plan, implementation specification, architecture, clinical protocol, or release gate.

## Users and everyday needs

- Which people are the initial intended users?
- Which everyday wellbeing or habit-building situations matter most to them?
- What does “healthy aging” mean to the intended audience, and how should the product avoid implying guaranteed outcomes?
- What guidance would users consider understandable, useful, and respectful of their circumstances?
- Which languages, accessibility needs, cultural contexts, and age groups require consideration?

## Lifestyle context

- Which activity and everyday movement context is useful for the initial product concept?
- What sleep-related information is relevant to non-clinical reflection?
- What level of nutrition context is appropriate and useful?
- Which broader lifestyle factors should be considered, and which should be excluded?
- How should user-provided, device-derived, or externally supplied information be distinguished?
- How should missing, stale, uncertain, or contradictory information be presented?

## Non-clinical and safety boundaries

- How should the product explain the difference between wellbeing guidance and medical advice?
- Which health-related questions or requests should be outside the product's scope?
- What should happen when a person asks for diagnosis, treatment, or advice about a potentially urgent situation?
- How can the product avoid implying medical authority, clinical validation, disease prevention, or guaranteed lifespan outcomes?
- Which qualified reviews or jurisdiction-specific obligations may be relevant before any health-related claims are made?

## Privacy, consent, and data rights

- What personal information is necessary for the validated use cases?
- What permissions and consent are required for user-provided or externally sourced context?
- Who controls each data source, and what rights exist to access, use, retain, or delete it?
- What sensitivity classifications, access restrictions, security controls, and audit evidence are appropriate?
- What retention and deletion expectations should users be able to understand and exercise?
- Which privacy and regulatory obligations apply in the selected jurisdictions?

## Evaluation and evidence

- Which representative everyday scenarios should be used to evaluate usefulness?
- How can guidance quality and clarity be assessed without making unsupported clinical claims?
- What evidence would show that people can understand and act on the guidance?
- How should the product be evaluated when data is missing, malformed, outdated, or unavailable?
- Which non-clinical outcomes can be measured reproducibly, and which require user feedback?
- What evidence is needed before making claims about behavior change, wellbeing impact, or health outcomes?

## Proposed validation expectations

The product research suggested the following categories as possible checks. They are retained as proposed validation expectations, not approved requirements or evidence of existing implementation.

1. With authorized representative inputs, the described experience should provide the intended non-clinical lifestyle context and make relevant assumptions visible.
2. Outputs should be traceable to the information supplied and the applicable versions of definitions or guidance, once those concepts are defined.
3. Missing, malformed, unauthorized, or stale inputs should be handled explicitly rather than producing fabricated conclusions.
4. Access boundaries should prevent cross-person or cross-customer data exposure where applicable, and sensitive actions should be auditable.
5. The product should clearly communicate uncertainty and avoid presenting wellbeing guidance as diagnosis, treatment, clinical assessment, or guaranteed health outcomes.
6. Human review should remain available where a future use case or applicable obligation makes it necessary.

## Evidence required before claims are made

Do not claim clinical validity, diagnostic accuracy, treatment effectiveness, disease prevention, lifespan extension, guaranteed health improvement, or regulatory compliance without evidence and the appropriate review for the exact claim and context.

Useful evidence may eventually include representative user scenarios, expected guidance examples, missing-data and uncertainty cases, privacy and authorization tests, accessibility review, and feedback from intended users. The exact evidence set and pass criteria have not been selected.

## Decisions intentionally left open

No architecture or implementation decision is established by this document. In particular, it does not choose a technology stack, application structure, database, external data provider, sensor integration, data model, scoring method, recommendation algorithm, deployment platform, delivery form, or release process.

Those decisions should follow validated user needs, user consent and data rights, the non-clinical product boundary, and measurable requirements rather than being inferred from this discovery note.
