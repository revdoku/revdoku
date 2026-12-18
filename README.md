# Revdoku

Revdoku publishes your docs as a site from a GitHub repository. AI agents read the site
through its MCP server, visitors ask questions and get answers from the docs (Ask), and support requests arrive as tickets.

- [Free Trial](https://app.revdoku.com/users/sign_up)
- [Documentation](https://docs.revdoku.com/)
- [Pricing](https://app.revdoku.com/pricing)
- Support: support@revdoku.com

This repository holds the Revdoku plugins for AI apps and their manifests. The source of the documentation is
[revdoku/docs](https://github.com/revdoku/docs).

## Connect your AI app

Connect your AI app to create projects, connect GitHub, publish docs, read site analytics and answer tickets.

The hosted MCP server is `https://mcp.revdoku.com`. Add it as a connector in Claude, ChatGPT, Claude Code, Codex
or another AI app, then sign in through the browser. It uses OAuth, and every tool needs the sign-in.
See the [MCP guide](https://docs.revdoku.com/mcp).

- Claude Code: `claude mcp add --transport http revdoku https://mcp.revdoku.com`.
- Codex: `codex mcp add revdoku --url https://mcp.revdoku.com`, then `codex mcp login revdoku`.

Or paste this prompt into your AI app:

```text
Connect Revdoku so you can create projects, connect GitHub and publish my docs, read site analytics and answer support tickets. Follow https://revdoku.com/llms-install.md to set up access. If I need an account, guide me to https://app.revdoku.com/users/sign_up?utm_source=revdoku&utm_medium=prompt&utm_campaign=connect to complete signup in my browser. Keep verification codes and credentials out of chat. Verify access, then continue my task or ask what I want to do. If I have no task yet, ask which GitHub repository holds my docs (a new one can start as a copy of a Revdoku template repository on GitHub), then connect it, publish and show the site address.
```

[llms-install.md](./llms-install.md) is the setup guide for AI agents.
Create your account in the browser. Keep verification codes, passwords and API keys out of AI chat.

Plugins:

- Claude Code: `/plugin marketplace add revdoku/revdoku`, then `/plugin install revdoku@revdoku`.
- Codex: `codex plugin marketplace add revdoku/revdoku`, then select Revdoku in the plugin browser.
- Gemini CLI: `gemini extensions install https://github.com/revdoku/revdoku`.

## For developers

The REST API is in the documentation. Every example is an HTTP request, and each page of the reference can send it:

- [Quickstart](https://docs.revdoku.com/quickstart)
- [API guide](https://docs.revdoku.com/api) and [API reference](https://docs.revdoku.com/api-reference)
- [Webhooks and events](https://docs.revdoku.com/guides/email-events)
- [Changelog](https://docs.revdoku.com/changelog)

## License

MIT. The [Terms of Use](https://revdoku.com/terms/) apply to the service.
