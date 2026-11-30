# Renovate OSV minimum severity reproduction

This fixture pins lodash to a version with both high and moderate OSV findings.
It contains no application code. Do not install or run the dependency.

## Current behavior

Renovate uses all applicable OSV advisories when creating a vulnerability fix.
Remove `osvVulnerabilityMinimumSeverity` from `renovate.json` to reproduce the default behavior with a release that does not support this option.

## Expected behavior

With the proposed change, `"osvVulnerabilityMinimumSeverity": "high"` leaves
[GHSA-35jh-r3h4-6jhm](https://osv.dev/vulnerability/GHSA-35jh-r3h4-6jhm) eligible
for a fix and excludes
[GHSA-29mw-wpgm-hmr9](https://osv.dev/vulnerability/GHSA-29mw-wpgm-hmr9)
from the rules that can trigger the fix.
Setting the threshold to `critical` excludes both.

Run the Renovate CLI from this checkout in lookup mode and compare the
vulnerability package rules in the debug output:

```sh
LOG_LEVEL=debug renovate --platform=local --dry-run=lookup
```

Upstream discussion: <https://github.com/renovatebot/renovate/discussions/37363>.
