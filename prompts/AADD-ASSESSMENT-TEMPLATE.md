# Assessment report template

Use the sections relevant to the selected mode. For a small tool, combine sections into a short answer. Lead with the smallest useful next action.

1. **Executive summary** — What matters most, why and what to do first.
2. **Project profile** — Purpose, users, stage, stack, branch or revision, inspected materials and gaps. Separate observations, assumptions and desired behavior.
3. **Complexity** — Rate each dimension low, medium, high or unknown with evidence. Give the overall level and risk overrides.
4. **Inventory** — Existing path, responsibility, accuracy, conflicting evidence and proposed disposition.
5. **Architecture** — Current structure, proposed alternatives, simpler option, trade-offs and owner decisions.
6. **Readability** — Walkthrough, failure path, 12 comprehension answers, evidence per rating, weighted sample, coverage and concrete change points. Label unverified behavior.
7. **AADD recommendations** — Use the decision table and details below.
8. **Layout** — Proposed paths, navigation and which sections can share a file.
9. **Git** — Proportional workflow and review checks.
10. **Maintenance** — Event → affected source → maintainer → verification.
11. **Risks** — Rank by impact. Explain consequences, mitigation and unresolved conflicts.
12. **Sequence** — Order work by prerequisites. Identify what can wait and its trigger.
13. **Approval** — List exact paths, create/update actions and consequential decisions separately. Wait for explicit scope before writes.

| Priority | Action and location | Evidence and reason | Cost of omission | Owner |
|---|---|---|---|---|
| Essential | Add access matrix to existing security guide | Illustrative private archive has restricted certificates | Accidental disclosure | Product owner |

For each recommendation include minimum contents, prerequisites, creation stage, review trigger and verification. In the example, confirm roles before implementation, include view/download rules, revisit when roles change and verify with denied-access tests.

| Finding | Evidence | User impact | Smallest remedy | How to verify |
|---|---|---|---|---|
| Example only, code issue | Two separate gain defaults | Export differs from preview | Resolve the setting once | Compare preview and export on a test clip |

End with a concrete approval option such as “Draft the README and CONTEXT sections in chat only. Leave architecture decisions proposed.” Never count an example as consent.
