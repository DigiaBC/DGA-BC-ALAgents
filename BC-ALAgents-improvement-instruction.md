# Copilot Instruction: Improve Digia BC-ALAgents

You are working in Digia's fork of Microsoft BC-ALAgents:

<https://github.com/DigiaBC/DGA-BC-ALAgents>

Improve the forked BC-ALAgents workflow and engine for Digia's Business Central AL pull-request reviews.

## Current setup

Customer repositories call the reusable workflow from BC-ALAgents:

- The workflow reviews AL pull-request diffs.
- BCQuality provides the review skills and Business Central knowledge.
- Copilot CLI executes the AI review.
- The customer workflow currently uses:
  - `gpt-5.3-codex` as the parent/root model;
  - `gpt-5.6-luna` as the leaf model;
  - parallel leaf execution;
  - maximum leaf concurrency of 4;
  - Medium minimum finding severity.
- The customer workflow has three stages:
  - **PR Review Intake:** safe trigger with no permissions;
  - **PR Review Runner:** calls BC-ALAgents and publishes findings;
  - **PR Review Gate:** maintains the `BCQuality AL Review` commit status.

The current customer integration is designed to work beside an existing Microsoft AL-Go workflow.

## Main objectives

Improve the fork without unnecessarily changing the existing public workflow contract.

Prioritize:

1. Lower AI cost.
2. Faster review completion.
3. Avoiding duplicate or obsolete reviews.
4. Preserving review quality and important AL review domains.
5. Improving security and reproducibility.
6. Making the reusable workflow easier to configure for customer repositories.

## Required investigation

First inspect the repository and understand:

- reusable workflow inputs and outputs;
- review orchestration;
- root and leaf model execution;
- leaf parallelism and concurrency;
- review iteration handling;
- publishing and comment deduplication;
- commit SHA and pull-request resolution;
- metrics and artifact generation;
- error handling and cancellation behavior;
- existing tests and validation scripts.

Do not make changes until you understand the current architecture.

## Improvements to implement

### 1. Prevent duplicate and obsolete reviews

Implement safe deduplication and cancellation where appropriate.

A review should be identified by a stable key containing, at minimum:

- repository;
- pull-request number;
- head commit SHA;
- BCQuality reference;
- engine version;
- review configuration;
- enabled skill set;
- model configuration.

Requirements:

- Do not publish findings from an obsolete commit.
- Do not publish duplicate comments when the same review is retried.
- Safely handle a new commit pushed while an older review is running.
- Preserve the latest valid review result.
- Do not rely only on GitHub Actions concurrency cancellation.
- Ensure stale runs cannot overwrite the status for a newer commit.
- Preserve safe behavior for fork pull requests.

Add focused tests for duplicate, retry, cancellation, and stale-commit scenarios.

### 2. Add path filtering

Expose an input that allows customer repositories to limit review scope.

Example:

```yaml
review_paths:
  - src/**
  - Base/**
```

Support:

- include paths;
- optional exclude paths;
- changed-file filtering before model execution;
- clear reporting of excluded files.

The filtering must not silently exclude all files. If the configuration is invalid or no files match, report the reason explicitly.

Keep the implementation compatible with existing repositories that do not configure path filtering.

### 3. Add automatic relevant-skill selection

Add an optional mode that selects relevant review leaves based on changed files and AL syntax/context.

The default must remain safe and backwards-compatible.

Suggested modes:

```text
all
relevant
explicit
```

Requirements:

- `all` runs all enabled skills.
- `explicit` runs only configured skills.
- `relevant` selects skills using deterministic rules before invoking Copilot.
- Security, privacy, breaking-change, and upgrade checks must not be accidentally omitted for public or API-facing changes.
- The selected and skipped skills must be shown in the summary.
- The selection decision must be deterministic and explainable.
- Provide an override to force all skills.

Do not use an AI call merely to decide which skills to run unless the cost benefit is demonstrated.

### 4. Add AI-credit and token budgets

Expose configurable limits such as:

```yaml
max_total_tokens
max_cached_tokens
max_api_calls
max_ai_credits
max_review_minutes
```

Requirements:

- Stop or degrade gracefully when a configured limit is reached.
- Never report a successful complete review if it stopped early without explanation.
- Clearly distinguish:
  - completed review;
  - partial review;
  - budget-exceeded review;
  - failed review;
  - cancelled or stale review.
- Publish the budget result in the summary and metrics.
- Do not expose secrets or sensitive prompt content in logs.

Prefer existing GitHub/Copilot usage metrics and repository conventions. Do not invent billing calculations without documenting their accuracy and limitations.

### 5. Improve parallel execution

Keep parallel leaf execution, but make it configurable and reliable.

Requirements:

- configurable maximum concurrency;
- safe handling of rate limits;
- retries only for transient failures;
- bounded retries with backoff;
- no broad exception swallowing;
- clear failure reporting for individual leaves;
- no unbounded process or API creation;
- deterministic result ordering in the final summary.

Evaluate whether concurrency should adapt to changed-file count or available runner capacity, but do not make behavior unpredictable without an explicit configuration option.

### 6. Improve comment and summary publishing

Ensure the publisher:

- groups all findings correctly;
- does not post only the first finding;
- publishes all findings meeting the configured severity;
- posts inline comments when line mapping is valid;
- uses issue-level fallback comments when line mapping is unavailable;
- updates or deduplicates comments on retries;
- clearly identifies the review iteration and head SHA;
- does not publish findings for stale commits;
- reports when findings were filtered by severity, path, skill, or budget.

Preserve compatibility with existing comment markers and review metadata.

### 7. Add Digia-specific policy support

Make it possible for a customer repository to provide a Digia policy layer without modifying Microsoft's upstream knowledge.

Support a configuration structure similar to:

```yaml
enabled-layers:
  - microsoft
  - digia

knowledge:
  allow:
    - microsoft/knowledge/**
    - digia/knowledge/**
```

Requirements:

- Microsoft content remains available.
- Digia content is optional.
- Layer precedence is explicit and documented.
- Conflicts are reported rather than silently resolved.
- Customer repositories can use only Microsoft content if desired.
- Do not hard-code Digia-specific rules into the generic engine.

Add validation for missing, invalid, or conflicting policy layers.

### 8. Improve observability

Add or improve metrics for:

- total runtime;
- per-leaf runtime;
- per-leaf status;
- model used;
- API call count;
- total tokens;
- cached tokens;
- estimated AI credits when available;
- selected and skipped skills;
- filtered files;
- stale or cancelled status;
- retry count;
- final review outcome.

Metrics must not contain secrets, full prompts, credentials, or unnecessary repository content.

## Compatibility requirements

Preserve the existing reusable workflow interface unless a change is necessary.

Existing customer repositories must continue to work without adding new inputs.

Do not:

- disable the 16 review domains by default;
- replace the existing security boundary with a direct privileged `pull_request` workflow;
- check out and execute untrusted PR code in a privileged workflow;
- use mutable `main` references in production examples;
- silently downgrade failures to successful reviews;
- hide partial or budget-limited results;
- introduce broad catches or silent fallbacks.

## Testing requirements

Add focused tests for:

- workflow input validation;
- path filtering;
- relevant-skill selection;
- deduplication;
- stale commit rejection;
- retry behavior;
- cancellation;
- comment idempotency;
- severity filtering;
- budget limits;
- partial-review reporting;
- deterministic finding ordering;
- invalid policy configuration;
- fork pull-request security behavior.

Run the smallest relevant test suite first, then the complete repository validation.

Also validate all modified YAML and reusable workflow syntax.

## Documentation requirements

Update the repository documentation with:

- all new inputs;
- default behavior;
- security implications;
- cost implications;
- examples for customer repositories;
- migration guidance;
- failure and partial-review behavior;
- how to configure Digia policy layers;
- how to update pinned BCQuality and engine versions.

## Delivery process

Work in phases:

1. Architecture assessment.
2. Design proposal based on existing repository patterns.
3. Implement the highest-value improvements.
4. Add focused tests.
5. Run validation.
6. Review the diff for security and backwards compatibility.
7. Provide a final summary containing:
   - files changed;
   - behavior changed;
   - cost and performance impact;
   - tests executed;
   - remaining limitations;
   - required customer-repository changes.

Make precise, production-ready changes. Avoid unrelated refactoring. If an objective conflicts with the current architecture, explain the conflict and implement the safest compatible solution.
