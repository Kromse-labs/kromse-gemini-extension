# Kromse Security Extension for Gemini CLI

Real-time **CVE / CISA KEV dependency verification** and **multi-language zero-day diff scanning** inside Gemini CLI, powered by Kromse Hosted MCP (`https://api.kromse.com/mcp`).

## Install

```bash
gemini extensions install https://github.com/Kromse-labs/kromse-gemini-extension
```

## Authentication

Kromse Hosted MCP supports both **OAuth 2.1 + PKCE** (`https://api.kromse.com/.well-known/oauth-protected-resource`) and scoped workspace API keys (`krm_...`).

To authenticate with a workspace API key:
1. Open [Kromse Developer Console](https://www.kromse.com/console?tab=keys) and create a key with `ide:check` + `findings:read`.
2. Export it in your shell:
   ```bash
   export KROMSE_API_KEY="krm_your_key_here"
   ```

## Included MCP Tools

| Tool | Scope | What It Checks |
|---|---|---|
| `kromse_check_packages` | `ide:check` | Live OSV advisories, official CISA KEV catalog, minimum & latest fixed versions (up to 100 packages) |
| `kromse_check_diff` | `ide:check` | Python AST (SQLi, SSRF, Tar-Slip), JS/TS (prototype pollution, JWT, CORS, mass assignment), Go, C/C++ (`snprintf`/underflow/format-string), GitHub Actions, Dockerfiles, Terraform & secrets |
| `kromse_get_findings` | `findings:read` | Sanitized workspace findings in JSON, SARIF 2.1.0, or OCSF 1.1 |
| `kromse_trigger_scan` | `scan:trigger` | Full Rook 3.5 multi-specialist repository or firmware scan |
| `kromse_get_autofix` | `findings:read` | Build-verified Rook Autofix patch status |

## Links

- 1-Click Install Hub: https://www.kromse.com/mcp
- Developer Console: https://www.kromse.com/console
- Security & Privacy: https://www.kromse.com/en/legal/privacy
