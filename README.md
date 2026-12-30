# Claims processing platform | API-first product case

**One squad. One sprint. Which problem deserves funding first?**

A partner retries after losing the response to a claim registration. Meanwhile, customers call operations because they cannot see what happens next. Both problems consume staff time. The first also carries a risk of duplicate records.

[Try the decision simulator](https://441rahul.github.io/claims-api-portfolio/decision.html) · [Product brief](PRD.md) · [OpenAPI contract](openapi-claims.yaml) · [Swagger UI source](index.html)

For offline use, download [decision.html](decision.html) and open it in a browser. No build, account or data upload is required.

## My decision

Pilot retry protection first. At the illustrative baseline it frees 80 more staff hours per month than better status updates. If status calls rise above 24 per 100 claims while duplicates stay at two per 100, I would switch the pilot. Any credible risk of an incorrect payout requires immediate containment regardless of capacity.

| Scenario per 20,000 claims | Duplicate records | Status calls | Retry hours saved | Status hours saved |
|---|---:|---:|---:|---:|
| Base case | 400 | 2,400 | 160 | 80 |
| Partner outage | 1,200 | 2,400 | 480 | 80 |
| Call surge | 400 | 7,200 | 160 | 240 |

All figures are synthetic. The model assumes equal implementation effort, 80% prevention at 30 minutes per duplicate and 40% avoidance at 5 minutes per call. These estimates measure capacity. Actual savings depend on redeployment, support costs and adoption.

## What I would ship and measure

1. **Baseline** — Tag retries and status calls by partner for four weeks. Check whether both categories count the same work.
2. **Pilot** — Start with one partner. Propose a partner-scoped idempotency key for `POST /claims`. Replay a lost response and verify that the original claim ID returns. Reject changed payloads under a reused key. This is a proposed extension to the current contract.
3. **Stop condition** — Pause if a distinct claim is suppressed. Reconcile affected submissions before resuming.
4. **Scale decision** — Compare duplicate records per 100 original claims, staff minutes and support calls against a similar partner. Recalculate hours saved per engineering week before expanding.

**Interview prompt** — If retry protection takes three sprints and status updates take one, which wins on monthly capacity per sprint invested? At baseline, status updates lead 80 to roughly 53 hours. The safety condition still applies.
