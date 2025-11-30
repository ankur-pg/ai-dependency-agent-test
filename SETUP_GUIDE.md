# AI Dependency Agent Test - Setup Guide

## Current Status

✅ **Workflow is working!** The AI Dependency Fixer successfully:
- Detects failing tests (exit code captured correctly)
- Identifies outdated/vulnerable dependencies
- Attempts to call GitHub Models API for AI-powered fixes
- Posts diagnostic comments on PRs

❌ **GitHub Models API Access Required**

The workflow currently fails at the AI step with:
```
The `models` permission is required to access this endpoint
```

## How to Enable GitHub Models

### Option 1: Enable GitHub Models (Recommended)

GitHub Models is currently in public preview. To enable it:

1. **Check if available for your account:**
   - Visit: https://github.com/marketplace/models
   - Sign up for access if needed

2. **For Personal Repos:**
   - Go to: `Settings` → `Actions` → `General` → `Workflow permissions`
   - Ensure workflows have sufficient permissions

3. **For Organization Repos:**
   - Organization admin needs to enable GitHub Models
   - Contact your org admin

### Option 2: Use a Personal Access Token (Alternative)

If GitHub Models isn't available, create a PAT with AI model access:

1. Create a PAT at: https://github.com/settings/tokens
2. Add it as a repository secret: `AI_TOKEN`
3. Update the workflow to use `${{ secrets.AI_TOKEN }}` instead of `$GITHUB_TOKEN`

### Option 3: Use a Different AI Service

Modify the workflow to use:
- OpenAI API (requires API key)
- Anthropic Claude API
- Azure OpenAI
- Any other LLM API

## Testing the Workflow

The workflow has been tested and works correctly:

1. ✅ Triggers on PRs that modify package files
2. ✅ Installs dependencies and runs tests
3. ✅ Captures test failures correctly
4. ✅ Detects outdated packages
5. ✅ Calls AI API (needs permissions)
6. ⏳ Would create fix PRs (once AI access is enabled)

## Test PR

Current test PR: https://github.com/ankur-pg/ai-dependency-agent-test/pull/2

This PR has:
- ❌ Failing test (intentional)
- 🔒 Outdated lodash 4.17.20 (has security vulnerabilities)
- 📝 AI diagnosis comment posted (fallback mode)

## What Happens When Enabled

Once GitHub Models access is configured:

1. AI analyzes the failure context
2. Generates a patch with:
   - Updated package.json (lodash → 4.17.21)
   - Fixed test script
3. Creates a new PR with the fixes
4. Labels it `ai-dep-fix`

## Current Fallback Behavior

Without AI access, the workflow:
- ✅ Still runs all checks
- ✅ Posts a diagnostic comment with manual fix instructions
- ✅ Identifies the issues (test failures, outdated packages)
- ❌ Cannot auto-generate patches

## Files Modified

- `.github/workflows/ai-dep-fixer.yml` - Main workflow
- `.github/dependabot.yml` - Dependabot configuration
- `package.json` - Test dependencies

## Next Steps

1. **Enable GitHub Models** or add an AI API token
2. Re-run the workflow on PR #2
3. Observe AI-generated patch and auto-created fix PR
4. Re-enable the Dependabot actor check in the workflow (line 23)
