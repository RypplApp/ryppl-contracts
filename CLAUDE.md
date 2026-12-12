# CLAUDE.md — ryppl-contracts

Single source of truth for the Ryppl API and the sanitized-AI-context schema: OpenAPI 3.1 (`openapi.yaml`) + JSON Schemas (`schemas/`). Mobile (Dart), backend (Java) and admin (TS) generate types from here. **These rules override default behavior.**

## Rules
1. **The sanitization boundary is enforced in schema.** `AiContext` is `additionalProperties: false`; no identifiers or raw PHI. A new field that could carry PHI off-device must be justified in review; the default is to keep it on-device. All `AiContext` fields stay optional.
2. **Auth:** the app signs in with Apple/Google once, exchanges the provider ID token for a backend-minted session token (`account/session` in the backend), and sends that as the Bearer. Admin endpoints use `staffSession`.
3. **Versioned + backwards-compatible.** Breaking changes bump the major and are announced. Generated code is not committed.
4. Keep DTO shapes aligned with backend `com.ryppl.ai.dto.AiOutputs`, and mirror any backend DTO / `AiContext` change here in the same round.
5. AI output text fields follow the companion voice (positive-only, warm).

## Work
- Lint before committing: `env -u NODE_OPTIONS npm run lint` (a local NODE_OPTIONS hook breaks plain `npm run lint`).
- Not yet covered: `/me/*` billing.
- Ship: PR → merge (no deploy).
