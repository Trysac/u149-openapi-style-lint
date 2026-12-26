# @trysac/openapi-style-lint

Style lint and safe autofixer for OpenAPI 3.0 and 3.1 JSON documents. Provides 10 fixed style rules, RFC 6901 JSON pointer tracking, idempotent safe autofixes, and a zero-dependency CLI.

## The Problem

API style guides often demand consistent patterns like camelCase for operationIds, kebab-case for paths, and mandatory response descriptions. Manual enforcement is error-prone, and existing linters are frequently heavy rule engines with complex configuration overhead.

## Installation

Not published to npm yet. Build it from a clone, then install it from the local path:

```sh
git clone https://github.com/Trysac/u149-openapi-style-lint.git
cd u149-openapi-style-lint && npm ci && npm run build
cd ../your-project && npm install ../u149-openapi-style-lint
```

Imports keep the package name: `import { ... } from "@trysac/openapi-style-lint"`.

## Usage Example

```typescript
import { fix, lint } from "@trysac/openapi-style-lint";

const doc = { openapi: "3.0.3", info: { title: "API", version: "1.0" }, paths: { "/users/": {} } };
const findings = lint(doc);
// Findings: [{ rule: 'OAS004', severity: 'error', pointer: '/paths/~1users~1', message: "Path '/users/' has a trailing slash", fixable: true }]

const { doc: fixed, applied } = fix(doc);
// 'fixed' paths key: "/users"
```

## Command line

Run it from a clone of this repository:

```sh
npm ci && npm run build
node dist/bin.js lint openapi.json
```

## Public API Summary

- `lint(doc: unknown, opts?: LintOptions): Finding[]`: Validates OpenAPI 3.0/3.1 JSON.
- `fix(doc: unknown, opts?: LintOptions): { doc: unknown, applied: AppliedFix[] }`: Applies safe, non-destructive fixes. Uses `structuredClone` to keep input immutable.
- `LintError`: Thrown for structural issues (unsupported_version, invalid_document, too_deep).
- Options: Configure rule severities (`error`, `warn`, `off`).
- CLI: `node dist/bin.js <lint|fix> <path>` from a built clone, with 10 MiB input limit and standard exit codes (0 clean, 1 errors, 2 usage/IO).

## Agent skill

`skill/openapi-style-lint/` packages the ten rules and the four safe autofixes as an Agent Skill (`SKILL.md`) for Claude Code, Codex and Cursor. It bundles a standard-library Python script, so it runs without installing or building this package. Copy the folder into your agent's skills directory (for example `~/.claude/skills/`) and ask the agent to lint or clean an OpenAPI file.

The skill reads JSON documents, applies the same rule ids, severities and fix order as this package, and never modifies the input file. See `skill/openapi-style-lint/references/rules.md`.

## Why not Spectral or Redocly?

`@trysac/openapi-style-lint` offers 10 specific, fixed style rules and guaranteed safe, idempotent autofixes without external rule engines or configuration dependency bloat.

## Security

See [docs/SECURITY.md](docs/SECURITY.md) for the threat model.