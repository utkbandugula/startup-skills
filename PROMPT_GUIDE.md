# Prompt Guide — Getting the Most Out of Startup Skills

This guide shows you how to use these skills effectively with Claude Code and similar AI agents.

## How Startup Skills Work

Each skill is designed to activate when you mention relevant keywords or ask about a specific startup challenge. The AI agent will automatically apply the framework and best practices from the skill.

## Skill Activation Patterns

### Product & Strategy

**product-market-fit**
```
"Help me validate this idea"
"Is this startup viable?"
"How do I find my first customers?"
"Do I have product-market fit?"
"I need to test my business model"
```

**product-strategy**
```
"Help me build a roadmap"
"What features should I prioritize?"
"What should I build next?"
"Help me plan my product"
"Feature prioritization framework"
```

**customer-research**
```
"How do I interview customers?"
"I need to understand my market better"
"How do I get customer feedback?"
"Help me design a survey"
"Create a customer research plan"
```

### Growth & Revenue

**growth-hacking**
```
"How do I acquire users quickly?"
"Help me create viral loops"
"What are unconventional growth channels?"
"How do I scale user acquisition?"
"Growth strategy for startups"
```

**sales-strategy**
```
"Help me close more deals"
"How do I negotiate pricing?"
"Create a sales process"
"Help me build a sales funnel"
"Negotiation tactics"
```

**startup-metrics**
```
"What metrics should I track?"
"How do I measure success?"
"Explain CAC and LTV"
"Help me build a dashboard"
"Unit economics for my startup"
```

### Team & Operations

**team-building**
```
"How do I hire?"
"Help me build my team"
"What should I pay people?"
"How do I build culture?"
"Scaling a small team"
```

**operations**
```
"Help me build processes"
"How do I scale operations?"
"What tools should I use?"
"Help me automate this"
"Build an ops framework"
```

### Funding

**fundraising**
```
"Help me pitch to investors"
"What's a term sheet?"
"How do I prepare for funding?"
"Create my pitch deck outline"
"Investor pitch strategy"
```

### Personal

**founder-mindset**
```
"I'm burnt out"
"How do I stay motivated?"
"I'm scared my idea won't work"
"Dealing with failure"
"Founder mental health"
```

## Example Conversations

### Example 1: Validating an Idea
```
User: "I have an idea for a SaaS tool for freelancers. How do I validate it?"

→ Activates product-market-fit skill

Agent: [Provides framework for validation, customer research approach, metrics to track]
```

### Example 2: Building a Team
```
User: "I need to hire a developer and designer. Where do I start?"

→ Activates team-building skill

Agent: [Provides hiring framework, where to find talent, interview process, compensation guidance]
```

### Example 3: Raising Capital
```
User: "I want to raise a seed round. What do I need to do?"

→ Activates fundraising skill + startup-metrics skill

Agent: [Provides pitch framework, metrics investors want to see, timeline, and strategy]
```

## Pro Tips

### 1. Be Specific
✅ Good: "Help me prioritize features for my SaaS product launch"  
❌ Vague: "What features should I build?"

### 2. Include Context
✅ Better: "We have 100 paying customers. Help me set growth targets for next quarter."  
❌ Missing context: "What's a good growth target?"

### 3. Chain Skills Together
```
"Help me validate if this business idea is viable" (product-market-fit)
→ "Now help me build a roadmap" (product-strategy)
→ "What metrics should I track?" (startup-metrics)
```

### 4. Directly Reference Skills
```
/fundraising — Activates the fundraising skill immediately
/product-strategy — Focuses on product roadmapping
/growth-hacking — For growth and acquisition strategy
```

## Combining Skills

Some conversations benefit from multiple skills working together:

| Scenario | Skills |
|----------|--------|
| Validating + building roadmap | product-market-fit + product-strategy |
| Raising capital | fundraising + startup-metrics |
| Scaling operations | operations + team-building |
| Customer discovery | customer-research + product-strategy |
| Go-to-market strategy | growth-hacking + sales-strategy |

## Common Questions

**Q: Do I need to explicitly mention the skill name?**  
A: No! The AI agent will recognize relevant keywords and activate skills automatically. But you can use `/skill-name` to force it.

**Q: Can I use multiple skills in one conversation?**  
A: Absolutely. Many startup problems require insights from multiple skills.

**Q: What if I want to use a skill in a specific way?**  
A: You can explicitly invoke it:
```
/product-strategy
Help me build a launch roadmap for my new feature
```

**Q: How detailed are these skills?**  
A: Each skill includes frameworks, step-by-step processes, examples, and edge cases. They're comprehensive enough to guide real business decisions.

## Feedback and Improvement

Found a way to improve how these skills work? Have ideas for new skills?

- [Open an issue](https://github.com/utkbandugula/startup-skills/issues)
- [Submit a PR](https://github.com/utkbandugula/startup-skills/pulls)
- [Suggest a new skill](https://github.com/utkbandugula/startup-skills/issues/new?template=skill-request.yml)

---

**Happy building! 🚀**
