# io.meimberg.ci-actions

Shared GitHub Actions for the meimberg.io app repositories. One place for CI
logic that would otherwise be copied into ~20 repositories.

Today this repository holds the **DefectDojo reporting** for the CI-side security
scanners (ANS-47): the scanners that run in the app repos' CI (gitleaks, the
dependency audits, CodeQL) upload their findings into the central DefectDojo at
`dojo.meimberg.io`, so they land in the same aggregator as the Trivy image scans
(which `io.meimberg.ansible` → `roles/vuln_scan` already feeds).

This repository is **public on purpose**: it carries no secrets, and a public
action can be used from the `meimberg-io` user account's repositories and from
the `Agentic-Organisations-Collective` org without any org-level action-sharing
setting. The DefectDojo token is never here — each calling repository passes it
as the `DEFECTDOJO_API_TOKEN` secret.

## Actions

### `defectdojo-import`

Uploads one scan report to DefectDojo via `POST /api/v2/reimport-scan/` with
`auto_create_context=true` (deduplicates against the previous run and closes
findings a new scan no longer reports). Best-effort: it uploads only from the
repository's **default branch**, skips silently when the token or report is
missing, and never fails the build on a DefectDojo problem.

```yaml
- uses: meimberg-io/io.meimberg.ci-actions/.github/actions/defectdojo-import@v1
  env:
    DEFECTDOJO_TOKEN: ${{ secrets.DEFECTDOJO_API_TOKEN }}
  with:
    scan-type: Gitleaks Scan   # a DefectDojo parser name
    report: gitleaks-report.json
```

Inputs: `scan-type` (required), `report` (required), `product-type`
(default `Application Code`), `product-suffix` (to keep sibling reports of one
scan type apart), `defectdojo-url`, `minimum-severity`.

### `dependency-audit`

Runs `npm audit` / `pnpm audit` / `yarn audit` over every application lockfile
(excluding `node_modules/` and the colony tooling under `.leafcutter/`) and
uploads each report. Handles monorepos with several lockfiles and the npm/pnpm
split in one place, so every app repo's `security.yml` stays identical.

```yaml
- uses: meimberg-io/io.meimberg.ci-actions/.github/actions/dependency-audit@v1
  env:
    DEFECTDOJO_TOKEN: ${{ secrets.DEFECTDOJO_API_TOKEN }}
```

## Naming in DefectDojo

| | Value |
| --- | --- |
| Product type | `Application Code` (code scans; the image scans use `Container Images`) |
| Product | the repository name (+ a `(subdir)` suffix for a monorepo's extra lockfiles) |
| Engagement | the repository's default branch |
| Scan types | `Gitleaks Scan`, `NPM Audit v7+ Scan`, `pnpm Audit Scan`, `Yarn Audit Scan`, `SARIF` (CodeQL) |

## Using it in an app repository

The canonical caller workflows are in [`templates/`](templates/):

- [`templates/security.yml`](templates/security.yml) → `.github/workflows/security.yml`:
  gitleaks (the secret gate, on every PR and push to the default branch) plus the
  dependency audit on the 1st and the 15th of the month, both reporting to DefectDojo
  from the default branch.
- [`templates/codeql.yml`](templates/codeql.yml) → `.github/workflows/codeql.yml`:
  CodeQL for JavaScript/TypeScript repositories on the 1st and the 15th of the
  month and on demand; SARIF to DefectDojo (not to
  GitHub code scanning, which needs GitHub Advanced Security on private repos).

## Preconditions (owned by Oli)

1. The `DEFECTDOJO_API_TOKEN` secret (the `ci-importer` token) on each calling
   repository. `meimberg-io` is a user account, not an org, so each of its repos
   needs a **repository** secret. The AOC org's plan does not offer org secrets
   to private repositories, so `aoc-website` needs a repository secret as well:

   ```bash
   gh secret set DEFECTDOJO_API_TOKEN --repo meimberg-io/<repo>
   gh secret set DEFECTDOJO_API_TOKEN --repo Agentic-Organisations-Collective/aoc-website
   ```

2. A one-time grant in DefectDojo: the `ci-importer` account must be added as
   an authorized user of the product type (shown as "Organisation") **`Application
   Code`**. This build has no role field there and no role API; the membership is
   the grant. Until then, uploads return HTTP 403, which is logged as a warning
   and does not fail CI.
