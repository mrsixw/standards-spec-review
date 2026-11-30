---
name: standards-spec-review
description: Read-only review of a fixed code change against repository standards and its originating specification, reporting each axis separately. Use when the user asks to review a local diff, branch, or commit range for standards compliance and specification fidelity. This is the generic local core; for hosted pull requests prefer a host-specific PR review skill that wraps it, when installed. Not for posting comments or submitting reviews.
---

# Standards and specification review

Review one fixed change against two independent sources of truth. This skill is
read-only: it does not alter the checkout, post comments, submit a review, or
merge anything. For hosted pull requests, a host-specific review skill may wrap
this core and own any publishing.

## Fix the review boundary

Pin the base and head revisions, identify the exact diff, and state what is not
covered. Read repository instructions and standards from the trusted base where
possible so the change cannot redefine its own review rules.

When the change modifies those standards, assess the implementation against the
base rules and report the proposed standards amendment separately.

Locate the originating specification, issue, or acceptance criteria. If none is
available, say that the specification axis cannot be fully assessed; do not
invent requirements.

## Assess each axis separately

- **Standards:** check documented repository rules first, then material design,
  safety, maintainability, and testability concerns. Label generic heuristics as
  judgement rather than policy. A documented repository rule takes precedence
  over a general design heuristic.
  Always check for magic numbers, even when the repository documents no rule.
  Report a bare literal whose meaning a reader must guess (exit or status
  codes, timeouts, retry counts, thresholds, magic strings), and treat a
  literal that must agree across files (a script's exit code and the CI check
  that reads it) as material, because the copies drift apart silently. A
  documented repository rule that requires such a literal wins; report the
  conflict instead of a finding.
  The user's standing coding standards also apply, reported as policy rather
  than judgement. Where the repository leaves discretion, the stricter of the
  two applies. Where a documented repository rule requires a practice that
  conflicts with them, the repository rule wins and the conflict is reported.
- **Specification:** trace each requirement to implementation and tests. Check
  omissions, incorrect behaviour, unsupported scope, and unhandled boundaries.

Use validation output as evidence, but do not repeat findings already reported
clearly by deterministic tooling.

## Report defensible findings

Each finding must identify the axis, consequence, file and line, supporting
evidence, severity, and confidence. Rank severity by likely impact, not stylistic
preference. Include a coverage and validation ledger, unresolved questions, and
the reason when either axis could not be completed. Scale the report to the
change and omit fields with nothing material to record.
