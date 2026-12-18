# Candor

Run pay-as-you-go **AI-moderated voice interviews with real screened people** (never synthetic personas) to learn what users think, validate ideas, and test products — get themes, verbatim quotes, and prioritized findings in minutes inside your AI app or coding agent.

Recruited voice interviews are pay-as-you-go (`~$3–6 / participant`), and bringing your own users via a shareable link is free forever. Screened-out participants never count toward your completed interview quota, and any unused custom-screener reserve is refunded when the study closes.

## Install

**Claude, ChatGPT & Gemini Apps (Remote MCP — no terminal needed)**

Connect Candor's remote MCP server directly in your AI app's connector or MCP settings:

```
https://candor.sh/api/mcp
```

**Devin**

```
devin plugins install candor-sh/plugin -y
```

**Claude Code**

```
claude plugin marketplace add candor-sh/plugin
claude plugin install candor-sh@candor-sh
```

**Codex / ChatGPT desktop**

```
codex plugin marketplace add candor-sh/plugin
codex plugin add candor@candor-sh
```

**Antigravity**

```
agy plugin install https://github.com/candor-sh/plugin
```

**Gemini CLI**

```
gemini extensions install https://github.com/candor-sh/plugin
```

**Cursor**

Install **Candor** from the Cursor plugin marketplace, or add the skill via CLI:

```
npx skills add candor-sh/plugin
```

**Any Agent Skills-compatible agent**

```
npx skills add candor-sh/plugin
```

Or install the Candor CLI directly and run the interactive setup:

```
npm install -g @candor.sh/cli
candor init
```

Documentation: https://candor.sh/docs

## Setup

For web and mobile AI apps (Claude, ChatGPT, Gemini), add the remote MCP URL `https://candor.sh/api/mcp` and sign in via OAuth — no terminal required.

For coding agents and local terminals, the plugin uses the Candor CLI, which installs automatically on first use (or run `npm install -g @candor.sh/cli`). Authenticate with `candor init` (browser login), or provide an API key from https://candor.sh/dashboard/api-keys as the `CANDOR_API_KEY` environment variable.

## Links

- Documentation: https://candor.sh/docs
- Support & Contact: https://candor.sh/contact
- Privacy Policy: https://candor.sh/privacy
- Terms of Service: https://candor.sh/terms

---

This repository is generated from Candor's main repo; report issues or reach support at https://candor.sh/contact
