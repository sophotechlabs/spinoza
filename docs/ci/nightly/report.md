# Nightly 2026-12-21 — green

Commit `a1a5aedbd420`, triggered by schedule. [Run](https://github.com/sophotechlabs/spinoza/actions/runs/50770761369)

| | this run | |
|---|---|---|
| jobs | 95 | 0 failed |
| job-minutes | 750.5 (+12.9) | |
| e2e coverage | 64.3% (+17.2) | |
| mutation score | 100% (no change) | 7823 killed, 0 lived |
| flaky | 1 (+1) | passed only on retry |
| uncovered mutants | 341 (no change) | records across reported build variants |

Mutation score is killed / (killed + lived). Uncovered mutants are excluded from that score; some are uninstrumented constant expressions.

## Separate system coverage

These suites retain their own Go statement denominators. The browser E2E coverage above is unchanged by these profiles.

| suite | covered / total statements | coverage |
|---|---|---|
| cluster-mode-auth | 4926 / 21387 | 23% |
| cluster-mode-chromium | 3861 / 21387 | 18.1% |
| cluster-mode-firefox | 3863 / 21387 | 18.1% |
| cluster-mode-webkit | 3871 / 21387 | 18.1% |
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
| at 200% browser zoom › the whole workspace stays reachable by scrolling | specs-full/viewport.spec.ts:89 | webkit | 2 |

## Jobs

| job | result | minutes |
|---|---|---|
| cluster-mode-release | success | 3.3 |
| e2e / checks-issues-worklist / chromium | success | 7.3 |
| e2e / checks-issues-worklist / firefox | success | 7.5 |
| e2e / checks-issues-worklist / webkit | success | 7.7 |
| e2e / cluster mode / chromium | success | 6.3 |
| e2e / cluster mode / firefox | success | 6.5 |
| e2e / cluster mode / webkit | success | 5.8 |
| e2e / cluster-mode-auth | success | 11.2 |
| e2e / distribution-desktop-install | success | 0.2 |
| e2e / e2e-coverage | success | 0.3 |
| e2e / foundation-security / chromium | success | 3.9 |
| e2e / foundation-security / firefox | success | 3.5 |
| e2e / foundation-security / webkit | success | 3.8 |
| e2e / gitops / chromium | success | 8.1 |
| e2e / gitops / firefox | success | 8.6 |
| e2e / gitops / webkit | success | 8.2 |
| e2e / helm / chromium | success | 4.5 |
| e2e / helm / firefox | success | 4.2 |
| e2e / helm / webkit | success | 4.1 |
| e2e / inspect-compare-rbac-topology / chromium | success | 7.2 |
| e2e / inspect-compare-rbac-topology / firefox | success | 9.8 |
| e2e / inspect-compare-rbac-topology / webkit | success | 8.7 |
| e2e / mcp-cli | success | 3.5 |
| e2e / multicluster-fleet / chromium | success | 7 |
| e2e / multicluster-fleet / firefox | success | 8.5 |
| e2e / multicluster-fleet / webkit | success | 9 |
| e2e / mutations-protection-history / chromium | success | 4.3 |
| e2e / mutations-protection-history / firefox | success | 4.9 |
| e2e / mutations-protection-history / webkit | success | 5.1 |
| e2e / navigation-interaction / chromium | success | 9.9 |
| e2e / navigation-interaction / firefox | success | 10.6 |
| e2e / navigation-interaction / webkit | success | 10.7 |
| e2e / observability-traffic / chromium | success | 3.2 |
| e2e / observability-traffic / firefox | success | 3.9 |
| e2e / observability-traffic / webkit | success | 3.6 |
| e2e / outage / chromium | success | 3.5 |
| e2e / outage / firefox | success | 3.3 |
| e2e / outage / webkit | success | 3.7 |
| e2e / resilience-capacity-soak / chromium | success | 7 |
| e2e / resilience-capacity-soak / firefox | success | 7.8 |
| e2e / resilience-capacity-soak / webkit | success | 6.8 |
| e2e / resources-live-tables / chromium | success | 8.1 |
| e2e / resources-live-tables / firefox | success | 7.3 |
| e2e / resources-live-tables / webkit | success | 7.6 |
| e2e / select | success | 0.1 |
| e2e / streams-terminals-forwards / chromium | success | 4.9 |
| e2e / streams-terminals-forwards / firefox | success | 5.3 |
| e2e / streams-terminals-forwards / webkit | success | 5.5 |
| e2e / suite-contract | success | 0.3 |
| e2e / visual-accessibility / chromium | success | 11.5 |
| e2e / visual-accessibility / firefox | success | 12.2 |
| e2e / visual-accessibility / webkit | success | 13.6 |
| fuzz / fuzz (., FuzzServingCheckPublicURL) | success | 11.6 |
| fuzz / fuzz (./internal/access, FuzzDecisionAggregation) | success | 11.6 |
| fuzz / fuzz (./internal/auth, FuzzRoleAuthorization) | success | 10.3 |
| fuzz / fuzz (./internal/charts, FuzzChartIndex) | success | 10.3 |
| fuzz / fuzz (./internal/charts, FuzzFetchableRepositoryURL) | success | 10.3 |
| fuzz / fuzz (./internal/checks, FuzzParseRules) | success | 11.3 |
| fuzz / fuzz (./internal/issues, FuzzCursor) | success | 10.4 |
| fuzz / fuzz (./internal/mcp, FuzzProtocol) | success | 11.7 |
| fuzz / fuzz (./internal/mcp, FuzzStdioFraming) | success | 11.2 |
| fuzz / fuzz (./internal/store, FuzzHistoryLimit) | success | 10.6 |
| fuzz / fuzz (./internal/store, FuzzTimelineCellsRoundTrip) | success | 10.7 |
| install / alpine, busybox wget | success | 0.3 |
| install / alpine, curl on musl | success | 0.2 |
| install / debian, curl on glibc | success | 0.4 |
| install / debian, no downloader | success | 0.3 |
| install / macos, binary and app | success | 0.3 |
| install / windows amd64, binary and PATH | success | 0.6 |
| install / windows arm64, binary and PATH | success | 1.1 |
| mutation / mutation (checks-a-e) | success | 11.3 |
| mutation / mutation (checks-f-j) | success | 13.9 |
| mutation / mutation (checks-k-o) | success | 8.3 |
| mutation / mutation (checks-p-r) | success | 10.2 |
| mutation / mutation (checks-s-t) | success | 10.3 |
| mutation / mutation (checks-u-z) | success | 5.6 |
| mutation / mutation (cmd) | success | 1.1 |
| mutation / mutation (internal-a-d) | success | 13.7 |
| mutation / mutation (internal-e-l) | success | 39.6 |
| mutation / mutation (internal-m-r) | success | 17.3 |
| mutation / mutation (internal-s-z) | success | 9.3 |
| mutation / mutation (resources-a-f) | success | 3.9 |
| mutation / mutation (resources-g-l) | success | 0.8 |
| mutation / mutation (resources-m-r) | success | 10.5 |
| mutation / mutation (resources-s-z) | success | 4.7 |
| mutation / mutation (root-default) | success | 5.7 |
| mutation / mutation (root-desktop) | success | 4.8 |
| mutation / mutation (server-a-c) | success | 23.7 |
| mutation / mutation (server-d-e) | success | 6.3 |
| mutation / mutation (server-f) | success | 23.4 |
| mutation / mutation (server-g-l) | success | 25.2 |
| mutation / mutation (server-m-r) | success | 10.7 |
| mutation / mutation (server-s-z) | success | 36.9 |
| mutation / mutation-total | success | 0.1 |
| repeat | success | 6.6 |
