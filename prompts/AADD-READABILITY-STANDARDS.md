# Human-readable engineering standards

## Walk through a real change

Select a representative user action and one failure case. Answer each question with a path and symbol, test, configuration key or observed behavior. Mark unknowns. Separate static inference from runtime observations. For a planned product, label the walkthrough proposed.

1. Where does execution start?
2. What runs immediately afterward?
3. Where does each major feature live?
4. Where does input enter and get validated?
5. Which steps transform it, and in what order?
6. Where is state stored or passed on?
7. What dependencies are involved? Include callbacks and background jobs.
8. Where are business rules enforced?
9. Where are defaults defined and overridden?
10. Where do failures surface, and what remains after failure?
11. How can I test this feature in isolation?
12. What exact location would I change, and how would I verify the result?

Example exercise for a video editor. Trace a music volume setting from configuration through unit conversion, mixing and export. Identify whether changing it also affects dialogue. Locate a test for invalid input. If the call path is unclear, suggest the smallest change that makes it discoverable.

## Evaluate the code

| Criterion | Weight | Look for |
|---|---:|---|
| Execution traceability | 15 | Visible entry points, order, branches and side effects |
| Naming clarity | 10 | Domain terms, verbs for actions and units for quantities |
| Modular organization | 10 | Predictable feature locations and cohesive modules |
| Separation of concerns | 10 | Business rules distinguishable from transport and storage |
| Appropriate abstraction | 10 | Each layer earns its cost |
| Dependency transparency | 10 | Visible inputs, external calls and shared state |
| Code locality | 10 | Related changes touch few predictable places |
| Error handling clarity | 5 | Actionable errors and explicit recovery |
| Documentation quality | 5 | Accurate examples and explanations of non-obvious decisions |
| Debugging and observability | 5 | Safe diagnostics at meaningful boundaries |
| Testability | 5 | Repeatable checks without unnecessary infrastructure |
| Coding consistency | 5 | Language idioms, predictable patterns and tooling |

Rate each applicable criterion from 1 (severe obstacle), 2 (difficult), 3 (workable), 4 (good) to 5 (excellent). Cite evidence for each rating. Distinguish unknown from inapplicable. Exclude both from arithmetic. Score out of 100 = 20 × sum(weight × rating) / sum(scored weights). Report scored weight out of 100 separately from files and workflows inspected. With no scored criteria leave the result unscored. For partial evidence label it a sample. Never generalize to unseen code or rank unlike samples. Keep design findings separate.

Example with only traceability 3 and naming 5 observed. The sample scores 76/100 with 25/100 weight covered. This says little about the rest of the system.

## Conventions to propose or verify

- Prefer a clear high-level workflow, feature-based organization and explicit dependencies. Use idiomatic framework entry points and explain automatic registration. Keep mutable global state rare.
- Start simple. Keep cohesive logic together, separate unrelated responsibilities, minimize coupling and favor composition. Extract repeated knowledge when it represents the same rule. Avoid speculative extension points.
- Use domain-specific names, helpful types, comments explaining why, actionable failures and safe logs. Never log secrets or private records. Prefer existing formatters and linters.
- Review functions around 40–60 lines, files around 300–500 lines, nesting beyond three levels and more than five parameters. These are prompts for inspection. Retain readable exceptions and avoid mechanical splitting.
- For every added layer, service, factory, abstraction, dependency or document explain the concrete problem, simplest viable alternative, maintenance and reading cost, benefit and whether it can wait.
- Separate code defects from missing explanations. For each suggest a minimal remedy and a verification step. A useful acceptance test is whether another developer can locate the change point and predict the affected output.
