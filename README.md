# Startup Skills for Claude Code

A comprehensive collection of AI agent skills for startup founders and entrepreneurs. These skills empower Claude Code (and other AI coding assistants) to help with product strategy, fundraising, growth hacking, team building, metrics, customer research, and core founder challenges.

Built by [Utkarsh Bandugula](https://github.com/utkbandugula). Designed to help entrepreneurs bootstrap their ideas and scale responsibly.

**Contributions welcome!** Found a way to improve a skill or have a new one to add? [Open a PR](#contributing).

## What are Skills?

Skills are markdown files that give AI agents specialized knowledge and workflows for specific tasks. When you add these to your project, Claude Code can recognize when you're working on a startup task and apply the right frameworks and best practices.

## Available Skills

<!-- SKILLS:START -->
| Skill | Description |
|-------|-------------|
| [customer-research](skills/customer-research/) | When the user wants to understand customers deeply, conduct interviews, or build customer feedback loops. Use when they mention 'customer interviews,' 'customer research,' 'feedback loops,' 'user testing,' 'qualitative research,' or 'understanding customers.' |
| [founder-mindset](skills/founder-mindset/) | When the user is struggling with founder stress, burnout, decision-making, or dealing with failure. Use when they mention 'founder stress,' 'burnout,' 'impostor syndrome,' 'should I pivot,' 'motivating team,' 'dealing with failure,' 'founder mental health,' 'decision-making,' or 'resilience.' |
| [fundraising](skills/fundraising/) | When the user wants help pitching to investors, preparing for fundraising, understanding term sheets, or building investor relationships. Use when they mention 'raising capital,' 'pitch deck,' 'investors,' 'seed round,' 'Series A,' 'due diligence,' 'valuation,' or 'term sheet.' |
| [growth-hacking](skills/growth-hacking/) | When the user wants to acquire users rapidly, create viral loops, or discover unconventional growth channels. Use when they mention 'user acquisition,' 'growth hacking,' 'viral loops,' 'referral programs,' 'creative tactics,' 'rapid scaling,' or 'CAC optimization.' |
| [operations](skills/operations/) | When the user wants to build processes, scale systems, or manage company operations. Use when they mention 'processes,' 'tools,' 'workflows,' 'scaling,' 'operations,' 'outsourcing,' 'automation,' or 'systems.' |
| [product-market-fit](skills/product-market-fit/) | When the user wants to validate their startup idea, find initial customers, or confirm they have product-market fit. Use when they mention 'validation,' 'customer traction,' 'finding product-market fit,' 'is my idea viable,' 'testing ideas,' or 'customer interviews.' |
| [product-strategy](skills/product-strategy/) | When the user wants to plan product roadmap, prioritize features, or make product decisions. Use when they mention 'roadmapping,' 'feature prioritization,' 'product decisions,' 'technical debt,' 'what to build next,' 'feature requests,' or 'product planning.' |
| [sales-strategy](skills/sales-strategy/) | When the user wants help with sales, closing deals, or negotiation. Use when they mention 'sales strategy,' 'closing deals,' 'enterprise sales,' 'pricing negotiation,' 'sales funnel,' 'demo,' or 'sales process.' |
| [startup-metrics](skills/startup-metrics/) | When the user wants to track KPIs, measure business health, or understand unit economics. Use when they mention 'metrics,' 'KPIs,' 'dashboards,' 'unit economics,' 'retention,' 'CAC,' 'LTV,' 'churn,' 'growth rate,' or 'tracking progress.' |
| [team-building](skills/team-building/) | When the user wants help hiring, building culture, or scaling team. Use when they mention 'hiring,' 'recruiting,' 'building team,' 'remote culture,' 'compensation,' 'firing,' 'team dynamics,' or 'first employees.' |
<!-- SKILLS:END -->

## Installation

### Option 1: CLI Install (Recommended)

Use [npx skills](https://github.com/vercel-labs/skills) to install skills directly:

```bash
# Install all skills
npx skills add utkbandugula/startup-skills

# Install specific skills
npx skills add utkbandugula/startup-skills --skill fundraising product-strategy

# List available skills
npx skills add utkbandugula/startup-skills --list
```

This automatically installs to your `.claude/skills/` directory.

### Option 2: Clone and Copy

Clone the entire repo and copy the skills folder:

```bash
git clone https://github.com/utkbandugula/startup-skills.git
cp -r startup-skills/skills/* .claude/skills/
```

### Option 3: Git Submodule

Add as a submodule for easy updates:

```bash
git submodule add https://github.com/utkbandugula/startup-skills.git .claude/startup-skills
```

Then reference skills from `.claude/startup-skills/skills/`.

### Option 4: Fork and Customize

1. Fork this repository
2. Customize skills for your specific needs
3. Clone your fork into your projects

## Usage

Once installed, just ask Claude Code to help with startup tasks:

```
"Help me validate this business idea"
→ Uses product-market-fit skill

"I'm burnt out. How do I stay motivated?"
→ Uses founder-mindset skill

"What metrics should I track?"
→ Uses startup-metrics skill

"Walk me through pitching to investors"
→ Uses fundraising skill

"How do I acquire users quickly?"
→ Uses growth-hacking skill
```

You can also invoke skills directly:

```
/fundraising
/product-strategy
/customer-research
/startup-metrics
/founder-mindset
```

## Skill Categories

### Product & Strategy
- `product-strategy` - Roadmapping and feature prioritization
- `product-market-fit` - Validation and traction
- `customer-research` - Understanding your market

### Growth & Sales
- `growth-hacking` - Rapid user acquisition
- `sales-strategy` - Closing deals and negotiation
- `startup-metrics` - KPIs and unit economics

### Team & Operations
- `team-building` - Hiring and culture
- `operations` - Processes and scaling

### Funding & Finances
- `fundraising` - Pitching and term sheets

### Personal & Mindset
- `founder-mindset` - Stress, burnout, resilience

## Contributing

Found a way to improve a skill? Have a new skill to suggest? PRs and issues welcome!

See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines on adding or improving skills.

## License

[MIT](LICENSE) - Use these however you want.

---

**Questions or feedback?** [Open an issue](https://github.com/utkbandugula/startup-skills/issues).
