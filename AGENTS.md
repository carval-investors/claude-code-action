# AGENTS.md

## Project Overview
GitHub Action that enables Claude Code to interact with GitHub PRs and issues — answering questions, reviewing code, and implementing changes.

## Repository Type
Node.js (TypeScript / Bun)

Repo: carval-investors/claude-code-action (fork of anthropic-ai/claude-code-action)

## Key Paths

| Path | Description |
|------|-------------|
| `src/` | Main TypeScript source code |
| `src/entrypoints/` | Action entry points (prepare, update-comment-link, format-turns) |
| `src/github/` | GitHub integration layer (API, data fetching, operations) |
| `src/modes/` | Execution modes (tag mode for @claude, agent mode) |
| `src/mcp/` | MCP server implementations |
| `src/prepare/` | Preparation orchestration |
| `src/utils/` | Shared utilities |
| `base-action/` | Core Claude Code execution logic (standalone sub-action) |
| `action.yml` | GitHub Action definition |
| `test/` | Test suite |
| `docs/` | Documentation (setup, usage, solutions, migration) |
| `package.json` | Dependencies and scripts |
| `tsconfig.json` | TypeScript configuration |
| `CLAUDE.md` | Claude Code agent instructions |

## Development Workflow

### Prerequisites
- Bun 1.2.11+
- TypeScript
- Node.js

### Common Commands
```bash
# Install dependencies
bun install

# Run tests
bun test

# Type checking
bun run typecheck

# Format code
bun run format

# Check formatting
bun run format:check
```

### Branch & Commit Convention
- Branch: `DATA-XXXX/short-description`
- Commit: `DATA-XXXX: description`
- PR title: `DATA-XXXX: description`
- Every PR must reference a Jira ticket

## Standards
- TypeScript strict mode with `noUnusedLocals` and `noUnusedParameters`
- Bun runtime with `moduleResolution: "bundler"`
- Prettier for code formatting
- Explicit error handling with detailed error messages
- Discriminated unions for GitHub context types
- Retry logic for GitHub API operations

## PR Review Checklist
- [ ] `bun run typecheck` passes
- [ ] `bun test` passes
- [ ] `bun run format:check` passes
- [ ] No hardcoded secrets or tokens
- [ ] TypeScript strict mode compliance
- [ ] Error handling includes detailed messages
- [ ] GitHub API calls use retry logic
