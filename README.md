# Ulukay plugin for Claude

[Ulukay](https://ulukay.app) is a notes and task workspace. This plugin connects Claude to your own Ulukay
account through Ulukay's remote MCP server, and adds a skill that teaches Claude how to use it well: find
existing notes and tasks before creating new ones, file notes into folders, tag them, and move tasks across a
project board.

## What you can ask

- "Search my Ulukay notes for the onboarding checklist."
- "Create a note called Venue shortlist in my Events folder."
- "Show my open tasks in the Website project and set the budget review to in progress."

## Install

In Claude Code:

```
claude plugin marketplace add ulukay-app/ulukay-plugins
claude plugin install ulukay@ulukay
```

The first time Claude calls a Ulukay tool you are asked to sign in to Ulukay and approve access. Sign-in uses
OAuth; this repository holds no keys or tokens. You can revoke access at any time from Ulukay's settings.

Setup guide: https://ulukay.app/en/docs/mcp-kurulumu

## Antigravity

Install the plugin:

```
agy plugin install https://github.com/ulukay-app/ulukay-plugins
```

Alternatively, add only the MCP server:

```
agy mcp add ulukay https://api.ulukay.app/mcp
```

On first use, open `/mcp`, select Ulukay, and choose Authenticate to sign in in your browser.

## Safety

The Ulukay connector has no delete tools. Tools that overwrite a value or remove a link are marked destructive,
so Claude asks before running them.

## Support

https://ulukay.app/en/support · Privacy: https://ulukay.app/en/privacy

## License

MIT, see [LICENSE](LICENSE).
