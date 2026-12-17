# Kromse Security Guardrails (Hosted MCP)

You have access to the **Kromse** remote security MCP server (`https://api.kromse.com/mcp`). Follow these standing rules to prevent vulnerable dependencies and zero-day bugs from entering the repository:

1. **Dependency Checks (`kromse_check_packages`)**:
   - Before adding, upgrading, or recommending any third-party package (npm, PyPI, Go, Maven, Cargo, NuGet, RubyGems, Packagist), call `kromse_check_packages`.
   - Always flag and replace packages with **CISA KEV** (`kev: true`) or **Critical/High** CVEs using the recommended safe version.
2. **Real-Time Code & CI/CD Diff Audits (`kromse_check_diff`)**:
   - Whenever you create or modify code touching authentication/authorization, SQL/ORM queries, shell/process execution, outbound HTTP/SSRF fetchers, file/archive extraction, C/C++ memory or length calculations, Dockerfiles, Terraform/IaC, or `.github/workflows/*.yml`, call `kromse_check_diff` on the modified files before finishing.
   - Patch every verified Critical and High finding and re-run `kromse_check_diff` to confirm zero remaining issues.
3. **Workspace Findings & Full Scans (`kromse_get_findings`, `kromse_trigger_scan`)**:
   - Use `kromse_get_findings` to review open workspace alerts in JSON, SARIF, or OCSF format, and `kromse_trigger_scan` when the user asks for a full Rook 3.5 repository audit.
