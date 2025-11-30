# AI Dependency Agent POC

Proof of concept for automatically fixing broken Dependabot PRs using AI.

## How it works

1. Dependabot creates a PR with dependency updates
2. If tests fail, the workflow triggers automatically
3. GitHub Models API (GPT-4) analyzes the failure
4. AI generates and applies fixes
5. Automated PR is created with the solution

## Workflow

The `.github/workflows/ai-dep-fixer.yml` workflow:
- Detects failing Dependabot PRs
- Runs tests and captures errors
- Calls GitHub Models API for analysis
- Applies fixes automatically
- Creates clean PRs with only necessary changes

## Requirements

- `GITHUB_TOKEN` with permissions: `contents:write`, `pull-requests:write`, `models:read`
- GitHub Models API access
