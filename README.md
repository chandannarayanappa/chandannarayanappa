# Chandan Narayanappa

Software engineer in Seattle. I build Java services on AWS. One problem I enjoy solving is how to roll back a migration without losing updates made during the switch.

At Credit Acceptance, I helped move two applications from WebLogic to Tomcat with zero downtime. Deployments went from over 90 minutes to about 35. I also built two-way synchronization between legacy services and PostgreSQL so a rollback could preserve work already in progress.

Previously at Walmart and Philips. I earned my MS in Computer Science at the University of Utah, where I was a teaching assistant for senior capstone and data analysis.

## Backend projects

- **[Relay](https://github.com/chandannarayanappa/chandannarayanappa.github.io/tree/main/projects/relay)** — Compare a store stock export with an online catalog before selling more than you have. I tested an inventory replica by dropping an HTTP acknowledgement. A transactional outbox, expiring worker leases and idempotent writes kept a retry from reversing newer updates.
- **[Triage](https://github.com/chandannarayanappa/chandannarayanappa.github.io/tree/main/projects/triage)** — Turn a CSV export into a queue that puts ambiguous tickets first. An analyst approves every assignment. I trained a ticket classifier that retrieves similar examples and defers uncertain cases. On 12 synthetic challenge tickets it made eight recommendations, six correct, and deferred four.

## Open-source projects

- **[FoodBridge](https://github.com/chandannarayanappa/foodbridge)** uses min-cost max-flow to allocate surplus food. [See why five meals go unmatched](https://chandannarayanappa.github.io/examples/foodbridge.html) even when a pantry has room.
- **[AccessCheck](https://github.com/chandannarayanappa/accesscheck)** scans HTML locally and separates potential accessibility errors from questions that need human review. [Inspect a sample report](https://chandannarayanappa.github.io/examples/accesscheck.html).

Both run locally with Python 3.11+ and include synthetic examples.

## More open-source tools

[ReliefMesh](https://github.com/chandannarayanappa/reliefmesh) for supply gaps · [CivicLens](https://github.com/chandannarayanappa/civiclens) for budget variances · [CarbonWise](https://github.com/chandannarayanappa/carbonwise) for emissions comparisons · [LearnEqual](https://github.com/chandannarayanappa/learnequal) for finding learning resources

[Engineering portfolio →](https://chandannarayanappa.github.io/)
