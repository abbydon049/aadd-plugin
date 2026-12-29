# AADD selection catalog

AADD means AI-assisted development documentation here. File names are conventions. Check for equivalents in existing docs, tests, schemas, issues and generated references. Use one authoritative location per topic. Prefer adding a section when the audience and update triggers match.

| Candidate | Choose when | Minimum useful content and review trigger |
|---|---|---|
| Project Instructions | Repeated chat collaboration | Owner preferences and approval limits. Review when workflow changes |
| README.md | Someone needs to run or resume work | Purpose, verified setup, example and links. Update with setup |
| AGENTS.md | Coding agents repeatedly work here | Commands, boundaries, navigation, readability checks and completion rules. Review with tooling |
| CONTEXT.md | Terms or rules can be misunderstood | Glossary, relationships, invariants and examples. Update with meaning |
| CONTEXT-MAP.md | Separate domains use conflicting terms | Domain boundaries and glossary links. Review with integration changes |
| docs/PRD.md | Multiple stakeholders or competing objectives | Users, goals, requirements, exclusions and success measures. Review with scope |
| docs/ROADMAP.md or issue tracker | Work spans milestones | Dependencies and priorities. Revisit at milestones |
| docs/specs/ | Behavior has meaningful edge cases | User outcome, constraints, failures and acceptance tests. Update when behavior changes |
| docs/ARCHITECTURE.md | Multiple interacting components | Responsibilities, boundaries, entry points and dependencies. Review new modules |
| docs/adr/ | Costly or cross-cutting choices | Status, date, context, options, decision and consequences. Preserve superseded records |
| docs/DATABASE.md | Persistent data has relationships or migration risk | Ownership, constraints, deletion and migration policy. Review schema changes |
| docs/API.md or generated contract | Interfaces have consumers | Examples, errors, authentication and compatibility. Review contract changes |
| docs/DESIGN.md | UI patterns recur | Components, interaction and accessibility rules. Review design changes |
| CONTRIBUTING.md | Multiple contributors or repeated onboarding | Branches, checks and review process. Review workflow changes |
| docs/TESTING.md | Verification needs more than one command | Test levels, fixtures, critical cases and commands. Update with test infrastructure |
| SECURITY.md | External vulnerability reports are possible | Supported releases and private reporting channel. Review release policy |
| docs/SECURITY-ARCHITECTURE.md | Private data, trust boundaries or permissions | Threats, access matrix and protections. Review data and identity changes |
| docs/PRIVACY.md | Personal information has retention obligations | Collection, access, retention and deletion. Review data practices |
| docs/DEPLOYMENT.md | Repeatable releases matter | Configuration names, deployment, health checks and rollback. Review infrastructure |
| docs/runbooks/ | Data loss or outages have consequences | Backup, restore, recovery tests and owner. Revisit storage changes |
| CHANGELOG.md | Users depend on releases | Changes and upgrade notes by version. Review before release |
| HANDOFF.md | Unfinished work crosses sessions | Branch, verified state, remaining work and next check. Retire after completion |
| docs/CODEMAP.md | Features are hard to locate | Feature → file → symbol. Refresh after moves |
| docs/EXECUTION-FLOW.md | Call order or async work is unclear | Trigger, sequence, callbacks and failures. Review pipeline changes |
| docs/DATA-FLOW.md | Data crosses transformations or trust boundaries | Origins, units, validation, sinks and retention. Review transformation changes |
| docs/CODING-STANDARDS.md | Conventions exceed short agent guidance | Examples, exceptions and tooling. Review conventions |
| docs/DEPENDENCIES.md | Critical dependencies need rationale | Purpose, ownership and replacement risk. Review major changes |
| docs/DEBUGGING.md | Diagnosis takes specialized knowledge | Reproduction, safe logs and failure isolation. Review recurring incidents |
| docs/DESIGN-PATTERNS.md | Non-obvious patterns recur | Worked example and limits. Review pattern changes |
| docs/INDEX.md | README navigation becomes unwieldy | Topic, link and when to consult. Update document moves |

Consider configuration, integration, performance, release, migration and user guides when a distinct reader needs repeatable instructions. Keep credentials, personal data and private operational details out of public documents.

Example decisions. For a one-file renamer, put dry-run examples and collision behavior in the README. Defer a separate testing guide until setup becomes complex. For a private family archive, prioritize Person versus User terminology, document access and coordinated database/media restoration even with one developer.
