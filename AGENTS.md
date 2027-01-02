# AGENTS.md

Home Assistant custom integration for the Schneider EVlink Home Smart Wallbox, through the Wiser Home cloud service. Domain terms live in [GLOSSARY.md](GLOSSARY.md): use them in code, tests and docs.

## Public wording

Everything committed, and every issue, pull request or release note, is public. Present the integration as an unofficial client of the Wiser Home cloud service that acts for the user's own account, as the Wiser Home app does. Call it a cloud service, not an API, and describe what the integration does rather than how the service works. Claim no affiliation with Schneider Electric.

## Secrets and personal data

- The static app credential in `custom_components/evlink_home/api.py` stays a constant there, with no comment on its origin. Keep it out of logs, diagnostics, docs and chat.
- Fixtures, snapshots and examples carry placeholders (`REDACTED_*`, `123456`, `user@example.com`, all-zero UUIDs) in place of real ids, serials, tokens, emails or names.

## Tests

Tests in `tests/` run against recorded cloud answers in `tests/fixtures/` and stay offline. `tests_integration/` holds read-only checks against the real cloud, run weekly by CI; keep them read-only. A Start or Stop sent to a real Wallbox needs its owner's go each time.

Recorded answers cannot see a change on the cloud side, so before a release, smoke-test in a real Home Assistant with a real account: `docker compose up -d` serves one on `127.0.0.1:8123` with the integration mounted from `custom_components/`. The release is ready when the coordinator logs `success: True` with no `ERROR` or traceback, and every `evlink_home` entity holds a value rather than `unavailable` or `unknown`. The next scheduled start and end are the exception: the cloud sends none while a charge runs inside the schedule.

## Releases

- A commit is breaking (`!`) only when it breaks an existing installation: an entity or `unique_id` removed or renamed, the domain changed, or a configuration step changed. release-drafter turns it into a major version.
- The `Auto release` workflow runs every Monday. A draft that changes `custom_components/` with fixes only ships as a pre-release; changes elsewhere (tests, CI, dev dependencies) never ship, since users would get the same zip. A draft with a `feat` or breaking change stays a manual publish. Run the workflow by hand, dry run unchecked, for an urgent fix.
- An automatic pre-release becomes latest after a week, unless an open issue was created or updated since its publication: it then waits for that issue to be closed. For a fix a user reported, point them to the pre-release on their issue and keep it open until they confirm it on their Wallbox. HACS and the Marketplace offer pre-releases only to users who opt in.

## Maintenance

Renovate maintains the repository on its own, so every change stays valid for months without a human:

- Derive versions from a declared source. CI runs on the Python series of the `requires-python` floor, which follows Home Assistant's.
- For a problem owned upstream (a Home Assistant pin, a broken release), fix the cause or wait for the upstream fix. A pin or override that someone must remember to remove is rot.
- The `Audit` workflow runs `pip-audit` daily, outside pull requests so that it never holds dependency updates. An advisory on a version Home Assistant pins may be listed in its `KNOWN` ids; the run fails once a listed one is no longer reported.

## Checks

A ruleset protects `main`: changes land through a squash-merged pull request once `Test`, `Validate`, `HACS` and CodeQL pass, so the pull request title becomes the commit subject and drives release-drafter.

`uv run pre-commit install` once, then `uv run pre-commit run --all-files` runs the local checks: ruff, mypy strict, pytest with coverage, zizmor and gitleaks. CI adds hassfest and the HACS validation.

When behaviour changes, keep `quality_scale.yaml` and the README true to the code.
