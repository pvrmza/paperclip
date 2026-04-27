---
title: Providers and API Keys
summary: How to configure LLM providers at the server level and for individual agents
---

Paperclip has two separate places where LLM provider configuration lives: the **server config** and the **agent adapter config**. They are independent and serve different purposes.

## Server-level configuration

The server config (`paperclip.config.json`, managed by `paperclipai onboard`) accepts a single LLM provider used by Paperclip itself for internal operations such as fetching the list of available models to display in the UI.

```json
{
  "llm": {
    "provider": "claude",
    "apiKey": "sk-ant-..."
  }
}
```

| Field | Type | Description |
|-------|------|-------------|
| `provider` | `"claude"` \| `"openai"` | LLM provider |
| `apiKey` | string | API key for the provider |

**Current limitations:** The server config only supports `claude` and `openai`. There is no `baseURL` field — you cannot point the server to a compatible endpoint like OpenRouter or a self-hosted proxy at this level. The `onboard` wizard only offers these two providers.

This configuration is **not** what determines which model or provider your agents use. Agent provider configuration is handled separately, per adapter.

## Agent-level configuration

Each agent adapter exposes an `env` field in its `adapterConfig`. Any environment variables you set there are passed directly to the agent CLI process when it runs. This is how you control which provider and model the agent uses.

```json
{
  "adapterType": "claude_local",
  "adapterConfig": {
    "cwd": "/home/user/projects/my-agent",
    "env": {
      "ANTHROPIC_API_KEY": "sk-ant-..."
    }
  }
}
```

Because env vars are forwarded verbatim to the underlying CLI, any provider configuration the CLI supports can be enabled this way — including alternative base URLs, Bedrock, and OpenAI-compatible proxies.

### By adapter

#### `claude_local` (Claude Code CLI)

| Env var | Effect |
|---------|--------|
| `ANTHROPIC_API_KEY` | Use the Anthropic API. Without this, Claude Code uses subscription (logged-in) auth. |
| `CLAUDE_CODE_USE_BEDROCK=1` | Route through AWS Bedrock. |
| `ANTHROPIC_BEDROCK_BASE_URL` | AWS Bedrock base URL (also triggers Bedrock mode). |

Any env var that the Claude Code CLI honors can be set in `adapterConfig.env`, including `ANTHROPIC_BASE_URL` to point at a compatible proxy. Paperclip forwards them to the process without modification.

#### `codex_local` (OpenAI Codex CLI)

| Env var | Effect |
|---------|--------|
| `OPENAI_API_KEY` | Use the OpenAI API. Without this, Codex falls back to subscription (logged-in) auth. |
| `OPENAI_BASE_URL` | Override the OpenAI API base URL (e.g. an OpenAI-compatible proxy or OpenRouter). |
| `OPENAI_API_BASE` | Alias for `OPENAI_BASE_URL`. |
| `OPENAI_API_BASE_URL` | Alias for `OPENAI_BASE_URL`. |
| `OPENROUTER_API_KEY` | Use OpenRouter directly. Paperclip detects this and attributes costs to OpenRouter. |

When `OPENAI_BASE_URL` contains `openrouter.ai`, or `OPENROUTER_API_KEY` is set, Paperclip automatically identifies the biller as `openrouter` for cost attribution.

#### `cursor` (Cursor)

| Env var | Effect |
|---------|--------|
| `CURSOR_API_KEY` or `OPENAI_API_KEY` | Use API key auth instead of subscription auth. |
| `OPENAI_BASE_URL` | Override the base URL (OpenAI-compatible proxy). |
| `OPENROUTER_API_KEY` | Use OpenRouter. Paperclip detects this and attributes costs to OpenRouter. |

Provider is also inferred from the model name: a model of the form `provider/model-name` (e.g. `anthropic/claude-sonnet-4`) sets the provider to the prefix.

#### `gemini_local` (Gemini CLI)

| Env var | Effect |
|---------|--------|
| `GEMINI_API_KEY` | Use the Gemini API. |
| `GOOGLE_API_KEY` | Alias for `GEMINI_API_KEY`. |

Without either key, Gemini CLI falls back to local authentication.

#### `opencode_local` (OpenCode CLI)

OpenCode is natively multi-provider. The model ID format is `provider/model-name` (e.g. `anthropic/claude-sonnet-4-5`, `openai/gpt-4o`). OpenCode resolves the provider and API key from its own config and environment.

| Env var | Effect |
|---------|--------|
| `OPENAI_BASE_URL` / `OPENROUTER_API_KEY` | OpenRouter or compatible proxy support, same detection as `codex_local`. |

Set any required API keys in `adapterConfig.env` to ensure the agent process has them available at runtime.

### Secrets instead of inline values

API keys in `adapterConfig.env` can reference stored secrets instead of embedding the key directly:

```json
{
  "env": {
    "ANTHROPIC_API_KEY": "secret:my-anthropic-key"
  }
}
```

See the [Secrets](/deploy/secrets) documentation for how to store and reference secrets.

## Examples

### Claude agent on the Anthropic API

```json
{
  "adapterType": "claude_local",
  "adapterConfig": {
    "cwd": "/home/user/agent",
    "env": {
      "ANTHROPIC_API_KEY": "secret:anthropic-key"
    }
  }
}
```

### Claude agent on AWS Bedrock

```json
{
  "adapterType": "claude_local",
  "adapterConfig": {
    "cwd": "/home/user/agent",
    "env": {
      "CLAUDE_CODE_USE_BEDROCK": "1",
      "AWS_ACCESS_KEY_ID": "secret:aws-access-key",
      "AWS_SECRET_ACCESS_KEY": "secret:aws-secret-key",
      "AWS_REGION": "us-east-1"
    }
  }
}
```

### Codex agent via OpenRouter

```json
{
  "adapterType": "codex_local",
  "adapterConfig": {
    "cwd": "/home/user/agent",
    "model": "anthropic/claude-sonnet-4-5",
    "env": {
      "OPENROUTER_API_KEY": "secret:openrouter-key"
    }
  }
}
```

### OpenCode agent with explicit API key

```json
{
  "adapterType": "opencode_local",
  "adapterConfig": {
    "cwd": "/home/user/agent",
    "model": "anthropic/claude-sonnet-4-5",
    "env": {
      "ANTHROPIC_API_KEY": "secret:anthropic-key"
    }
  }
}
```
