## This solution uses Go running on localhost:8080.
## To run:
```
cd fr-takehome
```
```
docker-compose up --build
```



# Plan: AI-Assisted Spring Boot REST API Template (Gemini CLI)

## Goal & Target UX

Provide a golden-path template repo so that any team can go from `git clone` to a
deployed, spec-compliant market-data REST API with minimal manual work:

```
git clone <template repo>  →  gemini  →  /init-app  →  "add an endpoint for X"  →  deploy
```

No README-reading required. Placeholders are initialized by a deterministic script,
code generation follows team conventions automatically, and deployment/vault
workflows are guided end-to-end.

## Design Principle

**Deterministic work goes to scripts; judgment goes to the model; rules become
machine-enforced constraints, not documentation.**

Three layers:

1. **Template layer (deterministic):** code skeleton + placeholder manifest + init script
2. **Gemini CLI layer (orchestration):** thin GEMINI.md + Agent Skills + one custom command + MCP config
3. **Guardrail layer (enforcement):** Checkstyle / ArchUnit / tests that make rule violations fail the build

## Division of Labor

| Mechanism | Role | What goes here |
|---|---|---|
| **GEMINI.md** | Always-on minimal context | One-line project description, directory map, "new users: run `/init-app`", 2–3 global hard rules |
| **Agent Skills** | On-demand domain expertise + bundled resources | Paging/caching conventions + golden examples, vault workflow, GKE deploy flow, auth/Apigee integration knowledge |
| **Custom command** | User-invoked deterministic entry point | `/init-app` only (calls the init script) |
| **Checkstyle / ArchUnit** | Machine-enforced guardrails | Proprietary header check, layering constraints |
| **MCP servers** | External system operations | Jira (vault-injection tickets), Bitbucket (PRs, commits) |

Rationale for the split between skills and the command: a **skill** is activated
autonomously by the model when a task matches its description; a **command** is
explicitly invoked by the user. Initialization is a one-time, must-be-exact,
deterministic flow, so it stays a command. Everything knowledge-based becomes a
skill so users can just express intent in natural language ("add a paginated
endpoint for instrument metadata") and the right expertise loads automatically.

## Repository Structure

```
rest-api-template/
├── GEMINI.md                          # Thin: purpose + navigation + "/init-app first"
├── .gemini/
│   ├── settings.json                  # Jira / Bitbucket MCP server config
│   └── commands/
│       └── init-app.toml              # The only custom command
├── .agents/skills/                    # Agent Skills (open-standard alias, cross-tool compatible)
│   ├── endpoint-generator/
│   │   ├── SKILL.md
│   │   ├── references/
│   │   │   ├── api-conventions.md     # DTO naming, error codes, URL conventions
│   │   │   ├── paging-example/        # Complete, compilable PageResponse<T> golden example
│   │   │   └── header-template.txt    # Proprietary header verbatim
│   │   └── scripts/
│   │       └── verify.sh              # Wraps `mvn verify -Pquick`
│   ├── caching-advisor/
│   │   ├── SKILL.md                   # Decision tree: which data gets which cache strategy
│   │   └── references/caching-example/
│   ├── vault-secrets/
│   │   ├── SKILL.md                   # End-to-end: identify secrets → Jira ticket → webhook annotations
│   │   └── references/
│   │       ├── jira-ticket-template.md
│   │       └── vault-annotation-example.yaml
│   ├── gke-deploy/
│   │   ├── SKILL.md                   # Helm values walkthrough + skaffold dev/run decision
│   │   └── scripts/preflight.sh       # kubectl context & namespace existence checks
│   └── auth-integration/
│       ├── SKILL.md                   # Internal auth library integration + Apigee XML parameters
│       └── references/apigee-xml-guide.md
├── template.manifest.yaml             # Machine-readable placeholder inventory
├── scripts/init.sh                    # Deterministic placeholder substitution
├── src/main/java/{{BASE_PACKAGE}}/...
├── src/main/resources/apigee/         # Auth library XML with placeholders
├── helm/                              # {{APP_NAME}}, {{NAMESPACE}} placeholders
├── skaffold.yaml
├── checkstyle.xml                     # Enforces proprietary header + style rules
└── src/test/.../ArchitectureTest.java # ArchUnit layering constraints
```

## Key Design Decisions

### 1. Placeholder initialization is a script, not the LLM

Letting the model free-edit `{{APP_NAME}}` across the repo is non-reproducible and
error-prone (misses, false positives, different results each run). Instead:

```yaml
# template.manifest.yaml
placeholders:
  - key: APP_NAME
    prompt: "Application name (kebab-case)"
    pattern: "^[a-z][a-z0-9-]+$"
    files: [pom.xml, helm/values.yaml, skaffold.yaml, "src/main/resources/apigee/*.xml"]
  - key: BASE_PACKAGE
    prompt: "Java base package"
    pattern: "^com\\.yourco\\.[a-z.]+$"
    action: rename-package          # special action: directory rename
  - key: JIRA_PROJECT
    prompt: "Jira project key (for vault tickets)"
```

The `/init-app` command's job: collect values from the user (or parse from args)
→ validate against patterns → run `scripts/init.sh` → run `mvn verify` to confirm
compilation → report. The LLM orchestrates and interacts; the script substitutes.
Result is 100% reproducible.

### 2. Golden examples beat abstract rules

LLMs imitate concrete code far more reliably than they follow prose rules. Each
skill bundles a complete, compilable golden example in its `references/` directory
(e.g., the existing `PageResponse<T>` + `JpaSpecificationExecutor` paging pattern).
The SKILL.md instructs: "copy this structure, substitute only the domain objects."
When a skill activates, its directory is added to the agent's allowed file paths,
so examples are readable on demand — and cost zero tokens when the skill is inactive.

### 3. Rules must be able to fail the build

Prompt instructions like "always add the proprietary header" get ~90% compliance.
Add a Checkstyle `Header` rule + ArchUnit tests (e.g., controllers must not call
repositories directly), and make every generation flow end with a verification
step. This turns the open-loop LLM output into a closed loop:

- **Deterministic referee:** Checkstyle/ArchUnit/tests decide compliance, not the
  model's self-assessment.
- **Self-repair loop:** the SKILL.md mandates "run `scripts/verify.sh`; on failure,
  read the error output and fix, up to 3 rounds." Compiler and checkstyle errors
  are the best prompts.
- **User experience protection:** users only ever see verified artifacts.

Practical detail: give the agent loop a fast profile (`mvn verify -Pquick`,
skipping integration tests / heavy Testcontainers setup) so each round takes
seconds, not minutes. Full integration tests run in CI.

### 4. MCP usage

Pre-configure Jira and Bitbucket MCP servers in `.gemini/settings.json`
(credentials via user environment variables). The **vault-secrets** skill flow:
read required secrets from Helm values → open a vault-injection Jira ticket using
the team template (project key from init metadata) → record the ticket number in
values.yaml comments → tell the user how to verify injection after approval.
Bitbucket MCP creates PRs after verification passes. **All write operations
(ticket creation, PR creation) require an explicit user confirmation step** —
the skill must restate what it's about to do and wait for approval.

## Skill Authoring Guidelines

Hard format requirements (violations cause silent skipping):

- Frontmatter (`---` delimited) must be the very first content in the file;
  `name:` and `description:` are both mandatory.
- Filename must be exactly `SKILL.md` (case-sensitive on Linux/macOS).
- Skills live at most one directory deep under the skills root.

**The `description` is the linchpin** — it's the only thing loaded at session
start and it alone determines activation. Rules:

- State specifically what tasks the skill handles and which keywords should trigger it.
- Add explicit exclusions if over-activation is a risk ("Do not use for deployment,
  secret configuration, or general explanation questions").
- One skill, one responsibility. Five separate skills (endpoint, caching, vault,
  deploy, auth) rather than one mega-skill — these are five distinct user intents
  and mixing them pollutes trigger accuracy.
- After writing each skill, test activation with ~5 prompts that should trigger it
  and ~5 that shouldn't; tighten the description on false positives.

Example SKILL.md skeleton:

```markdown
---
name: endpoint-generator
description: Generates new REST endpoints (controller/service/repository/DTO/tests)
  in this template project. Use when the user asks to "add an endpoint/API",
  implement queries, lists, or pagination. Do not use for deployment, secret
  configuration, or purely explanatory questions.
---

# Generate a team-compliant market-data endpoint

## Hard rules
1. Every new .java file must include the full header from references/header-template.txt
2. List responses must use the PageResponse<T> + JpaSpecificationExecutor pattern
   from references/paging-example/ — never invent a custom pagination structure
3. Naming / error codes / URL conventions: see references/api-conventions.md

## Procedure
1. Confirm with the user: resource name, query dimensions, pagination, expected data volume
2. Generate the four layers + tests, mirroring paging-example
3. If data changes infrequently (e.g., instrument metadata), suggest the caching-advisor skill
4. Run scripts/verify.sh; on failure, read errors and self-repair, max 3 rounds
5. Summarize new files; if new external credentials are introduced, point the user
   to the vault-secrets workflow
```

## Operational Notes

- **Trust:** workspace skills only load when the folder is trusted — run `/trust`
  once. Document this in GEMINI.md/README onboarding.
- **Consent prompts:** each activation shows a confirmation dialog (skill name,
  purpose, directory access). Tell new users to expect this so it doesn't confuse them.
- **Verification:** run `/skills list` before release to confirm all five skills
  are discovered; use `/skills reload` after edits.
- **Why `.agents/skills/`:** it's the cross-tool alias of the Agent Skills open
  standard — the same skills work in other compliant agents (e.g., Claude Code)
  with zero adaptation. Don't duplicate skills in `.gemini/skills/`; within the
  same tier the `.agents/` alias takes precedence.

## Implementation Phases

**Phase 1 — Deterministic core (~1–2 weeks, highest ROI):**
`template.manifest.yaml` + `scripts/init.sh` + thin GEMINI.md + `/init-app` command.
Cuts clone-to-running-skaffold time from half a day to ~10 minutes.

**Phase 2 — Generation quality:**
`endpoint-generator` and `caching-advisor` skills; organize existing paging/caching
sample code into complete compilable golden examples under `references/`; add
Checkstyle header rule + ArchUnit tests + `verify.sh` closed loop. Run activation
tests (5 positive / 5 negative prompts per skill).

**Phase 3 — External integrations:**
`vault-secrets` (Jira MCP with confirmation gates), `gke-deploy`, `auth-integration`
skills; Bitbucket MCP PR creation.

**Phase 4 — Distribution & iteration:**
Skills ship inside the template repo by default (forked apps inherit them). If some
skills (vault-secrets, gke-deploy) are valuable to non-template projects, extract
them into a standalone skills repo installed via `gemini skills install <url>` so
rule updates propagate without per-fork syncing. Collect usage feedback and iterate
on the golden examples.

## Summary

- Knowledge lives in **modular, on-demand Agent Skills** (native CLI management of
  discovery, activation, and resource access) instead of a bloated GEMINI.md or
  memorized slash commands.
- Users express **natural-language intent**; skills auto-activate. Only `/init-app`
  remains as an explicit command because initialization must be deterministic.
- **Scripts handle the deterministic; the model handles judgment; the build enforces
  the rules.** Every generation flow ends in a verify-and-repair loop, so users only
  receive compliant, compiling code.
- The `.agents/skills/` open standard makes the whole knowledge layer portable
  across AI coding tools at zero extra cost.
