# ADO login without PAT (preferred)

Use **Microsoft Entra ID (OAuth / Azure CLI)** instead of Personal Access Tokens whenever possible. Prefer these methods for `ado-jira-alm-reader` and Azure DevOps MCP.

## Option A — Interactive OAuth (local MCP) — no PAT

Default for Microsoft `@azure-devops/mcp`. Browser Microsoft sign-in.

`.vscode/mcp.json` / Cursor MCP config:

```json
{
  "servers": {
    "ado": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "@azure-devops/mcp", "YOUR_ORG"]
    }
  }
}
```

Omit `--authentication` (defaults to `interactive`). Replace `YOUR_ORG` with the Azure DevOps organization name (the segment after `dev.azure.com/`).

On first tool use, complete the browser login with the account that has access to that org.

## Option B — Azure CLI (`az login`) — no PAT

Best when OAuth interactive fails (tenant policy) or you already use Azure CLI.

```bash
az login
# optional if multi-tenant:
az login --tenant <tenant-id>
# verify DevOps access:
az devops project list --organization https://dev.azure.com/YOUR_ORG
```

MCP config:

```json
{
  "servers": {
    "ado": {
      "type": "stdio",
      "command": "npx",
      "args": [
        "-y",
        "@azure-devops/mcp",
        "YOUR_ORG",
        "--authentication",
        "azcli"
      ]
    }
  }
}
```

Headless / remote SSH: `az login --use-device-code` then use `azcli` auth (browser on another device).

## Option C — Remote Azure DevOps MCP (Entra ID) — no PAT

Hosted by Microsoft; Entra OAuth; no local Node process when the client supports it.

See: [Set up the remote Azure DevOps MCP Server](https://learn.microsoft.com/en-us/azure/devops/mcp-server/remote-mcp-server)

Typical pattern (confirm current JSON in Learn docs for your client):

- Server URL shaped like `https://mcp.dev.azure.com/YOUR_ORG` (or current documented endpoint)
- Authenticate with Microsoft / Entra when the client prompts

Use remote when Cursor/VS Code supports Entra for that server. Some clients still need local MCP + interactive/`azcli`.

## Option D — Azure Identity env chain — no PAT

For automated agents with **federated / managed identity / service principal** (not a user PAT):

```json
"args": ["-y", "@azure-devops/mcp", "YOUR_ORG", "--authentication", "env"]
```

Requires Azure Identity environment configuration (e.g. workload identity). Org must allow that identity access to Azure DevOps.

## When PAT is still needed

- Strict headless CI with no managed identity
- Client cannot complete Entra OAuth

Then use MCP `--authentication envvar` / `pat` with env vars — **never commit tokens**. Prefer rotating short-lived credentials.

## Agent rules

1. Prefer **interactive** or **azcli** over PAT for this skill
2. Never ask the user to paste a PAT into chat if OAuth/`az login` works
3. If auth fails: try `az login` + `azcli` before suggesting PAT
4. Multi-tenant: match `--tenant` to the DevOps org’s Entra tenant

## Quick decision

| Environment | Use |
|-------------|-----|
| Local desktop + browser | Interactive OAuth (A) |
| Already on Azure CLI | `azcli` (B) |
| Client supports remote MCP | Remote Entra (C) |
| Cloud agent / MI | `env` identity chain (D) |
| CI without identity | PAT/envvar last resort |
