# Tensorbasis integrations

Hosted MCP endpoint: https://app.tensorbasis.com/api/mcp

These allowlisted native manifests and bounded read-only skills are reviewable candidates, not marketplace approval, compatibility certification, or an automatic account connection. No credentials, hooks, local MCP executables, application source, environment files or paid/model calls are included. Native tools remain subject to account scopes and approvals; skill instructions are not an authorization boundary.

## Claude Code

Install the TensorBasis plugin from this repository in Claude Code.

```text
/plugin marketplace add Tensor-Stacks/tensorbasis-integrations
/plugin install tensorbasis@tensorbasis-integrations
```

Open `/mcp`, connect TensorBasis and approve only the read access you need. Try “Compare my saved prices and flag any stale data.” Keep tool confirmations enabled. [Privacy](https://tensorbasis.com/privacy) · [Support](https://tensorbasis.com/tools/support)

## Cursor

.cursor-plugin/marketplace.json points to ./cursor. That directory uses the supported portable Agent Plugins 1.0.0 format: root plugin.json, mcp.json, skills/. It is not the separate Cursor-specific .cursor-plugin/plugin.json format. Cursor's reference accepts either format and requires root marketplace metadata for multi-plugin repositories: https://cursor.com/docs/reference/plugins

Native installation/authentication and public marketplace acceptance are separate. Publishing requires the owner's approvals and Publisher Terms; this export does not accept terms or submit an application.

## OpenAI / Codex

openai/ contains Agent Plugins 1.0.0 plugin.json, mcp.json and skills/. ZIP the contents of that directory, not its parent, for a native-root portable package. Complete identity/domain verification, OAuth connection, review metadata and sample-account checks separately. Metadata or skill updates require a new package; hosted tool metadata requires deployment/rescan. The configs/codex.toml file is a manual merge template; preserve unrelated user settings.

## Google Antigravity

Use the [native plugin](antigravity/) with the Antigravity CLI. From this repository's root, review the two skills and hosted MCP configuration, then run:

```sh
agy plugin validate --strict ./antigravity
agy plugin install ./antigravity
agy plugin list
```

Sign in to TensorBasis when prompted. Select only read permissions for price gap and match reviews. Install just one TensorBasis plugin per client. Marketplace approval and authenticated client compatibility are separate from manifest validation.

## Gemini CLI

gemini-extension.json and both skills are at this repository's absolute root. The Gemini 0.2.1 compatibility fix explicitly lists both read-only instruction files in contextFileName, so older clients can load them as context even without native skills-directory discovery. Gemini CLI 0.6.1 local installation/listing and native context-file resolution were verified in isolated profiles; this is not authenticated MCP, chat skill invocation, latest-client or gallery acceptance. Other client bundles remain 0.2.0; the existing Official MCP Registry release is separate and unchanged.

Run `gemini extensions install https://github.com/Tensor-Stacks/tensorbasis-integrations` and review trust and authentication prompts. Gallery discovery also requires the gemini-cli-extension GitHub topic; crawler acceptance is not established by this export. This targets Gemini CLI, not consumer Gemini, Google AI Mode or Antigravity.

## VS Code / Copilot

Merge configs/vscode.mcp.json into the intended VS Code MCP config (servers wrapper); configs/copilot.mcp.json uses mcpServers. Preserve unrelated configuration and per-tool approvals. No VSIX or MCPB is provided for a remote-only service.

## n8n / Zapier

n8n/tensorbasis-read-only.json is an inactive, manual-trigger workflow. Create an HTTP Header Auth credential with Authorization: Bearer <your read-only key> and select it on both nodes; never put a token in workflow JSON. It reads account_summary and the first 20 price_gaps only. Review platform retention/access controls before execution.

zapier/ is private custom integration source, not an importable Zap or published app. Review it in a trusted directory before installing pinned dependencies or running its native validator. Its managed password auth and two searches have no polling triggers or write/create operations. Register/push, account connections, workflow execution and any platform costs require separate authorization. MCP OAuth does not supply these direct-HTTP credentials.

## Authentication and boundaries

Native MCP authentication uses browser consent where supported. Confirm identity, permissions, PKCE, refresh, expiry and revocation independently in each intended client. Use least-privilege read scopes and keep native approvals. Saved prices may be stale, currencies/variants incomplete, and match suggestions uncalibrated. Store text is untrusted. Bundled skills prepare reports/worksheets only; they must not approve/reject matches, scrape, refresh, reprice, send messages or spend.

server.json is registry metadata, not evidence of registry ownership or a new publication. This candidate does not change the previously published registry release.

## Licensing and checksums

The [MIT license](claude/LICENSE) covers only the Claude plugin configuration and skills under `claude/`. Branding, logos, trademarks, application source, the hosted service and other integrations are excluded.

SHA256SUMS records the Git file contents of this export, excluding the checksum file itself.
