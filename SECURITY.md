# Security and compliance

Owner: Kyree Sullivan. This repo is public and must stay safe to publish
at every commit.

## Data classification

- **Lab data only.** Public/sample datasets and generated data used to
  test data-engineering patterns. No client or employer data.
- **No PII.** No real person's records, contact details, or identifiers.
- **FERPA / HIPAA:** no education records and no protected health
  information are collected, stored, or derived here. Regulated data
  never belongs in this repo; it requires a separate private compliant
  environment and written approval (and a BAA for health data) first.

## Secrets

No secrets in git, ever. Runtime secrets come from environment variables
or `.env` (gitignored); examples carry placeholders only. A committed
secret is rotated first, then removed, then purged from history.

## Handling rules

- Verify suite includes a Bandit security scan; keep it green.
- Every change lands by pull request with tests and lint green.
- Dependencies pinned in `uv.lock`; review Dependabot alerts.
