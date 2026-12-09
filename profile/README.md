<p align="center">
  <a href="https://malibu.tech">
    <img src="https://raw.githubusercontent.com/MalibuAI/.github/main/assets/malibu-sunset-official.png" alt="Malibu" width="100%" />
  </a>
</p>

<p align="center">
  <a href="https://malibu.tech/console/keys/?ref=ghorg">Get Free API Key (1M tokens/day)</a> &nbsp;·&nbsp;
  <a href="https://malibu.tech/models/">52+ Models &amp; Pricing</a> &nbsp;·&nbsp;
  <a href="https://malibu.tech/plans/">Malibu Plans</a> &nbsp;·&nbsp;
  <a href="https://malibu.tech/verify/">TEE Verification</a> &nbsp;·&nbsp;
  <a href="https://get.malibu.tech/skill.md">Agent Skill</a>
</p>

Official SDKs, provider plugins, MCP servers, and workflow integrations for [Malibu](https://malibu.tech), an OpenAI- and Anthropic-compatible inference router serving 52+ uncensored and frontier models from `https://api.malibu.tech/v1` with hardware-attested Intel TDX and NVIDIA Confidential Compute TEEs, non-expiring credits, and 1M free tokens/day.

## Wave 1 Integrations

### Packages &amp; Plugins

| Integration | Package / Format | Install | Docs &amp; Key Link |
|---|---|---|---|
| **Vercel AI SDK** | [`malibu-integrations/ai-sdk-provider`](https://github.com/malibu-integrations/ai-sdk-provider) | `npm install @malibu-ai/ai-sdk-provider` | [Get API Key](https://malibu.tech/console/keys/?ref=ghaisdk) |
| **n8n Community Node** | [`malibu-integrations/n8n-nodes-malibu`](https://github.com/malibu-integrations/n8n-nodes-malibu) | `n8n-nodes-malibu` | [Get API Key](https://malibu.tech/console/keys/?ref=ghn8n) |
| **MCP Server** | [`malibu-integrations/mcp-server`](https://github.com/malibu-integrations/mcp-server) | `npx -y @malibu-ai/mcp-server` | [Get API Key](https://malibu.tech/console/keys/?ref=ghmcp) |
| **Open WebUI Pipe** | [`malibu-integrations/open-webui-malibu`](https://github.com/malibu-integrations/open-webui-malibu) | Import `malibu_pipe.py` | [Get API Key](https://malibu.tech/console/keys/?ref=ghopenwebui) |

### Upstream Provider Integrations

| Client | Fork / Branch | API Key Link |
|---|---|---|
| **LiteLLM** (`BerriAI/litellm`) | [`malibu-integrations/litellm`](https://github.com/malibu-integrations/litellm) | [Get API Key](https://malibu.tech/console/keys/?ref=ghlitellm) |
| **SillyTavern** (`SillyTavern/SillyTavern`) | [`malibu-integrations/SillyTavern`](https://github.com/malibu-integrations/SillyTavern) | [Get API Key](https://malibu.tech/console/keys/?ref=ghsillytavern) |
| **Cline** (`cline/cline`) | [`malibu-integrations/cline`](https://github.com/malibu-integrations/cline) | [Get API Key](https://malibu.tech/console/keys/?ref=ghcline) |
| **Roo Code** (`RooCodeInc/Roo-Code`) | [`malibu-integrations/Roo-Code`](https://github.com/malibu-integrations/Roo-Code) | [Get API Key](https://malibu.tech/console/keys/?ref=ghroocode) |

## Quick Configuration

Any OpenAI-compatible client works out of the box against Malibu:

- **Base URL:** `https://api.malibu.tech/v1`
- **API Key:** Mint a free key at [malibu.tech/console/keys](https://malibu.tech/console/keys/?ref=ghorg)
- **Popular models:** `deepseek/deepseek-v4.1-flash`, `deepseek/deepseek-v4.1-flash-uncensored`, `deepseek/deepseek-v4.1-flash-uncensored-tee`, `zai-org/glm-5.3-flash-uncensored`, `moonshotai/kimi-k3.1-pro-uncensored`, `claude-sonnet-5-5`, `gpt-6.2-astra`

On **Malibu Plans** (`Starter Plan`, `Builder Plan`, `Pro Plan`, `Max Plan`), 100% of your Base USDC deposit remains in your account as non-expiring universal credits across all 52+ models while unlocking 30-day discounted rates.

For core platform source code, see [MalibuAI](https://github.com/MalibuAI). Machine-readable onboarding for coding agents is published at [`https://get.malibu.tech/skill.md`](https://get.malibu.tech/skill.md).
