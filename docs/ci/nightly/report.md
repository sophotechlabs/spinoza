# Nightly 2026-12-19 — green

Commit `a1a5aedbd420`, triggered by schedule. [Run](https://github.com/sophotechlabs/spinoza/actions/runs/50465267502)

| | this run | |
|---|---|---|
| jobs | 95 | 0 failed |
| job-minutes | 716.2 (-21.4) | |
| e2e coverage | 64.4% (+17.3) | |
| mutation score | 100% (no change) | 7823 killed, 0 lived |
| flaky | 2 (+2) | passed only on retry |
| uncovered mutants | 341 (no change) | records across reported build variants |

Mutation score is killed / (killed + lived). Uncovered mutants are excluded from that score; some are uninstrumented constant expressions.

## Separate system coverage

These suites retain their own Go statement denominators. The browser E2E coverage above is unchanged by these profiles.

| suite | covered / total statements | coverage |
|---|---|---|
| cluster-mode-auth | 4926 / 21387 | 23% |
| cluster-mode-chromium | 3864 / 21387 | 18.1% |
| cluster-mode-firefox | 3860 / 21387 | 18% |
| cluster-mode-webkit | 3868 / 21387 | 18.1% |
| mcp-cli | 794 / 21581 | 3.7% |

## Fixed since the last run

- e2e / checks-issues-worklist / webkit
- e2e / foundation-security / webkit
- e2e / gitops / chromium
- e2e / gitops / firefox
- e2e / gitops / webkit
- e2e / helm / webkit
- e2e / inspect-compare-rbac-topology / chromium
- e2e / inspect-compare-rbac-topology / firefox
- e2e / inspect-compare-rbac-topology / webkit
- e2e / multicluster-fleet / chromium
- e2e / multicluster-fleet / firefox
- e2e / multicluster-fleet / webkit
- e2e / mutations-protection-history / webkit
- e2e / navigation-interaction / chromium
- e2e / navigation-interaction / firefox
- e2e / navigation-interaction / webkit
- e2e / observability-traffic / webkit
- e2e / outage / webkit
- e2e / resilience-capacity-soak / chromium
- e2e / resilience-capacity-soak / firefox
- e2e / resilience-capacity-soak / webkit
- e2e / resources-live-tables / chromium
- e2e / resources-live-tables / firefox
- e2e / resources-live-tables / webkit
- e2e / streams-terminals-forwards / chromium
- e2e / streams-terminals-forwards / firefox
- e2e / streams-terminals-forwards / webkit
- e2e / visual-accessibility / chromium
- e2e / visual-accessibility / firefox
- e2e / visual-accessibility / webkit
- install / windows arm64, binary and PATH

## Flaky

| test | file | project | attempts |
|---|---|---|---|
| a readable workload still keeps mutation controls disabled for a limited user | specs/access.spec.ts:78 | firefox | 2 |
| the overview pod phases match the objects Kubernetes is serving | specs/navigation.spec.ts:83 | chromium | 2 |

## Jobs

| job | result | minutes |
|---|---|---|
| cluster-mode-release | success | 3.5 |
| e2e / checks-issues-worklist / chromium | success | 7.1 |
| e2e / checks-issues-worklist / firefox | success | 7.2 |
| e2e / checks-issues-worklist / webkit | success | 7.9 |
| e2e / cluster mode / chromium | success | 6.7 |
| e2e / cluster mode / firefox | success | 6.4 |
| e2e / cluster mode / webkit | success | 6.6 |
| e2e / cluster-mode-auth | success | 9.4 |
| e2e / distribution-desktop-install | success | 0.1 |
| e2e / e2e-coverage | success | 0.3 |
| e2e / foundation-security / chromium | success | 3 |
| e2e / foundation-security / firefox | success | 3.6 |
| e2e / foundation-security / webkit | success | 3.3 |
| e2e / gitops / chromium | success | 8.9 |
| e2e / gitops / firefox | success | 8.5 |
| e2e / gitops / webkit | success | 8.7 |
| e2e / helm / chromium | success | 3.9 |
| e2e / helm / firefox | success | 4.3 |
| e2e / helm / webkit | success | 4 |
| e2e / inspect-compare-rbac-topology / chromium | success | 6.8 |
| e2e / inspect-compare-rbac-topology / firefox | success | 8.4 |
| e2e / inspect-compare-rbac-topology / webkit | success | 8.5 |
| e2e / mcp-cli | success | 3.7 |
| e2e / multicluster-fleet / chromium | success | 7.3 |
| e2e / multicluster-fleet / firefox | success | 7.8 |
| e2e / multicluster-fleet / webkit | success | 8 |
| e2e / mutations-protection-history / chromium | success | 4.2 |
| e2e / mutations-protection-history / firefox | success | 4.4 |
| e2e / mutations-protection-history / webkit | success | 4.3 |
| e2e / navigation-interaction / chromium | success | 9.7 |
| e2e / navigation-interaction / firefox | success | 9.8 |
| e2e / navigation-interaction / webkit | success | 10.3 |
| e2e / observability-traffic / chromium | success | 3.2 |
| e2e / observability-traffic / firefox | success | 3.2 |
| e2e / observability-traffic / webkit | success | 3.4 |
| e2e / outage / chromium | success | 3.4 |
| e2e / outage / firefox | success | 3.2 |
| e2e / outage / webkit | success | 3.6 |
| e2e / resilience-capacity-soak / chromium | success | 6.5 |
| e2e / resilience-capacity-soak / firefox | success | 7.3 |
| e2e / resilience-capacity-soak / webkit | success | 7.4 |
| e2e / resources-live-tables / chromium | success | 7.8 |
| e2e / resources-live-tables / firefox | success | 8.4 |
| e2e / resources-live-tables / webkit | success | 8.6 |
| e2e / select | success | 0.2 |
| e2e / streams-terminals-forwards / chromium | success | 5.1 |
| e2e / streams-terminals-forwards / firefox | success | 4.5 |
| e2e / streams-terminals-forwards / webkit | success | 5.8 |
| e2e / suite-contract | success | 0.4 |
| e2e / visual-accessibility / chromium | success | 10.9 |
| e2e / visual-accessibility / firefox | success | 13.7 |
| e2e / visual-accessibility / webkit | success | 11.3 |
| fuzz / fuzz (., FuzzServingCheckPublicURL) | success | 12.1 |
| fuzz / fuzz (./internal/access, FuzzDecisionAggregation) | success | 11.1 |
| fuzz / fuzz (./internal/auth, FuzzRoleAuthorization) | success | 10.2 |
| fuzz / fuzz (./internal/charts, FuzzChartIndex) | success | 10.3 |
| fuzz / fuzz (./internal/charts, FuzzFetchableRepositoryURL) | success | 10.2 |
| fuzz / fuzz (./internal/checks, FuzzParseRules) | success | 10.9 |
| fuzz / fuzz (./internal/issues, FuzzCursor) | success | 10.5 |
| fuzz / fuzz (./internal/mcp, FuzzProtocol) | success | 11.6 |
| fuzz / fuzz (./internal/mcp, FuzzStdioFraming) | success | 11.2 |
| fuzz / fuzz (./internal/store, FuzzHistoryLimit) | success | 10.7 |
| fuzz / fuzz (./internal/store, FuzzTimelineCellsRoundTrip) | success | 10.7 |
| install / alpine, busybox wget | success | 0.3 |
| install / alpine, curl on musl | success | 0.2 |
| install / debian, curl on glibc | success | 0.4 |
| install / debian, no downloader | success | 0.2 |
| install / macos, binary and app | success | 0.3 |
| install / windows amd64, binary and PATH | success | 0.7 |
| install / windows arm64, binary and PATH | success | 0.9 |
| mutation / mutation (checks-a-e) | success | 13.9 |
| mutation / mutation (checks-f-j) | success | 12.4 |
| mutation / mutation (checks-k-o) | success | 10.1 |
| mutation / mutation (checks-p-r) | success | 14.6 |
| mutation / mutation (checks-s-t) | success | 7.3 |
| mutation / mutation (checks-u-z) | success | 4.3 |
| mutation / mutation (cmd) | success | 0.9 |
| mutation / mutation (internal-a-d) | success | 15.3 |
| mutation / mutation (internal-e-l) | success | 34.3 |
| mutation / mutation (internal-m-r) | success | 14.4 |
| mutation / mutation (internal-s-z) | success | 9.1 |
| mutation / mutation (resources-a-f) | success | 3.9 |
| mutation / mutation (resources-g-l) | success | 0.7 |
| mutation / mutation (resources-m-r) | success | 10.4 |
| mutation / mutation (resources-s-z) | success | 3.5 |
| mutation / mutation (root-default) | success | 4.2 |
| mutation / mutation (root-desktop) | success | 6.5 |
| mutation / mutation (server-a-c) | success | 22.7 |
| mutation / mutation (server-d-e) | success | 5.4 |
| mutation / mutation (server-f) | success | 16.4 |
| mutation / mutation (server-g-l) | success | 21 |
| mutation / mutation (server-m-r) | success | 8.7 |
| mutation / mutation (server-s-z) | success | 32.3 |
| mutation / mutation-total | success | 0.2 |
| repeat | success | 6.7 |
