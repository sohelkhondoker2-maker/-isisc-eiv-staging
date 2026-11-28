# ISISC AI EIV — Single-Service Prototype v1.6

An isolated, advisory prototype for evidence review. It has **no connection to live ISISC TMS, production Supabase, official scoring, or deployment**.

## Included
- Browser-based multi-file workspace for PDF/image extraction and comparison.
- OCR via included document-intelligence module and Tesseract runtime in Docker.
- Exact SHA-256 duplicate signal and candidate field match/mismatch comparison.
- JSON export, reviewer decision history, SQLite storage, application assignment, and role separation.
- Roles: Admin, Evaluator, Viewer; application-level assignment enforcement in APIs.
- Security hardening additions: security response headers, browser-origin checks on state-changing requests, and in-memory login throttling.
- v1.6 reviewer separation fix: Evaluators can retrieve only their own review decisions, even when assigned to the same application; Admin can inspect all reviewer decisions.
- Request-scoped temporary uploads; originals are not retained by analysis endpoint.
- Single-service Docker deployment configuration.

## Local run
Python 3.10+ and system tools are required: `poppler-utils`, `tesseract-ocr`, `tesseract-ocr-eng`, `tesseract-ocr-ben`.

```bash
pip install -r requirements-web.txt
uvicorn web.app:app --host 127.0.0.1 --port 8000
```
Open `http://127.0.0.1:8000`.

## Tests
```bash
pytest -q
```

## Single-service deployment
Docker is the recommended packaging path for this prototype so the web UI, API, PDF utilities, and OCR runtime remain in one service. See `DEPLOYMENT_SINGLE_HOST.md` and `render.yaml`.

## Authentication configuration
Set strong, unique values for `EIV_SESSION_SECRET` and `EIV_REVIEWER_PASSWORD`. Set `EIV_REVIEWER_USERNAME` for the bootstrap admin username. In deployment, configure `EIV_ALLOWED_ORIGINS` with the exact public origin(s), e.g. `https://your-app.onrender.com`; configure persistent storage for the SQLite database. Never commit secrets.


## v1.5 Security Hardening
- `X-Content-Type-Options`, `X-Frame-Options`, Referrer Policy, Permissions Policy, Content Security Policy, and HSTS (when secure-cookie mode is enabled).
- Origin validation for browser state-changing requests. Exact configured origins can be set via `EIV_ALLOWED_ORIGINS` (comma-separated).
- In-memory per-IP login-failure throttling (`EIV_LOGIN_MAX_ATTEMPTS`, `EIV_LOGIN_WINDOW_SECONDS`); resets on restart and is not distributed.
- Login input length bounds.

## Final security checklist
See `docs/FINAL_SECURITY_CHECKLIST.md` for the package hygiene corrections and the staging/production security gate. The release archive is cleaned of runtime DB and cache artifacts, but remains staging-only.

## Known limitations / remaining security work
This is **not production-certified**. Before confidential documents: verify proxy/origin configuration; add shared/distributed rate limiting and CSRF token protection; set edge request-body limits; rotate/revoke sessions on password/role changes; secure bootstrap admin provisioning; add malware scanning; test backups/restore; and perform independent security review. Audit events are application-level logs, not cryptographically tamper-proof. OCR is heuristic and may misread Bangla/English. All integrity flags are advisory, not fraud conclusions. E01–E14 remain provisional until official policy is confirmed. No live system or official evaluation/scoring is connected.

## Release notes
- v1.4: Application Assignment & Reviewer Separation.
- v1.5: Security headers, origin checks for mutating requests, login throttling, and security documentation.

## v1.6 Reviewer Decision Separation
- Independent Evaluator review histories are isolated by reviewer username at the API query level. Admin retains global visibility. Viewer remains read-only within assigned application scope.
- Added regression test for two Evaluators reviewing the same application and finding.
- Release package intentionally excludes runtime SQLite databases, cached test files, and legacy browser-only prototype files.
