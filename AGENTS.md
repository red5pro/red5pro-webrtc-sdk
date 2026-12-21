# AGENTS.md

`red5pro-webrtc-sdk`: distribution repository of the Red5 Pro WebRTC (HTML)
SDK, a browser SDK published to npm as `red5pro-webrtc-sdk`. The source lives
in a separate repository; this one holds the built bundles, typings, CSS,
docs and the npm publish workflow. See `README.md` for usage.

## Layout

- `red5pro-sdk.min.js` (UMD, `main`), `red5pro-sdk.esm.min.js` (ES module),
  `index.d.ts`, `red5pro-media.css` — built output, copied here from the SDK
  release. Do not edit by hand; change the source repository and release
  again.
- `docs/`, `articles/`, `assets/`, `README.md`, `CHANGES.md`,
  `MIGRATION_GUIDE.md` — documentation that ships with the release (and in
  the npm package).
- `.github/workflows/publish-on-tag.yml` — runs `npm ci` and publishes to npm
  on any pushed tag; the dist-tag comes from the prerelease part of the tag
  (`16.0.0` -> `latest`, `16.1.0-beta.1` -> `beta`).
- `.github/workflows/ci.yml`, `sast.yml` — checks (`ci-node`, `ci-yaml`,
  `ci-actionlint`, `sast-trivy`, `sast-gitleaks`)
- `.npmignore` — keeps repository tooling out of the package
- `package-lock.json` — committed because the publish workflow runs `npm ci`;
  the package has no dependencies.

## Commands

```bash
npm ci --ignore-scripts
node --check red5pro-sdk.min.js
node --input-type=module --check < red5pro-sdk.esm.min.js
npm pack --dry-run    # check what gets published
```

The bundles target browsers; there are no unit tests here.

## Branches and releases

- `main` is the release branch. Releases come from a `sdk/<version>` branch
  with the new bundles and docs, merged into `main` through a PR, then tagged
  `<version>`, which triggers the npm publish workflow.
- Other changes: branch from `main` (`feature/<TICKET>`) and open a PR back
  into it.

## Commit & Pull Request Guidelines

- Commit messages and PR titles start with the ticket key, then a short
  imperative summary: `DEV-123: Add …`. Do not put the key at the end or in
  brackets, and do not use `fix:`/`feat:` prefixes. Release commits keep the
  `sdk: <version>` form.
- Keep commits focused on one logical change.
- Do not stage generated output that is not part of the package:
  `node_modules/`, `*.tgz` from `npm pack`, `pack.json`, logs.
- PR descriptions use the sections of `.github/pull_request_template.md`
  (Summary, Testing, Checks). The repository is public: no internal links,
  customer names or environment details in code, docs or PR text.

## Security

- Never commit secrets: PubNub publish/subscribe keys, access tokens, JWTs,
  stream tokens, host names of real customer deployments, `.env` files. Docs
  and examples use placeholders.
- `sast-gitleaks` scans every PR; a finding blocks the merge. If a secret was
  committed, tell the team so it is rotated — removing it in a later commit
  does not remove it from history.
- `sast-trivy` baselines live in `.trivyignore.yaml`; every entry needs a
  `statement` explaining why it is accepted.
