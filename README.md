# RLM

Salesforce DX project with the **Salesforce DX MCP Server** configured for Cursor and VS Code.

## Salesforce DX MCP setup

This repo ships MCP config so your IDE can talk to your Salesforce org through natural-language prompts (deploy/retrieve metadata, run SOQL, manage users, run Apex tests, and more).

| Client | Config file |
| --- | --- |
| Cursor | [`.cursor/mcp.json`](.cursor/mcp.json) |
| VS Code / Copilot | [`.vscode/mcp.json`](.vscode/mcp.json) |

Both configs start `@salesforce/mcp` with:

- **Orgs:** `DEFAULT_TARGET_ORG` (your default authorized org)
- **Toolsets:** `orgs`, `metadata`, `data`, `users`, `testing`
- **Extra tools:** `run_apex_test`
- **Non-GA tools:** enabled via `--allow-non-ga-tools`

### 1. Install Salesforce CLI

```bash
npm install -g @salesforce/cli
sf version
```

Or install from [developer.salesforce.com/tools/salesforcecli](https://developer.salesforce.com/tools/salesforcecli).

### 2. Authorize your org

```bash
# Production / Developer Edition
sf org login web --alias my-org --set-default

# Sandbox
sf org login web --alias my-sandbox --instance-url https://test.salesforce.com --set-default
```

Confirm the default org:

```bash
sf org list
sf config get target-org
```

The MCP server only accesses orgs you have already authorized locally. It does not store credentials in the MCP config.

### 3. Enable the MCP server in your IDE

**Cursor**

1. Open this project in Cursor.
2. Open **Settings → Tools & MCP** and confirm **Salesforce DX** is listed and enabled.
3. Reload the window if the server does not appear (`Cmd/Ctrl+Shift+P` → **Reload Window**).

**VS Code**

1. Open this project in VS Code (Salesforce Extension Pack / Agentforce Vibes recommended).
2. Trust / enable the MCP server defined in `.vscode/mcp.json`.

### 4. Try it

In agent chat, try prompts like:

- "List my authorized Salesforce orgs"
- "Run a SOQL query for the 10 most recent Accounts"
- "Deploy the metadata in `force-app` to my default org"
- "Run Apex tests in my org"

## Customize the MCP config

Edit `.cursor/mcp.json` (and/or `.vscode/mcp.json`) to change which orgs and tools are allowed.

| `--orgs` value | Meaning |
| --- | --- |
| `DEFAULT_TARGET_ORG` | Default org only (current setup) |
| `DEFAULT_TARGET_DEV_HUB` | Default Dev Hub |
| `ALLOW_ALL_ORGS` | Every locally authorized org (use with caution) |
| `<username or alias>` | A specific org |

| Useful `--toolsets` | Purpose |
| --- | --- |
| `orgs` | List / manage authorized orgs |
| `metadata` | Deploy and retrieve |
| `data` | SOQL and data tools |
| `users` | Permission sets and users |
| `testing` | Apex / agent tests |
| `lwc-experts` | LWC development guidance |
| `code-analysis` | Salesforce Code Analyzer |
| `all` | Every toolset (large context; usually avoid) |

Docs: [Salesforce DX MCP Server](https://developer.salesforce.com/docs/atlas.en-us.sfdx_dev.meta/sfdx_dev/sfdx_dev_mcp.htm) · [GitHub: forcedotcom/mcp](https://github.com/forcedotcom/mcp)

## Project structure

- `force-app/main/default/` — metadata source
- `config/` — scratch org definitions
- `scripts/` — sample Apex / SOQL scripts
- `sfdx-project.json` — DX project manifest

## Common CLI commands

```bash
sf org login web --set-default
sf org open
sf project deploy start
sf project retrieve start
sf apex run test --test-level RunLocalTests --result-format human
```

## Prerequisites

- Node.js 20+ (for `npx` / Salesforce CLI)
- Salesforce CLI
- An authorized Salesforce org (Developer Edition, sandbox, or production with API access)
- Cursor or VS Code with MCP support
