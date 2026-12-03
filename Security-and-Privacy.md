# Security and Privacy

> This describes the design of an academic prototype. It is not a compliance or certification claim.

## Record ownership
Every patient query is filtered by the signed-in patient's profile. Someone else's row is reported as not found.

## Sharing
- 256-bit random token, shown once; only its SHA-256 hash is stored.
- The token travels in the URL fragment, which is not sent to the server as part of the address.
- A frozen, read-only copy of what the patient approved.
- Expiry and instant revoke; expired or revoked links answer `410`, and the copy is erased a day later.
- Public endpoints are rate limited and marked `no-store`, `no-referrer`, `noindex`.

## Accounts
- Single-use, expiring email links; only their hashes are stored.
- The answer is the same whether or not an email has an account.
- A password reset signs out other devices.
- Sign-in attempts are limited per address and per email.

## AI boundaries
- Off unless configured; the patient must switch it on, and confirm each file before it is read.
- The assistant cannot write to the record.
- Emergency wording and requests for diagnosis or treatment get fixed answers before any model is called.
- The model sees record lines under aliases; citations outside that list are dropped.

> **The emergency and refusal wording has not been clinically reviewed.**

## Audit and storage
- The audit log holds ids and kinds, not health content.
- The service worker never caches API responses.
- Files are kept outside the web root and served only through authorised routes.

## Reporting a problem
Please do not post vulnerabilities or personal data in a public issue. See [SECURITY.md](https://github.com/haniyousrii18/MARJEA/blob/main/SECURITY.md).
