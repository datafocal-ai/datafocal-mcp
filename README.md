<p align="left">
  <img src="./logo.svg" alt="DataFocal logo" width="48" height="48" />
</p>

# DataFocal MCP Server

Hosted observability for production logs, request traces, and AI coding agent spend—built for MCP clients.

Connect **Claude Code**, **Codex**, **GitHub Copilot (VS Code)**, **Antigravity**, **Cursor**, or any Streamable HTTP MCP client to your [DataFocal Cloud](https://datafocal.ai) workspace so your coding agent can diagnose production errors, read request waterfalls, and audit coding-agent spend with proof attached.

- **Start free (no credit card):** [app.datafocal.ai/signup](https://app.datafocal.ai/signup)
- **Docs & debugging walkthrough:** [datafocal.ai/docs/guides/debug-production-with-mcp](https://datafocal.ai/docs/guides/debug-production-with-mcp)
- **Pricing:** [datafocal.ai/pricing](https://datafocal.ai/pricing)

---

## Quick setup

1. Create a free workspace at **[app.datafocal.ai/signup](https://app.datafocal.ai/signup)** (Free Starter includes 1 user, 1 collector or HTTP ingest endpoint, 7-day retention, and MCP access with no credit card required).
2. Send logs from your laptop (Claude Code, Codex, Copilot CLI, Antigravity transcripts), Kubernetes cluster, Linux/macOS/Windows server, or Vercel / Cloudflare / Railway / Render / Fly.io via HTTP ingest.
3. Open **MCP tokens** in [app.datafocal.ai](https://app.datafocal.ai) and create a token.
4. Connect your MCP client to `https://<workspace>.datafocal.ai/mcp`:

### Claude Code

```sh
claude mcp add --transport http DataFocal https://<workspace>.datafocal.ai/mcp \
  --header "Authorization: Bearer <mcp-token>"
```

### Codex

Add to `~/.codex/config.toml`:

```toml
[mcp_servers.datafocal]
url = "https://<workspace>.datafocal.ai/mcp"
bearer_token_env_var = "DATAFOCAL_TOKEN"
```

Then export `DATAFOCAL_TOKEN=<mcp-token>` in your shell profile.

### GitHub Copilot (VS Code)

Add to `.vscode/mcp.json`:

```json
{
  "servers": {
    "datafocal": {
      "type": "http",
      "url": "https://<workspace>.datafocal.ai/mcp",
      "headers": {
        "Authorization": "Bearer <mcp-token>"
      }
    }
  }
}
```

### Antigravity

```sh
agy mcp add --header "Authorization: Bearer <mcp-token>" DataFocal https://<workspace>.datafocal.ai/mcp
```

### Cursor and other MCP clients

Add to `.cursor/mcp.json` (or `~/.cursor/mcp.json`):

```json
{
  "mcpServers": {
    "datafocal": {
      "url": "https://<workspace>.datafocal.ai/mcp",
      "headers": {
        "Authorization": "Bearer <mcp-token>"
      }
    }
  }
}
```

---

## What your agent can ask

DataFocal exposes 26 typed MCP tools backed by edge-indexed log summaries, so agents receive ranked findings instead of raw log dumps:

- **Triage & root cause:** `overview`, `list_patterns`, `find_anomalies`, `explain_spike`, `rca_walk`, `correlate`, `co_occurrence`
- **Traces & topology:** `service_graph`, `get_trace`, `trace_shape`
- **Search & queries:** `search_logs`, `aggregate`, `query`, `rank_fields`, `describe_schema`, `focus`
- **SLOs, views & resources:** `list_slos`, `slo_status`, `list_views`, `get_view`, `import_definitions`, `export_definitions`, `resource_usage`

Example prompts:
- *"Check DataFocal for what changed in checkout over the last 15 minutes."*
- *"Show me the slowest failed request to /api/checkout and the log lines behind it."*
- *"Where did most of our coding agent spend go this week, and which tools returned the largest context?"*
- *"Write an OpenSLO definition for 99.9% checkout availability and preview its status."*

---

## Plans & support

- **Free Starter:** $0/month hosted, no credit card (1 user, 1 collector or HTTP ingest endpoint, 7-day retention, up to 5 GB stored).
- **Solo:** $19/month flat (1 user, up to 2 collectors, 30-day retention).
- **Team:** $30/user/month + collectors from $12/month + managed storage at $0.018/GB-month. Unlimited data volume and agent queries.
- **Enterprise:** Custom deployment, SSO, custom roles, and SLA ([datafocal.ai/contact](https://datafocal.ai/contact)).

Questions or enterprise onboarding: [sales@datafocal.ai](mailto:sales@datafocal.ai) · [datafocal.ai/agents](https://datafocal.ai/agents)
