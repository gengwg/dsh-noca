# Agent notes

- `package.json` requires Node `>=24.22.3`. Run `npm test` after `npm install`. Tests are offline: a fake NOCA CLI script answers the CLI calls and no live target is needed.
- Keep the approval boundary fail-closed. Read the live route catalog for each decision; do not cache route classifications. A request may skip approval only when every matching route is available and non-mutating. Session termination asks. Invalid paths, params, bodies, and unknown/unavailable routes must not execute.
- Keep the approval reason identity complete but bounded: a full-request SHA-256 plus head/tail previews, no more than 10,000 characters. Do not share one reason across different payloads.
- Preserve the CLI safety limits: no shell (`execFile` only), serialized NOCA calls, parameter/body/path caps, no direct screenshot requests through `noca_request`, and validated, size-capped screenshot base64 before saving an attachment.
- An empty `sandbox` must leave the adapter inactive. Add tests for changes to configuration, tool registration, approval decisions, or the CLI boundary.
- `package.json`'s `files` allowlist includes only `src/` and `cordis.patch.yml`; tests and `.github/` are development-only. Keep the bundle patch in sync with the exported plugin.
