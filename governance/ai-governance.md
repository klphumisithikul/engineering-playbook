# AI-Assisted Engineering & AI Governance

AI can speed up engineering and add useful product capabilities, but its output is not evidence of correctness. Apply the first set of controls when people or agents use AI to build software; apply the second when software uses AI to serve users or make decisions. Apply both when both are true.

## AI-Assisted Software Development

| Control | What to do |
|---|---|
| Human accountability | Assign a named human owner to each AI-assisted change. The owner must understand the diff, validate its behavior, and take responsibility for the PR. Agents cannot approve or merge their own changes. |
| Review | Disclose material AI involvement in the PR, identify what was generated or changed, and record how it was independently verified. Review AI-generated code and tests against the same standards as human-written changes, with particular attention to edge cases, fabricated APIs or dependencies, and changes to permissions or CI. See [PR guidelines](../pr-guidelines/README.md#review-checklist-for-reviewers). |
| Prompt and context hygiene | Use approved tools and only the minimum context needed. Never send secrets, personally identifiable information (PII), or proprietary code to unapproved models, including through plugins, uploaded logs, or agent tools. Even with approved tools, strip secrets and follow the approved data scope, retention, and logging rules; prefer synthetic or redacted examples. |
| IP and licensing | Check generated snippets and suggested dependencies for origin, license compatibility, and attribution requirements. If rights are unclear, replace the material or ask the appropriate owner before merging. |
| Agent permissions | Use an isolated, disposable workspace with read-only access by default, scoped short-lived credentials where needed, and allowlisted tools and network access. Require human approval before privileged writes or external actions; do not give agents production access or a way around branch protections. Treat repository text and tool responses as untrusted input. |
| Merge evidence | Required deterministic CI gates (lint, tests, build, and security checks) are the source of truth alongside human approval. An AI review, a generated test report, or an agent's claim that checks passed cannot substitute for the recorded CI results. |

## Governance for AI-Powered Systems

Decide what can go wrong and who can stop the system before selecting a model. Record the intended use, affected users, data classes, accountable system owner, and approvals in the design record. Treat the tiers below as internal review triggers, **not** legal classifications.

| Internal tier | Example | Approval and controls |
|---|---|---|
| Low | Internal drafting using non-sensitive data, with a human deciding whether to use the output | System owner documents safeguards and checks baseline quality before release. |
| Elevated | Customer-facing answers or recommendations a person can review and override | Add privacy and security review, abuse and quality evaluation in CI, a human escalation path, and a rollback plan. |
| High impact | Use that could materially affect safety, rights, or access to essential services | Obtain formal risk, security, privacy, and legal sign-off before deployment; document oversight and audit evidence. Do not deploy prohibited uses or release if required controls are missing. |

1. **Track provenance.** Record model/provider and version, prompt and retrieval configuration, evaluation dataset version, and the source, rights, and permitted uses of training, fine-tuning, and retrieval data where applicable. Record provider disclosure gaps as risks rather than assuming provenance.
2. **Evaluate and red-team before release.** Exercise representative and edge cases and run approved, scoped adversarial evaluations in an isolated environment. Run versioned regression evals and maintained red-team cases in CI for model, prompt, tooling, or data changes. Define thresholds for task accuracy, unsupported claims, and unsafe responses; tie failures to release gates. Account for model variability with repeat samples where needed and have people review ambiguous or high-impact results.
3. **Monitor and respond.** Track drift in inputs and quality, hallucination or unsupported-claim rates from sampled evaluations and user reports, and relevant safety indicators. Set alert thresholds, an owner and escalation route, and a fallback or disable switch. Reassess the risk tier and rerun evals when intended use, models, or data materially change. Follow the [incident response workflow](../workflows/incident-response-workflow.md) when a failure affects users.

## Frameworks

| Reference | Use it for |
|---|---|
| [NIST AI RMF (AI 100-1)](https://doi.org/10.6028/NIST.AI.100-1) and [NIST Generative AI Profile (AI 600-1)](https://doi.org/10.6028/NIST.AI.600-1) | Govern, Map, Measure, and Manage AI risk, with generative AI-specific risks and suggested actions. |
| [ISO/IEC 42001](https://www.iso.org/standard/81230.html) | Establishing an AI management system with defined roles, controls, and continual improvement. |
| [EU AI Act](https://eur-lex.europa.eu/eli/reg/2024/1689/oj) | Checking applicable risk-based obligations with legal counsel: prohibited practices, high-risk controls, applicable transparency duties, and separate obligations for general-purpose AI models. Confirm role, jurisdiction, and applicable dates. |
| [OWASP Top 10 for LLM Applications](https://genai.owasp.org/llm-top-10/) | Threat modeling and defensive evaluation requirements for LLM applications. |
