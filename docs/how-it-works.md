# How it works

### Approach A: Device Flow (default)

1. On first run, performs GitHub's [Device Authorization Grant](https://docs.github.com/en/apps/oauth-apps/building-oauth-apps/authorizing-oauth-apps#device-flow) flow
2. Stores the GitHub OAuth token and Copilot API token locally
3. On subsequent runs, reuses stored tokens silently
4. Automatically refreshes the Copilot token (5 min TTL) using the stored GitHub token
5. Only re-prompts for login if the GitHub token itself expires

Uses the same OAuth client ID as the official VS Code Copilot extension (`Iv1.b507a08c87ecfe98`), which is public and embedded in the open-source extension.

### Approach B: gh CLI

Uses the same device-flow token mechanism as Approach A, but verifies that the `gh` CLI is available in `PATH` before proceeding. This is useful when you want to ensure that the GitHub CLI environment is present as a prerequisite (e.g., in CI or dev containers where `gh` is always installed). No additional npm packages are required.

**Setup:**

```bash
# Install gh CLI (one-time)
# macOS:  brew install gh
# Linux:  https://github.com/cli/cli#installation
gh auth login
```
