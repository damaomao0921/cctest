# Knowledge Work Plugins Research

Research notes on [anthropics/knowledge-work-plugins](https://github.com/anthropics/knowledge-work-plugins) — Anthropic's open-source Claude plugin collection.

## Overview

A repository of 19 plugins (15 Anthropic-built + 4 partner-built) that transform Claude into a specialist for specific professional roles. Built primarily for Claude Cowork, with Claude Code compatibility.

## Key Architecture

- **Pure file-driven**: All Markdown and JSON, no code or infrastructure
- **Tool-agnostic**: Uses `~~category` placeholders (e.g., `~~CRM`, `~~data warehouse`) instead of hardcoding vendors
- **Progressive enhancement**: Every skill works standalone; becomes more powerful with MCP connectors
- **Modular**: Each skill is independent and self-contained

## Plugin Structure

```
plugin-name/
├── .claude-plugin/plugin.json   # Manifest (name, version, description)
├── .mcp.json                    # MCP server connections
├── CONNECTORS.md                # Tool placeholder mapping
├── skills/                      # Domain knowledge + slash commands
│   ├── command-name/SKILL.md    # User-invocable command
│   └── skill-name/SKILL.md     # Auto-activated background knowledge
└── README.md
```

## Plugins

| Plugin | Version | Description |
|--------|---------|-------------|
| productivity | 1.2.0 | Task management, workplace memory, daily planning |
| sales | 1.2.0 | Prospecting, outreach, pipeline management |
| customer-support | 1.2.0 | Ticket triage, response drafting, escalations |
| product-management | 1.2.0 | Feature specs, roadmaps, user research |
| marketing | 1.2.0 | Content creation, campaigns, competitor analysis |
| legal | 1.2.0 | Contract review, NDA triage, compliance |
| finance | 1.2.0 | Journal entries, reconciliation, financial statements |
| data | 1.1.0 | SQL queries, visualization, dashboards |
| enterprise-search | 1.2.0 | Cross-tool document search |
| bio-research | 1.1.0 | Preclinical research tools |
| engineering | 1.2.0 | Standups, code review, architecture decisions |
| design | 1.2.0 | Design critique, UX writing, accessibility audits |
| human-resources | 1.2.0 | Recruiting, onboarding, performance reviews |
| operations | 1.2.0 | Vendor management, process documentation |
| cowork-plugin-management | 0.2.2 | Create and customize plugins |

### Partner-Built

| Plugin | Author | Description |
|--------|--------|-------------|
| apollo | Apollo.io | Sales workflow automation |
| brand-voice | Tribe AI | Brand consistency guardrails |
| common-room | Common Room | GTM copilot |
| slack-by-salesforce | Salesforce | Slack deep integration |
