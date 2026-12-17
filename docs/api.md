# API reference

## Per-Call Options

```typescript
const result = await llm.complete('Your prompt here', {
  model: MODELS.GPT_4O,       // Override model for this call
  maxTokens: 500,             // Override max tokens
  temperature: 0.5,           // Override temperature
  systemPrompt: 'Be concise.' // Override system prompt
})

console.log(result.text)        // The completion text
console.log(result.model)       // Model used
console.log(result.approach)    // 'device-flow' or 'sdk'
console.log(result.tokensUsed)  // Total tokens consumed (both approaches)
```

## Available Models

```typescript
import { MODELS } from 'copilot-llm'

// OpenAI
MODELS.GPT_4O          // 'gpt-4o'
MODELS.GPT_4O_MINI     // 'gpt-4o-mini'
MODELS.GPT_41          // 'gpt-4.1'
MODELS.GPT_5           // 'gpt-5-mini'
MODELS.GPT_51          // 'gpt-5.1'
MODELS.GPT_52          // 'gpt-5.2'

// Anthropic - requires Copilot Pro+ and model enabled at github.com/settings/copilot/features
MODELS.CLAUDE_HAIKU    // 'claude-haiku-4.5'
MODELS.CLAUDE_SONNET   // 'claude-sonnet-4.5'
MODELS.CLAUDE_OPUS     // 'claude-opus-4.5'

// Google
MODELS.GEMINI_25_PRO   // 'gemini-2.5-pro'

// xAI
MODELS.GROK_CODE       // 'grok-code-fast-1'
```

> **Note:** Claude, Gemini, and Grok models require Copilot Pro+ and must be explicitly enabled at
> [github.com/settings/copilot/features](https://github.com/settings/copilot/features).

## Token Storage

Tokens are stored at `~/.config/copilot-llm/auth.json` by default. Customize with:

```typescript
const llm = await CopilotLLM.init({
  tokenStorePath: '/custom/path/auth.json'
})
```

## Check Auth Status

```typescript
const ok = await CopilotLLM.isAuthenticated()
// true = has valid or refreshable session
// false = needs to re-authenticate
```

## Logout / Reset

```typescript
await CopilotLLM.logout()
// Deletes ~/.config/copilot-llm/auth.json
```

## Error Handling

```typescript
import { CopilotLLM, CopilotLLMError } from 'copilot-llm'

try {
  const llm = await CopilotLLM.init()
  const result = await llm.complete('Hello')
  console.log(result.text)
} catch (err) {
  if (err instanceof CopilotLLMError) {
    switch (err.code) {
      case 'AUTH_TIMEOUT':        // User didn't complete device flow in time
      case 'AUTH_DENIED':         // User denied the OAuth request
      case 'AUTH_EXPIRED':        // Tokens are no longer valid
      case 'API_FORBIDDEN':       // No Copilot subscription or model not enabled
      case 'API_ERROR':           // Generic API failure
      case 'SDK_CLI_NOT_FOUND':   // gh CLI not in PATH (Approach B only)
    }
  }
}
```
