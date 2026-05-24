# A2UI Repo Strategy Report - 2026-05-24

## Executive Summary

This workspace is one multi-package A2UI repository, not a set of unrelated repos. It contains a protocol/specification, documentation site, Lit and Angular renderers, sample web clients, sample ADK agents, A2A extension libraries, and local developer tools.

The repo has a strong and timely product thesis: safe, declarative, agent-generated user interfaces that can render in trusted native component catalogs instead of executing arbitrary model-generated code. That is a credible foundation for developer tooling, enterprise widgets, custom catalog packages, and managed agent UI infrastructure.

The repo is not production-ready as a whole. It is best described as an early public preview with a few close-to-commercial components:

- `renderers/lit`: strongest technical core; tests pass locally.
- `tools/inspector` and `tools/editor`: build successfully and are close to an A2UI Workbench product.
- `samples/client/angular/projects/a2a-chat-canvas`: strongest product shape, but currently fails clean build validation.
- `samples/agent/adk/rizzcharts`: strongest monetizable vertical demo and custom-catalog pattern.
- `specification/0.8`: credible integration baseline.
- `specification/0.9`: promising draft, but currently creates version-story risk.

Fastest path to revenue: productize A2UI Workbench and Chat Canvas for teams building agentic applications, then sell premium catalogs, hosted validation, CI visual diffing, enterprise support, and vertical starter kits.

## Validation Performed

Commands run from a clean dependency state:

- `renderers/lit`: `npm ci && npm test`
  - Result: passed, 23/23 tests.
  - Caveat: install reports 6 vulnerabilities.
- `tools/inspector`: `npm ci && npm run build`
  - Result: passed.
  - Caveat: install reports 6 vulnerabilities.
- `tools/editor`: `npm ci && npm run build`
  - Result: passed.
  - Caveat: install reports 8 vulnerabilities.
- `samples/client/angular`: `npm ci && npm run build a2a-chat-canvas`
  - Result: failed during Angular package compilation with `Cannot destructure property 'pos' of 'file.referencedFiles[index]' as it is undefined.`
  - Caveat: install reports 45 vulnerabilities, including 1 critical.
- `samples/client/angular`: `npm run build orchestrator`
  - Result: failed because bundling could not resolve `signal-utils/array`, `signal-utils/map`, `signal-utils/object`, and `signal-utils/set` from `@a2ui/lit`.
  - `npm ls signal-utils --all` in the Angular workspace showed no installed `signal-utils` dependency despite lockfile references.

No source code was changed during validation.

## Portfolio Readiness

| Area | Role | Readiness | Revenue Potential | Notes |
| --- | --- | --- | --- | --- |
| `specification/0.8` | Current public protocol and A2A extension | Medium-high for preview adopters | High indirect | Good schemas and docs, but docs conflict on "stable" vs "public preview." |
| `specification/0.9` | Draft next protocol | Low-medium | High future | Better prompt-first direction, but v0.8/v0.9 split needs careful messaging and migration tooling. |
| `renderers/lit` | Core web renderer and processor | Highest | Medium-high | Local tests pass; needs runtime validation, UI tests, payload limits, security hardening. |
| `renderers/angular` | Angular renderer | Medium-low | High enterprise | Valuable enterprise path, but no independent tests and duplicated source tree in samples. |
| `samples/client/angular/projects/a2a-chat-canvas` | Embeddable chat + side canvas product | Medium concept, low current build readiness | Highest | Best B2B product shape, currently blocked by clean build failure. |
| `samples/client/angular/projects/rizzcharts` | Analytics/maps custom-catalog demo | Medium demo | High vertical SaaS | Great proof of paid catalog packs and BI-agent workflows. |
| `samples/agent/adk/*` | Reference ADK agents | Demo-only | Medium-high services | Good examples, but in-memory stores, no auth, no tests, and brittle delimiter parsing in some agents. |
| `a2a_agents` | Python/Java A2A extension helpers | Low-medium | Medium | Thin but valuable; needs package publishing, CI parity, and Java/Python API parity. |
| `tools/inspector` | Paste JSON and render preview | Medium | High as freemium tool | Builds cleanly; add schema validation, sharing, live A2A connection. |
| `tools/editor` | Sketch/text/image to A2UI | Medium | High as paid generation tool | Builds cleanly; has env var bug and lacks structured-output validation. |
| Docs site | Adoption funnel | Medium | High indirect | Strong vision, incomplete guides and TODOs in transport/client docs. |

## Highest-Impact Fixes

1. Fix the Angular product path.
   - Repair `a2a-chat-canvas` package compilation.
   - Fix `signal-utils` dependency resolution in Angular workspace builds.
   - Add CI gates that directly build `a2a-chat-canvas` and run its specs.

2. Add runtime validation before rendering.
   - Validate `ServerToClientMessage` payloads with bundled schemas.
   - Return actionable agent feedback for invalid payloads.
   - Add payload size, depth, component count, and circular-reference limits.

3. Productize the developer tools into one A2UI Workbench.
   - Merge Inspector and Editor concepts into one hosted/local workbench.
   - Add inspect, generate, validate, repair, visual preview, fixture history, share links, and CI export.
   - Position it as "Postman for agent-generated UI."

4. Stabilize the version story.
   - Use one public banner: "Build on v0.8 today; v0.9 is draft."
   - Add versioned docs/tabs for v0.8 and v0.9 message lifecycles.
   - Create migration tooling or codemods for v0.8 to v0.9 payloads.

5. Turn Rizzcharts into the flagship paid vertical.
   - Package chart, map, and canvas catalogs as `@a2ui/catalog-analytics`.
   - Add a hosted demo with realistic SaaS metrics.
   - Sell it as an "analytics copilot UI kit."

6. Replace brittle agent-output parsing.
   - Migrate restaurant/contact agents from delimiter-based `---a2ui_JSON---` parsing to tool-based A2UI emission like Rizzcharts.
   - Extract common executor, validation, retry, and user-action handling code.

7. Add production templates.
   - Auth, agent allowlists, audit logs, persistent task/session stores, structured logs, OpenTelemetry, rate limits, and deployment manifests.
   - Create "starter kits" for Cloud Run, Vercel, Azure Container Apps, and Kubernetes.

8. Dependency and security hygiene.
   - Resolve npm audit findings, especially the Angular workspace's critical vulnerability.
   - Remove deprecated transitive dependencies where practical.
   - Add Dependabot/Renovate and package-level audit gates.

## Powerful Feature Ideas

### A2UI Workbench

A hosted and local product for inspecting, generating, validating, repairing, sharing, and visually regression-testing A2UI payloads.

Features:

- Paste JSONL, A2A transcript, or agent response and render it safely.
- Generate A2UI from prompt, sketch, image, or existing app screenshot.
- Validate against v0.8/v0.9 schemas and custom catalogs.
- Auto-repair invalid payloads with a validation feedback loop.
- Export fixtures for CI visual diffing.
- Share workbench links with teammates.
- Load enterprise design-system catalogs.

Monetization:

- Free local inspector.
- Paid hosted workbench for teams.
- Usage-based generation API.
- Enterprise catalog onboarding.
- CI visual diff seats.

### Chat Canvas

An embeddable agent chat + UI canvas for enterprise apps.

Features:

- Drop-in Angular package first, React/ShadCN next.
- Agent allowlist and catalog allowlist.
- Surface ownership, multi-agent routing, and user-action routing.
- Audit trail of every agent-generated UI and user action.
- Theme mapping to enterprise design systems.
- Built-in auth hooks and transport adapters.

Monetization:

- SaaS widget license.
- Enterprise support.
- Per-agent or per-seat usage pricing.
- Custom design-system integrations.

### Catalog Marketplace

Paid component catalogs for common agent workflows.

Initial packs:

- Analytics: charts, maps, KPI cards, cohort tables.
- Sales: account cards, opportunity editors, email draft panels.
- Support: ticket triage, KB search, escalation forms.
- Finance: approval dashboards, variance tables, forecast cards.
- Healthcare: intake forms, care plans, consent flows.

Monetization:

- Per-catalog package sales.
- Enterprise private catalog registry.
- Certification for third-party catalogs.

### Validation and Repair API

A service and CLI that validates A2UI payloads and returns repair prompts or corrected payloads.

Features:

- Schema validation.
- Semantic validation against catalog rules.
- Security checks for phishing, unsafe links, overlarge payloads, and suspicious copy.
- Accessibility checks.
- Model benchmark scoring for A2UI generation.

Monetization:

- Usage-based API.
- GitHub Action.
- Enterprise policy pack.

## Marketing Content Direction

Generated hero concept: A2UI Workbench, a premium enterprise dashboard where an AI agent turns chat into safe declarative UI cards, forms, charts, and maps through trusted component catalogs.

Suggested tagline:

> Build agent interfaces users can trust.

Positioning:

> A2UI lets agents produce rich, interactive user interfaces as safe declarative data, rendered through your own trusted components. No arbitrary model-generated code. No design-system drift. Just agent-native workflows that feel like real product.

Landing page sections:

1. The problem: agents are trapped in text boxes or unsafe code generation.
2. The shift: agents should send UI intent, not executable UI code.
3. The platform: Workbench, renderers, catalogs, transport adapters, validation.
4. The proof: Lit renderer, Angular chat canvas, Rizzcharts, ADK agents, A2A extension.
5. The buyer value: safer UX, faster agent rollout, reusable enterprise UI, better conversion.
6. The call to action: validate your first agent UI payload or book a catalog onboarding session.

Potential paid offers:

- A2UI Workbench Team: hosted validation/generation/sharing.
- A2UI Chat Canvas Enterprise: embeddable multi-agent UI widget.
- A2UI Catalog Packs: analytics, support, sales, finance.
- A2UI Launch Sprint: convert one agent workflow into production UI.
- A2UI Certification: validate renderers and catalogs for enterprise adoption.

## Production Readiness Calls

Close to production after focused repair:

- `renderers/lit`
- `tools/inspector`
- `tools/editor`

Close to product-market packaging but not technically ready today:

- `samples/client/angular/projects/a2a-chat-canvas`
- `samples/client/angular/projects/rizzcharts`
- `samples/agent/adk/orchestrator`

Demo/reference only today:

- `samples/agent/adk/restaurant_finder`
- `samples/agent/adk/contact_lookup`
- `a2a_agents/python/a2ui_extension`
- `a2a_agents/java`

Not ready for a v1 launch without coordination:

- v0.9 protocol and docs, because the version story and renderer support are not yet aligned.

## Recommended 30-Day Technical Focus

Avoid spreading effort across every sample. The compounding path is:

1. Fix Angular dependency/build failures.
2. Add direct CI for `a2a-chat-canvas`.
3. Add runtime schema validation to Lit and Angular render paths.
4. Merge Inspector and Editor into a Workbench concept.
5. Publish one polished hosted demo: Chat Canvas + Rizzcharts + Workbench validation.
6. Package `@a2ui/catalog-analytics`.
7. Create a "production agent template" with auth, persistent storage, logging, and rate limits.

## Strategic Conclusion

A2UI should not be sold yet as a stable app framework. It should be sold as the safest emerging standard and toolchain for agent-generated UI.

The quickest credible revenue story is not "use this whole repo in production tomorrow." It is:

> We help teams turn their first high-value agent workflow into a safe, native-feeling product UI, using A2UI Workbench, Chat Canvas, validation, and custom catalogs.

That offer can make money before v1.0 because it sells expert implementation, validation, and catalog packaging around a fast-moving standard, while the core repo continues to mature.
