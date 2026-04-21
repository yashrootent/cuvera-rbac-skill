# cuvera-rbac-skill

An [agent skill](https://skills.sh) that teaches coding agents (Claude Code, Cursor, Codex, OpenCode, Gemini CLI, Antigravity, and 40+ others) how RBAC works across the Cuvera platform.

The skill bundles the mental model, trust flow, data model, per-service conventions, and do/don't rules so an agent working on any Cuvera repo can reason about authorization correctly without re-discovering the system each time.

## Install

Via the [`vercel-labs/skills`](https://github.com/vercel-labs/skills) CLI:

```bash
# Install globally (available in all projects)
npx skills add yashrootent/cuvera-rbac-skill -g -y

# Install into a specific project
npx skills add yashrootent/cuvera-rbac-skill

# Only target specific agents
npx skills add yashrootent/cuvera-rbac-skill -a claude-code -a cursor
```

## What the skill covers

- **The one rule:** `auth-service` owns all RBAC; everything else is a thin client.
- **Trust flow:** UI → gateway → microservice → `authorize('resource:action')` → `auth-service /rbac/check-permission`.
- **Data model:** `Role`, `Permission`, `PolicyBinding`, `GroupMembership`, `Group`, `GroupType`, `AccessGrant`.
- **Permission resolution order:** AccessGrant → PolicyBinding → Role → legacy `User.roles`.
- **JWT shape & signing:** HS256, 24h access / 30d refresh, roles as names (not permissions).
- **Multi-tenancy:** every RBAC collection is tenant-keyed; `tenantId: "system"` for platform defaults.
- **Three role-assignment paths:** global PolicyBinding, GroupMembership (auto-synced), AccessGrant (anti-escalation).
- **Per-service conventions** for `auth-service`, `cuvera-core-service`, `cuvera-ui`, `meeting-service`, `meeting-bot-service`, `interview-service`, `cuvera-scheduling`, `cognitive-service`, `cuvera-kb`, `cuvera-tms`, `cuvera-ingestion-service`, and `backstage`.
- **DO / DO NOT** guardrails, debug recipes, and known gaps.

## Scope

Covers 12 of the 13 Cuvera microservices. `integration-service` is intentionally excluded.

## Updating

If you install from this repo and later want the newest version:

```bash
npx skills update cuvera-rbac -g
```

## License

Internal Cuvera documentation. Do not redistribute.
