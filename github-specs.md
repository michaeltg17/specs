# GitHub repository specs

Scope: the `.github/**` of a repository — the workflow files themselves. A CI gate proves the product; nothing in
that gate proves the YAML the product runs on, so this is a separate audit with its own rules.

The measurements below were taken on 2026-12-25 in `keepassxc-mcp`, which has run this setup since issues #80
(pinning every `uses:`) and #81 (auditing the YAML as code scanning).

## 1. Audit `.github/**` with zizmor, reported as code scanning (required)

Any repository that has a `.github/**` has one workflow whose only job runs
`zizmorcore/zizmor-action` over `.github` and uploads SARIF. It is deliberately **not** a required check.

The reason it exists is that a gate only proves the part of the YAML it executes. In a typical repository about
half of the workflow content never runs against a PR: release and packaging jobs are `if: github.ref ==
'refs/heads/main'`, a prerelease workflow runs on `workflow_dispatch`, an advisory leg runs on a schedule. The
one failure mode the gate does catch is the loud one — a workflow file that does not parse produces **no
check-runs at all**, so the required checks never report and the PR cannot merge. Everything else stays
invisible until a run that ships binaries finds it: a wrong `${{ }}` context, a `with:` input that no longer
matches the composite action's `action.yml`, permissions wider than the job needs, an expression expanded into
shell, a credential `checkout` leaves on disk. zizmor is a static audit of exactly those classes, and it also
audits the Dependabot config.

Template — the minimum that actually works:

```yaml
name: Workflow lint

on:
  pull_request:
    paths: ['.github/**']
  push:
    branches: [main]
    paths: ['.github/**']
  workflow_dispatch:

concurrency:
  group: workflow-lint-${{ github.ref }}
  cancel-in-progress: true

# Nothing in the ruleset requires this job, and it must never hold a merge hostage.
permissions: {}

jobs:
  workflow-lint:
    runs-on: ubuntu-latest
    permissions:
      contents: read          # the checkout
      security-events: write  # posts the SARIF to code scanning
    steps:
      - uses: actions/checkout@<pinned-sha> # v7
        with:
          persist-credentials: false
      - uses: zizmorcore/zizmor-action@<pinned-sha> # v0.9.2
        with:
          inputs: .github
```

Four things that are easy to get wrong, each of them checked rather than assumed:

- **Ask for `security-events: write`.** Without it the SARIF has nowhere to go and the job still reports green:
  the workflow exists, runs, and does nothing. A green check that proves nothing is worse than no check, because
  it stops people looking.
- **Pin every `uses:` to a commit SHA.** Pinning the action also pins the zizmor build inside it, so a
  `version: latest` input is not a moving part — and that interior pinning is why zizmor's own
  `unpinned-tools` audit does not flag the action.
- **Do not name the job after a pattern your required checks match.** In `keepassxc-mcp` both the main ruleset
  and the prerelease gate match check-runs named `test*`, so a lint job called `test…` would silently join a
  merge decision it has no business making. SARIF sidesteps the naming question entirely.
- **A finding is closed by the next clean upload**, because the alerts live under code scanning category
  `zizmor`. No issue or board card is filed for them: a human reads the alert on the diff and decides. That is
  a deliberate choice, not an omission — the alternative is a stream of noise about opinions.

### What "not a gate" means, in the API

Read it from the ruleset, do not trust the workflow's comment: `GET /repos/{owner}/{repo}/rulesets` **omits the
`rules` array**, so the required checks have to be read from `GET /repos/{owner}/{repo}/rulesets/{id}` →
`rules[].parameters.required_status_checks`. Measured for `keepassxc-mcp`: the `main` ruleset requires exactly
`test (windows-latest)` and `test (ubuntu-latest)`; the `dev` ruleset has only `deletion` and `creation`.

Related trap: `gh pr checks` lists a line named `zizmor` with a `/runs/…` URL and a two-second duration. That is
not a second job — querying it shows `app: github-advanced-security`, i.e. it is the code-scanning analysis
created when the SARIF is uploaded. It cannot be required and does not gate the merge.

### What the path filter really does

`paths:` on a `pull_request` event is evaluated against the **whole pull request diff**, not against the commit
that was just pushed. Observed directly: a commit touching only two markdown files triggered the lint anyway,
because the open PR's cumulative diff contained 7 files under `.github/**`. Consequences, both accepted:

- while such a PR is open, every push to its branch re-runs the audit (~15 s), and
- the filter is still correct — it stops the audit running for branches and PRs that never touch `.github/**`.

Do not "fix" the re-run by deleting the filter, and keep the `push:` trigger on the default branch only.
