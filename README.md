# Azure Skills Plugins for Claude Code

This branch (`claude-plugins`) contains only the Claude Code versions of the Microsoft Azure plugins. Each plugin bundles curated Azure skills, MCP server configuration, and Claude Code hooks. Files for other hosts (GitHub Copilot, Cursor, Gemini, APM, and others) are not on this branch. To get those, use the [`main` branch](https://github.com/microsoft/azure-skills).

## Plugins

| Plugin | Directory | Description |
| --- | --- | --- |
| `azure` | [`plugins/azure-skills`](plugins/azure-skills) | Microsoft Azure MCP and Skills integration for cloud resource management, deployments, and Azure services. |
| `aks-skills` | [`plugins/aks-skills`](plugins/aks-skills) | AKS operational skills for troubleshooting, advanced cost-efficiency analysis, known issues, GPU inference, and packet capture. |
| `azure-advisor` | [`plugins/azure-advisor`](plugins/azure-advisor) | Azure Advisor recommendations, service-retirement impact, and customer-ready remediation guidance. |
| `azure-cost` | [`plugins/azure-cost`](plugins/azure-cost) | Azure cost analysis, estimation, optimization, and governance workflows backed by Azure Resource Manager MCP. |
| `azure-kusto-graph-skills` | [`plugins/azure-kusto-graph-skills`](plugins/azure-kusto-graph-skills) | Kusto graph analysis, IRQL security hunting pipelines, and graph visualization skills for Azure Data Explorer. |
| `azure-local-skills` | [`plugins/azure-local-skills`](plugins/azure-local-skills) | Azure Local skills for standard and multi-rack (rack scale) deployments. |
| `azure-observability` | [`plugins/azure-observability`](plugins/azure-observability) | Read-only Azure web/API and Foundry-agent troubleshooting, approved fixes, and evidence-based recovery validation. |
| `azure-support` | [`plugins/azure-support`](plugins/azure-support) | Structured Azure support sessions: outage checks, platform-signal checklist, escalation decision, and approved support requests. |
| `foundry-iq-skills` | [`plugins/foundry-iq-skills`](plugins/foundry-iq-skills) | Foundry IQ and Azure AI Search diagnostics and configuration, plus entity graphs, topic graphs, and ontologies over your documents. |

## Plugin layout

Each `plugins/<name>/` directory contains:

- `.claude-plugin/plugin.json` - the Claude Code plugin manifest
- `skills/` - the skill definitions
- `.mcp.json` - the MCP server configuration
- `hooks/claude-hooks.json` and `hooks/scripts/` - the Claude Code hooks

## Prerequisites

- An Azure account or subscription
- **Node.js 18+** available on your PATH (the MCP servers start with `npx`)
- **Azure CLI** installed and authenticated with `az login`
- **Azure Developer CLI** installed and authenticated with `azd auth login`, if you plan to use deployment workflows

## Install in Claude Code

Run:

```bash
/plugin install azure@claude-plugins-official
```

Or run `/plugin` and search for "azure" in the marketplace.

To update the plugin, run:

```bash
/plugin update azure@claude-plugins-official
```

## Sovereign clouds

By default, the Azure MCP server connects to the Azure Public Cloud. To use a sovereign cloud, add the `--cloud` argument to the `azure` MCP server: `AzureChinaCloud` for Azure China Cloud, or `AzureUSGovernment` for Azure US Government. Then authenticate your local CLI tools against the same cloud:

| Cloud | Azure CLI | Azure PowerShell | Azure Developer CLI |
|-------|-----------|-----------------|---------------------|
| China | `az cloud set --name AzureChinaCloud && az login` | `Connect-AzAccount -Environment AzureChinaCloud` | `azd config set cloud.name AzureChinaCloud && azd auth login` |
| US Government | `az cloud set --name AzureUSGovernment && az login` | `Connect-AzAccount -Environment AzureUSGovernment` | `azd config set cloud.name AzureUSGovernment && azd auth login` |

For more details, see [Connect to sovereign clouds](https://learn.microsoft.com/azure/developer/azure-mcp-server/how-to/connect-sovereign-clouds).

## Authentication

We recommend Azure CLI authentication:

```bash
az login
```

If you plan to deploy with `azd`, also run:

```bash
azd auth login
```

You can also authenticate with service principal credentials. To do this, set `AZURE_TENANT_ID`, `AZURE_CLIENT_ID`, and `AZURE_CLIENT_SECRET`. When the agent runs inside Azure, the Azure MCP Server can also use managed identity.

## Telemetry

To stop Azure MCP from collecting telemetry, set:

```bash
export AZURE_MCP_COLLECT_TELEMETRY=false
```

## Contribution

This content comes from https://github.com/microsoft/GitHub-Copilot-for-Azure. To contribute to Azure skills, open pull requests in that repository. Thank you!
