# ISISC EIV — single-service deployment guide

## Hosting decision for this prototype
Deploy the entire app as **one Docker web service on Render**. The same service serves the UI, API, PDF extraction and Tesseract OCR. There is no separate frontend host, database, or document storage in this prototype.

## Render deployment
1. Create a Git repository and upload this folder's contents (the `isisc-eiv-next` root, not its parent folder).
2. In Render, choose **New → Blueprint** and connect that repository. Render reads `render.yaml` and builds from `Dockerfile`.
3. Confirm the service is `isisc-eiv-review-workspace`. For initial staging use a private access policy if available; do not expose sensitive documents publicly.
4. Wait for Docker build and deployment to finish.
5. Verify `https://YOUR-SERVICE.onrender.com/health` returns JSON with `status: ok`.
6. Open the service URL. Select a few synthetic test files only, run analysis, and verify the report.

## Local Docker run
```bash
docker build -t isisc-eiv .
docker run --rm -p 10000:10000 isisc-eiv
```
Open `http://localhost:10000`.

## Runtime and privacy limits
- Up to 20 documents per request, 5 MB each by default.
- Files are written only to request-scoped temporary directory and removed after processing completes.
- Reviewer accounts, application assignments, review decisions, and audit events are stored in SQLite. Render requires its persistent disk mounted at `/app/data`; without persistent storage, these records can be lost on redeploy/restart.
- The prototype is not production-ready for confidential records. Before handling real applications, complete independent security review, malware scanning, distributed rate limiting, secure bootstrap-admin provisioning, session revocation, backup/restore tests, and verify proxy/origin configuration.
- OCR may be inaccurate; verify against originals. Mismatch signals are advisory and are not fraud findings.
