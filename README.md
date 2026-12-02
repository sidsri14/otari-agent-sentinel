# Otari Agent Sentinel

An independent, AI-assisted TypeScript prototype for exploring request routing,
local budget reservations and provider failover. The default demonstration uses
simulated completions. It is not a production deployment case study or a
verified Mozilla/Otari integration.

[CI runs](https://github.com/sidsri14/otari-agent-sentinel/actions) |
[Source](https://github.com/sidsri14/otari-agent-sentinel) |
[Package metadata](package.json)

## What the code implements

| Module | Implemented behavior | Scope |
|---|---|---|
| `complexity-classifier.ts` | Chooses a tier from keywords, code markers and prompt length | Heuristic rules; the returned confidence is not a calibrated accuracy measurement |
| `budget-governor.ts` | Estimates a request cost, reserves against a local quota, then reconciles or releases the reservation | Synchronous operations on JavaScript Maps in one instance; no distributed or durable quota store |
| `circuit-breaker-router.ts` | Chooses candidates using configured prices and latency fields, records failures and applies a cooldown | Local routing state; every candidate can still fail |
| `otari-client.ts` | Generates a mock response or sends an OpenAI-shaped request to a configured base URL | Live compatibility and billing behavior require separate verification |
| `agent-sentinel.ts` | Connects classification, per-attempt reservation, calls, reconciliation and error handling | Prototype orchestration, not a provider-enforced spending cap |

## Mock behavior and measurement boundaries

`OtariClient` enables mock mode when no API key is supplied, or when
`NODE_ENV=test`. The mock waits for an artificial delay and derives token counts
from text length. It does not run model inference or create a provider invoice. Canned response
text mentioning audit findings, verification or inference timings is a fixture,
not an actual security analysis or measurement.

The router's initial model prices and latency values are configured constants.
The governor compares calculated costs with a fixed hypothetical frontier
baseline. These are demonstration calculations, not current provider quotations,
measured savings, inference benchmarks or customer outcomes.

Earlier README cost-reduction, latency, zero-downtime and budget-safety claims
were not supported by live measurements and have been removed. Do not use old
figures from this repository as production evidence.

## Limits that matter

- Quotas and reservations live in memory. Separate instances do not coordinate,
  and a restart loses that state. This is not distributed atomic reservation.
- Token estimates and price settings can be wrong or stale. Reconciliation trusts
  returned usage; it does not reconcile an external billing ledger.
- Releasing a reservation on an error only changes local accounting. A provider
  can have charged for a failed or ambiguous request; that needs its own policy.
- Failover may use a different model with different cost, output and privacy
  properties. When the candidate chain fails, the caller receives an error.
- The classifier does not establish task quality, and the mock suite does not
  establish live endpoint compatibility, throughput, availability or billing
  accuracy. No real gateway integration or endorsement is claimed.
- Deployment, persistence, concurrency controls, provider-side limits and
  security review need separate work before a live system relies on it.

## Local verification

Use the repository's Node.js/npm setup. The following PowerShell commands force
mock mode for testing:

```powershell
npm ci
$env:NODE_ENV = 'test'
npm test
npm run typecheck
```

For a POSIX shell, use `NODE_ENV=test npm test` for the test command. The tests
exercise classification, local quota handling, failure routing and the task
lifecycle. Passing them does not turn the simulated outputs into live results.

The optional client network path uses `OTARI_BASE_URL` and `OTARI_API_KEY`.
Review the code and provider terms before configuring live access; do not put
credentials in a repository or demonstration.

## Project files

- `src/types.ts`: request, response, model, quota and telemetry types.
- `src/complexity-classifier.ts`: heuristic tier selection.
- `src/budget-governor.ts`: local reservation and reconciliation.
- `src/circuit-breaker-router.ts`: candidate selection and local health state.
- `src/otari-client.ts`: mock completion and optional HTTP client.
- `src/agent-sentinel.ts`: task lifecycle orchestration.
- `src/index.ts` and `src/server.ts`: CLI demonstration and web visualizer.
- `test/`: the automated test suite.

## Related project note

[Budget reservations and failover: prototype boundaries](https://sidsri14.github.io/articles/autonomous-multi-agent-governance-budget-guardrails.html)
explains the local lifecycle and its limits. All work described here is
independent and AI-assisted; it is not claimed employment or client delivery.

## Paid services (fixed scope)

Bounded software services via no-signup Contra checkout: multi-repo CI reliability sprint (up to 5 repos, USD5,000 for one agreed milestone), checkout-link consistency gate (USD100), token-2022 CI/fee-math repair (USD150), BullMQ token-budget retrofit (USD300), one bounded OSS issue plus regression PR (USD75), and web3 starter CI harness (USD150).

All offers: https://sidsri14.github.io/implementation-packages.html | Request work (no signup): https://sidsri14.github.io/request-work.html

Proof: 25 merged upstream PRs / 30 total merged GitHub PRs; 201 passing tests across 15 owned repos. Independent AI-assisted work based in Lucknow, India. Advertised offers only, not received income; scope and written terms are agreed before any work starts.