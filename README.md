# AgeWellCompass

**Personal wellbeing guidance for sustainable habits and informed healthy-aging decisions.**

AgeWellCompass is a personal wellbeing and lifestyle-guidance concept that brings together activity, sleep, nutrition, and lifestyle context to help people build sustainable habits and make informed healthy-aging decisions.

The product concept is about everyday wellbeing patterns and habit support. It is intentionally non-diagnostic: it is not positioned as a medical diagnosis or treatment product and does not promise a longer lifespan or guaranteed health outcomes.

## Product concept

AgeWellCompass is intended to help a person understand relevant lifestyle context and use it to support sustainable routines. The concept brings together four broad areas:

- **Activity:** lifestyle and activity context relevant to everyday movement and routines.
- **Sleep:** sleep-related context that may help a person reflect on rest patterns and habits.
- **Nutrition:** nutrition-related context as one part of a broader lifestyle picture.
- **Lifestyle:** routines and related context that may help people build sustainable habits over time.

The intended outcome is personal guidance that supports informed choices and healthy-aging habits. The exact data sources, methods, user experience, and boundaries of any guidance remain to be defined and validated.

## Product boundary

AgeWellCompass is a non-clinical wellbeing and lifestyle-guidance concept. It should not be described as diagnosing conditions, prescribing treatment, replacing a healthcare professional, or guaranteeing lifespan or medical outcomes.

The precise user groups, data permissions, privacy requirements, supported scenarios, and approach to uncertain or incomplete context remain open.

## Current status

This repository currently documents the product concept and its discovery context. It does not claim that a product implementation, health-data integration, clinical validation, or production service is complete.

No technical architecture, data model, integration design, scoring method, recommendation methodology, application form, delivery model, or deployment approach is decided in these documents.

**AgeWellCompass is a provisional product name. It has not been legally cleared.**

## Documentation

- [Documentation index](docs/README.md)
- [Product overview](docs/product-overview.md)
- [Product scope](docs/product-scope.md)
- [Competitive landscape](docs/competitive-landscape.md)
- [Naming and brand research](docs/naming-and-brand.md)
- [Discovery and validation](docs/discovery-and-validation.md)

## Product description

Personal wellbeing guidance that brings together activity, sleep, nutrition, and lifestyle context to help people build sustainable habits and make informed healthy-aging decisions.

## Repository operation and contributor guidance

This repository also contains a portable engineering baseline for contributors and automated agents. The guidance in this section describes how to collaborate safely in this repository; it is not an AgeWellCompass product architecture or an implementation decision.

### Agent Skills and recovery

- The public Agent Skills catalog is at [.agents/skills/README.md](.agents/skills/README.md). Load a Skill only when its stated task trigger applies.
- Repository-level agent instructions are in [AGENTS.md](AGENTS.md).
- The canonical pending-work and recovery contract is documented in [Pending Work Recovery and Auto-merge Lifecycle](docs/architecture/pending-work-recovery.md). This README points to that contract rather than duplicating its procedure.

### Central Gateway request transport

The central Gateway Issue Inbox does not require a dedicated Gateway tool, MCP server, or connector. An agent can submit and read a request through the authenticated GitHub integration's ordinary Issue operations in the configured Gateway repository. The protected workflow and GitHub App execute the registered operation.

A missing direct connector mutation is a routing signal, not a tooling blocker: first verify the configured instance, target visibility, exact operation, permissions, and compatibility before submitting a request. See [Gateway operation routing](docs/gateway-operation-routing.md) for the full procedure and privacy boundary.

### Adoption overview

This repository was initialized from a reusable GitHub repository template. Its inherited baseline is intended to remain understandable and maintainable through normal reviewed changes.

Use this template when creating a related repository from a template-enabled source. For a Personal account repository, no Organization is required. The standard Gateway path supports both Personal and Organization-owned destinations. The initiating human is identified by a numeric GitHub user ID; actor enrollment and any privileged operation remain subject to the repository's authorization policy.

Template enabled describes the reusable baseline's origin and is not a claim that AgeWellCompass itself is configured as a template source. Organization Projects v2 (GH-018) is optional and is not required for repository initialization or ordinary GitHub collaboration.

GitHub template creation copies files, not repository administration state. Each destination must independently configure its GitHub App installation, Actions settings, environments, secrets, variables, collaborators, and repository protections as applicable. The local initializer is an emergency/developer fallback; it is not the normal agent execution route.

### Run an adoption preview

For an existing repository that needs to adopt the same portable baseline, first perform a read-only preview against an exact reviewed source revision. Review the proposed paths, ownership, conflicts, destination identity, and permissions before any apply operation.

Applying requires destination Contents:write, Workflows:write, Issues:write, and Pull requests:write. A preview is read-only and does not create a branch, commit, Issue, PR, or change repository settings. Do not treat a successful preview as evidence that an apply or merge occurred.

### Propose a shared baseline update

Shared baseline updates use a separate Preview and Apply lifecycle through the configured Gateway. The consumer does not dispatch a target-local privileged workflow or create the update commit directly.

A preview request uses the `bootstrap.adoption` operation and the `template_update_preview` sub-operation. Its result binds the exact destination base SHA and a deterministic plan digest. An Apply request uses `template_update_apply`, a fresh request ID, the same source revision, and the Preview-bound destination state.

The request contract includes these fields:

```json
{
  "operation": "bootstrap.adoption",
  "params": {
    "operation": "template_update_preview",
    "destination_base_sha": "EXACT_40_CHARACTER_SHA_FROM_PREVIEW",
    "plan_digest": "EXACT_SHA256_FROM_PREVIEW"
  }
}
```

The Apply request uses `"operation": "template_update_apply"` and must carry the exact `destination_base_sha` and `plan_digest` from its Preview. Its `idempotency_key` is the exact deterministic value returned by Preview, not a substituted value:

```json
{
  "operation": "bootstrap.adoption",
  "params": {
    "operation": "template_update_apply",
    "destination_base_sha": "EXACT_40_CHARACTER_SHA_FROM_PREVIEW",
    "plan_digest": "EXACT_SHA256_FROM_PREVIEW",
    "idempotency_key": "EXACT_IDEMPOTENCY_KEY_FROM_PREVIEW",
    "existing_pr": {
      "pull_request_number": 0,
      "tracking_issue_number": 0,
      "head_branch": "EXACT_BRANCH",
      "head_sha": "EXACT_40_CHARACTER_SHA"
    }
  }
}
```

For new changes, the Apply permission set includes Contents:write, Workflows:write, Issues:write, and Pull requests:write. Existing-PR updates use the narrower contract documented by the routing Skill. The updater preserves repository-owned files, stops on digest conflicts, rechecks the exact destination base, and verifies the resulting PR head and file contents. It does not merge or enable per-PR Auto-merge.

## Development and validation

Product implementation and technical choices remain open. When a future change modifies repository policy or automation, follow [AGENTS.md](AGENTS.md), the relevant Skill, and the owning contract before editing.

The inherited repository policy workflow runs its applicable checks on pull requests. A skipped, queued, or missing check is not a passing result. Verify the exact pull-request head and its aggregate `PR gate` before merging.
