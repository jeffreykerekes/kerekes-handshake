# Changelog — Kerekes Handshake

## v1.6.1 
- **Adds:** validator, CSP hardening, steward field in manifest, seal-and-deploy exclusions, branding refinements.

## v1.6 (March 2026)

### Branding & Tone
- **Updated:** Trademark symbol (™) removed from primary documentation
- **Updated:** "Universal Verification Protocol" softened to "self-certifying evidence framework" and "evidence-anchoring framework" throughout
- **Updated:** README and SPEC lead with honest position before any benefits
- **Updated:** "Deterministic verification" language replaced with "evidence-based verification" — more accurate
- **Removed:** SERVICE.md from public repository — consulting services are separate from open framework

### New: Validator
- **Added:** `validator.html` — browser-based one-click integrity checker. Fetches `site_manifest.json.asc`, re-computes SHA-256 hashes, returns per-file green/red status. No server required.

### Known AI Limitations (Documented)
- **Added:** Section 12 in SPEC.md — Known AI Limitations, including token conservation, PDF binary blindness, and variable crawl budgets
- **Added:** KCM-CLAIMS HTML comment requirement to v1.5 compliance checklist — mitigation for AI agents that parse visible text rather than raw HTML source
- **Added:** AI Compatibility table in README updated to reflect consumer vs. enterprise tier performance differences
- **Added:** Note that verification quality scales with AI agent's token and crawl budget

### Future Direction
- **Added:** Section 13 in SPEC.md — W3C Verifiable Credentials and DID future direction. Proposed v2.0 `did` and `vc_export` fields for VC promotion when issuer relationships exist.

### Universal Claims Expansion
- **Added:** Multi-domain claims standard — framework applies to any actor making any verifiable claim
- **Added:** `kerekes_universal_claims_schema.json` — schema supporting person, company, product, property, institution actors
- **Added:** `USE_CASES.md` — domain applications with honest verification strength per use case
- **Added:** `external_verification` field — `.gov` links enabling Deterministic Collisions
- **Added:** `/.well-known/claims.json` recommended discovery endpoint

### Verification Strength
- **Added:** `verification_strength` field — self-declared (1–10) + AI-assessed (1–10) per claim
- **Added:** `endpoint_type` on `external_verification` entries
- **Added:** Honest per-use-case strength assessments in USE_CASES.md

### Vault Resume
- **Added:** Vault Resume — dense-stub Narrative Layer presentation standard
- **Added:** Two-layer model: human half-page + AI infinite vault
- **Added:** `REF: [claim_id]` anchor format for dense stubs

### Red Team / Honest Framing
- **Added:** "Self-certification is self-lying" — stated directly throughout
- **Added:** Apostille historical context — the framework is an improvement, not a solved problem
- **Added:** Per-use-case honest limits in USE_CASES.md
- **Added:** "Does / Does Not" table in SPEC.md Section 11
- **Added:** LEGAL.md — puffery-to-representation legal posture analysis

### Note on Versioning
v1.6 is additive. All v1.5 infrastructure (Text Bridge, PGP manifest, KCM markup, CORS) unchanged. Upgrading requires no infrastructure changes. The `verification_strength` field is new and required for v1.6 compliance.

---

## v1.5 (March 2026)

- **Added:** Text Bridge — every PDF needs a matching `.txt` sidecar for hallucination-resisteant AI extraction
- **Added:** `site_manifest.json.asc` — PGP-signed SHA-256 manifest as cryptographic Root of Trust
- **Added:** `IMPLEMENTATION.md` — dedicated technical guide
- **Added:** `KCM_SPEC.md` — standalone KCM attribute reference
- **Added:** `CLAUDE_QUICKSTART.md` — Path B: build a compliant site in one Claude session
- **Updated:** Three-layer model — Integrity Layer replaces generic "Verification Layer"

---

## v1.0 (Initial Release)

- Core framework: `claims.json` + KCM markup + `/evidence/` vault
- Basic two-layer model: Narrative + Registry
- OpenAPI spec, `ai-plugin.json` discovery, CORS via `_worker.js`
- CC BY-SA 4.0 license
- Reference implementation: jeffreykerekes.com
