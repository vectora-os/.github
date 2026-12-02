# vectora-os/.github

Organization-wide files for [vectora-os](https://github.com/vectora-os):

- `profile/README.md` — the organization profile shown on github.com/vectora-os.
- `CONTRIBUTING.md`, `SECURITY.md`, `CODE_OF_CONDUCT.md`, `SUPPORT.md`, `ISSUE_TEMPLATE/`, `pull_request_template.md` — defaults for every repository that does not have its own.
- `renovate-config.json` — the shared [Renovate](https://docs.renovatebot.com/) preset. A repository extends it with `"extends": ["github>vectora-os/.github:renovate-config"]` in its `renovate.json` and adds only its own rules. Patch and minor updates come as one weekly PR that merges itself once approved and green; majors get their own PR with a checklist; new releases wait 3 days; GitHub Actions are pinned to digests.
- `assets/` — the Vectora logo: `vectora-logo.svg` (full), `vectora-mark.svg` (mark only, for avatars and favicons) and PNG exports.
