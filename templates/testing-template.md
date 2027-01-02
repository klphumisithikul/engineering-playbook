# Testing Strategy: [Project or Change Name]

Copy this template before a significant change or release. Start with the failures that would hurt users most, then choose the smallest reliable tests that cover those risks. Record the evidence reviewers need before approving release.

## Scope & Risk

- Owner and reviewers: [Names or teams]
- In scope / out of scope: [Features, interfaces, environments, and exclusions]
- Main failure modes and acceptance criteria: [Risks, expected behavior, and how to observe it]
- Test data and environments: [Fixtures or synthetic data, setup, reset, and access]

## Test Mix

Choose the **test pyramid** (many fast unit tests, fewer integration tests, and a small E2E suite) or **test trophy** (static checks plus a mix weighted toward integration tests where behavior crosses component boundaries). Explain the trade-off: [Approach and why it fits].

| Test layer | What to cover | Tool, command, and owner |
|---|---|---|
| Unit | [Core logic, boundaries, normal, empty, and error cases] | [Tool / command / owner] |
| Integration | [Database, service, and component boundaries with representative dependencies] | [Tool / command / owner] |
| Contract | [Consumer/provider expectations, compatibility cases, and when each side verifies them] | [Tool / command / owner] |
| End-to-end (E2E) | [Critical user journeys, failure recovery, and target environments] | [Tool / command / owner] |
| Accessibility | [Automated checks plus manual keyboard and screen-reader coverage] | [Tool / command / owner] |
| Security | [Threat-model cases, access-control and input-handling regressions, and required scans] | [Tool / command / owner] |

See [engineering standards](../standards/engineering-standards.md#accessibility) for accessibility expectations and [security practices](../governance/security-practices.md#controls-by-sdlc-phase) for security checks.

## Flaky Tests

- Triage: [Owner, reproduction steps, and where to log intermittent failures]
- Quarantine: [Who can approve, tracking issue, expiration, and compensating coverage for affected risks]
- Restore: [Evidence needed to re-enable the test as a gate]; a successful retry may aid diagnosis but does not make a flaky test healthy.

## CI Gates & Release Evidence

| Stage | Required checks and pass criteria | Evidence and failure response |
|---|---|---|
| PR | [Required lint, unit, integration, contract or other checks; block merge on failure] | [Check names, reports, and triage owner] |
| Pre-release | [Required E2E, accessibility, security, or smoke checks; block promotion on failure] | [Report location, approver, and rollback or remediation trigger] |

Document any exception with [approver, reason, and expiry] using the [governance exception process](../governance/governance-model.md#exceptions). See [CI/CD standards](../standards/ci-cd-standards.md) for pipeline guidance.
