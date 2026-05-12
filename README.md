<p align="center">
  <a href="https://github.com/MSApps-Mobile/openwork-plugins/stargazers"><img src="https://img.shields.io/github/stars/MSApps-Mobile/openwork-plugins?style=social" alt="GitHub Stars"></a>
  <img src="https://img.shields.io/github/forks/MSApps-Mobile/openwork-plugins?style=social" alt="GitHub Forks">
  <img src="https://img.shields.io/badge/skills-38-blue" alt="Skills">
  <img src="https://img.shields.io/badge/OpenWork-compatible-8A2BE2" alt="OpenWork">
  <img src="https://img.shields.io/badge/OpenCode-compatible-8A2BE2" alt="OpenCode">
</p>

# OpenWork Plugins

**The MSApps plugin marketplace, ported to OpenWork/OpenCode.**

This repo is the OpenWork-compatible port of [MSApps-Mobile/claude-plugins](https://github.com/MSApps-Mobile/claude-plugins) — **38 reusable skills** for the OpenWork / OpenCode runtime.

```bash
# Add as a custom hub in OpenWork settings
https://github.com/MSApps-Mobile/openwork-plugins

# Or vendor into your project
mkdir -p .opencode && cp -R skills .opencode/skills
```

## Available Skills

### Developer Tooling

| Skill | What it does |
|-------|-------------|
| [**agents-md-optimizer**](./skills/agents-md-optimizer/SKILL.md) | Audit and rewrite bloated agent-instruction files |
| [**claude-md-composer**](./skills/claude-md-composer/SKILL.md) | Create and refactor agent-instruction files (the "MD Composer") |
| [**token-efficiency-audit**](./skills/token-efficiency-audit/SKILL.md) | Find and fix token waste in CLAUDE.md / AGENTS.md files — typical savings: 20-50% |

### Cloud & DevOps

| Skill | What it does |
|-------|-------------|
| [**gcloud-cli-health-check**](./skills/gcloud-cli-health-check/SKILL.md) | Verify gcloud CLI, auth, active project, and Cloud Run |
| [**github-cli-health-check**](./skills/github-cli-health-check/SKILL.md) | Verify gh CLI installation, auth, and API rate limits |

### Web Scraping & Data

| Skill | What it does |
|-------|-------------|
| [**apify-scraping**](./skills/apify-scraping/SKILL.md) | Full Apify web scraping — run Actors, manage datasets |
| [**bulk-scrape**](./skills/bulk-scrape/SKILL.md) | Bulk LinkedIn scraping for lead generation |
| [**youtube-transcriber**](./skills/youtube-transcriber/SKILL.md) | Transcribe YouTube videos & playlists — no API key |
| [**x-insights**](./skills/x-insights/SKILL.md) | X (Twitter) content intelligence and analytics |

### Memory & Productivity

| Skill | What it does |
|-------|-------------|
| [**cowork-mem**](./skills/cowork-mem/SKILL.md) | Persistent session memory across Cowork sessions |
| [**daily-cowork-backup**](./skills/daily-cowork-backup/SKILL.md) | Daily backup of Cowork session files to Google Drive |
| [**notion-memory**](./skills/notion-memory/SKILL.md) | Long-term memory via Notion |
| [**timeline-report**](./skills/timeline-report/SKILL.md) | Generate timeline reports from session history |
| [**mem-search**](./skills/mem-search/SKILL.md) | Search through memory entries |
| [**make-plan**](./skills/make-plan/SKILL.md) | Structured session planning |
| [**do**](./skills/do/SKILL.md) | Task execution accelerator |
| [**smart-explore**](./skills/smart-explore/SKILL.md) | Intelligent codebase exploration |
| [**knowledge-agent**](./skills/knowledge-agent/SKILL.md) | Knowledge base management agent |

### RTL Language Support

| Skill | What it does |
|-------|-------------|
| [**rtl-chat**](./skills/rtl-chat/SKILL.md) | Hebrew RTL formatting for clean bidirectional chat |
| [**rtl-chat-fixer**](./skills/rtl-chat-fixer/SKILL.md) | Multi-language RTL formatting (Hebrew, Arabic, Persian, Urdu, etc.) |

### Google Services

| Skill | What it does |
|-------|-------------|
| [**google-drive-upload**](./skills/google-drive-upload/SKILL.md) | Upload files to Google Drive — unlimited, free |
| [**zoho-mail-health-check**](./skills/zoho-mail-health-check/SKILL.md) | Daily health check for Zoho Mail accounts |

### Time Tracking

| Skill | What it does |
|-------|-------------|
| [**toggl**](./skills/toggl/SKILL.md) | Track time with Toggl — start/stop timers, reports |

### Commerce

| Skill | What it does |
|-------|-------------|
| [**shopify-partner-marketing**](./skills/shopify-partner-marketing/SKILL.md) | Shopify partner marketing and store management |
| [**wp-woocommerce**](./skills/wp-woocommerce/SKILL.md) | WordPress + WooCommerce management |

### Business Development

| Skill | What it does |
|-------|-------------|
| [**prospect**](./skills/prospect/SKILL.md) | Prospect leads & enrich contacts with Apollo.io |
| [**digital-presence**](./skills/digital-presence/SKILL.md) | Manage online presence across social platforms |
| [**whatsapp-messages**](./skills/whatsapp-messages/SKILL.md) | WhatsApp messaging and conversation management |

### Security & Compliance

| Skill | What it does |
|-------|-------------|
| [**sosa-audit**](./skills/sosa-audit/SKILL.md) | Audit your plugin ecosystem against SOSA compliance |
| [**sosa-governor**](./skills/sosa-governor/SKILL.md) | Real-time governance — classifies, gates, and logs every tool call |
| [**sosa-orchestrator**](./skills/sosa-orchestrator/SKILL.md) | Token-aware task prioritization and budget management |

### System & Health

| Skill | What it does |
|-------|-------------|
| [**chrome-health-check**](./skills/chrome-health-check/SKILL.md) | Fix stale Chrome remote debugging connections |
| [**disk-explorer**](./skills/disk-explorer/SKILL.md) | Explore disk usage and find large files on macOS |
| [**vm-cleanup**](./skills/vm-cleanup/SKILL.md) | Fix disk-full errors in Cowork VMs & sandboxes |
| [**fix-stuck-session**](./skills/fix-stuck-session/SKILL.md) | Fix stuck Cowork sessions — automated 5-tier recovery |

### Mobile Development

| Skill | What it does |
|-------|-------------|
| [**kotlin-lsp**](./skills/kotlin-lsp/SKILL.md) | Real-time Kotlin code intelligence via kotlin-language-server |
| [**swift-lsp**](./skills/swift-lsp/SKILL.md) | Real-time Swift code intelligence via SourceKit-LSP |

### Social

| Skill | What it does |
|-------|-------------|
| [**campfire**](./skills/campfire/SKILL.md) | Turn your skills into characters who hang out around a campfire |

## Structure

```
skills/     → reusable skills (workflows + instructions)
agents/     → agent definitions (coming soon)
commands/   → custom commands (coming soon)
plugins/    → project plugins (coming soon)
```

## Install

**In OpenWork:** Add this repo as a custom hub in OpenWork settings:

```
https://github.com/MSApps-Mobile/openwork-plugins
```

**In any OpenCode project:** Vendor the skills into your `.opencode/` directory:

```bash
mkdir -p .opencode
cp -R skills .opencode/skills
cp -R commands .opencode/commands
```

## Source

All skills were ported from the [MSApps Claude Plugins](https://github.com/MSApps-Mobile/claude-plugins) marketplace. Each SKILL.md is the direct, equivalent content adapted for the OpenWork/OpenCode skill format.

## License

Same as [MSApps-Mobile/claude-plugins](https://github.com/MSApps-Mobile/claude-plugins).
