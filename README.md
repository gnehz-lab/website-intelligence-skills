# Website Intelligence Skills

Free skills for Cursor and Claude that turn public websites into sales research briefs and broken-link fix lists. They call tools from the [Website Intelligence MCP](https://mcpize.com/mcp/website-intel-mcp).

## What's included

| Skill | What it does |
| --- | --- |
| [`ai-sdr-company-research`](./skills/ai-sdr-company-research/SKILL.md) | Research companies from a domain list: firmographics, public contact pages, social links, and tech-stack qualification. |
| [`website-broken-link-audit`](./skills/website-broken-link-audit/SKILL.md) | Crawl a site for 404, 410, 5xx, DNS, and timeout errors, then produce a prioritized fix-it list. |

These skills only read public pages. They do not invent contact details or launch unbounded crawls.

## Prerequisites

Install the MCP first. Without it, the skills cannot enrich companies, detect tech stacks, or check broken links.

- MCP: [website-intel-mcp](https://mcpize.com/mcp/website-intel-mcp)
- Per-call limits: at most 5 companies, 5 sites, or 5 pages
- Plans: Free — 25 credits per month; Starter — $9/month, 1,000 requests; Pro — $15/month, 3,000 requests

## Install in Cursor

1. Add the [Website Intelligence MCP](https://mcpize.com/mcp/website-intel-mcp) in Cursor (use the MCPize install button, or add the remote server URL and API key from your MCPize dashboard).
2. Copy one or both skills into your user or project skills folder:

```bash
git clone https://github.com/gnehz-lab/website-intelligence-skills.git
mkdir -p ~/.cursor/skills
cp -R website-intelligence-skills/skills/ai-sdr-company-research ~/.cursor/skills/
cp -R website-intelligence-skills/skills/website-broken-link-audit ~/.cursor/skills/
```

For a single project, copy the same folders into `.cursor/skills/` at the project root instead of `~/.cursor/skills/`. Restart Cursor or start a new agent chat so the skills are picked up.

## Install in Claude

1. Add the [Website Intelligence MCP](https://mcpize.com/mcp/website-intel-mcp) to Claude (use the MCPize install button, or add the remote server URL and API key from your MCPize dashboard).
2. For Claude Code, copy the skill folders into `~/.claude/skills/` (all projects) or `.claude/skills/` (one project):

```bash
git clone https://github.com/gnehz-lab/website-intelligence-skills.git
mkdir -p ~/.claude/skills
cp -R website-intelligence-skills/skills/ai-sdr-company-research ~/.claude/skills/
cp -R website-intelligence-skills/skills/website-broken-link-audit ~/.claude/skills/
```

On Claude.ai or Cowork, add each `SKILL.md` as a custom skill if your plan supports uploads.

## Need the multi-step playbooks?

The paid [Website Intelligence Playbooks for AI Agents](https://payhip.com/b/75GFd) pack ($9, one-time) adds batch workflows, scored examples, and a guide for connecting this MCP.

## License

MIT. See [LICENSE](./LICENSE).
