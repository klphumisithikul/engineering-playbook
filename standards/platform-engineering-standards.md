# Platform Engineering, DevEx & FinOps

Make the safest, fastest way to ship the easiest path for teams to take. Treat the internal platform as a product, measure friction as well as delivery, and make cloud cost visible before it becomes a surprise.

## Platform Engineering & Internal Developer Platforms

| Practice | How to apply it |
|---|---|
| Golden paths (paved roads) | Start with a supported path for a common workload, from scaffold to deploy and operate. Provide secure defaults for CI, telemetry, and ownership. Document how to take an alternative path and who maintains it. |
| Self-service scaffolding | Let teams create repos, environments, and deployment pipelines from versioned templates without waiting for a ticket. Make ownership and support, version upgrades, and migration paths explicit. |
| Service catalog | Register each service at creation with its owner, lifecycle, repo, dependencies, and links to its runbook and SLOs. Keep metadata next to code and validate it in CI so the catalog stays current. |
| Team boundaries | Follow [Team Topologies](https://teamtopologies.com/key-concepts): stream-aligned teams own their services; platform teams provide reusable capabilities as a service. Collaborate directly while discovering needs, then document stable self-service interfaces. |

Prioritize recurring friction from service teams, measure time to first successful deployment and support burden, and improve the paved road before making it the default for more teams.

## Engineering Effectiveness & DevEx Metrics

| Lens | What to measure |
|---|---|
| [DORA software delivery metrics](https://dora.dev/guides/dora-metrics/) | Track change lead time, deployment frequency, and failed deployment recovery time, alongside stability signals: change fail rate (share of deployments needing intervention) and deployment rework rate (share of deployments that are unplanned and address production incidents). Compare a service with its own baseline over time. |
| [SPACE](https://queue.acm.org/detail.cfm?id=3454124) | Pair system signals with team feedback on satisfaction and well-being, performance, activity, communication and collaboration, and efficiency and flow. No single measure represents productivity. |
| [DevEx](https://queue.acm.org/detail.cfm?id=3595878) | Ask teams about flow state (uninterrupted focus), feedback loops (CI and review wait times), and cognitive load (how hard it is to learn, deploy, or operate a service). Pair surveys with workflow data to choose an improvement and check whether it helped. |

Use trends to improve systems, not to rank people or teams. Lines of code and individual commit counts reward activity rather than outcomes; do not use them as productivity targets.

## FinOps & Cloud Cost Governance

Use the [FinOps Foundation Framework](https://www.finops.org/framework/) to share accountability across engineering, finance, and product.

- [ ] **Show cost in PRs.** For infrastructure-as-code changes, include the expected monthly cost delta and usage assumptions. Require the budget owner's review for material increases; check the estimate against actual spend after rollout.
- [ ] **Require allocation tags.** Tag provisioned resources with service, team/owner, environment, and cost center. Validate required tags in IaC and enforce them at provisioning where supported; document exceptions and allocate shared costs explicitly.
- [ ] **Right-size and autoscale.** Use observed demand and service objectives to choose capacity, set autoscaling bounds and spending alerts, and remove idle resources. Review savings against reliability and performance to avoid shifting costs elsewhere.
- [ ] **Track unit economics.** Agree on a business unit such as a processed order or an active tenant, then track cost per unit alongside usage, SLOs, and budget variance. Review trends with finance and product and assign an owner to follow up.
