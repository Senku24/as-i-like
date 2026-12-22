# Project documentation contracts

Use these lean templates as content requirements, not rigid boilerplate. Adapt to the project and prefer links to existing canonical material instead of duplicating it. Preserve existing instruction files and keep all paths relative to the repository root.

## plan.md

- Status: draft / approved / in progress / complete; approval evidence and version/date
- Goal and original brief path, target audience, outcomes and measurable acceptance criteria
- In-scope features, non-goals and assumptions; explicit unresolved questions
- Competitor research: source links, observed patterns, user feedback, implications and caveats
- Architecture: stack and rationale, directory layout, boundaries, data/contracts, integrations, scalability, security/privacy and operational constraints
- Service choices: free-tier limits, alternatives, estimated costs and when paid usage becomes necessary
- Dependencies and links to toolkit.md, design.md, AGENTS.md, and apple-guidelines.md when relevant
- Compact phases with deliverables, acceptance checks, dependencies, owners if applicable, and status
- Test, release and rollback strategy
- Decision/change log and current blockers; record approval of material changes

## AGENTS.md

Write project-specific rules that an unfamiliar agent can follow immediately. Include pointers to the brief and approved plan, current design, toolkit, platform guidelines and local CONTEXT.md files. State the approval gates, phase order, architecture/module boundaries, coding conventions, commands for verification, documentation upkeep, Git/branch policy, security boundaries, and the project's communication preferences. Never include credentials. Keep skill-wide principles concise and make project-specific constraints concrete.

Make AGENTS.md the single canonical root instruction file, containing the complete rules rather than merely redirecting to a second file. If lowercase or singular variants already exist, merge all applicable unique rules into AGENTS.md, update references and retire duplicates within the approved plan. Existing host-specific instruction files can point to AGENTS.md when necessary; do not create or maintain duplicate agent-rule documents.

## toolkit.md

For each selected capability, record:
- Exact accessible skill/MCP/plugin/tool name; category and source or local path.
- Purpose, specific tasks/phases where it helps, when to use or avoid it.
- How to invoke or access it in the current host and required integrations or permissions.
- Relevant limits, cost/licensing considerations, and alternative/fallback.
- Verification status (available and inspected, conditional, unavailable, or proposed).

Cover design/asset creation, UX research, decision support, architecture, backend/database, frontend, testing, security, Git and deployment where relevant. Do not list unrelated capabilities, expose secrets, invent tool names, or promise cross-host availability. Distinguish installed tools from tools that require installation or user approval. Re-audit on environment change.

## design.md

- Status, approved version and owner/approval evidence
- Experience goals, target users, information architecture and navigation
- Screen/page inventory with purpose, journey, layout, states, and linked visual artifact
- Brand tokens: palette, typography, spacing, shapes, elevation, iconography, components
- Responsive/device behavior, interaction feedback, motion, reduced motion and accessibility
- Onboarding, permission and recovery flows when applicable
- Asset inventory: relative paths, source/licensing, variants, format and usage
- Reusable component patterns and any explicitly approved exceptions
- Design acceptance checks and change log

Do not mark a design approved until the user explicitly approves it. Keep visual source files linked instead of embedding huge asset descriptions.

## apple-guidelines.md (Apple projects only)

For each applicable rule, record the official Apple source URL/title, applicability, implementation implications, acceptance check, and date checked. Cover platform-specific UI, accessibility, privacy and permissions, App Store Review Guidelines, distribution, entitlements, widgets/lock screen or background behavior when relevant. Distinguish mandatory requirements from recommendations and flag uncertain or changing requirements. Verify against current official documentation rather than relying on recalled rules.

## CONTEXT.md (root and every project-owned folder)

Keep each file small enough that an agent can read it quickly:
- Folder purpose, responsibility and scope.
- Important direct files and child folders; links to child CONTEXT.md files where useful.
- Public interfaces, data flow, dependencies and callers/callees that matter.
- Local invariants, conventions, constraints and noteworthy decisions.
- Relevant test/debug commands, known issues and current status.

A context file is a map, not a copy of source code or a complete modification history. When files are created, changed, moved or removed, update the affected folder's summary and any affected ancestor or dependent folder context in the same milestone. Exclude dependency/vendor/generated/cache/VCS directories. If a folder has little content, use a few lines; do not invent unnecessary architecture. Never include secrets or personal credentials.

## Minimal phase checkpoints

1. Discovery and plan: researched options, plan.md, explicit plan approval.
2. Design: approved screen set, source assets, tokens, design.md and relevant platform guidelines; explicit design approval (or documented non-UI exemption).
3. Implementation and delivery: documented tested milestones, reviewed diffs, commits, authorized pushes and clear handoff.

Adjust the phase count to actual work, not ceremony. A small bug still needs a concise approved plan, affected context updates and verification; it does not require respecifying the entire product.
