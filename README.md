# OpenWork Plugins

**The MSApps plugin marketplace, ported to OpenWork/OpenCode.**

This repo is the OpenWork-compatible port of [MSApps-Mobile/claude-plugins](https://github.com/MSApps-Mobile/claude-plugins) — 38 reusable skills for the OpenWork / OpenCode runtime.

## Structure

```
skills/        → reusable skills (workflows + instructions)
agents/        → agent definitions
commands/      → custom commands
plugins/       → project plugins
```

## Skills (38 total)

### Developer Tooling
- `agents-md-optimizer` — Audit and rewrite bloated agent-instruction files
- `claude-md-composer` — Create and refactor agent-instruction files (the "MD Composer")
- `token-efficiency-audit` — Find and fix token waste in CLAUDE.md / AGENTS.md files
- `skill-creator` — Create new skills with standard scaffold

### Git & GitHub
- `github-cli-health-check` — Verify gh CLI installation, auth, and API rate limits

### Google Cloud
- `gcloud-cli-health-check` — Verify gcloud CLI, auth, active project, and Cloud Run

### Web Scraping & Data
- `apify-scraping` — Web scraping workflows using Apify
- `bulk-scrape` — Bulk LinkedIn scraping for lead generation
- `youtube-transcriber` — Transcribe YouTube videos
- `x-insights` — X (Twitter) content intelligence and analytics

### Memory & Productivity
- `cowork-mem` — Persistent session memory across Cowork sessions
- `daily-cowork-backup` — Daily backup of Cowork session files
- `timeline-report` — Generate timeline reports from session history
- `notion-memory` — Long-term memory via Notion
- `mem-search` — Search through memory entries
- `make-plan` — Structured session planning
- `do` — Task execution accelerator
- `smart-explore` — Intelligent codebase exploration
- `knowledge-agent` — Knowledge base management agent

### RTL Language Support
- `rtl-chat` — Hebrew RTL formatting for chat responses
- `rtl-chat-fixer` — Multi-language RTL formatting (Hebrew, Arabic, Persian, Urdu, etc.)

### Google Services
- `google-drive-upload` — Upload files to Google Drive
- `zoho-mail-health-check` — Verify Zoho Mail connectivity

### Toggl
- `toggl` — Toggl Track time entry and project management

### Shopify & Commerce
- `shopify-partner-marketing` — Shopify partner marketing and store management
- `wp-woocommerce` — WordPress + WooCommerce integration

### Business Development
- `prospect` — Apollo-based lead prospecting and outbound
- `digital-presence` — Manage online presence across social platforms
- `whatsapp-messages` — WhatsApp messaging and conversation management

### Compliance & Governance
- `sosa-audit` — Audit plugins for SOSA compliance
- `sosa-governor` — Plugin governance and policy enforcement
- `sosa-orchestrator` — Multi-plugin orchestration with guardrails

### System & Health
- `chrome-health-check` — Verify Chrome remote debugging connectivity
- `disk-explorer` — Explore disk usage and find large files
- `vm-cleanup` — Clean up Cowork VM disk space
- `fix-stuck-session` — Fix stuck Cowork sessions

### Mobile Dev
- `kotlin-lsp` — Kotlin LSP support for mobile development
- `swift-lsp` — Swift LSP support for iOS development

### Social
- `campfire` — Skill hangout with conversational characters

## Install

Point OpenWork at this repo as a plugin hub:

```
# Add as a custom hub in OpenWork settings
https://github.com/MSApps-Mobile/openwork-plugins
```

Or vendor it directly into your project:

```bash
mkdir -p .opencode
cp -R skills .opencode/skills
cp -R commands .opencode/commands
```

## Source

All skills were ported from the [MSApps Claude Plugins](https://github.com/MSApps-Mobile/claude-plugins) marketplace. Each SKILL.md is the direct, equivalent content adapted for the OpenWork/OpenCode skill format.

## License

Same as [MSApps-Mobile/claude-plugins](https://github.com/MSApps-Mobile/claude-plugins).
