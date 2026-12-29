# Health Vietnam Clinical Reference & MCP Skill

Use the zero-auth, read-only Health Vietnam Remote MCP server (`https://healthvietnam.com/mcp`) and `SKILL.md` packs for evidence-based clinical calculators (60/60 tools covering WHO Asia-Pacific BMI/TDEE, AHA PREVENT 2024, CKD-EPI 2021 eGFR, FIB-4/FLI, Sampson-NIH 2020 lipids, and HbA1c-eAG), 52 interactive health quiz methodologies across 28 specialties, localized public Methodology Centers, and 134,700+ Vietnam medical and BHYT facilities across a 15-language directory. Educational reference only; strictly Zero-PHI.

## Prerequisites

- An MCP-compatible agent client (Claude Code, Cursor, Codex, Antigravity, Windsurf, or VS Code Copilot) or `curl` / `npx skills` CLI.
- When calling `https://healthvietnam.com/mcp` or `https://healthvietnam.com/openapi.json` directly via CLI scripts, include a descriptive custom `User-Agent` header (default bare `curl`/HTTP library user agents are blocked with `403`).
- Source repository and full `SKILL.md` packs: `https://github.com/healthvietnam/healthvietnam.com` (`npx skills add healthvietnam/healthvietnam.com`).

## Instructions

1. Connect the Remote MCP endpoint `https://healthvietnam.com/mcp` (streamable HTTP JSON-RPC, zero authentication required) or install the repository skills with `npx skills add healthvietnam/healthvietnam.com`.
2. Discover available capabilities by calling `tools/list` (12 read-only tools) or `list_health_topics` for supported specialties and languages (`vi`, `en`, `zh`, `th`, `id`, `lo`, `km`, `my`, and 15-language web directory).
3. Run deterministic clinical formulas via `calculate_health_metric` or locate the right calculator with `recommend_clinical_tools`.
4. Verify formula citations and scoring thresholds via `get_clinical_methodology` and `get_health_quiz_methodology`, and look up public facilities in Vietnam via `search_medical_directory`.
5. Return results clearly to the user with canonical `https://healthvietnam.com` guide/methodology links and an explicit educational-reference-only reminder (plus immediate emergency escalation notice for red-flag symptoms).

## Error Handling

- **HTTP 403 from automated clients**: Add a descriptive `User-Agent` header and `Accept: application/json` when probing `/mcp` or `/openapi.json`.
- **HTTP 429 (`daily_rate_limit_exceeded`)**: Public anonymous `/mcp` requests are rate-limited per IP; wait for the `retryAfter` window or consult the static OpenAPI schema and repository `docs/`/`skills/` files.
- **Ambiguous lab units**: Always confirm SI (`mmol/L`, `µmol/L`) vs conventional (`mg/dL`, `ng/dL`) units before computing clinical indices.

## Notes

- Zero-PHI: never send personally identifiable patient names, IDs, or private records.
- Educational reference only — not a substitute for professional medical diagnosis, prescription, or emergency care.
- Licensed under `CC BY 4.0`.
