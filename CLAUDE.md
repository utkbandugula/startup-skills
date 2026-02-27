# Startup Skills for Claude Code

**Version:** 1.0.0  
**License:** MIT  
**Author:** Utkarsh Bandugula

A collection of specialized AI agent skills designed specifically for startup founders and entrepreneurs. These skills provide frameworks, best practices, and actionable guidance for the core challenges of building a startup.

## Skills Included

### Product & Market Validation
- **product-market-fit** — Validate startup ideas, find initial customers, confirm product-market fit
- **product-strategy** — Roadmapping, feature prioritization, and product decisions
- **customer-research** — Conduct customer interviews, build feedback loops, understand market deeply

### Growth & Revenue
- **growth-hacking** — Rapid user acquisition, viral loops, unconventional channels
- **sales-strategy** — Closing deals, negotiation, building sales funnels
- **startup-metrics** — Track KPIs, unit economics, measure business health

### Team & Operations
- **team-building** — Hiring, culture, compensation, scaling teams
- **operations** — Build processes, systems, automation, and operational scaling

### Funding & Strategy
- **fundraising** — Pitching investors, term sheets, investor relations

### Personal Resilience
- **founder-mindset** — Handle stress, burnout, failure, decision-making, motivation

## How to Use

These skills integrate seamlessly with Claude Code and similar AI agents. Reference them in your prompts or directly invoke them:

```
/product-strategy
/fundraising
/customer-research
```

Or mention them naturally:

> "Help me validate this idea" → Triggers `product-market-fit`  
> "I need a roadmap" → Triggers `product-strategy`  
> "How do I hire?" → Triggers `team-building`

## Installation

### Quick Install
```bash
npx skills add utkbandugula/startup-skills
```

### Manual Install
```bash
git clone https://github.com/utkbandugula/startup-skills.git
cp -r startup-skills/skills/* ~/.claude/skills/
```

## License

MIT License — Use freely. See [LICENSE](LICENSE) for details.

---

**Have a skill idea?** [Contribute here](CONTRIBUTING.md) or [open an issue](https://github.com/utkbandugula/startup-skills/issues).
