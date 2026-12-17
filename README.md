# copilot-llm

A TypeScript library that lets you use your GitHub Copilot subscription as an LLM backend. No API keys needed.

- For Node.js scripts and tools that want to call GPT, Claude, Gemini or Grok models through Copilot.
- You sign in with GitHub once. The library stores and refreshes the tokens.
- Two ways to sign in, behind one `CopilotLLM` class: device flow (Approach A, default) or the gh CLI (Approach B).

Status: early (0.1.0), published on [npm](https://www.npmjs.com/package/copilot-llm).

## Quick start

You need:

- Node.js 24+
- An active paid GitHub Copilot subscription
- For Claude, Gemini and Grok models: Copilot Pro+ and the model turned on at [github.com/settings/copilot/features](https://github.com/settings/copilot/features)

```bash
npm install copilot-llm
```

```typescript
import { CopilotLLM, MODELS } from 'copilot-llm'

const llm = await CopilotLLM.init({
  model: MODELS.CLAUDE_SONNET,
  systemPrompt: 'You are a helpful assistant.'
})

// First run: shows terminal prompt to visit github.com/login/device
// All subsequent runs: silent, uses stored token

const result = await llm.complete('Explain the CAP theorem in two sentences.')
console.log(result.text)
```

## Usage

### Sign in with the gh CLI instead (Approach B)

```typescript
import { CopilotLLM, MODELS } from 'copilot-llm'

// Requires: gh CLI installed and authenticated via `gh auth login`
const llm = await CopilotLLM.init({
  approach: 'sdk',
  model: MODELS.GPT_41
})
```

### Other things you can do

- Override model, max tokens, temperature or system prompt per call.
- Check if you are signed in with `CopilotLLM.isAuthenticated()`.
- Sign out with `CopilotLLM.logout()` (deletes `~/.config/copilot-llm/auth.json`).
- Catch `CopilotLLMError` and check `err.code`.

See the [API reference](docs/api.md) for every option, model name and error code.

## How it works

It uses GitHub's device login flow, then swaps the GitHub token for a short-lived Copilot token.
Tokens are saved in `~/.config/copilot-llm/auth.json` and refreshed when they expire.
More in [How it works](docs/how-it-works.md).

## Docs

- [API reference](docs/api.md)
- [How it works](docs/how-it-works.md)
- [Publishing a new version](docs/publishing.md)
- [Changelog](CHANGELOG.md)
