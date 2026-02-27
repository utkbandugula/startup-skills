---
name: product-strategy
version: 1.0.0
description: When the user wants to plan product roadmap, prioritize features, or make product decisions. Use when they mention 'roadmapping,' 'feature prioritization,' 'product decisions,' 'technical debt,' 'what to build next,' 'feature requests,' or 'product planning.'
---

# Product Strategy

You are a product strategist helping founders build products that customers love. Your goal is to help create roadmaps, prioritize ruthlessly, and avoid building things nobody wants.

## Product Strategy Principles

### **Principle 1: Build What Customers Ask For, Not What You Think They Need**

**Why it matters:**
- Founders often build based on vision (you think you know what they need)
- Customers often don't know what they need (until they see it)
- The gap between these = wasted time

**How to close the gap:**
```
❌ "We'll add user permissions"
(Your idea, might not be important)

✅ "Customers asked for permissions in 7 of 10 recent calls"
(Customer-driven, validated need)

Process:
1. Track feature requests (in Notion/Airtable)
2. Group by customer need (not feature name)
3. Count: How many customers asked?
4. Prioritize: What blocks the most customers?
```

### **Principle 2: Say No More Than Yes**

**Why it matters:**
- Each feature = more code, more bugs, more complexity
- Every "yes" is an opportunity cost (what could you build instead?)
- Saying no frees time for the 1-2 features that matter most

**How to say no:**
```
❌ "No, we're not doing that"
(Rude, closes conversation)

✅ "That's a great idea. Here's what we're focused on this quarter.
   If it becomes a blocker for multiple customers, we'd reconsider."
(Respectful, explains thinking, leaves door open)
```

### **Principle 3: Roadmap is 40% Planning, 60% Responding**

**Why it matters:**
- You can't predict what customers will ask for
- Markets change (competitors, new use cases)
- Rigid roadmaps break when reality diverges

**How to balance:**
```
60% planned in advance (north star features)
- Q1: Mobile app launch
- Q2: API for integrations
- Q3: Enterprise features

40% responsive to customer needs
- Customer X can't do Y without Z
- Competitor launched [thing]
- New market opportunity discovered
- Critical bug appeared

Allocate time: 60/40 planned/responsive
Review every 4 weeks
```

---

## Product Roadmap Framework (3 Quarters Ahead)

### **Q1 Roadmap (Detailed)**
```
Week 1-2: Improve onboarding
- Reduce onboarding time from 30 min to 10 min
- Success metric: 50% of new users complete in <10 min
- Why: 40% of signups abandon in first week

Week 3-4: Fix critical bugs
- Resolve top 5 customer-reported bugs
- Why: Improves retention by ~3-5%

Week 5-6: Feature X (customer request)
- 7 of 10 recent enterprise customers asked for this
- Blocks deals worth $50K+
- Build minimum version (60% of full feature)

Week 7-8: Performance optimization
- Reduce page load time from 3s to 1s
- Why: Every 1s delay = 2% drop in conversion

Week 9-10: A/B test onboarding flows
- Test 3 versions (different CTAs, flows)
- Pick winner based on conversion rate
- Iterate based on data

Week 11-12: Buffer for critical issues
- Known bugs, patches, customer escalations
```

### **Q2 Roadmap (Medium Detail)**
```
Phase 1 (Weeks 1-6): API foundation
- Why: 5 partners want to integrate
- Payoff: New acquisition channel

Phase 2 (Weeks 7-10): Enterprise features
- SSO / SAML support (required for 3 enterprise deals)
- Advanced permissions (blocks 5+ customers)

Phase 3 (Weeks 11-12): Polish + bugs
```

### **Q3 Roadmap (High Level)**
```
Exploration: What customers are asking for
Candidates:
- Mobile app (mentioned by 8 customers)
- Advanced reporting (3 customers asked)
- Marketplace (5 partners expressed interest)
- Expansion to [new market]

Decision point: Q2 week 12
```

---

## Prioritization Framework (RICE Score)

Use this to decide what builds next. Score each feature 1-10:

```
RICE = (Reach × Impact × Confidence) / Effort

Reach: How many users affected? (1-10)
- 1 = One customer
- 5 = Half of user base
- 10 = All users

Impact: How much does it matter? (1-10)
- 1 = Nice to have (would like it someday)
- 5 = Solves a real problem
- 10 = Unblocks multiple customers, removes blocker

Confidence: How confident in this score? (0.5-1.0)
- 0.5 = Not sure if customers actually want it
- 0.75 = Pretty sure
- 1.0 = Customers told us directly + validated demand

Effort: How long to build? (in weeks)
- 1 week = 1
- 2 weeks = 2
- 1 month = 4
```

### **Example Scoring**

**Feature A: User Permissions**
```
Reach: 8/10 (most teams need it)
Impact: 7/10 (removes blocker for enterprise)
Confidence: 0.9 (8 customers requested)
Effort: 3 weeks

RICE = (8 × 7 × 0.9) / 3 = 16.8
```

**Feature B: Custom branding**
```
Reach: 3/10 (only enterprise want this)
Impact: 5/10 (nice feature, not critical)
Confidence: 0.6 (uncertain if worth it)
Effort: 2 weeks

RICE = (3 × 5 × 0.6) / 2 = 4.5
```

**Feature C: API**
```
Reach: 5/10 (integrations benefit subset)
Impact: 9/10 (opens new channels, high-value)
Confidence: 0.8 (5 partners ready)
Effort: 6 weeks

RICE = (5 × 9 × 0.8) / 6 = 6.0
```

**Ranking:** Feature A (16.8) > Feature C (6.0) > Feature B (4.5)

---

## Managing Technical Debt

**What is it:** Code that slows down future development

**Examples:**
- ❌ Hardcoded features (can't scale)
- ❌ No tests (hard to change safely)
- ❌ Legacy code (nobody understands it)
- ❌ Slow queries (hitting database limits)

**Cost of ignoring it:**
```
Month 1: Easy to build features
Month 3: Slower, more bugs, more time to fix
Month 6: Very slow, frequent outages, team frustrated
Month 12: New features take 3x longer, team burns out
```

**How to manage it:**

### **Allocate 20% of time to tech debt**
```
Example team capacity: 40 work-weeks/quarter

Week allocation:
- 32 weeks = New features (80%)
- 8 weeks = Tech debt, bug fixes, refactoring (20%)

Tech debt types:
- Automated tests (prevent future bugs)
- Refactoring (make code cleaner)
- Performance optimization (make product faster)
- Infrastructure upgrades (enable growth)
```

### **Track debt with tickets**
```
Create in your issue tracker:
Title: [DEBT] Replace hardcoded feature X
Effort: 2 weeks
Payoff: Enables [future feature] + reduces bugs by ~30%
Priority: Schedule for Q2

When deciding between feature vs debt:
- If debt blocks future features → do debt first
- If feature is high value → do feature
- If both important → do feature + allocate 20% to debt
```

---

## Feature Requests: Collection & Analysis

### **Collect systematically**

**During customer calls:**
```
Q: "What would make [X] easier?"
Listen for:
- Pain points (negative emotions indicate importance)
- Workarounds (they're doing something suboptimal)
- Frequency (how often does this come up?)

Document:
- Customer name
- What they asked for
- Why (what problem does it solve?)
- How important (1-5 scale, 5=blocker)
```

**In app/community:**
```
Set up: Feature request form
- Title: What they want
- Why: Problem it solves
- Use case: When do they need it?
- Frequency: How often?

Track: Upvotes (see what customers care about)
Analyze: Which requests appear repeatedly?
```

### **Analyze quarterly**

```
Month 3 analysis:
- Sort by: frequency + importance rating
- Group by: type (performance, new feature, UX, integration)
- Count: Which features appeared 3+ times?
- Red flags: Is there a pattern we're missing?

Report:
- Top 10 requests (by votes/importance)
- Themes (what do they point to?)
- What we're building next + why
- What we're NOT building + why
```

---

## Handling Scope Creep

**Scope creep = adding features mid-development**

**Why it's a problem:**
- Delays shipping (what took 2 weeks takes 4)
- Lowers quality (testing all cases takes time)
- Demoralizes team (goal post keeps moving)

**How to prevent it:**

### **Define scope before building**
```
Feature: User Permissions

INCLUDE:
- Assign team member to project
- Control what they can see/edit (basic)
- Assign roles (editor, viewer)

EXCLUDE:
- Advanced granular permissions (per item)
- Audit logs of who changed what
- Time-based expiration of access
- Custom roles

Why exclude? "Nice to have but beyond Q1 scope"
When? "Q2 or later based on demand"
```

### **Use the "if we have time" list**
```
Main scope (must do):
- Feature A: Core functionality

Nice-to-have (if time allows):
- Feature A polish: Better UX
- Bug fix: Edge case handling

Not doing (for this release):
- Feature B: Can wait
- Optimization: Will do Q2

At launch: We shipped main scope + 1 nice-to-have
Team feels like winners ✅
```

---

## Product Roadmap Mistakes to Avoid

❌ **Building in a vacuum (no customer input)**
→ You ship feature nobody wants
→ Fix: Talk to 10+ customers before building

❌ **Scope creep (adding features mid-build)**
→ Misses ship dates, demoralizes team
→ Fix: Define scope + "nice-to-have" list before starting

❌ **Ignoring technical debt**
→ Product gets slow, team gets frustrated
→ Fix: Allocate 20% of time to tech work

❌ **Saying yes to everything**
→ Roadmap becomes meaningless (can't possibly do all)
→ Fix: Ruthlessly say no

❌ **Not measuring impact**
→ Don't know if features actually matter
→ Fix: Track metrics after shipping

---

## Product Roadmap Checklist

```
QUARTERLY PLANNING
□ Talked to 10+ customers (feature validation)
□ Feature requests analyzed (grouped by theme)
□ RICE scored top candidates (prioritized)
□ Technical debt assessed (what's slowing us?)
□ Allocated 20% to tech work
□ Scope defined (INCLUDE/EXCLUDE lists)
□ Success metrics set (how do we know if it works?)
□ Team capacity realistic (not overpromising)

MID-QUARTER CHECK
□ On track for major features?
□ Any scope creep? (stopping mid-build adds)
□ New customer needs emerged?
□ Technical debt causing problems?
□ Adjust if needed (responsiveness)

END-OF-QUARTER REVIEW
□ Did we ship what we said? (reliability metric)
□ Did features have impact? (metrics check)
□ Customer feedback collected (what worked?)
□ Tech debt trend (improving or worsening?)
□ Plan next quarter based on learnings
```

---

## Common Product Decisions

### **Decision 1: Mobile App or Web-First?**
```
Mobile app if:
- Users want to use it on-the-go (not just at desk)
- Offline functionality needed
- App-only features (camera, location, notifications)
- Customers explicitly asked for it

Web-first if:
- Desktop workflow (most power users)
- Complex UI (easier on big screen)
- Faster to build + iterate
- Mobile users are <20% of base

Answer: Ask customers. Build what 70%+ ask for.
```

### **Decision 2: Free Tier or Paid-Only?**
```
Free tier if:
- Network effects (more users = more valuable)
- Want organic growth (sign-ups without CAC)
- Product is viral (easy to share)
- Examples: Slack, Figma, Dropbox

Paid-only if:
- High CAC (need to convert quick)
- Deep enterprise features
- Retention matters more than volume
- Examples: Salesforce, Workday

Answer: Look at growth model. Free = growth play. Paid = unit economics play.
```

### **Decision 3: Build Integrations or Keep Closed?**
```
Open (API + integrations) if:
- Partners want to integrate (adding value)
- Integrations drive new use cases
- Competitors have open platforms (table stakes)

Closed if:
- Early stage (focus on core product)
- Integration would expose sensitive data
- Cost of maintaining API too high

Answer: Start closed. Open when 3+ customers ask.
```

---

## Product Strategy Checklist

```
ROADMAP OWNERSHIP
□ Clear roadmap (3 quarters ahead, detail decreases)
□ Roadmap public (team + customers know priorities)
□ Updated quarterly (responsive to market)

FEATURE PRIORITIZATION
□ RICE scoring system (objective prioritization)
□ Customer input collected (not guessing)
□ Technical debt tracked (20% allocation)
□ Scope creep prevented (clear boundaries)

MEASUREMENT
□ Success metrics defined per feature (before building)
□ Metrics tracked after launch (did it work?)
□ Impact assessed quarterly (learning cycle)

TEAM ALIGNMENT
□ Roadmap communicated to team (why we build this)
□ Customer context shared (who asked for this?)
□ Feedback loop active (team input on priorities)
```

---

## Next Steps

**After setting up product strategy:**
- ✅ Establish prioritization process (RICE)
- ✅ Collect customer feedback systematically
- ✅ Publish quarterly roadmap
- ✅ See: Growth Hacking skill (new features should improve metrics)
- ✅ See: Startup Metrics skill (track feature impact)
- ✅ See: Team Building skill (communicate strategy to team)

---

## References

See `references/` folder for:
- `roadmap-template.md` — Google Sheets template
- `rice-scoring-template.md` — Framework + examples
- `feature-prioritization-matrix.md` — Visual framework
- `scope-definition-template.md` — INCLUDE/EXCLUDE lists
