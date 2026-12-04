---
name: review-blocking-threshold
description: Use when reviewing code, plans, documents, or other deliverables. Classify review findings by material impact.
---

# Review Blocking Threshold

In a single-user AI-agent review, apply the material-impact threshold when deciding whether a finding blocks completion or belongs among optional refinements.

## 呼び出し経路

| 大分類 | 詳細分類 |
| --- | --- |
| レビュー | すべてのレビュー |

## Establish the review contract

Read the current deliverable's purpose, scope, and relevant authoritative requirements, design, and decisions before classifying a finding.
When work is governed by an implementation plan, include the plan's purpose, scope, exclusions, completion criteria, and direct dependencies.
Judge each finding against what the current deliverable is responsible for establishing.

## Apply the material-impact threshold

Classify a finding as blocking when the identified problem materially changes, or has a concrete and plausible path to changing, any of the following:

- correctness of the deliverable or its intended outcome;
- runtime behavior or decisions made by users or agents;
- responsibility boundaries or established contracts;
- interpretation of authoritative requirements, rules, or design;
- the decision that the current work is complete; or
- downstream work that relies on the deliverable's meaning or guarantees.

Judge differences in representation or interpretation by whether the governing contract requires distinguishing them for effective meaning, behavior, decisions, or guarantees at the responsible boundary.
Check whether a required distinction is already preserved where needed, or whether introducing it would violate established interchangeability or an information boundary.
Internal identifiers, incidental ordering, and hypothetical future uses alone do not establish material impact.

## Ground blocking findings

For each blocking finding, identify the affected current responsibility or settled contract, the concrete consequence, and evidence connecting it to the reviewed change and, where applicable, its governing plan.
Classify improvements that do not meet the material-impact threshold as non-blocking suggestions or omit them from the review result.

### Classify a runtime failure

Record both pieces of evidence before assigning a blocking verdict in chat or an automated review:

1. Trace how execution from a supported entry point can reach the condition needed for the failure. If the condition depends on caller input, check the actual arguments and defaults. If it arises internally, trace the state changes or order of operations that can produce it. Alternatively, cite the contract that covers the condition, including any required defense for invalid input.
2. Trace that same condition through the reviewed change to a concrete consequence for the caller or contract. A reproduction or a code trace can establish the consequence.

If either piece of evidence is missing, keep the observation non-blocking. A direct call to an internal component can demonstrate the consequence once a supported path or guarantee establishes the precondition.

For example, if a scheduler always supplies both seat assignments, a direct worker test that omits them establishes no failure of the scheduler. If the scheduler supplies both and the worker scores a seat with the other model, the traced assignment and incorrect result support a blocking finding.

## Responsibility boundary

This skill decides whether a review finding must block acceptance or completion.
The surrounding review workflow owns the review criteria and whether optional suggestions are reported.
`complete-review-before-reporting` owns review coverage and reporting sequence.
`pr-scope-review` owns whether a required change belongs in the current PR, a separate PR, or follow-up work.
