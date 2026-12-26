## Development

When starting the dev server, use background mode:

```
astro dev --background
```

Manage the background server with `astro dev stop`, `astro dev status`, and `astro dev logs`.

## Documentation

Full documentation: https://docs.astro.build

Consult these guides before working on related tasks:

- [Adding pages, dynamic routes, or middleware](https://docs.astro.build/en/guides/routing/)
- [Working with Astro components](https://docs.astro.build/en/basics/astro-components/)
- [Using React, Vue, Svelte, or other framework components](https://docs.astro.build/en/guides/framework-components/)
- [Adding or managing content](https://docs.astro.build/en/guides/content-collections/)
- [Adding styles or using Tailwind](https://docs.astro.build/en/guides/styling/)
- [Supporting multiple languages](https://docs.astro.build/en/guides/internationalization/)

## Antigravity Security Harness, Verification Gates & Local Memory (`.agents/`)

- **PreToolUse Security Gate (`.agents/hooks.json` + `.agents/scripts/security-guard.mjs`):**
  - **`deny`:** destructive commands (`rm -rf`, PowerShell `Remove-Item -Recurse -Force`, `git push --force`, `git reset --hard`), blind remote installers (`curl | bash`, `irm | iex`), reading `.env*`/credentials, and leaking secrets (Gitleaks patterns) in shell or MCP calls.
  - **`force_ask` (HITL):** `sudo`/`chmod`/`chown`, cloud IAM/billing/delete actions, and modifying `.env*`.
- **Verification Gates:** Run `npm run build` before PRs, red-test `.agents/scripts/security-guard.mjs` before trusting green results, and never mask exit codes behind pipes (`cmd | head`).
- **Curated Skills (`.agents/skills/`):** `diagram-design` + 5 defensive security skills (`securing-agentic-ai-tool-invocation`, `auditing-mcp-servers-for-tool-poisoning`, `detecting-indirect-prompt-injection`, `implementing-secret-scanning-with-gitleaks`, `detecting-aws-credential-exposure-with-trufflehog`).
- **Phase 2 Local Memory (Opt-In):** Use `agentmemory` in local keyless mode (`127.0.0.1:3111`, templates in `.agents/agentmemory.env.example` and `.agents/mcp_config.agentmemory.example.json`) with `project: "trident-astro-portfolio"`. Do not run `OpenViking` simultaneously. Kill-switch: `npx -y @agentmemory/agentmemory@0.9.40 stop`.

