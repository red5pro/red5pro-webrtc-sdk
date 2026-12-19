# Contributing

## Branches and pull requests

- `main` is the default and release branch. Changes land through a pull
  request with one approval and passing checks.
- Branch from `main`. Releases use `sdk/<version>`; other maintainer changes
  use `feature/<TICKET>`, e.g. `feature/DEV-1234`.
- Merge with a merge commit. Do not force-push `main`.
- Label emergency fixes `hotfix`. They still need a review and passing checks.
- The bundles, typings and API docs are built in the SDK source repository;
  do not edit them here.

## Commit messages

- Subject: `<TICKET>: <Summary>` for maintainers, e.g.
  `DEV-1234: Fix a typo in the WHIP docs`. External contributors write the
  summary only. Release commits are `sdk: <version>`.
- Imperative mood, capitalized, no trailing period, about 72 characters.
- Add a body after a blank line when the change is not obvious: what changed
  and why, not how.

## Checks

Every pull request to `main` runs these GitHub Actions jobs. All must pass.

| Job | What it runs |
| --- | --- |
| `ci-node` | `npm ci`, `node --check` on both bundles, `npm pack --dry-run` with a check of the published file list, on Node 24 |
| `ci-yaml` | `yamllint` with `.yamllint.yml` |
| `ci-actionlint` | `actionlint` on the workflows |
| `sast-trivy` | `trivy fs` dependency, misconfiguration and secret scan, severity HIGH and CRITICAL, baseline in `.trivyignore.yaml` |
| `sast-gitleaks` | `gitleaks` on the commits of the pull request |

Run them locally before you push:

```bash
npm ci --ignore-scripts && npm pack --dry-run
docker run --rm -v "$PWD:/repo" -w /repo aquasec/trivy:0.77.0 fs --scanners vuln,misconfig,secret --severity HIGH,CRITICAL --ignorefile .trivyignore.yaml .
docker run --rm -v "$PWD:/repo" -w /repo zricethezav/gitleaks:v8.30.1 git --log-opts="origin/main..HEAD" /repo
```

## Content rules

- Never commit secrets: PubNub keys, access tokens, stream tokens or `.env`
  files. Docs and examples use placeholders.
- No internal links, customer names or environment details in code, docs,
  commit messages or pull request text.
