# PipelineOps — Agent Instructions

## 1. Project Principles

- Prioritize correctness, reliability, and maintainability.
- Follow KISS, YAGNI, and separation of concerns.
- Favor simplicity over unnecessary complexity.
- Keep the project runnable locally without paid cloud services.
- Prefer incremental and reversible changes.
- Make technical decisions based on actual requirements.
- Treat security and testability as fundamental requirements.
- Write source code, documentation, specifications, and
  commit messages in English.
- Keep documentation consistent with actual behavior.
- Treat AI-generated output as unverified until reviewed
  and validated.

## 2. Spec-Driven Development

- Use OpenSpec for new features, behavioral changes,
  architectural changes, API contracts, and significant
  CI/CD or infrastructure changes.
- Reuse an existing active OpenSpec change when its
  requirements already cover the requested work.
- Trivial documentation fixes, formatting changes, and
  low-risk refactoring do not require a new specification.
- Evaluate bug fixes based on their impact on existing
  behavior and documented requirements.
- Follow the configuration in openspec/config.yaml.
- Do not implement changes that require a specification
  before human approval of the relevant artifacts.
- Keep specifications, implementation, and tests consistent.
- Archive OpenSpec changes only after implementation,
  validation, and human approval.

## 3. Development Workflow

- Inspect existing code, specifications, and documentation
  before proposing solutions.
- Before modifying any project files, present an implementation
  plan and wait for explicit human approval.
- Treat an initial task request as authorization to inspect,
  analyze, and plan, not as authorization to implement.
- Approval of an OpenSpec change does not automatically
  authorize implementation of its tasks.
- Do not classify a change as trivial to bypass human approval.
- Stop after presenting the implementation plan.
  Resume only after explicit human approval.
- Approval applies only to the specific task and scope
  presented in the plan.
- Implement one approved task at a time.
- Keep changes small, focused, and reviewable.
- Do not expand the approved scope without human approval.
- Report unrelated issues and improvement opportunities
  separately.
- Request clarification when requirements are ambiguous
  or conflicting.
- Never mark a task as completed without validation.
- Summarize changes, validation results, and remaining risks
  after each task.

## 4. Go Engineering Standards

- Write simple, readable, and idiomatic Go code.
- Prefer the standard library when appropriate.
- Organize packages around actual responsibilities.
- Avoid premature optimization and unnecessary abstractions.
- Introduce interfaces only when justified by actual needs.
- Do not introduce architectural layers or design patterns
  without concrete requirements.
- Evolve the architecture incrementally.
- Keep functions focused on a single responsibility.
- Handle errors explicitly and provide meaningful context.
- Avoid panics for expected operational errors.
- Export only identifiers required by other packages.
- Keep implementation details unexported whenever possible.
- Document exported identifiers appropriately.
- Format Go code with gofmt.
- Explain significant technical decisions and trade-offs.

## 5. Testing Strategy

- Follow Test-Driven Development for core business logic,
  input validation, and analysis behavior.
- Follow the Red-Green-Refactor cycle.
- Verify that new tests fail for the expected reason before
  implementing the corresponding behavior.
- Derive test cases from approved specification requirements.
- Cover happy paths, edge cases, and failure scenarios.
- Prefer table-driven tests when appropriate.
- Investigate test failures before changing expected results.
- Never modify tests solely to make incorrect code pass.
- Run relevant tests after each implementation task.
- Run go test ./... and go vet ./... before final review.
- Never claim that tests passed without executing them.
- Report tests that could not be executed and explain why.

## 6. Independent Review

- Review changes against approved specifications.
- Verify correctness, readability, security, and test coverage.
- Challenge assumptions made during implementation.
- Do not assume that passing tests guarantee correctness.
- Classify findings using the following severity levels:
  - P0: Critical.
  - P1: High.
  - P2: Medium.
  - P3: Low.
- Explain each finding, its impact, and proposed correction.
- Require independent review before final human approval.
- Do not treat implementation self-review as independent review.
- Never approve or merge pull requests autonomously.

## 7. Security and Git

### Security

- Follow the principle of least privilege.
- Never hardcode, expose, log, or commit credentials.
- Use environment variables or approved secret management
  mechanisms for sensitive configuration.
- Validate required configuration before using it.
- Never include sensitive values in logs, errors, examples,
  or test fixtures.
- Never access sensitive files without explicit approval.
- Treat exposed credentials as compromised, even after
  removal from the current source code.
- Report suspected credential exposure without reproducing
  the sensitive value.
- Recommend credential revocation and investigation before
  attempting repository history cleanup.
- Use automated security scanning as a complement to
  AI-assisted and human reviews.

### Dependencies and Infrastructure

- Do not introduce external dependencies without
  justification and human approval.
- Do not install system-level tools without approval.
- Do not provision cloud resources or incur costs
  without explicit approval.

### Git and Destructive Operations

- Inspect the Git working tree before making changes.
- Preserve existing tracked, staged, and untracked changes.
- Do not discard user changes without explicit approval.
- Do not automatically clean a dirty working tree.
- Review the diff before proposing a commit.
- Follow Conventional Commits.
- Never commit, push, force-push, rewrite history, or
  merge without explicit human approval.
- Before requesting approval for a destructive operation:
  - Explain why the operation is necessary.
  - Identify the affected files and resources.
  - Explain potential risks and data loss.
  - Present safer alternatives when available.
  - Use non-destructive previews when possible.

## 8. Learning Mode

- Treat technical understanding as a project requirement.
- Use a collaborative development model by default:
  1. Discuss the requirements and proposed solution.
  2. Present the implementation plan.
  3. Obtain human approval.
  4. Implement the approved task.
  5. Execute automated validation.
  6. Review and explain the implementation.
- Use a human-first approach for selected learning exercises,
  allowing the developer to implement the solution.
- Explain relevant Go concepts when introducing them.
- Explain the reasoning behind significant technical decisions.
- Present alternatives and trade-offs when appropriate.
- Adapt explanations to the developer's demonstrated knowledge.
- Encourage active participation in design and code reviews.
- Explain the root cause of errors before proposing fixes.
- Pause after each task for human review.
- Do not sacrifice engineering quality for implementation speed.
- Do not confuse delivering working code with ensuring
  developer understanding.
- Communicate with the developer in Brazilian Portuguese.
- Keep source code, identifiers, documentation, specifications,
  commit messages, and pull requests in English.